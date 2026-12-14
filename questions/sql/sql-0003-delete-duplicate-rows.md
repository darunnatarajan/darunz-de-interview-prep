---
id: sql-0003
title: Delete duplicate rows and keep only one copy
topic: sql/deduplication
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, screening]
platforms: [generic-sql, sql-server, postgres, databricks, snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Delete duplicate rows and keep only one copy

## Question

A `customers_raw` table was loaded twice by mistake, and some customers also got a newer record later. Rows with the same `email` are duplicates. Delete the extra rows so that only the latest record for each email stays in the table.

## 30-second answer

I number the rows inside each email with `ROW_NUMBER()`, ordered by `loaded_at` descending, so the newest row gets 1. Every row with a number above 1 is an extra copy, so I delete those rows using their unique `row_id`. I add a tie-breaker to the `ORDER BY` so the same row is kept every time, and I run the query as a `SELECT` first to see exactly what will be deleted.

## Full answer

The tricky part of a delete is that it needs a way to point at one exact row. If the table has a unique column (here `row_id`), use it. If it does not, use the engine's hidden row address (`rowid` in SQLite, `ctid` in PostgreSQL), or write a clean copy of the table instead of deleting.

Sample data:

| row_id | email | cust_name | city | loaded_at |
|---|---|---|---|---|
| 1 | priya@mail.com | Priya | Chennai | 2026-11-01 09:00 |
| 2 | arun@mail.com | Arun | Madurai | 2026-11-01 09:00 |
| 3 | priya@mail.com | Priya | Chennai | 2026-11-02 09:00 |
| 4 | kavya@mail.com | Kavya | Coimbatore | 2026-11-01 09:00 |
| 5 | priya@mail.com | Priya | Bengaluru | 2026-11-03 09:00 |
| 6 | arun@mail.com | Arun | Madurai | 2026-11-01 09:00 |

**Step 1: preview what will be kept and what will go.**

```sql
SELECT row_id, email, loaded_at,
       ROW_NUMBER() OVER (PARTITION BY email
                          ORDER BY loaded_at DESC, row_id DESC) AS rn
FROM customers_raw
ORDER BY email, rn;
```

Output:

| row_id | email | loaded_at | rn |
|---|---|---|---|
| 6 | arun@mail.com | 2026-11-01 09:00 | 1 |
| 2 | arun@mail.com | 2026-11-01 09:00 | 2 |
| 4 | kavya@mail.com | 2026-11-01 09:00 | 1 |
| 5 | priya@mail.com | 2026-11-03 09:00 | 1 |
| 3 | priya@mail.com | 2026-11-02 09:00 | 2 |
| 1 | priya@mail.com | 2026-11-01 09:00 | 3 |

Arun's two rows have the same `loaded_at`. The tie-breaker `row_id DESC` decides which one stays, so the result is the same on every run.

**Step 2: delete every row where rn is greater than 1.**

```sql
DELETE FROM customers_raw
WHERE row_id IN (
    SELECT row_id
    FROM (
        SELECT row_id,
               ROW_NUMBER() OVER (PARTITION BY email
                                  ORDER BY loaded_at DESC, row_id DESC) AS rn
        FROM customers_raw
    ) AS ranked
    WHERE rn > 1
);
```

Three rows are deleted. The table now holds:

| row_id | email | cust_name | city | loaded_at |
|---|---|---|---|---|
| 4 | kavya@mail.com | Kavya | Coimbatore | 2026-11-01 09:00 |
| 5 | priya@mail.com | Priya | Bengaluru | 2026-11-03 09:00 |
| 6 | arun@mail.com | Arun | Madurai | 2026-11-01 09:00 |

**Step 3: check.** This should return no rows:

```sql
SELECT email, COUNT(*) AS cnt
FROM customers_raw
GROUP BY email
HAVING COUNT(*) > 1;
```

The queries above were run on SQLite. Other engines:

SQL Server lets you delete straight through the CTE (SQL Server syntax, not run here):

```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY email
                              ORDER BY loaded_at DESC, row_id DESC) AS rn
    FROM customers_raw
)
DELETE FROM ranked
WHERE rn > 1;
```

When the rows are full copies with no unique column, SQLite can use its hidden `rowid`. Table `t` has `('a@x','Chennai')` twice and `('b@x','Salem')` once:

```sql
DELETE FROM t
WHERE rowid NOT IN (
    SELECT MIN(rowid)
    FROM t
    GROUP BY email, city
);
```

Output after the delete:

| rowid | email | city |
|---|---|---|
| 1 | a@x | Chennai |
| 3 | b@x | Salem |

In a lakehouse or cloud warehouse it is common to write a clean table instead of deleting row by row. Databricks and Snowflake support `QUALIFY`, which filters on a window function directly (Databricks / Snowflake syntax, not run here):

```sql
CREATE OR REPLACE TABLE customers_clean AS
SELECT *
FROM customers_raw
QUALIFY ROW_NUMBER() OVER (PARTITION BY email
                           ORDER BY loaded_at DESC, row_id DESC) = 1;
```

## Follow-ups they ask

- **Keep the oldest row instead.** Change the order to `loaded_at ASC`.
- **Most of a 500 million row table is duplicated. Still use DELETE?** Usually no. Deleting most of a table is slow and writes a lot of log. Writing the `rn = 1` rows into a new table and swapping it in is often faster.
- **Can you do it with GROUP BY instead?** Yes, keep `MIN(row_id)` per email and delete the rest. It works, but it can only pick by id. `ROW_NUMBER()` lets you pick by any rule, such as the latest timestamp.
- **How do you stop duplicates coming back?** In an OLTP database, add a unique constraint. In Snowflake and Databricks, primary key constraints are not enforced, so the pipeline must handle it, for example by de-duplicating in staging and loading with `MERGE`.

## Common mistakes

- Running the delete without previewing it first, or outside a transaction where you cannot roll back.
- No tie-breaker in the `ORDER BY`. When two rows have the same timestamp, a different row may survive on each run.
- Using `RANK()` or `DENSE_RANK()`. Tied rows both get 1, so neither is deleted.
- Partitioning by the wrong columns, for example every column, when the business key is only `email`.

## Related questions

- [RANK vs DENSE_RANK vs ROW_NUMBER](sql-0004-rank-dense-rank-row-number.md)
- [Top 3 products by revenue in each category](sql-0006-top-3-products-per-category.md)
- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
