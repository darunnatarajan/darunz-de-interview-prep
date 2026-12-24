---
id: st-0004
title: Watermarks and late data in stateful streaming aggregations
topic: streaming/watermarks
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, streaming-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario]
platforms: [spark, databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Watermarks and late data in stateful streaming aggregations

## Question

A food delivery app streams order events. You need the number of orders per city in 10-minute windows, by event time. Some events arrive late because delivery partners lose network in a basement. What is a watermark, how does it handle late data, and when does a window's count get written in append mode? Walk through an example.

## 30-second answer

A watermark tells Spark how late data can be and still count. Spark tracks the highest event time it has seen and subtracts the delay I set, for example 10 minutes. Events newer than that line are still added to their window. Once the watermark passes a window's end, the window is final: in append mode its count is written once, and its state is removed from memory. Events that arrive after that may be dropped. Without a watermark, Spark must keep every window's state forever, so state grows without limit. The delay is a trade-off between completeness and latency.

## Full answer

**Event time vs processing time.** Event time is when the order was placed, inside the event. Processing time is when Spark sees it. Windows must use event time, or a network delay moves the order into the wrong window.

**How Spark computes the watermark**

- watermark = max event time seen so far minus the delay threshold.
- It is updated at the end of each micro-batch and used from the next batch.
- Spark guarantees it will not drop data that is less late than the threshold. Data that is later than that may or may not be dropped.
- With several input streams (for example a union or a join), Spark by default uses the minimum of their watermarks, so the slowest stream holds everyone back. This can be changed with `spark.sql.streaming.multipleWatermarkPolicy`.

**Conditions for the watermark to clean state**

- Output mode is append or update (complete mode keeps all state).
- `withWatermark` is called on the same event-time column used in the aggregation or window, and before the aggregation.

**Code (not run here)**

```python
from pyspark.sql.functions import window, col

orders_per_city = (orders                       # streaming DataFrame with event_time, city
    .withWatermark("event_time", "10 minutes")
    .groupBy(window(col("event_time"), "10 minutes"), col("city"))
    .count()
    .select(col("window.start").alias("window_start"),
            col("window.end").alias("window_end"),
            "city", "count"))

(orders_per_city.writeStream
    .outputMode("append")
    .format("delta")
    .option("checkpointLocation", "/Volumes/main/food/checkpoints/orders_per_city")
    .trigger(processingTime="1 minute")
    .toTable("main.food.orders_per_city_10min"))
```

**Walkthrough with tiny data.** Tumbling 10-minute windows, watermark delay 10 minutes. Worked out by hand from the rules above, not run here.

| Batch | Events arriving (city, event time) | Watermark used in this batch | Max event time after batch | New watermark |
|---|---|---|---|---|
| 1 | Chennai 12:02, Chennai 12:06, Bengaluru 12:08 | none yet | 12:08 | 11:58 |
| 2 | Chennai 12:14, Chennai 12:09 | 11:58 | 12:14 | 12:04 |
| 3 | Hyderabad 12:25 | 12:04 | 12:25 | 12:15 |
| 4 | Chennai 12:07 | 12:15 | 12:25 | 12:15 |

What happens:

- Batch 1: window 12:00 to 12:10 has Chennai 2, Bengaluru 1. Nothing is final yet.
- Batch 2: Chennai 12:09 arrived after 12:14, but 12:09 is newer than the watermark 11:58, so it counts. Chennai for 12:00 to 12:10 becomes 3. A new window 12:10 to 12:20 has Chennai 1.
- After batch 3, the watermark is 12:15, which is past the end of the 12:00 to 12:10 window. That window is final. In the next micro-batch (Spark can run one with no new data just for this), append mode writes:

| window_start | window_end | city | count |
|---|---|---|---|
| 12:00 | 12:10 | Bengaluru | 1 |
| 12:00 | 12:10 | Chennai | 3 |

- Batch 4: Chennai 12:07 is older than the watermark 12:15 and its window is already closed and its state removed. It is dropped and does not change the written count.
- The 12:10 to 12:20 window (Chennai 1) is written only when the watermark passes 12:20, which needs an event later than 12:30.

**Same query in update mode.** Each batch writes the windows that changed: batch 1 writes Chennai 2 and Bengaluru 1 for 12:00 to 12:10; batch 2 writes Chennai 3 for 12:00 to 12:10 and Chennai 1 for 12:10 to 12:20; batch 3 writes Hyderabad 1 for 12:20 to 12:30. The sink must upsert by window and city. The watermark still cleans old state.

**Picking the delay**

- Measure real lateness first: the gap between event time and arrival time, at p99, during peak hours.
- Too small: real orders get dropped and counts are low.
- Too large: more state in memory, and in append mode results appear later.
- If some data can be days late (a store's POS syncs next morning), do not rely on the stream alone. Land raw events in Bronze, and correct aggregates with a batch job that reprocesses recent days.

**Other stateful operators that use the watermark**

- `dropDuplicates` with the event-time column included, or `dropDuplicatesWithinWatermark` in Spark 3.5 and later, to keep dedup state bounded.
- Stream-stream joins, which use watermarks and time-range conditions to drop old buffered rows.

Docs: https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html

## Follow-ups they ask

- **Why was the count not written after batch 2, even though it was correct?** In append mode a row is written only when it can never change, and that is only known once the watermark passes the window end.
- **How do you see how much data was dropped as late?** The streaming query progress metrics include rows dropped by the watermark for stateful operators; watch them in the Spark UI or a progress listener.
- **What is a sliding window?** `window(col, "10 minutes", "5 minutes")` makes overlapping windows, so one event counts in two windows. A session window (`session_window`) groups events separated by gaps of inactivity.
- **Does a watermark help a query with no aggregation?** No. A plain filter or select keeps no state, so there is nothing to clean.
- **The stream had no new data for an hour. Is the last window ever written?** The watermark only moves when newer events arrive, so the last window can wait. Some teams send heartbeat events, or accept the delay.

## Common mistakes

- Calling `withWatermark` after the `groupBy`, or on a different column from the window column.
- Using complete mode and expecting the watermark to limit state.
- Thinking the watermark is based on the clock time of the cluster. It is based on event times in the data.
- Thinking every event later than the threshold is always dropped. Spark only promises not to drop events within the threshold.
- Setting the delay to hours "to be safe" and then running out of memory in the state store.

## Related questions

- [Spark Structured Streaming triggers, checkpoints and output modes](st-0003-structured-streaming-triggers-checkpoints-output-modes.md)
- [Stream-static join vs stream-stream join](st-0006-stream-static-vs-stream-stream-joins.md)
- [Late-arriving data](../etl-elt-pipelines/etl-0005-late-arriving-data.md)
- [Dataflow and Apache Beam: PCollections, transforms and windowing](../gcp/gcp-0003-dataflow-apache-beam-vs-dataproc.md)

---

**Darunz** · Darun N · Chennai
