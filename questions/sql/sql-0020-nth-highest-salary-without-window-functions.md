---
id: sql-0020
title: Find the Nth highest salary without window functions
topic: sql/subqueries
level: [fresher, 1-3y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment, screening]
platforms: [generic-sql, mysql, postgres, sql-server]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Find the Nth highest salary without window functions

## Question

An `employees` table has `emp_id`, `emp_name`, `dept` and `salary`. Without using window functions, find the 3rd highest distinct salary, and the employees who earn it. Show at least two ways. Then explain why you would use a window function in real work.

## 30-second answer

The simplest way is `SELECT DISTINCT salary ... ORDER BY salary DESC LIMIT 1 OFFSET N-1`. The other classic way is a correlated subquery: a salary is the Nth highest when exactly N minus 1 distinct salaries are higher than it, so I keep rows where `(SELECT COUNT(DISTINCT salary) ... WHERE salary > e.salary) = N - 1`. Both need care with ties and NULLs. In real work I prefer `DENSE_RANK()`, because it works per group with `PARTITION BY`, returns tied rows clearly, scans the table once, and is easier to read.

## Full answer

Sample data (INR per month):

| emp_id | emp_name | dept | salary |
|---|---|---|---|
| 1 | Priya | Data | 120000 |
| 2 | Arun | Data | 150000 |
| 3 | Kavya | Data | 150000 |
| 4 | Ravi | Data | 95000 |
| 5 | Meena | Sales | 80000 |
| 6 | Suresh | Sales | 70000 |
| 7 | Divya | HR | 60000 |
| 8 | Harish | HR | NULL |

The distinct salaries from the top are 150000, 120000, 95000, and so on. Arun and Kavya tie at the top, so the 3rd highest distinct salary is 95000, not 120000.

**Way 1: DISTINCT with LIMIT and OFFSET**

```sql
SELECT DISTINCT salary
FROM employees
WHERE salary IS NOT NULL
ORDER BY salary DESC
LIMIT 1 OFFSET 2;          -- OFFSET is N - 1
```

Output (SQLite):

| salary |
|---|
| 95000 |

To get the people who earn it, join back:

```sql
SELECT e.emp_name, e.salary
FROM employees e
JOIN (SELECT DISTINCT salary
      FROM employees
      WHERE salary IS NOT NULL
      ORDER BY salary DESC
      LIMIT 1 OFFSET 2) t ON t.salary = e.salary;
```

| emp_name | salary |
|---|---|
| Ravi | 95000 |

`DISTINCT` is what handles the tie. Without it, the sorted list is 150000, 150000, 120000, and `OFFSET 2` would return 120000.

If N is larger than the number of distinct salaries, this returns no row. Wrap it in a scalar subquery to get one row with NULL instead, which is what many online tests expect: `SELECT (SELECT DISTINCT salary ... LIMIT 1 OFFSET 9) AS tenth_highest;` returned a single NULL row here.

Syntax by engine: MySQL also accepts `LIMIT 2, 1`. SQL Server uses `ORDER BY salary DESC OFFSET 2 ROWS FETCH NEXT 1 ROWS ONLY`. PostgreSQL accepts both `LIMIT ... OFFSET` and `FETCH`.

**Way 2: correlated subquery that counts higher salaries**

```sql
SELECT e.emp_name, e.salary
FROM employees e
WHERE 2 = (SELECT COUNT(DISTINCT e2.salary)     -- 2 is N - 1
           FROM employees e2
           WHERE e2.salary > e.salary);
```

Output (SQLite):

| emp_name | salary |
|---|---|
| Ravi | 95000 |

For Ravi, the distinct salaries above 95000 are 150000 and 120000, a count of 2, so he matches. This also returns every employee tied at that salary.

**The NULL trap in Way 2.** Change it to N = 1 (`WHERE 0 = ...`) and run it on the same data:

