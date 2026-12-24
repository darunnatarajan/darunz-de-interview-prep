---
id: sp-0015
title: Arrays and structs in PySpark - explode, explode_outer, posexplode and flattening nested JSON
topic: spark-pyspark/complex-types
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [pyspark, coding, online-assessment]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Arrays and structs in PySpark - explode, explode_outer, posexplode and flattening nested JSON

## Question

You receive order events as nested JSON. Each order has a `customer` struct with a nested `address` struct, an `items` array of structs, and a `tags` array of strings. Write PySpark code to turn it into a flat table with one row per order item. What is the difference between `explode`, `explode_outer` and `posexplode`, and what happens to orders that have no items?

## 30-second answer

Struct fields are read with dot notation, like `col("customer.address.city")`, and aliased to flat names. Arrays need a row per element, so I use `explode`. Plain `explode` drops rows where the array is empty or NULL, so orders with no items disappear. `explode_outer` keeps them with NULLs, which is usually what you want for a fact table so you do not lose orders. `posexplode` also returns the position of each element, which is useful when order matters, like line numbers. After exploding an array of structs, I select `item.*` or individual fields to flatten the struct.

## Full answer

**Sample data.** This builds the nested shape directly so the example is self-contained. In real work it would come from `spark.read.json(path)`.

```python
from pyspark.sql import functions as F

schema = """
    order_id INT,
    customer STRUCT<name: STRING, address: STRUCT<city: STRING, pin: STRING>>,
    items    ARRAY<STRUCT<sku: STRING, qty: INT, price: DOUBLE>>,
    tags     ARRAY<STRING>
"""

data = [
    (1, ("Priya", ("Chennai", "600097")), [("A1", 2, 250.0), ("B7", 1, 900.0)], ["upi", "festive"]),
    (2, ("Arun",  ("Pune",    "411001")), [],                                   ["cod"]),
    (3, ("Kavya", ("Kochi",   "682001")), None,                                 []),
]

orders = spark.createDataFrame(data, schema)
```

Order 1 has two items. Order 2 has an empty items array. Order 3 has a NULL items array and an empty tags array.

The code in this answer was not run here. The outputs are worked out by hand from the three sample rows.

**explode vs explode_outer**

```python
orders.select("order_id", F.explode("items").alias("item")).show()
```

```
+--------+--------------+
|order_id|          item|
+--------+--------------+
|       1|{A1, 2, 250.0}|
|       1|{B7, 1, 900.0}|
+--------+--------------+
```

Orders 2 and 3 are gone. That is how `explode` works: an empty or NULL array produces zero rows.

```python
orders.select("order_id", F.explode_outer("items").alias("item")).show()
```

```
+--------+--------------+
|order_id|          item|
+--------+--------------+
|       1|{A1, 2, 250.0}|
|       1|{B7, 1, 900.0}|
|       2|          null|
|       3|          null|
+--------+--------------+
```

**posexplode: keep the position**

```python
orders.select("order_id", F.posexplode("tags").alias("pos", "tag")).show()
```

```
+--------+---+-------+
|order_id|pos|    tag|
+--------+---+-------+
|       1|  0|    upi|
|       1|  1|festive|
|       2|  0|    cod|
+--------+---+-------+
```

Positions start at 0. Order 3 has an empty tags array, so it drops out. `posexplode_outer` would keep it with NULL `pos` and `tag`.

**The full flatten: one row per order item**

```python
order_items = (
    orders
    .select(
        "order_id",
        F.col("customer.name").alias("customer_name"),
        F.col("customer.address.city").alias("city"),
        F.explode_outer("items").alias("item"),
    )
    .select(
        "order_id", "customer_name", "city",
        F.col("item.sku").alias("sku"),
        F.col("item.qty").alias("qty"),
        F.col("item.price").alias("price"),
        (F.col("item.qty") * F.col("item.price")).alias("line_total"),
    )
)

order_items.orderBy("order_id", "sku").show()
```

```
+--------+-------------+-------+----+----+-----+----------+
|order_id|customer_name|   city| sku| qty|price|line_total|
+--------+-------------+-------+----+----+-----+----------+
|       1|        Priya|Chennai|  A1|   2|250.0|     500.0|
|       1|        Priya|Chennai|  B7|   1|900.0|     900.0|
|       2|         Arun|   Pune|null|null| null|      null|
|       3|        Kavya|  Kochi|null|null| null|      null|
+--------+-------------+-------+----+----+-----+----------+
```

