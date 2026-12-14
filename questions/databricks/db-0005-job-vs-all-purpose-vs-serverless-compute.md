---
id: db-0005
title: Job clusters vs all-purpose clusters vs serverless, and how to cut cost
topic: databricks/compute
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, scenario, managerial]
platforms: [databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Job clusters vs all-purpose clusters vs serverless, and how to cut cost

## Question

What is the difference between an all-purpose cluster, a job cluster and serverless compute on Databricks? Your team's monthly Databricks bill has doubled. What would you check and change to bring it down?

## 30-second answer

An all-purpose cluster is for interactive work in notebooks; many people can share it, and it runs until it auto-terminates. A job cluster is created for one job run and shut down when the run ends, and it is billed at a lower rate. Serverless compute is managed by Databricks: no VMs to size, it starts in seconds, and you pay only while it runs. To cut cost, I move scheduled work off all-purpose clusters onto job compute or serverless, set auto-termination and autoscaling, use cluster policies, and find the top spenders in the billing system tables.

## Full answer

**The options**

| | All-purpose (classic) | Job compute (classic) | Serverless |
|---|---|---|---|
| Made for | Interactive notebooks, exploration, debugging | Scheduled, automated jobs | Notebooks, jobs and pipelines without managing clusters |
| Life cycle | Starts on demand, runs until auto-termination | Created for the run, terminated after | Starts in seconds, scales and stops on its own |
| Who manages VMs | You (in your cloud account) | You (in your cloud account) | Databricks |
| DBU rate | Highest | Lower than all-purpose | Separate serverless rate; no idle VM cost |
| Tuning | Full control: node type, Spark config, init scripts, libraries | Same as all-purpose | Few knobs; choose standard or performance-optimized mode |
| Good when | Developing code | Steady jobs that need custom config or specific instance types | Most new jobs and pipelines, bursty or short workloads |

SQL warehouses (serverless, pro, classic) are a fourth kind, used for SQL queries, dashboards and BI tools like Power BI.

**Where money usually leaks**

1. Scheduled jobs pointed at an all-purpose cluster. They pay the higher rate and keep the cluster alive.
2. Auto-termination off or set to hours, so clusters sit idle overnight.
3. Oversized fixed clusters, for example 20 workers for a job that needs 4.
4. Each task in a multi-task job starting its own new cluster instead of sharing one job cluster.
5. Many small files and no clustering, so queries scan far more data than needed.
6. Dev and test runs on the same large cluster sizes as production.

**Step by step fix**

1. **Measure first.** Query `system.billing.usage` joined with `system.billing.list_prices` to find the top jobs, clusters and users by cost. Add custom tags (team, project) to compute so costs can be grouped.

   ```sql
   SELECT usage_metadata.job_id, sku_name, SUM(usage_quantity) AS dbus
   FROM system.billing.usage
   WHERE usage_date >= current_date() - INTERVAL 30 DAYS
   GROUP BY ALL
   ORDER BY dbus DESC
   LIMIT 20;
   ```

2. **Right compute for the work.** Move scheduled jobs to job compute or serverless jobs. Keep all-purpose only for development.
3. **Auto-termination** of 15 to 30 minutes on all-purpose clusters.
4. **Autoscaling** with a sensible min and max, and spot VMs for workers (with on-demand driver) for jobs that can tolerate a retry.
5. **Cluster policies** to cap node types, max workers and force auto-termination and tags. Developers then cannot create a 50-node cluster by mistake.
6. **Share a job cluster** across tasks in the same job, and use pools to cut start time on classic compute.
7. **Make the job itself cheaper**: incremental loads instead of full reloads, liquid clustering or `OPTIMIZE` to read fewer files, and fixing skew. Photon costs more per DBU but often finishes faster, so test both.
8. **Budgets and alerts** so the team hears about a spike in days, not at month end.

**Serverless trade-off.** Serverless removes idle cost and cluster start time, which helps short and bursty jobs. Long steady jobs that run many hours may be cheaper on a well-tuned job cluster with spot workers. Serverless also has fewer config options, so some workloads (custom JARs with special settings, R, RDD code) still need classic compute.

Docs: [Choose compute (Azure Databricks)](https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute)

## Follow-ups they ask

- **What is a DBU?** A Databricks Unit, a unit of processing per hour. The rate per DBU depends on compute type and tier. On classic compute you also pay the cloud provider for the VMs.
- **Standard vs performance-optimized serverless?** Performance-optimized starts and runs faster but costs more. Standard mode is cheaper and fine for jobs where a few extra minutes of start-up do not matter.
- **What is an instance pool?** A set of idle, ready VMs that clusters can grab to start faster. Idle pool VMs still cost cloud VM charges, but no DBUs.
- **Why not run everything on one big shared cluster?** Jobs compete for resources, one bad job can affect others, and you pay the all-purpose rate for everything.
- **How do you stop people creating expensive clusters?** Cluster policies, removing unrestricted cluster creation rights, and budgets with alerts.

## Common mistakes

- Running production schedules on an all-purpose cluster "because it is already running".
- Assuming serverless is always cheaper. It depends on the workload.
- Turning off auto-termination during development and forgetting it.
- Cutting cluster size without fixing the real cause, such as full reloads or small files.
- Looking at the cloud VM bill only and ignoring DBU charges, or the other way round.

## Related questions

- [Delta OPTIMIZE, Z-ORDER and liquid clustering](db-0003-optimize-zorder-liquid-clustering.md)
- [A Spark job is stuck on its last few tasks](../scenarios/sc-0001-spark-job-stuck-on-last-tasks-data-skew.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)

---

**Darunz** · Darun N · Chennai
