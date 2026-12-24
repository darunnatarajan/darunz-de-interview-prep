---
id: aws-0005
title: Kinesis Data Streams vs Amazon Data Firehose vs Amazon MSK
topic: aws/streaming-ingestion
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, aws-data-engineer, streaming-engineer]
rounds: [scenario, system-design]
platforms: [kinesis, kafka, s3, redshift]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Kinesis Data Streams vs Amazon Data Firehose vs Amazon MSK

## Question

A ride-hailing app in Bengaluru sends GPS pings and trip events from drivers' phones. One team wants the raw events in S3 as Parquet for analytics, another wants a fraud service that reacts within seconds, and a third team already runs Kafka on-premises. Compare Kinesis Data Streams, Amazon Data Firehose (earlier called Kinesis Data Firehose) and Amazon MSK, and say which you would use for each need.

## 30-second answer

Kinesis Data Streams is an AWS-native stream: producers write records into shards, data is kept for 24 hours by default and up to 365 days, and many consumers can read and replay it, so it suits the fraud service. Amazon Data Firehose is a serverless delivery service: it buffers records and writes them to S3, Redshift, OpenSearch, Iceberg tables and other destinations, and can convert JSON to Parquet on the way, so it suits the S3 analytics feed. It is not a replay store. Amazon MSK is managed Apache Kafka, best when a team already uses Kafka APIs, tools and skills. A common design is Data Streams or MSK as the backbone, with Firehose reading from it to land data in S3.

## Full answer

**Kinesis Data Streams**

- A stream has shards (provisioned mode) or scales capacity for you (on-demand mode).
- In provisioned mode, each shard takes up to 1 MB per second or 1,000 records per second of writes, and serves 2 MB per second of reads shared by standard consumers. Enhanced fan-out gives each registered consumer its own read throughput per shard.
- Records with the same partition key go to the same shard, in order. Use `trip_id` or `driver_id` as the partition key so events for one trip stay ordered.
- Retention: 24 hours by default, can be raised up to 365 days, at extra cost.
- Consumers: AWS Lambda, Kinesis Client Library apps, Amazon Managed Service for Apache Flink, Spark Structured Streaming, and Firehose.

**Amazon Data Firehose**

- Fully managed, no shards or consumers to run. You create a stream with a source and a destination.
- Sources: direct PUT from apps, or a Kinesis data stream or MSK topic.
- Buffers data by size and time, then delivers. This makes it near real-time (seconds to minutes), not instant.
- Optional steps on the way: Lambda transform, record format conversion from JSON to Parquet or ORC using a schema from the Glue Data Catalog, and dynamic partitioning into S3 prefixes based on fields in the data.
- Destinations include Amazon S3, Apache Iceberg tables, Amazon Redshift (it stages files in S3 and then runs `COPY`), OpenSearch, Splunk and HTTP endpoints.
- Failed records can be sent to an S3 error prefix.
- No replay: once delivered, the data is in the destination, not in Firehose.

**Amazon MSK**

- Managed Apache Kafka: AWS runs brokers and ZooKeeper or KRaft controllers; you pick broker sizes, storage and Kafka versions. MSK Serverless removes broker sizing.
- Topics and partitions instead of streams and shards; consumer groups; retention set by Kafka topic config.
- MSK Connect runs Kafka Connect connectors (for example a CDC source or an S3 sink).
- Best when apps already use the Kafka protocol, you need the Kafka ecosystem, or you are moving an existing Kafka platform to AWS.

**Comparison**

| | Kinesis Data Streams | Amazon Data Firehose | Amazon MSK |
|---|---|---|---|
| Role | Stream storage and replay | Buffered delivery to destinations | Managed Kafka |
| Ops effort | Low to medium (shard count or on-demand) | Lowest (serverless) | Medium to high (brokers, versions), lower on serverless |
| Latency | Sub-second to seconds | Seconds to minutes (buffering) | Sub-second to seconds |
| Replay | Yes, within retention | No | Yes, within topic retention |
| Ordering | Per shard (partition key) | Not a feature you rely on | Per partition (message key) |
| APIs | AWS SDK, KCL | AWS SDK, or reads from KDS or MSK | Kafka clients |
| Typical use | Real-time apps on AWS | Landing streams in S3, Redshift, OpenSearch | Kafka workloads, Kafka ecosystem |

**Design for the question**

```mermaid
flowchart LR
    APP[Driver app<br/>GPS + trip events] --> API[API Gateway or<br/>ingest service]
    API --> KDS[Kinesis Data Streams<br/>partition key = trip_id]
    KDS --> FRAUD[Fraud service<br/>Flink or Lambda]
    KDS --> FH[Amazon Data Firehose<br/>JSON to Parquet,<br/>dynamic partitioning]
    FH --> S3[(S3 raw/trips/<br/>event_date=.../hour=...)]
    S3 --> CAT[Glue Data Catalog] --> ATH[Athena / Redshift]
    ONPREM[On-prem Kafka] -.MirrorMaker 2.-> MSK[Amazon MSK]
    MSK -.optional.-> FH
```

- Fraud: Flink on Kinesis Data Streams, reacting in seconds, with replay if the fraud model is fixed and must reprocess.
- Analytics: Firehose reads the same stream and writes Parquet to S3 by hour, so Athena queries are cheap.
- Kafka team: MSK if they need Kafka; otherwise they can consume from Kinesis with the AWS SDK. Avoid running both backbones for the same events without a reason.

Docs: [Choosing an AWS application integration service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/application-integration-on-aws-how-to-choose.html), [Kinesis Data Streams retention](https://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html), [Firehose destination settings](https://docs.aws.amazon.com/firehose/latest/dev/create-destination.html)

## Follow-ups they ask

- **You get `ProvisionedThroughputExceededException`. What do you do?** A shard is over its limit, often because of a hot partition key. Spread keys better, add shards (or switch to on-demand mode), and batch writes with retries and backoff.
- **Firehose files in S3 are tiny. Why?** Low traffic plus short buffer settings. Raise the buffer size and interval, or compact files later.
- **How do you get exactly-once results from Kinesis?** Delivery is at-least-once, so consumers must be idempotent: dedupe on an event id, or write with upserts.
- **Can Firehose write directly into Redshift?** Yes, but it stages data in S3 first and then runs `COPY`. Manage the staging files with a lifecycle rule.
- **When is SQS a better fit than any of these?** When you need a work queue where each message is processed once by one worker and you do not need ordering by key or replay.

## Common mistakes

- Calling Firehose a stream you can replay.
- Choosing a partition key with few values (like `city`), causing hot shards.
- Moving to MSK only because "Kafka is standard", then paying for broker operations nobody needed.
- Expecting events from different shards or partitions to arrive in global order.
- Forgetting extended retention and enhanced fan-out cost extra.

## Related questions

- [Deduplication: exactly-once vs at-least-once plus dedupe](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)
- [S3 for data lakes: buckets, prefixes, storage classes, lifecycle and consistency](aws-0001-s3-for-data-lakes.md)
- [Design an AWS batch data pipeline end to end](aws-0006-design-aws-batch-pipeline-end-to-end.md)

---

**Darunz** · Darun N · Chennai