`select("item.*")` also works and expands every field of the struct at once. In SQL, `inline_outer(items)` explodes an array of structs straight into columns: `orders.selectExpr("order_id", "inline_outer(items)")`.

**Only one generator per select.** You cannot put `explode("items")` and `explode("tags")` in the same `select`. Explode them in separate steps, and be aware that exploding two arrays one after the other gives every combination: 2 items x 2 tags = 4 rows for order 1. If items and tags are unrelated, keep them in separate tables.

**Work on arrays without exploding.** Spark 3.1 and later has higher-order functions in Python. They keep one row per order and avoid a big row explosion:

```python
orders.select(
    "order_id",
    F.size("items").alias("item_count"),
    F.aggregate("items", F.lit(0.0), lambda acc, x: acc + x.qty * x.price).alias("order_total"),
).orderBy("order_id").show()
```

```
+--------+----------+-----------+
|order_id|item_count|order_total|
+--------+----------+-----------+
|       1|         2|     1400.0|
|       2|         0|        0.0|
|       3|        -1|       null|
+--------+----------+-----------+
```

Two things to notice. `size` of a NULL array is -1 by default in Spark 3.x (it is NULL when ANSI mode is on). And `aggregate` on a NULL array returns NULL, so wrap it in `coalesce(..., lit(0.0))` if you want 0. Other useful ones are `transform`, `filter`, `exists` and `array_contains`.

**A generic flatten for nested structs.** When the JSON has dozens of nested fields, walk the schema instead of typing every column:

```python
from pyspark.sql.types import StructType

def flatten_structs(df):
    cols = []

    def walk(struct, prefix):
        for field in struct.fields:
            path = f"{prefix}.{field.name}" if prefix else field.name
            if isinstance(field.dataType, StructType):
                walk(field.dataType, path)
            else:
                cols.append(F.col(path).alias(path.replace(".", "_")))

    walk(df.schema, "")
    return df.select(cols)

flatten_structs(orders.select("order_id", "customer")).orderBy("order_id").show()
```

```
+--------+-------------+---------------------+--------------------+
|order_id|customer_name|customer_address_city|customer_address_pin|
+--------+-------------+---------------------+--------------------+
|       1|        Priya|              Chennai|              600097|
|       2|         Arun|                 Pune|              411001|
|       3|        Kavya|                Kochi|              682001|
+--------+-------------+---------------------+--------------------+
```

This flattens structs only. Arrays are left alone on purpose, because whether to explode an array is a modelling decision: it changes the grain of the table.

## Follow-ups they ask

- **Why is the row count higher after the flatten?** Exploding changes the grain from one row per order to one row per item. Any sum of an order-level column, like a delivery fee, is now repeated per item and gets double counted. Keep order-level measures in an orders table.
- **How do you go back from rows to an array?** `groupBy("order_id").agg(F.collect_list(F.struct("sku", "qty", "price")).alias("items"))`. `collect_list` does not guarantee order, so use `array_sort` or carry the position from `posexplode` if order matters.
- **A field name has a dot or a space in it. How do you select it?** Wrap it in backticks, like ``F.col("`customer.id`")``, or Spark reads the dot as a struct path.
- **Is explode expensive?** It is a narrow transformation, so no shuffle, but it can multiply rows a lot. An order with 5,000 items becomes 5,000 rows, which can cause memory pressure and skew in the next join. Filter or aggregate with higher-order functions first when you can.
- **What is a map type and how do you explode it?** A `MAP<STRING, STRING>` holds key and value pairs. `explode` on a map returns two columns, `key` and `value`.

## Common mistakes

- Using `explode` and silently losing orders with no items.
- Exploding two arrays in a row and creating a cross product.
- Summing order-level amounts after exploding items.
- Letting Spark infer the schema of deeply nested JSON on every run, so a field that is NULL in one batch changes type. Give an explicit schema.
- Flattening everything into one wide table, including arrays that should be their own child table.

## Related questions

- [Flatten a nested JSON into flat columns](../python/py-0004-flatten-nested-json.md)
- [Schema inference vs explicit schemas, and schema evolution with mergeSchema](sp-0016-schema-inference-vs-explicit-schema-evolution.md)
- [Why Python UDFs are slow in PySpark and what to use instead](sp-0009-python-udfs-slow-alternatives.md)
- [What is the grain of a fact table, and why declare it first?](../data-modeling/dm-0004-declaring-the-grain-of-a-fact-table.md)

---

**Darunz** · Darun N · Chennai
