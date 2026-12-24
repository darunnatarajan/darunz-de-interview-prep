---
id: st-0001
title: Batch vs micro-batch vs real-time streaming, and when a business really needs streaming
topic: streaming/fundamentals
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, streaming-engineer, big-data-engineer]
rounds: [screening, scenario]
platforms: [spark, kafka, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Batch vs micro-batch vs real-time streaming, and when a business really needs streaming

## Question

What is the difference between batch processing, micro-batch streaming and real-time (record-at-a-time) streaming? A product manager says "we need real time". How do you decide if the business really needs streaming?

## 30-second answer

Batch processes a fixed chunk of data on a schedule, for example last night's orders at 2 AM, so data is hours old. Micro-batch, like Spark Structured Streaming by default, keeps running and processes whatever arrived in small batches every few seconds or minutes. Real-time or record-at-a-time engines, like Apache Flink or Kafka Streams, process each event as it arrives, with latency in milliseconds. Before building streaming, I ask what decision changes if the data is 5 seconds old instead of 1 hour old. If nobody acts faster on fresher data, a batch job every 15 to 60 minutes is cheaper and simpler.

## Full answer

| | Batch | Micro-batch | Real-time (per record) |
|---|---|---|---|
| How it runs | Starts, reads a bounded input, finishes | Long-running job, small batches in a loop | Long-running job, one event at a time |
| Typical latency | Minutes to hours | About 1 second to a few minutes | Milliseconds to under a second |
| Examples | Daily sales mart, monthly GST report | Spark Structured Streaming, Auto Loader | Apache Flink, Kafka Streams |
| Cost | Lowest; compute runs only when needed | Cluster runs all the time, or on a schedule with `availableNow` | Cluster runs all the time |
| Complexity | Low | Medium: checkpoints, state, late data | High: state, ordering, exactly-once, on-call |

Two points interviewers like to hear:

1. **The line is blurring.** Spark Structured Streaming with `trigger(availableNow=True)` runs streaming code as a scheduled batch. The same code can later run continuously by changing only the trigger. Newer Spark and Databricks versions also offer a real-time mode for very low latency, so "Spark means micro-batch only" is no longer the full story.
2. **Latency has a cost.** A cluster that runs 24x7 costs more than a job that runs for 20 minutes a day. Streaming also needs monitoring, alerting and someone to fix it at 3 AM.

**When streaming is really needed (good examples)**

- Fraud checks on UPI or card payments, where a decision must be made before the payment completes.
- Live order tracking and delivery partner assignment in a food delivery app.
- Stock or inventory alerts during a flash sale, so the site stops selling items that are out of stock.
- Operational monitoring: error spikes in app logs, IoT sensor alerts in a factory.

**When batch or frequent batch is enough (common traps)**

- A management dashboard that people open twice a day. Hourly refresh is plenty.
- A daily sales report that is called "real time" only because the business wants it "fast".
- ML model training. It usually runs daily or weekly, even if features are fresh.

**Questions I ask the business**

- Who looks at this data, and what do they do differently if it is fresher?
- What is the cost of data being 1 hour late? 5 minutes late?
- What latency do you need: seconds, minutes or hours? Write it down as an SLA.
- How much data per second, and at peak, for example during a Diwali sale?

A common, honest design is: stream into Bronze continuously (or every few minutes), and build Silver and Gold in frequent batches. Only the few use cases that truly need seconds get a dedicated streaming path.

## Follow-ups they ask

- **What is the Lambda architecture?** A batch layer for accurate history plus a separate speed layer for fresh data, merged at query time. It means two code paths for the same logic, which is hard to keep in sync.
- **What is the Kappa architecture?** One streaming path for everything; to reprocess, you replay the log (for example from Kafka) through the same code. Lakehouse tables like Delta make a similar "one code path" approach possible with batch and streaming reading the same tables.
- **Is micro-batch "real time"?** For most business needs, yes: seconds of latency is enough. For sub-second needs like bidding or fraud blocking, look at record-at-a-time engines or a low-latency mode.
- **How would you move a batch job to streaming?** Make the logic incremental first (process only new data), make writes idempotent, then change the trigger and add checkpoints and monitoring.

## Common mistakes

- Building a 24x7 streaming job for a dashboard that refreshes once a day.
- Saying streaming is always better because data is fresher, without mentioning cost and complexity.
- Mixing up event time (when it happened) and processing time (when the system saw it).
- Forgetting that a streaming job still needs a plan for reprocessing history.

## Related questions

- [Spark Structured Streaming triggers, checkpoints and output modes](st-0003-structured-streaming-triggers-checkpoints-output-modes.md)
- [Kafka basics: topics, partitions, offsets, consumer groups and ordering](st-0002-kafka-topics-partitions-offsets-consumer-groups.md)
- [Full vs incremental load with a watermark](../etl-elt-pipelines/etl-0002-full-vs-incremental-load-watermark.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
