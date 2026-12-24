---
id: gcp-0001
title: BigQuery architecture basics and how its cost works
topic: gcp/bigquery
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, gcp-data-engineer, analytics-engineer]
rounds: [screening]
platforms: [bigquery]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# BigQuery architecture basics and how its cost works

## Question

How does BigQuery work under the hood at a high level? What are slots, why is it fast on large tables, and how are you charged for queries and storage?

## 30-second answer

BigQuery is a serverless data warehouse that keeps storage and compute separate. Data is stored in a columnar format in Google's distributed storage, and queries run on a shared pool of compute workers. A slot is a unit of that compute, roughly a virtual CPU with memory, and a query is split into stages that run on many slots in parallel. It is fast because it reads only the columns a query needs and spreads the work over many machines. For queries, you pay either on-demand, by the bytes your queries scan, or by capacity, for the slots you reserve or use through an edition. Storage is charged separately, and data not changed for 90 days is billed at a cheaper long-term rate.

## Full answer

**Architecture in four pieces**

| Piece | What it does | Why it matters in interviews |
|---|---|---|
| Columnar storage | Each column is stored separately and compressed | A query reads only the columns it uses, so `SELECT *` costs more |
| Distributed storage | Data is spread over many disks in Google's storage system | Storage grows without you managing disks |
| Compute (slots) | Workers that run query stages in parallel | No cluster to size or start; more slots means more parallel work |
| Fast network and shuffle | Moves intermediate data between stages | Joins and `GROUP BY` on large data stay fast |

Because storage and compute are separate, you can store petabytes and pay compute only when queries run. There is nothing to start or stop.

**How a query runs**

1. BigQuery parses the SQL and makes a plan with several stages (read, filter, join, aggregate).
2. Each stage is split into many small units of work that run on slots.
3. Intermediate results are shuffled between stages.
4. The final result is written to a temporary table you can read or save.

You can see the stages, slot time and bytes read in the query's execution details.

**Query cost: two models**

| | On-demand | Capacity (editions) |
|---|---|---|
| You pay for | Bytes scanned by each query | Slot-hours, with autoscaling, optionally with 1 or 3 year commitments |
| Good for | Small or unpredictable usage, getting started | Steady heavy workloads, predictable monthly bills |
| Editions | Not applicable | Standard, Enterprise, Enterprise Plus |
| Risk | One careless query on a big table can be costly | Paying for capacity you do not use |

On-demand facts worth knowing:

- You are charged for the bytes in the columns read, after partition and cluster pruning.
- There is a free monthly allowance of query bytes, and a minimum charge of 10 MB per table referenced and per query.
- `LIMIT` does not reduce bytes scanned on a normal table, because the columns are still read. On clustered tables it can stop early.
- Queries served from the result cache and queries that fail are not charged.

Prices change and differ by region, so quote the model, not a number, unless you have just checked the pricing page.

**Storage cost**

- Active storage: tables or partitions changed in the last 90 days.
- Long-term storage: not changed for 90 days in a row, about half the price. Reading the data does not reset the timer; changing it does. It is tracked per partition.
- A dataset can be billed on logical (uncompressed) bytes or physical (compressed) bytes. Physical billing also charges for time travel and fail-safe storage.

**Simple cost habits**

- Never `SELECT *` on big tables; name the columns.
- Use the dry run or the query validator to see bytes before running.
- Set "maximum bytes billed" on queries or jobs, so a too-big query fails without charge.
- Partition and cluster large tables, and filter on those columns.
- Use table preview, not `SELECT * LIMIT 10`, to look at data.
- Watch costs per user and project in the `INFORMATION_SCHEMA.JOBS` views.

Example: an e-commerce `orders` table has 40 columns. A daily report needs 4 of them. With columnar storage, the query reads only those 4 columns; with a date partition filter on the last 7 days, it reads only 7 partitions of those 4 columns.

Docs: https://cloud.google.com/bigquery/pricing · https://docs.cloud.google.com/bigquery/docs/best-practices

## Follow-ups they ask

- **What happens when there are not enough slots?** The query still runs, but stages wait for slots, so it takes longer. In capacity mode, the autoscaler can add slots up to the maximum you set.
- **Is BigQuery OLTP or OLAP?** OLAP. It is built for scans and aggregations over large data, not many small single-row updates.
- **How do you estimate cost before running?** A dry run returns the bytes that would be processed. For clustered tables that number is an upper bound.
- **What is the result cache?** If the same query runs again and the tables have not changed, BigQuery can return the cached result at no query cost, for about a day.
- **How do you stop a team from running up a huge bill?** Custom daily quotas per project or user, maximum bytes billed, required partition filters on big tables, and budgets with alerts.

## Common mistakes

- Saying `LIMIT 10` makes a query cheap.
- Saying BigQuery has no compute cost because it is serverless.
- Confusing slots with servers you manage.
- Forgetting that storage and query costs are billed separately.
- Quoting an old per-TB price from memory in the interview.

## Related questions

- [BigQuery partitioning vs clustering, and cutting scanned bytes](gcp-0002-bigquery-partitioning-vs-clustering.md)
- [Design a GCP batch and streaming pipeline](gcp-0005-design-gcp-batch-and-streaming-pipeline.md)
- [Data warehouse vs data lake vs lakehouse](../warehousing-lakehouse/wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](../warehousing-lakehouse/wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)

---

**Darunz** · Darun N · Chennai
