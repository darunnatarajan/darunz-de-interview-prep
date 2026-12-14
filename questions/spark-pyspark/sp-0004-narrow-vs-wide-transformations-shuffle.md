---
id: sp-0004
title: Narrow vs wide transformations and what a shuffle is
topic: spark-pyspark/core-concepts
level: [1-3y, 3-5y]
difficulty: easy
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Narrow vs wide transformations and what a shuffle is

## Question

What is the difference between narrow and wide transformations in Spark? What is a shuffle, and why is it expensive?

## 30-second answer

In a narrow transformation, each output partition needs data from only one input partition, so it runs inside the same task with no data movement. `filter`, `select` and `withColumn` are narrow. In a wide transformation, an output partition needs rows from many input partitions, so Spark has to shuffle: redistribute rows across executors by key. `groupBy`, `join`, `distinct` and `orderBy` are wide. A shuffle writes data to disk, sends it over the network and starts a new stage, so it is usually the most expensive part of a job.

## Full answer

| | Narrow | Wide |
|---|---|---|
| Input per output partition | One partition (or a fixed few) | Many partitions |
| Data movement | None | Shuffle across executors |
| Stage boundary | No | Yes, starts a new stage |
| Examples | `select`, `filter`, `withColumn`, `union`, `coalesce`, `sample` | `groupBy().agg()`, `join` (non-broadcast), `distinct`, `dropDuplicates`, `orderBy`, `repartition`, window with `partitionBy` |

**What happens in a shuffle**

1. **Shuffle write (map side).** Each task in the current stage splits its rows by the target partition, usually `hash(key) % number_of_partitions`, and writes them to local disk on its executor.
2. **Shuffle read (reduce side).** Each task in the next stage fetches its piece from every executor over the network, then aggregates, joins or sorts.

**Why it is expensive**

- Rows are serialized, written to disk, sent over the network and read back.
- All tasks of the first stage must finish before the next stage can start.
- If keys are uneven, one partition gets most of the rows (data skew).

**Seeing it in the plan**

```python
from pyspark.sql import functions as F

orders = spark.read.parquet("/data/orders")
totals = (orders.filter(F.col("status") == "DELIVERED")
                .groupBy("city")
                .agg(F.sum("amount_inr").alias("total_inr")))
totals.explain()
```

The physical plan, trimmed, looks roughly like this:

```
HashAggregate(keys=[city], functions=[sum(amount_inr)])
+- Exchange hashpartitioning(city, 200)
   +- HashAggregate(keys=[city], functions=[partial_sum(amount_inr)])
      +- Filter (status = DELIVERED)
         +- FileScan parquet ...
```

`Exchange` is the shuffle. The 200 is `spark.sql.shuffle.partitions`, whose default is 200. Notice the `partial_sum` before the `Exchange`: Spark sums inside each partition first, so it shuffles one row per city per partition, not every order.

**Reducing shuffle cost**

- Filter and select columns before the wide step, so less data moves.
- Broadcast a small table in a join so the big table does not shuffle.
- Avoid extra `repartition` or `orderBy` calls that the result does not need.
- Keep AQE on so Spark can merge small shuffle partitions and split skewed ones.

## Follow-ups they ask

- **Is `coalesce` narrow or wide?** Narrow. It merges existing partitions without a full shuffle. `repartition` is wide.
- **Is every join wide?** No. A broadcast join sends the small table to every executor and the big table is not shuffled.
- **Where do shuffle files live?** On the executors' local disks. If an executor is lost, its shuffle files may need to be recomputed.
- **How do you find the shuffle in the Spark UI?** In the Stages tab, look at the Shuffle Read and Shuffle Write columns for each stage.

## Common mistakes

- Thinking `distinct` or `dropDuplicates` is cheap. Both shuffle the whole dataset.
- Thinking more shuffle partitions always help. Too many gives tiny tasks and scheduling overhead; too few gives huge tasks and spills.
- Forgetting that `orderBy` on the full dataset is a wide, expensive step, often added only for display.

## Related questions

- [Difference between repartition and coalesce in Spark](sp-0001-repartition-vs-coalesce.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](sp-0005-spark-join-strategies.md)
- [Adaptive Query Execution: what it changes at runtime](sp-0007-adaptive-query-execution.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
