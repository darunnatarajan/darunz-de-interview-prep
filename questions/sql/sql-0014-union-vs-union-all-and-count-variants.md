---
id: sql-0014
title: UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)
topic: sql/set-operations
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [screening, online-assessment, sql-live]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)

## Question

What is the difference between `UNION` and `UNION ALL`? And what is the difference between `COUNT(*)`, `COUNT(column)` and `COUNT(DISTINCT column)`? Show both on a small example that has duplicates and NULLs.

## 30-second answer

`UNION ALL` stacks the results of two queries and keeps every row. `UNION` stacks them and then removes duplicate rows, which needs an extra sort or hash step, so it is slower. I use `UNION ALL` unless I really need duplicates removed. For counting, `COUNT(*)` counts rows, including rows full of NULLs. `COUNT(col)` counts rows where that column is not NULL. `COUNT(DISTINCT col)` counts the different non-NULL values.

## Full answer

Sample data. Customer 3 appears twice in the store table and once online. Customer 5 has a NULL city.

`store_customers`:

| cust_id | city |
|---|---|
| 1 | Chennai |
| 2 | Madurai |
| 3 | Chennai |
| 3 | Chennai |

`online_customers`:

| cust_id | city |
|---|---|
| 3 | Chennai |
| 4 | Pune |
| 5 | NULL |

**UNION:**

```sql
SELECT cust_id, city FROM store_customers
UNION
SELECT cust_id, city FROM online_customers
ORDER BY cust_id;
```

| cust_id | city |
|---|---|
| 1 | Chennai |
| 2 | Madurai |
| 3 | Chennai |
| 4 | Pune |
| 5 | NULL |

**UNION ALL:**

```sql
SELECT cust_id, city FROM store_customers
UNION ALL
SELECT cust_id, city FROM online_customers
ORDER BY cust_id;
```

| cust_id | city |
|---|---|
| 1 | Chennai |
| 2 | Madurai |
| 3 | Chennai |
| 3 | Chennai |
| 3 | Chennai |
| 4 | Pune |
| 5 | NULL |

Points to note:

- `UNION` removes duplicates across the whole result, including the duplicate that was inside `store_customers` itself, not only rows that appear in both tables.
- A duplicate means the whole row is the same in every column.
- For removing duplicates, `UNION` treats two NULLs as equal, even though `NULL = NULL` is not true in a `WHERE` clause.
- Both queries must return the same number of columns, with compatible types. Columns are matched by position, not by name. The column names come from the first query. If the counts differ, SQLite gives: `SELECTs to the left and right of UNION do not have the same number of result columns`.
- `ORDER BY` goes once, at the end, and sorts the combined result.

**The three COUNTs** on the 7 combined rows:

```sql
WITH all_rows AS (
    SELECT cust_id, city FROM store_customers
    UNION ALL
    SELECT cust_id, city FROM online_customers
)
SELECT COUNT(*)                AS count_star,
       COUNT(city)             AS count_city,
       COUNT(DISTINCT city)    AS count_distinct_city,
       COUNT(DISTINCT cust_id) AS count_distinct_cust
FROM all_rows;
```

| count_star | count_city | count_distinct_city | count_distinct_cust |
|---|---|---|---|
| 7 | 6 | 3 | 5 |

- `COUNT(*)` = 7: every row.
- `COUNT(city)` = 6: the NULL city of customer 5 is skipped.
- `COUNT(DISTINCT city)` = 3: Chennai, Madurai and Pune. NULL is not counted as a value.
- `COUNT(DISTINCT cust_id)` = 5: customers 1 to 5.

Grouped, the difference shows per group:

```sql
SELECT city, COUNT(*) AS rows_cnt, COUNT(city) AS city_cnt
FROM (
    SELECT city FROM store_customers
    UNION ALL
    SELECT city FROM online_customers
) AS t
GROUP BY city
ORDER BY city;
```

| city | rows_cnt | city_cnt |
|---|---|---|
| NULL | 1 | 0 |
| Chennai | 4 | 4 |
| Madurai | 1 | 1 |
| Pune | 1 | 1 |

`GROUP BY` puts all NULLs into one group. `COUNT(*)` counts its row, `COUNT(city)` gives 0.

On an empty table or an empty filter, `COUNT(*)` returns 0, not NULL. `SUM` over no rows returns NULL.

## Follow-ups they ask

- **Is COUNT(1) faster than COUNT(*)?** In major engines they mean the same thing and run the same way. `COUNT(*)` states the intent most clearly.
- **When would you use UNION on purpose?** When you combine sources that overlap and you want each row once, for example a distinct list of customer ids from two systems. Even then, an explicit `SELECT DISTINCT` over a `UNION ALL` shows the intent clearly.
- **COUNT(DISTINCT) is slow on billions of rows. What can you do?** Use an approximate function if an estimate is fine, such as `approx_count_distinct` in Spark and Databricks or `APPROX_COUNT_DISTINCT` in Snowflake and SQL Server. Or pre-aggregate distinct values per day and combine them.
- **How do you count distinct over two columns?** Some engines accept `COUNT(DISTINCT a, b)` (MySQL, for example). The portable way is `SELECT COUNT(*) FROM (SELECT DISTINCT a, b FROM t) x`.
- **What are INTERSECT and EXCEPT?** `INTERSECT` keeps rows found in both queries, `EXCEPT` keeps rows from the first that are not in the second. Both remove duplicates by default.

## Common mistakes

- Using `UNION` by habit and paying for a sort that is not needed, or silently losing real duplicate rows such as two identical payments.
- Expecting `UNION` to match columns by name.
- Expecting `COUNT(col)` to count NULLs, or `COUNT(DISTINCT col)` to count NULL as one value.
- Putting an `ORDER BY` inside each branch of a `UNION` instead of once at the end.

## Related questions

- [WHERE vs HAVING and the logical order of a SQL query](sql-0008-where-vs-having-and-execution-order.md)
- [Customers who bought in January but not in February](sql-0010-bought-in-january-not-february.md)
- [SQL join types and how many rows a join returns](sql-0007-join-types-and-row-counts.md)

---

**Darunz** · Darun N · Chennai
