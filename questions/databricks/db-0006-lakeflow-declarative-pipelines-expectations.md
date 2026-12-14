---
id: db-0006
title: Lakeflow declarative pipelines (formerly DLT) with streaming tables, materialized views and expectations
topic: databricks/lakeflow-pipelines
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer, streaming-engineer]
rounds: [screening, scenario, system-design]
platforms: [databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Lakeflow declarative pipelines (formerly DLT) with streaming tables, materialized views and expectations

## Question

What are Lakeflow Spark Declarative Pipelines (earlier called Delta Live Tables)? Explain streaming tables, materialized views and expectations. Build a small Bronze, Silver, Gold pipeline for food delivery orders that drops orders with a missing restaurant id.

## 30-second answer

It is Databricks' declarative way to build pipelines. You write what each table should contain in SQL or Python, and the pipeline works out the order, runs it, retries failures and tracks lineage and data quality. A streaming table processes each new input row once, so it fits append-only ingestion like files or Kafka. A materialized view stores the result of a query and keeps it up to date, often incrementally, so it fits joins and aggregates. Expectations are data quality rules on a table: warn and keep the row, drop the row, or fail the update, and the counts show up in the pipeline UI and event log.

## Full answer

**Naming.** Delta Live Tables (DLT) became Lakeflow Declarative Pipelines, and the docs now call it Lakeflow Spark Declarative Pipelines (or just Lakeflow pipelines). It builds on the open source Apache Spark Declarative Pipelines. Old DLT code still runs. In Python, `import dlt` is replaced by `from pyspark import pipelines as dp`.

**Building blocks**

| Object | What it does | Use it for |
|---|---|---|
| Streaming table | Delta table fed by a stream; each source row processed once | Bronze ingestion with Auto Loader or Kafka, append-only Silver |
| Materialized view | Stored query result, refreshed to match its sources, incrementally where possible | Gold aggregates, joins, dimensions |
| Temporary view | Not stored, only inside the pipeline | Intermediate steps |
| Flow | The read-transform-write step behind a table; AUTO CDC flows handle change data and SCD Type 1 or 2 | CDC from source databases |
| Expectation | Quality rule on a table | Validation and quarantine |

**SQL version**

```sql
-- Bronze: raw JSON from a Unity Catalog volume, read incrementally with Auto Loader
CREATE OR REFRESH STREAMING TABLE bronze_orders
AS SELECT *, _metadata.file_path AS source_file
FROM STREAM read_files('/Volumes/prod/food/landing/orders/', format => 'json');

-- Silver: clean rows, with quality rules
CREATE OR REFRESH STREAMING TABLE silver_orders (
  CONSTRAINT valid_restaurant EXPECT (restaurant_id IS NOT NULL) ON VIOLATION DROP ROW,
  CONSTRAINT valid_amount     EXPECT (amount_inr > 0)            ON VIOLATION DROP ROW,
  CONSTRAINT known_city       EXPECT (city IN ('Chennai', 'Bengaluru', 'Hyderabad', 'Mumbai'))
)
AS SELECT order_id, restaurant_id, city,
          CAST(amount_inr AS DECIMAL(10,2)) AS amount_inr,
          CAST(order_ts AS TIMESTAMP)       AS order_ts
FROM STREAM(bronze_orders);

-- Gold: daily revenue by city
CREATE OR REFRESH MATERIALIZED VIEW gold_city_daily_revenue
AS SELECT city, DATE(order_ts) AS order_date,
          COUNT(*) AS orders, SUM(amount_inr) AS revenue_inr
FROM silver_orders
GROUP BY city, DATE(order_ts);
```

`known_city` has no `ON VIOLATION` clause, so it only warns: rows are kept and counted as failed.

**Python version of the Silver table**

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F

@dp.table(name="silver_orders")
@dp.expect_or_drop("valid_restaurant", "restaurant_id IS NOT NULL")
@dp.expect_or_drop("valid_amount", "amount_inr > 0")
@dp.expect("known_city", "city IN ('Chennai', 'Bengaluru', 'Hyderabad', 'Mumbai')")
def silver_orders():
    return (spark.readStream.table("bronze_orders")
                 .select("order_id", "restaurant_id", "city",
                         F.col("amount_inr").cast("decimal(10,2)").alias("amount_inr"),
                         F.col("order_ts").cast("timestamp").alias("order_ts")))
```

**Expectation actions**

| Action | SQL | Python | Effect |
|---|---|---|---|
| Warn (default) | `EXPECT (...)` | `@dp.expect` | Keep the row, record the failure count |
| Drop | `... ON VIOLATION DROP ROW` | `@dp.expect_or_drop` | Remove the row, record the count |
| Fail | `... ON VIOLATION FAIL UPDATE` | `@dp.expect_or_fail` | Stop the update; fix and rerun |

Group many rules with `expect_all`, `expect_all_or_drop` or `expect_all_or_fail`.

**Quarantine pattern.** Dropped rows are gone from Silver. If the business wants to review them, add a second table that reads Bronze with the opposite condition (`WHERE restaurant_id IS NULL`) so bad rows land in `quarantine_orders` instead of disappearing.

**Running it.** A pipeline runs in triggered mode (process what is new, then stop; good for hourly or daily schedules) or continuous mode (always on, for low latency). Serverless compute is recommended, and incremental refresh of materialized views needs it. You can schedule the pipeline as a task in a Lakeflow Job.

Docs: [Pipeline concepts](https://docs.databricks.com/aws/en/ldp/concepts), [Manage data quality with pipeline expectations](https://docs.databricks.com/aws/en/ldp/expectations)

## Follow-ups they ask

- **Streaming table or materialized view for Gold aggregates?** Materialized view. A streaming table assumes append-only input, while aggregates must change when late or updated rows arrive.
- **Where do you see how many rows were dropped?** In the pipeline UI's data quality view for each table, and in the pipeline event log, which you can query with SQL.
- **How do you handle CDC with updates and deletes?** Use AUTO CDC (formerly APPLY CHANGES) into a target streaming table with a key and a sequence column, choosing SCD Type 1 or Type 2.
- **What is a full refresh?** It clears the tables and reprocesses all source data. Use it carefully on streaming tables, since sources like Kafka may no longer hold old data.
- **When would you not use a declarative pipeline?** When you need full control of each step, unusual sinks or very custom logic. Plain notebooks or Python scripts in a Lakeflow Job are then simpler.

## Common mistakes

- Using a streaming table on a source that has updates or deletes, then wondering why changes do not show up.
- Using `FAIL UPDATE` for rules that occasional bad rows will break, so the whole pipeline stops for one bad order.
- Dropping bad rows without a quarantine table, so nobody can see or fix them.
- Calling `.collect()`, `display()` or writing files inside pipeline table functions. Table functions should only return a DataFrame.
- Thinking DLT code must be rewritten after the rename. It does not.

## Related questions

- [Auto Loader vs COPY INTO on Databricks](db-0001-auto-loader-vs-copy-into.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](db-0005-job-vs-all-purpose-vs-serverless-compute.md)

---

**Darunz** · Darun N · Chennai
