---
id: py-0007
title: Read a large CSV in chunks with pandas, and when to move to PySpark
topic: python/pandas
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, big-data-engineer, analytics-engineer, etl-bi-developer]
rounds: [coding, scenario, screening]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Read a large CSV in chunks with pandas, and when to move to PySpark

## Question

You have a transactions CSV too big to load into memory with pandas. Write code that reads it in chunks and gives the total UPI amount, count and average per city. Then tell me when you would stop using pandas and move the job to PySpark.

## 30-second answer

I call `pd.read_csv` with `chunksize`, which returns an iterator of DataFrames. I also read only the columns I need and set small dtypes like `category`. For each chunk I filter and group, but I keep the **sum and count**, not the average, because an average of chunk averages is wrong when chunks have different row counts. At the end I add the partial results and compute the average once. I move to PySpark when the data no longer fits one machine, when one machine is too slow, or when the data already lives in a lake as many files and the job needs joins or runs every day.

## Full answer

Sample file `transactions.csv`: 1,000,000 rows, about 42 MB, made with a script.

```text
txn_id,txn_date,city,mode,amount
1,2026-11-15,Hyderabad,CARD,9042.13
2,2026-11-28,Hyderabad,UPI,3701.36
```

Code (tested on pandas 3.0.5):

```python
import pandas as pd

pd.set_option("display.float_format", "{:,.2f}".format)

partials = []
rows_read = 0
for chunk in pd.read_csv(
    "transactions.csv",
    usecols=["city", "mode", "amount"],            # read only the columns you need
    dtype={"city": "category", "mode": "category", "amount": "float64"},
    chunksize=250_000,
):
    rows_read += len(chunk)
    upi = chunk[chunk["mode"] == "UPI"]
    # keep sum and count per chunk, not the mean
    partials.append(upi.groupby("city", observed=True)["amount"].agg(["sum", "count"]))

combined = pd.concat(partials).groupby(level=0).sum()
combined["avg_amount"] = combined["sum"] / combined["count"]
print("chunks:", len(partials), "| rows read:", rows_read)
print(combined.sort_values("sum", ascending=False).to_string())
```

Output:

```text
chunks: 4 | rows read: 1000000
                     sum  count  avg_amount
city                                       
Hyderabad 557,084,505.98  55596   10,020.23
Bengaluru 556,860,415.10  55827    9,974.75
Delhi     556,836,571.32  55672   10,002.09
Mumbai    556,559,322.87  55727    9,987.25
Pune      552,871,895.09  55345    9,989.55
Chennai   552,460,506.55  55330    9,984.83
```

I checked it against a full load of the same file with a single `groupby`, and the sums, counts and averages match to two decimals.

Memory, measured with `memory_usage(deep=True)`:

- Full file loaded with default settings: **176.7 MB** in memory.
- One chunk of 250,000 rows with only 3 columns and `category` dtypes: **2.4 MB**.

So memory now depends on the chunk size, not the file size. The same loop works for a 50 GB file; it just takes longer.

Rules that make chunking correct:

- **Only use aggregates that can be combined.** Sum, count, min and max combine safely. Compute mean as total sum divided by total count. A median or an exact distinct count cannot be combined this simply.
- **Watch for a group split across chunks.** That is why each chunk produces partial results that are combined at the end, instead of being written out as final answers.
- **Set dtypes up front.** Otherwise pandas guesses per chunk and can pick different types in different chunks.

**When to move from pandas to PySpark.**

| Signal | Stay on pandas | Move to PySpark |
|---|---|---|
| Data size | Fits comfortably in one machine's RAM, or one chunked pass is enough | Tens of GB to TB, or growing every day |
| Speed | Single-machine run time is fine | Needs to run in parallel across a cluster to meet the SLA |
| Work | Simple filters and aggregations | Large joins, window functions, many-to-many logic across big tables |
| Where data lives | One local or small file | Many Parquet or Delta files in S3 or ADLS, already on Databricks or EMR |
| Run pattern | Ad hoc analysis | Scheduled production pipeline with retries and lineage |

The same job in PySpark (not run here, since Spark is not installed in this environment):

```python
from pyspark.sql import functions as F

result = (
    spark.read.option("header", True).schema("txn_id LONG, txn_date DATE, city STRING, mode STRING, amount DOUBLE")
    .csv("s3://raw/transactions/")
    .filter(F.col("mode") == "UPI")
    .groupBy("city")
    .agg(F.sum("amount").alias("sum"), F.count("*").alias("count"), F.avg("amount").alias("avg_amount"))
)
```

Spark does the partial and final aggregation for you, across many machines. Note the explicit schema: without it, Spark has to read the data an extra time to infer types.

There are middle options too. Polars and DuckDB handle data larger than memory on one machine and are often much faster than pandas. On Spark, the pandas API on Spark (`pyspark.pandas`) lets pandas-style code run on a cluster.

## Follow-ups they ask

- **How do you pick the chunk size?** Large enough to keep the per-chunk overhead small, small enough to fit in memory with room to spare. Start around 100,000 to 1,000,000 rows and measure.
- **How would you compute an exact median with chunks?** You cannot combine chunk medians. Either sort and scan, keep a count per value if there are few distinct values, use an approximate method, or use Spark's `percentile_approx`.
- **The CSV is 50 GB but you only need 3 columns. Anything better than chunking?** Convert it once to Parquet. Parquet is columnar and compressed, so later reads load only the needed columns and are much faster.
- **What does `observed=True` do in the groupby?** With a `category` column, it groups only the categories that appear in the data, not every possible category.
- **Why not just add more RAM?** It works for a while, but a single machine has a ceiling and no fault tolerance. If the data grows every month, plan for a distributed engine.

## Common mistakes

- Averaging the per-chunk averages.
- Writing a final result per chunk when the same group appears in more than one chunk.
- Loading all columns with default dtypes and then blaming pandas for memory.
- Moving to Spark for a 200 MB file. The cluster start-up and shuffle cost more than they save.
- Letting Spark infer the schema on a large CSV in production.

## Related questions

- [Read a huge file line by line with generators and yield](py-0002-generators-read-huge-file.md)
- [Count word frequency and find duplicates with dict and Counter](py-0003-word-frequency-and-duplicates-counter.md)
- [Difference between repartition and coalesce in Spark](../spark-pyspark/sp-0001-repartition-vs-coalesce.md)
- [Transformations vs actions and lazy evaluation in Spark](../spark-pyspark/sp-0003-transformations-vs-actions-lazy-evaluation.md)

---

**Darunz** · Darun N · Chennai
