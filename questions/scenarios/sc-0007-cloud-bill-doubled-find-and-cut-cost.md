---
id: sc-0007
title: The cloud bill doubled this month, find the cause and cut the cost
topic: scenarios/cloud-cost-spike
level: [3-5y, 5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, lakehouse-platform-engineer, azure-data-engineer, aws-data-engineer, dataops-engineer]
rounds: [scenario, managerial, system-design]
platforms: [databricks, delta-lake, s3, adls, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# The cloud bill doubled this month, find the cause and cut the cost

## Question

Your manager forwards you the cloud bill. The data platform cost went from about ₹6 lakh last month to ₹12 lakh this month. Nobody planned a big new workload. How do you find where the money went, and how do you bring it down without breaking SLAs?

## 30-second answer

I break the bill down before I change anything: by service, then by workspace or project, then by job, cluster or warehouse, and compare day by day to find when the jump started. Usually one or two things explain most of it, such as an all-purpose cluster left running, a job that now reprocesses full history, a SQL warehouse with no auto stop, or storage growing because old versions are never cleaned. I fix those first, then put guardrails in place: tags on every resource, budgets and alerts, auto termination, and cluster policies, so a spike is caught in days instead of at month end.

## Full answer

**First 5 minutes**

1. Open the cloud cost tool (AWS Cost Explorer, Azure Cost Management, or the GCP billing report). Group by service and by day for the last 60 days.
2. Find the day the daily cost jumped. A step change on one day points to a change. A slow climb points to growth.
3. Check whether something is still burning money right now, such as a large cluster running idle. Stop the obvious waste first, after a quick check with its owner.

**Find the cause**

Drill down one level at a time: service, then resource, then the workload on it.

- **Compute (Databricks, EMR, Synapse, Snowflake warehouses).** Usually the biggest part.
- **Storage (S3, ADLS).** Grows slowly, but never shrinks on its own.
- **Network.** Data transfer across regions, NAT gateway charges, egress to the internet.
- **Other.** Logging, managed databases, idle VMs, public IPs.

On Databricks, the billing system table shows usage by job and by product. This is Databricks SQL (it needs access to `system.billing`), not tested in SQLite:

```sql
SELECT usage_metadata.job_id,
       billing_origin_product,
       SUM(CASE WHEN usage_date >= DATE_SUB(CURRENT_DATE(), 30) THEN usage_quantity ELSE 0 END) AS dbus_last_30d,
       SUM(CASE WHEN usage_date <  DATE_SUB(CURRENT_DATE(), 30) THEN usage_quantity ELSE 0 END) AS dbus_prev_30d
FROM system.billing.usage
WHERE usage_date >= DATE_SUB(CURRENT_DATE(), 60)
GROUP BY ALL
ORDER BY dbus_last_30d DESC
LIMIT 20;
```

To turn DBUs into money, join to `system.billing.list_prices` on `sku_name` for the price that was valid at that time. In Snowflake, the same idea uses `SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` grouped by warehouse and day.

Common findings:

| Finding | Why it costs | Fix |
|---|---|---|
| An all-purpose cluster runs 24x7 | Someone turned off auto termination for a demo | Auto termination of 20 to 30 minutes through a cluster policy |
| Scheduled jobs run on all-purpose clusters | All-purpose compute has a higher rate than job compute | Move jobs to job clusters or serverless jobs |
| A job now reprocesses all history daily | A broken watermark or a "temporary" full reload | Restore the incremental load |
| SQL warehouse or Snowflake warehouse never sleeps | A dashboard refreshes every 5 minutes, or auto stop is off | Auto stop, a smaller size, a sensible refresh schedule |
| Storage doubled | Delta `VACUUM` never runs, S3 versioning keeps every old object, raw files kept forever | Scheduled `VACUUM`, lifecycle rules to cooler tiers, delete what policy allows |
| Big network line | Cluster in one region reads data in another, or traffic goes through a NAT gateway | Keep compute and storage in the same region, use VPC or private endpoints for storage |
| A new dev workspace is as big as prod | Copy of prod sizing for testing | Smaller dev clusters, sample data, shut down at night |
| Lots of failed and retried runs | A flaky job that retries 5 times a night | Fix the job, cap retries |

**The fix**

1. Stop clear waste today: idle clusters, unused warehouses, forgotten VMs.
2. Fix the top 2 or 3 workloads that explain most of the increase. Usually that is 70% or more of the jump.
3. Then do the slower savings: right-size clusters from real use, use spot or preemptible workers for fault-tolerant batch jobs (keep the driver on demand), commit to reserved capacity once usage is stable, and tier old data.

Do every change with the job owner, and watch the next run. Saving ₹50,000 and missing the 9 AM SLA is not a win.

**Talk to stakeholders**

- Give the manager a short breakdown: where the extra ₹6 lakh went (for example ₹3.5 lakh idle all-purpose clusters, ₹1.5 lakh full reload job, ₹1 lakh storage), what is already fixed, and the expected bill for next month.
- Keep it blameless. Most spikes come from missing guardrails, not from one careless person.

**Prevent it next time**

- Tag every cluster, job and warehouse with team, project and environment, and enforce it with a policy.
- Budgets with alerts at 50%, 80% and 100% of the monthly figure, and a daily anomaly alert.
- Cluster policies: max size, required auto termination, allowed node types.
- A weekly 15-minute cost review of the top 10 workloads.
- Show each team its own cost (showback), so owners see the effect of their choices.

## Follow-ups they ask

- **How do you split cost per team if resources are shared?** Tags on clusters and jobs, plus usage tables per user or job. For a shared warehouse, split by query time per user or group.
- **Spot instances, where are they safe?** For batch jobs that can retry lost tasks. Not for the driver, and not for streaming jobs with tight latency needs.
- **Is serverless always cheaper?** No. It removes idle time and start-up time, which helps short and spiky workloads. For long, steady jobs, a well-sized job cluster can cost less. Measure both.
- **How much does VACUUM save?** It removes files no longer referenced by recent versions. On a table with daily overwrites, that can be most of the storage. Keep the retention window your time travel needs.
- **What would you report as the main metric?** Cost per pipeline run, or cost per TB processed, next to the total. Total alone hides growth that is fine.

## Common mistakes

- Cutting cluster sizes across the board before finding the cause, and then missing SLAs.
- Looking only at compute and ignoring storage and network lines.
- Fixing the spike but adding no tags, budgets or policies, so the next one is also found at month end.
- Deleting data to save storage without checking retention rules.

## Related questions

- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](../databricks/db-0005-job-vs-all-purpose-vs-serverless-compute.md)
- [Delta time travel and VACUUM](../databricks/db-0004-delta-time-travel-and-vacuum.md)
- [Full load vs incremental load, and the watermark approach](../etl-elt-pipelines/etl-0002-full-vs-incremental-load-watermark.md)
- [A Spark job that took 20 minutes now takes 3 hours](sc-0006-spark-job-20-minutes-now-3-hours.md)

---

**Darunz** · Darun N · Chennai
