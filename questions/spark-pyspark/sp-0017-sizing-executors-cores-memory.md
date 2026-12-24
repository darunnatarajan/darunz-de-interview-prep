---
id: sp-0017
title: "Sizing a Spark job: executors, cores and memory, with worked math"
topic: spark-pyspark/cluster-sizing
level: [3-5y, 5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, big-data-engineer, aws-data-engineer, azure-data-engineer, lakehouse-platform-engineer]
rounds: [scenario, system-design, managerial]
platforms: [spark, aws-emr, databricks, aws-glue]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Sizing a Spark job: executors, cores and memory, with worked math

## Question

You have a YARN cluster of 10 worker nodes, each with 16 cores and 64 GB of RAM. A daily job reads 500 GB of Parquet and does a large join and aggregation. How many executors would you run, with how many cores and how much memory each? How many partitions? Show the math. And if the job must scan its input in about 10 minutes, how many nodes do you need?

## 30-second answer

I start with about 5 cores per executor, and leave 1 core and 1 GB on each node for the OS and Hadoop daemons. That gives 15 usable cores, so 3 executors per node, 30 in total, minus 1 for the YARN application master: 29 executors. Each gets 63 / 3 = 21 GB, split into about 19 GB heap and 2 GB overhead. That is 145 task slots. 500 GB in 128 MB splits is 4,000 read tasks, so about 28 waves. For shuffles I aim for 100 to 200 MB per partition, so about 1,500 to 1,600 shuffle partitions here. Then I run it, look at the Spark UI for spill, skew and idle cores, and adjust.

## Full answer

**The rules of thumb, and why**

| Rule | Reason |
|---|---|
| About 5 cores per executor | Enough parallel tasks to use the JVM well. Much more than that, and very large heaps get long GC pauses and storage I/O per executor becomes a bottleneck |
| Leave 1 core and about 1 GB per node | The OS, NodeManager and DataNode need room |
| Leave 1 executor's worth for the application master | In YARN cluster mode the driver runs in the AM container |
| Overhead about 10% of executor memory, minimum 384 MB | Off-heap needs: JVM internals, network buffers, Python workers in PySpark |
| 100 to 200 MB per shuffle partition | Large enough to keep task overhead small, small enough to avoid spill |

These are starting points, not laws. The real answer comes from the Spark UI after a run.

**Step 1: executors from the hardware**

- Usable per node: 16 - 1 = 15 cores, 64 - 1 = 63 GB.
- Executors per node: 15 / 5 = 3.
- Total: 10 x 3 = 30, minus 1 for the AM = **29 executors**.
- Memory per executor: 63 / 3 = 21 GB. Heap is 21 / 1.10, about 19 GB, and the rest, about 2 GB, is overhead. 19 + 2 = 21 GB fits the container.
- Task slots: 29 x 5 = **145** tasks running at once.

```bash
spark-submit \
  --num-executors 29 \
  --executor-cores 5 \
  --executor-memory 19g \
  --conf spark.executor.memoryOverhead=2g \
  --conf spark.sql.shuffle.partitions=1600 \
  daily_sales_job.py
```

**Step 2: partitions from the data**

- Read tasks: 500 GB x 1024 / 128 MB (the default `spark.sql.files.maxPartitionBytes`) = **4,000 tasks**.
- Waves: 4,000 / 145 = 27.6, so **28 waves**. If a read task takes about 30 seconds, the scan takes about 28 x 30 s = **14 minutes**.
- Shuffle: if the join and aggregation write about 300 GB of shuffle data (read it from the Stages tab after the first run), then 300 x 1024 / 200 MB = **1,536 partitions**. Rounding up to whole waves gives 11 x 145 = 1,595. I would set 1,600 and keep AQE on, so it can merge small partitions after the shuffle.

Note that 128 MB is measured on the compressed files. In memory, a Parquet split can be several times bigger after decompression, which is why per-task memory matters.

**Step 3: memory per task**

- Unified memory (execution plus storage) = (heap - 300 MB) x 0.6 = (19 x 1024 - 300) x 0.6, about **11.2 GB** per executor.
- 5 tasks share it, so each task has roughly **2.2 GB** for sorts, hash tables and shuffle buffers, a bit more when nothing is cached because execution can borrow from storage.
- A 200 MB shuffle partition fits comfortably. If the UI shows a lot of spill, either raise the number of partitions or give each task more memory by using 4 cores per executor instead of 5.

**Step 4: the reverse question, sizing for a deadline**

The scan must finish in about 10 minutes, and each read task takes about 60 seconds on this data.

- 10 minutes / 60 s = 10 waves allowed.
- Slots needed: 4,000 / 10 = **400**.
- Executors: 400 / 5 = **80**.
- Nodes: (80 + 1 for the AM) / 3 per node = 27, so **27 nodes** of the same size.

**Checking the math.** This Python snippet does the same arithmetic. It was run here and its output is pasted below.

