---
id: st-0006
title: Stream-static join vs stream-stream join, and what state each keeps
topic: streaming/joins
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, streaming-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario]
platforms: [spark, databricks, delta-lake, kafka]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Stream-static join vs stream-stream join, and what state each keeps

## Question

In Spark Structured Streaming, explain the difference between a stream-static join and a stream-stream join. You have a stream of food orders, a restaurant master table, and a separate stream of UPI payments. Which join would you use for each, what state does Spark keep, and how do you stop that state from growing forever?

## 30-second answer

A stream-static join joins each micro-batch of the stream with a table that is read as a normal batch DataFrame, like enriching orders with restaurant names. It keeps no state: each batch is joined with the current static data and forgotten. A stream-stream join joins two streams, like orders with their payments, where either side can arrive first. Spark must buffer rows from both sides in the state store until a match can no longer come. To bound that state, I add watermarks on both streams and a time-range condition in the join, for example the payment must come within 15 minutes after the order. For outer joins, the watermark and time range are required, not optional.

## Full answer

| | Stream-static join | Stream-stream join |
|---|---|---|
| Inputs | One stream, one batch table | Two streams |
| State | None; stateless | Buffers rows from both sides in the state store |
| Watermark | Not needed | Needed to clean state; required for outer joins |
| Join types | With stream on the left: inner, left outer, left semi. Right and full outer not supported | Inner; left, right and full outer and left semi with watermark and time constraints |
| Output mode | Append | Append only |
| Late match | Static side changes are seen only by later batches | Matches whenever both rows are in state |
| Typical use | Enrich with dimension or lookup data | Correlate two event streams: order and payment, ad impression and click |

**Stream-static join: enrich orders with restaurant details (not run here)**

```python
restaurants = spark.read.table("main.food.dim_restaurant")     # static Delta table

enriched = (orders                                             # streaming DataFrame
    .join(restaurants, "restaurant_id", "left"))

(enriched.writeStream
    .format("delta")
    .option("checkpointLocation", "/Volumes/main/food/checkpoints/orders_enriched")
    .toTable("main.food.silver_orders_enriched"))
```

Things to know:

- When the static side is a Delta table, each micro-batch reads the latest version of it, so new restaurants show up in later batches. Orders already written are not re-joined when a restaurant's name changes later.
- If an order arrives before its restaurant row exists, the left join gives NULLs. Handle that with a later fix-up job, or keep unmatched rows aside and retry them.
- If the static table is small, Spark can broadcast it, which makes each batch cheap.

**Stream-stream join: match orders with UPI payments (not run here)**

```python
from pyspark.sql.functions import expr

orders_w = (orders
    .select("order_id", "order_time", "amount_inr")
    .withWatermark("order_time", "20 minutes"))

payments_w = (payments
    .select(expr("order_id AS pay_order_id"), "payment_time", "upi_txn_id", "status")
    .withWatermark("payment_time", "30 minutes"))

orders_with_payment = orders_w.join(
    payments_w,
    expr("""
        pay_order_id = order_id AND
        payment_time >= order_time AND
        payment_time <= order_time + interval 15 minutes
    """),
    "leftOuter",
)
```

**What state Spark keeps here, and when it is removed**

- Every order is kept in state, because its payment may still come.
- Every payment is kept in state, because its order may arrive late (out of order).
- The time-range condition tells Spark a payment can only match an order from at most 15 minutes earlier. Combined with the watermarks, Spark can work out when an old order or payment can never match again and remove it.
- For the left outer join, an order with no payment is written with NULL payment columns only after Spark is sure no payment can still match. So unpaid orders appear with a delay of roughly the time range plus the watermark delay. This is expected behaviour, not a bug.
- Without a watermark and time range, an inner stream-stream join still works, but its state grows with every order ever seen until the job runs out of memory.

**State store tips**

- On Databricks, the RocksDB state store keeps state on local disk instead of the JVM heap, which handles large state better.
- Watch state size and the number of rows in state in the streaming query progress.
- Changing the join keys or the stateful logic usually needs a new checkpoint.

Docs: https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html

## Follow-ups they ask

- **Why is a full outer stream-static join not supported?** Spark would have to output static rows that never matched any streamed row, but the stream never ends, so it can never know that.
- **The restaurant table changes during the day. Is the stream-static join still right?** New batches see the new values; old output does not change. If history must reflect the value at order time, join on an SCD Type 2 dimension using the order time in the condition, or fix up in batch.
- **Can you join two streams with a time window instead of a time range?** Yes, both sides can be grouped into the same event-time window and joined on the window plus key, which also bounds state.
- **What if one stream goes quiet?** Its watermark stops moving, so state is not cleaned and outer NULL rows wait. Watermarks only move with new data at the end of a batch.
- **Can you do an aggregation after a stream-stream join?** Recent Spark versions allow stateful operators after a join in append mode in many cases, but check the version's supported operations before relying on it.

## Common mistakes

- Treating a stream-stream join like a batch join and adding no watermark or time condition.
- Putting the watermark on only one side for an outer join.
- Expecting a stream-static join to update rows already written when the static table changes.
- Joining on processing time instead of event time.
- Expecting unmatched left outer rows to appear immediately.

## Related questions

- [Watermarks and late data in stateful streaming aggregations](st-0004-watermarks-late-data-windowed-aggregation.md)
- [Spark Structured Streaming triggers, checkpoints and output modes](st-0003-structured-streaming-triggers-checkpoints-output-modes.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](../spark-pyspark/sp-0005-spark-join-strategies.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
