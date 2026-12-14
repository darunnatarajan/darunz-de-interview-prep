---
id: sql-0010
title: Customers who bought in January but not in February
topic: sql/anti-join
level: [3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, screening]
platforms: [generic-sql, spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Customers who bought in January but not in February

## Question

From an `orders` table with `order_id`, `cust_id`, `order_date` and `amount`, find the customers who placed an order in January 2026 but placed no order in February 2026. Show more than one way to write it, and tell me which one you would avoid and why.

## 30-second answer

This is an anti-join: rows from one set that have no match in another. I can write it with `NOT EXISTS`, with a `LEFT JOIN ... WHERE right.key IS NULL`, with `NOT IN`, or with `EXCEPT`. I prefer `NOT EXISTS`. I avoid `NOT IN` on a column that can be NULL, because if the subquery returns even one NULL, `NOT IN` returns no rows at all.

## Full answer

Sample data:

| order_id | cust_id | order_date | amount |
|---|---|---|---|
| 1 | 101 | 2026-01-05 | 1200 |
| 2 | 102 | 2026-01-09 | 800 |
| 3 | 103 | 2026-01-15 | 450 |
| 4 | 101 | 2026-01-28 | 600 |
| 5 | 104 | 2026-01-30 | 2000 |
| 6 | 101 | 2026-02-03 | 900 |
| 7 | 103 | 2026-02-11 | 300 |
| 8 | 105 | 2026-02-14 | 700 |

January buyers: 101, 102, 103, 104. February buyers: 101, 103, 105. The answer is 102 and 104.

I filter dates with a half-open range (`>= '2026-01-01' AND < '2026-02-01'`), so the filter works on timestamps too and can use an index on `order_date`.

**Option 1: NOT EXISTS (preferred).**

```sql
SELECT DISTINCT j.cust_id
FROM orders j
WHERE j.order_date >= '2026-01-01' AND j.order_date < '2026-02-01'
  AND NOT EXISTS (
      SELECT 1
      FROM orders f
      WHERE f.cust_id = j.cust_id
        AND f.order_date >= '2026-02-01' AND f.order_date < '2026-03-01'
  )
ORDER BY j.cust_id;
```

**Option 2: LEFT JOIN and IS NULL.**

```sql
WITH jan AS (
    SELECT DISTINCT cust_id FROM orders
    WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01'
),
feb AS (
    SELECT DISTINCT cust_id FROM orders
    WHERE order_date >= '2026-02-01' AND order_date < '2026-03-01'
)
SELECT jan.cust_id
FROM jan
LEFT JOIN feb ON feb.cust_id = jan.cust_id
WHERE feb.cust_id IS NULL
ORDER BY jan.cust_id;
```

**Option 3: NOT IN.**

```sql
SELECT DISTINCT cust_id
FROM orders
WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01'
  AND cust_id NOT IN (
      SELECT cust_id FROM orders
      WHERE order_date >= '2026-02-01' AND order_date < '2026-03-01'
  )
ORDER BY cust_id;
```

**Option 4: EXCEPT.**

```sql
SELECT cust_id FROM orders WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01'
EXCEPT
SELECT cust_id FROM orders WHERE order_date >= '2026-02-01' AND order_date < '2026-03-01'
ORDER BY cust_id;
```

On the sample data all four return the same result:

| cust_id |
|---|
| 102 |
| 104 |

**The NULL trap.** Now add one February order where `cust_id` is NULL, for example a guest checkout:

| order_id | cust_id | order_date | amount |
|---|---|---|---|
| 9 | NULL | 2026-02-20 | 150 |

Run all four again:

| Method | Result |
|---|---|
| NOT EXISTS | 102, 104 |
| LEFT JOIN ... IS NULL | 102, 104 |
| EXCEPT | 102, 104 |
| NOT IN | no rows |

Why `NOT IN` breaks: `102 NOT IN (101, 103, NULL)` means `102 <> 101 AND 102 <> 103 AND 102 <> NULL`. The last part is UNKNOWN, not TRUE, because any comparison with NULL is UNKNOWN. TRUE AND UNKNOWN is UNKNOWN, and `WHERE` only keeps TRUE rows. So every row is dropped. You can see it directly:

```sql
SELECT 102 NOT IN (101, 103, NULL) AS result;
```

| result |
|---|
| NULL |

If you must use `NOT IN`, add `AND cust_id IS NOT NULL` inside the subquery. With that line, the query returns 102 and 104 again.

Which to choose:

| Method | NULL safe | Notes |
|---|---|---|
| `NOT EXISTS` | Yes | Clear intent. Many optimizers run it as an anti-join. |
| `LEFT JOIN ... IS NULL` | Yes | Fine. Test the right side's join key for NULL, not a column that can be NULL even on matched rows. |
| `NOT IN` | No | Dangerous when the subquery column can be NULL. |
| `EXCEPT` | Yes | Short. Removes duplicates. Compares whole rows, so you cannot easily carry extra columns. Oracle calls it `MINUS`. |

Spark SQL and Databricks also have an explicit anti-join (Spark SQL syntax, not run here):

```sql
SELECT j.cust_id
FROM jan j
LEFT ANTI JOIN feb f ON f.cust_id = j.cust_id;
```

## Follow-ups they ask

- **Customers who bought in both months.** Use `EXISTS` instead of `NOT EXISTS`, `INTERSECT`, or an INNER join of the two distinct sets.
- **Customers who bought in every month of the year.** Group by customer and keep `HAVING COUNT(DISTINCT month) = 12`.
- **Why `SELECT 1` inside EXISTS?** EXISTS only checks whether any row is returned. The select list is ignored, so `1` is a common convention.
- **Why not filter with `strftime('%m', order_date) = '01'` or `MONTH(order_date) = 1`?** A function on the column usually stops the engine from using an index or partition pruning, and month number alone mixes years.

## Common mistakes

- Using `NOT IN` on a nullable column and getting an empty result with no error.
- Using `BETWEEN '2026-01-01' AND '2026-01-31'` on a timestamp column, which misses orders after midnight on January 31.
- In the LEFT JOIN version, putting the February date filter in `WHERE` instead of in the `feb` set or the `ON` clause.
- Forgetting `DISTINCT`, so a customer with three January orders appears three times.

## Related questions

- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)
- [UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)](sql-0014-union-vs-union-all-and-count-variants.md)
- [How do you tune a slow SQL query?](sql-0013-tune-a-slow-sql-query.md)

---

**Darunz** · Darun N · Chennai
