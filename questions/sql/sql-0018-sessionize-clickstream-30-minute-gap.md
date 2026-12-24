---
id: sql-0018
title: Sessionize clickstream events with a 30-minute inactivity gap
topic: sql/sessionization
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, analytics-engineer, big-data-engineer]
rounds: [sql-live, pyspark, scenario]
platforms: [generic-sql, postgres, spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Sessionize clickstream events with a 30-minute inactivity gap

## Question

An `events` table from a shopping app has `user_id`, `event_time` and `page`. A session ends when a user is inactive for more than 30 minutes, and their next event starts a new session. Assign a session number to every event, then return one row per session with its start time, end time, number of events and duration in minutes.

## 30-second answer

This is a gaps-and-islands problem. For each event I use `LAG(event_time)` over the user's events to get the previous event time. If there is no previous event, or the gap is more than 30 minutes, I mark the row as a session start with a 1, otherwise 0. A running `SUM` of that flag per user, ordered by time, gives the session number, because it goes up by one at every session start. Then I `GROUP BY user_id, session_no` to get start, end, count and duration.

## Full answer

Sample data:

| user_id | event_time | page |
|---|---|---|
| 101 | 2026-12-20 10:00:00 | home |
| 101 | 2026-12-20 10:05:00 | search |
| 101 | 2026-12-20 10:20:00 | product |
| 101 | 2026-12-20 11:10:00 | home |
| 101 | 2026-12-20 11:25:00 | cart |
| 101 | 2026-12-20 11:55:00 | checkout |
| 202 | 2026-12-20 09:00:00 | home |
| 202 | 2026-12-20 09:45:00 | offers |
| 202 | 2026-12-20 09:50:00 | product |

User 101 is idle for 50 minutes between 10:20 and 11:10, so a new session starts at 11:10. The gap from 11:25 to 11:55 is exactly 30 minutes, which is not "more than 30", so checkout stays in the same session. User 202 has a 45-minute gap after 09:00.

**Step 1 and 2: flag session starts and number the sessions (SQLite syntax, tested)**

```sql
WITH flagged AS (
    SELECT user_id,
           event_time,
           page,
           LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) AS prev_time
    FROM events
),
marked AS (
    SELECT *,
           CASE
               WHEN prev_time IS NULL THEN 1
               WHEN strftime('%s', event_time) - strftime('%s', prev_time) > 30 * 60 THEN 1
               ELSE 0
           END AS is_new_session
    FROM flagged
)
SELECT user_id,
       event_time,
       page,
       is_new_session,
       SUM(is_new_session) OVER (PARTITION BY user_id ORDER BY event_time
                                 ROWS UNBOUNDED PRECEDING) AS session_no
FROM marked
ORDER BY user_id, event_time;
```

Output (SQLite):

| user_id | event_time | page | is_new_session | session_no |
|---|---|---|---|---|
| 101 | 2026-12-20 10:00:00 | home | 1 | 1 |
| 101 | 2026-12-20 10:05:00 | search | 0 | 1 |
| 101 | 2026-12-20 10:20:00 | product | 0 | 1 |
| 101 | 2026-12-20 11:10:00 | home | 1 | 2 |
| 101 | 2026-12-20 11:25:00 | cart | 0 | 2 |
| 101 | 2026-12-20 11:55:00 | checkout | 0 | 2 |
| 202 | 2026-12-20 09:00:00 | home | 1 | 1 |
| 202 | 2026-12-20 09:45:00 | offers | 1 | 2 |
| 202 | 2026-12-20 09:50:00 | product | 0 | 2 |

`strftime('%s', ...)` turns the timestamp into whole seconds since 1970, so the gap is an exact integer and 30 minutes is `30 * 60` seconds.

**Step 3: one row per session**

```sql
WITH flagged AS (
    SELECT user_id, event_time, page,
           LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) AS prev_time
    FROM events
),
marked AS (
    SELECT *,
           CASE
               WHEN prev_time IS NULL THEN 1
               WHEN strftime('%s', event_time) - strftime('%s', prev_time) > 30 * 60 THEN 1
               ELSE 0
           END AS is_new_session
    FROM flagged
),
sessions AS (
    SELECT *,
           SUM(is_new_session) OVER (PARTITION BY user_id ORDER BY event_time
                                     ROWS UNBOUNDED PRECEDING) AS session_no
    FROM marked
)
SELECT user_id,
       session_no,
       MIN(event_time) AS session_start,
       MAX(event_time) AS session_end,
       COUNT(*)        AS events,
       (strftime('%s', MAX(event_time)) - strftime('%s', MIN(event_time))) / 60 AS minutes
FROM sessions
GROUP BY user_id, session_no
ORDER BY user_id, session_no;
```

Output (SQLite):

| user_id | session_no | session_start | session_end | events | minutes |
|---|---|---|---|---|---|
| 101 | 1 | 2026-12-20 10:00:00 | 2026-12-20 10:20:00 | 3 | 20 |
| 101 | 2 | 2026-12-20 11:10:00 | 2026-12-20 11:55:00 | 3 | 45 |
| 202 | 1 | 2026-12-20 09:00:00 | 2026-12-20 09:00:00 | 1 | 0 |
| 202 | 2 | 2026-12-20 09:45:00 | 2026-12-20 09:50:00 | 2 | 5 |

A session with one event has a duration of 0. That is normal; analytics tools often call these bounces.

**A real trap found while testing this.** A first version used `(julianday(event_time) - julianday(prev_time)) * 24 * 60 > 30`. In SQLite that returned 30.000000223517418 for the 11:25 to 11:55 gap, so checkout was wrongly put in a new session. Floating point day fractions are not exact. Compare gaps in whole seconds, or with a proper interval type.

**The gap check in other engines (not run here)**

| Engine | Gap condition |
|---|---|
| PostgreSQL | `event_time - prev_time > INTERVAL '30 minutes'` |
| Spark SQL, Databricks | `unix_timestamp(event_time) - unix_timestamp(prev_time) > 1800` |
| SQL Server | `DATEDIFF(SECOND, prev_time, event_time) > 1800` |
| Snowflake | `DATEDIFF('second', prev_time, event_time) > 1800` |

In PySpark the same logic is `F.lag` over `Window.partitionBy("user_id").orderBy("event_time")`, a `when` for the flag, and `F.sum(...).over(w.rowsBetween(Window.unboundedPreceding, 0))`. Spark 3.2 and later also has `session_window("event_time", "30 minutes")` for use in `groupBy`, which works in batch and in Structured Streaming.

## Follow-ups they ask

- **Make a session id that is unique across users.** Concatenate, for example `user_id || '-' || session_no`, or hash the user id with the session start time.
- **Also end a session at midnight, like some analytics tools do.** Add a condition to the flag: start a new session when `date(event_time) <> date(prev_time)`.
- **Two events have the same timestamp. Does it break?** The gap is 0, so they stay in one session. But `ORDER BY event_time` alone is not deterministic for ties, so add a tie-breaker like an event id if the order of pages matters.
- **This runs daily on billions of events. A session crosses midnight. How do you handle it?** Process each day with a lookback, for example the last hour of the previous day, or carry each user's last event time in a state table, so the session is not split by the batch boundary.
- **Why `ROWS UNBOUNDED PRECEDING` and not the default frame?** With `ORDER BY`, the default frame is `RANGE`, which treats rows with the same timestamp as one group and can give them a sum that includes rows after them. `ROWS` counts strictly row by row and is also cheaper in many engines.

## Common mistakes

- Forgetting `PARTITION BY user_id` in `LAG`, so one user's gap is measured against another user's event.
- Not treating the first event (`prev_time IS NULL`) as a session start, which leaves the first session numbered 0 or NULL.
- Using `>=` instead of `>` without checking the rule, which changes the result exactly at 30 minutes.
- Measuring the gap with floating point day fractions, as shown above.
- Subtracting timestamp strings directly, which gives nonsense in engines that do not convert them.

## Related questions

- [Longest streak of consecutive login days per user](sql-0002-longest-consecutive-login-streak.md)
- [Running total and 7-day moving average of daily sales](sql-0005-running-total-and-moving-average.md)
- [Month-over-month revenue growth with LAG](sql-0009-month-over-month-growth-with-lag.md)
- [Dedupe keeping the latest record per key with a window](../spark-pyspark/sp-0010-dedupe-latest-record-per-key-window.md)

---

**Darunz** · Darun N · Chennai
