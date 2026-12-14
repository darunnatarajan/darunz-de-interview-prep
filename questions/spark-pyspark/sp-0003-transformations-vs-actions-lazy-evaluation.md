---
id: sp-0003
title: Transformations vs actions and lazy evaluation in Spark
topic: spark-pyspark/core-concepts
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Transformations vs actions and lazy evaluation in Spark

## Question

What is the difference between a transformation and an action in Spark? What does lazy evaluation mean, and why does Spark work this way?

## 30-second answer

A transformation, like `filter`, `select`, `withColumn` or `join`, returns a new DataFrame and only adds a step to the plan. Nothing runs yet. An action, like `count`, `show`, `collect` or `write`, asks for a result, so Spark runs a job. Lazy evaluation means Spark waits until an action, then looks at the whole plan and optimizes it, for example by pushing filters down to the source and reading only the needed columns.

## Full answer

| | Transformations | Actions |
|---|---|---|
| Returns | A new DataFrame (a plan) | A value to the driver, or data written out |
| Runs a job? | No | Yes |
| Examples | `select`, `filter`, `where`, `withColumn`, `join`, `groupBy().agg()`, `orderBy`, `distinct`, `union`, `repartition` | `show`, `count`, `collect`, `take`, `first`, `toPandas`, `write...save`, `foreach` |

```python
from pyspark.sql import functions as F

txns = spark.read.parquet("/data/upi_txns")            # columns: txn_id, city, amount_inr, status, ...

# Transformations: nothing runs here, Spark only builds a plan
chennai = (txns
           .filter(F.col("city") == "Chennai")
           .filter(F.col("status") == "SUCCESS")
           .select("txn_id", "amount_inr"))

chennai.explain()      # shows the plan, still no job

# Action: now Spark runs a job
print(chennai.count())
```

**Why lazy evaluation helps**

- **Whole-plan optimization.** The Catalyst optimizer sees all steps together. It can merge the two filters, push them down into the Parquet scan, and read only `txn_id`, `amount_inr` and the filter columns instead of every column.
- **No wasted work.** Steps whose results are never used are never computed.
- **Fault tolerance.** Spark keeps the lineage (the list of steps), so a lost partition can be recomputed.

**What to watch for**

- **Each action reruns the plan.** If you call `count()` and then `write` on the same DataFrame, Spark reads and filters the source twice, unless you cache it.
- **Errors can show up late.** In classic PySpark, a wrong column name fails right away, because Spark checks the plan when you build it. But data errors, like a bad cast or an exception inside a UDF, only appear when an action runs, often many lines later.
- **Some reads run a job early.** `spark.read.csv(path, header=True, inferSchema=True)` scans the data to guess types, so you see a job before any action. Passing a schema avoids that.

## Follow-ups they ask

- **Is `groupBy` an action?** No. `groupBy().agg()` is a transformation. It only runs when an action is called.
- **Is `cache()` an action?** No. It marks the DataFrame for caching. The data is cached the first time an action computes it.
- **How do you see the plan without running it?** `df.explain()`, or `df.explain(mode="formatted")` for a cleaner view.
- **Why does `show()` sometimes finish fast on a huge table?** It needs only the first 20 rows, so Spark can stop after reading a few partitions.

## Common mistakes

- Timing a transformation and saying it is fast. It did nothing yet; the cost appears at the action.
- Calling `count()` "just to check" inside a pipeline, which triggers a full extra job each time.
- Thinking `collect()` is safe on big data because it is "just an action". It pulls every row to the driver.

## Related questions

- [Spark architecture - driver, executors, jobs, stages and tasks](sp-0002-spark-architecture.md)
- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)
- [cache() vs persist() and storage levels](sp-0006-cache-vs-persist-storage-levels.md)

---

**Darunz** · Darun N · Chennai
