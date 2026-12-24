---
id: sd-0002
title: Design a clickstream analytics platform for an e-commerce site
topic: system-design/clickstream-analytics
level: [3-5y, 5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, big-data-engineer, streaming-engineer, lakehouse-platform-engineer]
rounds: [system-design]
platforms: [kafka, spark, delta-lake, iceberg]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design a clickstream analytics platform for an e-commerce site

## Question

An Indian e-commerce site and app generate about 50 million click events a day: page views, searches, product views, add to cart, checkout steps and payments. The product team wants a live dashboard of active users and the conversion funnel, and analysts want daily funnel, search and product reports with three years of history. Design the platform, size it, and explain how it handles failures, late events and reprocessing.

## 30-second answer

The app and website send events in batches to a stateless collector, which writes them to a Kafka topic keyed by session id. A raw sink archives every event to object storage, and a Spark Structured Streaming job writes Bronze tables in Delta or Iceberg. Silver parses and validates the events, removes duplicates by event id, filters bots and builds sessions. Gold holds daily funnel, search and product tables for analysts, plus a one-minute aggregate table for the live dashboard. At 50 million events of about 1 KB, that is about 580 events per second on average, around 5,800 per second at sale peaks, and about 6 GB a day after compression, so a modest cluster handles it. Event time drives all reports, a watermark handles late events in streaming, and a nightly job recomputes the last three days so late mobile events are counted.

## Full answer

### 1. Clarify and list requirements

Questions to ask, with the answers assumed here:

- Live dashboard freshness: within 2 minutes.
- Daily reports: ready by 6 AM IST for the previous day.
- History: 3 years of event-level data, longer for daily aggregates.
- Accuracy: small differences are acceptable for the live view; daily numbers must be stable and explainable.
- Privacy: user ids and IP addresses are personal data. Analysts see a hashed user id, not phone numbers or emails.
- Peak events: big sale days and festival sales in the Diwali season bring traffic many times the normal level.

### 2. Back-of-envelope sizing

Assume an average event is 1 KB of JSON.

| Quantity | Math | Result |
|---|---|---|
| Average rate | 50,000,000 / 86,400 | about 579 events per second |
| Normal evening peak (5x) | 579 x 5 | about 2,900 events per second |
| Sale day peak (10x) | 579 x 10 | about 5,800 events per second |
| Peak throughput | 5,800 x 1 KB | about 5.8 MB per second |
| Raw data per day | 50,000,000 x 1 KB | 50 GB per day |
| Parquet per day (assume 8x compression) | 50 GB / 8 | about 6.25 GB per day |
| Event history for 1 year | 6.25 GB x 365 | about 2.3 TB |
| Event history for 3 years | 6.25 GB x 365 x 3 | about 6.8 TB |
| Kafka storage (7 days, replication 3, before compression) | 50 GB x 7 x 3 | about 1.05 TB |
| Sessions per day (assume 25 events per session) | 50,000,000 / 25 | 2,000,000 sessions |

What the numbers say:

- 5.8 MB per second is small for Kafka. With 12 partitions, each partition carries about 0.48 MB per second at sale peak, which leaves room to grow. The partition count also sets how many consumers can read in parallel.
- A one-minute micro-batch holds about 34,700 events, around 35 MB raw and about 4.3 MB as Parquet. Writing that every minute makes 1,440 small files a day per table, so you need compaction (auto-compaction or a scheduled `OPTIMIZE`), or a longer trigger for the Bronze to Silver step.
- 6.8 TB over three years is cheap on object storage. The cost to watch is compute, not storage.

### 3. Architecture

```mermaid
flowchart LR
    subgraph Clients
        WEB[Website<br/>JS tracker]
        APP[Android and iOS app<br/>SDK, batches events]
    end

    COL[Collector API<br/>stateless, autoscaled,<br/>validates and enriches]
    K[(Kafka topic<br/>clickstream.raw<br/>12 partitions,<br/>key = session_id)]
    DLQ[(Dead-letter topic<br/>bad events)]
    ARC[(Raw archive<br/>object storage,<br/>JSON by hour)]

    subgraph Lakehouse["Lakehouse on object storage (Delta or Iceberg)"]
        BRZ[Bronze<br/>raw event + ingest time]
        SLV[Silver<br/>parsed, deduped,<br/>bots removed, sessions]
        GLD[Gold<br/>daily funnel, search,<br/>product views]
        LIVE[Gold live<br/>1-minute aggregates]
    end

    SS[Spark Structured<br/>Streaming]
    BATCH[Nightly batch<br/>recompute last 3 days]
    SQL[SQL warehouse<br/>and BI dashboards]
    OLAP[(Optional OLAP store<br/>for sub-second slicing)]

    WEB --> COL
    APP --> COL
    COL --> K
    COL --> DLQ
    K --> ARC
    K --> SS --> BRZ --> SLV --> LIVE
    SLV --> BATCH --> GLD
    GLD --> SQL
    LIVE --> SQL
    LIVE -.-> OLAP
```

### 4. Each layer and why

