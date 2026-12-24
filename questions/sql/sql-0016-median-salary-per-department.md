---
id: sql-0016
title: Median salary per department
topic: sql/window-functions
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment]
platforms: [generic-sql, postgres, sql-server, mysql, snowflake, spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Median salary per department

## Question

An `employees` table has `emp_id`, `emp_name`, `dept` and `salary`. Write a query that returns the median salary of each department. First do it in a way that works on any engine with window functions. Then show the built-in function your engine has for it.

## 30-second answer

The median is the middle value after sorting. I number the salaries inside each department with `ROW_NUMBER()` and also get the count with `COUNT(*) OVER`. For an odd count the middle row is position `(cnt + 1) / 2`. For an even count it is the average of positions `cnt / 2` and `cnt / 2 + 1`. Filtering on `rn IN ((cnt + 1) / 2, (cnt + 2) / 2)` with integer division covers both cases, and `AVG` of those rows gives the median. Where the engine has it, I would just use `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)`, or `MEDIAN()` in Snowflake and Spark.

## Full answer

Sample data (INR per month):

| emp_id | emp_name | dept | salary |
|---|---|---|---|
| 1 | Priya | Data | 120000 |
| 2 | Arun | Data | 150000 |
| 3 | Kavya | Data | 90000 |
| 4 | Ravi | Data | 200000 |
| 5 | Meena | Sales | 80000 |
| 6 | Suresh | Sales | 70000 |
| 7 | Gopal | Sales | 95000 |
| 8 | Divya | HR | 60000 |
| 9 | Harish | Data | NULL |

Data has 4 known salaries (even), Sales has 3 (odd), HR has 1. Harish has no salary yet.

**Approach 1: window functions (portable)**

```sql
WITH ordered AS (
    SELECT dept,
           salary,
           ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary) AS rn,
           COUNT(*)     OVER (PARTITION BY dept)                 AS cnt
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT dept,
       AVG(salary) AS median_salary,
       MAX(cnt)    AS employees
FROM ordered
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2)
GROUP BY dept
ORDER BY dept;
```

Output (SQLite):

| dept | median_salary | employees |
|---|---|---|
| Data | 135000.0 | 4 |
| HR | 60000.0 | 1 |
| Sales | 80000.0 | 3 |

Why the filter works. `cnt` is an integer, so `/` is integer division here:

| cnt | (cnt + 1) / 2 | (cnt + 2) / 2 | Rows kept |
|---|---|---|---|
| 4 | 2 | 3 | Positions 2 and 3, averaged |
| 3 | 2 | 2 | Position 2 only |
| 1 | 1 | 1 | Position 1 only |

For Data the sorted salaries are 90000, 120000, 150000, 200000. Positions 2 and 3 are 120000 and 150000, and their average is 135000. The mean of Data is 140000, pulled up by Ravi's 200000. That is the usual reason people ask for the median: one high value does not move it much.

The `WHERE salary IS NOT NULL` matters. Without it, Harish would be counted in `cnt` and would take a position, and the middle would shift.

**Approach 2: built-in functions (not run here, SQLite in this test has no `PERCENTILE_CONT`)**

PostgreSQL and Snowflake, as an ordered-set aggregate:

```sql
SELECT dept,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
FROM employees
GROUP BY dept
ORDER BY dept;
```

SQL Server only has it as a window function, so you get one row per employee and need `DISTINCT`:

```sql
SELECT DISTINCT dept,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)
           OVER (PARTITION BY dept) AS median_salary
FROM employees;
```

Snowflake also has `MEDIAN(salary)`. Spark SQL and Databricks have `percentile(salary, 0.5)` for an exact answer, `median(salary)` in Spark 3.4 and later, and `percentile_approx(salary, 0.5)` for a fast estimate on big data. On this sample data the exact functions should return the same three values as Approach 1, because all of them ignore NULLs.

| Engine | What to use |
|---|---|
| PostgreSQL | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)` with `GROUP BY` |
| SQL Server | Same function, but only with `OVER (PARTITION BY ...)` |
| Snowflake | `MEDIAN(salary)` or `PERCENTILE_CONT` |
| Spark SQL, Databricks | `percentile`, `median` (3.4+), `percentile_approx` |
| MySQL 8 | No percentile function. Use Approach 1, and write `DIV 2` instead of `/ 2` |
| SQLite | Approach 1 |

**PERCENTILE_CONT vs PERCENTILE_DISC.** `CONT` interpolates, so for an even count it can return a value that nobody earns (135000 here). `DISC` returns a real value from the data, the first one whose cumulative share reaches 0.5. For Data that is 120000.

## Follow-ups they ask

- **Why not just use AVG?** The mean is pulled by outliers. One director on a very high salary moves the mean a lot and the median very little. For pay, delivery times or order values, the median is usually the fairer "typical" number.
- **The query runs on MySQL and the median looks wrong. Why?** MySQL's `/` returns a decimal. For a count of 4 the two positions become 2.5 and 3.0, so only row 3 matches, and Data shows 150000 instead of 135000. Odd counts still look right, which hides the bug. Use `DIV`, or `FLOOR`.
- **How would you get the 90th percentile?** `PERCENTILE_CONT(0.9)` where available. In the window approach, keep the row at position `CEIL(0.9 * cnt)`, which is the nearest-rank method.
- **Data has 2 billion rows in Spark. Exact or approximate?** Approximate. `percentile_approx` uses a small sketch per partition and avoids a full sort. Its `accuracy` argument trades memory for precision. Use the exact one only when the business needs the exact value.
- **What about ties in salary?** Ties do not matter for the median. `ROW_NUMBER` still gives each row its own position, and the middle positions hold the same values whichever tied row is first.

## Common mistakes

- Using `RANK` or `DENSE_RANK` for the positions, which repeat on ties and break the middle-row math.
- Counting NULL salaries in `cnt`.
- Writing `PERCENTILE_CONT` with `GROUP BY` on SQL Server, where it is only a window function.
- Forgetting that even counts need the average of two rows.

## Related questions

- [RANK vs DENSE_RANK vs ROW_NUMBER](sql-0004-rank-dense-rank-row-number.md)
- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)
- [Running total and 7-day moving average of daily sales](sql-0005-running-total-and-moving-average.md)
- [WHERE vs HAVING and the logical order of a SQL query](sql-0008-where-vs-having-and-execution-order.md)

---

**Darunz** · Darun N · Chennai
