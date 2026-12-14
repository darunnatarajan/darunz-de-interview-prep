---
id: sp-0012
title: Executor memory and OOM errors in Spark - causes and fixes
topic: spark-pyspark/memory-management
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario, managerial]
platforms: [spark, databricks, aws-emr, aws-glue]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Executor memory and OOM errors in Spark - causes and fixes

## Question

Your Spark job fails with out-of-memory errors. How is executor memory organized, what usually causes OOM on the driver and on executors, and how do you fix it?

## 30-second answer

First I check where it failed: driver or executor. Driver OOM usually comes from `collect()`, `toPandas()` or broadcasting a large table. Executor OOM usually comes from skewed keys, too few partitions so each task is huge, very large broadcasts, or caching too much. If the error says the container was killed for exceeding memory limits, the problem is off-heap memory, so I raise `spark.executor.memoryOverhead`. I fix the cause first, such as more partitions, skew handling or not collecting, and add memory only after that.

## Full answer

**How executor memory is laid out**

| Part | Size | Used for |
|---|---|---|
| `spark.executor.memory` | What you set, for example `8g` | JVM heap |
| Reserved | 300 MB of the heap | Spark internals |
| Unified memory | (heap - 300 MB) x `spark.memory.fraction` (default 0.6) | Shared by execution (joins, sorts, aggregations, shuffles) and storage (cache, broadcast). `spark.memory.storageFraction` (default 0.5) is the part of it protected for cached data |
| User memory | The rest of the heap | Your objects, UDF data structures, metadata |
| `spark.executor.memoryOverhead` | Default max(384 MB, 10% of executor memory) | Off-heap: JVM overhead, network buffers, and usually Python worker processes |

The container that YARN or Kubernetes gives the executor is about heap + overhead. All running tasks on an executor share its execution memory, so 4 cores means up to 4 tasks splitting it.

**Reading the error**

| Error | Where | Usual meaning |
|---|---|---|
| `java.lang.OutOfMemoryError: Java heap space` or `GC overhead limit exceeded` | Driver or executor | Heap too small for the data in one task, or on the driver |
| `Total size of serialized results ... is bigger than spark.driver.maxResultSize` | Driver | Too much data sent back to the driver (default limit 1g) |
| Container killed for exceeding memory limits (YARN), or pod `OOMKilled` with exit code 137 (Kubernetes) | Executor | Off-heap memory used up, often by Python workers or native buffers |
| `ExecutorLostFailure` after long GC pauses | Executor | Memory pressure; look at the executor logs for the real cause |

**Driver OOM: causes and fixes**

- `collect()` or `toPandas()` on a big DataFrame. Write the result to a table or file instead, or `limit()` before collecting.
- Broadcasting a large table. The driver collects the table before sending it. Lower the threshold or remove the broadcast hint.
- Very many small files or partitions, which means lots of metadata on the driver. Compact the files.

**Executor OOM: causes and fixes**

- **Skew.** One key holds a huge share of the rows, so one task gets far too much data. Keep AQE skew join on, broadcast the small side, or salt the hot keys.
- **Too few partitions.** Each task processes several GB. Raise `spark.sql.shuffle.partitions` (default 200) or `repartition` before the heavy step, and for reads lower `spark.sql.files.maxPartitionBytes` (default 128 MB).
- **`explode` or a bad join** that multiplies rows, for example a join on a non-unique key on both sides. Check row counts before and after.
- **Caching too much.** Unpersist what you no longer need; cache only data that is reused.
- **Python memory.** pandas UDFs or `applyInPandas` holding big groups in Python memory. Raise `spark.executor.memoryOverhead`, or set `spark.executor.pyspark.memory`, and keep groups small.

**Resource changes, after fixing the cause**

```bash
spark-submit \
  --executor-memory 8g \
  --executor-cores 4 \
  --conf spark.executor.memoryOverhead=2g \
  --conf spark.sql.shuffle.partitions=400 \
  daily_orders_job.py
```

- Fewer cores per executor gives each running task more memory.
- More overhead helps when the container is killed but the heap is not full.
- On Databricks you change the worker instance type and set Spark configs on the cluster. On AWS Glue you pick a larger worker type.

**How to investigate**

1. Spark UI, Stages tab: find the failed stage. Compare max and median task input, shuffle read and spill. A huge max means skew.
2. Executors tab: look for executors with high GC time or that were lost.
3. Executor logs: the first error, not the last one, shows the real cause.

## Follow-ups they ask

- **What is spill, and is it an error?** When execution memory is full, Spark writes sorted or hashed data to local disk and continues. It is slower but not a failure. Heavy spill is a sign of too few partitions or skew.
- **Why is the container killed when the heap still looks fine?** The off-heap part, such as Python workers, Arrow buffers or network buffers, went over the overhead limit. Raise `spark.executor.memoryOverhead`.
- **Is more memory always the fix?** No. If one key holds half the data, doubling memory only delays the failure. Fix the data distribution.
- **Many small executors or a few big ones?** A middle ground. Very large heaps get long GC pauses; very small executors cannot hold one large partition. Around 4 to 5 cores per executor is a common starting point.

## Common mistakes

- Increasing executor memory without looking at the Spark UI.
- Using `collect()` to "check" results inside a production job.
- Confusing driver memory with executor memory and raising the wrong one.
- Setting shuffle partitions very low "to reduce small files", which makes each task huge.

## Related questions

- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)
- [cache() vs persist() and storage levels](sp-0006-cache-vs-persist-storage-levels.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](sp-0005-spark-join-strategies.md)
- [Spark architecture - driver, executors, jobs, stages and tasks](sp-0002-spark-architecture.md)

---

**Darunz** · Darun N · Chennai
