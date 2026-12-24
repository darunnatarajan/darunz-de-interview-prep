---
id: sf-0004
title: Load data into Snowflake with stages, COPY INTO, Snowpipe and file formats
topic: snowflake/data-loading
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, snowflake-developer, aws-data-engineer]
rounds: [screening, scenario]
platforms: [snowflake, s3]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Load data into Snowflake with stages, COPY INTO, Snowpipe and file formats

## Question

A UPI payments app drops gzipped CSV files into an S3 bucket every few minutes. Explain how you load them into Snowflake. What are internal and external stages, what does a file format do, how does `COPY INTO` work, and when would you use Snowpipe instead of a scheduled `COPY`?

## 30-second answer

A stage is a pointer to where files sit. An external stage points to my S3 bucket through a storage integration, so no keys are in code. A named file format tells Snowflake how to parse the files: type, delimiter, header and compression. `COPY INTO` loads files from the stage into a table in one transaction, and it remembers which files it already loaded, so rerunning it does not duplicate them. For files that arrive all day, I use Snowpipe with auto-ingest: S3 sends an event notification and Snowpipe loads each new file with serverless compute, usually within a minute. For one big daily batch, a scheduled `COPY` on a warehouse is fine.

## Full answer

**Stages**

| Stage | Reference | Where files live | Typical use |
|---|---|---|---|
| User stage | `@~` | Inside Snowflake, one per user | Quick personal uploads |
| Table stage | `@%table_name` | Inside Snowflake, one per table | Files only for that table |
| Named internal stage | `@my_stage` | Inside Snowflake | Shared uploads, can hold a file format |
| Named external stage | `@my_s3_stage` | Your S3, ADLS or GCS | Data lake landing zones |

Files go into internal stages with the `PUT` command from a client such as SnowSQL. External stages read the bucket directly.

**Setting up the S3 route**

```sql
-- 1. storage integration: Snowflake gets an IAM role to assume, no access keys
CREATE STORAGE INTEGRATION s3_payments_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<account_id>:role/snowflake-payments-read'
  STORAGE_ALLOWED_LOCATIONS = ('s3://upi-landing/payments/');

-- 2. file format
CREATE FILE FORMAT csv_gz
  TYPE = CSV
  FIELD_DELIMITER = ','
  SKIP_HEADER = 1
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  NULL_IF = ('', 'NULL')
  COMPRESSION = GZIP;

-- 3. external stage
CREATE STAGE payments_stage
  URL = 's3://upi-landing/payments/'
  STORAGE_INTEGRATION = s3_payments_int
  FILE_FORMAT = csv_gz;

LIST @payments_stage;
```

After step 1, `DESC INTEGRATION s3_payments_int` shows the Snowflake IAM user and external id that you add to the trust policy of the AWS role.

**Bulk load with COPY INTO**

```sql
-- check files first without loading
COPY INTO raw.payments
FROM @payments_stage
PATTERN = '.*2026-12-24.*[.]csv[.]gz'
VALIDATION_MODE = RETURN_ERRORS;

-- real load
COPY INTO raw.payments (txn_id, payer_vpa, payee_vpa, amount_inr, status, txn_ts, _file)
FROM (
  SELECT $1, $2, $3, $4, $5, $6, METADATA$FILENAME
  FROM @payments_stage
)
PATTERN = '.*2026-12-24.*[.]csv[.]gz'
ON_ERROR = 'CONTINUE';
```

This SQL was not run here. Points to explain:

- **Load metadata.** `COPY INTO` keeps a record of loaded files on the target table for 64 days and skips them on the next run. `FORCE = TRUE` loads them again (and duplicates rows).
- **ON_ERROR.** Default for bulk `COPY` is `ABORT_STATEMENT`. `CONTINUE` skips bad rows, `SKIP_FILE` skips the whole file. Check rejected rows afterwards with the `VALIDATE` table function or the load history.
- **Transformations while loading.** You can select columns, reorder, cast and add `METADATA$FILENAME`, but not joins or aggregations.
- **PURGE = TRUE** removes loaded files from the stage. Default is `FALSE`.
- **Parquet and JSON.** Load into a `VARIANT` column, or use `MATCH_BY_COLUMN_NAME` for Parquet to map columns by name.

**Continuous load with Snowpipe**

```sql
CREATE PIPE raw.payments_pipe
  AUTO_INGEST = TRUE
AS
COPY INTO raw.payments
FROM @payments_stage
FILE_FORMAT = (FORMAT_NAME = 'csv_gz');

SHOW PIPES;   -- the notification_channel column holds the SQS queue ARN
```

Then configure an S3 event notification on the bucket prefix to that SQS queue. New files are loaded as events arrive.

| | Scheduled bulk COPY | Snowpipe |
|---|---|---|
| Compute | Your warehouse | Snowflake-managed serverless |
| Trigger | Schedule, task or orchestrator | Cloud event notification or REST call |
| Latency | Minutes to hours | Usually about a minute, not guaranteed |
| Load history | 64 days, on the table | 14 days, on the pipe |
| Default ON_ERROR | ABORT_STATEMENT | SKIP_FILE |
| Transactions | One per COPY | Can split into many |

**File size.** Aim for compressed files of about 100 to 250 MB. Thousands of tiny files slow loading and, with Snowpipe, add overhead. Very large single files cannot be split across threads well.

Docs: [Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro), [COPY INTO table](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table)

## Follow-ups they ask

- **You loaded the same file twice. Why?** It was loaded with `FORCE = TRUE`, or reloaded after the 64-day window, or loaded once by Snowpipe and once by a manual `COPY`, because the two keep separate load records.
- **Does Snowpipe load files in order?** It tends to load older files first, but order is not guaranteed. Use a timestamp in the data, not load order, for ordering logic.
- **A new pipe ignores files already in the bucket. How do you load them?** Run `ALTER PIPE ... REFRESH` for recent files, or a one-time bulk `COPY` for older ones.
- **When would you use Snowpipe Streaming or Kafka connector instead?** When rows come from an application or Kafka topic rather than as files, and you need lower latency than file-based loading.
- **How do you handle schema changes in CSV?** Land into a raw table with a flexible shape (or `VARIANT` for JSON), and let the next step map columns. For Parquet, `MATCH_BY_COLUMN_NAME` tolerates column order changes.

## Common mistakes

- Putting AWS access keys in the stage definition instead of a storage integration.
- Running `COPY` with `FORCE = TRUE` "just to be safe" and doubling data.
- Using `ON_ERROR = CONTINUE` and never checking how many rows were rejected.
- Mixing Snowpipe and manual `COPY` on the same files.
- Writing thousands of 1 KB files per minute and wondering why loading is slow and costly.

## Related questions

- [Streams and Tasks for incremental pipelines in Snowflake](sf-0005-streams-and-tasks-incremental-pipeline.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](../warehousing-lakehouse/wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)
- [S3 for data lakes: buckets, prefixes, storage classes, lifecycle and consistency](../aws/aws-0001-s3-for-data-lakes.md)

---

**Darunz** · Darun N · Chennai
