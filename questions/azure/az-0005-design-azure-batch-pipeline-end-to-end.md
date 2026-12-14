---
id: az-0005
title: Design an Azure batch data pipeline end to end
topic: azure/pipeline-design
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, azure-data-engineer, lakehouse-platform-engineer]
rounds: [system-design, scenario, managerial]
platforms: [azure-data-factory, adls, databricks, delta-lake, power-bi, sql-server]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Design an Azure batch data pipeline end to end

## Question

A retail chain with 400 stores across India wants a daily sales dashboard in Power BI by 7 AM. Data comes from an on-premises SQL Server (orders, customers), a product master as CSV files on SFTP, and a REST API for store targets. Design the batch pipeline on Azure end to end, and draw it.

## 30-second answer

I would land raw data in ADLS Gen2 with Azure Data Factory: a self-hosted integration runtime for the on-premises SQL Server with watermark-based incremental copies, plus SFTP and REST copies. Databricks then builds a medallion lakehouse in Delta: Bronze as raw history, Silver cleaned and merged by key, Gold as star-schema facts and dimensions. Everything is governed by Unity Catalog and orchestrated by one ADF pipeline or a Databricks Lakeflow Job. Power BI reads the Gold tables through a Databricks SQL warehouse, with incremental refresh. I add data quality checks, alerts, CI/CD and cost controls around it.

## Full answer

**Step 1. Clarify requirements (say these out loud)**

- Volume: about 2 million order lines a day, 5 years of history.
- Freshness: daily, ready by 7 AM IST; stores close by 11 PM.
- Changes: orders can be updated (returns) for up to 30 days, so loads must handle updates, not just inserts.
- Users: about 200 regional managers; row-level security by region.
- Compliance: customer phone numbers are PII and must be masked for most users.

**Step 2. Architecture**

```mermaid
flowchart LR
    subgraph Sources
        SQL[(On-prem SQL Server<br/>orders, customers)]
        SFTP[/SFTP CSV<br/>product master/]
        API[[REST API<br/>store targets]]
    end

    subgraph Ingest["Azure Data Factory"]
        SHIR[Self-hosted IR]
        COPY[Copy activities<br/>watermark incremental]
    end

    subgraph Lake["ADLS Gen2 + Unity Catalog"]
        RAW[raw / landing<br/>Parquet, CSV, JSON]
        BRZ[Bronze Delta<br/>append-only history]
        SLV[Silver Delta<br/>cleaned, deduped, MERGE by key]
        GLD[Gold Delta<br/>fact_sales, dim_store,<br/>dim_product, dim_date]
    end

    subgraph Compute["Azure Databricks"]
        JOB[Lakeflow Job<br/>Auto Loader, MERGE,<br/>quality checks]
        WH[Databricks SQL<br/>warehouse]
    end

    PBI[Power BI<br/>semantic model,<br/>incremental refresh, RLS]
    KV[(Azure Key Vault)]
    MON[Monitoring and alerts<br/>ADF + job alerts, Azure Monitor]

    SQL --> SHIR --> COPY
    SFTP --> COPY
    API --> COPY
    COPY --> RAW
    RAW --> JOB
    JOB --> BRZ --> SLV --> GLD
    GLD --> WH --> PBI
    KV -.secrets.-> COPY
    KV -.secrets.-> JOB
    COPY -.logs.-> MON
    JOB -.logs.-> MON
```

**Step 3. Each layer**

1. **Ingestion (ADF).** A metadata-driven pipeline: a control table lists each source table, its watermark column and target folder; Lookup plus ForEach runs one parameterised copy per table. On-prem SQL Server goes through a self-hosted integration runtime. SFTP and REST use their own connectors. Files land in `raw/<source>/<table>/load_date=YYYY-MM-DD/` as Parquet. Linked service secrets come from Key Vault, and ADF reaches ADLS with its managed identity.
2. **Bronze.** Auto Loader with `availableNow` reads new files from `raw` into Bronze Delta tables, adding load metadata (file name, load time). Bronze is append-only, so any day can be replayed.
3. **Silver.** Cast types, trim and standardise (city names, GST state codes), deduplicate, and `MERGE` by business key so returned orders update the existing rows. Data quality rules (non-null keys, positive amounts, valid store ids) run here; failing rows go to a quarantine table. A Lakeflow declarative pipeline with expectations is a good fit for this layer.
4. **Gold.** Star schema: `fact_sales` at order-line grain, `dim_store`, `dim_product` (SCD Type 2 for price and category history), `dim_date`, plus a small aggregated table for the main dashboard. Liquid clustering on `sale_date` and `store_id`.
5. **Serving.** A serverless Databricks SQL warehouse. Power BI semantic model in Import mode with incremental refresh on `sale_date`, so only recent days are refreshed. Row-level security by region in Power BI or Unity Catalog row filters; phone numbers masked with a column mask.

