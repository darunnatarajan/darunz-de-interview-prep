---
id: aws-0004
title: Redshift distribution styles, sort keys, Spectrum, and provisioned vs serverless
topic: aws/redshift
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, aws-data-engineer, etl-bi-developer]
rounds: [scenario, data-modeling, system-design]
platforms: [redshift, s3, aws-glue]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Redshift distribution styles, sort keys, Spectrum, and provisioned vs serverless

## Question

You are designing tables in Amazon Redshift for a retail star schema: `fact_sales` (2 billion rows), `dim_customer` (30 million rows), `dim_store` (400 rows) and `dim_date`. Which distribution style and sort key would you choose for each and why? How does Redshift Spectrum fit in, and would you choose provisioned or serverless?

## 30-second answer

Redshift spreads rows across slices on compute nodes, and joins are fastest when matching rows are already on the same slice. I distribute `fact_sales` and `dim_customer` with `KEY` on `customer_id`, since that is their biggest join, and keep small dimensions like `dim_store` and `dim_date` as `ALL` or leave them on `AUTO`. I sort the fact table on `sale_date`, because most queries filter on date and Redshift skips blocks using min and max values per block. If I am unsure, `DISTSTYLE AUTO` and `SORTKEY AUTO` let Redshift choose and adjust. Spectrum lets Redshift query older data in S3 through the Glue Data Catalog without loading it. Serverless suits spiky or unpredictable use; provisioned suits steady 24x7 load where reserved nodes are cheaper.

## Full answer

**How Redshift stores data.** A cluster has a leader node that plans queries and compute nodes that run them. Each compute node has slices. Data is columnar, stored in 1 MB blocks, and Redshift keeps the min and max value of each block (zone maps). Where rows live decides how much data must move between nodes during joins and aggregations.

**Distribution styles**

| Style | What it does | Use for |
|---|---|---|
| `AUTO` (default if not set) | Redshift chooses and changes the style as the table grows. Small tables start as `ALL`, then may move to `KEY` or `EVEN` | When unsure, or growing tables |
| `EVEN` | Round-robin across slices | Tables not joined, or no good key |
| `KEY` | Rows with the same value of one column go to the same slice | Large tables joined on that column |
| `ALL` | Full copy on every node | Small, slow-changing dimensions joined often |

Choosing a distribution key:

- Pick the column used in the largest, most frequent join.
- It needs many distinct values that are evenly spread. A key like `store_id` with only 400 values, where a few big stores have most sales, causes skew: some slices do most of the work.
- Both tables in the join should use the same key, so the join is collocated.

**Sort keys**

- Compound sort key (the default type when you name sort columns): works best when filters use the leading column or columns, in order.
- Interleaved sort key: gives equal weight to up to eight columns, for filters on different columns in any order. It is slower to maintain and needs `VACUUM REINDEX`, so use it rarely.
- `SORTKEY AUTO`: AWS recommends this, and Redshift picks the key from workload.

**Design for the question**

```sql
CREATE TABLE dim_customer (
  customer_id    BIGINT       NOT NULL,
  customer_name  VARCHAR(200),
  city           VARCHAR(100),
  state_code     CHAR(2),
  PRIMARY KEY (customer_id)
)
DISTSTYLE KEY DISTKEY (customer_id)
SORTKEY (customer_id);

CREATE TABLE dim_store (
  store_id   INT NOT NULL,
  store_name VARCHAR(200),
  city       VARCHAR(100),
  region     VARCHAR(50)
)
DISTSTYLE ALL;

CREATE TABLE fact_sales (
  sale_id      BIGINT,
  sale_date    DATE NOT NULL,
  customer_id  BIGINT NOT NULL,
  store_id     INT NOT NULL,
  product_id   INT NOT NULL,
  quantity     INT,
  amount_inr   DECIMAL(12,2)
)
DISTSTYLE KEY DISTKEY (customer_id)
COMPOUND SORTKEY (sale_date, store_id);
```

This SQL was not run here. Notes:

- `fact_sales` and `dim_customer` share `customer_id`, so that join needs no data movement.
- `dim_store` and `dim_date` are tiny, so `ALL` (or `AUTO`, which starts small tables as `ALL`) avoids moving them. The docs also note that for very small tables the gain from `ALL` is small, since redistributing them is cheap.
- Primary keys are not enforced in Redshift; they are hints for the planner. The loading process must prevent duplicates.

