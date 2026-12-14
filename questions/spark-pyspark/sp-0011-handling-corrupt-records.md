---
id: sp-0011
title: Handling corrupt or bad records when reading files in Spark
topic: spark-pyspark/reading-data
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Handling corrupt or bad records when reading files in Spark

## Question

Some rows in the CSV or JSON files you ingest are malformed. How does Spark handle bad records? Explain `PERMISSIVE`, `DROPMALFORMED` and `FAILFAST`, and how you capture the bad rows instead of losing them.

## 30-second answer

The `mode` option decides. `PERMISSIVE` is the default: Spark keeps the row, sets the fields it could not parse to null, and, if my schema has a corrupt-record column, puts the raw line there. `DROPMALFORMED` silently drops bad rows. `FAILFAST` fails the job on the first bad row. In production I use `PERMISSIVE` with `columnNameOfCorruptRecord`, split good and bad rows, and write the bad ones to a quarantine table. On Databricks, `badRecordsPath` can write bad records to a separate folder for me.

## Full answer

**The three modes** (for CSV and JSON)

| Mode | What happens to a bad row | Use when |
|---|---|---|
| `PERMISSIVE` (default) | Kept. Unparsable fields become null. The raw record goes into the corrupt-record column if it is in the schema | You want to load everything and inspect bad rows |
| `DROPMALFORMED` | Dropped, with no trace | Bad rows are expected noise and losing them is acceptable |
| `FAILFAST` | Throws an exception and stops | Any bad row means the file is wrong and must not load |

**Sample file** `payments.csv`

```
txn_id,city,amount
1,Chennai,450.00
2,Madurai,abc
3,Coimbatore,1200.50
```

**PERMISSIVE with a corrupt-record column**

```python
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType

schema = StructType([
    StructField("txn_id", IntegerType(), True),
    StructField("city", StringType(), True),
    StructField("amount", DoubleType(), True),
    StructField("_corrupt_record", StringType(), True),   # must be in the schema
])

raw = (spark.read
            .option("header", True)
            .option("mode", "PERMISSIVE")
            .option("columnNameOfCorruptRecord", "_corrupt_record")
            .schema(schema)
            .csv("/landing/payments.csv"))

raw.cache()          # see the note below
raw.show()
```

```
+------+----------+------+---------------+
|txn_id|      city|amount|_corrupt_record|
+------+----------+------+---------------+
|     1|   Chennai| 450.0|           null|
|     2|   Madurai|  null|  2,Madurai,abc|
|     3|Coimbatore|1200.5|           null|
+------+----------+------+---------------+
```

**Split and quarantine**

```python
good = raw.filter(F.col("_corrupt_record").isNull()).drop("_corrupt_record")
bad  = (raw.filter(F.col("_corrupt_record").isNotNull())
           .select("_corrupt_record")
           .withColumn("source_file", F.lit("payments.csv"))
           .withColumn("loaded_at", F.current_timestamp()))

good.write.mode("append").saveAsTable("bronze.payments")
bad.write.mode("append").saveAsTable("bronze.payments_quarantine")
```

Why the `cache()`: Spark does not allow a query on raw CSV or JSON files that references only the internal corrupt-record column, such as counting rows where it is not null. Caching (or saving) the parsed result first avoids that error.

**DROPMALFORMED and FAILFAST**

```python
clean_schema = StructType(schema.fields[:3])     # no corrupt column

dropped = (spark.read.option("header", True)
                .option("mode", "DROPMALFORMED")
                .schema(clean_schema)
                .csv("/landing/payments.csv"))   # rows 1 and 3 only

strict = (spark.read.option("header", True)
               .option("mode", "FAILFAST")
               .schema(clean_schema)
               .csv("/landing/payments.csv"))
strict.count()                                   # fails on row 2
```

**badRecordsPath (Databricks only)**

```python
df = (spark.read
           .option("header", True)
           .option("badRecordsPath", "/landing/_bad_records")
           .schema(clean_schema)
           .csv("/landing/payments.csv"))
```

Databricks writes the bad records, with the file path and the reason, as JSON files under a timestamped folder inside that path, and loads only the good rows. This option is not part of open source Spark.

**Good practice**

- Always pass a schema. With schema inference, a bad value can quietly turn a whole column into strings.
- Count bad rows per load and alert when the share crosses a threshold.
- Keep the quarantine table so the source team can fix and resend the data.

## Follow-ups they ask

- **What is the default name of the corrupt column?** `_corrupt_record`. You can change it with `columnNameOfCorruptRecord`.
- **Does this work for Parquet?** No. Parquet files carry their own schema, so there is no row-level parse error in the same way. A corrupt Parquet file fails the read; `spark.sql.files.ignoreCorruptFiles` can skip whole corrupt files.
- **Why did my DROPMALFORMED count change when I selected fewer columns?** For CSV, Spark parses only the columns the query needs. A row whose bad value is in a column you did not select may not be seen as malformed.
- **How does Auto Loader handle this?** It can put values that do not match the schema into a rescued data column (`_rescued_data`) instead of dropping them.

## Common mistakes

- Using PERMISSIVE without the corrupt column in the schema, so bad rows just become nulls and nobody notices.
- Using DROPMALFORMED in production without counting what was dropped.
- Filtering on `_corrupt_record` directly on the raw read and hitting the "only the corrupt record column" error.

## Related questions

- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Why Python UDFs are slow and what to use instead](sp-0009-python-udfs-slow-alternatives.md)
- [cache() vs persist() and storage levels](sp-0006-cache-vs-persist-storage-levels.md)

---

**Darunz** · Darun N · Chennai
