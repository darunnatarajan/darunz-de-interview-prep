---
id: sd-0005
title: Design a data platform for a food delivery app that serves analysts and ML
topic: system-design/data-platform
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, lakehouse-platform-engineer, streaming-engineer, genai-data-engineer]
rounds: [system-design, managerial]
platforms: [kafka, spark, delta-lake, airflow]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design a data platform for a food delivery app that serves analysts and ML

## Question

A food delivery app runs in 50 Indian cities with about 1.5 million orders a day. Analysts need reliable daily and intraday reports on orders, revenue, delivery times and riders. The ML team needs data to train and serve models such as delivery time (ETA) prediction, demand forecasting by zone, and rider assignment. Design one data platform that serves both. Size it, choose storage and compute, and explain failures, late data and reprocessing.

## 30-second answer

I would build one ingestion layer and one lakehouse, with two serving paths on top. CDC from the order, restaurant, rider and payment databases, plus app clickstream and rider GPS pings, flow through Kafka into Bronze tables in Delta or Iceberg. Silver holds cleaned, conformed entities that both teams share. For analysts, Gold is a dimensional model with an order fact that tracks milestones, served through a SQL warehouse and BI. For ML, feature pipelines write point-in-time correct features to an offline store for training, and the freshest features (restaurant prep time in the last 30 minutes, free riders in a zone) to a low-latency online store for serving. Serving logs come back into the lakehouse to monitor models and build the next training set. At about 528 million events and about 274 GB of raw data a day, roughly 34 GB compressed, the platform needs proper streaming and compaction, but not exotic tools. The keys are shared definitions, data contracts, event-time handling and the ability to replay from Bronze.

## Full answer

### 1. Clarify and list requirements

| Consumer | Needs | Freshness |
|---|---|---|
| Finance and leadership | Orders, GMV, commissions, refunds, matching the books | Daily, by 8 AM |
| City operations | Orders per zone, delivery times, riders online, cancellations | Every 1 to 5 minutes |
| Analysts | Ad hoc SQL on 2+ years of history | Daily, with intraday tables |
| ML training | Long history of orders, events and features, point-in-time correct | Daily batch |
| ML serving (ETA, assignment) | Current features per restaurant, zone and rider | Seconds |

Also: phone numbers and addresses are personal data; data stays in Indian cloud regions; the app team ships weekly releases, so event schemas change often.

### 2. Back-of-envelope sizing

Assumptions: 8 status events per order, 600,000 rider online hours a day with a GPS ping every 10 seconds, 300 million app clickstream events a day.

| Stream | Math | Events per day | Size each | Raw per day |
|---|---|---|---|---|
| Order status events | 1,500,000 x 8 | 12,000,000 | 1 KB | 12 GB |
| Rider GPS pings | 600,000 hours x 360 pings | 216,000,000 | 100 bytes | 21.6 GB |
| App clickstream | assumed | 300,000,000 | 800 bytes | 240 GB |
| Total | | 528,000,000 | | 273.6 GB |

| Quantity | Math | Result |
|---|---|---|
| Average event rate | 528,000,000 / 86,400 | about 6,100 events per second |
| Dinner peak (3x) | 6,111 x 3 | about 18,300 events per second |
| Compressed per day (assume 8x) | 273.6 GB / 8 | about 34 GB |
| Per year | 34.2 GB x 365 | about 12.5 TB |
| Orders per second, average | 1,500,000 / 86,400 | about 17 |
| Orders per second, dinner peak (4x) | 17.4 x 4 | about 70 |
| Orders per rider online hour | 1,500,000 / 600,000 | 2.5 (a sanity check that the assumptions fit together) |
| Online feature reads at peak | 2,000 restaurant listing loads per second x 20 restaurants each | 40,000 lookups per second |

What the numbers say:

- Clickstream is about 88 percent of raw volume (240 of 273.6 GB). Its retention and sampling policy drives storage cost more than anything else.
- Orders are only about 70 per second at peak. The order data is small but the most important to get exactly right.
- 40,000 feature lookups per second is an online serving problem: it needs a key-value store, and lookups should be batched per page (2,000 batched calls per second) rather than sent one by one.

### 3. Architecture

