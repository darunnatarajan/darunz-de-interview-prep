---
id: sp-0002
title: Spark architecture - driver, executors, cluster manager, jobs, stages and tasks
topic: spark-pyspark/architecture
level: [1-3y, 3-5y]
difficulty: easy
roles: [data-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, pyspark]
platforms: [spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Spark architecture - driver, executors, cluster manager, jobs, stages and tasks

## Question

Explain the architecture of a Spark application. What do the driver, executors and cluster manager do? How does Spark break your code into jobs, stages and tasks?

## 30-second answer

A Spark application has one driver and many executors. The driver runs my code, builds the plan, and schedules work. Executors are processes on worker nodes that run the tasks and hold cached data and shuffle files. The cluster manager, such as YARN, Kubernetes or Spark standalone, gives the application the machines for those executors. Every action starts a job. Spark splits a job into stages at shuffle boundaries, and each stage runs one task per partition.

## Full answer

**The three parts**

| Part | What it does |
|---|---|
| Driver | Runs the `main` program and the `SparkSession`. Turns DataFrame code into a logical plan, optimizes it, builds the physical plan, splits it into stages and sends tasks to executors. Collects results of actions like `collect()`. |
| Executors | JVM processes on worker nodes. Each has a number of cores (task slots) and some memory. They run tasks, keep cached partitions, and write and serve shuffle files. |
| Cluster manager | Allocates resources. Spark supports standalone, YARN and Kubernetes. On Databricks the platform manages this for you; you see a driver node and worker nodes. |

**How code becomes work**

- **Job**: one job per action (`count`, `show`, `write`, `collect`). Spark can also run small extra jobs, for example to list files or infer a schema.
- **Stage**: a group of steps that can run without moving data between executors. A shuffle (from `groupBy`, `join`, `distinct`, `orderBy`, `repartition`) ends one stage and starts the next.
- **Task**: the smallest unit of work. One task processes one partition in one stage. A stage with 8 partitions has 8 tasks.

**Example**

```python
from pyspark.sql import functions as F

orders = spark.read.parquet("/data/orders")          # say this gives 8 input partitions

city_totals = (orders
               .filter(F.col("status") == "DELIVERED")
               .groupBy("city")
               .agg(F.sum("amount_inr").alias("total_inr")))

city_totals.write.mode("overwrite").parquet("/data/city_totals")   # the action
```

What happens:

1. The `write` is the action, so Spark starts a job.
2. **Stage 1**: read, filter and partial sum per city. 8 tasks, one per input partition. Each task writes shuffle files grouped by city.
3. Shuffle: rows for the same city move to the same partition.
4. **Stage 2**: final sum per city and write. By default 200 tasks (`spark.sql.shuffle.partitions`), or fewer if Adaptive Query Execution merges small partitions.

If the cluster has 5 executors with 4 cores each, 20 tasks can run at the same time. The rest wait for a free slot.

**Deploy modes.** In client mode the driver runs where you submit the job (for example an edge node or your laptop). In cluster mode the driver runs inside the cluster. Production jobs usually use cluster mode so the job does not die when the submitting machine disconnects.

## Follow-ups they ask

- **What happens if an executor dies?** The driver reschedules its tasks on other executors. Lost cached data or shuffle files are recomputed from the lineage. A task is retried up to `spark.task.maxFailures` times (default 4) before the job fails.
- **What happens if the driver dies?** The whole application fails, because the driver holds the plan and the scheduling state.
- **Where do you see jobs, stages and tasks?** In the Spark UI: the Jobs tab, the Stages tab, and the task table inside each stage. On Databricks it is under the cluster's Spark UI.
- **How many tasks run in parallel?** Total executor cores, for example 5 executors x 4 cores = 20 tasks at a time.
- **What is a DAG here?** The graph of stages and their dependencies that the driver's scheduler builds for a job.

## Common mistakes

- Saying a stage is created for every transformation. Narrow transformations like `filter` and `withColumn` stay in the same stage.
- Mixing up executors and worker nodes. A worker node can host one or more executors.
- Thinking `collect()` runs on the executors only. The executors compute it, but all the data comes back to the driver, which can run out of memory.

## Related questions

- [Transformations vs actions and lazy evaluation](sp-0003-transformations-vs-actions-lazy-evaluation.md)
- [Narrow vs wide transformations and what a shuffle is](sp-0004-narrow-vs-wide-transformations-shuffle.md)
- [Executor memory and OOM errors](sp-0012-executor-memory-and-oom-errors.md)

---

**Darunz** · Darun N · Chennai
