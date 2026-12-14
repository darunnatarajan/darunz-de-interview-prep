---
id: sql-0006
title: Top 3 products by revenue in each category
topic: sql/top-n-per-group
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment]
platforms: [generic-sql, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Top 3 products by revenue in each category

## Question

An `order_items` table has `order_id`, `category`, `product`, `qty` and `unit_price` (in INR). Return the top 3 products by total revenue in each category. What do you do when two products tie on revenue?

## 30-second answer

I do it in two steps. First I aggregate to one row per category and product, with revenue as `SUM(qty * unit_price)`. Then I rank those rows inside each category with a window function ordered by revenue descending, and keep rank 3 or less. Ties decide the function: `ROW_NUMBER` always returns exactly 3, `DENSE_RANK` returns everyone in the top 3 revenue values, and `RANK` returns ties but never pushes past 3 places. I would confirm with the interviewer which one they want.

## Full answer

Sample data:

| order_id | category | product | qty | unit_price |
|---|---|---|---|---|
| 1 | Electronics | Earbuds | 4 | 1500 |
| 2 | Electronics | Smartwatch | 2 | 4000 |
| 3 | Electronics | Power Bank | 5 | 1200 |
| 4 | Electronics | Earbuds | 2 | 1500 |
| 5 | Electronics | Phone Cover | 10 | 300 |
| 6 | Electronics | USB Cable | 6 | 500 |
| 7 | Grocery | Basmati Rice | 10 | 120 |
| 8 | Grocery | Filter Coffee | 6 | 250 |
| 9 | Grocery | Ghee | 3 | 500 |
| 10 | Grocery | Toor Dal | 5 | 150 |
| 11 | Grocery | Basmati Rice | 5 | 120 |

After step 1, revenue per product is: Earbuds 9000, Smartwatch 8000, Power Bank 6000, USB Cable 3000, Phone Cover 3000, Basmati Rice 1800, Ghee 1500, Filter Coffee 1500, Toor Dal 750. Ghee and Filter Coffee tie.

```sql
WITH product_revenue AS (
    SELECT category,
           product,
           SUM(qty * unit_price) AS revenue
    FROM order_items
    GROUP BY category, product
),
ranked AS (
    SELECT category,
           product,
           revenue,
           DENSE_RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS rnk
    FROM product_revenue
)
SELECT category, product, revenue, rnk
FROM ranked
WHERE rnk <= 3
ORDER BY category, rnk, product;
```

Output:

| category | product | revenue | rnk |
|---|---|---|---|
| Electronics | Earbuds | 9000 | 1 |
| Electronics | Smartwatch | 8000 | 2 |
| Electronics | Power Bank | 6000 | 3 |
| Grocery | Basmati Rice | 1800 | 1 |
| Grocery | Filter Coffee | 1500 | 2 |
| Grocery | Ghee | 1500 | 2 |
| Grocery | Toor Dal | 750 | 3 |

Grocery returns 4 rows, because `DENSE_RANK` keeps the top 3 distinct revenue values.

With `ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC, product)` you get exactly 3 per category. The tie is broken by product name:

| category | product | revenue | rn |
|---|---|---|---|
| Electronics | Earbuds | 9000 | 1 |
| Electronics | Smartwatch | 8000 | 2 |
| Electronics | Power Bank | 6000 | 3 |
| Grocery | Basmati Rice | 1800 | 1 |
| Grocery | Filter Coffee | 1500 | 2 |
| Grocery | Ghee | 1500 | 3 |

With `RANK()`, Grocery returns Basmati Rice (1), Filter Coffee (2) and Ghee (2). Toor Dal gets rank 4, because two products are tied above it, so it is left out.

| Function | Grocery rows returned | Good for |
|---|---|---|
| `ROW_NUMBER` | 3 | A fixed-size list, like "3 cards on the home page" |
| `RANK` | 3 here (can be more when there is a tie at 3rd place) | "Top 3 places", like a leaderboard |
| `DENSE_RANK` | 4 | "Top 3 revenue values" |

In Databricks, Snowflake and BigQuery, `QUALIFY` removes the outer query (not run here):

```sql
SELECT category, product, SUM(qty * unit_price) AS revenue
FROM order_items
GROUP BY category, product
QUALIFY DENSE_RANK() OVER (PARTITION BY category
                           ORDER BY SUM(qty * unit_price) DESC) <= 3;
```

## Follow-ups they ask

- **Top 3 per category for each month.** Add the month to the `GROUP BY` and to the `PARTITION BY`.
- **Also show each product's share of its category revenue.** Add `100.0 * revenue / SUM(revenue) OVER (PARTITION BY category)` in the ranked step.
- **Why not ORDER BY revenue DESC LIMIT 3?** `LIMIT` applies to the whole result, so you get the top 3 overall, not per category.
- **Do it without window functions.** Keep a product when fewer than 3 products in the same category have higher revenue, using a correlated subquery with `COUNT(*)`. It works but is slow on big tables.

## Common mistakes

- Ranking the raw order rows instead of aggregating to product level first. Earbuds appears twice and would take two of the three places.
- Forgetting `PARTITION BY category`, which gives the top 3 overall.
- Not asking how ties should be handled.
- Multiplying in the wrong place, such as `SUM(qty) * unit_price`, which fails or gives wrong numbers when the price changes between orders.

## Related questions

- [RANK vs DENSE_RANK vs ROW_NUMBER](sql-0004-rank-dense-rank-row-number.md)
- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)
- [WHERE vs HAVING and the logical order of a SQL query](sql-0008-where-vs-having-and-execution-order.md)

---

**Darunz** · Darun N · Chennai
