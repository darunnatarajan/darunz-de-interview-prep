---
id: sql-0017
title: Fill missing dates with a date spine so zero-sales days show 0
topic: sql/date-spine
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, scenario]
platforms: [generic-sql, postgres, sql-server, mysql, spark, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Fill missing dates with a date spine so zero-sales days show 0

## Question

A `sales` table has `order_id`, `sale_date`, `store` and `amount`. A daily revenue report built with `GROUP BY sale_date` skips the days when nothing was sold, so the chart jumps from 2 December to 5 December. Write a query that returns every date in the range, with 0 orders and 0 revenue on days with no sales. Do it with a recursive CTE.

## 30-second answer

`GROUP BY` can only return dates that exist in the data. So I first build a date spine: one row per calendar day from the first date to the last. A recursive CTE does that, starting at the minimum date and adding one day each round until it reaches the maximum. I aggregate the sales per day separately, then `LEFT JOIN` the daily totals to the spine and wrap the measures in `COALESCE(..., 0)`. Every day appears, and empty days show 0.

## Full answer

Sample data for the Chennai store (INR):

| order_id | sale_date | store | amount |
|---|---|---|---|
| 1 | 2026-12-01 | Chennai | 1200 |
| 2 | 2026-12-01 | Chennai | 800 |
| 3 | 2026-12-02 | Chennai | 1500 |
| 4 | 2026-12-05 | Chennai | 700 |
| 5 | 2026-12-05 | Chennai | 300 |
| 6 | 2026-12-07 | Chennai | 2500 |

A plain `GROUP BY sale_date` returns only 4 rows: 1, 2, 5 and 7 December. The 3rd, 4th and 6th are missing.

**The query (SQLite syntax, tested)**

```sql
WITH RECURSIVE spine(day) AS (
    SELECT MIN(sale_date) FROM sales
    UNION ALL
    SELECT date(day, '+1 day')
    FROM spine
    WHERE day < (SELECT MAX(sale_date) FROM sales)
),
daily AS (
    SELECT sale_date, SUM(amount) AS revenue, COUNT(*) AS orders
    FROM sales
    GROUP BY sale_date
)
SELECT s.day,
       COALESCE(d.orders, 0)  AS orders,
       COALESCE(d.revenue, 0) AS revenue
FROM spine s
LEFT JOIN daily d ON d.sale_date = s.day
ORDER BY s.day;
```

Output (SQLite):

| day | orders | revenue |
|---|---|---|
| 2026-12-01 | 2 | 2000 |
| 2026-12-02 | 1 | 1500 |
| 2026-12-03 | 0 | 0 |
| 2026-12-04 | 0 | 0 |
| 2026-12-05 | 2 | 1000 |
| 2026-12-06 | 0 | 0 |
| 2026-12-07 | 1 | 2500 |

How it works:

1. The anchor of `spine` returns the first date, 2026-12-01.
2. Each round adds one day to the row from the round before, while that row is earlier than the last sale date.
3. It stops after 2026-12-07, so the spine has 7 rows.
4. `daily` collapses the sales to one row per date. Doing this before the join keeps the join one-to-one.
5. The `LEFT JOIN` keeps every spine row. Days with no sales get NULLs, and `COALESCE` turns them into 0.

**Why this matters beyond charts.** A moving average over "the last 3 rows" is only a 3-day average if every day has a row. With the spine, the 3-day average on 4 December is 500.0 (2026-12-02 to 12-04: 1500, 0, 0). Without the spine, the 3 rows ending on 5 December are 1, 2 and 5 December, which is a 5-day span, not 3. Also, the average daily revenue over the week is 7000 / 7 = 1000 with the spine, but 1750 if you average only the 4 days that had sales.

**The same spine in other engines (not run here)**

PostgreSQL has `generate_series`, so no recursion is needed:

```sql
SELECT d::date AS day
FROM generate_series(DATE '2026-12-01', DATE '2026-12-07', INTERVAL '1 day') AS g(d);
```

SQL Server uses plain `WITH` and `DATEADD`, and stops at 100 levels unless you raise the limit:

```sql
WITH spine AS (
    SELECT CAST('2026-12-01' AS DATE) AS day
    UNION ALL
    SELECT DATEADD(DAY, 1, day) FROM spine WHERE day < '2026-12-07'
)
SELECT day FROM spine
OPTION (MAXRECURSION 1000);
```

Spark SQL and Databricks build it with `sequence` and `explode`:

```sql
SELECT explode(sequence(DATE'2026-12-01', DATE'2026-12-07', INTERVAL 1 DAY)) AS day;
```

MySQL 8 uses `WITH RECURSIVE` with `day + INTERVAL 1 DAY`. Snowflake usually uses `TABLE(GENERATOR(ROWCOUNT => n))` with `DATEADD` and `ROW_NUMBER`.

In a real warehouse you rarely build the spine in every query. You keep a `dim_date` table with one row per day for many years, plus columns like weekday, month, fiscal quarter and holiday flag, and join to it.

## Follow-ups they ask

- **Now do it for every store, so each store has every day.** `CROSS JOIN` the spine with the list of stores to get every store and day pair, then `LEFT JOIN` the daily totals on both store and date.
- **The range should be the whole month, not just first to last sale.** Hard-code or pass the start and end dates into the anchor and the stop condition instead of `MIN` and `MAX`. Otherwise a month that starts with no sales still skips its first days.
- **Why aggregate before the join?** If you join raw sales to the spine and then aggregate, it still works for one table. But with a second fact table, such as returns, joining raw rows multiplies them and inflates the totals. Aggregating each fact to the day first keeps every join one row to one row.
- **Should missing days be 0 or NULL?** It depends on the meaning. For sales, no orders means 0. For a sensor reading, a missing day is unknown, and 0 would be a lie. Ask before you fill.
- **Is a recursive CTE slow for 10 years of dates?** About 3,650 rows is tiny. But check the engine limit, such as SQL Server's default of 100 levels, and prefer a permanent date table for production.

## Common mistakes

- Joining from the sales table to the spine (`sales LEFT JOIN spine`), which keeps only sale days again. The spine must be on the left.
- Putting a filter on the sales side in `WHERE`, such as `WHERE d.store = 'Chennai'`, which removes the NULL rows and undoes the `LEFT JOIN`. Put it in the `ON` clause or inside `daily`.
- Forgetting `COALESCE`, so the report shows blanks instead of 0.
- Comparing a date to a timestamp, so `2026-12-05 14:30` never matches the spine day `2026-12-05`. Cast to a date first.

## Related questions

- [Employee and manager hierarchy with a recursive CTE](sql-0011-recursive-cte-employee-hierarchy.md)
- [Running total and 7-day moving average of daily sales](sql-0005-running-total-and-moving-average.md)
- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)
- [Longest streak of consecutive login days per user](sql-0002-longest-consecutive-login-streak.md)

---

**Darunz** · Darun N · Chennai
