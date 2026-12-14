---
id: sql-0002
title: Longest streak of consecutive login days per user
topic: sql/gaps-and-islands
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, analytics-engineer]
rounds: [sql-live]
platforms: [generic-sql, postgres, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Longest streak of consecutive login days per user

## Question

A `logins` table has one row per login, with `user_id` and `login_date`. A user can log in several times a day. Find each user's streaks of consecutive login days, and the longest streak per user.

## 30-second answer

This is a gaps-and-islands problem. First I reduce the data to one row per user per day. Then I subtract a `ROW_NUMBER()` (ordered by date, per user) from the date. For consecutive days, the date and the row number both go up by one, so the difference stays the same. That difference is a group key: I group by user and key to get each streak's start, end and length, then take the maximum per user.

## Full answer

Sample data:

| user_id | login_date |
|---|---|
| 101 | 2026-11-01 |
| 101 | 2026-11-02 |
| 101 | 2026-11-02 |
| 101 | 2026-11-03 |
| 101 | 2026-11-05 |
| 101 | 2026-11-06 |
| 102 | 2026-11-01 |
| 102 | 2026-11-03 |
| 102 | 2026-11-04 |

PostgreSQL version:

```sql
WITH daily AS (
    SELECT DISTINCT user_id, login_date
    FROM logins
),
grouped AS (
    SELECT user_id,
           login_date,
           login_date - CAST(ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS INT) AS grp_key
    FROM daily
),
streaks AS (
    SELECT user_id,
           MIN(login_date) AS streak_start,
           MAX(login_date) AS streak_end,
           COUNT(*)        AS streak_days
    FROM grouped
    GROUP BY user_id, grp_key
)
SELECT user_id, streak_start, streak_end, streak_days
FROM streaks
ORDER BY user_id, streak_start;
```

Output:

| user_id | streak_start | streak_end | streak_days |
|---|---|---|---|
| 101 | 2026-11-01 | 2026-11-03 | 3 |
| 101 | 2026-11-05 | 2026-11-06 | 2 |
| 102 | 2026-11-01 | 2026-11-01 | 1 |
| 102 | 2026-11-03 | 2026-11-04 | 2 |

For the longest streak per user, add `SELECT user_id, MAX(streak_days) FROM streaks GROUP BY user_id`, or rank the streaks with `ROW_NUMBER() ... ORDER BY streak_days DESC` if you also need the dates.

The date arithmetic differs by engine:

| Engine | Expression for the group key |
|---|---|
| PostgreSQL | `login_date - CAST(rn AS INT)` |
| Spark SQL / Databricks | `date_sub(login_date, rn)` |
| Snowflake | `DATEADD(day, -rn, login_date)` |
| SQL Server | `DATEADD(day, -rn, login_date)` |

## Follow-ups they ask

- **Why the DISTINCT first?** Two logins on the same day would get two row numbers, which breaks the key for every later day.
- **Users with a streak of at least 7 days.** Filter `streak_days >= 7`.
- **Do it with LAG instead.** Mark a new streak where the gap from the previous date is more than one day, then a running `SUM` of those marks gives the group key.
- **Very large data in Spark.** The same pattern works in PySpark with a window partitioned by user; skewed users with huge histories may need salting or pre-aggregation.

## Common mistakes

- Skipping the de-duplication to one row per day.
- Using `RANK` or `DENSE_RANK` on the raw rows, which repeats numbers for duplicates.
- Ordering by a timestamp instead of a date, which makes the difference shift within a day.

## Related questions

- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
