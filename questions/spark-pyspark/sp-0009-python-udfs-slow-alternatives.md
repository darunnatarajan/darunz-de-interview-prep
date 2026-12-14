---
id: sp-0009
title: Why Python UDFs are slow in PySpark and what to use instead
topic: spark-pyspark/udfs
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

# Why Python UDFs are slow in PySpark and what to use instead

## Question

Why are Python UDFs slow in PySpark? What alternatives do you use, and when is a pandas UDF the right choice?

## 30-second answer

Spark runs on the JVM, but a Python UDF runs in separate Python worker processes. Every row is converted, pickled, sent to Python, processed one at a time and sent back. Spark also cannot see inside the function, so it cannot optimize around it. My first choice is built-in functions in `pyspark.sql.functions`, which run inside the JVM and get full optimization. If I really need custom Python logic, I use a pandas UDF, which moves data in Arrow batches and runs vectorized pandas code.

## Full answer

**Why a plain Python UDF is slow**

1. **Data crosses the JVM-Python boundary.** Executors start Python worker processes. Rows are serialized from Spark's internal format, pickled, sent over a local socket, unpickled in Python, and the result goes back the same way.
2. **Row-at-a-time calls.** Your Python function is called once per row, with Python's per-call overhead.
3. **A black box for the optimizer.** Catalyst cannot see what the UDF does. It cannot push a filter on the UDF's output down to the file scan, and the UDF is not part of Spark's generated code.

**Example: put UPI transactions into amount bands**

```python
from pyspark.sql import functions as F

txns = spark.createDataFrame(
    [(1, "Chennai", 450.0), (2, "Mumbai", 2500.0), (3, "Delhi", 12000.0)],
    ["txn_id", "city", "amount_inr"],
)
```

Slow way, a Python UDF:

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

@udf(returnType=StringType())
def band_udf(amount):
    if amount is None:
        return None
    if amount < 1000:
        return "small"
    if amount < 10000:
        return "medium"
    return "large"

txns.withColumn("band", band_udf("amount_inr"))
```

Best way, built-in functions:

```python
banded = txns.withColumn(
    "band",
    F.when(F.col("amount_inr") < 1000, "small")
     .when(F.col("amount_inr") < 10000, "medium")
     .otherwise("large"),
)
banded.show()
```

```
+------+-------+----------+------+
|txn_id|   city|amount_inr|  band|
+------+-------+----------+------+
|     1|Chennai|     450.0| small|
|     2| Mumbai|    2500.0|medium|
|     3|  Delhi|   12000.0| large|
+------+-------+----------+------+
```

When the logic really needs Python, a pandas UDF:

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf

@pandas_udf("string")
def band_pandas(amount: pd.Series) -> pd.Series:
    band = pd.Series("large", index=amount.index)
    band[amount < 10000] = "medium"
    band[amount < 1000] = "small"
    return band.where(amount.notna(), None)

txns.withColumn("band", band_pandas("amount_inr"))
```

**Alternatives, in order of preference**

1. **Built-in functions**: `when`, `regexp_extract`, `date_format`, `split`, `from_json` and hundreds more. Check `pyspark.sql.functions` before writing a UDF.
2. **SQL expressions and higher-order functions**: `F.expr(...)`, and for arrays `transform`, `filter`, `exists`, `aggregate`, so you do not need a UDF to loop over an array.
3. **pandas UDFs**: data moves in Apache Arrow column batches and your code works on whole `pandas.Series`. Use them for vectorized numeric work, calling a Python library, or scoring an ML model on each batch.
4. **Arrow for plain UDFs**: in Spark 3.5 and later, a plain Python UDF can use Arrow for the data transfer (`useArrow=True`), which reduces the serialization cost but still calls your function row by row.
5. **Scala or Java UDF**: avoids the Python process, but is still a black box to Catalyst.

## Follow-ups they ask

- **Why does my UDF return all nulls?** Usually the declared return type does not match what the function returns, for example declaring `IntegerType` but returning a float. Spark gives null instead of an error.
- **Does a pandas UDF remove all overhead?** No. Data still goes to Python, but in efficient Arrow batches, and the work is vectorized. It is usually much faster than a plain UDF, but slower than built-ins.
- **What are `applyInPandas` and `mapInPandas`?** Grouped and batch versions: `groupBy(...).applyInPandas(func, schema)` runs a pandas function on each group, for example training one forecast per store.
- **How do you prove the UDF is the bottleneck?** Compare runtimes with and without it, and check the plan: a plain UDF shows as `BatchEvalPython`, a pandas UDF as `ArrowEvalPython`.

## Common mistakes

- Writing a UDF for something a built-in already does, like trimming, string matching or date parsing.
- Forgetting null handling inside a plain UDF, which then fails with a `TypeError` on `None`.
- Filtering on a UDF result and expecting Spark to push the filter down to the files.
- Using a pandas UDF with `.apply()` row by row inside it, which throws away the vectorization.

## Related questions

- [Transformations vs actions and lazy evaluation](sp-0003-transformations-vs-actions-lazy-evaluation.md)
- [Executor memory and OOM errors](sp-0012-executor-memory-and-oom-errors.md)
- [Dedupe keeping the latest record per key with a window](sp-0010-dedupe-latest-record-per-key-window.md)

---

**Darunz** · Darun N · Chennai
