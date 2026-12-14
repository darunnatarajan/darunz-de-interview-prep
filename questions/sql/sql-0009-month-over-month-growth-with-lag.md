---
id: sql-0009
title: Month-over-month revenue growth with LAG
topic: sql/window-functions
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment]
platforms: [generic-sql, postgres, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Month-over-month revenue growth with LAG

## Question

An `orders` table has `order_id`, `order_date` and `amount` in INR. Write a query that shows total revenue per month, the previous month's revenue, and the month-over-month growth as a percentage.

## 30-second answer

First I aggregate the orders to one row per month. Then I use `LAG(revenue) OVER (ORDER BY month)` to bring the previous month's revenue onto the current row. Growth is `(revenue - previous) * 100.0 / previous`. I multiply by `100.0` so the division is not integer division, and I wrap the divisor in `NULLIF(previous, 0)` so a zero month does not cause a divide-by-zero error. The first month has no previous month, so its growth is NULL.

## Full answer

Sample data:

| order_id | order_date | amount |
|---|---|---|
| 1 | 2026-07-03 | 50000 |
| 2 | 2026-07-19 | 70000 |
| 3 | 2026-08-05 | 90000 |
| 4 | 2026-08-22 | 45000 |
| 5 | 2026-09-10 | 108000 |
| 6 | 2026-10-02 | 75000 |
| 7 | 2026-10-28 | 65000 |

SQLite version (SQLite uses `strftime` to get the month):

```sql
WITH monthly AS (
    SELECT strftime('%Y-%m', order_date) AS month,
           SUM(amount)                   AS revenue
    FROM orders
    GROUP BY strftime('%Y-%m', order_date)
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 2) AS mom_growth_pct
FROM monthly
ORDER BY month;
```

Output:

| month | revenue | prev_revenue | mom_growth_pct |
|---|---|---|---|
| 2026-07 | 120000 | NULL | NULL |
| 2026-08 | 135000 | 120000 | 12.5 |
| 2026-09 | 108000 | 135000 | -20.0 |
| 2026-10 | 140000 | 108000 | 29.63 |

How to get the month in other engines:

| Engine | Month expression |
|---|---|
| PostgreSQL, Snowflake, Databricks | `DATE_TRUNC('month', order_date)` |
| SQL Server | `DATEFROMPARTS(YEAR(order_date), MONTH(order_date), 1)` |
| MySQL | `DATE_FORMAT(order_date, '%Y-%m-01')` |

**The integer division trap.** Without `100.0`, an engine that does integer division (SQLite, PostgreSQL and SQL Server do, for two integers) drops the decimals:

```sql
(revenue - LAG(revenue) OVER (ORDER BY month)) * 100
    / LAG(revenue) OVER (ORDER BY month) AS int_pct
```

| month | revenue | int_pct |
|---|---|---|
| 2026-07 | 120000 | NULL |
| 2026-08 | 135000 | 12 |
| 2026-09 | 108000 | -20 |
| 2026-10 | 140000 | 29 |

12.5 became 12 and 29.63 became 29.

**The missing month trap.** `LAG` returns the previous row, not the previous calendar month. If September had no orders at all, the September row would not exist, and October would be compared with August:

| month | revenue | prev_revenue | mom_growth_pct |
|---|---|---|---|
| 2026-07 | 120000 | NULL | NULL |
| 2026-08 | 135000 | 120000 | 12.5 |
| 2026-10 | 140000 | 135000 | 3.7 |

The fix is to build a list of all months and `LEFT JOIN` the revenue to it. Here with a recursive CTE, using the same data without September:

```sql
WITH RECURSIVE months(month_start) AS (
    SELECT '2026-07-01'
    UNION ALL
    SELECT date(month_start, '+1 month') FROM months WHERE month_start < '2026-10-01'
),
monthly AS (
    SELECT strftime('%Y-%m', order_date) AS month, SUM(amount) AS revenue
    FROM orders GROUP BY strftime('%Y-%m', order_date)
),
filled AS (
    SELECT strftime('%Y-%m', m.month_start) AS month,
           COALESCE(s.revenue, 0)          AS revenue
    FROM months m
    LEFT JOIN monthly s ON s.month = strftime('%Y-%m', m.month_start)
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 2) AS mom_growth_pct
FROM filled
ORDER BY month;
```

| month | revenue | prev_revenue | mom_growth_pct |
|---|---|---|---|
| 2026-07 | 120000 | NULL | NULL |
| 2026-08 | 135000 | 120000 | 12.5 |
| 2026-09 | 0 | 135000 | -100.0 |
| 2026-10 | 140000 | 0 | NULL |

Now September shows a 100% drop, and October's growth is NULL because growth from zero is not defined. That is the honest answer, and `NULLIF` stopped a divide-by-zero error.

## Follow-ups they ask

- **Year-over-year growth for the same month.** Use `LAG(revenue, 12)` on a gap-free monthly series, or join each month to the same month of the previous year.
- **Growth per city.** Group by city and month, then `LAG(revenue) OVER (PARTITION BY city ORDER BY month)`.
- **What is LEAD?** The mirror of `LAG`. It reads the next row instead of the previous one.
- **Can LAG return something other than NULL for the first row?** Yes, the third argument is a default, for example `LAG(revenue, 1, 0)`.

## Common mistakes

- Integer division that cuts off the decimals.
- No guard against a zero previous month.
- Assuming the previous row is the previous month when months can be missing.
- Grouping by month number only, which merges January 2025 with January 2026.

## Related questions

- [Running total and 7-day moving average of daily sales](sql-0005-running-total-and-moving-average.md)
- [Pivot rows into columns with conditional aggregation](sql-0012-pivot-rows-to-columns.md)
- [Employee and manager hierarchy with a recursive CTE](sql-0011-recursive-cte-employee-hierarchy.md)

---

**Darunz** · Darun N · Chennai
