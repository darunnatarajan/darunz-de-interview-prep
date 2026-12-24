---
id: aws-0002
title: AWS Glue Data Catalog, crawlers, ETL jobs and job bookmarks
topic: aws/glue
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, aws-data-engineer, big-data-engineer]
rounds: [screening, scenario, pyspark]
platforms: [aws-glue, s3, athena, spark]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# AWS Glue Data Catalog, crawlers, ETL jobs and job bookmarks

## Question

Explain the main parts of AWS Glue: the Data Catalog, crawlers and Glue ETL jobs. A Glue job reads new JSON files from S3 every hour and writes Parquet. How do job bookmarks make sure each run picks up only new files? What can go wrong with them?

## 30-second answer

The Glue Data Catalog is a central, Hive-metastore-compatible store of databases, tables, schemas and partitions; Athena, Redshift Spectrum, EMR and Glue jobs all read table definitions from it. A crawler scans a data store such as S3, infers the schema with classifiers and creates or updates catalog tables and partitions. A Glue ETL job is serverless Spark (or a small Python shell job) that I size in DPUs and pay for by run time. Job bookmarks store state between runs, so with bookmarks enabled the job reads only S3 files it has not processed before. The state is saved only when `job.commit()` runs, each source needs a stable `transformation_ctx`, and bookmarks track sources only, not what you wrote, so reruns can still duplicate output if I am careless.

## Full answer

**1. Data Catalog**

- Databases contain tables; each table has a location (for example an S3 prefix), a schema, a format (SerDe) and partitions.
- It is the shared metadata layer: define a table once and query it from Athena, Redshift Spectrum, EMR Spark or Glue.
- Access can be controlled with IAM, and with AWS Lake Formation for table, column and row-level permissions.

**2. Crawlers**

- A crawler points at S3 paths (or JDBC sources), samples files, and uses classifiers (built-in for JSON, CSV, Parquet, Avro and others, or custom ones) to work out the format and schema.
- Hive-style folders like `ingest_date=2026-12-24/` become partition columns.
- You can run it on a schedule, on demand, or set it to crawl only new folders or S3 events, which is cheaper for big buckets.
- A schema change policy decides whether the crawler updates the table, only logs the change, or marks removed tables as deprecated.

When not to use a crawler: if you already know the schema, define the table yourself (DDL in Athena, CloudFormation, Terraform), and add partitions from the job itself or use Athena partition projection. Crawlers can guess types wrongly (a column of numbers that once had "NA" becomes a string) and can split one dataset into many tables if files differ.

**3. Glue ETL jobs**

- Types: Spark jobs (Python or Scala), streaming Spark jobs, and Python shell jobs for small tasks.
- Capacity is set by worker type and number of workers. One DPU is 4 vCPUs and 16 GB of memory. A G.1X worker is 1 DPU, a G.2X is 2 DPUs; R workers are memory-optimised.
- Glue adds `DynamicFrame`, which handles messy schemas (for example a field that is sometimes a string and sometimes a number) with `ResolveChoice`. You can convert to a Spark `DataFrame` with `toDF()` for normal Spark code.
- Glue Studio gives a visual editor; Glue Data Quality adds rule-based checks.
- For jobs that are not urgent, the Flex execution class runs on spare capacity at a lower price, with a possible start delay.

**4. Job bookmarks, with an example**

```python
import sys
from awsglue.context import GlueContext
from awsglue.job import Job
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from pyspark.sql import functions as F

args = getResolvedOptions(sys.argv, ["JOB_NAME"])
sc = SparkContext()
glue_context = GlueContext(sc)
spark = glue_context.spark_session

job = Job(glue_context)
job.init(args["JOB_NAME"], args)          # loads the last bookmark state

orders_dyf = glue_context.create_dynamic_frame.from_catalog(
    database="shopkart_raw",
    table_name="orders_json",
    transformation_ctx="read_orders_json",  # bookmark state is stored under this name
)

orders_df = (
    orders_dyf.toDF()
    .withColumn("order_date", F.to_date("order_ts"))
    .dropDuplicates(["order_id", "order_ts"])
)

(orders_df.write
    .mode("append")
    .partitionBy("order_date")
    .parquet("s3://shopkart-lake-prod/silver/orders/"))

job.commit()                               # saves the new bookmark state
```

This code was not run here. Run the job with the job parameter `--job-bookmark-option` set to `job-bookmark-enable`.

How it works and what to say:

| Option | Behaviour |
|---|---|
| `job-bookmark-disable` (default) | Reads everything every run |
| `job-bookmark-enable` | Reads only data new since the last committed run, then saves state |
| `job-bookmark-pause` | Reads incremental data but does not move the bookmark |

- For S3, the bookmark uses object last-modified times. A file changed after the last run is read again.
- For JDBC sources, it uses one or more bookmark key columns, which must only increase or only decrease (such as an id or update timestamp).
- Supported S3 formats on current Glue versions include JSON, CSV, Avro, XML, Parquet and ORC.

**What can go wrong**

- No `job.commit()` (or the job fails before it): state is not saved and the next run reads the same files again.
- Missing or changing `transformation_ctx`, or changing the source path while keeping the old one: the job uses the wrong state and may skip or reread files.
- Bookmarks do not track the target. If a run writes output and then fails before commit, the rerun writes the same data again. Make writes idempotent: write to a run-specific path and swap, or use a table format with `MERGE` (Iceberg, Hudi or Delta).
- Reset (`aws glue reset-job-bookmark`) or rewind reprocesses data but does not delete old output.
- Very large partitions with huge file counts can make the driver run out of memory while listing; consolidate small files upstream.

Docs: [Tracking processed data using job bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html), [AWS Glue worker types](https://docs.aws.amazon.com/glue/latest/dg/worker-types.html)

## Follow-ups they ask

- **Glue job or EMR?** Glue for serverless, standard Spark ETL with little cluster management. EMR when you need full control of Spark configs, custom libraries, long-running clusters or lower cost at steady high volume.
- **How do you add partitions without a crawler?** Write the partition and then call the Glue `BatchCreatePartition` API, run `MSCK REPAIR TABLE` or `ALTER TABLE ADD PARTITION` in Athena, or use partition projection so Athena computes partitions from a pattern.
- **DynamicFrame or DataFrame?** DynamicFrame for reading messy, schema-changing sources and for bookmarks; DataFrame for most transformations because the Spark API is richer. Converting between them is cheap.
- **How do you pass secrets to a Glue job?** Use AWS Secrets Manager and an IAM role for the job, never plain job parameters.
- **How do you make the job only read yesterday's partition?** Use a push-down predicate on partition columns when reading from the catalog, so Glue lists only matching partitions.

## Common mistakes

- Enabling bookmarks but forgetting `job.commit()`.
- Thinking bookmarks prevent duplicate output. They only track input.
- Running a crawler on every job run when the schema never changes, wasting time and money.
- Letting a crawler create dozens of tables from one folder because file schemas differ slightly.
- Over-sizing workers instead of fixing small files or skew.

## Related questions

- [S3 for data lakes: buckets, prefixes, storage classes, lifecycle and consistency](aws-0001-s3-for-data-lakes.md)
- [Athena vs Redshift vs EMR: when to use which](aws-0003-athena-vs-redshift-vs-emr.md)
- [Full load vs incremental load, and the watermark approach](../etl-elt-pipelines/etl-0002-full-vs-incremental-load-watermark.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)

---

**Darunz** · Darun N · Chennai
