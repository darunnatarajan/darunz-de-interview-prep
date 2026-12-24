---
id: sp-0016
title: Schema inference vs explicit schemas, and schema evolution with mergeSchema
topic: spark-pyspark/reading-data
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, scenario, screening]
platforms: [spark, databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Schema inference vs explicit schemas, and schema evolution with mergeSchema

## Question

When you read CSV or JSON files in Spark, should you let Spark infer the schema or give it one? What can go wrong with inference? And when the source starts sending a new column, how do you handle that schema change in Parquet and Delta with `mergeSchema`?

## 30-second answer

For production pipelines I give an explicit schema. Inference costs an extra pass over the data, can guess the wrong types, like reading a store code `007` as the number 7, and can change from one day's files to the next, which breaks the tables downstream. Inference is fine for exploring a new file. For schema changes, Parquet reads take `mergeSchema` to combine the columns from all files, and Delta writes take `mergeSchema` to add new columns to the table on purpose. Without it, Delta rejects the write, which is schema enforcement protecting the table.

## Full answer

**What inference does**

| Format | Default | With inference |
|---|---|---|
| CSV | `inferSchema` is false, so every column is a string | `inferSchema=True` reads the data an extra time to guess types |
| JSON | Always infers, scanning all the data by default (`samplingRatio` 1.0) | Pass a schema to skip the scan |
| Parquet, ORC, Delta | Schema is stored in the files or the log | Nothing to infer |

**Sample file** `stores.csv`:

```
store_code,city,amount
007,Chennai,1200.50
012,Pune,800
```

**With inference**

```python
df = spark.read.option("header", True).option("inferSchema", True).csv("/data/stores.csv")
df.printSchema()
df.show()
```

```
root
 |-- store_code: integer (nullable = true)
 |-- city: string (nullable = true)
 |-- amount: double (nullable = true)

+----------+-------+------+
|store_code|   city|amount|
+----------+-------+------+
|         7|Chennai|1200.5|
|        12|   Pune| 800.0|
+----------+-------+------+
```

The leading zeros are gone, so `007` can no longer join to the store master table where it is a string. The amount became a `double`, which is not ideal for money.

**With an explicit schema**

```python
from pyspark.sql.types import StructType, StructField, StringType, DecimalType

store_schema = StructType([
    StructField("store_code", StringType(), True),
    StructField("city",       StringType(), True),
    StructField("amount",     DecimalType(10, 2), True),
])

# The same schema as a DDL string, which is shorter:
# store_schema = "store_code STRING, city STRING, amount DECIMAL(10,2)"

df = spark.read.option("header", True).schema(store_schema).csv("/data/stores.csv")
df.show()
```

```
+----------+-------+-------+
|store_code|   city| amount|
+----------+-------+-------+
|       007|Chennai|1200.50|
|       012|   Pune| 800.00|
+----------+-------+-------+
```

This code was not run here. Both outputs are worked out by hand from the two sample rows.

**Why explicit wins in production**

- **No extra pass.** On a few hundred GB of JSON, inference alone can take minutes, and it runs as a separate job before your real work.
- **Correct types.** Codes, phone numbers and PIN codes stay strings. Money can be `DECIMAL`. Dates can be dates.
- **Stable from run to run.** If one day's JSON has a field that is NULL everywhere, inference makes it a string. The next day it has numbers and becomes a long. A schema that changes on its own breaks writes and reports.
- **Bad data shows up.** With a fixed schema, a value that does not fit becomes NULL or goes to the corrupt record column, depending on the `mode`, instead of quietly changing the column type.

A practical habit: infer once on a sample, print it with `df.schema.simpleString()` or `df.schema.json()`, review it, and save that as the schema in your code.

**Schema evolution: a new column arrives**

Day 1 files have `order_id, amount`. From day 2, the source adds `coupon_code`.

*Parquet files, reading.* By default Spark takes the schema from one file, so the new column may or may not appear. Ask it to merge the footers of all files:

```python
orders = spark.read.option("mergeSchema", "true").parquet("/data/orders/")
orders.orderBy("order_id").show()
```

```
+--------+------+-----------+
|order_id|amount|coupon_code|
+--------+------+-----------+
|       1| 500.0|       null|
|       2| 300.0|       null|
|       3| 750.0|   DIWALI10|
|       4| 420.0|       null|
+--------+------+-----------+
```

Old rows get NULL for the new column. Merging is off by default because reading every footer is slow when there are many files.

*Delta tables, writing.* Delta stores the schema in its transaction log and enforces it. An append with an extra column fails unless you allow it:

```python
(day2_df.write
    .format("delta")
    .mode("append")
    .option("mergeSchema", "true")
    .saveAsTable("silver.orders"))
```

The table gains `coupon_code`, and old rows read it as NULL. For `MERGE INTO`, the equivalent is the session setting `spark.databricks.delta.schema.autoMerge.enabled`, or `MERGE WITH SCHEMA EVOLUTION` on newer Databricks runtimes.

What `mergeSchema` does not do: it adds columns and allows only a few safe type widenings. Changing a column from `INT` to `STRING`, or renaming or dropping one, needs `overwriteSchema` with a full rewrite, or column mapping on Delta. Treat those as planned changes, not something that happens automatically.

*Auto Loader on Databricks.* It tracks the schema in `cloudFiles.schemaLocation`. With the default `addNewColumns` mode, the stream stops once when it sees a new column, records it, and picks it up on restart. Values that do not fit the schema go to the `_rescued_data` column instead of being lost.

## Follow-ups they ask

- **Should bronze use an explicit schema too?** Many teams land bronze with everything as strings, or with a rescued data column, so nothing is lost, and apply strict types in silver. The key is that the decision is made by you, not guessed by inference.
- **What is the difference between schema enforcement and schema evolution?** Enforcement rejects writes that do not match the table. Evolution is when you deliberately let the table change, for example with `mergeSchema`. Delta does enforcement by default.
- **How do you catch an unexpected schema change before it breaks things?** Compare the incoming schema with the expected one at the start of the job and fail or alert on a difference. On Databricks, Auto Loader's schema tracking does much of this for you.
- **JSON inference is slow on a huge folder. Any middle ground?** Set `samplingRatio` to read a fraction of the records for inference, but it can miss rare fields. A saved explicit schema is still better.
- **Does column order matter?** For CSV with an explicit schema, yes: Spark maps by position, not by header name, so a source that reorders columns gives wrong data silently. Check the header, or enforce it with `enforceSchema` set to false so Spark validates the header against the schema.

## Common mistakes

- Using `inferSchema=True` in a scheduled job and getting different types on different days.
- Losing leading zeros in codes and IDs.
- Storing money as `double`.
- Turning on `mergeSchema` everywhere "just in case", so a typo in a column name upstream silently adds a new column to the table.
- Expecting `mergeSchema` to handle a type change or a rename.

## Related questions

- [Handling corrupt or bad records when reading files in Spark](sp-0011-handling-corrupt-records.md)
- [Arrays and structs in PySpark - explode, explode_outer, posexplode and flattening nested JSON](sp-0015-arrays-structs-explode-flatten-json.md)
- [Delta Lake: what does the transaction log give you?](../warehousing-lakehouse/wl-0004-delta-lake-transaction-log.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](../warehousing-lakehouse/wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)

---

**Darunz** · Darun N · Chennai
