---
id: sp-0006
title: cache() vs persist() and storage levels in Spark
topic: spark-pyspark/caching
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark, scenario]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# cache() vs persist() and storage levels in Spark

## Question

What is the difference between `cache()` and `persist()` in Spark? What storage levels are there, and when can caching make a job slower?

## 30-second answer

Both keep a DataFrame's computed data on the executors so later actions reuse it instead of recomputing from the source. `cache()` is `persist()` with the default storage level, which for DataFrames is memory and disk. `persist()` lets me choose the level, such as `MEMORY_ONLY`, `MEMORY_AND_DISK` or `DISK_ONLY`. Caching is lazy, so it fills on the first action. It helps only when the same DataFrame is used more than once, and it hurts when it fills executor memory, is used once, or holds stale data.

## Full answer

**cache vs persist**

| | `cache()` | `persist(level)` |
|---|---|---|
| Storage level | Default only | Your choice |
| DataFrame default | Memory and disk (`MEMORY_AND_DISK`; PySpark shows it as `MEMORY_AND_DISK_DESER`) | Same default if no level is given |
| RDD default | `MEMORY_ONLY` | Same default if no level is given |

**Common storage levels**

| Level | Where data goes | Note |
|---|---|---|
| `MEMORY_ONLY` | Memory | Partitions that do not fit are recomputed when needed |
| `MEMORY_AND_DISK` | Memory, then disk | Partitions that do not fit go to local disk |
| `DISK_ONLY` | Local disk | Saves memory, slower to read |
| `..._2` (for example `MEMORY_AND_DISK_2`) | Two copies on two executors | Faster recovery, double the space |
| `OFF_HEAP` | Off-heap memory | Needs off-heap memory enabled |

**Example**

```python
from pyspark import StorageLevel
from pyspark.sql import functions as F

txns = (spark.read.parquet("/data/upi_txns")
             .filter(F.col("txn_date") == "2026-12-01")
             .select("txn_id", "state", "merchant_id", "amount_inr"))

txns.persist(StorageLevel.MEMORY_AND_DISK)   # or simply txns.cache()
txns.count()                                 # action: this fills the cache

by_state = txns.groupBy("state").agg(F.sum("amount_inr").alias("total_inr"))
by_merchant = txns.groupBy("merchant_id").agg(F.count("*").alias("txn_count"))

by_state.write.mode("overwrite").parquet("/out/by_state")        # reads from cache
by_merchant.write.mode("overwrite").parquet("/out/by_merchant")  # reads from cache

txns.unpersist()                              # free the memory when done
```

Without the cache, both writes would read and filter the source again.

**When caching hurts**

- **Used once.** Caching adds the cost of storing the data with no reuse.
- **Too big for memory.** It pushes out other cached data and leaves less room for joins and aggregations, causing spills, long garbage collection pauses or out-of-memory errors.
- **Cached too early.** Caching before a filter or column selection stores much more data than needed. Filter and select first.
- **Stale data.** The cache keeps a snapshot. If the source table changes during a long job or notebook session, you keep reading old rows until you unpersist.
- **Forgotten caches.** In shared clusters and long notebooks, caches pile up. Call `unpersist()` or `spark.catalog.clearCache()`.

**Checking it.** The Storage tab in the Spark UI shows each cached DataFrame, its level, the fraction cached and its size in memory and on disk.

## Follow-ups they ask

- **Is `cache()` an action?** No. It only marks the DataFrame. The first action computes and stores it.
- **Cache vs checkpoint?** A cache keeps the lineage and lives only for the application. `checkpoint()` writes the data to reliable storage and cuts the lineage, which helps with very long iterative plans.
- **Cache vs writing to a table?** If many jobs need the data, or it must survive a cluster restart, write it to a Delta or Parquet table instead.
- **What about Databricks disk cache?** That is a separate feature that keeps copies of remote Parquet or Delta files on the worker's local disk. It is automatic and is not the same as `df.cache()`.

## Common mistakes

- Calling `cache()` and expecting the data to be cached immediately.
- Caching every DataFrame "to make it faster".
- Never calling `unpersist()` in a long pipeline.

## Related questions

- [Transformations vs actions and lazy evaluation](sp-0003-transformations-vs-actions-lazy-evaluation.md)
- [Executor memory and OOM errors](sp-0012-executor-memory-and-oom-errors.md)
- [Spark architecture - driver, executors, jobs, stages and tasks](sp-0002-spark-architecture.md)

---

**Darunz** · Darun N · Chennai
