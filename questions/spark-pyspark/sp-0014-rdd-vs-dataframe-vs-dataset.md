---
id: sp-0014
title: RDD vs DataFrame vs Dataset, and why DataFrames are preferred in PySpark
topic: spark-pyspark/core-concepts
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# RDD vs DataFrame vs Dataset, and why DataFrames are preferred in PySpark

## Question

What is the difference between an RDD, a DataFrame and a Dataset in Spark? Which ones can you use from PySpark, and why do most teams write PySpark code with DataFrames instead of RDDs?

## 30-second answer

An RDD is the low-level API: a distributed collection of objects that you process with functions like `map` and `reduceByKey`. Spark cannot see inside those functions, so it cannot optimize them. A DataFrame is a distributed table with named columns and a schema. Because Spark knows the columns and the operations, the Catalyst optimizer can rewrite the plan and Tungsten can run it in compact binary form. A Dataset is the typed version of a DataFrame, only in Scala and Java. In PySpark a DataFrame is all you have on the high-level side, and it is usually much faster than RDD code, because the work stays inside the JVM instead of passing every row through Python.

## Full answer

**The three APIs side by side**

| | RDD | DataFrame | Dataset |
|---|---|---|---|
| What it holds | Any objects | Rows with named, typed columns | Typed objects, like a Scala case class |
| Schema | None known to Spark | Yes | Yes, plus compile-time types |
| Optimizer | No. Runs your functions as written | Catalyst rewrites the plan | Catalyst, with some limits for lambdas |
| Memory format | Java or Python objects | Tungsten binary rows | Tungsten binary rows, through encoders |
| Type errors caught | At runtime | At runtime (a wrong column name fails when the plan is analysed) | At compile time |
| Languages | Scala, Java, Python | Scala, Java, Python, R, SQL | Scala, Java only |

In Scala, a DataFrame is literally `Dataset[Row]`. Python has no compile-time types, so PySpark only exposes the DataFrame.

**The same job both ways.** Total sales per city:

```python
data = [("Chennai", 1200), ("Pune", 800), ("Chennai", 500), ("Kochi", 300)]

# RDD version
rdd = spark.sparkContext.parallelize(data)
totals_rdd = rdd.reduceByKey(lambda a, b: a + b)
print(sorted(totals_rdd.collect()))
# [('Chennai', 1700), ('Kochi', 300), ('Pune', 800)]

# DataFrame version
from pyspark.sql import functions as F

df = spark.createDataFrame(data, ["city", "amount"])
totals_df = df.groupBy("city").agg(F.sum("amount").alias("total_amount"))
totals_df.orderBy("city").show()
```

```
+-------+------------+
|   city|total_amount|
+-------+------------+
|Chennai|        1700|
|  Kochi|         300|
|   Pune|         800|
+-------+------------+
```

This code was not run here. The output is worked out by hand from the four sample rows.

**Why the DataFrame version is faster in PySpark**

1. **No Python in the hot path.** In the RDD version, `lambda a, b: a + b` is Python. Every row is serialized from the JVM to a Python worker process, processed, and sent back. In the DataFrame version, `F.sum` is a Spark expression, so the whole job runs in the JVM. Python only builds the plan.
2. **Catalyst can optimize.** It pushes filters down to the file reader, reads only the columns you use from Parquet or Delta, reorders some operations, and picks join strategies. With an RDD, Spark has no idea what your function does, so it can do none of this.
3. **Partial aggregation is automatic.** The DataFrame plan sums inside each partition before the shuffle (you can see `HashAggregate` twice in `explain()`). With RDDs you get this only if you remember to use `reduceByKey` instead of `groupByKey`.
4. **Compact memory.** Tungsten stores rows in a packed binary format, which uses less memory and less garbage collection than millions of Python or Java objects.
5. **Same speed in every language.** A DataFrame job in PySpark, Scala or SQL becomes the same physical plan, as long as you avoid Python UDFs.

**When an RDD still makes sense**

- Truly unstructured data where there are no columns yet, though even then `spark.read.text` plus string functions often works.
- Low-level control, such as a custom partitioner or `mapPartitions` logic that cannot be written as column expressions.
- Old code that already uses RDDs and works.

One modern catch: Spark Connect, the client and server mode added in Spark 3.4, does not support the RDD API. Databricks serverless compute and shared access mode clusters work this way, so `spark.sparkContext` and RDD code fail there. New code should use DataFrames.

**Converting between them**

```python
rows_rdd = df.rdd                            # DataFrame to RDD of Row objects
df_again = spark.createDataFrame(rows_rdd)   # back to a DataFrame, schema taken from the Rows
```

`df.rdd` is not free. It turns the binary rows into objects, and for PySpark it means Python processing again.

## Follow-ups they ask

- **Is a DataFrame lazy too?** Yes. Like RDDs, DataFrame transformations only build a plan. Nothing runs until an action such as `count`, `show` or `write`.
- **Are RDDs deprecated?** No, they are still the base that DataFrames run on. But almost all new features, such as AQE and the newer optimizer rules, work only for DataFrames and SQL.
- **What is the benefit of a Dataset in Scala, then?** Compile-time checks. If you rename a field in the case class, the code stops compiling instead of failing at night in production. The cost is that typed lambdas like `ds.map(_.amount * 2)` are opaque to Catalyst, similar to UDFs.
- **Is `groupByKey` on an RDD bad?** It sends every value for a key across the network before combining. `reduceByKey` or `aggregateByKey` combine inside each partition first, so they shuffle much less.
- **How do you see what Catalyst did?** `df.explain(True)` prints the parsed, analysed, optimized and physical plans. The Spark UI SQL tab shows the same plan with row counts after a run.

## Common mistakes

- Saying a DataFrame is "just an RDD with a schema" and stopping there. The point is that the schema lets Spark optimize.
- Saying Datasets are available in PySpark.
- Converting to `df.rdd` to do something a built-in function already does, such as splitting a string or a date calculation.
- Using `collect()` on an RDD to "check" a result inside a production job.

## Related questions

- [Spark architecture - driver, executors, cluster manager, jobs, stages and tasks](sp-0002-spark-architecture.md)
- [Transformations vs actions and lazy evaluation in Spark](sp-0003-transformations-vs-actions-lazy-evaluation.md)
- [Why Python UDFs are slow in PySpark and what to use instead](sp-0009-python-udfs-slow-alternatives.md)
- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)

---

**Darunz** · Darun N · Chennai
