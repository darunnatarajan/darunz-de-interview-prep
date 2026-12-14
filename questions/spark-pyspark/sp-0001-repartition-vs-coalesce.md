---
id: sp-0001
title: Difference between repartition and coalesce in Spark
topic: spark-pyspark/partitioning
level: [1-3y, 3-5y]
difficulty: easy
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark, scenario]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Difference between repartition and coalesce in Spark

## Question

What is the difference between `repartition()` and `coalesce()` in Spark? When would you use each?

## 30-second answer

`repartition(n)` does a full shuffle and gives `n` roughly equal partitions. It can increase or decrease the count, and it can partition by a column. `coalesce(n)` only reduces the count. It merges existing partitions without a full shuffle, so it is cheaper, but the partitions can be uneven. I use `coalesce` to write fewer output files after a filter, and `repartition` when I need more parallelism or data grouped by a key.

## Full answer

| | `repartition(n)` / `repartition(col)` | `coalesce(n)` |
|---|---|---|
| Shuffle | Full shuffle | No full shuffle (narrow dependency) |
| Direction | Increase or decrease | Decrease only |
| Partition sizes | Roughly equal | Can be uneven |
| By column | Yes, hash partitioning on the column | No |
| Cost | Higher (network and disk) | Lower |

```python
df = spark.read.parquet("/Volumes/main/sales/landing/orders")

# After a heavy filter, 200 partitions may each hold a few rows.
# Merge them before writing so you get 8 files instead of 200 tiny ones.
small = df.filter("order_status = 'CANCELLED'")
small.coalesce(8).write.mode("overwrite").parquet("/tmp/cancelled_orders")

# Spread the data evenly across more tasks, grouped by customer_id,
# before an expensive per-customer operation.
by_customer = df.repartition(64, "customer_id")
```

The catch with `coalesce`: because it is a narrow dependency, Spark folds it into the stage before it. `df.filter(...).coalesce(1)` can make the **whole** stage, including the filter, run in one task. If the upstream work is heavy, `repartition(1)` can be faster, because the heavy part still runs in parallel and only the final shuffle goes to one partition.

On Spark 3 with Adaptive Query Execution (on by default since Spark 3.2), Spark also merges small shuffle partitions automatically after a shuffle, so you often need neither call just to fix the shuffle partition count.

## Follow-ups they ask

- **What does `spark.sql.shuffle.partitions` control?** The number of partitions after a shuffle (joins, aggregations). The default is 200.
- **How do you avoid small files when writing?** `coalesce` or `repartition` before the write, or on Delta Lake use optimized writes, auto compaction and `OPTIMIZE`.
- **What is `repartitionByRange`?** It range-partitions by a column, so each partition holds a sorted range of values, which is useful before writing data sorted by date.
- **How do you check the partition count?** `df.rdd.getNumPartitions()`.

## Common mistakes

- Saying `coalesce` can increase partitions. It cannot; it returns the same count.
- Using `coalesce(1)` on a large DataFrame and making one task do all the work.
- Repartitioning before every step "to be safe", which adds shuffles.

## Related questions

- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
