---
id: etl-0004
title: Idempotent pipelines and safe reruns
topic: etl-elt-pipelines/idempotency
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, scenario]
platforms: [generic-sql, delta-lake, spark, airflow]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Idempotent pipelines and safe reruns

## Question

What does it mean for a pipeline to be idempotent? How do you design a daily job so that it can be rerun safely after a failure?

## 30-second answer

A pipeline is idempotent when running it once or many times for the same input gives the same final result in the target. Reruns happen all the time: retries, manual reruns after a fix, backfills. I make jobs idempotent by driving them from the run date passed in by the scheduler, not the current time, and by writing in a replace style: overwrite the partition for that date, or `MERGE` on a key. Plain appends are the usual cause of duplicates. Each write should also be atomic, so a half-finished run leaves nothing behind.

## Full answer

**Why it matters.** An orchestrator retries a failed task. A support engineer reruns yesterday's load after fixing a bug. A backfill replays a year. If any of these doubles the numbers, the pipeline is not safe to operate.

**Design rules:**

1. **Parameterize by the logical date.** The job for 13 December reads 13 December's data, whatever day it actually runs. Never filter on `current_date - 1`.
2. **Write in a replace style.**
   - Partition overwrite: delete the rows for the run date and insert them again, in one transaction.
   - Upsert: `MERGE` on a natural key, with values set to absolute amounts.
   - Insert only if the key is not already there, for append-only event tables.
3. **Keep transforms deterministic.** No random values, no `current_timestamp()` in business columns, and a stable tie-breaker when you pick one row out of many.
4. **Commit atomically.** Write to a staging table and swap, or use a table format with transactions such as Delta Lake. Move any watermark in the same transaction as the data.
5. **Guard side effects.** Emails, API calls and file moves are not undone by a rerun. Record that they were done, keyed by run date, and check before doing them again.
6. **Add a safety net.** A primary key or a uniqueness test catches the duplicates that slip through.

**Append vs delete-and-insert, run twice.** Tested with Python's built-in `sqlite3`:

```sql
CREATE TABLE payments (txn_id TEXT, txn_date TEXT, city TEXT, amount_inr INTEGER);
INSERT INTO payments VALUES
 ('U1', '2026-12-13', 'Chennai',   500),
 ('U2', '2026-12-13', 'Chennai',   300),
 ('U3', '2026-12-13', 'Bengaluru', 700),
 ('U4', '2026-12-14', 'Chennai',   250);

CREATE TABLE daily_city_sales (
    sales_date TEXT, city TEXT, total_inr INTEGER, txn_count INTEGER,
    PRIMARY KEY (sales_date, city)
);

-- idempotent load for one run date; run both statements in one transaction
DELETE FROM daily_city_sales WHERE sales_date = :run_date;

INSERT INTO daily_city_sales (sales_date, city, total_inr, txn_count)
SELECT txn_date, city, SUM(amount_inr), COUNT(*)
FROM payments
WHERE txn_date = :run_date
GROUP BY txn_date, city;
```

Now take a copy of the target with no primary key, and load it with only the `INSERT ... SELECT` (no delete). Run twice for `2026-12-13`, it holds every row twice. (On the table above, the primary key would make the second plain insert fail instead, which is the safety net from rule 6.)

| sales_date | city | total_inr | txn_count |
|---|---|---|---|
| 2026-12-13 | Bengaluru | 700 | 1 |
| 2026-12-13 | Bengaluru | 700 | 1 |
| 2026-12-13 | Chennai | 800 | 2 |
| 2026-12-13 | Chennai | 800 | 2 |

With delete-and-insert run twice, the result is the same as running it once:

| sales_date | city | total_inr | txn_count |
|---|---|---|---|
| 2026-12-13 | Bengaluru | 700 | 1 |
| 2026-12-13 | Chennai | 800 | 2 |

**The same idea on Delta Lake with PySpark.** `replaceWhere` overwrites only the rows that match the condition, atomically:

```python
(daily_df.write
    .format("delta")
    .mode("overwrite")
    .option("replaceWhere", f"sales_date = '{run_date}'")
    .saveAsTable("gold.daily_city_sales"))
```

## Follow-ups they ask

- **Is `MERGE` always idempotent?** Only if the source is deduplicated on the merge key and the update sets absolute values. `SET total = total + src.amount` adds the amount again on every rerun.
- **How do you make an append-only event load idempotent?** Give every event a unique ID and insert only IDs that are not already in the target, or `MERGE` with only a `WHEN NOT MATCHED THEN INSERT` clause.
- **Is idempotent the same as exactly-once?** No. Idempotency is a property of the write. It is the tool that turns at-least-once delivery into an exactly-once result.
- **What about the Airflow side?** Use the templated logical date, such as `{{ ds }}`, as the job's parameter so a retry or a backfill run passes the same date again.

## Common mistakes

- Filtering on today's date inside the job, so a rerun tomorrow loads the wrong day.
- Running the delete and the insert in separate transactions, so a failure in between leaves the day empty.
- Deleting by load date while the data is keyed by event date, which removes or keeps the wrong rows.

## Related questions

- [Backfill a year of history without breaking the daily job](etl-0006-backfill-a-year-without-breaking-daily-job.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Dependencies, retries, SLAs and failure alerts in an orchestrator](../orchestration/orc-0002-dependencies-retries-slas-alerts.md)

---

**Darunz** · Darun N · Chennai
