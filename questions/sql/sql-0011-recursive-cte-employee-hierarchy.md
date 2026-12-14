---
id: sql-0011
title: Employee and manager hierarchy with a recursive CTE
topic: sql/recursive-cte
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, analytics-engineer]
rounds: [sql-live]
platforms: [generic-sql, postgres, sql-server, mysql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Employee and manager hierarchy with a recursive CTE

## Question

An `employees` table has `emp_id`, `emp_name` and `manager_id`, where `manager_id` points to another employee and is NULL for the CEO. Write a query that returns every employee with their level in the organisation and their full reporting chain from the top. Then list everyone who reports to a given manager, directly or indirectly.

## 30-second answer

I use a recursive CTE. The anchor part selects the top of the tree, the employee whose `manager_id` is NULL, at level 1. The recursive part joins `employees` to the CTE itself on `employees.manager_id = cte.emp_id`, adding 1 to the level and appending the name to the chain. It repeats until a round adds no new rows. For "everyone under a manager", I start the anchor from that manager instead of the CEO. If the data could contain a loop, I keep a visited path and a depth limit so it cannot run forever.

## Full answer

Sample data:

| emp_id | emp_name | manager_id |
|---|---|---|
| 1 | Lakshmi | NULL |
| 2 | Vijay | 1 |
| 3 | Nandhini | 1 |
| 4 | Karthik | 2 |
| 5 | Fathima | 2 |
| 6 | Sanjay | 3 |
| 7 | Rohit | 4 |

**Part 1: level and chain for everyone.**

```sql
WITH RECURSIVE org AS (
    -- anchor: the top of the tree
    SELECT emp_id,
           emp_name,
           manager_id,
           1                               AS lvl,
           CAST(emp_name AS VARCHAR(1000)) AS chain
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- recursive part: people who report to someone already in org
    SELECT e.emp_id,
           e.emp_name,
           e.manager_id,
           o.lvl + 1,
           CAST(o.chain || ' > ' || e.emp_name AS VARCHAR(1000))
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
)
SELECT emp_id, emp_name, lvl, chain
FROM org
ORDER BY chain;
```

Output (SQLite):

| emp_id | emp_name | lvl | chain |
|---|---|---|---|
| 1 | Lakshmi | 1 | Lakshmi |
| 3 | Nandhini | 2 | Lakshmi > Nandhini |
| 6 | Sanjay | 3 | Lakshmi > Nandhini > Sanjay |
| 2 | Vijay | 2 | Lakshmi > Vijay |
| 5 | Fathima | 3 | Lakshmi > Vijay > Fathima |
| 4 | Karthik | 3 | Lakshmi > Vijay > Karthik |
| 7 | Rohit | 4 | Lakshmi > Vijay > Karthik > Rohit |

How it runs:

1. The anchor returns Lakshmi at level 1.
2. Round 1 joins `employees` to that row and finds Vijay and Nandhini, level 2.
3. Round 2 uses only the rows added in round 1 and finds Karthik, Fathima and Sanjay, level 3.
4. Round 3 finds Rohit, level 4.
5. Round 4 finds nothing, so the recursion stops.

Ordering by `chain` gives a tree-like listing, where each person appears under their manager.

The two `CAST`s matter. In PostgreSQL and SQL Server, each column of the recursive part must have the same type as in the anchor. If `emp_name` is, say, `VARCHAR(50)`, the anchor's chain is `VARCHAR(50)` but the joined string in the recursive part is a different type, and the query fails with a type mismatch error. Casting both parts to the same wide type fixes it. (In SQL Server, also replace `||` with `+`.)

**Part 2: everyone under Vijay, directly or indirectly.** Start the anchor at Vijay and walk down:

```sql
WITH RECURSIVE team AS (
    SELECT emp_id, emp_name, 0 AS depth
    FROM employees
    WHERE emp_id = 2              -- start from Vijay

    UNION ALL

    SELECT e.emp_id, e.emp_name, t.depth + 1
    FROM employees e
    JOIN team t ON e.manager_id = t.emp_id
)
SELECT emp_id, emp_name, depth
FROM team
WHERE depth > 0
ORDER BY depth, emp_id;
```

| emp_id | emp_name | depth |
|---|---|---|
| 4 | Karthik | 1 |
| 5 | Fathima | 1 |
| 7 | Rohit | 2 |

**Walking up instead of down.** To get Rohit's chain of managers, flip the join to `m.emp_id = u.manager_id`:

```sql
WITH RECURSIVE up AS (
    SELECT emp_id, emp_name, manager_id, 0 AS steps
    FROM employees WHERE emp_id = 7
    UNION ALL
    SELECT m.emp_id, m.emp_name, m.manager_id, u.steps + 1
    FROM employees m
    JOIN up u ON m.emp_id = u.manager_id
)
SELECT emp_id, emp_name, steps FROM up ORDER BY steps;
```

| emp_id | emp_name | steps |
|---|---|---|
| 7 | Rohit | 0 |
| 4 | Karthik | 1 |
| 2 | Vijay | 2 |
| 1 | Lakshmi | 3 |

**Protecting against loops.** Bad data can create a cycle. Suppose someone sets Lakshmi's manager to Rohit. Now there is no row with a NULL manager, and starting from Lakshmi the walk would go round forever. Keep a visited list and a hard depth limit:

```sql
WITH RECURSIVE org AS (
    SELECT emp_id, emp_name, manager_id, 1 AS lvl,
           ',' || emp_id || ',' AS visited
    FROM employees
    WHERE emp_id = 1

    UNION ALL

    SELECT e.emp_id, e.emp_name, e.manager_id, o.lvl + 1,
           o.visited || e.emp_id || ','
    FROM employees e
    JOIN org o ON e.manager_id = o.emp_id
    WHERE o.visited NOT LIKE '%,' || e.emp_id || ',%'   -- stop at a repeat
      AND o.lvl < 20                                      -- hard safety limit
)
SELECT emp_id, emp_name, lvl, visited FROM org ORDER BY lvl, emp_id;
```

| emp_id | emp_name | lvl | visited |
|---|---|---|---|
| 1 | Lakshmi | 1 | ,1, |
| 2 | Vijay | 2 | ,1,2, |
| 3 | Nandhini | 2 | ,1,3, |
| 4 | Karthik | 3 | ,1,2,4, |
| 5 | Fathima | 3 | ,1,2,5, |
| 6 | Sanjay | 3 | ,1,3,6, |
| 7 | Rohit | 4 | ,1,2,4,7, |

The walk stops at Rohit, because his report, Lakshmi, is already in the visited list.

Engine differences:

| Engine | Notes |
|---|---|
| PostgreSQL, MySQL 8+, SQLite | `WITH RECURSIVE` |
| SQL Server | Plain `WITH`, no `RECURSIVE` keyword. Uses `+` to join strings. Stops with an error after 100 levels by default; change it with `OPTION (MAXRECURSION n)`. |
| PostgreSQL 14+ | Also has a built-in `CYCLE` clause for loop detection. |
| Spark SQL | Older versions do not support recursive CTEs. Check your version, or loop level by level in PySpark. |

## Follow-ups they ask

- **Count everyone under each manager.** Build all ancestor and descendant pairs with the recursion, then `GROUP BY` the ancestor and count.
- **Why UNION ALL and not UNION?** `UNION ALL` is cheaper and is what most engines expect in a recursive CTE. `UNION` removes duplicate rows each round, which can stop some loops in engines that allow it, but it is not a reliable cycle guard once you carry a level or path column, because those rows are never exact duplicates.
- **The hierarchy has millions of rows and is queried all day. What would you do?** Precompute it. Store a closure table of every ancestor and descendant pair, or a flattened table with one column per level, and refresh it when the org changes.
- **Where else is this pattern used?** Bill of materials, category trees, folder paths, and generating a series of dates.

## Common mistakes

- Joining the wrong way round (`e.emp_id = o.manager_id`), which walks up instead of down.
- Not casting the chain column to the same type in both parts, which fails in PostgreSQL and SQL Server.
- No stop condition when the data can contain a loop.
- Starting the anchor with `manager_id IS NULL` when the data has several roots or none, which gives partial or empty results.

## Related questions

- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)
- [Month-over-month revenue growth with LAG](sql-0009-month-over-month-growth-with-lag.md)
- [Longest streak of consecutive login days per user](sql-0002-longest-consecutive-login-streak.md)

---

**Darunz** · Darun N · Chennai
