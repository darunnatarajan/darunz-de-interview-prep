---
id: wl-0002
title: "Medallion architecture: what goes in Bronze, Silver and Gold?"
topic: warehousing-lakehouse/medallion-architecture
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, system-design, scenario]
platforms: [databricks, delta-lake, spark, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Medallion architecture: what goes in Bronze, Silver and Gold?

## Question

Explain the medallion architecture. What exactly goes into the Bronze, Silver and Gold layers, and why split data into layers at all?

## 30-second answer

Medallion is a way to organize lakehouse tables by how refined the data is. Bronze holds the raw data as it arrived, append only, with metadata like the source file and load time, so I can always replay from it. Silver holds cleaned data: correct types, duplicates removed, bad records quarantined, keys standardized, one trusted table per business entity. Gold holds business-ready tables such as facts, dimensions and aggregates that dashboards and ML read. Splitting it this way means a bug in my cleaning logic never costs me the raw data, each layer has one job, and different users read the layer that fits them.

## Full answer

| | Bronze | Silver | Gold |
|---|---|---|---|
| Purpose | Keep a faithful copy of the source | Make the data correct and consistent | Make the data useful for a business need |
| Shape | Same as source, often loosely typed | Cleaned, typed, one row per entity or event | Facts, dimensions, aggregates, feature tables |
| Writes | Append only | Merge or overwrite by key | Merge, overwrite or rebuild |
| Quality | None applied, only captured | Checks enforced, bad rows quarantined | Business rules and metric definitions |
| Who reads it | Data engineers | Data engineers, data scientists, analysts exploring | BI tools, analysts, ML features, APIs |
| Extra columns | Source file, ingest time, batch id | Load time, data quality flags | Business keys, surrogate keys |

### Why layers help

- **Replay.** If Silver logic was wrong for a month, rebuild Silver from Bronze. If the raw data was never kept, it may be gone from the source.
- **Debugging.** When a dashboard number looks wrong, you can trace it back layer by layer to the exact raw record.
- **Separation of concerns.** Ingestion, cleaning and business logic are different jobs, often owned by different people.
- **Reuse.** Many Gold tables can be built from one clean Silver table, so cleaning is done once.

### Example: UPI payment events

Bronze, as it arrived (all fields kept as strings, plus load metadata):

| payload_txn_id | payload_amount | payload_status | payload_event_ts | _source_file | _ingested_at |
|---|---|---|---|---|---|
| T1 | 250.00 | PENDING | 2026-12-10 09:00:01 | f1.json | 2026-12-10 09:05:00 |
| T1 | 250.00 | SUCCESS | 2026-12-10 09:00:04 | f2.json | 2026-12-10 09:10:00 |
| T2 | 1200 | SUCCESS | 2026-12-10 09:02:00 | f2.json | 2026-12-10 09:10:00 |
| T2 | 1200 | SUCCESS | 2026-12-10 09:02:00 | f3.json | 2026-12-10 09:15:00 |
| T3 | abc | SUCCESS | 2026-12-10 09:03:00 | f3.json | 2026-12-10 09:15:00 |

T1 has a status update, T2 arrived twice and T3 has a bad amount.

Silver: cast types, keep the latest event per transaction, and keep bad rows out:

```sql
CREATE TABLE silver_upi_payments AS
WITH typed AS (
    SELECT payload_txn_id                 AS txn_id,
           CAST(payload_amount AS REAL)   AS amount_inr,
           UPPER(TRIM(payload_status))    AS status,
           payload_event_ts               AS event_ts,
           ROW_NUMBER() OVER (
               PARTITION BY payload_txn_id
               ORDER BY payload_event_ts DESC, _ingested_at DESC
           )                              AS rn
    FROM bronze_upi_payments
    WHERE payload_amount GLOB '[0-9]*'    -- rows that fail go to a quarantine table
)
SELECT txn_id, amount_inr, status, event_ts
FROM typed
WHERE rn = 1;
```

| txn_id | amount_inr | status | event_ts |
|---|---|---|---|
| T1 | 250.0 | SUCCESS | 2026-12-10 09:00:04 |
| T2 | 1200.0 | SUCCESS | 2026-12-10 09:02:00 |

`GLOB` is SQLite syntax used here so the example runs. In Spark SQL the check would be `try_cast(payload_amount AS DECIMAL(12,2)) IS NOT NULL`. In a real pipeline the Silver step is incremental and uses `MERGE` on `txn_id` rather than rebuilding the table.

Gold: a daily summary for the finance dashboard:

```sql
SELECT DATE(event_ts)   AS txn_date,
       COUNT(*)          AS success_txns,
       SUM(amount_inr)   AS success_amount_inr
FROM silver_upi_payments
WHERE status = 'SUCCESS'
GROUP BY DATE(event_ts);
```

| txn_date | success_txns | success_amount_inr |
|---|---|---|
| 2026-12-10 | 2 | 1450.0 |

Both queries were tested in SQLite.

### It is a pattern, not a rule

- Some teams add a raw landing zone before Bronze, or split Gold into a modeled layer and a reporting layer.
- Gold is not always aggregated. A star schema at detail grain is a very common Gold layer.
- Name the layers whatever your team uses (raw, cleansed, curated). What matters is that each has a clear contract.

## Follow-ups they ask

- **Where do data quality checks go?** Capture problems in Bronze without dropping anything. Enforce checks when writing Silver, and send failing rows to a quarantine table with the reason, so they can be fixed and replayed.
- **How do you handle PII?** Restrict access to Bronze. Mask, hash or tokenize personal data such as phone numbers when writing Silver, and expose only what each Gold use needs.
- **Can you skip Bronze?** You can, but then a bug in cleaning may lose data you cannot get back from the source. Raw storage is cheap compared with that risk.
- **How long do you keep Bronze?** Long enough to replay realistic failures and meet audit rules. Set retention per source; very large sources may keep a shorter window.
- **Does medallion work for streaming?** Yes. Each layer can be a streaming table that reads incrementally from the one before.

## Common mistakes

- Cleaning or filtering data on the way into Bronze, which defeats the replay purpose.
- Letting dashboards read Silver or Bronze directly, so business logic gets copied into every report.
- Putting business metrics in Silver, which mixes cleaning and business rules.
- Deduplicating on the full row instead of the business key plus the latest event, which keeps both PENDING and SUCCESS for the same payment.

## Related questions

- [Data warehouse vs data lake vs lakehouse](wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Delta Lake: what does the transaction log give you?](wl-0004-delta-lake-transaction-log.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Design a dimensional model for a food delivery app](../data-modeling/dm-0006-dimensional-model-for-food-delivery-app.md)

---

**Darunz** · Darun N · Chennai
