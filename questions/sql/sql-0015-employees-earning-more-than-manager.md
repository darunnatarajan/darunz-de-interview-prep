---
id: sql-0015
title: Employees who earn more than their manager
topic: sql/self-join
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment, screening]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Employees who earn more than their manager

## Question

An `employees` table has `emp_id`, `emp_name`, `salary` and `manager_id`, where `manager_id` is the `emp_id` of that person's manager. Write a query that lists every employee who earns more than their own manager, with the manager's name and salary.

## 30-second answer

The manager is just another row in the same table, so I join the table to itself. I give it two aliases, `e` for the employee and `m` for the manager, and join on `e.manager_id = m.emp_id`. Then I filter with `WHERE e.salary > m.salary`. An inner join is right here, because someone with no manager cannot earn more than their manager.

## Full answer

Sample data (salaries in INR per month):

| emp_id | emp_name | salary | manager_id |
|---|---|---|---|
| 1 | Lakshmi | 250000 | NULL |
| 2 | Vijay | 140000 | 1 |
| 3 | Nandhini | 160000 | 1 |
| 4 | Karthik | 150000 | 2 |
| 5 | Fathima | 120000 | 2 |
| 6 | Sanjay | 160000 | 3 |
| 7 | Rohit | 155000 | 4 |
| 8 | Anitha | 90000 | 99 |

Anitha's `manager_id` is 99, which does not exist. That is bad data, and it is here on purpose.

```sql
SELECT e.emp_id,
       e.emp_name,
       e.salary,
       m.emp_name AS manager_name,
       m.salary   AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary
ORDER BY e.emp_id;
```

Output (SQLite):

| emp_id | emp_name | salary | manager_name | manager_salary |
|---|---|---|---|---|
| 4 | Karthik | 150000 | Vijay | 140000 |
| 7 | Rohit | 155000 | Karthik | 150000 |

How to read the join:

- Each row of `e` looks for the row in `m` whose `emp_id` equals its `manager_id`. That matched row is the manager.
- Lakshmi has a NULL `manager_id`. `NULL = anything` is never true, so she finds no match and drops out. That is correct.
- Anitha points to manager 99, which is missing, so she also drops out.
- Sanjay earns exactly the same as Nandhini (160000). He is not in the result, because the question says "more than", and `>` is strict.

**The same thing with a correlated subquery.** Some people write it this way. It gives the same rows but cannot show the manager's name without a second subquery.

```sql
SELECT e.emp_id, e.emp_name, e.salary
FROM employees e
WHERE e.salary > (SELECT m.salary
                  FROM employees m
                  WHERE m.emp_id = e.manager_id)
ORDER BY e.emp_id;
```

| emp_id | emp_name | salary |
|---|---|---|
| 4 | Karthik | 150000 |
| 7 | Rohit | 155000 |

The join is usually preferred. It is easier to read, and it lets you return columns from both sides.

## Follow-ups they ask

- **Count, for each manager, how many reports earn more than them.** Use the same join and filter, then `GROUP BY m.emp_name` with `COUNT(*)`. Here Vijay and Karthik each get 1.
- **Find employees whose manager id points to nobody.** `LEFT JOIN employees m ON e.manager_id = m.emp_id` and keep rows `WHERE e.manager_id IS NOT NULL AND m.emp_id IS NULL`. On this data it returns Anitha with manager id 99. This is a good data quality check for any parent and child table.
- **Who earns more than their manager's manager?** Join a third copy: `JOIN employees g ON m.manager_id = g.emp_id` and compare `e.salary > g.salary`. On this data only Rohit (155000) beats Vijay (140000), his skip-level manager.
- **Who earns more than anyone above them in the chain, at any level?** A fixed number of self joins cannot do that. Use a recursive CTE to walk up the chain, then compare.
- **What if the salary is in a separate table with history?** Join each side to the salary table on the current row (for example where `end_date IS NULL`) before comparing, or you will compare old salaries.

## Common mistakes

- Joining the wrong way round, `e.emp_id = m.manager_id`, which pairs each manager with their reports and flips the meaning.
- Using `LEFT JOIN` and then filtering on `m.salary` in `WHERE`, which quietly turns it back into an inner join and confuses the reader.
- Using `>=` when the question says "more than", or not asking which one they want.
- Forgetting table aliases, so `salary` is ambiguous and the query fails.

## Related questions

- [Employee and manager hierarchy with a recursive CTE](sql-0011-recursive-cte-employee-hierarchy.md)
- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)
- [Find the Nth highest salary without window functions](sql-0020-nth-highest-salary-without-window-functions.md)
- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
