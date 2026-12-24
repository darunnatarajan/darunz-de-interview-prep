---
id: gcp-0002
title: BigQuery partitioning vs clustering, and how to cut scanned bytes
topic: gcp/bigquery-partitioning
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, gcp-data-engineer, analytics-engineer]
rounds: [screening, scenario]
platforms: [bigquery]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# BigQuery partitioning vs clustering, and how to cut scanned bytes

## Question

An `orders` table in BigQuery has three years of data for an e-commerce company and grows by about 50 million rows a day. Analysts usually filter by order date and often by city or customer. Queries are slow and the on-demand bill is high. How would you use partitioning and clustering, and what else would you do to cut the bytes scanned?

## 30-second answer

I partition the table by order date, so a query with a date filter reads only the matching days. I then cluster by the columns most often used in filters after date, such as city and customer id, so within each partition BigQuery can skip storage blocks that cannot match. Partitioning gives a firm cost estimate before the query runs and lets me expire or replace whole days. Clustering works on high-cardinality columns and many filter combinations, but its savings are known only after the query runs. I also turn on "require partition filter", stop `SELECT *`, and build smaller summary tables for the common dashboards.

## Full answer

**Partitioning**

- Splits a table into segments by one column.
- Types: time-unit column (a `DATE`, `TIMESTAMP` or `DATETIME` column, by hour, day, month or year), ingestion time (`_PARTITIONTIME`), or integer range.
- Only one partitioning column per table. A table can have up to 10,000 partitions, so daily partitions cover about 27 years and hourly ones only about a year.
- Pruning happens when the query filters directly on the partition column, for example `WHERE order_date BETWEEN '2026-12-01' AND '2026-12-07'`.
- Lets you manage data per partition: expire old partitions automatically, or overwrite one day in a rerun.

**Clustering**

- Sorts the data inside the table (or inside each partition) by up to four columns, in the order you list them.
- When a query filters or aggregates on those columns, BigQuery skips blocks that cannot contain matching rows.
- Order matters: filter on the first clustering column to get the most benefit.
- Good for high-cardinality columns like `customer_id`, where partitioning is not possible.
- BigQuery re-clusters in the background as new data arrives, at no extra charge.

**Partitioning vs clustering**

| | Partitioning | Clustering |
|---|---|---|
| Columns | One | Up to four |
| Cardinality | Low to medium (dates, a few thousand values) | Any, including high |
| Cost estimate before running | Accurate | Upper bound only |
| Manage data by segment | Yes: expire, delete or replace a partition | No |
| Best when | Each partition holds a good amount of data, roughly 10 GB or more | Partitions would be small, or filters vary |

Many small partitions (much less than about 10 GB each) add metadata overhead. Google's guidance is to prefer clustering in that case, or a coarser partition like month.

**The table definition**

```sql
CREATE TABLE shop.orders
(
  order_id     STRING,
  customer_id  STRING,
  city         STRING,
  order_ts     TIMESTAMP,
  order_date   DATE,
  amount_inr   NUMERIC,
  status       STRING
)
PARTITION BY order_date
CLUSTER BY city, customer_id
OPTIONS (
  require_partition_filter = TRUE,
  partition_expiration_days = 1095
);
```

A query that uses both:

```sql
SELECT city, COUNT(*) AS orders, SUM(amount_inr) AS revenue_inr
FROM shop.orders
WHERE order_date BETWEEN '2026-12-01' AND '2026-12-07'
  AND city = 'Chennai'
GROUP BY city;
```

The date filter limits the scan to 7 of about 1,095 partitions, under 1% of the table. The `city` filter then lets BigQuery skip blocks inside those partitions. The query also reads only 3 columns.

**What stops pruning**

- Filtering on an expression of the partition column in a way BigQuery cannot use, or on a value computed from a subquery, can scan all partitions. Compare the partition column directly with constants or simple parameters.
- Filtering on `order_ts` when the table is partitioned by `order_date` does not prune. Filter on the partition column.
- Wrapping a clustering column in a function (`LOWER(city) = 'chennai'`) can reduce the block skipping.

**Other ways to cut scanned bytes**

1. Select only needed columns; never `SELECT *` on big tables.
2. Dry run to check bytes, and set maximum bytes billed on scheduled queries.
3. Build summary tables (daily revenue per city) or materialized views for dashboards, so tools like Looker Studio or Power BI do not scan raw orders on every click.
4. Materialize the result of a heavy first step when several later steps reuse it.
5. Use table preview to explore data instead of running queries.
6. For dimension tables that are small, partitioning is not needed; clustering or nothing is fine.

Docs: https://docs.cloud.google.com/bigquery/docs/partitioned-tables · https://docs.cloud.google.com/bigquery/docs/best-practices

## Follow-ups they ask

- **Can you partition an existing table?** Not in place. Create a new partitioned table with `CREATE TABLE ... PARTITION BY ... AS SELECT ...` and switch over.
- **Partition by ingestion time or by a date column?** By the business date column when queries filter on it. Ingestion time is simpler when there is no reliable date column, but late data then lands in the "wrong" day for analysts.
- **Why did the dry run show 2 TB but the bill showed 300 GB?** The table is clustered; the dry run gives an upper bound and clustering skipped blocks during the run.
- **How do you rerun one day safely?** Write that day's data to the partition with a `MERGE` scoped to the date, or replace the partition, so the rerun is idempotent.
- **How is this different from Delta Lake partitioning?** The idea is the same: prune by folder or segment. Delta also offers Z-ORDER and liquid clustering, which are similar in purpose to BigQuery clustering.

## Common mistakes

- Partitioning by `customer_id` or another high-cardinality column.
- Clustering by a column that queries never filter on.
- Listing clustering columns in the wrong order.
- Thinking `LIMIT` reduces cost.
- Forgetting `require_partition_filter`, so one query without a date filter scans three years.

## Related questions

- [BigQuery architecture basics and how its cost works](gcp-0001-bigquery-architecture-and-cost.md)
- [partitionBy on write vs bucketing, and partition pruning](../spark-pyspark/sp-0008-partitionby-vs-bucketing-partition-pruning.md)
- [Delta OPTIMIZE, Z-ORDER and liquid clustering](../databricks/db-0003-optimize-zorder-liquid-clustering.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)

---

**Darunz** · Darun N · Chennai
