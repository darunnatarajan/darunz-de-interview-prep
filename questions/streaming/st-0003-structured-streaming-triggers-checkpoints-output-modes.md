---
id: st-0003
title: Spark Structured Streaming triggers, checkpoints and output modes
topic: streaming/structured-streaming
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, streaming-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, screening, scenario]
platforms: [spark, databricks, delta-lake, kafka]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Spark Structured Streaming triggers, checkpoints and output modes

## Question

In Spark Structured Streaming, what triggers can you set, what does the checkpoint store, and what are the append, update and complete output modes? Which mode would you use for a running count of UPI payments per bank?

## 30-second answer

The trigger decides when a micro-batch runs. With no trigger, the next batch starts as soon as the last one ends. `processingTime="1 minute"` runs a batch every minute. `availableNow=True` processes everything available now in one or more batches and then stops, so a streaming job can run like a scheduled batch. `once=True` did the same in a single batch, but it is deprecated since Spark 3.4 in favour of `availableNow`. The checkpoint stores source offsets, commit logs and state, so a restarted query continues exactly where it stopped. Output modes: append writes only new final rows, update writes rows that changed in this batch, complete rewrites the whole result each time. For a running count per bank without a watermark, I use update mode.

## Full answer

**Triggers**

| Trigger | PySpark | Behaviour | Use when |
|---|---|---|---|
| Default (not set) | nothing | Next micro-batch starts right after the previous one | Low latency, cluster always on |
| Fixed interval | `.trigger(processingTime="1 minute")` | Starts a batch every interval; if a batch runs long, the next starts right away | Steady latency, fewer small files |
| Available now | `.trigger(availableNow=True)` | Processes all data available at start, possibly in several batches (respecting rate limits like `maxFilesPerTrigger`), then stops | Incremental batch from a scheduler, every 15 minutes or daily |
| Once (deprecated) | `.trigger(once=True)` | One single batch, then stop; ignores rate limits | Old code; move it to `availableNow` |
| Continuous (experimental) | `.trigger(continuous="1 second")` | Experimental low-latency mode with limited operations | Rare; check your platform supports it |

On Databricks, the docs advise always setting a trigger, because the default polls the source constantly, which can create many storage API calls.

**Checkpoint location**

Set it per query with `.option("checkpointLocation", ...)`. It holds:

- **Offsets log:** which source offsets (Kafka offsets, files) each batch planned to read. Written before the batch runs.
- **Commits log:** which batches finished writing. Written after the sink commit.
- **State store:** running aggregates, deduplication keys, join buffers, for stateful queries.
- **Metadata:** the query id.

On restart, Spark compares the offset and commit logs. A batch that was planned but not committed is run again with the same offsets. That is why the sink must be idempotent or transactional to avoid duplicates.

Rules: one checkpoint per query, on reliable storage (ADLS, S3, GCS, Unity Catalog volume), never shared, and never inside the folder the query reads from. Some query changes (like changing aggregation keys) are not compatible with an old checkpoint and need a new one.

**Output modes**

| Mode | What is written each batch | Works with |
|---|---|---|
| Append (default) | Only new rows that will never change | Queries without aggregation, joins, aggregations with a watermark (row written once its window is final) |
| Update | Only rows that changed in this batch | Aggregations, with or without watermark |
| Complete | The whole result table every batch | Aggregations only; state is never cleaned, so the result must stay small |

**Example: running count of UPI payments per bank (not run here)**

```python
from pyspark.sql.functions import col, from_json
from pyspark.sql.types import StructType, StringType, DoubleType, TimestampType

schema = (StructType()
          .add("txn_id", StringType())
          .add("bank", StringType())
          .add("amount_inr", DoubleType())
          .add("event_time", TimestampType()))

payments = (spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "broker1:9092")
    .option("subscribe", "upi-payments")
    .option("startingOffsets", "latest")
    .load()
    .select(from_json(col("value").cast("string"), schema).alias("p"))
    .select("p.*"))

counts = payments.groupBy("bank").count().withColumnRenamed("count", "txn_count")

def write_counts(batch_df, batch_id):
    # Upsert so a re-run batch does not double count
    batch_df.createOrReplaceTempView("updates")
    batch_df.sparkSession.sql("""
        MERGE INTO main.payments.bank_counts t
        USING updates s ON t.bank = s.bank
        WHEN MATCHED THEN UPDATE SET t.txn_count = s.txn_count
        WHEN NOT MATCHED THEN INSERT *
    """)

(counts.writeStream
    .outputMode("update")
    .foreachBatch(write_counts)
    .option("checkpointLocation", "/Volumes/main/payments/checkpoints/bank_counts")
    .trigger(processingTime="1 minute")
    .start())
```

Why update mode: the count for HDFC changes every minute, so only changed banks are written. Append is not allowed for an aggregation without a watermark, because no row is ever final. Complete would also work here since there are only a few dozen banks, but it rewrites everything every batch.

Docs: https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html · https://spark.apache.org/docs/3.5.7/ss-migration-guide.html · https://docs.databricks.com/aws/en/structured-streaming/triggers.md

## Follow-ups they ask

- **What is the difference between `availableNow` and `once`?** Both stop after the available data is processed. `availableNow` can split the work into several batches and respects rate limits, so a big backlog does not run as one huge batch. `once` is deprecated.
- **Can you delete the checkpoint to "fix" a stuck stream?** Only if you accept reprocessing or data loss. A new checkpoint starts from the source's starting position, for example `startingOffsets`, and loses all state.
- **Does Spark commit Kafka offsets to the consumer group?** Not for its own progress. Structured Streaming tracks Kafka offsets in the checkpoint, not in Kafka's committed offsets.
- **How do you control batch size?** Source options like `maxOffsetsPerTrigger` for Kafka or `maxFilesPerTrigger` and `maxBytesPerTrigger` for files.
- **Why use `foreachBatch`?** To use batch writers inside a stream: `MERGE` into Delta, writing to JDBC, or writing to several sinks. It gives at-least-once by default, so make the write idempotent.

## Common mistakes

- Using `once=True` in new code.
- Sharing one checkpoint folder between two queries, or reusing it after changing the query logic.
- Using complete mode on a large, high-cardinality aggregation, so state and output keep growing.
- Expecting append mode to show partial counts.
- Forgetting the checkpoint is what gives exactly-once processing; without it a restart re-reads from the start option.

## Related questions

- [Watermarks and late data in stateful aggregations](st-0004-watermarks-late-data-windowed-aggregation.md)
- [Exactly-once in streaming: idempotent sinks, checkpoints and transactions](st-0005-exactly-once-streaming-idempotent-sinks-transactions.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [The small files problem](../spark-pyspark/sp-0013-small-files-problem.md)

---

**Darunz** · Darun N · Chennai
