---
id: gcp-0005
title: Design a GCP batch and streaming data pipeline end to end
topic: gcp/pipeline-design
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, gcp-data-engineer, streaming-engineer]
rounds: [system-design, scenario, managerial]
platforms: [bigquery, dataflow, airflow]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design a GCP batch and streaming data pipeline end to end

## Question

A quick-commerce company in India (10-minute grocery delivery in 15 cities) wants two things on GCP: a live operations view of orders per dark store per minute, updated within a minute, and a daily finance and merchandising mart by 6 AM. Data comes from app events, a product catalogue file that suppliers drop daily, and the payments team's daily settlement file. Design the pipeline using Cloud Storage, Pub/Sub, Dataflow, BigQuery and Cloud Composer, and draw it.

## 30-second answer

I would run two paths into one BigQuery warehouse. The streaming path: the app publishes order events to Pub/Sub, a Dataflow streaming pipeline parses, validates, windows by event time and writes per-minute aggregates and clean events to BigQuery, while a BigQuery subscription keeps every raw event for replay. The batch path: supplier and settlement files land in a Cloud Storage landing bucket, and a Cloud Composer DAG loads them into raw tables, runs SQL transforms into staging and mart datasets, checks data quality and reconciles payments with orders. BigQuery tables are partitioned by date and clustered by store and city. Dashboards read the marts. Around it: IAM and policy tags for PII, dead-letter topics, monitoring on Pub/Sub backlog and Dataflow lag, and CI/CD for the code.

## Full answer

**Step 1. Clarify requirements (say these out loud)**

- Volume: about 1.5 million orders a day, peaks of about 300 events per second at 7 PM and during festival sales.
- Freshness: live view within 1 minute; finance mart by 6 AM IST.
- Correctness: finance numbers must match settlement to the rupee; live view can be approximate but should not double count.
- Late data: app events can be minutes late when riders lose network; settlement files can be a day late.
- PII: customer phone and address must be hidden from most analysts.

**Step 2. Architecture**

```mermaid
flowchart LR
    subgraph Sources
        APP[Mobile app and<br/>order service]
        SUP[/Supplier catalogue<br/>CSV daily/]
        SET[/Payment settlement<br/>file daily/]
    end

    subgraph Stream["Streaming path"]
        PS[[Pub/Sub topic<br/>order-events]]
        DLQ[[Dead-letter topic]]
        DF[Dataflow streaming<br/>parse, validate,<br/>1-min windows]
    end

    subgraph Batch["Batch path"]
        GCS[(Cloud Storage<br/>landing bucket)]
        COMP[Cloud Composer<br/>daily DAG]
    end

    subgraph BQ["BigQuery"]
        RAW[raw dataset<br/>raw events, raw files]
        STG[staging dataset<br/>cleaned, deduped]
        LIVE[live dataset<br/>orders_per_store_minute]
        MART[mart dataset<br/>fact_orders, fact_payments,<br/>dim_store, dim_product]
    end

    DASH[Dashboards<br/>ops live view,<br/>finance mart]
    MON[Cloud Monitoring<br/>backlog, lag, DAG SLA alerts]

    APP --> PS
    PS --> DF
    PS -- BigQuery subscription --> RAW
    DF --> LIVE
    DF --> STG
    DF -.bad records.-> DLQ
    SUP --> GCS
    SET --> GCS
    GCS --> COMP
    COMP -- load jobs --> RAW
    COMP -- SQL transforms --> STG
    STG --> MART
    LIVE --> DASH
    MART --> DASH
    PS -.metrics.-> MON
    DF -.metrics.-> MON
    COMP -.metrics.-> MON
```

**Step 3. Streaming path**

1. **Pub/Sub.** Topic `order-events`, with a schema attached so bad payloads are rejected at publish. Each event carries `event_id`, `order_id`, `store_id`, `event_time`, `status`, `amount_inr`.
2. **Raw copy.** A BigQuery subscription writes every message into `raw.order_events`, partitioned by ingestion date. This is the replay source if the Dataflow logic changes.
3. **Dataflow streaming job.**
   - Reads from its own pull subscription, using `event_time` from the payload as the element timestamp.
   - Validates; records that fail parsing go to a dead-letter output (a topic or an error table) with the error reason.
   - Writes clean events to `staging.order_events` (dedup later by `event_id`).
   - Applies 1-minute fixed windows per `store_id` with a few minutes of allowed lateness, and writes counts and GMV to `live.orders_per_store_minute`.
   - Writes to BigQuery with the Storage Write API through BigQueryIO.
4. **Duplicates.** Pub/Sub is at-least-once and the app may resend. The live table is keyed by `store_id` and `window_start`, and late or repeated firings are handled by reading the latest row per key in a view. The staging table is deduped by `event_id` in the batch path.

**Step 4. Batch path**

1. Suppliers and the payments team drop files into `gs://<landing-bucket>/<source>/dt=YYYY-MM-DD/`. Access is through separate service accounts with write-only rights to their own prefix.
2. A Composer (managed Apache Airflow) DAG runs at 1 AM IST: wait for the files, load them to `raw` with BigQuery load jobs, then run SQL transforms (or Dataform or dbt models) into `staging` and `mart`.
3. `MERGE` statements by business key so a rerun for a date is safe.
4. Quality checks: row counts, non-null keys, total settlement amount equals total successful payments per day. If the check fails, the DAG stops before publishing the mart and alerts.
5. Move processed files to an archive prefix; lifecycle rules move old files to a colder storage class.

Short Composer DAG (Airflow 2 style, Google provider operators, not run here):

