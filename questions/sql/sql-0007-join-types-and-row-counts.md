---
id: sql-0007
title: SQL join types and how many rows a join returns
topic: sql/joins
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [screening, sql-live, online-assessment]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# SQL join types and how many rows a join returns

## Question

Explain INNER, LEFT, FULL OUTER, CROSS and SELF joins. Then, given a `customers` table with 5 rows and an `orders` table with 5 rows, where some keys repeat and some are NULL, tell me how many rows each join returns and why.

## 30-second answer

An INNER join keeps only pairs of rows whose keys match. A LEFT join keeps every row from the left table and fills NULLs where nothing matches. A FULL OUTER join keeps unmatched rows from both sides. A CROSS join pairs every row with every row, so it returns left rows times right rows. A SELF join is a table joined to itself, for example an employee to their manager. The key point for row counts: a join matches every pair. If a key appears 2 times on the left and 2 times on the right, that key alone gives 4 rows. And NULL never equals NULL, so NULL keys never match.

## Full answer

Sample data. Customer id 2 appears twice (a duplicate), one customer has a NULL id, one order has a NULL `cust_id`, and order 104 points to customer 4, who does not exist.

`customers`:

| cust_id | cust_name | city |
|---|---|---|
| 1 | Priya | Chennai |
| 2 | Arun | Madurai |
| 2 | Arun K | Madurai |
| 3 | Kavya | Coimbatore |
| NULL | Unknown | Salem |

`orders`:

| order_id | cust_id | amount |
|---|---|---|
| 101 | 1 | 500 |
| 102 | 2 | 700 |
| 103 | 2 | 300 |
| 104 | 4 | 900 |
| 105 | NULL | 200 |

Row counts, checked by running each join:

```sql
SELECT
  (SELECT COUNT(*) FROM customers) AS customers_rows,
  (SELECT COUNT(*) FROM orders) AS orders_rows,
  (SELECT COUNT(*) FROM customers c JOIN orders o ON c.cust_id = o.cust_id) AS inner_rows,
  (SELECT COUNT(*) FROM customers c LEFT JOIN orders o ON c.cust_id = o.cust_id) AS left_rows,
  (SELECT COUNT(*) FROM customers c FULL OUTER JOIN orders o ON c.cust_id = o.cust_id) AS full_rows,
  (SELECT COUNT(*) FROM customers c CROSS JOIN orders o) AS cross_rows;
```

| customers_rows | orders_rows | inner_rows | left_rows | full_rows | cross_rows |
|---|---|---|---|---|---|
| 5 | 5 | 5 | 7 | 9 | 25 |

How to work these out by hand:

| Join | Count | Reasoning |
|---|---|---|
| INNER | 5 | Key 1: 1 x 1 = 1. Key 2: 2 customers x 2 orders = 4. Key 3, 4 and NULL: no match. Total 5. |
| LEFT | 7 | The 5 matched rows, plus Kavya (3) and the NULL customer, who have no orders. |
| FULL OUTER | 9 | The 7 LEFT rows, plus orders 104 and 105, which matched no customer. |
| CROSS | 25 | 5 x 5. No condition at all. |

The INNER join rows show the multiplication from the duplicate key 2:

```sql
SELECT c.cust_id, c.cust_name, o.order_id, o.amount
FROM customers c
INNER JOIN orders o ON c.cust_id = o.cust_id
ORDER BY o.order_id, c.cust_name;
```

| cust_id | cust_name | order_id | amount |
|---|---|---|---|
| 1 | Priya | 101 | 500 |
| 2 | Arun | 102 | 700 |
| 2 | Arun K | 102 | 700 |
| 2 | Arun | 103 | 300 |
| 2 | Arun K | 103 | 300 |

If you now `SUM(o.amount)`, you get 2500 instead of the real 1500 for these orders, because orders 102 and 103 are each counted twice. This is the most common way a join silently breaks a report.

The FULL OUTER join (supported in SQLite from 3.39; MySQL does not have it, so there you combine a LEFT and a RIGHT join with `UNION`):

```sql
SELECT c.cust_id AS c_cust_id, c.cust_name, o.order_id, o.cust_id AS o_cust_id
FROM customers c
FULL OUTER JOIN orders o ON c.cust_id = o.cust_id
ORDER BY COALESCE(c.cust_id, o.cust_id), c.cust_name, o.order_id;
```

| c_cust_id | cust_name | order_id | o_cust_id |
|---|---|---|---|
| NULL | NULL | 105 | NULL |
| NULL | Unknown | NULL | NULL |
| 1 | Priya | 101 | 1 |
| 2 | Arun | 102 | 2 |
| 2 | Arun | 103 | 2 |
| 2 | Arun K | 102 | 2 |
| 2 | Arun K | 103 | 2 |
| 3 | Kavya | NULL | NULL |
| NULL | NULL | 104 | 4 |

The NULL customer and the NULL order come out as two separate rows. They did not match each other.

A SELF join, with an `employees` table where `manager_id` points to another `emp_id`:

```sql
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id
ORDER BY e.emp_id;
```

| employee | manager |
|---|---|
| Lakshmi | NULL |
| Vijay | Lakshmi |
| Nandhini | Lakshmi |
| Karthik | Vijay |

It is a LEFT join so that Lakshmi, who has no manager, is not dropped.

Quick rules for row counts:

- INNER: sum over each matching key of (left count x right count).
- LEFT: at least the number of left rows, more if keys repeat on the right.
- FULL: at least the larger of the two tables.
- CROSS: left rows x right rows.

## Follow-ups they ask

- **Table A has 10 rows, table B has 10 rows, all with the same key value. How many rows from an INNER join?** 100. Every row matches every row.
- **What is the minimum and maximum rows a LEFT join of 10 and 10 rows can return?** Minimum 10, maximum 100.
- **You put a filter on the right table in the WHERE clause of a LEFT join. What happens?** Rows with NULLs from the right side fail the filter, so the LEFT join behaves like an INNER join. Put the filter in the `ON` clause instead.
- **How do you join on NULL keys if you need to?** Use a null-safe comparison, such as `IS NOT DISTINCT FROM` in PostgreSQL, or `<=>` in MySQL and Spark SQL. Usually the better fix is to clean the NULL keys.
- **How do you prevent duplicate multiplication?** Check that the join key is unique on at least one side, or aggregate the many side to one row per key before joining.

## Common mistakes

- Assuming a LEFT join returns exactly as many rows as the left table.
- Expecting NULL keys to match each other.
- Summing a measure after a one-to-many join, which double counts it.
- Writing a join with a missing or wrong condition and getting an accidental cross join.

## Related questions

- [Customers who bought in January but not in February](sql-0010-bought-in-january-not-february.md)
- [Employee and manager hierarchy with a recursive CTE](sql-0011-recursive-cte-employee-hierarchy.md)
- [UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)](sql-0014-union-vs-union-all-and-count-variants.md)

---

**Darunz** · Darun N · Chennai
