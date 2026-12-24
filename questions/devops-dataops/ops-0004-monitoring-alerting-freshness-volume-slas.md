---
id: ops-0004
title: Monitoring and alerting for data pipelines, covering freshness, volume, failures, SLAs and runbooks
topic: devops-dataops/monitoring-alerting
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, dataops-engineer, lakehouse-platform-engineer, analytics-engineer]
rounds: [scenario, system-design, managerial]
platforms: [generic-sql, airflow, dbt, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Monitoring and alerting for data pipelines, covering freshness, volume, failures, SLAs and runbooks

## Question

Your job finished green last night, but the business says today's sales report shows less than half the usual numbers. How would you set up monitoring so you find problems like this before the business does? What do you alert on, and what does the on-call engineer do when an alert fires?

## 30-second answer

A green job only means nothing crashed. I monitor the data as well as the jobs. Four signals cover most problems: failures (a task failed or retried too much), freshness (the table has not been updated within the agreed time), volume (today's row count is far from the recent average), and schema or quality (check failures, NULL rates, new columns). Each table that matters has an agreed SLA, like "ready by 6 AM IST", and I alert when it is at risk, not after people complain. Every alert goes to an owner, says what is wrong and links to a runbook with the first steps. And I keep alerts few and meaningful, because too many alerts get ignored.

## Full answer

**Job health is not data health.** In the question, the job succeeded but loaded half the data, maybe because the source sent a partial file. Only a data check catches that.

**What to monitor.**

| Signal | Question | Example check |
|---|---|---|
| Failures | Did anything crash or retry a lot? | Task failed, or more than 2 retries |
| Duration | Is it getting slower? | Run took 2x its usual time |
| Freshness | Is the data recent enough? | Newest `loaded_at` older than 26 hours for a daily table |
| Volume | Is the amount of data normal? | Row count more than 30% away from the last 7 days' average |
| Schema | Did the shape change? | New, missing or retyped columns |
| Quality | Are the values sane? | NULL rate, duplicate keys, reconciliation with the source |

**Words people use.**

- **SLA (service level agreement):** the promise to consumers, for example "gold sales ready by 6 AM IST on 99% of days".
- **SLO (objective):** the internal target you aim for, usually stricter than the SLA.
- **SLI (indicator):** the measured number, like the time the table was actually ready.

**A worked check.** Each run writes a row to an audit table with the row count and finish time. A daily monitor compares the latest run with the previous days. Tested with Python's built-in `sqlite3`:

```sql
WITH latest AS (
  SELECT * FROM load_audit ORDER BY run_date DESC LIMIT 1
),
baseline AS (
  SELECT AVG(row_count) AS avg_rows
  FROM load_audit
  WHERE run_date < (SELECT run_date FROM latest)
)
SELECT l.run_date,
       l.row_count,
       ROUND(b.avg_rows),
       ROUND(100.0 * (l.row_count - b.avg_rows) / b.avg_rows, 1) AS change_pct,
       ROUND((julianday(:now) - julianday(l.finished_at)) * 24, 1) AS hours_old,
       l.finished_at
FROM latest l, baseline b;
```

The audit table has seven daily runs for `gold.daily_city_sales`: six between 9,900 and 11,000 rows finishing before 6 AM, and the latest, for 23 December, with 4,100 rows finishing at 06:40. The Python driver applies three rules: volume change over 30%, no load in 26 hours, finish after the 06:00 SLA. Output with `now` set to `2026-12-24 07:00`:

```text
run_date=2026-12-23 rows=4100 6-day avg=10367 change=-60.5%
hours since last load=0.3
alerts: ['VOLUME: -60.5% vs 6-day average', 'SLA: finished 06:40, due 06:00']
```

The job did not fail, but two alerts fire. Freshness is fine because a load did happen.

Better still, run the volume check **before** publishing gold, and stop the publish if it fails. A late, correct report is better than an on-time wrong one.

**Seasonality.** In India, Diwali week, big online sale days and month-end salary days change volumes a lot. Compare with the same weekday, or use a band from recent history, rather than one fixed number.

**Where checks run in common tools.**

- Orchestrators: failure callbacks and notifications on tasks, retries with alerts after the last retry, and deadline or SLA features.
- dbt: `dbt source freshness` with `warn_after` and `error_after` on a `loaded_at_field`, and tests with `warn` or `error` severity.
- Databricks: job notifications on failure and on duration thresholds, plus quality checks in the pipeline.
- Any platform: write metrics to an audit table and alert from a scheduled query, which works everywhere.

**Good alerts.**

- Go to the owning team's channel and on-call person, not a shared inbox nobody reads.
- Say what, where and how bad: "gold.daily_city_sales: 4,100 rows, 60% below normal. SLA 06:00 missed. Runbook: link."
- Have two levels: warn (look during work hours) and page (act now). Only SLA risks on important tables should page someone at night.
- Get reviewed. Any alert that fired and needed no action should be tuned or deleted.

**What goes in a runbook.**

1. What the table is, who uses it and how important it is.
2. First checks: did the source deliver, did upstream jobs run, what changed recently (deploys, schema).
3. Safe actions: how to rerun for one date, how to backfill, how to hold the publish.
4. Who to tell and how: the consumers' channel, with a template message.
5. When to escalate and to whom.
6. After the fix: write a short incident note and add the check that would have caught it sooner.

## Follow-ups they ask

- **How do you avoid alert fatigue?** Fewer, owned alerts. Group related alerts. Alert on symptoms that matter to consumers, like a missed SLA, not every retry. Review noisy alerts every few weeks.
- **How do you monitor hundreds of tables?** Rank them. Critical tables get freshness, volume and quality checks with paging. Others get freshness only, with a warning. Use metadata from the catalog or table history to generate checks instead of writing each by hand.
- **The source is late every month-end. What do you do?** Agree a realistic SLA with consumers for those days, or add a sensor that waits for the source and alerts only if it is later than the agreed limit.
- **How do you measure if monitoring is working?** Track how often the business found a problem before you did, and the time from problem to detection. Both should go down.
- **What is data observability?** A name for monitoring data health (freshness, volume, schema, distribution, lineage) in the same way you monitor services. Tools exist for it, but the checks above are the core.

## Common mistakes

- Monitoring only job status, so partial or empty loads pass as success.
- Fixed volume thresholds that fire every festival and get muted.
- Alerts with no owner and no runbook, so the on-call person starts from zero at 3 AM.
- Publishing first and checking after, so wrong numbers reach the dashboard before anyone knows.

## Related questions

- [Dependencies, retries, SLAs and failure alerts in an orchestrator](../orchestration/orc-0002-dependencies-retries-slas-alerts.md)
- [The dimensions of data quality, with a check for each](../data-quality-governance/dq-0001-dimensions-of-data-quality.md)
- [Where to put data quality checks in a pipeline, and what to do when they fail](../data-quality-governance/dq-0002-where-to-put-quality-checks-and-on-failure.md)
- [Data lineage and a data catalog, why they matter and how they help in an incident](../data-quality-governance/dq-0005-data-lineage-and-catalog-for-incident-response.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)

---

**Darunz** · Darun N · Chennai
