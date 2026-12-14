---
id: sp-0005
title: Broadcast join vs sort-merge join vs shuffle hash join
topic: spark-pyspark/joins
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Broadcast join vs sort-merge join vs shuffle hash join

## Question

What join strategies does Spark use? Explain broadcast hash join, sort-merge join and shuffle hash join, and how Spark decides which one to use.

## 30-second answer

A broadcast hash join copies the small table to every executor, so the big table is not shuffled. Spark picks it when one side is under `spark.sql.autoBroadcastJoinThreshold`, which is 10 MB by default, or when I add a broadcast hint. A sort-merge join shuffles both sides by the join key, sorts them and merges them. It is the default for two large tables and can spill to disk, so it is safe. A shuffle hash join shuffles both sides but builds a hash table of the smaller side in each partition instead of sorting. Spark picks it only with a hint, or when sort-merge join is set as not preferred and one side is small enough per partition.

## Full answer

| | Broadcast hash join | Shuffle hash join | Sort-merge join |
|---|---|---|---|
| Shuffle | None on the big side | Both sides | Both sides |
| Sort | No | No | Yes, both sides |
| Memory need | Whole small table on every executor and the driver | One partition of the build side in memory per task | Low, can spill |
| Best for | Big fact x small dimension | One side clearly smaller, but too big to broadcast | Two large tables |
| Plan name | `BroadcastHashJoin` | `ShuffledHashJoin` | `SortMergeJoin` |

**How Spark chooses, for an equi-join (`a.key = b.key`)**

1. If there is a join hint, Spark follows it where possible: `broadcast`, `shuffle_hash`, `merge` or `shuffle_replicate_nl`.
2. Otherwise, if one side's estimated size is under `spark.sql.autoBroadcastJoinThreshold` (10 MB by default in open source Spark) and the join type allows that side to be broadcast, it uses a broadcast hash join.
3. Otherwise it normally uses sort-merge join, because `spark.sql.join.preferSortMergeJoin` is true by default. Shuffle hash join is picked only if that setting is false and one side is small enough per partition, or with a hint.

For joins without an equality condition (like `a.ts BETWEEN b.start AND b.end`), Spark uses a broadcast nested loop join or a cartesian product, which can be very slow.

**Which side can be broadcast** depends on the join type. In a left outer join, only the right side can be broadcast. In a full outer join, neither side can, so it cannot be a broadcast join.

**Code**

```python
from pyspark.sql.functions import broadcast

orders = spark.read.parquet("/data/orders")          # large
cities = spark.read.parquet("/data/dim_city")        # a few hundred rows

# 1. Broadcast hint
j1 = orders.join(broadcast(cities), "city_id")

# 2. Ask for a shuffle hash join
j2 = orders.join(cities.hint("shuffle_hash"), "city_id")

# 3. Ask for a sort-merge join
j3 = orders.join(cities.hint("merge"), "city_id")

j1.explain()    # look for BroadcastHashJoin in the physical plan
```

**AQE changes this at runtime.** With Adaptive Query Execution (on by default since Spark 3.2), Spark checks the real size of each side after its shuffle stage. If a side turns out to be small, it switches a planned sort-merge join to a broadcast hash join. This helps when a filter made a big table small and the planner could not know it.

**Trade-offs to mention**

- Broadcast is fastest, but the small table is collected to the driver first and copied to every executor. Broadcasting something too big causes driver or executor out-of-memory errors.
- Sort-merge join is the most robust, but sorting both sides costs CPU and time.
- Shuffle hash join skips the sort, but if one partition of the build side does not fit in memory, the task can fail.

## Follow-ups they ask

- **The planner did not broadcast a table you know is small. Why?** Its size estimate may be wrong, for example after a complex filter, a UDF, or missing table statistics. Use the `broadcast` hint or let AQE convert it at runtime.
- **How do you turn off automatic broadcast?** Set `spark.sql.autoBroadcastJoinThreshold` to `-1`. Hints still work.
- **How does a broadcast join help with skew?** The big table is not shuffled, so a hot key never piles up in one partition.
- **What if hints are on both sides?** Spark gives priority in the order broadcast, then merge, then shuffle hash, then shuffle replicate nested loop.
- **Why might a broadcast join be slower?** If the "small" table is a few GB, sending it to every executor and holding it in memory can cost more than a shuffle.

## Common mistakes

- Saying the broadcast threshold is a hard rule. A hint can broadcast larger tables, and AQE can broadcast at runtime.
- Broadcasting the large side by mistake, for example `broadcast(orders)`.
- Expecting a full outer join to be broadcast.
- Raising the threshold to several GB without checking driver and executor memory.

## Related questions

- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)
- [Adaptive Query Execution: what it changes at runtime](sp-0007-adaptive-query-execution.md)
- [partitionBy on write vs bucketing, and partition pruning](sp-0008-partitionby-vs-bucketing-partition-pruning.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
