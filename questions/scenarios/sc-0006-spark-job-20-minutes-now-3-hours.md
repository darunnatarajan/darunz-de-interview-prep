---
id: sc-0006
title: A Spark job that took 20 minutes now takes 3 hours
topic: scenarios/spark-performance
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, big-data-engineer, lakehouse-platform-engineer, azure-data-engineer, aws-data-engineer]
rounds: [scenario, pyspark, system-design]
platforms: [spark, databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# A Spark job that took 20 minutes now takes 3 hours

## Question

A daily PySpark job has run in about 20 minutes for months. Since last week it takes 3 hours. No one says they changed anything. How do you find the cause and bring it back down?

## 30-second answer

I treat it as "what changed?" and compare a fast run with a slow run, not just look at the slow one. The four usual suspects are: more data or more small files, a different query plan (for example a broadcast join turned into a sort-merge join), skew or spill in one stage, and a change in the cluster or config. The Spark UI tells me which stage got slower, and that narrows it to one of these. Then I fix that one thing, such as compacting files, restoring the broadcast, fixing a filter that stopped pruning partitions, or right-sizing the cluster.

## Full answer

**First 5 minutes**

1. Check if the job is still within its SLA. If a report depends on it, tell the owner it is running late.
2. Open the run history and find the first slow run. The date matters, because you can then ask "what changed on that day?"
3. Note the obvious: same cluster size? Same runtime version? Same input size?

**Find the cause**

Compare the last fast run with the first slow run.

1. **Spark UI, Jobs and Stages tabs.** Which stage takes the extra time? Look at input size, shuffle read and write, spill (memory and disk), and the max vs median task time.
   - Every task slower and input much bigger: data growth or a lost filter.
   - A few tasks much slower than the rest: skew.
   - Large "spill to disk": not enough memory per task, or too few shuffle partitions.
   - Thousands of tiny tasks: small files.
2. **SQL / DataFrame tab, compare the plans.** Or print it:

   ```python
   df.explain("formatted")
   ```

   Look for a `BroadcastHashJoin` that became a `SortMergeJoin`, a missing `PartitionFilters` entry, or a new `Exchange` (shuffle).
3. **Table layout.** On Delta Lake:

   ```sql
   -- Databricks SQL / Delta Lake
   DESCRIBE DETAIL silver.orders;     -- numFiles and sizeInBytes
   DESCRIBE HISTORY silver.orders;    -- what wrote to it, and when
   ```

   If `numFiles` jumped from a few hundred to tens of thousands, a streaming or frequent small batch writer is creating small files.
4. **Cluster and config.** Compare the run's cluster: node type, number of workers, autoscaling, spot instances lost, runtime upgrade, and Spark configs set in the job.

**Typical causes and the fix for each**

| What you see | Likely cause | Fix |
|---|---|---|
| A dimension join now shuffles both sides | The dimension grew past the broadcast threshold | Use a `broadcast()` hint if it still fits in memory, or raise the threshold carefully |
| Full table scan where there used to be a partition filter | The table is partitioned by `order_date`, but changed code now filters on `order_ts`, or on a value Spark cannot work out before the scan | Add a filter on the partition column itself, for example `order_date >= '2026-12-01' AND order_date < '2027-01-01'` |
| Tens of thousands of small files | A new upstream writer, or no compaction | `OPTIMIZE` the table, turn on optimized writes or auto compaction, and fix the writer |
| A few tasks run for hours | Skew on a hot key | AQE skew join, broadcast, or salting |
| Heavy spill | Data grew but the cluster did not | More memory per core, more shuffle partitions, or let AQE coalesce them |
| Executors lost, stages retried | Spot instances reclaimed, or OOM | Use on-demand for the driver and some workers, fix memory use |
| A new Python UDF in the code | Row-by-row Python is slow | Use built-in functions or a pandas UDF |
| `collect()` or `toPandas()` added | All data pulled to the driver | Remove it or limit it |

Also check if the job now reads a full history instead of an increment. A broken watermark can make an incremental job reprocess everything every day.

**Talk to stakeholders**

- While you investigate, give a daily ETA, and if needed move the job earlier so the report is still on time.
- When fixed, share before and after numbers (run time and cost), and the cause in one sentence.

**Prevent it next time**

- Track run time, input rows and input files per run, and alert when run time is 2 times the 7-day median.
- Schedule `OPTIMIZE` (or use liquid clustering and predictive optimization where available) on busy tables.
- Review code changes for plan changes: run `explain()` on a sample in CI or in review for heavy jobs.
- Pin the runtime version for critical jobs, and test upgrades on a copy first.

## Follow-ups they ask

- **How do you find the first slow run quickly?** From job run history or from a metrics table where every run logs its duration. That is why logging run metrics matters.
- **Would you just add more nodes?** Only after finding the cause. More nodes do not fix skew, small files or a lost partition filter, and they cost more.
- **What is AQE doing here?** It can turn a sort-merge join into a broadcast join at runtime, coalesce small shuffle partitions and split skewed ones. Check it is on.
- **Where do you see spill?** In the stage details of the Spark UI, as "Spill (Memory)" and "Spill (Disk)" per task.
- **How do you prove your fix worked?** Run it on the same input, compare stage times and the plan, then watch a few daily runs.

## Common mistakes

- Looking only at the slow run, without a fast run to compare against.
- Scaling up the cluster first, and so hiding the real problem until it gets worse.
- Changing many configs at once, so you never know which one helped.
- Ignoring the input side: file count and size are often the whole story.

## Related questions

- [A Spark job is stuck on its last few tasks](sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)
- [The small files problem in Spark and how to fix it](../spark-pyspark/sp-0013-small-files-problem.md)
- [Broadcast join vs sort-merge join vs shuffle hash join](../spark-pyspark/sp-0005-spark-join-strategies.md)
- [Adaptive Query Execution: what it changes at runtime](../spark-pyspark/sp-0007-adaptive-query-execution.md)
- [Executor memory and OOM errors in Spark - causes and fixes](../spark-pyspark/sp-0012-executor-memory-and-oom-errors.md)
- [partitionBy on write vs bucketing, and partition pruning](../spark-pyspark/sp-0008-partitionby-vs-bucketing-partition-pruning.md)

---

**Darunz** · Darun N · Chennai