| emp_name | salary |
|---|---|
| Arun | 150000 |
| Kavya | 150000 |
| Harish | NULL |

Harish has no salary, yet he shows up as a top earner. For his row, `e2.salary > NULL` is never true, so the count is 0. Add `e.salary IS NOT NULL` to the outer `WHERE`, and only Arun and Kavya are returned.

**Way 3: the old "second highest" trick.** It works only for N = 2:

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

| second_highest |
|---|
| 120000 |

For N = 3 you have to nest it again, and it gets worse with every level, so mention it but do not rely on it.

**Per department, without windows.** Only the correlated version extends to groups. Add the department to the inner filter:

```sql
SELECT e.dept, e.emp_name, e.salary
FROM employees e
WHERE 1 = (SELECT COUNT(DISTINCT e2.salary)
           FROM employees e2
           WHERE e2.dept = e.dept
             AND e2.salary > e.salary)
ORDER BY e.dept;
```

| dept | emp_name | salary |
|---|---|---|
| Data | Priya | 120000 |
| Sales | Suresh | 70000 |

`LIMIT` and `OFFSET` apply to the whole result, so Way 1 cannot do this in one query.

**Why window functions are better.** The same question with `DENSE_RANK`:

```sql
WITH ranked AS (
    SELECT emp_name, salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT emp_name, salary FROM ranked WHERE rnk = 3;
```

| emp_name | salary |
|---|---|
| Ravi | 95000 |

| Point | LIMIT / OFFSET | Correlated subquery | DENSE_RANK |
|---|---|---|---|
| Per group | No | Yes | Yes, with `PARTITION BY` |
| Returns the employees, not just the value | Needs a join back | Yes | Yes |
| Tie handling | Through `DISTINCT` | Through `COUNT(DISTINCT)` | Pick `DENSE_RANK`, `RANK` or `ROW_NUMBER` on purpose |
| Work done | One sort | The inner query can run once per outer row, close to n x n comparisons, unless the optimizer rewrites it | One sort per partition |
| Readability | Good for one value | Hard to explain quickly | Clear |

The interviewer usually asks for the no-window version to check that you understand what "Nth highest" means with ties. In production code, the window function is the better choice.

## Follow-ups they ask

- **Why would anyone ask you not to use window functions?** Older engines like MySQL 5.7 do not have them, and the question tests whether you understand ranking and ties, not just the syntax.
- **Does `ORDER BY salary DESC` put NULLs first or last?** It depends on the engine. PostgreSQL and Oracle put NULLs first in descending order, so a NULL salary would become the "highest". SQLite, MySQL and SQL Server put them last. Filter them out, or use `NULLS LAST` where supported.
- **Can N be a parameter?** Yes, but some engines do not allow an expression in `LIMIT`, so `LIMIT 1 OFFSET N - 1` fails. Compute `N - 1` into a variable first, or use the correlated version, where N is just a number in the `WHERE`.
- **What if they want the Nth row, counting ties as separate rows?** Then drop `DISTINCT`, or use `ROW_NUMBER`. Ask which meaning they want before you write anything.
- **How would you speed up the correlated subquery on a big table?** An index on `salary` (or `dept, salary`) lets each inner count read a small range. Most of the time, switching to `DENSE_RANK` is the real fix.

## Common mistakes

- Forgetting `DISTINCT`, so ties shift the answer.
- Using `OFFSET N` instead of `OFFSET N - 1`.
- Letting NULL salaries in, which can make a NULL the top salary or match the correlated filter.
- Using `LIMIT` and expecting it to work per department.
- Returning no row when the test expects a single NULL row.

## Related questions

- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)
- [RANK vs DENSE_RANK vs ROW_NUMBER](sql-0004-rank-dense-rank-row-number.md)
- [Top 3 products by revenue in each category](sql-0006-top-3-products-per-category.md)
- [Employees who earn more than their manager](sql-0015-employees-earning-more-than-manager.md)
- [Median salary per department](sql-0016-median-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
