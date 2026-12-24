---
id: st-0005
title: "Exactly-once in streaming: idempotent sinks, checkpoints and transactions"
topic: streaming/exactly-once
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, streaming-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [scenario, system-design]
platforms: [spark, kafka, delta-lake, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Exactly-once in streaming: idempotent sinks, checkpoints and transactions

## Question

You stream UPI payment events from Kafka into a Delta table with Spark Structured Streaming. The finance team says a payment must never be counted twice or missed, even if the job crashes mid-batch. What does "exactly-once" really mean here, and how do you achieve it end to end?

## 30-second answer

In practice, exactly-once means the result looks as if every event was processed once, even though some events may be read more than once after a failure. It needs three parts: a replayable source like Kafka, where I can re-read from saved offsets; a checkpoint that records which offsets each batch covers; and a sink that is either transactional or idempotent, so re-running a batch does not add duplicates. The Delta sink in Structured Streaming is transactional: it records the batch id in the Delta log and skips a batch that was already committed. With `foreachBatch`, I make the write idempotent myself with a `MERGE` on the payment id, or Delta's `txnAppId` and `txnVersion` options. Duplicates that the producer itself sent still need dedup by a business key.

## Full answer

**Delivery guarantees in plain words**

| Guarantee | What can happen | When you get it |
|---|---|---|
| At-most-once | Events can be lost, never repeated | Commit offsets before processing |
| At-least-once | Nothing lost, but events can repeat | Process, then commit; retry on failure |
| Exactly-once (effectively once) | No loss, no visible duplicates | At-least-once plus idempotent or transactional writes |

**Where duplicates come from**

1. The producer retries after a timeout, and the first send had actually worked. Kafka's idempotent producer prevents this inside one producer session, but an app that re-sends the same payment later creates a new message.
2. The streaming job crashes after writing to the sink but before recording that the batch is done. On restart it runs the batch again.
3. Upstream systems send the same business event twice (a payment gateway webhook retry).

Exactly-once in the engine covers point 2. Points 1 and 3 need dedup on a business key like `upi_txn_id`.

**How Structured Streaming does it**

- Before a batch runs, Spark writes the planned source offsets to the checkpoint offsets log.
- After the sink commits, Spark writes the batch id to the commits log.
- On restart, a batch that is planned but not committed is run again with exactly the same offsets. So the input of a re-run is identical.
- The sink must then make the repeat harmless.

**Option 1: Delta sink directly (transactional)**

```python
(payments.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "/Volumes/main/payments/checkpoints/bronze_payments")
    .toTable("main.payments.bronze_payments"))
```

The Delta sink writes the data files and the commit in one transaction, and stores the query id and batch id in the transaction log. If the same batch is retried, Delta sees it was already committed and skips it.

**Option 2: `foreachBatch` with an idempotent write**

`foreachBatch` is at-least-once by default, so the function must be safe to run twice with the same `batch_id`.

Upsert by business key (also removes duplicates from the source):

```python
from pyspark.sql import Window
from pyspark.sql.functions import row_number, col

def upsert_payments(batch_df, batch_id):
    w = Window.partitionBy("upi_txn_id").orderBy(col("event_time").desc())
    latest = (batch_df.withColumn("rn", row_number().over(w))
                      .filter("rn = 1").drop("rn"))
    latest.createOrReplaceTempView("incoming")
    latest.sparkSession.sql("""
        MERGE INTO main.payments.silver_payments t
        USING incoming s
        ON t.upi_txn_id = s.upi_txn_id
        WHEN MATCHED AND s.event_time > t.event_time THEN UPDATE SET *
        WHEN NOT MATCHED THEN INSERT *
    """)

(payments.writeStream
    .foreachBatch(upsert_payments)
    .option("checkpointLocation", "/Volumes/main/payments/checkpoints/silver_payments")
    .start())
```

Idempotent append with Delta's transaction options:

```python
def append_batch(batch_df, batch_id):
    (batch_df.write.format("delta")
        .option("txnAppId", "upi_payments_to_gold")   # stable id for this stream
        .option("txnVersion", batch_id)               # Delta skips a version it has seen
        .mode("append")
        .saveAsTable("main.payments.gold_payment_events"))
```

Both snippets are written to the documented APIs but were not run here.

**Kafka transactions, at a high level**

When both input and output are Kafka (read a topic, transform, write a topic), Kafka itself can give exactly-once:

- The producer sets a `transactional.id`, then wraps its writes and the consumer's offset commit in one transaction (begin, send, send offsets, commit).
- Consumers downstream set `isolation.level=read_committed`, so they never see writes from aborted transactions. The default is `read_uncommitted`.
- Kafka Streams turns this on with `processing.guarantee=exactly_once_v2`.

Spark's Kafka sink does not use this; the Spark docs list it as at-least-once. So when Spark writes to Kafka, downstream consumers should dedup by a key.

**Side effects are the hard part.** Sending an SMS or calling a payment API from inside a stream cannot be rolled back. Use an idempotency key that the external system checks, or write the intent to a table first and have a separate process send it once.

**What I would tell the finance team**

1. Kafka with replication and `acks=all`, idempotent producer.
2. Bronze: Delta sink with its own checkpoint, append only, so raw events are never lost.
3. Silver: `foreachBatch` with `MERGE` on `upi_txn_id`, so retries and gateway duplicates collapse to one row.
4. A daily reconciliation of count and total amount against the payment switch's settlement file, as a safety net.

Docs: https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html

## Follow-ups they ask

- **Is exactly-once delivery possible over a network?** Not in the strict sense; messages can always be re-sent. Systems give exactly-once *effects* by combining retries with idempotent or transactional writes.
- **Why not dedup with `dropDuplicates` in the stream?** You can, with a watermark to bound state, but it only catches duplicates within the watermark window. A `MERGE` on the target table catches duplicates that arrive days apart.
- **What if two streams write to the same Delta table?** Each needs its own checkpoint and, with `txnAppId`, its own app id. Concurrent writers can also hit write conflicts with `MERGE`, so partition the work or retry.
- **What breaks exactly-once in Spark?** A deleted or shared checkpoint, a non-replayable source (a socket), a source whose data expired before the restart (Kafka retention shorter than the outage), or a sink with side effects.
- **How does `foreach` differ from `foreachBatch` here?** `foreach` works row by row and Spark does not promise the same output for a partition and epoch id, so you cannot dedup on that. `foreachBatch` gives a stable `batch_id`.

## Common mistakes

- Saying "Kafka gives exactly-once" without saying which part: producer, transactions, or the consumer's sink.
- Using `foreachBatch` with a plain append and assuming no duplicates after a crash.
- Generating a new random id inside the batch and using it as the idempotency key; a re-run produces new ids.
- Forgetting producer-side and upstream duplicates, which the engine's exactly-once does not remove.
- Setting Kafka retention shorter than the longest possible job outage.

## Related questions

- [Kafka basics: topics, partitions, offsets, consumer groups and ordering](st-0002-kafka-topics-partitions-offsets-consumer-groups.md)
- [Spark Structured Streaming triggers, checkpoints and output modes](st-0003-structured-streaming-triggers-checkpoints-output-modes.md)
- [Deduplication: exactly-once vs at-least-once](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [The Delta Lake transaction log](../warehousing-lakehouse/wl-0004-delta-lake-transaction-log.md)

---

**Darunz** · Darun N · Chennai
