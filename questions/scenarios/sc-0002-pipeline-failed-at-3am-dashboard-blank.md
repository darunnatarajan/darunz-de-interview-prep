---
id: sc-0002
title: The 3 AM pipeline failed and the 9 AM CXO dashboard is blank
topic: scenarios/pipeline-failure-incident
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [scenario, managerial, screening]
platforms: [airflow, databricks, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# The 3 AM pipeline failed and the 9 AM CXO dashboard is blank

## Question

Your daily sales pipeline runs at 3 AM IST. At 7:30 AM you see that it failed. The CXO dashboard that leadership opens at 9 AM is blank or showing yesterday's numbers. Walk me through what you do, step by step.

## 30-second answer

First I acknowledge the alert and tell the dashboard owner that I am on it, so nobody is surprised at 9 AM. Then I open the failed run, read the first real error in the logs, and decide if this is a quick fix and rerun, or a longer fix. If a safe rerun of only the failed tasks can finish before 9 AM, I do that and check the numbers. If not, I put a clear banner on the dashboard saying the data is as of the day before, give an ETA, and fix it properly. Afterwards I write a short incident note and add a check so the same failure is caught or avoided next time.

## Full answer

**First 5 minutes**

1. Acknowledge the alert in the team channel so two people do not work on it blindly.
2. Send a one-line heads-up to the dashboard owner or the analyst who supports the CXO: "Today's sales load failed. I am looking at it. Next update by 8:00 AM."
3. Check the blast radius. Which tables and which dashboards depend on this run? Is it one task or the whole DAG?

**Find the cause**

Open the failed run and go to the first task that failed. Later failures are often just "upstream failed".

In Airflow:

```bash
airflow dags list-runs -d daily_sales
airflow tasks states-for-dag-run daily_sales <run_id>
```

Then read the log of the first failed task in the UI. In Databricks Workflows, open the job run, click the failed task, and read the error and the driver logs.

Check how fresh the gold table really is. This query runs in any SQL engine (tested in SQLite):

```sql
SELECT sales_date,
       COUNT(*)     AS row_count,
       MAX(load_ts) AS last_load
FROM daily_sales
GROUP BY sales_date
ORDER BY sales_date DESC
LIMIT 3;
```

| sales_date | row_count | last_load |
|---|---|---|
| 2026-12-22 | 2 | 2026-12-23 03:25:00 |
| 2026-12-21 | 2 | 2026-12-22 03:20:00 |

The latest `sales_date` is still the 22nd, so the 23rd never landed.

Common causes, roughly in order of how often they show up:

- **Source not ready.** The source file or extract was late, empty or missing.
- **Credentials.** An expired secret, service principal or token.
- **Schema change.** A new or renamed column at the source.
- **Bad data.** A NULL in a key column, a date in the wrong format, a failed data quality check.
- **Platform.** Cluster could not start, quota or capacity error, out of memory.
- **Code change.** Someone deployed a change yesterday evening.

**The fix**

- If it was a temporary issue (late file, cluster start error), rerun only the failed tasks. In Airflow:

  ```bash
  airflow tasks clear daily_sales -s 2026-12-23 -e 2026-12-23 --only-failed
  ```

  In Databricks Workflows, use "Repair run", which reruns only the failed tasks and the ones after them.
- If it needs a code or config fix, fix it on a branch, get a quick review, deploy, then rerun.
- A rerun is only safe if the pipeline is idempotent (overwrite the partition or MERGE on a key). If it appends blindly, a rerun can create duplicates. Check this before you press the button.
- After the run, refresh the Power BI dataset and open the dashboard yourself. Check one or two numbers against yesterday.

**Talk to stakeholders**

- At 8:00 AM, send a short update: what failed, what you are doing, and a realistic ETA.
- If the data will not be ready by 9 AM, ask the dashboard owner to show a banner such as "Data as of 22 Dec. Today's refresh is delayed, expected by 11 AM." A blank page with no message causes more panic than a delay.
- Do not guess the cause in the first message. Say what you know.
- When it is fixed, send a closing note: done at what time, numbers verified, short cause.

**Prevent it next time**

- Alert on failure at 3 AM, not at 7:30 AM, and route it to an on-call person.
- Add a freshness check before the dashboard refresh. If the data is stale, the dashboard shows a "data delayed" message instead of blanks.
- Add retries with backoff for temporary errors, and a sensor that waits for the source file.
- Make every task idempotent so reruns are always safe.
- Keep a short runbook: where the logs are, how to rerun, who to inform.
- Write a blameless post-incident note with the timeline and one or two actions with owners.

## Follow-ups they ask

- **The fix will take 4 hours. What do you tell the CXO's team?** The truth, early: data is as of yesterday, the new ETA, and whether any decision today should wait.
- **Would you load partial data to have something by 9 AM?** Only if it is clearly labelled as partial. Partial numbers that look complete are worse than late numbers.
- **How do you rerun without duplicates?** Make the load overwrite the date partition or MERGE on the business key. Then a rerun gives the same result.
- **How do you know the pipeline failed before someone else tells you?** Failure alerts to email or Teams/Slack, an SLA alert when the job is not done by a set time, and a freshness check on the gold table.
- **Who should own the 3 AM alert?** A clear on-call rota. An alert that goes to everyone is owned by no one.

## Common mistakes

- Fixing quietly and telling no one until 9:15 AM, after the CXO has already noticed.
- Rerunning the whole DAG without checking if the load appends, which doubles the data.
- Reading only the last error in the log instead of the first one.
- Closing the incident with no follow-up action, so it happens again next month.

## Related questions

- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [Dependencies, retries, SLAs and failure alerts in an orchestrator](../orchestration/orc-0002-dependencies-retries-slas-alerts.md)
- [Duplicates appeared in a fact table after a rerun](sc-0005-duplicates-in-fact-table-after-rerun.md)
- [The STAR method, with a production failure answer](../behavioral/bh-0002-star-method-production-failure.md)

---

**Darunz** · Darun N · Chennai