```mermaid
flowchart LR
    subgraph Sources
        ODB[(Order, restaurant,<br/>rider, payment DBs)]
        APP[Customer app<br/>clickstream]
        RID[Rider app<br/>GPS pings, status]
    end

    CDC[CDC connectors<br/>for example Debezium]
    K[(Kafka<br/>one topic per<br/>event type)]

    subgraph Lake["Lakehouse: Delta or Iceberg on object storage, with a catalog"]
        BRZ[Bronze<br/>raw, append-only]
        SLV[Silver<br/>conformed entities:<br/>orders, order_events,<br/>riders, restaurants, sessions]
        GLD[Gold for analysts<br/>fact_order, fact_order_item,<br/>fact_rider_daily, dims]
        OFF[Offline feature tables<br/>point-in-time correct]
        LOGS[Prediction logs<br/>features + outputs]
    end

    STR[Streaming jobs<br/>Spark or Flink]
    BAT[Batch jobs<br/>Spark, SQL, dbt,<br/>run by Airflow]
    ONL[(Online feature store<br/>key-value)]
    OPS[Ops dashboards<br/>1 to 5 min]
    WH[SQL warehouse<br/>and BI]
    TRN[Model training<br/>and registry]
    SRV[Model serving<br/>ETA, assignment]

    ODB --> CDC --> K
    APP --> K
    RID --> K
    K --> STR
    STR --> BRZ
    STR --> ONL
    STR --> OPS
    BRZ --> BAT --> SLV
    SLV --> BAT
    BAT --> GLD --> WH
    BAT --> OFF --> TRN --> SRV
    OFF -.materialise.-> ONL
    ONL --> SRV
    SRV --> LOGS
    LOGS --> TRN
```

### 4. Layers and who owns what

1. **Ingestion.** CDC captures every insert, update and delete from the operational databases without loading them with heavy queries. The apps send events to collectors that write to Kafka. Each topic has a registered schema and an owner.
2. **Bronze.** Raw events and CDC records with Kafka metadata, partitioned or clustered by ingest date. Never modified. This is the replay source.
3. **Silver, the shared layer.** One cleaned, deduplicated, conformed version of each entity: `orders` (current state from CDC merges), `order_events` (every status change with event time), `riders`, `restaurants`, `menu_items`, `zones`, `sessions`, `rider_locations` (deduped, map-matched to zones). Both analysts and ML build from here, so "an order", "a delivered order" and "delivery time" mean the same thing everywhere.
4. **Gold for analysts.** A dimensional model: an accumulating snapshot `fact_order` with milestone timestamps, `fact_order_item`, `fact_rider_daily`, and conformed dimensions for date, time of day, zone, restaurant and rider. Plus small intraday aggregate tables for city ops.
5. **Features for ML.**
   - **Batch features**, recomputed daily: a restaurant's average prep time by hour of week over 90 days, a customer's order frequency, a zone's demand by weekday and hour.
   - **Streaming features**, updated every few seconds: open orders per restaurant, prep time over the last 30 minutes, riders free in each zone, rain or surge flags.
   - Each feature is defined once, in code, with its entity key and timestamp. The offline store keeps the full history for training. The online store keeps only the latest value per key.
6. **Serving and feedback.** The ETA service reads features from the online store, predicts and logs the features it actually used and its prediction. Those logs plus the actual delivery time become the next training set and the source for drift monitoring.

### 5. Storage and compute choices

| Need | Choice | Reason |
|---|---|---|
| Event backbone | Kafka or a managed equivalent | Handles dinner peaks, replay, many consumers |
| Lake storage | Object storage with Delta Lake or Iceberg | One copy for analysts and ML, ACID merges for CDC, time travel |
| Streaming | Spark Structured Streaming or Flink | Event-time windows, state, checkpoints |
| Batch | Spark and SQL (dbt for Gold models), scheduled by Airflow or a similar orchestrator | Mature, testable, team skills |
| Analyst serving | SQL warehouse engine on the lakehouse, or a cloud warehouse fed from Gold | Concurrency for many analysts and dashboards |
| Online features | Key-value store such as Redis, Cassandra or DynamoDB, or a feature store product that manages one (Feast is an open-source option) | Millisecond reads at tens of thousands per second |
| Governance | A catalog with lineage, access control, column masks for PII | One place to control who sees what |

