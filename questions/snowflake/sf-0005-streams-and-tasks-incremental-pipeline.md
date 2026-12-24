---
id: sf-0005
title: Streams and Tasks for incremental pipelines in Snowflake
topic: snowflake/streams-tasks
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, snowflake-developer, analytics-engineer]
rounds: [scenario, sql-live, system-design]
platforms: [snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Streams and Tasks for incremental pipelines in Snowflake

## Question

Snowpipe loads food delivery orders into a raw landing table all day. Each order can arrive many times as its status changes (placed, picked up, delivered, cancelled). Build an incremental pipeline inside Snowflake that keeps a clean `orders` table with the latest status per order, without reprocessing the whole landing table. Explain how Streams and Tasks work, and write the SQL.

## 30-second answer

A stream on a table tracks the changes made since the last time the stream was consumed. It does not copy data; it stores an offset and uses table versions to return only the new rows, with metadata columns that say whether each row was an insert or a delete. A task runs SQL on a schedule or when a condition is true. I create an append-only stream on the landing table and a task that runs every few minutes only when `SYSTEM$STREAM_HAS_DATA` is true. The task does a `MERGE` from the stream into `orders`, keeping the latest event per order. The `MERGE` consumes the stream, so the offset moves forward only if the transaction commits, which makes the pipeline safe to rerun.

## Full answer

**Streams**

- A stream is an object on a table (or view, dynamic table and some other objects). It remembers an offset, a point in the table's version history.
- Selecting from it returns the rows changed between that offset and now, plus three metadata columns:
  - `METADATA$ACTION`: `INSERT` or `DELETE`.
  - `METADATA$ISUPDATE`: `TRUE` when the row is half of an update, which appears as a `DELETE` and `INSERT` pair.
  - `METADATA$ROW_ID`: a stable id for the row.
- Types: **standard** (inserts, updates, deletes), **append-only** (inserts only, cheaper, ideal for landing tables), and **insert-only** (for external tables and some externally managed tables).
- The offset moves only when the stream is read inside a DML statement that commits, such as `INSERT ... SELECT FROM stream` or `MERGE ... USING stream`. A plain `SELECT` does not move it.
- All rows in the stream are consumed by that DML, even the ones your `WHERE` filtered out.

**Tasks**

- A task runs one SQL statement or a stored procedure call.
- Compute is either a warehouse you name, or serverless if you leave out `WAREHOUSE`.
- `SCHEDULE` is an interval (for example `'5 MINUTES'`) or a cron expression with a time zone.
- `WHEN SYSTEM$STREAM_HAS_DATA('...')` skips the run when there is nothing to do.
- Tasks can be chained into a task graph with `AFTER`. Only the root task has a schedule.
- New tasks are created suspended. You must `ALTER TASK ... RESUME`.
- Only one run of a given scheduled task happens at a time. If a run is still going, the next scheduled time is skipped.

**The pipeline**

```sql
-- landing table filled by Snowpipe
CREATE TABLE IF NOT EXISTS raw.order_events (
  order_id      STRING,
  customer_id   STRING,
  restaurant_id STRING,
  city          STRING,
  amount_inr    NUMBER(10,2),
  status        STRING,
  event_ts      TIMESTAMP_NTZ
);

-- clean target table
CREATE TABLE IF NOT EXISTS core.orders (
  order_id      STRING,
  customer_id   STRING,
  restaurant_id STRING,
  city          STRING,
  amount_inr    NUMBER(10,2),
  status        STRING,
  last_event_ts TIMESTAMP_NTZ,
  updated_at    TIMESTAMP_NTZ
);

-- 1. stream: the landing table only gets inserts
CREATE OR REPLACE STREAM raw.order_events_stream
  ON TABLE raw.order_events
  APPEND_ONLY = TRUE;

-- 2. task: every 5 minutes, only when new rows exist
CREATE OR REPLACE TASK core.merge_orders_task
  WAREHOUSE = transform_wh
  SCHEDULE = '5 MINUTES'
WHEN SYSTEM$STREAM_HAS_DATA('raw.order_events_stream')
AS
MERGE INTO core.orders t
USING (
  SELECT order_id, customer_id, restaurant_id, city, amount_inr, status, event_ts
  FROM raw.order_events_stream
  QUALIFY ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY event_ts DESC) = 1
) s
ON t.order_id = s.order_id
WHEN MATCHED AND s.event_ts > t.last_event_ts THEN UPDATE SET
  t.status        = s.status,
  t.amount_inr    = s.amount_inr,
  t.last_event_ts = s.event_ts,
  t.updated_at    = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN INSERT
  (order_id, customer_id, restaurant_id, city, amount_inr, status, last_event_ts, updated_at)
VALUES
  (s.order_id, s.customer_id, s.restaurant_id, s.city, s.amount_inr, s.status, s.event_ts, CURRENT_TIMESTAMP());

-- 3. start it
ALTER TASK core.merge_orders_task RESUME;

-- test one run by hand
EXECUTE TASK core.merge_orders_task;
```

This SQL was not run here. Why each part matters:

- `QUALIFY ROW_NUMBER() ... = 1` keeps only the latest event per order in this batch, so `MERGE` never sees two source rows for one target row (which would fail or be non-deterministic).
- `s.event_ts > t.last_event_ts` protects against a late, older event overwriting a newer status.
- If the `MERGE` fails, the transaction rolls back and the stream offset does not move. The next run sees the same rows again. That is what makes it idempotent.

**Adding a second step with a task graph**

```sql
CREATE OR REPLACE TASK core.refresh_city_daily
  WAREHOUSE = transform_wh
  AFTER core.merge_orders_task
AS
INSERT OVERWRITE INTO mart.city_daily_sales
SELECT city, DATE(last_event_ts) AS order_day, SUM(amount_inr) AS gmv_inr, COUNT(*) AS orders
FROM core.orders
WHERE status = 'delivered'
GROUP BY city, DATE(last_event_ts);

-- resume child tasks before the root, or use SYSTEM$TASK_DEPENDENTS_ENABLE on the root
ALTER TASK core.refresh_city_daily RESUME;
```

**Staleness.** A stream goes stale if it is not consumed within the source table's data retention period. Snowflake can extend retention for an unconsumed stream up to `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 days by default). A stale stream must be recreated, and you must backfill the gap. `SHOW STREAMS` shows a `stale_after` time to monitor.

**Monitoring**

```sql
SELECT name, state, scheduled_time, completed_time, error_message
FROM TABLE(information_schema.task_history(task_name => 'MERGE_ORDERS_TASK'))
ORDER BY scheduled_time DESC
LIMIT 20;
```

Docs: [Introduction to streams](https://docs.snowflake.com/en/user-guide/streams-intro), [Introduction to tasks](https://docs.snowflake.com/en/user-guide/tasks-intro)

## Follow-ups they ask

- **Two tasks read the same stream. What happens?** The first one to consume it moves the offset, and the second sees nothing. Give each consumer its own stream on the same table.
- **Serverless task or warehouse task?** Serverless suits small, regular jobs and saves you from keeping a warehouse awake. A named warehouse suits heavy jobs or when an already running warehouse has spare capacity.
- **How is this different from dynamic tables?** A dynamic table is declarative: you write the `SELECT` and a target lag, and Snowflake decides how to refresh it. Streams and Tasks give full control, for example custom `MERGE` logic, deletes and calls to procedures.
- **How do you capture deletes from a source table?** Use a standard stream, not append-only. Rows with `METADATA$ACTION = 'DELETE'` and `METADATA$ISUPDATE = FALSE` are real deletes.
- **The task shows SKIPPED. Is that an error?** No. It means the `WHEN` condition was false (no new data) or the previous run was still running.

## Common mistakes

- Forgetting `ALTER TASK ... RESUME`, so the task never runs.
- Not deduplicating the stream before `MERGE`, so one order matches many source rows.
- Running a `SELECT` on the stream to "consume" it. Only committed DML moves the offset.
- Pointing two different pipelines at one stream.
- Letting a stream go stale over a long holiday with a 1-day retention, then losing changes.

## Related questions

- [Load data into Snowflake with stages, COPY INTO, Snowpipe and file formats](sf-0004-stages-copy-into-snowpipe-file-formats.md)
- [Change data capture: log-based vs query-based vs triggers](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
