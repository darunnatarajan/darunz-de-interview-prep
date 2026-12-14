---
id: sp-0010
title: Dedupe keeping the latest record per key with a window
topic: spark-pyspark/window-functions
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, coding, online-assessment]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Dedupe keeping the latest record per key with a window

## Question

A customer table receives multiple updates for the same `customer_id`. Write PySpark code to keep only the latest record for each customer, based on `updated_at`. What do you do if two records have the same `updated_at`?

## 30-second answer

I use a window partitioned by `customer_id` and ordered by `updated_at` descending, add `row_number()`, and keep rows where it equals 1. To make the result repeatable when two rows have the same timestamp, I add a tie-breaker column to the ordering, such as an ingestion id or file sequence. I do not use `dropDuplicates`, because it keeps an arbitrary row, not the latest one.

## Full answer

**Sample data**

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

data = [
    (101, "Chennai",   "2026-12-01 09:00:00", 1),
    (101, "Bengaluru", "2026-12-03 18:30:00", 2),
    (102, "Pune",      "2026-12-02 11:15:00", 3),
    (103, "Hyderabad", "2026-12-01 08:00:00", 4),
    (103, "Kochi",     "2026-12-01 08:00:00", 5),
]

customers = (spark.createDataFrame(data, ["customer_id", "city", "updated_at", "ingest_id"])
                  .withColumn("updated_at", F.to_timestamp("updated_at")))
```

Customer 103 has two rows with the same `updated_at`. The one loaded later (`ingest_id` 5) should win.

**Solution**

```python
w = (Window.partitionBy("customer_id")
           .orderBy(F.col("updated_at").desc(), F.col("ingest_id").desc()))

latest = (customers
          .withColumn("rn", F.row_number().over(w))
          .filter(F.col("rn") == 1)
          .drop("rn"))

latest.orderBy("customer_id").show()
```

**Output**

```
+-----------+---------+-------------------+---------+
|customer_id|     city|         updated_at|ingest_id|
+-----------+---------+-------------------+---------+
|        101|Bengaluru|2026-12-03 18:30:00|        2|
|        102|     Pune|2026-12-02 11:15:00|        3|
|        103|    Kochi|2026-12-01 08:00:00|        5|
+-----------+---------+-------------------+---------+
```

**Why `row_number` and not `rank`**

| Function | Ties on the order columns | Rows kept with `= 1` |
|---|---|---|
| `row_number()` | Different numbers, order among ties is arbitrary | Exactly one per key |
| `rank()` / `dense_rank()` | Same number | All tied rows, so duplicates remain |

With a full tie-breaker in the `orderBy`, `row_number` also gives the same answer on every run.

**Same thing in Spark SQL**

```sql
SELECT customer_id, city, updated_at, ingest_id
FROM (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY customer_id
                            ORDER BY updated_at DESC, ingest_id DESC) AS rn
  FROM customers
) t
WHERE rn = 1;
```

Databricks SQL also supports `QUALIFY`, which removes the subquery: `... QUALIFY ROW_NUMBER() OVER (...) = 1`.

**An alternative without a window**

```python
latest2 = (customers
           .groupBy("customer_id")
           .agg(F.max(F.struct("updated_at", "ingest_id", "city")).alias("r"))
           .select("customer_id", "r.city", "r.updated_at", "r.ingest_id"))
```

`max` on a struct compares fields left to right, so this picks the latest `updated_at`, then the highest `ingest_id`. It avoids sorting inside each partition and can be faster on large data, but the window version is easier to read and to explain in an interview.

## Follow-ups they ask

- **Why not `dropDuplicates(["customer_id"])`?** It keeps one row per key, but which row is not guaranteed. Sorting before it does not fix this, because the sort order is not kept through the shuffle.
- **Is the window a shuffle?** Yes. `partitionBy("customer_id")` moves all rows of a customer to one partition, then sorts within it. A very large customer can cause skew.
- **How do you do this incrementally into a Delta table?** Dedupe the new batch with this code first, then `MERGE` into the target on `customer_id`, updating only when the source `updated_at` is newer. MERGE fails if several source rows match the same target row, so the dedupe step is required.
- **What if `updated_at` can be NULL?** In descending order Spark puts nulls last by default, so a null timestamp loses to any real one. Say this out loud, or use `desc_nulls_last()` to make it explicit.

## Common mistakes

- Using `rank()` and still getting duplicates on ties.
- Ordering ascending and keeping the oldest record.
- Leaving out a tie-breaker, so reruns can pick a different row.
- Forgetting to drop the helper `rn` column before writing.

## Related questions

- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)
- [Why Python UDFs are slow and what to use instead](sp-0009-python-udfs-slow-alternatives.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Find the second highest salary in each department](../sql/sql-0001-second-highest-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