1. **Client SDKs.** Buffer events on the device and send them in small batches with retries. Each event gets a client-generated `event_id` (a UUID), `event_time` from the device, `session_id`, `anonymous_id` and a schema version. The batches save battery and mobile data.
2. **Collector.** A stateless HTTP service behind a load balancer. It checks the schema, adds `received_at` (server time), geo from IP (then drops or truncates the IP), and writes to Kafka with acknowledgements from all in-sync replicas before replying success. Invalid events go to a dead-letter topic instead of being lost.
3. **Kafka.** Decouples the collector from processing, absorbs sale-day spikes and lets several consumers read the same events. Keying by `session_id` keeps one session's events in order within a partition. A managed service such as Amazon MSK, Confluent Cloud, Kinesis or Event Hubs works equally well. Retention of 7 days is the safety buffer if processing is down.
4. **Raw archive.** A sink connector writes every event to object storage as hourly files, independent of the Spark job. If a bug corrupts Bronze, you can rebuild from here even after Kafka retention has expired.
5. **Bronze.** A streaming job appends events as they arrive, with Kafka offset, partition and ingest time. Partitioned or clustered by `ingest_date`. Nothing is changed or dropped.
6. **Silver.** Parse JSON into typed columns, validate, drop exact duplicates by `event_id` within a watermark, flag bots (known user agents, impossible click rates), hash the user id, and keep `event_date` from event time. Clustered by `event_date` and `event_type`.
7. **Sessions.** A nightly batch job builds a `silver_sessions` table: a new session starts after 30 minutes of inactivity, with entry page, exit page, device, campaign source and whether the session reached each funnel step.
8. **Gold.** Daily tables such as `gold_funnel_daily` (date, platform, city tier, traffic source, sessions at each step), `gold_search_daily` (query, searches, clicks, zero-result rate) and `gold_product_daily` (product, views, add to carts, orders). These are small, a few hundred thousand rows a day at most.
9. **Live dashboard.** The streaming job also writes one-minute aggregates (active users, events by type, funnel counts) to a Gold live table. A SQL warehouse dashboard that refreshes every minute is enough for a handful of product managers. If hundreds of users need sub-second slicing by many dimensions, add a real-time OLAP store such as Apache Pinot, Apache Druid or ClickHouse fed from Kafka.

### 5. Storage and compute choices

| Need | Choice | Reason |
|---|---|---|
| Event buffer | Kafka or a managed equivalent | Handles spikes, replay, many consumers |
| Long-term storage | Object storage with Delta Lake or Iceberg | Cheap, open format, ACID writes, time travel, schema evolution |
| Stream processing | Spark Structured Streaming (Flink is an alternative) | Same engine for streaming and batch, team skills |
| Batch | Spark jobs on job or serverless compute | Sessionization and daily recompute |
| Serving | SQL warehouse plus BI tool; OLAP store only if needed | Simple first, add a specialised store when concurrency demands it |

### 6. Failures, late data and reprocessing

- **Collector or Kafka hiccups.** Clients retry with backoff and keep events on the device until they get a success. The collector only replies success after Kafka confirms the write.
- **Duplicates.** Retries mean at-least-once delivery. Silver dedupes on `event_id` with a watermark (for example 2 hours) in streaming, and the nightly batch dedupes again over the full day.
- **Streaming job failure.** Checkpoints store Kafka offsets. On restart the job continues from the last committed offset. With Delta or Iceberg transactions and the checkpoint together, Bronze writes are not duplicated.
- **Late events.** Mobile users in a metro tunnel or on a flight send events hours or days later. The live view uses a 2-hour watermark and ignores anything later. Daily Gold is partitioned by `event_date` from event time, and the nightly job recomputes the last 3 days of Gold from Silver, overwriting those partitions. Events more than 3 days late still land in Bronze and Silver, and a weekly job corrects older partitions. Track how many events arrive late per day to tune the window.
- **Reprocessing after a bug.** Bronze is immutable, so fix the code and rebuild Silver and Gold for the affected date range, writing with partition overwrite so the rerun is idempotent. Run backfills on separate compute so the daily job is not slowed.
- **Schema changes.** A schema registry or versioned event contracts with the app team. New optional fields are fine; breaking changes get a new event version, and Silver handles both.
- **Bad data.** Data quality checks on Silver: share of events with unknown type, missing session id, future timestamps. Alert when a new app release suddenly stops sending `add_to_cart`.

### 7. Cost and operations

- Compaction and clustering keep query cost down.
- Keep raw JSON in a cheaper storage tier after 90 days.
- Monitor end-to-end lag (event time to Gold live), Kafka consumer lag, late event share, and daily row counts per event type against the last four same weekdays.

## Follow-ups they ask

- **Why key Kafka by session id and not user id?** Session id spreads load evenly and keeps a session's events in order. Some users have huge activity (bots, resellers), which would create hot partitions if keyed by user.
- **How do you count unique users across days quickly?** Store approximate sketches such as HyperLogLog per day and merge them, or compute exact distinct counts in batch for official reports.
- **How do you handle a sale day with 20 times normal traffic?** Autoscale the collector, add Kafka partitions well before the sale (adding them changes which partition a key goes to, so do not do it mid-sale), raise streaming compute, and accept that the live view may lag a few minutes while Kafka buffers the spike.
- **How do you attribute an order to a marketing campaign?** Join the order event to the session's campaign fields in Silver, and define the attribution rule (last click within 7 days, for example) in one Gold table so every report uses the same rule.
- **A user asks to delete their data. What do you do?** Find their hashed ids, delete matching rows from Silver and Gold with a `DELETE` and then clean old files, and make sure the raw archive has a retention or deletion process too.

## Common mistakes

- Using `received_at` instead of event time for daily reports, so late mobile events land on the wrong day.
- No raw archive, so a Bronze bug after Kafka retention means lost data.
- Writing tiny files every few seconds and never compacting them.
- Building sessions in streaming with complex state when the business only needs daily session reports.
- Putting an OLAP store in the first version when a one-minute refreshed table would do.
- Keeping raw IP addresses and user emails in tables that every analyst can query.

## Related questions

- [How do you approach a data engineering system design round?](sd-0001-how-to-approach-data-system-design-round.md)
- [Design a data platform for a food delivery app that serves analysts and ML](sd-0005-design-food-delivery-data-platform-analytics-and-ml.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [The small files problem in Spark and how to fix it](../spark-pyspark/sp-0013-small-files-problem.md)

---

**Darunz** · Darun N · Chennai
