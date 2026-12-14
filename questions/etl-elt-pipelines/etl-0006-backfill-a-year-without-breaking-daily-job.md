---
id: etl-0006
title: Backfill a year of history without breaking the daily job
topic: etl-elt-pipelines/backfill
level: [3-5y, 5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, lakehouse-platform-engineer, dataops-engineer, big-data-engineer]
rounds: [scenario, system-design]
platforms: [airflow, delta-lake, spark, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Backfill a year of history without breaking the daily job

## Question

A new column and a fixed business rule must be applied to the last twelve months of a large fact table. The daily job must keep running and stay on time while you do it. How do you plan and run the backfill?

## 30-second answer

First I make sure the job is parameterized by date and idempotent, so any day can be rerun on its own. Then I run the backfill as a separate, throttled process: in chunks such as a month at a time, on its own compute or pool, with a cap on parallel runs, reading from a replica or an export instead of the live source. I write only historic partitions, never the one the daily job is writing, and I validate each chunk against the source before calling it done. Progress is tracked in a control table so a failure resumes from the last good chunk. Downstream teams are told in advance that history will change.

## Full answer

**Step 1. Make the job safe to replay.**

- The job takes a start and end date as parameters and never uses the current date.
- Writes replace a date range: partition overwrite, `replaceWhere` on Delta Lake, or `MERGE` on a key.
- The new rule works on old data too. Check for columns or lookup tables that did not exist a year ago.

**Step 2. Keep the backfill away from the daily job.**

- **Separate run.** A separate DAG or job, or the same DAG triggered as a backfill, but never by moving `start_date` back a year with `catchup=True` on the daily DAG. That queues 365 runs at once.
- **Separate resources.** Its own cluster, a separate Airflow pool with a few slots, and a lower priority than the daily tasks.
- **Separate partitions.** The backfill writes only dates up to yesterday minus a margin. The daily job writes today's partition. On table formats with optimistic concurrency, such as Delta Lake, two writers touching the same files can make one of them fail, so the write conditions should make the date ranges clearly separate.
- **Protect the source.** Read from a read replica, a snapshot or files already in the lake. Run heavy chunks at night.

**Step 3. Chunk and order the work.** Pick a chunk size from a test run of one chunk: a month is a common start. If a day depends on the day before (running balances, SCD Type 2 history), the chunks must run oldest first, one at a time. Otherwise they can run in parallel, capped.

A small Python helper that splits the year into month chunks:

```python
from datetime import date, timedelta

def month_chunks(start: date, end: date):
    """Split [start, end] into calendar-month chunks, oldest first."""
    chunk_start = start
    while chunk_start <= end:
        next_month = (chunk_start.replace(day=1) + timedelta(days=32)).replace(day=1)
        chunk_end = min(next_month - timedelta(days=1), end)
        yield chunk_start, chunk_end
        chunk_start = chunk_end + timedelta(days=1)

for s, e in month_chunks(date(2025, 12, 1), date(2026, 11, 30)):
    print(s, "to", e)
```

Output:

```text
2025-12-01 to 2025-12-31
2026-01-01 to 2026-01-31
2026-02-01 to 2026-02-28
2026-03-01 to 2026-03-31
2026-04-01 to 2026-04-30
2026-05-01 to 2026-05-31
2026-06-01 to 2026-06-30
2026-07-01 to 2026-07-31
2026-08-01 to 2026-08-31
2026-09-01 to 2026-09-30
2026-10-01 to 2026-10-31
2026-11-01 to 2026-11-30
```

Each chunk becomes one run of the job with `--start-date` and `--end-date`, and a row in a control table with its status, row count and finish time.

**Step 4. Validate before you publish.** Two safe options:

- Write into a shadow table, compare it with the current table (row counts, sums of amounts per day, distinct keys), then swap.
- Or overwrite in place chunk by chunk, but check each chunk right after it lands, and keep the table's history (Delta time travel) so a bad chunk can be restored.

**Step 5. Think about downstream.** Aggregates, extracts and dashboards built on this table must be rebuilt for the same range. Consumers that read changes incrementally, such as a Delta change data feed reader, will see a year of updates arrive at once. Tell them before you start.

**With Airflow 2.x.** You can run a backfill from the CLI with `airflow dags backfill --start-date 2025-12-01 --end-date 2026-11-30 <dag_id>`, with `max_active_runs` and a pool limiting how much runs at once. Airflow 3 changed how backfills are started, so check the docs for your version.

## Follow-ups they ask

- **How do you estimate how long it will take?** Time one chunk, multiply by the number of chunks, divide by the parallelism you allow, and add margin. Then check the source and cluster can take that load.
- **The backfill fails at month seven. What now?** The control table shows months one to six are done. Fix the issue and restart from month seven. Because each chunk is idempotent, rerunning month seven is safe even if it half wrote.
- **Should the backfill use the new code or the code that ran at the time?** Usually the new code, because the point is to fix history. If some reports must stay as they were published, keep a snapshot of the old output first.
- **How do you stop the daily job from being slowed down?** Separate compute, a small pool, low priority, and running heavy chunks outside the daily job's window.

## Common mistakes

- Setting `catchup=True` and an old `start_date` on the production DAG, which floods the scheduler and the source.
- Backfilling with a job that appends, which duplicates a year of data.
- Writing the same partition the daily job is writing at the same time.
- Not telling downstream teams, who then see last year's numbers change without warning.

## Related questions

- [Idempotent pipelines and safe reruns](etl-0004-idempotent-pipelines-safe-reruns.md)
- [Late-arriving data and how to handle it](etl-0005-late-arriving-data.md)
- [Airflow basics: DAG, task, operator, sensor and scheduler](../orchestration/orc-0001-airflow-dag-task-operator-sensor-scheduler.md)
- [Dependencies, retries, SLAs and failure alerts in an orchestrator](../orchestration/orc-0002-dependencies-retries-slas-alerts.md)

---

**Darunz** · Darun N · Chennai
