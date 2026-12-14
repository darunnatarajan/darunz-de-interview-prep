---
id: sql-0008
title: WHERE vs HAVING and the logical order of a SQL query
topic: sql/aggregation
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [screening, sql-live]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# WHERE vs HAVING and the logical order of a SQL query

## Question

What is the difference between `WHERE` and `HAVING`? In what order does SQL logically process the clauses of a `SELECT` query, and why can't you use a column alias or a window function in the `WHERE` clause?

## 30-second answer

`WHERE` filters rows before grouping, so it cannot use aggregates like `SUM`. `HAVING` filters groups after `GROUP BY`, so it can. The logical order is `FROM` and joins, then `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY` and finally `LIMIT`. Aliases are created in `SELECT`, which comes after `WHERE`, so `WHERE` cannot see them in standard SQL. Window functions are also computed at the `SELECT` step, so to filter on them I wrap the query in a subquery or CTE.

## Full answer

The logical order of processing:

| Step | Clause | What happens |
|---|---|---|
| 1 | `FROM`, `JOIN ... ON` | Build the set of input rows |
| 2 | `WHERE` | Remove rows |
| 3 | `GROUP BY` | Collapse rows into groups |
| 4 | `HAVING` | Remove groups |
| 5 | `SELECT` | Compute expressions, aliases and window functions |
| 6 | `DISTINCT` | Remove duplicate output rows |
| 7 | `ORDER BY` | Sort, and this step can use `SELECT` aliases |
| 8 | `LIMIT` / `OFFSET` / `TOP` | Cut the result |

This is the logical order that defines the meaning of the query. The optimizer may run things in a different physical order, as long as the result is the same.

Sample data, `orders`:

| order_id | city | status | amount |
|---|---|---|---|
| 1 | Chennai | DELIVERED | 1200 |
| 2 | Chennai | CANCELLED | 5000 |
| 3 | Chennai | DELIVERED | 800 |
| 4 | Madurai | DELIVERED | 400 |
| 5 | Madurai | DELIVERED | 300 |
| 6 | Coimbatore | DELIVERED | 2500 |
| 7 | Coimbatore | CANCELLED | 900 |
| 8 | Trichy | CANCELLED | 3000 |

Task: cities whose delivered revenue is at least INR 1000.

```sql
SELECT city,
       COUNT(*)    AS delivered_orders,
       SUM(amount) AS delivered_revenue
FROM orders
WHERE status = 'DELIVERED'          -- row filter, before grouping
GROUP BY city
HAVING SUM(amount) >= 1000          -- group filter, after grouping
ORDER BY delivered_revenue DESC;    -- ORDER BY can use the alias
```

Output:

| city | delivered_orders | delivered_revenue |
|---|---|---|
| Coimbatore | 1 | 2500 |
| Chennai | 2 | 2000 |

Madurai is removed by `HAVING` (700 is below 1000). Trichy has no delivered orders, so `WHERE` removed all its rows before grouping.

Drop the `WHERE` and the meaning changes, because cancelled orders now count:

```sql
SELECT city, COUNT(*) AS orders, SUM(amount) AS revenue
FROM orders
GROUP BY city
HAVING SUM(amount) >= 1000
ORDER BY revenue DESC;
```

| city | orders | revenue |
|---|---|---|
| Chennai | 3 | 7000 |
| Coimbatore | 2 | 3400 |
| Trichy | 1 | 3000 |

What fails, and the real SQLite error messages:

- `SELECT city, amount FROM orders WHERE SUM(amount) > 1000;` gives `misuse of aggregate function SUM()`. Aggregates do not exist yet at the `WHERE` step.
- `... WHERE ROW_NUMBER() OVER (ORDER BY amount DESC) = 1` gives `misuse of window function ROW_NUMBER()`. Window functions are computed at the `SELECT` step.

To filter on a window function, wrap it:

```sql
SELECT order_id, amount
FROM (
    SELECT order_id, amount,
           ROW_NUMBER() OVER (ORDER BY amount DESC) AS rn
    FROM orders
) AS t
WHERE rn = 1;
```

| order_id | amount |
|---|---|
| 2 | 5000 |

Engines such as Snowflake and Databricks also offer `QUALIFY`, a filter that runs after window functions.

About aliases in `WHERE`: standard SQL, PostgreSQL and SQL Server reject `WHERE doubled > 5000` when `doubled` is a `SELECT` alias. Some engines are more relaxed. SQLite, for example, accepts it. Do not rely on it in an interview, because the code will not move between engines.

## Follow-ups they ask

- **Can HAVING be used without GROUP BY?** Yes. The whole table is then one group, for example `SELECT SUM(amount) FROM orders HAVING SUM(amount) > 10000`.
- **Can you put a non-aggregate condition in HAVING, like `HAVING city = 'Chennai'`?** Most engines allow it when `city` is in the `GROUP BY`, but it belongs in `WHERE`. Filtering early means fewer rows to group.
- **Where is the window function step compared to DISTINCT?** Window functions are computed before `DISTINCT`, so `SELECT DISTINCT` with `ROW_NUMBER()` rarely removes anything, because every row number is different.
- **Why can ORDER BY use the alias but WHERE cannot?** `ORDER BY` runs after `SELECT`, so the alias already exists.

## Common mistakes

- Putting a row-level filter in `HAVING`. It works but groups more rows than needed.
- Trying to use `SUM`, `COUNT` or a window function in `WHERE`.
- Using a `SELECT` alias in `WHERE` because one engine accepted it.
- Thinking the written order (`SELECT` first) is the processing order.

## Related questions

- [UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)](sql-0014-union-vs-union-all-and-count-variants.md)
- [Top 3 products by revenue in each category](sql-0006-top-3-products-per-category.md)
- [How do you tune a slow SQL query?](sql-0013-tune-a-slow-sql-query.md)

---

**Darunz** · Darun N · Chennai
