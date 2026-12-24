---
id: sf-0001
title: Explain Snowflake architecture and micro-partitions
topic: snowflake/architecture
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, snowflake-developer, analytics-engineer]
rounds: [screening, scenario]
platforms: [snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Explain Snowflake architecture and micro-partitions

## Question

Explain the architecture of Snowflake. What are the storage layer, virtual warehouses and the cloud services layer? What is a micro-partition, and why does Snowflake not need indexes or manual partitions?

## 30-second answer

Snowflake has three layers that scale on their own. The storage layer keeps table data in cloud object storage as compressed, columnar micro-partitions. The compute layer is made of virtual warehouses, which are clusters you start, stop and resize, and each one runs queries without slowing the others. The cloud services layer is the brain: it handles login, metadata, query parsing and optimisation, transactions and access control. Because Snowflake keeps min and max values for each column in each micro-partition, it can skip partitions that cannot match a filter. That is called pruning, and it replaces most of what indexes and manual partitions do in other databases.

## Full answer

**Why it is called shared data, separate compute.** In an older MPP warehouse, each node owns a slice of the data, so adding compute means moving data around. In Snowflake, all warehouses read the same central storage. You can give the ETL team, the BI team and the data science team their own warehouses, and they all see the same tables without copies.

**Layer 1. Storage**

- Data sits in the cloud provider's object storage (S3, Azure Blob or Google Cloud Storage, depending on where the account lives). You do not manage files; Snowflake does.
- Every table is split automatically into micro-partitions. Each holds roughly 50 MB to 500 MB of uncompressed data and is stored compressed, so the file on disk is smaller.
- Inside a micro-partition, data is stored column by column, and each column is compressed on its own. A query reads only the columns it names.
- Storage is billed separately from compute, by the amount of compressed data kept, including Time Travel and Fail-safe copies.

**Layer 2. Compute (virtual warehouses)**

- A virtual warehouse is a named cluster of compute, sized from X-Small upwards. Each size up roughly doubles the compute and the credits per hour.
- Warehouses can be started, suspended, resized and set to auto-suspend and auto-resume. You pay for compute only while a warehouse runs, billed per second with a 60-second minimum each time it starts.
- Each warehouse caches data it has read on local disk, so repeated queries on the same data get faster while it stays running.

**Layer 3. Cloud services**

- Authentication, access control and roles.
- Metadata for every table and micro-partition (row counts, value ranges, distinct counts).
- Query parsing, optimisation and planning, including pruning decisions.
- Transactions and concurrency control.
- Result cache: if the same query runs again and the data has not changed, the stored result can be returned without using a warehouse.

**Micro-partitions and pruning, with an example**

Take an `orders` table with 3 years of orders from Indian cities, loaded in date order every day. Each micro-partition then covers a small range of `order_date`. For this query:

```sql
SELECT city, SUM(amount_inr)
FROM orders
WHERE order_date = '2026-12-01'
GROUP BY city;
```

The cloud services layer checks the min and max `order_date` of every micro-partition and reads only the few whose range includes 1 December. It also reads only the `city`, `amount_inr` and `order_date` columns. This is why Snowflake can be fast without indexes: the metadata does the job.

Micro-partitions are not changed in place. An `UPDATE` or `DELETE` writes new micro-partitions and the old ones are kept for Time Travel. This is also what makes zero-copy cloning possible.

Docs: [Key concepts and architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts), [Micro-partitions and data clustering](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions)

## Follow-ups they ask

- **Can two warehouses query the same table at the same time?** Yes. They share storage, so there is no copy and no locking for reads. Writes are handled by the transaction layer.
- **What happens to the local cache when a warehouse suspends?** It is lost. The next queries after resume read from remote storage again, so the first runs can be slower.
- **Do you ever choose partition columns in Snowflake?** Not like Hive partitions. Partitioning is automatic. For very large tables you can add a clustering key to keep related rows together.
- **Is Snowflake a data lake or a warehouse?** It started as a cloud warehouse. It can also read external files, external tables and Iceberg tables, but its core is managed tables in its own format.
- **What is a credit?** The unit Snowflake bills compute in. An X-Small warehouse uses 1 credit per hour of running time, a Small uses 2, and so on.

## Common mistakes

- Saying compute and storage are on the same nodes, like a classic MPP database.
- Saying Snowflake needs indexes or manual partitions for speed.
- Forgetting the cloud services layer and describing only storage and compute.
- Thinking a suspended warehouse still costs compute credits. It does not; only storage is billed.

## Related questions

- [Size virtual warehouses, use auto-suspend and multi-cluster warehouses, and control cost](sf-0002-warehouse-sizing-auto-suspend-multi-cluster.md)
- [Tune a slow Snowflake query with clustering keys, pruning and the query profile](sf-0006-clustering-keys-pruning-query-profile.md)
- [Data warehouse vs data lake vs lakehouse](../warehousing-lakehouse/wl-0001-warehouse-vs-lake-vs-lakehouse.md)

---

**Darunz** · Darun N · Chennai