### 6. Failures, late data and reprocessing

- **CDC connector down.** The database keeps its change log (binlog or WAL) for a limited time. Monitor connector lag and set log retention longer than your recovery time. If the gap is too long, take a fresh snapshot of the table and resume CDC.
- **Duplicate and out-of-order events.** CDC and app events are at least once. Silver merges by primary key and a version or log position, so an older update never overwrites a newer one. Order milestones are filled only from their own events, so a "delivered" event that arrives before "picked up" still lands correctly.
- **Late events.** Rider apps lose network in basements and lifts and send pings later. Streaming features use event time with a short watermark, because serving needs the current picture. Daily Gold and offline features are recomputed for the last 2 to 3 days each night, so late data is counted in reports and training data.
- **Ratings and refunds that arrive later.** They are separate facts linked by order id, so they never force an update of a closed day's order totals. Finance reports refunds on the refund date.
- **Reprocessing.** Bronze is immutable. For a logic fix, rebuild Silver, Gold and features for a date range with partition overwrite, on separate compute from the daily jobs. For a new ML feature, backfill its history from Silver with point-in-time logic so it can be used in training at once.
- **Online store loss.** Rebuild it by materialising the latest values from the offline feature tables, then let streaming jobs take over. The ETA service falls back to batch-only features or a simple default model while this happens.
- **Training and serving skew.** The same feature code feeds both stores, and logged serving features are compared with offline values for the same keys and times. A mismatch alert catches bugs before they hurt predictions.
- **Schema changes from the app.** Data contracts per event type: additive changes pass, breaking changes need a new version. Contract tests run in the app team's CI, so a release that drops a field fails before it reaches production.

### 7. Cost and operations

- Keep raw clickstream for 90 days in Bronze and in a cheaper tier after that, while sessions and aggregates are kept for years.
- Compact streaming tables and cluster Silver and Gold by date and city.
- Track freshness and quality per table, and publish them where analysts can see them.
- Tag compute by team (analytics, ML, ops) so cost can be shown back to each.

## Follow-ups they ask

- **Why not give ML its own copy of the data?** Two copies drift apart, and then the ETA model learns a different "delivery time" from the one in the dashboard. Shared Silver with separate Gold and feature layers keeps one truth and still lets each side move fast.
- **What is point-in-time correctness?** When building a training row for an order placed at 8:05 PM, use each feature's value as it was just before 8:05 PM, not today's value. Otherwise the model learns from the future and does worse in production.
- **How do you serve analysts and city ops from the same data?** Ops dashboards read small intraday tables or the streaming aggregates; analysts query Gold. Both come from the same Silver, so the numbers agree once the day closes.
- **Where would a GenAI support bot fit?** It needs order status and policy documents. Order status comes from an API over the operational store or the online store, not the lakehouse; policies go through a RAG indexing pipeline with its own freshness checks.
- **What would you build first?** CDC for orders into Bronze and Silver, the order fact for analysts, and one ML feature set for ETA. That proves the shared layer before adding clickstream and more models.

## Common mistakes

- Building separate pipelines for analytics and ML from the raw sources, so definitions differ.
- Training on today's feature values joined to old orders (feature leakage).
- Serving ML features from the lakehouse with second-level query latency instead of an online store.
- Keeping all raw clickstream forever on hot storage.
- No contracts with the app team, so a release silently breaks a pipeline.
- Using processing time for delivery time calculations, so delayed events distort averages.

## Related questions

- [How do you approach a data engineering system design round?](sd-0001-how-to-approach-data-system-design-round.md)
- [Design a dimensional model for a food delivery app](../data-modeling/dm-0006-dimensional-model-for-food-delivery-app.md)
- [Design a clickstream analytics platform for an e-commerce site](sd-0002-design-clickstream-analytics-platform.md)
- [Change data capture: log-based vs query-based vs triggers](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)
- [Backfill a year of history without breaking the daily job](../etl-elt-pipelines/etl-0006-backfill-a-year-without-breaking-daily-job.md)
- [What is a RAG pipeline, and what does a data engineer own in it?](../genai-data/gen-0001-rag-pipeline-and-data-engineer-role.md)

---

**Darunz** · Darun N · Chennai
