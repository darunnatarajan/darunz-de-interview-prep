---
id: db-0003
title: Delta OPTIMIZE, Z-ORDER and liquid clustering
topic: databricks/delta-performance
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, scenario, system-design]
platforms: [databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Delta OPTIMIZE, Z-ORDER and liquid clustering

## Question

Queries on a large Delta table of UPI transactions are slow, and the table has thousands of small files. What do `OPTIMIZE`, `ZORDER BY` and liquid clustering each do? Which would you use for a new table, and why?

## 30-second answer

`OPTIMIZE` compacts many small files into fewer large ones, so Spark opens fewer files. `ZORDER BY` is an option on `OPTIMIZE` that also sorts data on a few columns, so data skipping can skip more files when you filter on them. Liquid clustering (`CLUSTER BY`) replaces both partitioning and Z-order. It clusters data on chosen keys, works incrementally, and lets you change the keys later without rewriting the table. For new tables I use liquid clustering, and on Unity Catalog managed tables I let predictive optimization run `OPTIMIZE` for me.

## Full answer

**Why small files hurt.** Each file means a separate open, read and metadata entry. Streaming writes and frequent small batches create thousands of tiny files. Delta also stores min and max values per column for each file; queries skip files whose range does not match the filter. This only helps if similar values sit together in the same files.

**1. OPTIMIZE (bin-packing).** Rewrites small files into larger ones (the default target is about 1 GB, and newer runtimes can tune it automatically). It does not change the data, only the file layout. Old files stay until `VACUUM` removes them.

```sql
OPTIMIZE prod.payments.upi_txn;
OPTIMIZE prod.payments.upi_txn WHERE txn_date >= '2026-12-01';  -- only recent partitions (partitioned tables)
```

**2. Z-ORDER.** Co-locates related values across files using a space-filling curve, so filters on those columns skip more files.

```sql
OPTIMIZE prod.payments.upi_txn ZORDER BY (payer_vpa, merchant_id);
```

Limits of Z-order:
- It is not incremental. Each run rewrites a large part of the table, which is costly.
- It does not work on partition columns, and it mixes poorly with over-partitioned tables.
- Its effect weakens with each extra column.

**3. Liquid clustering.** You declare clustering keys on the table. Databricks clusters new data during `OPTIMIZE` incrementally, only touching what is not clustered yet.

```sql
CREATE TABLE prod.payments.upi_txn (
  txn_id STRING, payer_vpa STRING, merchant_id STRING,
  amount_inr DECIMAL(12,2), txn_ts TIMESTAMP, txn_date DATE)
CLUSTER BY (txn_date, merchant_id);

-- change keys later; no full rewrite needed right away
ALTER TABLE prod.payments.upi_txn CLUSTER BY (merchant_id, payer_vpa);

-- recluster all existing data with the new keys when you are ready
OPTIMIZE prod.payments.upi_txn FULL;
```

Automatic liquid clustering (`CLUSTER BY AUTO`) lets Databricks pick and change keys based on the query history. It needs Unity Catalog managed tables with predictive optimization.

**Comparison**

| | Partitioning | Z-ORDER | Liquid clustering |
|---|---|---|---|
| Set at | Table creation, fixed | Each `OPTIMIZE` run | Table property, changeable |
| Incremental | n/a | No | Yes |
| Works on | Low-cardinality columns only | Up to a few columns | Up to 4 keys, high or low cardinality |
| Combine with others | Yes with Z-order | Yes with partitioning | No: cannot combine with partitioning or Z-order |
| Good for | Very large tables with a clear date filter (legacy) | Existing tables you cannot redesign | All new tables, Databricks' current recommendation |

**How to choose keys.** Pick columns used most often in `WHERE` and join conditions, for example `txn_date` and `merchant_id`. Do not pick a key with almost no filter use. With fewer than 10 TB, fewer keys usually work better.

**Running it.** On Unity Catalog managed tables, turn on predictive optimization. It runs `OPTIMIZE` and `VACUUM` on its own when needed, so you can remove the nightly `OPTIMIZE` job. On other tables, schedule `OPTIMIZE` after big loads. Optimized writes and auto compaction also reduce small files at write time.

Docs: [Use liquid clustering for tables](https://docs.databricks.com/aws/en/tables/clustering)

## Follow-ups they ask

- **Does OPTIMIZE reduce storage size?** No, not right away. It writes new files and the old ones remain for time travel until `VACUUM` removes them.
- **Can you convert a partitioned table to liquid clustering?** Not in place on a partitioned table. Create a new clustered table (CTAS or deep clone) and switch readers over. An unpartitioned table can use `ALTER TABLE ... CLUSTER BY`.
- **How do you check if it helped?** Compare files read and files pruned in the query profile, and use `DESCRIBE DETAIL` to see `numFiles` and size before and after.
- **When is partitioning still fine?** For very large tables where every query filters on one low-cardinality column like date, and each partition holds at least about 1 GB. For new tables, liquid clustering is still preferred.
- **Is OPTIMIZE safe while writes run?** Yes. It is a normal Delta transaction. Conflicts are rare, and liquid clustering is designed to work alongside concurrent writes.

## Common mistakes

- Partitioning by a high-cardinality column like `customer_id`, which creates millions of tiny files.
- Running `OPTIMIZE ... ZORDER BY` on the whole table every hour, paying to rewrite the same data again and again.
- Trying to use `ZORDER BY` on a liquid clustered table. They cannot be combined.
- Expecting `OPTIMIZE` to free storage without `VACUUM`.
- Choosing clustering keys that queries never filter on.

## Related questions

- [Delta time travel and VACUUM](db-0004-delta-time-travel-and-vacuum.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)
- [Difference between repartition and coalesce in Spark](../spark-pyspark/sp-0001-repartition-vs-coalesce.md)

---

**Darunz** · Darun N · Chennai