**Step 4. Orchestration and schedule**

- Option A: one ADF master pipeline: copy activities, then a Databricks Job activity, then a Power BI dataset refresh (through the REST API or a web activity), with failure paths that send alerts.
- Option B: ADF only lands data; a Databricks Lakeflow Job with a file arrival trigger or schedule runs Bronze to Gold and then triggers the Power BI refresh task.
- Timeline: copy starts 12:30 AM, transforms done by 3 AM, Power BI refresh at 4 AM, leaving buffer for one retry before 7 AM.

**Step 5. Reliability**

- Idempotent loads: watermarks move only on success; `MERGE` instead of blind appends; rerunning a day gives the same result.
- Retries with backoff on copy and job tasks; alerts to email or Teams on failure or SLA miss.
- Row-count and amount reconciliation between source and Gold each day, stored in an audit table.
- Backfill: a parameter for start and end date that reprocesses Bronze for that range.

**Step 6. Security and governance**

- Unity Catalog with separate `dev`, `test`, `prod` catalogs; grants to groups only.
- Managed identity via Access Connector for storage; no keys in code; Key Vault for other secrets.
- Private endpoints on ADLS and Key Vault, public access off.

**Step 7. DevOps and cost**

- Code in Git. Databricks jobs and pipelines deployed with Declarative Automation Bundles (formerly Databricks Asset Bundles); ADF published through its Git integration and ARM templates in Azure DevOps or GitHub Actions.
- Serverless or job compute for jobs, never all-purpose clusters; auto-stop on SQL warehouses; cost tracked with tags and billing system tables.

**Trade-offs to mention.** ADF is strong at connecting to many sources and on-prem networks, while Databricks is strong at transformations, so using each for its strength is common. If the team wants one tool, Lakeflow Connect or Databricks jobs can cover some ingestion. Microsoft Fabric is another option if the company is standardising on it.

## Follow-ups they ask

- **The 3 AM job failed. What happens to the 7 AM dashboard?** Alerts fire, the on-call person reruns from the failed task (repair run), and because loads are idempotent the rerun is safe. If it cannot finish, the dashboard shows yesterday's data with a clear "last refreshed" time.
- **How do you handle late-arriving orders from a store whose network was down?** Bronze takes them whenever they arrive; Silver `MERGE` and Gold rebuild for the affected dates; Power BI incremental refresh covers the last few days, not just yesterday.
- **Why not have Power BI query SQL Server directly?** It would load the operational database, slow down store billing, and give no history or single cleaned definition of sales.
- **How would this change for near real-time sales?** Replace daily copies with CDC into Event Hubs or Kafka, use streaming tables in Databricks, and use DirectQuery or a streaming-friendly serving layer for the live tiles.
- **How do you prove the numbers are right?** Daily reconciliation of row counts and total amount per store against the source, plus data quality metrics shown on an ops dashboard.

## Common mistakes

- Drawing boxes without stating volumes, freshness and update patterns first.
- Full reloads of the order table every night, which gets slower and costlier each month.
- No Bronze layer, so a bug in transformation logic cannot be fixed by replaying raw data.
- Storing secrets in ADF parameters or notebooks instead of Key Vault and managed identities.
- No monitoring or reconciliation, so wrong numbers are found by the business first.
- Power BI DirectQuery on huge fact tables without aggregations, leading to slow visuals and high cost.

## Related questions

- [Incremental load in Azure Data Factory with a watermark and Lookup](az-0003-adf-incremental-load-watermark.md)
- [Securely connect Databricks to ADLS Gen2](az-0002-secure-databricks-to-adls.md)
- [Lakeflow declarative pipelines (formerly DLT) with streaming tables, materialized views and expectations](../databricks/db-0006-lakeflow-declarative-pipelines-expectations.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