```python
import math

# Cluster: 10 worker nodes, each 16 cores and 64 GB RAM
nodes, cores_per_node, ram_gb = 10, 16, 64

usable_cores = cores_per_node - 1          # 1 core for OS and daemons
usable_ram = ram_gb - 1                    # 1 GB for OS and daemons
cores_per_executor = 5

executors_per_node = usable_cores // cores_per_executor
total_executors = nodes * executors_per_node - 1    # 1 slot for the YARN application master
ram_per_executor = usable_ram / executors_per_node
heap_gb = math.floor(ram_per_executor / 1.10)       # leave about 10% for overhead
overhead_gb = math.ceil(ram_per_executor - heap_gb)
slots = total_executors * cores_per_executor

print("executors per node :", executors_per_node)
print("total executors    :", total_executors)
print("RAM per executor   :", ram_per_executor, "GB")
print("heap / overhead    :", heap_gb, "GB /", overhead_gb, "GB")
print("parallel task slots:", slots)

# Input: 500 GB of Parquet, read in 128 MB splits
input_tasks = math.ceil(500 * 1024 / 128)
waves = math.ceil(input_tasks / slots)
print("read tasks         :", input_tasks)
print("waves              :", waves)
print("scan time at 30 s per task:", waves * 30 / 60, "minutes")

# Shuffle: about 300 GB written, aim for about 200 MB per shuffle partition
shuffle_parts = 300 * 1024 / 200
print("shuffle partitions :", shuffle_parts, "-> rounded up to whole waves:",
      math.ceil(shuffle_parts / slots) * slots)

# Memory each running task can use for joins, sorts and aggregations
unified_gb = (heap_gb * 1024 - 300) * 0.6 / 1024
print("unified memory     :", round(unified_gb, 1), "GB, per task:", round(unified_gb / cores_per_executor, 1), "GB")

# Reverse: the scan must finish in 10 minutes and a task takes about 60 s
target_waves = 10 * 60 // 60
slots_needed = math.ceil(input_tasks / target_waves)
executors_needed = math.ceil(slots_needed / cores_per_executor)
nodes_needed = math.ceil((executors_needed + 1) / executors_per_node)
print("slots needed       :", slots_needed)
print("executors needed   :", executors_needed)
print("nodes needed       :", nodes_needed)
```

Output:

```
executors per node : 3
total executors    : 29
RAM per executor   : 21.0 GB
heap / overhead    : 19 GB / 2 GB
parallel task slots: 145
read tasks         : 4000
waves              : 28
scan time at 30 s per task: 14.0 minutes
shuffle partitions : 1536.0 -> rounded up to whole waves: 1595
unified memory     : 11.2 GB, per task: 2.2 GB
slots needed       : 400
executors needed   : 80
nodes needed       : 27
```

**Tiny, fat and balanced executors on the same nodes**

| Layout | Per node | Problem |
|---|---|---|
| Tiny: 1 core each | 15 executors of about 4 GB | No sharing of broadcast data or cached blocks inside an executor, every broadcast is copied 15 times, and 4 GB may not hold one big partition |
| Fat: 1 executor with all 15 cores | 1 executor of 63 GB | Long GC pauses on a huge heap, and storage I/O per executor can become the bottleneck |
| Balanced: 5 cores each | 3 executors of 21 GB | A good starting point |

**On managed platforms**

- **Databricks:** you choose the worker instance type and the number of workers, or an autoscaling range. Each worker usually runs one executor that uses all its cores, so the main choices are the instance type (memory per core) and the worker count. The partition math in Step 2 is the same.
- **AWS Glue:** you choose a worker type and count. A G.1X worker has 4 vCPUs and 16 GB, and a G.2X has 8 vCPUs and 32 GB. Divide the task count by the total cores in the same way.
- **Amazon EMR:** the YARN math above applies directly. EMR can also set executor sizes for you with `maximizeResourceAllocation`.
- **Dynamic allocation:** with `spark.dynamicAllocation.enabled`, Spark adds and removes executors with the load, so you set a minimum and a maximum instead of a fixed number.

## Follow-ups they ask

- **Why not use all 16 cores in one executor per node?** A 60 GB heap has long garbage collection pauses, and one JVM doing all the reads and writes for a node can be slower than three. You also lose resilience: one lost executor loses the whole node's work.
- **The job is PySpark with pandas UDFs. What changes?** Python workers live outside the JVM heap, in the overhead. Raise `spark.executor.memoryOverhead` (for example to 4 GB here, with a smaller heap), or set `spark.executor.pyspark.memory`.
- **How do you know your guess for task time and shuffle size?** You do not, at first. Run on one day of data, read the Stages tab (median task time, shuffle write, spill), then scale. Sizing is a loop, not a one-time calculation.
- **The math says 29 executors, but the job is still slow. What next?** Look for skew (one task much longer than the median), spill to disk, a few huge files that cannot be split, or too few partitions after a filter. More executors do not fix any of these.
- **What about the driver?** It plans the job and collects results. 4 to 8 GB is usually enough, unless you `collect` large results, broadcast big tables, or read millions of small files.

## Common mistakes

- Giving every executor all the memory on the node and forgetting the overhead and the OS, so YARN kills containers.
- Leaving `spark.sql.shuffle.partitions` at 200 for a 300 GB shuffle, which makes each partition about 1.5 GB.
- Sizing from the data size alone and ignoring task time, or the other way round.
- Adding executors to fix skew.
- Quoting a formula without saying "then I check the Spark UI and tune".

## Related questions

- [Executor memory and OOM errors in Spark - causes and fixes](sp-0012-executor-memory-and-oom-errors.md)
- [Spark architecture - driver, executors, cluster manager, jobs, stages and tasks](sp-0002-spark-architecture.md)
- [Adaptive Query Execution: what it changes at runtime](sp-0007-adaptive-query-execution.md)
- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](../databricks/db-0005-job-vs-all-purpose-vs-serverless-compute.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)

---

**Darunz** · Darun N · Chennai
