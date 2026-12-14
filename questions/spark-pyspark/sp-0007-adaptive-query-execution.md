---
id: sp-0007
title: "Adaptive Query Execution: what it changes at runtime"
topic: spark-pyspark/performance-tuning
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Adaptive Query Execution: what it changes at runtime

## Question

What is Adaptive Query Execution (AQE) in Spark? What does it change while the query is running, and how do you know it did something?

## 30-second answer

AQE re-optimizes a query while it runs, using real statistics from finished shuffle stages instead of guesses made before the run. It does three main things: it merges many small shuffle partitions into fewer, right-sized ones; it switches a sort-merge join to a broadcast join when one side turns out to be small; and it splits skewed partitions in sort-merge joins. It is on by default since Spark 3.2, and you see its work in the final plan in the Spark UI.

## Full answer

**How it works.** Without AQE, Spark fixes the whole physical plan before running. With AQE, Spark breaks the plan into query stages at each shuffle or broadcast exchange. When a stage finishes, Spark knows the real size of every shuffle partition. It uses those numbers to re-plan the stages that have not run yet.

**The three main optimizations**

| Feature | Problem it fixes | What AQE does | Config |
|---|---|---|---|
| Coalesce shuffle partitions | 200 shuffle partitions, most of them tiny | Merges neighbouring small partitions to reach a target size | `spark.sql.adaptive.coalescePartitions.enabled` |
| Switch join strategy | Planner thought both sides were big | Turns a sort-merge join into a broadcast hash join if a side is small after its stage runs | `spark.sql.adaptive.autoBroadcastJoinThreshold` (falls back to the normal broadcast threshold) |
| Skew join | One partition far larger than the rest | Splits the large partition into smaller pieces and copies the matching part of the other side | `spark.sql.adaptive.skewJoin.enabled` |

The master switch is `spark.sql.adaptive.enabled`, true by default since Spark 3.2 and on by default in Databricks.

**Example**

```python
from pyspark.sql import functions as F

orders = spark.read.parquet("/data/orders")              # 500 GB
stores = spark.read.parquet("/data/stores")              # 2 GB, too big to broadcast by size estimate

chennai_stores = stores.filter(F.col("city") == "Chennai")   # actually only 5 MB after the filter

result = orders.join(chennai_stores, "store_id")
result.write.mode("overwrite").parquet("/out/chennai_orders")
```

Before running, Spark may plan a sort-merge join, because it cannot tell how much the filter removes. After the `stores` side finishes its stage, AQE sees it is only about 5 MB and switches to a broadcast hash join. It also merges the 200 shuffle partitions into a handful.

**How to see it**

- `result.explain()` before running shows `AdaptiveSparkPlan isFinalPlan=false`. That is the starting plan.
- After the action, the SQL / DataFrame tab in the Spark UI shows the final plan (`isFinalPlan=true`). Look for a `BroadcastHashJoin` where you expected a `SortMergeJoin`, shuffle read nodes marked as coalesced, or a skew note on the join.

**What it does not do**

- It does not fix a bad join order or a missing filter in your code.
- It can split skew only for certain cases, mainly sort-merge joins. Skew in a plain `groupBy` still needs salting or a two-step aggregation.
- It does not apply to streaming queries.
- A runtime switch to broadcast still pays for the shuffle write that already happened. Broadcasting up front, with a hint, is cheaper when you already know the table is small.

## Follow-ups they ask

- **Do you still need to tune `spark.sql.shuffle.partitions`?** Less often. With AQE you can set it a bit higher and let AQE merge partitions down. The default is 200.
- **When is a partition counted as skewed?** When it is several times bigger than the median partition and also above a size threshold. Both are configurable under `spark.sql.adaptive.skewJoin.*`.
- **Why did AQE not kick in?** It is off, the query has no shuffle, it is a streaming query, or the case is not covered (for example a skewed `groupBy`).
- **How is AQE different from the cost-based optimizer (CBO)?** CBO uses table statistics collected before the query. AQE uses real numbers from stages that already ran in this query.

## Common mistakes

- Saying AQE re-plans the entire query from scratch. It only re-plans stages that have not started.
- Turning AQE off while debugging and forgetting to turn it back on.
- Expecting AQE to fix every kind of skew.

## Related questions

- [Broadcast join vs sort-merge join vs shuffle hash join](sp-0005-spark-join-strategies.md)
- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)
- [Difference between repartition and coalesce in Spark](sp-0001-repartition-vs-coalesce.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
