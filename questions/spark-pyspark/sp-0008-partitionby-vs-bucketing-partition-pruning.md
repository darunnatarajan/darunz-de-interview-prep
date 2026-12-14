---
id: sp-0008
title: partitionBy on write vs bucketing, and partition pruning
topic: spark-pyspark/data-layout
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

# partitionBy on write vs bucketing, and partition pruning

## Question

What is the difference between `partitionBy` when writing data and bucketing (`bucketBy`)? What is partition pruning, and how do you choose a partition column?

## 30-second answer

`partitionBy("order_date")` writes one folder per value, like `order_date=2026-12-01/`. When a query filters on that column, Spark skips the other folders. That skipping is partition pruning. Bucketing hashes rows on a column into a fixed number of files and records that in the table metadata. If two tables are bucketed the same way on the join key, Spark can join them without a shuffle. I partition on a low-cardinality column that queries filter on, usually a date, and I use bucketing only for repeated large joins on plain Parquet tables, since Delta does not support it.

## Full answer

| | `partitionBy(col)` | `bucketBy(n, col)` |
|---|---|---|
| Layout | One folder per distinct value | Fixed `n` buckets, rows placed by hash of the column |
| Helps with | Filters on the column (pruning) | Joins and aggregations on the column (no shuffle) |
| Good column | Low cardinality, used in filters: date, country, region | High cardinality join key: `customer_id`, `order_id` |
| Works with | `save`, `parquet`, `saveAsTable`, Delta | Only `saveAsTable` (needs a metastore table), not Delta |
| Risk | Too many small folders and files if cardinality is high | Many files (tasks x buckets) if you do not repartition first |

**partitionBy and partition pruning**

```python
from pyspark.sql import functions as F

orders = spark.read.parquet("/raw/orders")

(orders.write
       .mode("overwrite")
       .partitionBy("order_date")
       .parquet("/curated/orders"))

# /curated/orders/order_date=2026-12-01/part-....parquet
# /curated/orders/order_date=2026-12-02/part-....parquet

dec1 = spark.read.parquet("/curated/orders").filter(F.col("order_date") == "2026-12-01")
dec1.explain()
```

In the plan, the file scan shows a `PartitionFilters` entry with the `order_date` condition. Spark lists and reads only the `order_date=2026-12-01` folder.

Pruning works when the filter uses only partition columns. An expression on the partition column, like `F.year("order_date") == 2026`, can still prune, because Spark checks it against each folder value. A Python UDF in the filter generally stops pruning. Filters on other columns rely on Parquet row-group statistics instead, which skip less.

**Dynamic partition pruning** (Spark 3.0 and later). If you join a large fact table partitioned by `order_date` with a small dimension filtered at runtime, for example `dim_date` where `is_festival_day = true`, Spark uses the dimension's result to prune the fact table's partitions during the join.

**Bucketing**

```python
customers = spark.read.parquet("/raw/customers")

(orders.repartition(16, "customer_id")       # keeps the file count near 16
       .write
       .format("parquet")
       .bucketBy(16, "customer_id")
       .sortBy("customer_id")
       .mode("overwrite")
       .saveAsTable("sales.orders_bucketed"))

(customers.repartition(16, "customer_id")
          .write
          .format("parquet")
          .bucketBy(16, "customer_id")
          .mode("overwrite")
          .saveAsTable("sales.customers_bucketed"))

joined = spark.table("sales.orders_bucketed").join(
    spark.table("sales.customers_bucketed"), "customer_id")
joined.explain()     # no Exchange (shuffle) before the join on either side
```

Both tables need the same bucket column and the same number of buckets, and you must read them as tables, not as file paths, so Spark knows the bucket layout.

**Choosing a partition column**

- Use a column that most queries filter on, usually a date.
- Keep cardinality low. Partitioning by `customer_id` creates millions of folders with tiny files.
- Aim for partitions that each hold a good amount of data (hundreds of MB to a few GB). For small tables, do not partition at all.
- On Delta tables in Databricks, consider liquid clustering or Z-ordering instead of partitioning on many columns. They give data skipping without the folder explosion.

## Follow-ups they ask

- **Why is partitioning by `customer_id` bad?** Millions of folders, one tiny file each. Listing and opening files becomes slower than reading the data.
- **How do you overwrite only one day's partition?** Set `spark.sql.sources.partitionOverwriteMode` to `dynamic` for Parquet tables, or on Delta use `replaceWhere`, for example `.option("replaceWhere", "order_date = '2026-12-01'")`.
- **Can you bucket a Delta table?** No. Use Z-ordering or liquid clustering on Delta.
- **Partition vs bucket in one line?** Partitioning skips data on filters; bucketing avoids shuffles on joins.

## Common mistakes

- Partitioning on a high-cardinality column.
- Filtering through a Python UDF, or only on non-partition columns, and expecting partition pruning.
- Using `bucketBy` with `.save(path)`. It only works with `saveAsTable`.
- Bucketing two tables with different bucket counts and expecting no shuffle.

## Related questions

- [The small files problem and how to fix it](sp-0013-small-files-problem.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](sp-0005-spark-join-strategies.md)
- [Difference between repartition and coalesce in Spark](sp-0001-repartition-vs-coalesce.md)

---

**Darunz** · Darun N · Chennai