```python
from datetime import datetime
from airflow import DAG
from airflow.providers.google.cloud.transfers.gcs_to_bigquery import GCSToBigQueryOperator
from airflow.providers.google.cloud.operators.bigquery import BigQueryInsertJobOperator

with DAG(
    dag_id="daily_finance_mart",
    start_date=datetime(2026, 12, 1),
    schedule="30 19 * * *",          # 19:30 UTC = 1:00 AM IST
    catchup=False,
) as dag:

    load_settlement = GCSToBigQueryOperator(
        task_id="load_settlement",
        bucket="landing-bucket",
        source_objects=["settlement/dt={{ ds }}/*.csv"],
        destination_project_dataset_table="my-project.raw.settlement${{ ds_nodash }}",
        source_format="CSV",
        skip_leading_rows=1,
        write_disposition="WRITE_TRUNCATE",
        autodetect=True,
    )

    build_fact_payments = BigQueryInsertJobOperator(
        task_id="build_fact_payments",
        configuration={
            "query": {
                "query": "CALL mart.build_fact_payments('{{ ds }}')",
                "useLegacySql": False,
            }
        },
    )

    load_settlement >> build_fact_payments
```

Writing to `raw.settlement${{ ds_nodash }}` with `WRITE_TRUNCATE` replaces only that day's partition, so a rerun is idempotent. In a real build I would give an explicit schema instead of `autodetect` for finance data.

**Step 5. BigQuery design**

- Datasets by layer: `raw`, `staging`, `live`, `mart`, each with its own access.
- Large tables partitioned by date and clustered by `city`, `store_id`; `require_partition_filter` on big fact tables.
- Policy tags on phone and address columns for column-level security; row-level access policies so a city manager sees only their city.
- Capacity: start on on-demand, move to an edition with a slot reservation once usage is steady; separate reservations for the Composer batch and for dashboards so one does not starve the other.

**Step 6. Reliability and operations**

- Alerts on Pub/Sub oldest unacked message age, Dataflow system lag and data freshness, DAG failures and SLA misses.
- Dead-letter topic or error table reviewed daily.
- Replay: re-run Dataflow logic or a batch backfill from `raw.order_events` for a date range.
- Updating the streaming job: deploy a compatible update in place, or drain and replace.

**Step 7. Security, DevOps and cost**

- Service accounts per component with least privilege; secrets in Secret Manager; no keys in code.
- Code in Git; Dataflow as Flex Templates built in CI; DAGs and SQL deployed by CI to dev, test and prod projects.
- Cost: Dataflow autoscaling with a max worker cap, Pub/Sub retention only as long as needed, BigQuery partition expiration on raw tables, and labels on jobs for cost reports.

**Trade-offs to mention**

- Dataflow for the live view vs only a BigQuery subscription plus scheduled SQL every minute: the second is simpler but gives weaker event-time and late-data handling.
- Composer vs simpler schedulers (BigQuery scheduled queries, Workflows): Composer is heavier and has a running cost, but handles many dependencies, sensors and retries well.
- Dataflow vs Dataproc: if the team already has PySpark jobs, Dataproc with Spark Structured Streaming is a valid choice.

Docs: https://docs.cloud.google.com/pubsub/docs/subscription-overview · https://docs.cloud.google.com/dataflow/docs/guides/streaming-modes · https://docs.cloud.google.com/bigquery/docs/partitioned-tables

## Follow-ups they ask

- **The live dashboard shows more orders than the finance mart. Why?** The live view counts events, may include duplicates and cancelled orders, and closes windows before late data arrives. Finance uses settled, deduped, reconciled data. Document both definitions.
- **Festival sale traffic is 10 times normal. What breaks first?** Usually Dataflow backlog and BigQuery slot contention. Dataflow autoscaling (with a high enough max workers), and a separate reservation or autoscaling slots for dashboards, handle it. Load test before the sale.
- **A bug in the Dataflow job wrote wrong counts for 3 hours. How do you fix it?** Fix and redeploy, then recompute those hours from `raw.order_events` with a batch query or batch run of the same pipeline, and overwrite the affected rows.
- **The settlement file arrives at 9 AM instead of 1 AM. What happens to the 6 AM SLA?** The sensor waits up to a timeout, the DAG alerts, and the mart publishes with yesterday's settlement marked as pending, or waits, as agreed with finance in advance.
- **How would you add CDC from the orders database?** Use a CDC tool such as Datastream into BigQuery or Cloud Storage, or Debezium into Kafka or Pub/Sub, and merge changes into staging by key.

## Common mistakes

- Drawing only boxes and not stating freshness, volume and correctness requirements first.
- Using processing time for the live windows, so delayed events land in the wrong minute.
- No raw copy of events, so a logic bug cannot be replayed.
- Running batch loads that append on rerun, which doubles finance numbers.
- One shared service account with owner rights for everything.

## Related questions

- [BigQuery architecture basics and how its cost works](gcp-0001-bigquery-architecture-and-cost.md)
- [BigQuery partitioning vs clustering, and how to cut scanned bytes](gcp-0002-bigquery-partitioning-vs-clustering.md)
- [Dataflow and Apache Beam: PCollections, transforms, windowing, and Dataflow vs Dataproc](gcp-0003-dataflow-apache-beam-vs-dataproc.md)
- [Pub/Sub basics and how it compares to Kafka](gcp-0004-pubsub-basics-vs-kafka.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)
- [Airflow basics: DAG, task, operator, sensor and scheduler](../orchestration/orc-0001-airflow-dag-task-operator-sensor-scheduler.md)

---

**Darunz** · Darun N · Chennai
