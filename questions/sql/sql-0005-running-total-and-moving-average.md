---
id: sql-0005
title: Running total and 7-day moving average of daily sales
topic: sql/window-functions
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment]
platforms: [generic-sql, postgres]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Running total and 7-day moving average of daily sales

## Question

A `daily_sales` table has one row per day with `sale_date` and `revenue` in INR. Write a query that shows, for every day, the running total of revenue so far and the 7-day moving average. Some days have no sales and no row. How does that change your answer?

## 30-second answer

Both are window functions over rows ordered by date. The running total is `SUM(revenue)` with a frame from `UNBOUNDED PRECEDING` to `CURRENT ROW`. The moving average is `AVG(revenue)` with a frame of `6 PRECEDING` to `CURRENT ROW`. I write the frame out, because the default frame can surprise you on ties. If days are missing, a `ROWS` frame counts rows, not days, so I either fill the missing dates with a calendar table or use a `RANGE` frame on the date.

## Full answer

Sample data. December 9 has no row.

| sale_date | revenue |
|---|---|
| 2026-12-01 | 12000 |
| 2026-12-02 | 15000 |
| 2026-12-03 | 9000 |
| 2026-12-04 | 18000 |
| 2026-12-05 | 21000 |
| 2026-12-06 | 25000 |
| 2026-12-07 | 14000 |
| 2026-12-08 | 16000 |
| 2026-12-10 | 20000 |
| 2026-12-11 | 11000 |

**Version 1: frames counted in rows.**

```sql
SELECT sale_date,
       revenue,
       SUM(revenue) OVER (ORDER BY sale_date
                          ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       ROUND(AVG(revenue) OVER (ORDER BY sale_date
                                ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS moving_avg_7_rows,
       COUNT(*) OVER (ORDER BY sale_date
                      ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rows_in_window
FROM daily_sales
ORDER BY sale_date;
```

Output (SQLite):

| sale_date | revenue | running_total | moving_avg_7_rows | rows_in_window |
|---|---|---|---|---|
| 2026-12-01 | 12000 | 12000 | 12000.0 | 1 |
| 2026-12-02 | 15000 | 27000 | 13500.0 | 2 |
| 2026-12-03 | 9000 | 36000 | 12000.0 | 3 |
| 2026-12-04 | 18000 | 54000 | 13500.0 | 4 |
| 2026-12-05 | 21000 | 75000 | 15000.0 | 5 |
| 2026-12-06 | 25000 | 100000 | 16666.67 | 6 |
| 2026-12-07 | 14000 | 114000 | 16285.71 | 7 |
| 2026-12-08 | 16000 | 130000 | 16857.14 | 7 |
| 2026-12-10 | 20000 | 150000 | 17571.43 | 7 |
| 2026-12-11 | 11000 | 161000 | 17857.14 | 7 |

Notice two things:

- The first six days average fewer than 7 values. Show `rows_in_window` so the reader knows, or hide the average until the count is 7.
- On December 10 the "7 rows" reach back to December 3, which is 8 calendar days, because December 9 is missing.

**Version 2: frame counted in days.** A `RANGE` frame uses the value of the `ORDER BY` column, not row positions. In SQLite I order by `julianday(sale_date)`, a day number, so `6 PRECEDING` means 6 days back.

```sql
SELECT sale_date,
       revenue,
       ROUND(AVG(revenue) OVER (ORDER BY julianday(sale_date)
                                RANGE BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS moving_avg_7_days,
       COUNT(*) OVER (ORDER BY julianday(sale_date)
                      RANGE BETWEEN 6 PRECEDING AND CURRENT ROW) AS days_with_sales
FROM daily_sales
ORDER BY sale_date;
```

Output (last rows differ from version 1):

| sale_date | revenue | moving_avg_7_days | days_with_sales |
|---|---|---|---|
| 2026-12-01 | 12000 | 12000.0 | 1 |
| 2026-12-02 | 15000 | 13500.0 | 2 |
| 2026-12-03 | 9000 | 12000.0 | 3 |
| 2026-12-04 | 18000 | 13500.0 | 4 |
| 2026-12-05 | 21000 | 15000.0 | 5 |
| 2026-12-06 | 25000 | 16666.67 | 6 |
| 2026-12-07 | 14000 | 16285.71 | 7 |
| 2026-12-08 | 16000 | 16857.14 | 7 |
| 2026-12-10 | 20000 | 19000.0 | 6 |
| 2026-12-11 | 11000 | 17833.33 | 6 |

On December 10 the window is now December 4 to 10. It holds 6 days with sales, and the average divides by 6. If a missing day should count as zero sales, divide the 7-day `SUM` by 7, or join to a calendar table that fills the gap with 0.

In PostgreSQL you can put an interval straight into the frame (PostgreSQL syntax, not run here):

```sql
AVG(revenue) OVER (ORDER BY sale_date
                   RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW)
```

In other engines, order by a day number (such as days since a fixed date) and use `RANGE BETWEEN 6 PRECEDING AND CURRENT ROW`.

**The default frame trap.** When you write `SUM(x) OVER (ORDER BY d)` with no frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Rows that tie on `d` are peers and are added in together. Two payments on the same date:

```sql
SELECT pay_date, amount,
       SUM(amount) OVER (ORDER BY pay_date) AS default_frame,
       SUM(amount) OVER (ORDER BY pay_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rows_frame
FROM payments
ORDER BY pay_date, amount;
```

| pay_date | amount | default_frame | rows_frame |
|---|---|---|---|
| 2026-12-01 | 100 | 300 | 100 |
| 2026-12-01 | 200 | 300 | 300 |
| 2026-12-02 | 50 | 350 | 350 |

Neither is wrong, but you should choose on purpose. If you use `ROWS`, add a tie-breaker to the `ORDER BY`, because the order between tied rows is otherwise not fixed.

## Follow-ups they ask

- **Running total per store.** Add `PARTITION BY store_id` before the `ORDER BY`.
- **Running total that resets every month.** Partition by the month, for example `PARTITION BY strftime('%Y-%m', sale_date)` in SQLite or `DATE_TRUNC('month', sale_date)` in PostgreSQL.
- **Is a window function faster than a self-join for this?** Usually yes. The self-join version joins each day to all earlier days, which grows quickly. The window function sorts once and walks the rows.
- **How do you fill missing dates?** Generate a calendar of dates (a calendar table, a recursive CTE, or `generate_series` in PostgreSQL), `LEFT JOIN` the sales to it, and use `COALESCE(revenue, 0)`.

## Common mistakes

- Leaving the frame to the default and getting the same running total on tied dates.
- Using `ROWS BETWEEN 6 PRECEDING` and calling it "7 days" when the data has gaps.
- Not telling the reader that the first six averages use fewer than 7 values.
- Ordering a date stored as text in a format like `DD-MM-YYYY`, which sorts wrongly. Use a real date type or `YYYY-MM-DD`.

## Related questions

- [Month-over-month revenue growth with LAG](sql-0009-month-over-month-growth-with-lag.md)
- [RANK vs DENSE_RANK vs ROW_NUMBER](sql-0004-rank-dense-rank-row-number.md)
- [Longest streak of consecutive login days per user](sql-0002-longest-consecutive-login-streak.md)

---

**Darunz** · Darun N · Chennai
