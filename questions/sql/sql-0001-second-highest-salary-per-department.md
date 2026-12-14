---
id: sql-0001
title: Find the second highest salary in each department
topic: sql/window-functions
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment, screening]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Find the second highest salary in each department

## Question

You have an `employees` table with `emp_id`, `emp_name`, `dept` and `salary`. Write a query that returns the employee or employees with the second highest salary in each department.

## 30-second answer

I rank salaries inside each department with `DENSE_RANK()` ordered by salary descending, then keep the rows where the rank is 2. I use `DENSE_RANK` and not `ROW_NUMBER`, because if two people share the top salary, the next salary down is still the second highest, and anyone tied at that salary should be returned.

## Full answer

Sample data:

| emp_id | emp_name | dept | salary |
|---|---|---|---|
| 1 | Priya | Data | 120000 |
| 2 | Arun | Data | 150000 |
| 3 | Kavya | Data | 150000 |
| 4 | Ravi | Data | 95000 |
| 5 | Meena | Sales | 80000 |
| 6 | Suresh | Sales | 70000 |
| 7 | Divya | HR | 60000 |

```sql
WITH ranked AS (
    SELECT emp_name,
           dept,
           salary,
           DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT dept, emp_name, salary
FROM ranked
WHERE rnk = 2
ORDER BY dept, emp_name;
```

Output:

| dept | emp_name | salary |
|---|---|---|
| Data | Priya | 120000 |
| Sales | Suresh | 70000 |

Why each part matters:

- `PARTITION BY dept` restarts the ranking for every department.
- `ORDER BY salary DESC` puts the highest salary at rank 1.
- `DENSE_RANK` gives Arun and Kavya rank 1 and Priya rank 2. `RANK` would give Priya rank 3 (it leaves a gap after a tie), and `ROW_NUMBER` would give one of Arun or Kavya rank 2, which is wrong.
- HR has one employee, so it has no rank 2 and no row in the output.

## Follow-ups they ask

- **Show every department, with NULL where there is no second salary.** Start from the list of departments and `LEFT JOIN` the rank-2 rows to it.
- **Make it the Nth highest.** Replace `2` with a parameter.
- **Solve it without window functions.** Use a correlated subquery: keep rows where exactly one distinct salary in the same department is higher, `WHERE 1 = (SELECT COUNT(DISTINCT e2.salary) FROM employees e2 WHERE e2.dept = e.dept AND e2.salary > e.salary)`.
- **What happens with NULL salaries?** Most engines sort NULLs first or last depending on the engine and direction. Filter them out or use `NULLS LAST` where supported.

## Common mistakes

- Using `ROW_NUMBER`, which breaks on ties.
- Using `LIMIT 1 OFFSET 1`, which only works for the whole table, not per department.
- Forgetting `PARTITION BY`, which ranks across the whole company.

## Related questions

- [Longest streak of consecutive login days per user](sql-0002-longest-consecutive-login-streak.md)

---

**Darunz** · Darun N · Chennai
