---
id: aws-0006
title: Design an AWS batch data pipeline end to end
topic: aws/pipeline-design
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [system-design, scenario, managerial]
platforms: [s3, aws-glue, aws-emr, athena, redshift, airflow, spark, iceberg]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design an AWS batch data pipeline end to end

## Question

An online grocery company operating in 25 Indian cities wants a daily operations dashboard ready by 7 AM IST. Data comes from a PostgreSQL database on Amazon RDS (orders, customers), delivery partner CSV files sent over SFTP, and a REST API for city-level targets. Design the batch pipeline on AWS end to end, covering ingestion, storage, processing, catalog, serving, orchestration and security. Draw it.

## 30-second answer

I land everything in an S3 raw zone: incremental extracts from RDS with a Glue JDBC job (or AWS DMS for change data capture), SFTP files through AWS Transfer Family, and the API through a small Lambda. Glue Spark jobs (or EMR Serverless for heavier work) turn raw data into cleaned Silver tables and modelled Gold tables, stored as Parquet in Apache Iceberg format so I can `MERGE` updates. All tables are registered in the Glue Data Catalog, with Lake Formation for permissions. Athena serves ad hoc queries and Redshift Serverless serves the dashboard. Step Functions (or MWAA if the team uses Airflow) runs the whole chain with retries and alerts. IAM roles per job, KMS encryption and Secrets Manager keep it secure.

## Full answer

**Step 1. Clarify requirements (say these first)**

- Volume: about 1.5 million order lines a day, 3 years of history.
- Freshness: daily, ready by 7 AM IST; most stores close by 11 PM.
- Changes: orders change status and can be refunded for up to 14 days, so loads must handle updates.
- Users: about 150 city and ops managers, each sees only their cities.
- Compliance: customer phone numbers and addresses are PII.

**Step 2. Architecture**

```mermaid
flowchart LR
    subgraph Sources
        RDS[(Amazon RDS PostgreSQL<br/>orders, customers)]
        SFTP[/Partner CSV over SFTP/]
        API[[REST API<br/>city targets]]
    end

    subgraph Ingest
        GJDBC[Glue JDBC job<br/>watermark incremental<br/>or AWS DMS CDC]
        TF[AWS Transfer Family<br/>SFTP to S3]
        LMB[Lambda<br/>API pull]
    end

    subgraph Lake["S3 data lake + Glue Data Catalog + Lake Formation"]
        RAW[raw/<br/>as received]
        SLV[silver/<br/>Iceberg, cleaned, MERGE by key]
        GLD[gold/<br/>Iceberg star schema<br/>fact_orders, dim_customer,<br/>dim_city, dim_date]
    end

    subgraph Process
        GJOB[Glue Spark jobs<br/>or EMR Serverless]
        DQ[Glue Data Quality<br/>rules + quarantine]
    end

    subgraph Serve
        ATH[Athena<br/>ad hoc, workgroups]
        RS[Redshift Serverless<br/>dashboard tables]
        BI[BI tool<br/>QuickSight or Power BI]
    end

    ORCH[Step Functions or MWAA<br/>schedule, retries, alerts]
    SEC[(IAM roles, KMS,<br/>Secrets Manager)]
    MON[CloudWatch + SNS<br/>logs, alarms]

    RDS --> GJDBC --> RAW
    SFTP --> TF --> RAW
    API --> LMB --> RAW
    RAW --> GJOB --> SLV --> GJOB
    GJOB --> GLD
    GJOB --> DQ
    GLD --> ATH
    GLD --> RS --> BI
    ATH --> BI
    ORCH -.runs.-> GJDBC
    ORCH -.runs.-> GJOB
    ORCH -.runs.-> RS
    SEC -.secrets and keys.-> GJDBC
    SEC -.secrets and keys.-> GJOB
    GJOB -.logs.-> MON
    ORCH -.failures.-> MON
```

**Step 3. Each layer**

1. **Ingestion.**
   - RDS: a Glue JDBC job reads rows where `updated_at` is after the last saved watermark (kept in a small DynamoDB or control table), connecting through the VPC and reading the password from Secrets Manager. Prefer a read replica so the app database is not slowed. If deletes matter or volume grows, switch to AWS DMS writing CDC files to S3.
   - SFTP: AWS Transfer Family gives partners an SFTP endpoint that writes straight into `raw/partners/`.
   - API: a Lambda function calls the API, handles paging and retries, and writes JSON to `raw/targets/load_date=YYYY-MM-DD/`.
   - Raw is never changed, so any day can be replayed.
