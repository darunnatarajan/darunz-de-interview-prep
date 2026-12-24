---
id: ops-0003
title: Unit testing PySpark and SQL transformations with pytest
topic: devops-dataops/unit-testing
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [coding, pyspark, screening]
platforms: [python, spark, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Unit testing PySpark and SQL transformations with pytest

## Question

How do you unit test a data transformation? Show me a test for a SQL or PySpark transform, and tell me what you test and what you do not.

## 30-second answer

I keep the transformation in a function that takes a DataFrame or a connection and returns a result, with no reading from or writing to real tables inside it. Then a test builds a few rows of input by hand, calls the function, and compares the output with the exact rows I expect. I write one test per rule and per edge case: NULLs, duplicates, empty input, failed records being excluded. I use pytest, with a fixture that creates a local SparkSession or an in-memory database once. Unit tests prove the logic. Real data problems are caught separately by data quality checks in the pipeline.

## Full answer

**Make the code testable first.** A notebook that reads a table, transforms it and writes it in one cell cannot be unit tested. Split it:

```python
# reading and writing stay at the edges
raw = spark.read.table("bronze.payments")
result = daily_sales(raw)                       # pure logic, easy to test
result.write.mode("overwrite").saveAsTable("gold.daily_sales")
```

**What to test.**

- Each business rule: only successful payments count, refunds are negative.
- Edge cases: NULLs, empty strings, duplicates, an empty input, a single row.
- Data types and column names of the output, because downstream code depends on them.
- Things that broke before. Every bug fix gets a test.

**What not to unit test.** The engine itself (that `SUM` adds numbers), and the real data. Volume, freshness and source quirks belong in data quality checks and monitoring.

**A runnable example with pytest and SQLite.** The same structure works for Spark. `transforms.py`:

```python
import sqlite3

DAILY_SALES_SQL = """
SELECT txn_date, city, SUM(amount_inr) AS total_inr, COUNT(*) AS txn_count
FROM payments
WHERE status = 'SUCCESS'
GROUP BY txn_date, city
ORDER BY txn_date, city
"""

def clean_city(name):
    """Trim spaces and fix case: '  chennai ' -> 'Chennai'. None stays None."""
    if name is None:
        return None
    name = name.strip()
    return name.title() if name else None

def daily_sales(con: sqlite3.Connection):
    return con.execute(DAILY_SALES_SQL).fetchall()
```

`test_transforms.py`:

```python
import sqlite3
import pytest
from transforms import clean_city, daily_sales

@pytest.mark.parametrize("raw, expected", [
    ("  chennai ", "Chennai"),
    ("BENGALURU", "Bengaluru"),
    ("   ", None),
    (None, None),
])
def test_clean_city(raw, expected):
    assert clean_city(raw) == expected

@pytest.fixture
def con():
    con = sqlite3.connect(":memory:")
    con.execute("CREATE TABLE payments (txn_id TEXT, txn_date TEXT, city TEXT, amount_inr INTEGER, status TEXT)")
    con.executemany("INSERT INTO payments VALUES (?,?,?,?,?)", [
        ("U1", "2026-12-23", "Chennai",   500, "SUCCESS"),
        ("U2", "2026-12-23", "Chennai",   300, "SUCCESS"),
        ("U3", "2026-12-23", "Chennai",   900, "FAILED"),
        ("U4", "2026-12-23", "Bengaluru", 700, "SUCCESS"),
    ])
    yield con
    con.close()

def test_daily_sales_ignores_failed_payments(con):
    assert daily_sales(con) == [
        ("2026-12-23", "Bengaluru", 700, 1),
        ("2026-12-23", "Chennai", 800, 2),
    ]

def test_daily_sales_empty_input(con):
    con.execute("DELETE FROM payments")
    assert daily_sales(con) == []
```

Output of `python3 -m pytest -v test_transforms.py`:

```text
collected 6 items

test_transforms.py::test_clean_city[  chennai -Chennai] PASSED           [ 16%]
test_transforms.py::test_clean_city[BENGALURU-Bengaluru] PASSED          [ 33%]
test_transforms.py::test_clean_city[   -None] PASSED                     [ 50%]
test_transforms.py::test_clean_city[None-None] PASSED                    [ 66%]
test_transforms.py::test_daily_sales_ignores_failed_payments PASSED      [ 83%]
test_transforms.py::test_daily_sales_empty_input PASSED                  [100%]

============================== 6 passed in 0.03s ===============================
```

To see the test do its job, remove the `WHERE status = 'SUCCESS'` line and run it again:

```text
E         At index 1 diff: ('2026-12-23', 'Chennai', 1700, 3) != ('2026-12-23', 'Chennai', 800, 2)
...
FAILED test_transforms.py::test_daily_sales_ignores_failed_payments - Asserti...
1 failed, 5 passed in 0.01s
```

The failed 900 INR payment is now counted, and the test points straight at it.

**The same pattern in PySpark** (needs `pyspark` and Java installed; not run here). A session-scoped fixture starts one local Spark for all tests, because starting Spark is slow:

```python
import pytest
from pyspark.sql import SparkSession, functions as F

def daily_sales(df):
    return (df.filter(F.col("status") == "SUCCESS")
              .groupBy("txn_date", "city")
              .agg(F.sum("amount_inr").alias("total_inr"),
                   F.count("*").alias("txn_count")))

@pytest.fixture(scope="session")
def spark():
    spark = (SparkSession.builder.master("local[1]")
             .config("spark.sql.shuffle.partitions", "1")
             .getOrCreate())
    yield spark
    spark.stop()

def test_daily_sales_ignores_failed(spark):
    src = spark.createDataFrame(
        [("2026-12-23", "Chennai", 500, "SUCCESS"),
         ("2026-12-23", "Chennai", 900, "FAILED")],
        "txn_date string, city string, amount_inr int, status string")
    out = daily_sales(src)
    assert out.columns == ["txn_date", "city", "total_inr", "txn_count"]
    assert sorted(tuple(r) for r in out.collect()) == [("2026-12-23", "Chennai", 500, 1)]
```

Setting shuffle partitions to 1 makes small tests much faster. Sorting before comparing matters, because Spark does not guarantee row order. From Spark 3.5 there is also `assertDataFrameEqual` in `pyspark.testing`, which ignores row order by default and compares the schema too, so build the expected DataFrame with the same types as the real output.

**If pytest is not available,** the standard library's `unittest` works the same way: a `TestCase` class, `setUp` instead of a fixture, and `self.assertEqual`.

## Follow-ups they ask

- **Unit test vs integration test vs data quality check?** A unit test checks logic on hand-made rows in seconds. An integration test runs the real job end to end on a sample in a dev environment. A data quality check runs on real data every load.
- **How do you test SQL that lives in dbt?** dbt data tests (unique, not_null, relationships, custom SQL) check the built tables. dbt also has unit tests that run a model on mocked input rows and compare with expected rows.
- **Why not compare `collect()` results directly in Spark?** You can, but row order is not guaranteed, and types like decimals and timestamps make plain comparison flaky. A helper that sorts and compares schema too is safer.
- **How do you test code that reads from S3 or ADLS?** You do not, in a unit test. Pass the DataFrame in. Test the reading part in integration tests.
- **How many rows should test data have?** As few as prove the rule, usually 2 to 10. Every row should exist for a reason you can name.

## Common mistakes

- Logic buried in notebooks that also read and write tables, so nothing can be tested alone.
- Tests that only check the row count, which passes even when the numbers are wrong.
- A new SparkSession in every test, which makes the suite take minutes.
- Copying production data into the repo as test fixtures, which leaks PII and makes tests hard to understand.

## Related questions

- [CI/CD for a data pipeline, from pull request to production](ops-0002-ci-cd-for-data-pipelines.md)
- [Git branching for data teams and code review for SQL and notebooks](ops-0001-git-branching-and-code-review-for-data.md)
- [Transformations vs actions and lazy evaluation](../spark-pyspark/sp-0003-transformations-vs-actions-lazy-evaluation.md)
- [Where to put data quality checks in a pipeline](../data-quality-governance/dq-0002-where-to-put-quality-checks-and-on-failure.md)

---

**Darunz** · Darun N · Chennai
