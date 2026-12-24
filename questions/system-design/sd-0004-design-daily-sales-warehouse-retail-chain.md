---
id: sd-0004
title: Design a daily sales reporting warehouse for a retail chain with 500 stores
topic: system-design/retail-reporting
level: [3-5y, 5-8y, 8y-plus]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [system-design, data-modeling]
platforms: [generic-sql, delta-lake, snowflake, dbt, airflow, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design a daily sales reporting warehouse for a retail chain with 500 stores

## Question

A retail chain has 500 stores across India. Each store's billing (POS) system uploads its sales for the day after closing. Management wants a sales dashboard by 7 AM every day: sales by store, region, category and product, against targets and last year. Design the warehouse: ingestion, data model, sizing, tools, and what you do when a store's data is late, wrong or sent twice.

## 30-second answer

Each store's end-of-day file lands in object storage under its store and business date, and a control table tracks which of the 500 stores have arrived, with their row counts and totals. A scheduled pipeline loads the files into Bronze, cleans and deduplicates bill lines in Silver, and builds a star schema in Gold: a sales line fact at bill-line grain, a daily store and category aggregate, and dimensions for date (with the Indian April to March financial year), store, product and promotion, with SCD Type 2 where history matters. The volume is small, about 3 million lines and 120 MB compressed a day, so any cloud warehouse or lakehouse fits. At a 4 AM cutoff the dashboard is published with a completeness flag such as "498 of 500 stores reported", and when a late store arrives, only that store and date is reprocessed and the aggregates are refreshed. Loads are idempotent per store and date, so a resent file replaces the old one instead of doubling sales.

## Full answer

### 1. Clarify and list requirements

Assumed answers to the questions you should ask:

- Stores close by 10 PM. POS files arrive between 10:30 PM and 1 AM, but a few stores with poor network send them late, sometimes the next morning.
- Each file has a header and a trailer with the row count and the total bill amount.
- Returns happen in any store, up to 30 days later, and refer to the original bill number.
- Amounts must match finance. Sales are reported both before and after GST, with CGST, SGST and IGST shown separately.
- About 300 users: store managers see their store, regional managers their region, leadership everything.
- History: 5 years, and comparisons with the same day last year (aligned by weekday and festival, not just the date).

### 2. Back-of-envelope sizing

| Quantity | Math | Result |
|---|---|---|
| Bill lines per day | 500 stores x 1,500 bills x 4 lines | 3,000,000 lines |
| Raw size per day (200 bytes per line) | 3,000,000 x 200 bytes | 600 MB |
| Compressed columnar per day (assume 5x) | 600 MB / 5 | 120 MB |
| Rows over 5 years | 3,000,000 x 365 x 5 | about 5.5 billion rows |
| Storage over 5 years | 120 MB x 365 x 5 | about 219 GB |
| Daily store and category aggregate (200 categories) | 500 x 200 | 100,000 rows per day |
| Aggregate rows over 5 years | 100,000 x 365 x 5 | about 183 million rows |
| Diwali week peak (3x) | 3,000,000 x 3 | 9,000,000 lines per day |

What the numbers say:

- 219 GB over five years is small. A single cloud warehouse (Snowflake, BigQuery, Redshift, Synapse) or a lakehouse (Delta Lake or Iceberg with a SQL engine) handles this easily. Pick based on what the company already runs and the team's skills.
- 120 MB a day is too little to partition by store and date (500 tiny files a day). Partition or cluster by business date, and cluster by store id inside it.
- The dashboard should read the 100,000-row daily aggregate, not scan billions of lines.

### 3. Architecture

```mermaid
flowchart LR
    subgraph Stores["500 stores"]
        POS[POS system<br/>end-of-day file<br/>with trailer totals]
    end
    subgraph Masters
        ERP[(ERP<br/>product, price,<br/>store master)]
        TGT[/Targets<br/>monthly sheet/]
    end

    LAND[(Landing zone<br/>store_id / business_date)]
    CTRL[(Control table<br/>expected vs received,<br/>row count, totals)]
    ORCH[Orchestrator<br/>Airflow or similar]

    subgraph WH["Warehouse or lakehouse"]
        BRZ[Bronze<br/>raw lines, file name,<br/>load time]
        SLV[Silver<br/>typed, deduped,<br/>returns linked]
        GLD[Gold<br/>fact_sales_line,<br/>fact_store_category_daily,<br/>dimensions]
    end

    BI[BI tool<br/>Power BI or similar<br/>row-level security]
    ALERT[Alerts<br/>missing stores,<br/>failed checks]

    POS --> LAND
    ERP --> BRZ
    TGT --> BRZ
    LAND --> BRZ
    LAND --> CTRL
    ORCH -.runs.-> BRZ
    ORCH -.checks.-> CTRL
    BRZ --> SLV --> GLD --> BI
    CTRL --> ALERT
    CTRL --> GLD
```

### 4. Ingestion and the control table

- Stores upload to `landing/pos/store_id=S0457/business_date=2026-12-23/` over SFTP or an upload API. A file arrival event or a sensor in the orchestrator picks it up.
- The control table `ops_store_load_status` has one row per store and business date: expected (yes or no, based on the store calendar, since some stores are closed on certain days), received time, file name, trailer row count, trailer total, loaded row count, loaded total, and status.
- A file whose loaded count or total does not match its trailer is rejected and the store's IT contact is alerted.
- Product, price and store masters come from the ERP every night, so the facts can be joined to the right versions.

### 5. Data model in Gold

| Table | Grain | Notes |
|---|---|---|
| `fact_sales_line` | One bill line | Quantity, gross amount, discount, taxable value, CGST, SGST, IGST, net amount. Returns are negative lines with a link to the original bill |
| `fact_store_category_daily` | Store, category, day | Pre-aggregated for the dashboard |
| `fact_store_target_monthly` | Store, month | Targets, compared at month level or spread across days by a rule |
| `dim_date` | Day | Financial year (April to March), week, festival flags, same-day-last-year key |
| `dim_store` | Store version | SCD Type 2: region, format, size band, manager |
| `dim_product` | Product version | SCD Type 2 for category and brand changes |
| `dim_promotion` | Promotion | Offer type, start and end dates |

The same-day-last-year key in `dim_date` matters in India because festivals move: Diwali 2026 should be compared with Diwali 2025, not with the same calendar date.

### 6. Daily schedule

| Time (IST) | Step |
|---|---|
| 10 PM to 1 AM | Files arrive; each store is loaded to Bronze as it arrives |
| 1:00 AM | Silver for all arrived stores |
| 2:30 AM | Gold facts and aggregates |
| 3:30 AM | Reconciliation and data quality checks |
| 4:00 AM | Cutoff: publish with completeness flag, refresh BI |
| 4:00 AM to 7:00 AM | Buffer for one full rerun if something fails |

Loading each store as it arrives spreads the work and means a single late store does not hold up the other 499.

### 7. Storage and compute choices

| Option | Fits when |
|---|---|
| Cloud warehouse with dbt for transformations | SQL-first team, mostly structured data, BI is the main consumer |
| Lakehouse (Delta Lake or Iceberg) with Spark or SQL | The company also lands files, logs or ML data and wants one platform |

Both work at this size. Transformations as dbt models or SQL jobs, run by an orchestrator such as Airflow, with tests on keys and totals.

### 8. Failures, late data and reprocessing

- **Store file missing at cutoff.** Publish anyway, and show "498 of 500 stores reported, missing: S0112 Madurai, S0347 Guwahati" on the dashboard. Leadership prefers a clear partial number over no number. Alert the regional IT team.
- **Late store arrives at 10 AM.** The arrival triggers a load for that store and business date only. Silver and Gold for that date are rebuilt for that store, and the daily aggregate for that date is refreshed. The BI refresh picks it up. The control table changes the status to "loaded late".
- **File sent twice, or corrected and resent.** Loads are idempotent per store and business date: delete and insert (or `MERGE`, or partition overwrite) for that store and date, never append. Keep the earlier file in Bronze with a version number for audit.
- **Returns for an old bill.** The return is a new line on the return date, with a link to the original bill. Sales reports count it on the return date (as finance usually does), and product return-rate analysis uses the link to the original sale.
- **Wrong master data.** A product mapped to the wrong category is fixed in the ERP; the SCD Type 2 load creates a new version, and if the business wants history restated, the facts for the affected dates are re-keyed in a controlled backfill.
- **Pipeline bug.** Bronze keeps raw lines, so fix the logic and rebuild Silver and Gold for the date range, one date at a time or in parallel, without touching today's run.
- **Checks before publishing.** Total sales per store matches the trailer, no negative quantities except returns, no unknown product keys above a small threshold, and today's total within an expected range of the same weekday last year.

### 9. Security

Row-level security by store and region in the BI tool or the warehouse. Customer phone numbers from loyalty programmes are masked for everyone except the CRM team.

## Follow-ups they ask

- **Management now wants hourly sales during Diwali week. What changes?** Move from end-of-day files to CDC or micro-batch uploads from the POS every 15 minutes, load them into the same Bronze tables, and refresh a small intraday aggregate. The daily close stays as the official number.
- **How would you add daily stock levels?** A periodic snapshot fact at store, product, day. That is 500 stores x 30,000 products = 15 million rows a day, five times the sales lines, so it needs care: store only products with stock or movement, and cluster by date and store.
- **Why not let the BI tool query the POS databases directly?** 500 separate systems, no history, no single definition of net sales, and load on systems that run the billing counters.
- **How do you compare a store that opened this year with last year?** Flag like-for-like stores in `dim_store` (open for the full comparison period) and report like-for-like growth separately from total growth.
- **How do you keep the numbers aligned with finance?** Reconcile daily totals with the ERP's sales postings and publish a variance report; agree one definition of net sales (after discounts and returns, before or after GST) in the Gold layer.

## Common mistakes

- Waiting for all 500 stores before loading anything, so one late store delays the whole dashboard.
- Appending files on every run, so a resent file doubles a store's sales.
- Partitioning by store and date, creating hundreds of tiny files a day.
- Comparing with the same calendar date last year and getting festival comparisons wrong.
- Ignoring returns, or deleting the original sale when a return arrives.
- No control totals, so a half-uploaded file looks like a bad sales day.

## Related questions

- [How do you approach a data engineering system design round?](sd-0001-how-to-approach-data-system-design-round.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)
- [What is the grain of a fact table, and why declare it first?](../data-modeling/dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)

---

**Darunz** · Darun N · Chennai