2. **Silver.** Glue Spark jobs cast types, trim and standardise city names, dedupe on business keys and `MERGE` into Iceberg tables, so a refund updates the existing order row. Glue Data Quality rules (non-null keys, positive amounts, known city codes) run here; failed rows go to a quarantine table and raise an alert.
3. **Gold.** A star schema at order-line grain: `fact_orders`, `dim_customer` (SCD Type 2 for city changes), `dim_city`, `dim_date`, plus a small daily summary per city for the main dashboard. Partition by `order_date`.
4. **Catalog and access.** All tables in the Glue Data Catalog. Lake Formation grants per database and table, with column-level filters to hide phone numbers from most users.
5. **Serving.** Athena for analysts and data checks, with workgroups and scan limits. Redshift Serverless loads the Gold tables each morning with `COPY` (or queries them through Spectrum), and the BI tool reads from Redshift. Row-level access per city is enforced in Redshift or in the BI tool.

**Step 4. Orchestration and schedule**

- Option A: AWS Step Functions with an EventBridge schedule at 12:30 AM IST: parallel ingestion branches, then Silver jobs, then Gold jobs, then Redshift load, then BI refresh. Each Glue step uses the synchronous integration so Step Functions waits for completion, with `Retry` and `Catch` blocks that publish to SNS.
- Option B: Amazon MWAA (managed Airflow) if the team already writes Airflow DAGs; use Glue, EMR Serverless and Redshift operators from the Amazon provider package.
- Timeline: ingestion by 1:30 AM, transforms by 3:30 AM, Redshift load and refresh by 4:30 AM, leaving time for one full retry before 7 AM.

**Step 5. Reliability**

- Idempotent steps: watermarks move only after success; `MERGE` instead of blind appends; Redshift loads into staging, then swap or merge in one transaction.
- Daily reconciliation: row counts and total `amount_inr` per city between RDS and Gold, written to an audit table and shown on an ops dashboard.
- Backfill: every job takes a start and end date, so a range can be reprocessed from raw.
- Alarms: CloudWatch alarms on job failure and on "Gold not updated by 5 AM", sent through SNS to email or chat.

**Step 6. Security and governance**

- One IAM role per job with access only to its prefixes; no access keys anywhere.
- S3 Block Public Access on, SSE-KMS encryption, bucket policies that require TLS.
- Secrets Manager for the RDS password and API key.
- Glue jobs and Redshift in private subnets, VPC endpoints for S3 and Glue.
- CloudTrail on for audit.

**Step 7. DevOps and cost**

- Infrastructure as code (CloudFormation, CDK or Terraform); Glue scripts in Git with CI that runs unit tests and deploys to dev, test and prod accounts.
- Right-size Glue workers, use Flex execution for non-urgent jobs, compact small files, lifecycle rules on raw and temp prefixes, Redshift Serverless max capacity and usage limits, Athena scan limits.

**Trade-offs to mention.** Glue is the least effort for standard Spark ETL. EMR gives more control and can be cheaper at large steady volume. Iceberg adds `MERGE` and time travel on S3, at the cost of table maintenance (compaction and snapshot expiry). If the team already uses Databricks or Snowflake on AWS, the processing and serving layers can move there while S3 stays the storage base.

## Follow-ups they ask

- **The Gold job failed at 3 AM. What happens to the 7 AM dashboard?** Step Functions retries, then alerts on-call. Because steps are idempotent, a rerun from the failed step is safe. If it still cannot finish, the dashboard shows yesterday's data with a clear "last updated" time.
- **Why not query RDS directly from the BI tool?** It would load the app database, give no history, and mix business logic into every report.
- **How do you capture hard deletes in RDS?** A watermark query cannot see deleted rows. Use DMS CDC, or soft deletes with a `deleted_at` column in the source.
- **How would you make this near real-time?** Replace the nightly JDBC extract with DMS or Debezium CDC into Kinesis or MSK, process with Flink or Spark Structured Streaming into Iceberg, and serve from Redshift with streaming ingestion or materialized views.
- **Step Functions or MWAA?** Step Functions is serverless and native for AWS service calls. MWAA suits teams that already have Airflow DAGs, need many operators or complex schedules, and accept running an environment all the time.

## Common mistakes

- Drawing services before stating volumes, freshness and update patterns.
- Full reloads of the orders table every night.
- No raw zone, so a bug in transformation logic cannot be fixed by replaying.
- Running crawlers on every run instead of defining schemas and partitions in code.
- One admin IAM role for every job.
- No reconciliation, so wrong numbers are found by business users first.

## Related questions

- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)
- [AWS Glue Data Catalog, crawlers, ETL jobs and job bookmarks](aws-0002-glue-catalog-crawlers-jobs-bookmarks.md)
- [Athena vs Redshift vs EMR: when to use which](aws-0003-athena-vs-redshift-vs-emr.md)
- [Airflow basics: DAG, task, operator, sensor and scheduler](../orchestration/orc-0001-airflow-dag-task-operator-sensor-scheduler.md)
- [Backfill a year of history without breaking the daily job](../etl-elt-pipelines/etl-0006-backfill-a-year-without-breaking-daily-job.md)

---

**Darunz** · Darun N · Chennai
