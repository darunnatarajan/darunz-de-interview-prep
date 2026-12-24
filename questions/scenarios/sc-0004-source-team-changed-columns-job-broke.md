---
id: sc-0004
title: A source team added and renamed columns and your job broke
topic: scenarios/schema-drift
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, lakehouse-platform-engineer, azure-data-engineer, aws-data-engineer]
rounds: [scenario, pyspark]
platforms: [spark, databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# A source team added and renamed columns and your job broke

## Question

The source team that sends you a daily orders file added a new column `coupon_code`, renamed `customer_id` to `cust_id`, and changed `amount` from a number to a string. Nobody told you. Today the job failed. What do you do now, and how do you stop this from happening again?

## 30-second answer

First I find exactly what changed by comparing today's schema with the expected one. A new column is usually safe to add. A rename and a type change are breaking, because downstream joins and sums depend on them. To unblock today, I map the new names back to the old ones and cast the types in the bronze to silver step, then rerun. For the long term, I agree a data contract with the source team, land raw data with schema evolution plus a rescue column, and fail fast with a clear message when a breaking change arrives.

## Full answer

**First 5 minutes**

1. Read the error. It is usually "column not found", "cannot resolve", a cast error, or a schema mismatch on write.
2. Check what depends on this table. If a dashboard needs it this morning, tell its owner the load is delayed.
3. Ping the source team. Ask if the change is intentional and permanent, and whether old files will be resent.

**Find the cause**

Compare the expected schema with what arrived. In PySpark, you can turn `df.dtypes` into a dict and diff it. The same idea in plain Python (tested):

```python
expected = {"order_id": "bigint", "customer_id": "bigint", "amount": "double", "city": "string"}
incoming = {"order_id": "bigint", "cust_id": "bigint", "amount": "string",
            "city": "string", "coupon_code": "string"}

def schema_diff(expected, incoming):
    added   = sorted(set(incoming) - set(expected))
    removed = sorted(set(expected) - set(incoming))
    changed = sorted(c for c in set(expected) & set(incoming)
                     if expected[c] != incoming[c])
    return {"added": added, "removed": removed, "type_changed": changed}

print(schema_diff(expected, incoming))
```

Output:

```
{'added': ['coupon_code', 'cust_id'], 'removed': ['customer_id'], 'type_changed': ['amount']}
```

Note that a rename shows up as one column removed and one added. A tool cannot know it is a rename. You need the source team to confirm it.

**The fix for today**

Map the new shape back to your contract in the step that reads the raw data:

```python
from pyspark.sql import functions as F

raw = spark.read.option("header", True).csv(path)

if "cust_id" in raw.columns and "customer_id" not in raw.columns:
    raw = raw.withColumnRenamed("cust_id", "customer_id")

clean = (raw
    .withColumn("amount", F.regexp_replace("amount", "[^0-9.]", "").cast("decimal(12,2)"))
)
```

Check how many `amount` values became NULL after the cast. If many did, the string has a format you did not expect (for example `"1,299.00"` or `"Rs 499"`), and you should look at samples before loading.

For the new `coupon_code` column, add it to the Delta table on purpose:

```python
(clean.write.format("delta")
      .mode("append")
      .option("mergeSchema", "true")
      .saveAsTable("silver.orders"))
```

**A better long-term design**

- **Bronze keeps everything.** With Auto Loader, `cloudFiles.schemaEvolutionMode` set to `addNewColumns` (the default) stops the stream once on a new column, updates the schema, and continues on restart. Set it to `rescue` if you do not want the schema to change, and unexpected fields go to the `_rescued_data` column so nothing is lost.
- **Silver has a contract.** Silver selects and renames columns explicitly, with fixed types. New columns in bronze do not break silver. Breaking changes fail with a clear message, such as "column customer_id missing, found cust_id".
- **Renames in Delta.** If you choose to rename in your own table too, Delta needs column mapping to rename without rewriting data: set `'delta.columnMapping.mode' = 'name'` on the table, then `ALTER TABLE ... RENAME COLUMN`. Check that every reader supports it first.

**Talk to stakeholders**

- Tell the dashboard owner about the delay and the ETA.
- Send the source team a calm, specific note: what changed, what broke, and a request to share changes in advance. Do not make it a blame mail.
- Tell analysts about the new `coupon_code` column, since they may want it.

**Prevent it next time**

- A written data contract per feed: column names, types, nullability, and a notice period for breaking changes (for example 2 weeks).
- A schema check task at the start of the pipeline that compares the incoming schema with the contract and alerts with the exact diff.
- Ask the source team to version breaking changes (for example `orders_v2`) and send both for a while.
- Add the contract check to the source team's CI if you can, so they see the break before they ship.

## Follow-ups they ask

- **Which changes are safe and which are breaking?** Adding a nullable column is usually safe. Removing, renaming, changing type or meaning, and changing the grain are breaking.
- **Why not just turn on mergeSchema everywhere?** Then junk columns and typos flow into silver and gold quietly. Allow evolution in bronze and control it in silver.
- **What if the type change is int to bigint?** Widening is usually safe. Delta also has type widening on newer versions, but check your runtime and readers.
- **What about JSON from an API?** Same idea. Land the raw JSON as is, then parse with an explicit schema and keep unknown fields in a rescue column.
- **How do you handle old files with the old schema?** Read both with a union by name (`unionByName(..., allowMissingColumns=True)`) and map old and new names to one contract.

## Common mistakes

- Using `inferSchema` in production, so the schema changes whenever the data does.
- Turning on schema evolution in every layer, so gold breaks for report users.
- Treating a rename as a new column, so history is split across two columns.
- Casting a string to a number without checking how many values became NULL.

## Related questions

- [Handling corrupt or bad records when reading files in Spark](../spark-pyspark/sp-0011-handling-corrupt-records.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)
- [The 3 AM pipeline failed and the 9 AM CXO dashboard is blank](sc-0002-pipeline-failed-at-3am-dashboard-blank.md)

---

**Darunz** · Darun N · Chennai
