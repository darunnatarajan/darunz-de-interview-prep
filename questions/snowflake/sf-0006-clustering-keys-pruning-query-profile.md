---
id: sf-0006
title: Tune a slow Snowflake query with clustering keys, pruning and the query profile
topic: snowflake/performance-tuning
level: [3-5y, 5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, snowflake-developer, analytics-engineer]
rounds: [scenario, system-design]
platforms: [snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Tune a slow Snowflake query with clustering keys, pruning and the query profile

## Question

A 6 TB `transactions` table backs a dashboard that filters on `txn_date` and `merchant_city`. Queries for one week of Mumbai data take 3 minutes and scan most of the table. How do you find out why, using the query profile? What are pruning, clustering depth and clustering keys, and when should you add one?

## 30-second answer

I open the query profile and look at the TableScan node: if "partitions scanned" is close to "partitions total", pruning is not working. That usually means the filter columns are spread across all micro-partitions, for example because rows were loaded in random order or the filter wraps the column in a function. I check clustering with `SYSTEM$CLUSTERING_INFORMATION` on the filter columns. If the table is multi-terabyte, queried often with the same filters, and not rewritten constantly, I add a clustering key on those columns, such as `(merchant_city, txn_date)`, and let automatic clustering reorganise it. I also check the profile for spilling and exploding joins, because a clustering key does not fix those.

## Full answer

**Pruning in one line.** Snowflake keeps the min and max of every column for every micro-partition. If a filter value is outside a partition's range, that partition is skipped. Pruning works best when similar values sit in the same micro-partitions.

**Step 1. Read the query profile**

Open the query in Snowsight (Query History, then Query Profile). Check these nodes and numbers:

| Look at | What it tells you | Typical fix |
|---|---|---|
| TableScan: partitions scanned vs total | Pruning quality | Clustering key, better filters |
| Bytes spilled to local / remote storage | Warehouse memory too small for this step | Bigger warehouse, fewer rows before the join or sort |
| Join node with output rows far above input | Exploding join (duplicate keys) | Fix join keys, dedupe first |
| Most expensive nodes (percent of time) | Where to focus | Depends on node |
| Bytes scanned from cache | Warehouse cache use | Keep related queries on one warehouse |

**Step 2. Check the filters themselves**

```sql
-- pruning can suffer: the function hides the column's range
WHERE TO_CHAR(txn_date, 'YYYY-MM') = '2026-12'

-- better: plain range on the column
WHERE txn_date >= '2026-12-01' AND txn_date < '2027-01-01'
```

Also, a filter that depends on a subquery is not used for pruning, even if it returns one constant. Pass the value as a literal or a variable instead.

**Step 3. Check clustering**

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('analytics.transactions', '(merchant_city, txn_date)');
```

It returns JSON with `total_partition_count`, `average_overlaps`, `average_depth` and a histogram. Clustering depth is the average number of micro-partitions that overlap for those columns. Lower is better; 1 is the best possible. A large depth on your main filter columns means pruning is poor.

**Step 4. Add a clustering key when it is worth it**

```sql
ALTER TABLE analytics.transactions CLUSTER BY (merchant_city, txn_date);

-- for a timestamp column, cluster on an expression to lower cardinality
ALTER TABLE analytics.events CLUSTER BY (TO_DATE(event_ts), event_type);
```

This SQL was not run here. Guidance from the docs and practice:

- Use it on very large tables, usually multiple terabytes, where most heavy queries filter or join on the same columns.
- Use 3 or 4 columns at most. The docs suggest ordering them from lowest to highest cardinality. With a few hundred cities and a few thousand dates, that gives `(merchant_city, txn_date)`. If many queries filter only on date, test `(txn_date, merchant_city)` too and keep the one with fewer partitions scanned.
- Avoid very high cardinality columns like `txn_id`, unless you reduce them with an expression.
- Avoid columns with very few values, like a boolean flag, which give little pruning.
- Automatic clustering runs in the background and is billed in credits. It also adds storage, because rewritten micro-partitions are kept for Time Travel and Fail-safe. Tables with heavy, constant DML cost more to keep clustered.
- Measure before and after: partitions scanned and query time on the real dashboard queries.

**Before clustering, try the cheap fixes**

- Load data sorted by the main filter column (for example `ORDER BY txn_date` in the load or the `INSERT ... SELECT`). Natural load order often gives good clustering on date for free.
- Select only needed columns. `SELECT *` reads every column.
- Pre-aggregate for dashboards: a daily summary table, a materialized view or a dynamic table.
- For point lookups on high-cardinality columns (one `txn_id`), the search optimization service is a better tool than a clustering key. It needs Enterprise Edition and has its own cost.

**Result cache.** If the exact same query runs again and the data has not changed, Snowflake can return the stored result without a warehouse. Results are kept for 24 hours after last use. This helps dashboards, but do not count it as tuning.

Docs: [Micro-partitions and data clustering](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions), [Clustering keys and clustered tables](https://docs.snowflake.com/en/user-guide/tables-clustering-keys)

## Follow-ups they ask

- **Is a clustering key like an index?** No. It changes how rows are grouped into micro-partitions so pruning works better. There is no separate index structure to look up.
- **The query spills to remote storage. What do you do?** Scale up the warehouse for that workload, and reduce data earlier: filter before joins, aggregate before sorting, avoid huge `DISTINCT` on wide rows.
- **Why did the clustering bill jump after a nightly full reload?** A full rewrite unclusters the whole table and automatic clustering works hard to fix it. Load in sorted order or load incrementally instead.
- **How do you compare this with Databricks?** Both rely on file-level min and max stats for skipping. Databricks uses liquid clustering or Z-ORDER; Snowflake uses clustering keys with automatic clustering.
- **Would a bigger warehouse help here?** A little, by reading in parallel, but scanning 6 TB for one week of data is the real problem. Fix pruning first.

## Common mistakes

- Adding a clustering key to a small table. Small tables already prune well or are cheap to scan.
- Clustering on a unique id like `txn_id`.
- Wrapping filter columns in functions or casts, then blaming clustering.
- Only scaling up the warehouse without reading the profile.
- Forgetting that automatic clustering costs credits and storage.

## Related questions

- [Explain Snowflake architecture and micro-partitions](sf-0001-snowflake-architecture-three-layers.md)
- [Size virtual warehouses, use auto-suspend and multi-cluster warehouses, and control cost](sf-0002-warehouse-sizing-auto-suspend-multi-cluster.md)
- [Delta OPTIMIZE, Z-ORDER and liquid clustering](../databricks/db-0003-optimize-zorder-liquid-clustering.md)
- [How do you tune a slow SQL query?](../sql/sql-0013-tune-a-slow-sql-query.md)

---

**Darunz** · Darun N · Chennai
