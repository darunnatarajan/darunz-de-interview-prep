---
id: sc-0001
title: A Spark job is stuck on its last few tasks
topic: scenarios/spark-performance
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, big-data-engineer, lakehouse-platform-engineer, azure-data-engineer, aws-data-engineer]
rounds: [scenario, pyspark, managerial]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# A Spark job is stuck on its last few tasks

## Question

A daily Spark job that joins `orders` to `customers` used to finish in 20 minutes. Now it runs for 2 hours, and the Spark UI shows 198 of 200 tasks done quickly while the last 2 tasks keep running. What is happening and how do you fix it?

## 30-second answer

That pattern is data skew: a few join keys have far more rows than the rest, so the tasks that get those keys do most of the work. I confirm it in the Spark UI by comparing the max and median task duration and shuffle read size for that stage. Then I fix it in order of effort: make sure Adaptive Query Execution's skew join handling is on, broadcast the smaller table if it fits, handle NULL or dummy keys separately, and as a last resort salt the hot keys.

## Full answer

**1. Confirm it is skew.** In the Spark UI, open the slow stage and look at the task summary. If the max shuffle read size and duration are many times the median, it is skew. Then find the hot keys:

```python
(orders.groupBy("customer_id")
       .count()
       .orderBy("count", ascending=False)
       .show(10))
```

Very often the top "key" is `NULL`, `0`, `-1` or `UNKNOWN`, from guest checkouts or bad source data.

**2. Let AQE split skewed partitions.** On Spark 3.2 and later, and on Databricks, Adaptive Query Execution is on by default and splits skewed partitions in sort-merge joins. Check it has not been turned off:

```python
spark.conf.get("spark.sql.adaptive.enabled")           # should be true
spark.conf.get("spark.sql.adaptive.skewJoin.enabled")  # should be true
```

**3. Broadcast the small side.** If `customers` is small enough to fit in executor memory, a broadcast join removes the shuffle entirely, so there is no skewed partition:

```python
from pyspark.sql.functions import broadcast
result = orders.join(broadcast(customers), "customer_id")
```

**4. Handle junk keys separately.** NULL keys never match in an inner join, so filter them out before the join, or process them in their own branch and `unionByName` the result back.

**5. Salt the hot keys.** Spread each hot key across N sub-keys on the big side, and copy the small side N times:

```python
from pyspark.sql import functions as F

N = 16
orders_salted = orders.withColumn("salt", (F.rand() * N).cast("int"))
customers_salted = customers.crossJoin(
    spark.range(N).withColumnRenamed("id", "salt")
)
result = orders_salted.join(customers_salted, ["customer_id", "salt"]).drop("salt")
```

Salting costs extra data on the small side, so salt only the hot keys when the small side is large.

**6. Prevent it next time.** Add a data quality check on the share of NULL or default keys, and alert when one key passes a threshold.

## Follow-ups they ask

- **Why did it get slow suddenly?** A source change, such as a new default customer id for guest orders, or one big customer onboarding.
- **What is the broadcast size limit?** `spark.sql.autoBroadcastJoinThreshold` (10 MB by default in open source Spark); you can raise it or use the `broadcast` hint, within executor memory.
- **Skew in a groupBy instead of a join?** Aggregate in two steps: first by key plus salt, then by key.
- **How would you explain this to a manager?** One customer id holds most of the rows, so one worker does most of the job; we spread that work out.

## Common mistakes

- Adding more executors or more shuffle partitions. The hot key still lands in one task.
- Salting before checking AQE and broadcast, which are simpler.
- Forgetting to drop the salt column after the join.

## Related questions

- [Difference between repartition and coalesce in Spark](../spark-pyspark/sp-0001-repartition-vs-coalesce.md)

---

**Darunz** · Darun N · Chennai
