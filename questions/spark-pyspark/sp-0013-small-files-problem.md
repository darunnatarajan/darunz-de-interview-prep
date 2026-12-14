---
id: sp-0013
title: The small files problem in Spark and how to fix it
topic: spark-pyspark/file-sizing
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario, system-design]
platforms: [spark, databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# The small files problem in Spark and how to fix it

## Question

Your data lake table has hundreds of thousands of files of a few KB each, and queries on it are slow. What causes the small files problem, why does it hurt, and how do you fix and prevent it?

## 30-second answer

Small files come from writes where many tasks each write their own file, like 200 shuffle partitions times many date folders, from frequent small appends or streaming micro-batches, and from partitioning on a high-cardinality column. They hurt because listing, opening and reading metadata for each file costs more than reading its data, and each file can become a tiny task. I fix the write with `coalesce` or `repartition` on the partition column before writing, and on Delta I run `OPTIMIZE` and turn on optimized writes and auto compaction.

## Full answer

**Where small files come from**

- **Shuffle partitions x partition folders.** Each write task writes one file for every partition value it holds.
- **Frequent small writes.** A job that appends every 5 minutes, or a streaming query with short micro-batches, adds new files each time.
- **Over-partitioning.** `partitionBy("customer_id")` or `partitionBy("order_date", "city", "store_id")`.

**Why they hurt**

- Listing and opening each file is a call to cloud storage, which is slow compared with reading data.
- The driver tracks metadata for every file, and query planning slows down.
- Many tiny read tasks, each with scheduling overhead.
- Small Parquet files compress less well and give weaker min/max statistics for skipping.

**Example of the problem**

```python
from pyspark.sql import functions as F

daily = (orders.groupBy("order_date", "city")
               .agg(F.sum("amount_inr").alias("total_inr")))   # 200 shuffle partitions by default

daily.write.mode("overwrite").partitionBy("order_date").parquet("/gold/daily_city")
```

If the data covers 30 dates and every one of the 200 tasks holds rows for every date, Spark can write up to 200 x 30 = 6,000 tiny files. AQE may merge some shuffle partitions, but the pattern stays.

**Fix 1: shape the data before writing**

```python
# One task per date, so one file per date folder
(daily.repartition("order_date")
      .write.mode("overwrite")
      .partitionBy("order_date")
      .parquet("/gold/daily_city"))

# Small unpartitioned output: merge to a few files
summary.coalesce(4).write.mode("overwrite").parquet("/gold/summary")

# Large dates: cap rows per file so one huge date does not become one huge file
(big.repartition("order_date")
    .write.option("maxRecordsPerFile", 5_000_000)
    .partitionBy("order_date")
    .mode("overwrite")
    .parquet("/gold/orders_by_date"))
```

**Fix 2: compact on Delta Lake**

```sql
-- Bin-pack small files into larger ones
OPTIMIZE sales.orders;

-- Only recent partitions (the WHERE clause can use partition columns only)
OPTIMIZE sales.orders WHERE order_date >= '2026-12-01';

-- Compact and co-locate rows by a column used in filters
OPTIMIZE sales.orders ZORDER BY (customer_id);

-- OPTIMIZE keeps the old files for time travel; VACUUM removes them
-- after the retention period (7 days by default)
VACUUM sales.orders;
```

**Fix 3: prevent it on Databricks**

```sql
ALTER TABLE sales.orders SET TBLPROPERTIES (
  'delta.autoOptimize.optimizeWrite' = 'true',   -- shuffle before write for fewer, larger files
  'delta.autoOptimize.autoCompact'   = 'true'    -- compact small files right after a write
);
```

- **Optimized writes** add a shuffle so each partition gets fewer, bigger files.
- **Auto compaction** runs a small compaction after a write finishes, on the partitions that were just written.
- For Unity Catalog managed tables, predictive optimization can run `OPTIMIZE` for you.
- For streaming, use a longer trigger interval where latency allows, and compact on a schedule.

**Reading side.** When Spark reads, it packs several small files into one read partition up to `spark.sql.files.maxPartitionBytes` (128 MB by default). That reduces the task count, but the listing and opening cost per file is still there, so compaction is the real fix.

## Follow-ups they ask

- **`coalesce` or `repartition` before the write?** `coalesce(n)` is cheaper but can make the last stage run with only `n` tasks. `repartition(n)` or `repartition("col")` adds a shuffle but keeps the upstream work parallel and gives even files.
- **What file size should you aim for?** Roughly 128 MB to 1 GB per file for analytics tables. Bigger tables can use bigger files.
- **Does `OPTIMIZE` block readers or writers?** Readers keep working on the current snapshot. It can conflict with concurrent writers that change the same files, so schedule it when writes are quiet.
- **Fix for plain Parquet without Delta?** A periodic job that reads a partition, repartitions it and overwrites it, with dynamic partition overwrite so other partitions are untouched.

## Common mistakes

- Using `coalesce(1)` on a large output, so one task does all the work.
- Running `OPTIMIZE` and expecting storage to shrink right away, without `VACUUM`.
- Partitioning on a high-cardinality column and then fighting small files forever.
- Setting `spark.sql.shuffle.partitions` very low just to get fewer files, which slows every other shuffle in the job.

## Related questions

- [Difference between repartition and coalesce in Spark](sp-0001-repartition-vs-coalesce.md)
- [partitionBy on write vs bucketing, and partition pruning](sp-0008-partitionby-vs-bucketing-partition-pruning.md)
- [Adaptive Query Execution: what it changes at runtime](sp-0007-adaptive-query-execution.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
