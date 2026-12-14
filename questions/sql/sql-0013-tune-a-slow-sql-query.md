---
id: sql-0013
title: How do you tune a slow SQL query?
topic: sql/performance-tuning
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, analytics-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [scenario, screening]
platforms: [generic-sql, postgres, databricks, spark, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# How do you tune a slow SQL query?

## Question

A report query that used to finish in seconds now takes 20 minutes. Walk me through how you would find the cause and speed it up. Cover execution plans, indexes, predicate pushdown, partition pruning, functions on filtered columns, and `SELECT *`.

## 30-second answer

I measure before I change anything. I get the execution plan and see where the time goes: a full scan, a bad join, a huge shuffle or a spill to disk. Then I fix the biggest cost first. The usual wins are: filter early on raw columns so indexes and partition pruning can work, never wrap a filtered column in a function, read only the columns I need, add or fix an index in a row-store database, and check joins for row explosion. I change one thing at a time and compare the plan and the timing again.

## Full answer

**Step 1: Measure and read the plan.**

| Engine | How to see the plan |
|---|---|
| PostgreSQL | `EXPLAIN` shows the plan. `EXPLAIN ANALYZE` also runs the query and shows real row counts and times. |
| SQLite | `EXPLAIN QUERY PLAN` |
| SQL Server | Estimated or actual execution plan |
| Snowflake | Query Profile |
| Databricks / Spark | `EXPLAIN` on the query, plus the Spark UI or query profile for stages, shuffle and spill |

What to look for:

- A full table scan where you expected an index lookup or partition skip.
- Estimated rows far from actual rows. That usually means stale statistics, and the optimizer picks a bad plan.
- A join that outputs far more rows than its inputs (duplicate keys).
- Large shuffles, spills to disk, or one task running much longer than the others (data skew) in Spark.

Also ask what changed. Data volume grew, statistics went stale, someone edited the query, or a filter stopped matching an index.

**Step 2: Make filters usable by the engine.**

The test below was run in SQLite on an `orders` table with 200,000 generated rows (`order_id`, `cust_id`, `order_date`, `city`, `amount`), dates from January 2025 to December 2026.

With no index, a date filter has to read every row:

```sql
EXPLAIN QUERY PLAN
SELECT order_id, amount
FROM orders
WHERE order_date >= '2026-11-01' AND order_date < '2026-12-01';
```

```text
SCAN orders
```

After `CREATE INDEX idx_orders_order_date ON orders(order_date);` the same query uses the index:

```text
SEARCH orders USING INDEX idx_orders_order_date (order_date>? AND order_date<?)
```

Now write the same filter with a function on the column:

```sql
EXPLAIN QUERY PLAN
SELECT order_id, amount
FROM orders
WHERE strftime('%Y-%m', order_date) = '2026-11';
```

```text
SCAN orders
```

Both queries return the same 8,567 rows, but the second one goes back to a full scan, even though the index exists. The index is sorted by `order_date`, not by the result of `strftime(...)`, so the engine cannot use it. In this small test the range version ran several times faster. The same idea applies to `YEAR(order_date) = 2026`, `UPPER(email) = '...'`, `CAST(id AS VARCHAR) = '...'` and `amount * 1.18 > 1000`. Rewrite the condition so the bare column is on one side:

| Slow form | Index-friendly form |
|---|---|
| `YEAR(order_date) = 2026` | `order_date >= '2026-01-01' AND order_date < '2027-01-01'` |
| `amount * 1.18 > 1000` | `amount > 1000 / 1.18` |
| `UPPER(email) = 'A@X.COM'` | Store a cleaned column, or create an index on the expression where the engine supports it |

Some engines (PostgreSQL, for example) let you index an expression, which is another fix when the rewrite is not possible.

**Step 3: Indexes (row-store databases such as PostgreSQL, MySQL, SQL Server).**

- Index the columns used in selective filters and in join keys.
- In a composite index, column order matters. An index on `(cust_id, order_date)` helps `WHERE cust_id = 42 AND order_date >= ...`, but not a filter on `order_date` alone.
- A covering index holds every column the query needs, so the table itself is not read. In the same SQLite test, after `CREATE INDEX idx_orders_cust ON orders(cust_id, order_date, amount);`:

```sql
EXPLAIN QUERY PLAN
SELECT order_date, amount FROM orders WHERE cust_id = 42;
```

```text
SEARCH orders USING COVERING INDEX idx_orders_cust (cust_id=?)
```

- Indexes are not free. Each one slows inserts and updates and uses storage. An index on a column with only a few distinct values, like `status`, often does not help, because each value matches a large share of the table.

Warehouses and lakehouses (Snowflake, Databricks) do not use these B-tree indexes in the same way. They rely on pruning, covered next.

**Step 4: Predicate pushdown and partition pruning.**

- *Predicate pushdown*: the engine sends the filter down to the scan, so data is skipped while reading instead of being filtered afterwards. Parquet and Delta files store min and max values per column for blocks of rows, so the reader can skip blocks that cannot match. Snowflake keeps similar metadata for its micro-partitions.
- *Partition pruning*: if a table is partitioned by `order_date`, a filter on `order_date` lets the engine read only the matching partitions. Filter directly on the partition column with a plain value. Wrapping it in a function or comparing it to a column from another table can stop pruning in many engines.
- Filter before you join and aggregate. Push filters into the CTE or subquery that reads the big table, rather than filtering the joined result.
- For tables that are filtered by other columns, Databricks offers Z-ordering or liquid clustering and Snowflake offers clustering keys, so related values sit in the same files and more data can be skipped.

**Step 5: Read fewer columns. Avoid `SELECT *`.**

- In columnar storage (Parquet, Delta, Snowflake, Redshift, BigQuery), data is stored by column. Reading 5 columns instead of 60 reads far less data.
- In a row store, `SELECT *` stops a covering index from being enough, as shown above.
- It also sends more data over the network, and the query breaks or changes when someone adds a column.

**Step 6: Check the joins and the rest of the query.**

- Make sure join keys have the same data type. A join between a string and a number forces a conversion and can block indexes.
- Check for duplicate keys that multiply rows. Aggregate the many side before joining if you only need totals.
- A `DISTINCT` added to "fix" duplicates usually hides a bad join and costs a sort.
- Use `UNION ALL` when you do not need duplicates removed.
- Replace self-joins for running totals or previous-row logic with window functions.
- In Spark, broadcast a small table in a join to avoid a shuffle, and look at skew if one task runs much longer than the rest.

**Step 7: Keep statistics fresh and verify.** Run `ANALYZE` (PostgreSQL) or the engine's equivalent after big loads, then compare the new plan and timing with the old one.

## Follow-ups they ask

- **Is EXPLAIN ANALYZE safe to run on a DELETE?** It really runs the statement in PostgreSQL. Wrap it in a transaction and roll back, or test on a copy.
- **The query uses an index but is still slow. Why?** The filter may match a large share of the table, so many random lookups cost more than one scan. The optimizer may also be using bad estimates from stale statistics.
- **How do you choose a partition column?** Pick a column that most queries filter on, often a date, with a sensible number of partitions. Too many small partitions create lots of small files and slow everything down.
- **When would you precompute instead of tuning?** When the same heavy aggregation runs many times a day. A summary table or materialized view refreshed by the pipeline can be cheaper than tuning every reader.

## Common mistakes

- Changing many things at once, so you cannot tell what helped.
- Adding indexes without checking the plan, or adding them to a warehouse table where they do not apply in the same way.
- Wrapping a filter column in a function (`YEAR(order_date)`, `CAST`, `UPPER`) and losing the index or partition pruning.
- Using `SELECT *` in production pipelines.
- Ignoring data skew and duplicate join keys, and blaming the hardware.

## Related questions

- [WHERE vs HAVING and the logical order of a SQL query](sql-0008-where-vs-having-and-execution-order.md)
- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)
- [Customers who bought in January but not in February](sql-0010-bought-in-january-not-february.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
