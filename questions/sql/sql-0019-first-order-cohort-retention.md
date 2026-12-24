---
id: sql-0019
title: "First-order cohort retention: month 0, 1 and 2 retention per cohort month"
topic: sql/cohort-analysis
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, scenario]
platforms: [generic-sql, postgres, sql-server, spark, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# First-order cohort retention: month 0, 1 and 2 retention per cohort month

## Question

An `orders` table from a food delivery app has `order_id`, `customer_id`, `order_date` and `amount`. Group customers into cohorts by the month of their first order. For each cohort, show how many customers it has, and what percent of them ordered again in the month after (month 1) and two months after (month 2).

## 30-second answer

First I find each customer's first order date with `MIN(order_date)` grouped by customer. Its month is the cohort. Then I join every order back to that and work out a month number: how many calendar months after the cohort month the order happened, so the first month is 0. I make that distinct per customer and month, so ordering three times in a month counts once. Then I count customers per cohort and month number, and divide month 1 and month 2 counts by the month 0 count, which is the cohort size.

## Full answer

Sample data (INR):

| order_id | customer_id | order_date | amount |
|---|---|---|---|
| 1 | 1 | 2026-01-05 | 500 |
| 2 | 1 | 2026-02-10 | 650 |
| 3 | 1 | 2026-03-02 | 400 |
| 4 | 2 | 2026-01-12 | 900 |
| 5 | 2 | 2026-03-20 | 300 |
| 6 | 3 | 2026-01-25 | 450 |
| 7 | 3 | 2026-01-28 | 200 |
| 8 | 4 | 2026-01-30 | 700 |
| 9 | 4 | 2026-02-02 | 350 |
| 10 | 5 | 2026-02-03 | 800 |
| 11 | 5 | 2026-03-15 | 600 |
| 12 | 6 | 2026-02-14 | 250 |
| 13 | 7 | 2026-02-27 | 1200 |
| 14 | 7 | 2026-04-01 | 300 |

Customers 1 to 4 first ordered in January. Customers 5 to 7 first ordered in February.

**Step 1: active customers per cohort and month number (SQLite syntax, tested)**

```sql
WITH first_order AS (
    SELECT customer_id,
           MIN(order_date) AS first_date
    FROM orders
    GROUP BY customer_id
),
activity AS (
    SELECT DISTINCT
           o.customer_id,
           strftime('%Y-%m', f.first_date) AS cohort_month,
           (CAST(strftime('%Y', o.order_date) AS INT) - CAST(strftime('%Y', f.first_date) AS INT)) * 12
         + (CAST(strftime('%m', o.order_date) AS INT) - CAST(strftime('%m', f.first_date) AS INT)) AS month_no
    FROM orders o
    JOIN first_order f ON f.customer_id = o.customer_id
)
SELECT cohort_month, month_no, COUNT(*) AS active_customers
FROM activity
GROUP BY cohort_month, month_no
ORDER BY cohort_month, month_no;
```

Output (SQLite):

| cohort_month | month_no | active_customers |
|---|---|---|
| 2026-01 | 0 | 4 |
| 2026-01 | 1 | 2 |
| 2026-01 | 2 | 2 |
| 2026-02 | 0 | 3 |
| 2026-02 | 1 | 1 |
| 2026-02 | 2 | 1 |

The month number uses calendar months, not 30-day blocks. Customer 4 first ordered on 30 January and again on 2 February. That is only 3 days later, but it is the next calendar month, so it counts as month 1. This is the usual definition for monthly cohorts. Say it out loud in the interview, because some teams use days since first order instead.

**Step 2: the retention table**

```sql
WITH first_order AS (
    SELECT customer_id,
           MIN(order_date) AS first_date
    FROM orders
    GROUP BY customer_id
),
activity AS (
    SELECT DISTINCT
           o.customer_id,
           strftime('%Y-%m', f.first_date) AS cohort_month,
           (CAST(strftime('%Y', o.order_date) AS INT) - CAST(strftime('%Y', f.first_date) AS INT)) * 12
         + (CAST(strftime('%m', o.order_date) AS INT) - CAST(strftime('%m', f.first_date) AS INT)) AS month_no
    FROM orders o
    JOIN first_order f ON f.customer_id = o.customer_id
),
counts AS (
    SELECT cohort_month,
           SUM(CASE WHEN month_no = 0 THEN 1 ELSE 0 END) AS m0,
           SUM(CASE WHEN month_no = 1 THEN 1 ELSE 0 END) AS m1,
           SUM(CASE WHEN month_no = 2 THEN 1 ELSE 0 END) AS m2
    FROM activity
    GROUP BY cohort_month
)
SELECT cohort_month,
       m0 AS cohort_size,
       ROUND(100.0 * m0 / m0, 1) AS month_0_pct,
       ROUND(100.0 * m1 / m0, 1) AS month_1_pct,
       ROUND(100.0 * m2 / m0, 1) AS month_2_pct
FROM counts
ORDER BY cohort_month;
```

Output (SQLite):

| cohort_month | cohort_size | month_0_pct | month_1_pct | month_2_pct |
|---|---|---|---|---|
| 2026-01 | 4 | 100.0 | 50.0 | 50.0 |
| 2026-02 | 3 | 100.0 | 33.3 | 33.3 |

How to read it:

- January cohort: 4 customers. Customers 1 and 4 came back in February (50%). Customers 1 and 2 ordered in March (50%). Customer 2 skipped February but still counts in month 2.
- February cohort: 3 customers. Only customer 5 ordered in March, and only customer 7 ordered in April.
- Month 0 is always 100%, because every customer orders in their own cohort month by definition.
- `SUM(CASE ...)` works as a count here because `activity` already has one row per customer, cohort and month number. That is what the `DISTINCT` is for. Customer 3 ordered twice in January but counts once.
- `100.0 *` makes the division decimal. With integers, many engines would return 0 for 2 / 4.

**The month number in other engines (not run here)**

| Engine | Months between cohort month and order month |
|---|---|
| PostgreSQL | `(EXTRACT(YEAR FROM o.order_date) - EXTRACT(YEAR FROM f.first_date)) * 12 + (EXTRACT(MONTH FROM o.order_date) - EXTRACT(MONTH FROM f.first_date))` |
| SQL Server | `DATEDIFF(MONTH, f.first_date, o.order_date)`, which counts month boundaries crossed |
| Snowflake | `DATEDIFF('month', f.first_date, o.order_date)`, also boundaries |
| Spark SQL, Databricks | `CAST(months_between(trunc(o.order_date, 'MM'), trunc(f.first_date, 'MM')) AS INT)` |

In Spark, `months_between` on the raw dates returns fractions based on days, so truncate both to the first of the month first.

## Follow-ups they ask

- **The latest cohort shows 0% for month 2. Is that real?** Maybe not. If month 2 has not happened yet, the value should be NULL, not 0. Only fill a cell when the cohort month plus N is before the current month, or the newest cohorts look terrible.
- **Show it for 12 months, not 3.** Add more `CASE` columns, or keep the long format from Step 1 (cohort, month number, count) and pivot in the BI tool. The long format is easier to extend and to load into a chart.
- **Rolling vs classic retention, what is the difference?** Classic counts customers active exactly in month N, as here. Rolling (or "unbounded") counts customers active in month N or any later month. Customer 2 is retained in month 1 under rolling, but not under classic.
- **How do you make this fast on 500 million orders?** Build `first_order` once as a small table per customer, and keep a monthly customer activity table (one row per customer and month) refreshed daily. The retention query then reads that small table instead of all orders.
- **Revenue retention instead of customer retention?** Sum the amount per cohort and month number, then divide by month 0 revenue. It can go above 100% when returning customers spend more.

## Common mistakes

- Counting orders instead of distinct customers, so one heavy customer inflates retention.
- Using the signup date from another table when the question says first order, or the other way round. Ask which one defines the cohort.
- Computing month numbers with days divided by 30, which shifts orders near month ends into the wrong bucket.
- Integer division turning every percent into 0.
- Joining the cohort sizes after filtering to month 1, which loses customers who never came back from the denominator.

## Related questions

- [Pivot rows into columns with conditional aggregation](sql-0012-pivot-rows-to-columns.md)
- [Customers who bought in January but not in February](sql-0010-bought-in-january-not-february.md)
- [Month-over-month revenue growth with LAG](sql-0009-month-over-month-growth-with-lag.md)
- [Sessionize clickstream events with a 30-minute inactivity gap](sql-0018-sessionize-clickstream-30-minute-gap.md)

---

**Darunz** · Darun N · Chennai
