---
id: aws-0003
title: "Athena vs Redshift vs EMR: when to use which"
topic: aws/service-choice
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, aws-data-engineer, big-data-engineer]
rounds: [scenario, system-design, managerial]
platforms: [athena, redshift, aws-emr, aws-glue, s3, spark]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Athena vs Redshift vs EMR: when to use which

## Question

Your team has 40 TB of Parquet data in S3. Analysts want ad hoc SQL, the finance team wants a dashboard used by 200 people every morning, and the data science team needs heavy Spark jobs for feature building. When would you use Amazon Athena, Amazon Redshift and Amazon EMR? Where does AWS Glue fit?

## 30-second answer

Athena is serverless SQL directly on S3 through the Glue Data Catalog; I pay for data scanned, so it is great for ad hoc and occasional queries on well-partitioned Parquet. Redshift is a managed MPP data warehouse, provisioned or serverless; it is the choice for many concurrent BI users, complex joins on modelled data and steady, fast dashboards. EMR is managed Spark and other big data frameworks, on EC2, on EKS or serverless; it is for heavy, custom processing where I need control over the engine. Glue is the serverless Spark option for standard ETL plus the shared catalog. For this case: Athena for analysts, Redshift for the finance dashboard, EMR (or Glue) for the feature jobs, all on the same S3 data and catalog.

## Full answer

**Side by side**

| | Athena | Redshift | EMR | Glue ETL |
|---|---|---|---|---|
| What it is | Serverless SQL on S3 (Trino-based engine) | Managed MPP warehouse | Managed Spark, Hive, Trino, Flink and more | Serverless Spark for ETL |
| Data lives in | S3 | Redshift managed storage (plus S3 via Spectrum) | S3 (or HDFS on cluster) | S3 and other sources |
| You manage | Almost nothing | Node type and count, or base capacity on serverless | Cluster size, instance types, configs | Worker type and count |
| Pricing model | Per data scanned, or provisioned capacity | Per node hour, or per RPU-second on serverless | Per instance hour (or per vCPU and memory on EMR Serverless) | Per DPU-hour |
| Sweet spot | Ad hoc queries, data exploration, infrequent reports | High-concurrency BI, complex joins, consistent low latency | Heavy or custom processing, ML features, long jobs | Standard batch ETL with little ops work |
| Weak spot | Unpartitioned or CSV data is slow and costly; many concurrent heavy dashboards | Paying for idle provisioned clusters; loading data in first | Needs Spark and ops skills | Less control, startup time per run |

**How to decide, in questions**

1. **How often is the data queried, and by how many people?** Rare and exploratory points to Athena. All-day dashboards for hundreds of users point to Redshift.
2. **Is it SQL or code?** SQL-only analytics fits Athena or Redshift. Python or Scala with custom libraries, ML or graph work fits EMR or Glue.
3. **How much control do you need?** Specific Spark versions, tuned configs, spot instances, custom AMIs: EMR. Want no clusters: Glue, Athena, Redshift Serverless or EMR Serverless.
4. **What latency is expected?** Sub-second to a few seconds on modelled data with many users is Redshift territory. Seconds to minutes for exploration is fine on Athena.
5. **What does the team know?** A SQL-heavy BI team runs Redshift and Athena easily; a Spark team gets more from EMR.

**Making Athena cheap and fast**

- Store Parquet or ORC, compressed, in files of roughly 100 MB or more.
- Partition by the main filter (usually date) and always filter on it.
- Use partition projection for tables with many partitions.
- Select only needed columns.
- Use workgroups with per-query data scan limits so one bad query cannot scan 40 TB.
- Use CTAS or `INSERT INTO` to write cleaned Parquet results back to S3.

```sql
-- partition filter + only needed columns = small scan
SELECT city, SUM(amount_inr) AS gmv_inr
FROM shopkart_silver.orders
WHERE order_date BETWEEN DATE '2026-12-01' AND DATE '2026-12-07'
GROUP BY city;
```

**Mixing them is normal**

- Raw and curated data in S3, tables in the Glue Data Catalog.
- Glue or EMR builds curated and gold tables.
- Athena for analysts and data checks.
- Redshift loads gold tables (`COPY` from S3) for dashboards, and uses Redshift Spectrum to join warehouse tables with older history still in S3.
- Open table formats like Apache Iceberg let Athena, EMR, Glue and Redshift read the same tables.

**For the question's scenario**

- Analysts: Athena on partitioned Parquet with a workgroup scan limit.
- Finance dashboard: Redshift Serverless with base capacity sized for 8 to 10 AM IST, gold tables loaded nightly, BI tool pointed at it.
- Data science features: EMR Serverless or EMR on EC2 with spot task nodes for the heavy Spark jobs; Glue if the jobs are standard and the team prefers no cluster settings.

Check each service's pricing page for current rates in your region (for example Mumbai, ap-south-1).

Docs: [Billing for Redshift Serverless on-demand compute](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing-on-demand.html)

## Follow-ups they ask

- **Athena or Redshift Spectrum for S3 data?** Athena is standalone and serverless. Spectrum is for when you already have Redshift and want to join warehouse tables with S3 tables in one query.
- **Why is an Athena query costly even with a small result?** It scanned a lot of data: CSV or JSON instead of Parquet, no partition filter, or `SELECT *`.
- **When would you pick EMR over Glue for the same Spark job?** When you need tuning Glue does not allow, very long or always-on jobs where cluster pricing is cheaper, or frameworks other than Spark.
- **Can Redshift replace the data lake?** It can hold curated data, but keeping raw and full history in S3 is cheaper and lets other engines read it.
- **What is EMR Serverless?** You submit Spark or Hive jobs to an application without managing clusters; it scales workers per job and bills for resources used.

## Common mistakes

- Picking one tool for every workload.
- Running heavy morning dashboards on Athena over raw JSON and blaming Athena for cost.
- Keeping a large provisioned Redshift cluster running all day for a workload that runs two hours.
- Using EMR for simple SQL transforms that Athena CTAS or Redshift could do with less effort.
- Forgetting that all three can share one Glue Data Catalog and one copy of the data in S3.

## Related questions

- [AWS Glue Data Catalog, crawlers, ETL jobs and job bookmarks](aws-0002-glue-catalog-crawlers-jobs-bookmarks.md)
- [Redshift distribution styles, sort keys, Spectrum, and provisioned vs serverless](aws-0004-redshift-distribution-sort-keys-spectrum.md)
- [Synapse dedicated SQL pool vs serverless SQL pool vs Databricks SQL](../azure/az-0004-synapse-dedicated-vs-serverless-vs-databricks-sql.md)
- [Data warehouse vs data lake vs lakehouse](../warehousing-lakehouse/wl-0001-warehouse-vs-lake-vs-lakehouse.md)

---

**Darunz** · Darun N · Chennai