**Loading and maintenance**

```sql
COPY fact_sales
FROM 's3://shopkart-lake-prod/gold/fact_sales/sale_date=2026-12-23/'
IAM_ROLE 'arn:aws:iam::<account_id>:role/redshift-load'
FORMAT AS PARQUET;
```

- Load with `COPY` from S3, which reads many files in parallel, not with row-by-row `INSERT`.
- Split input into many files so all slices work.
- Redshift runs automatic vacuum and analyze in the background, but after very large deletes or loads a manual `VACUUM` and `ANALYZE` can still help.
- Check skew and sort state in `SVV_TABLE_INFO` (columns like `skew_rows` and `unsorted`).

**Redshift Spectrum**

```sql
CREATE EXTERNAL SCHEMA lake
FROM DATA CATALOG
DATABASE 'shopkart_silver'
IAM_ROLE 'arn:aws:iam::<account_id>:role/redshift-spectrum';

-- recent data in Redshift, older history in S3, one query
SELECT d.year, SUM(f.amount_inr)
FROM (
  SELECT sale_date, amount_inr FROM fact_sales
  UNION ALL
  SELECT sale_date, amount_inr FROM lake.sales_history
) f
JOIN dim_date d ON d.date_key = f.sale_date
GROUP BY d.year;
```

- External tables come from the Glue Data Catalog and are read from S3 by a separate Spectrum layer.
- On provisioned clusters it is billed by data scanned in S3, so Parquet and partitions matter here just like in Athena. Either way, less data scanned means faster queries.
- Good pattern: keep 13 months hot in Redshift, keep older years in S3, query both when needed.

**Provisioned vs serverless**

| | Provisioned | Serverless |
|---|---|---|
| Capacity | Choose node type (RA3 with managed storage is the common choice) and count | Base capacity in RPUs, scales up automatically, with a max you can set |
| Billing | Per node hour while running; reserved nodes for discount | Per RPU-second while queries run, 60-second minimum; no compute charge when idle |
| Ops | Resize, pause and resume, concurrency scaling settings | Little to manage |
| Fit | Steady, predictable, all-day load | Spiky, unpredictable, dev and test, new projects |

Docs: [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html), [Sort keys](https://docs.aws.amazon.com/redshift/latest/dg/t_Sorting_data.html), [Redshift Serverless billing](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing-on-demand.html)

## Follow-ups they ask

- **A query shows large `DS_BCAST_INNER` or `DS_DIST_BOTH` steps in `EXPLAIN`. What does that mean?** Data is being broadcast or redistributed for the join. Align distribution keys or make the small table `ALL`.
- **One slice is much slower than others. Why?** Distribution skew from a poor key. Pick a column with more even values or use `EVEN`.
- **Can you change a table's distribution style later?** Often yes with `ALTER TABLE ... ALTER DISTSTYLE` or `ALTER DISTKEY`; otherwise do a deep copy into a new table.
- **How do you handle upserts in Redshift?** Load changes into a staging table with `COPY`, then `MERGE` into the target (or delete matching rows and insert, inside one transaction).
- **What is concurrency scaling?** On provisioned clusters, Redshift can add temporary capacity for bursts of read queries so they do not queue.

## Common mistakes

- Using a low-cardinality or skewed column as the distribution key.
- Making a large, often-updated table `ALL`, which multiplies storage and slows loads.
- Choosing interleaved sort keys by default.
- Loading with many single-row `INSERT` statements.
- Assuming primary keys prevent duplicates.
- Leaving a provisioned cluster running all night for a workload that runs in the morning.

## Related questions

- [Athena vs Redshift vs EMR: when to use which](aws-0003-athena-vs-redshift-vs-emr.md)
- [Star schema vs snowflake schema](../data-modeling/dm-0002-star-schema-vs-snowflake-schema.md)
- [What is the grain of a fact table, and why declare it first?](../data-modeling/dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](../spark-pyspark/sp-0005-spark-join-strategies.md)

---

**Darunz** · Darun N · Chennai
