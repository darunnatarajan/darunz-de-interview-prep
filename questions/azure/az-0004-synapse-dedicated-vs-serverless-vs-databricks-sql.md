---
id: az-0004
title: Synapse dedicated SQL pool vs serverless SQL pool vs Databricks SQL
topic: azure/warehousing
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, analytics-engineer, lakehouse-platform-engineer, etl-bi-developer]
rounds: [screening, system-design]
platforms: [synapse, databricks, adls, power-bi, fabric]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Synapse dedicated SQL pool vs serverless SQL pool vs Databricks SQL

## Question

On Azure, when would you use a Synapse dedicated SQL pool, a Synapse serverless SQL pool, or Databricks SQL warehouses to serve data to analysts and Power BI? Compare them at a high level.

## 30-second answer

A dedicated SQL pool is a provisioned MPP data warehouse. You load data into its own distributed tables and pay for the size you provision (DWUs) while it runs, so it suits a steady, heavy warehouse load. A serverless SQL pool has nothing to provision. It queries files in ADLS directly, Parquet, CSV or Delta, and you pay for the data each query processes, so it suits ad hoc exploration and light reporting. Databricks SQL runs SQL warehouses over Delta tables governed by Unity Catalog, so it fits when the lakehouse is already on Databricks. For new pure warehouse projects, Microsoft now points people to Microsoft Fabric Data Warehouse.

## Full answer

| | Synapse dedicated SQL pool | Synapse serverless SQL pool | Databricks SQL warehouse |
|---|---|---|---|
| What it is | Provisioned MPP warehouse (formerly Azure SQL Data Warehouse) | On-demand SQL engine over the data lake | SQL compute over lakehouse tables |
| Where data lives | Inside the pool's own storage, in distributed tables | Files in ADLS (Parquet, CSV, JSON, Delta) | Delta tables in your cloud storage, governed by Unity Catalog |
| Loading | `COPY INTO`, PolyBase, pipelines | No load; `OPENROWSET` or external tables over files | Tables built by Databricks jobs or pipelines |
| Pricing model | Pay per provisioned DWU per hour; pause to stop compute cost | Pay per TB of data processed by queries | Pay per DBU while the warehouse runs; serverless warehouses stop when idle |
| Tuning | Distribution (hash, round-robin, replicated), indexes, statistics, workload management | File format, partitioned folders, column pruning | Liquid clustering, Photon, auto scaling, result cache |
| Concurrency | Limited by service level | Good for light, bursty use | Scales out with more clusters per warehouse |
| Good for | Large, predictable warehouse workloads with many joins | Ad hoc data exploration, logical views over the lake, cheap occasional reporting | Teams already on Databricks; BI and SQL on the same data as engineering and ML |

**How I decide**

- Data is already in Delta on Databricks with Unity Catalog: use a Databricks SQL warehouse (serverless if available). One copy of the data, one set of permissions, and Power BI connects directly.
- Analysts need to peek at raw files in ADLS a few times a week: a serverless SQL pool is cheap and needs no load step. Keep files in Parquet or Delta and partitioned, because a scan of large CSVs costs more.
- An existing large Synapse dedicated pool with stable workloads: keep running and tune it; plan a move to Fabric or the lakehouse when it makes sense. Pause it at night and on weekends if no one queries it.

**Example: serverless SQL pool over Parquet in ADLS**

```sql
SELECT city, SUM(amount_inr) AS revenue_inr
FROM OPENROWSET(
    BULK 'https://stdarunzlake.dfs.core.windows.net/gold/city_daily_revenue/*.parquet',
    FORMAT = 'PARQUET'
) AS r
GROUP BY city;
```

**Example: dedicated pool fact table with a hash distribution**

```sql
CREATE TABLE dbo.fact_orders (
    order_id BIGINT, customer_id BIGINT, order_date DATE, amount_inr DECIMAL(12,2))
WITH (DISTRIBUTION = HASH(customer_id), CLUSTERED COLUMNSTORE INDEX);
```

Small dimension tables are usually `REPLICATE`, so joins do not move data between nodes.

**Power BI.** All three connect to Power BI. For big fact tables, use Import with incremental refresh or a composite model, and keep DirectQuery for cases where near real-time data matters, because every visual sends a query and costs money on the serving side.

Docs: [Synapse SQL resource consumption models](https://learn.microsoft.com/azure/synapse-analytics/sql/resource-consumption-models)

## Follow-ups they ask

- **Why is a serverless SQL query on CSV expensive?** It must read the whole file, since CSV has no column pruning or statistics. Convert to Parquet or Delta and partition by date.
- **What is data movement in a dedicated pool?** When two tables are joined on columns that are not their distribution keys, rows are shuffled between the 60 distributions. Choose hash keys that match common joins.
- **Can a serverless SQL pool read Delta tables?** Yes, it can read Delta format, though newer Delta features may not be supported. Check before relying on it.
- **Where does Microsoft Fabric fit?** Fabric Data Warehouse and the Fabric lakehouse SQL endpoint are Microsoft's current direction for new warehousing on a OneLake data lake.
- **How do you control cost on Databricks SQL?** Serverless warehouses with short auto-stop, right-sized warehouse size, and query history to find heavy queries.

## Common mistakes

- Saying a serverless SQL pool stores data. It only queries files in the lake.
- Leaving a dedicated pool running 24x7 when it is only used in office hours.
- Using round-robin distribution for big fact tables that are joined often.
- Comparing only list prices and ignoring how much data each engine scans.
- Choosing a tool before knowing the query pattern: ad hoc, steady BI, or heavy transformations.

## Related questions

- [Design an Azure batch data pipeline end to end](az-0005-design-azure-batch-pipeline-end-to-end.md)
- [Delta OPTIMIZE, Z-ORDER and liquid clustering](../databricks/db-0003-optimize-zorder-liquid-clustering.md)
- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](../databricks/db-0005-job-vs-all-purpose-vs-serverless-compute.md)

---

**Darunz** · Darun N · Chennai
