---
id: gcp-0004
title: Pub/Sub basics and how it compares to Kafka
topic: gcp/pubsub
level: [1-3y, 3-5y]
difficulty: easy
roles: [data-engineer, gcp-data-engineer, streaming-engineer]
rounds: [screening, scenario]
platforms: [kafka, dataflow, bigquery]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Pub/Sub basics and how it compares to Kafka

## Question

What is Google Cloud Pub/Sub? Explain topics, subscriptions, acknowledgements and delivery guarantees, and compare Pub/Sub with Apache Kafka at a high level. When would you pick one over the other?

## 30-second answer

Pub/Sub is Google's fully managed messaging service. Publishers send messages to a topic, and each subscription attached to the topic gets its own copy of every message. Subscribers pull messages or have them pushed, and must acknowledge each one before the acknowledgement deadline, or it is delivered again. By default delivery is at-least-once with no ordering, but you can turn on ordering per ordering key and exactly-once delivery for pull subscriptions. Compared with Kafka, Pub/Sub has no brokers or partitions to manage and scales by itself, while Kafka gives you a partitioned log with offsets you control, long retention, and a large ecosystem like Kafka Connect and Kafka Streams. On GCP for new event pipelines into Dataflow and BigQuery, I usually start with Pub/Sub.

## Full answer

**Core ideas**

| Term | Meaning |
|---|---|
| Topic | Named channel that publishers send messages to |
| Subscription | A named feed of a topic's messages for one consumer application; each subscription gets every message |
| Message | Data (bytes) plus optional attributes (key-value strings) and an optional ordering key |
| Ack | Subscriber tells Pub/Sub the message is done; it is then not delivered again to that subscription |
| Ack deadline | Time allowed to ack before redelivery; default 10 seconds, can be raised and extended per message |
| Dead-letter topic | Where messages go after too many failed delivery attempts |

**Subscription types**

- **Pull:** your app (or Dataflow) asks for messages. Best for high throughput.
- **Push:** Pub/Sub sends each message to an HTTPS endpoint, such as a Cloud Run service.
- **Export subscriptions:** write messages straight to BigQuery or Cloud Storage with no code in between.

**Delivery and ordering**

- Default: at-least-once, no ordering. So subscribers must be idempotent (dedup on a business id like `order_id`).
- Ordering: messages with the same ordering key, published in the same region, are delivered in order to subscriptions with ordering enabled.
- Exactly-once delivery: available for pull subscriptions, within a region. It stops redelivery of a message that was acknowledged successfully, but it does not remove duplicates that the publisher itself sent twice.
- Retention: a subscription keeps unacknowledged messages for 7 days by default (configurable up to 31 days). Topics can also retain messages, and a subscription can seek back to a time or snapshot to replay.

**Pub/Sub vs Kafka**

| | Pub/Sub | Kafka |
|---|---|---|
| Operations | Serverless; no brokers, disks or partitions to size | You run brokers (or use a managed Kafka service) and plan partitions |
| Scaling | Automatic | Add brokers and partitions |
| Consumption model | Per-message ack; Pub/Sub tracks what is done | Consumer tracks offsets in a partitioned log |
| Parallel consumers | Many subscribers on one subscription share the work, no partition limit | At most one consumer per partition in a group |
| Ordering | Per ordering key, opt-in | Per partition, through the message key |
| Replay | Seek to a time or snapshot within retention | Reset offsets to any point within retention; retention can be long |
| Ecosystem | Native links to Dataflow, BigQuery, Cloud Storage, Cloud Run | Kafka Connect, Kafka Streams, Schema Registry, many tools |
| Portability | GCP only | Runs anywhere, on any cloud or on-prem |

**How I choose**

- GCP-native team, events from apps into Dataflow and BigQuery: Pub/Sub, for low operations work.
- Multi-cloud or on-prem producers, existing Kafka skills, Kafka Connect for CDC with Debezium, or a need for long log retention and offset replay: Kafka. Google Cloud also offers a managed Kafka service if you want Kafka without running brokers yourself.
- Both can live together: Kafka on-prem for the core banking events, mirrored into GCP for analytics.

**Example flow.** A food delivery app publishes `order_placed` events to topic `orders`. Subscription `orders-dataflow` feeds a Dataflow pipeline that computes live counts per city. Subscription `orders-bq-raw` is a BigQuery subscription that lands every raw event in a Bronze table. Each gets its own copy of every message, and a slow Dataflow job does not hold back the raw load.

Docs: https://docs.cloud.google.com/pubsub/docs/subscription-overview · https://docs.cloud.google.com/pubsub/docs/subscription-properties · https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery

## Follow-ups they ask

- **A subscriber takes 2 minutes per message but the ack deadline is 10 seconds. What happens?** The message is redelivered while still being processed, causing duplicates. Raise the ack deadline, or let the client library extend it (lease management) while processing.
- **What happens to messages published before a subscription is created?** A new subscription normally gets only messages published after it was created. With topic retention you can seek it back to an earlier time.
- **How do you handle a "poison" message that always fails?** Set a dead-letter topic with a maximum number of delivery attempts, and alert on it.
- **Can you filter messages?** Yes, a subscription can filter on message attributes (not the data body). Non-matching messages are acknowledged automatically, and the filter cannot be changed later.
- **How would you guarantee no duplicates in BigQuery?** Treat delivery as at-least-once, carry a unique event id, and dedup in the Silver layer with `MERGE` or `QUALIFY ROW_NUMBER()`.

## Common mistakes

- Thinking Pub/Sub has partitions and offsets like Kafka.
- Assuming messages arrive in order without ordering keys.
- Thinking exactly-once delivery removes publisher-side duplicates.
- Putting several different apps on the same subscription, so they split the messages instead of each getting all of them.
- Doing slow work before acking without extending the deadline.

## Related questions

- [Kafka basics: topics, partitions, offsets, consumer groups and ordering](../streaming/st-0002-kafka-topics-partitions-offsets-consumer-groups.md)
- [Exactly-once in streaming: idempotent sinks, checkpoints and transactions](../streaming/st-0005-exactly-once-streaming-idempotent-sinks-transactions.md)
- [Dataflow and Apache Beam: PCollections, transforms, windowing, and Dataflow vs Dataproc](gcp-0003-dataflow-apache-beam-vs-dataproc.md)
- [Design a GCP batch and streaming pipeline](gcp-0005-design-gcp-batch-and-streaming-pipeline.md)

---

**Darunz** · Darun N · Chennai
