---
id: sf-0002
title: Size virtual warehouses, use auto-suspend and multi-cluster warehouses, and control cost
topic: snowflake/virtual-warehouses
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, snowflake-developer, analytics-engineer]
rounds: [scenario, screening]
platforms: [snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Size virtual warehouses, use auto-suspend and multi-cluster warehouses, and control cost

## Question

Your Snowflake bill doubled last month. A Medium warehouse is shared by the nightly ETL and about 150 BI users, and at 10 AM dashboards queue for minutes. How do you size warehouses, when do you scale up versus scale out, how do auto-suspend and multi-cluster warehouses work, and what do you do to control cost?

## 30-second answer

First I split workloads: one warehouse for ETL and another for BI, so they stop fighting and I can size each one. Scaling up (a bigger size) helps a single heavy query, for example one that spills to disk. Scaling out with a multi-cluster warehouse helps when many users run queries at once and they queue. I keep auto-suspend short, around 60 seconds for BI and ETL warehouses, and auto-resume on. For cost, I set resource monitors with credit quotas, statement timeouts, and I check warehouse usage views every week to find idle or oversized warehouses.

## Full answer

**How billing works**

- Each size doubles the credits per hour: X-Small 1, Small 2, Medium 4, Large 8, X-Large 16, and so on.
- Billing is per second while the warehouse runs, with a 60-second minimum each time it starts or resumes.
- A suspended warehouse uses no compute credits.

So a Large running for 15 minutes costs about the same as a Medium running for 30 minutes. If a bigger size makes a job finish twice as fast, it costs about the same and finishes sooner.

**Scale up vs scale out**

| Problem | Sign in Snowflake | Fix |
|---|---|---|
| One query is slow and heavy | Query profile shows bytes spilled to local or remote storage, or huge scans | Scale up: bigger size |
| Many users, queries wait | Queries show time queued, warehouse load is high at peak | Scale out: multi-cluster warehouse |
| Small queries but slow | Little spill, little queuing | Look at pruning, clustering, query design; size will not help much |

Resizing a running warehouse does not speed up queries already running. New resources serve queued and new queries.

**Auto-suspend and auto-resume**

- When you create a warehouse with SQL, `AUTO_SUSPEND` defaults to 600 seconds (10 minutes) and `AUTO_RESUME` defaults to `TRUE`.
- Ten idle minutes after every burst of queries adds up. For BI and ETL warehouses, 60 seconds is a common setting. Going lower than 60 seconds rarely helps, because each resume is billed for at least 60 seconds anyway.
- Trade-off: suspending drops the warehouse's local data cache. A warehouse that serves steady dashboard traffic all day may be better with a few minutes of auto-suspend.

**Multi-cluster warehouses**

- Needs Enterprise Edition or higher.
- You set `MIN_CLUSTER_COUNT` and `MAX_CLUSTER_COUNT`. If min equals max, all clusters run all the time (maximized mode). If min is lower, Snowflake adds and removes clusters as load changes (auto-scale mode).
- `SCALING_POLICY` is `STANDARD` by default, which starts extra clusters quickly to avoid queuing. `ECONOMY` starts a new cluster only when there is enough work to keep it busy for a while, so it saves credits but allows some queuing.
- Each extra cluster is the same size as the first, so cost grows with the number of running clusters.

**A fix for the scenario**

```sql
-- ETL: runs at night, heavy transforms, no concurrency
CREATE WAREHOUSE IF NOT EXISTS etl_wh
  WAREHOUSE_SIZE = 'LARGE'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- BI: small queries, many users at 10 AM
CREATE WAREHOUSE IF NOT EXISTS bi_wh
  WAREHOUSE_SIZE = 'SMALL'
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 4
  SCALING_POLICY = 'STANDARD'
  AUTO_SUSPEND = 120
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- stop runaway queries on the BI warehouse after 15 minutes
ALTER WAREHOUSE bi_wh SET STATEMENT_TIMEOUT_IN_SECONDS = 900;

-- monthly credit quota with alerts and a hard stop
CREATE RESOURCE MONITOR bi_monthly WITH
  CREDIT_QUOTA = 300
  FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS ON 80 PERCENT DO NOTIFY
           ON 100 PERCENT DO SUSPEND;

ALTER WAREHOUSE bi_wh SET RESOURCE_MONITOR = bi_monthly;
```

This SQL was not run here. Creating resource monitors needs the ACCOUNTADMIN role or a role it has granted the right privileges to.

**Finding where the money went**

```sql
SELECT warehouse_name,
       DATE_TRUNC('day', start_time) AS usage_day,
       SUM(credits_used)            AS credits
FROM snowflake.account_usage.warehouse_metering_history
WHERE start_time >= DATEADD('day', -30, CURRENT_TIMESTAMP())
GROUP BY 1, 2
ORDER BY credits DESC;
```

Look for warehouses that run all day with little query load, warehouses with long auto-suspend, and sizes that were raised once for a problem and never brought back down. `ACCOUNT_USAGE` views have some delay, so they are for trends, not for live checks.

**Other cost levers**

- Tag warehouses by team (`ALTER WAREHOUSE ... SET TAG`) to show cost per team.
- Move rarely queried history to cheaper transient tables only if it does not need Fail-safe.
- Check serverless features too (Snowpipe, automatic clustering, serverless tasks). They do not show up as warehouse credits.

Docs: [Overview of warehouses](https://docs.snowflake.com/en/user-guide/warehouses-overview), [CREATE WAREHOUSE](https://docs.snowflake.com/en/sql-reference/sql/create-warehouse)

## Follow-ups they ask

- **Does a bigger warehouse always cost more?** Not always. If the job finishes in half the time on double the size, the credits are about the same. It costs more only when the job does not speed up.
- **What happens at 100 percent of a resource monitor with SUSPEND?** Running queries are allowed to finish, then the warehouse suspends. `SUSPEND_IMMEDIATE` cancels running queries too.
- **Why is the dashboard still slow after adding clusters?** Multi-cluster fixes queuing, not slow single queries. Check the query profile for spilling or poor pruning.
- **Can one query use more than one cluster of a multi-cluster warehouse?** No. Each query runs on one cluster. Extra clusters serve more queries at the same time.
- **How do you stop people creating huge warehouses?** Limit the `CREATE WAREHOUSE` privilege to an admin role and give teams usage on warehouses that admins created.

## Common mistakes

- Leaving the 10-minute default auto-suspend on every warehouse.
- Scaling up to fix queuing, when the real need is more clusters.
- Using one shared warehouse for ETL and BI, so nobody can see who caused the cost.
- Setting a resource monitor with only NOTIFY and nobody reading the alerts.
- Forgetting that serverless features bill credits outside warehouses.

## Related questions

- [Explain Snowflake architecture and micro-partitions](sf-0001-snowflake-architecture-three-layers.md)
- [Tune a slow Snowflake query with clustering keys, pruning and the query profile](sf-0006-clustering-keys-pruning-query-profile.md)
- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](../databricks/db-0005-job-vs-all-purpose-vs-serverless-compute.md)

---

**Darunz** · Darun N · Chennai
