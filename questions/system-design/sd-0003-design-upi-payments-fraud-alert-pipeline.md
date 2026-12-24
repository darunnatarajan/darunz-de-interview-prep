---
id: sd-0003
title: Design a near real-time fraud alert pipeline for UPI-style payments
topic: system-design/fraud-detection-streaming
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, streaming-engineer, big-data-engineer]
rounds: [system-design, scenario]
platforms: [kafka, spark, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Design a near real-time fraud alert pipeline for UPI-style payments

## Question

A payments app processes about 20 million UPI-style transactions a day. The risk team wants suspicious transactions flagged within 5 seconds so they can alert the customer, hold further payments from the account, and open a case for an analyst. Design the data pipeline. Cover the features you would compute, sizing, storage and compute choices, and what happens on failures, late events and reprocessing.

## 30-second answer

The payment service publishes every transaction to Kafka, keyed by the payer's hashed id. A stream processor such as Flink or Spark Structured Streaming enriches each event with the payer's profile from a low-latency online feature store, updates windowed features like transactions in the last minute and hour, amount in the last day, and new payees, and then applies rules plus an ML risk score. High-risk results go to an alerts topic that feeds the notification service and the case tool. Every scored event also lands in the lakehouse for audit, investigation and model training, and nightly batch jobs compute long-window features and push them to the online store. At 20 million a day that is about 230 transactions per second on average; I would design for 2,000 per second at festival peaks, which is only about 2 MB per second. Alerts are idempotent by transaction id, rules run in shadow mode before going live, and if the model service fails the pipeline falls back to rules.

## Full answer

### 1. Clarify the scope

- **Inline blocking or near real-time alerting?** Blocking a payment before it completes needs a synchronous decision in tens of milliseconds inside the payment flow. This question asks for alerts within 5 seconds after the transaction, which is an asynchronous streaming design. Mention that the two often coexist: a small set of fast inline rules, plus this richer streaming layer.
- **Actions on an alert.** Push notification or SMS to the customer, a temporary hold or step-up authentication on the next payment, and a case for an analyst.
- **Latency target.** 95 percent of alerts within 5 seconds of the transaction time.
- **Data rules.** Payment data must be stored in India under RBI's rules for payment system data. VPAs, phone numbers and account numbers are sensitive, so they are tokenised or hashed in the analytics layers.

### 2. Back-of-envelope sizing

| Quantity | Math | Result |
|---|---|---|
| Average rate | 20,000,000 / 86,400 | about 231 transactions per second |
| Daily peak (4x, evenings and salary days) | 231 x 4 | about 926 per second |
| Design target (about 2x the daily peak for festival days) | | 2,000 per second |
| Event size | assumed | 1 KB |
| Throughput at design target | 2,000 x 1 KB | 2 MB per second |
| Raw data per day | 20,000,000 x 1 KB | 20 GB per day |
| Kafka storage (7 days, replication 3) | 20 GB x 7 x 3 | 420 GB |
| Online feature reads (3 lookups per transaction) | 2,000 x 3 | 6,000 reads per second at peak |
| Stream state (8 million active payers a day, about 200 bytes each) | 8,000,000 x 200 bytes | about 1.6 GB |
| Alerts per day (if 0.1 percent are flagged) | 20,000,000 x 0.001 | 20,000 alerts |
| Alerts per minute on average | 20,000 / 1,440 | about 14 per minute |

What the numbers say:

- The data volume is small. The hard parts are latency, correctness of state, and false positives.
- 1.6 GB of keyed state fits comfortably in a few stream workers with a disk-backed state store such as RocksDB.
- 14 alerts a minute is more than a small analyst team can review. So most alerts must be handled automatically (customer confirmation, step-up authentication), and only the highest-risk ones become cases. The alert rate is a design input, not an afterthought.

### 3. Latency budget

| Step | Budget |
|---|---|
| Payment service publishes to Kafka | 0.2 s |
| Stream job reads, enriches with online features | 0.5 s |
| Window features, rules and model score | 0.5 s |
| Write to alerts topic, notification and case services pick it up | 0.3 s |
| Total | 1.5 s, leaving 3.5 s of headroom under the 5 s target |

Flink processes each event as it arrives and is a common choice for this. Spark Structured Streaming with a short micro-batch trigger can also meet a few seconds, and many teams prefer it when they already run Spark for batch.

### 4. Architecture

```mermaid
flowchart LR
    PAY[Payment service<br/>UPI transactions] -->|outbox or CDC| K1[(Kafka<br/>payments.txn<br/>key = payer_hash)]
    K1 --> SP[Stream processor<br/>Flink or Spark<br/>Structured Streaming]
    OFS[(Online feature store<br/>key-value, low latency)] --> SP
    SP --> MS[Model scoring<br/>service]
    MS --> SP
    SP --> K2[(Kafka<br/>fraud.alerts)]
    SP --> K3[(Kafka<br/>payments.scored)]
    K2 --> NOTIF[Notification service<br/>push, SMS, hold]
    K2 --> CASE[Case management<br/>analyst queue]
    K3 --> BRZ[Lakehouse Bronze<br/>all scored events]
    BRZ --> SLV[Silver<br/>clean transactions,<br/>labels from cases<br/>and complaints]
    SLV --> BATCH[Nightly batch<br/>30 and 90 day features]
    BATCH --> OFF[(Offline feature store)]
    BATCH --> OFS
    OFF --> TRAIN[Model training<br/>and backtesting]
    TRAIN --> MS
    CASE -->|analyst decisions| SLV
```

### 5. Features

| Feature | Window | Where it is computed |
|---|---|---|
| Transactions by this payer | 1 minute, 10 minutes, 1 hour | Stream (keyed state by payer) |
| Amount sent by this payer | 24 hours | Stream |
| First payment to this payee | All time | Online store lookup (payer to payee history) |
| New device or recent SIM or device change | Last 48 hours | Online store, updated from device events |
| Distinct payers sending to this payee | 10 minutes | Stream keyed by payee (a sign of mule accounts collecting money from many victims) |
| Payer's usual amount and active hours | 90 days | Nightly batch, pushed to the online store |
| Collect or payment request from an unknown payee | Per event | Rules |

The payee-side feature needs a second keyed stream (or a second job) because the main stream is keyed by payer.

### 6. Storage and compute choices

| Need | Choice | Reason |
|---|---|---|
| Event log | Kafka, or a managed equivalent in an Indian cloud region | Durable, ordered per key, replayable for backtesting |
| Stream processing | Flink or Spark Structured Streaming | Keyed state, event-time windows, checkpoints |
| Online features | A key-value store such as Redis, Cassandra, DynamoDB or a managed online feature store | Single-digit millisecond reads at thousands per second |
| Model serving | A separate scoring service, or the model embedded in the stream job | Separate service is easier to update; embedded is faster |
| History and training data | Lakehouse tables in Delta Lake or Iceberg on object storage | Cheap, time travel for "what did we know then", easy to join with labels |

### 7. Failures, late events and reprocessing

- **Duplicates.** Kafka delivery is at least once. Every alert carries the `txn_id`, the case tool upserts by `txn_id`, and the notification service keeps a short-lived record of sent alert ids so a customer never gets the same SMS twice.
- **Stream job crash.** Checkpoints hold Kafka offsets and window state. On restart the job resumes from the last checkpoint and catches up. Alerts for older transactions are still sent, but each alert carries the transaction age so the case tool can prioritise.
- **Model service down or slow.** Use a timeout. On timeout, score with rules only and mark the event as `score_source = rules_fallback`, so analysts know, and re-score those events once the model is back.
- **Online store down.** Fall back to features from the stream state only and raise an alert. Never stop the pipeline silently.
- **Out-of-order and late events.** Windows use the transaction's event time with a small watermark, for example 30 seconds. A late event is still scored with per-event rules, but its window counts may be lower than reality, so the nightly batch recomputes features for late events and flags any missed alerts for review.
- **Late labels.** Fraud labels (complaints, chargebacks, police reports) arrive days or weeks later. Silver keeps labels in a separate table joined by `txn_id`, and training data is built with point-in-time correct features, so the model never learns from information that was not available when the transaction happened.
- **New rules and models.** Run them in shadow mode first: they read the live stream and write to a shadow alerts topic. Compare alert counts and precision with the current version before switching. For backtesting, replay past transactions from the lakehouse or from Kafka into a separate consumer group and output topic, never into the live alerts topic.
- **Region failure.** Run Kafka and the stream job across availability zones, keep checkpoints on replicated storage, and test failover.

### 8. Monitoring

- p95 latency from transaction time to alert time.
- Kafka consumer lag.
- Alert rate per hour against the same hour last week. A sudden jump usually means a rule bug or an attack; a sudden drop often means a broken feature.
- Score distribution and feature drift against the training data.
- Share of events scored by fallback rules.

## Follow-ups they ask

- **Why key Kafka by payer and not by transaction id?** Payer-level windows need all of a payer's transactions on the same partition and worker, in order. A transaction id key would scatter them.
- **How do you prevent a feature from leaking the future into training?** Store feature values with the timestamp they were valid from, and build training rows with a point-in-time join: for each transaction, take the latest feature value from before the transaction time.
- **How do you reduce false positives?** Combine rules with a model score, use customer confirmation instead of hard blocks for medium risk, review analyst decisions weekly, and track precision of alerts as a key metric.
- **Can you get exactly-once end to end?** Within Kafka and the stream processor, transactional writes help. Across external systems like SMS gateways, aim for idempotent consumers keyed by `txn_id` instead.
- **What if one merchant receives a huge burst, creating a hot key?** The payee-keyed stream may skew. Pre-aggregate per partition before the keyed step, or split very hot payees across sub-keys and merge the counts.

## Common mistakes

- Designing a nightly batch job for a 5-second requirement.
- Ignoring the alert rate, so the analyst team drowns in thousands of cases a day.
- Using processing time instead of event time for velocity windows.
- Training models on features computed with data that arrived after the transaction (label or feature leakage).
- Deploying a new rule straight to production without shadow testing.
- Storing raw VPAs and phone numbers in analytics tables that many people can query.

## Related questions

- [How do you approach a data engineering system design round?](sd-0001-how-to-approach-data-system-design-round.md)
- [Design a clickstream analytics platform for an e-commerce site](sd-0002-design-clickstream-analytics-platform.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)
- [Change data capture: log-based vs query-based vs triggers](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)

---

**Darunz** · Darun N · Chennai
