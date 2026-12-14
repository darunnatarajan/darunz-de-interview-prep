---
id: sql-0012
title: Pivot rows into columns with conditional aggregation
topic: sql/pivot
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [sql-live, online-assessment]
platforms: [generic-sql, sql-server, databricks, postgres]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Pivot rows into columns with conditional aggregation

## Question

A `quarterly_sales` table has one row per city, quarter and sale, with `city`, `quarter` (Q1 to Q4) and `revenue` in INR. Produce one row per city with a column for each quarter and a total column. Do it in a way that works on any SQL engine.

## 30-second answer

I use conditional aggregation. I `GROUP BY city`, and for each quarter I write `SUM(CASE WHEN quarter = 'Q1' THEN revenue ELSE 0 END) AS q1`, and the same for Q2 to Q4. The `CASE` keeps only that quarter's revenue, and `SUM` adds it up per city. This works on every engine. Some engines also have a `PIVOT` clause, but it is not standard and the syntax differs. I also decide whether a quarter with no sales should show 0 or NULL.

## Full answer

Sample data. Bengaluru has no Q3 row, Kochi has no Q2 or Q4, and Kochi has two Q1 rows.

| city | quarter | revenue |
|---|---|---|
| Chennai | Q1 | 450000 |
| Chennai | Q2 | 520000 |
| Chennai | Q3 | 480000 |
| Chennai | Q4 | 610000 |
| Bengaluru | Q1 | 700000 |
| Bengaluru | Q2 | 650000 |
| Bengaluru | Q4 | 800000 |
| Kochi | Q1 | 150000 |
| Kochi | Q1 | 30000 |
| Kochi | Q3 | 210000 |

```sql
SELECT city,
       SUM(CASE WHEN quarter = 'Q1' THEN revenue ELSE 0 END) AS q1,
       SUM(CASE WHEN quarter = 'Q2' THEN revenue ELSE 0 END) AS q2,
       SUM(CASE WHEN quarter = 'Q3' THEN revenue ELSE 0 END) AS q3,
       SUM(CASE WHEN quarter = 'Q4' THEN revenue ELSE 0 END) AS q4,
       SUM(revenue)                                           AS total
FROM quarterly_sales
GROUP BY city
ORDER BY total DESC;
```

Output (SQLite):

| city | q1 | q2 | q3 | q4 | total |
|---|---|---|---|---|---|
| Bengaluru | 700000 | 650000 | 0 | 800000 | 2150000 |
| Chennai | 450000 | 520000 | 480000 | 610000 | 2060000 |
| Kochi | 180000 | 0 | 210000 | 0 | 390000 |

Kochi's two Q1 rows are added together (150000 + 30000). Quarters with no rows show 0 because of `ELSE 0`.

**0 or NULL?** Without the `ELSE`, the `CASE` returns NULL for other quarters, and `SUM` of only NULLs is NULL. PostgreSQL and SQLite also support the `FILTER` clause, which does the same thing more neatly:

```sql
SELECT city,
       SUM(CASE WHEN quarter = 'Q2' THEN revenue END) AS q2_no_else,
       SUM(revenue) FILTER (WHERE quarter = 'Q2')      AS q2_filter
FROM quarterly_sales
GROUP BY city
ORDER BY city;
```

| city | q2_no_else | q2_filter |
|---|---|---|
| Bengaluru | 650000 | 650000 |
| Chennai | 520000 | 520000 |
| Kochi | NULL | NULL |

NULL says "no sales recorded", and 0 says "sales of zero". Pick the one the report needs.

The same pattern counts things. `COUNT` ignores NULL, so leave out the `ELSE`:

```sql
SELECT city,
       COUNT(CASE WHEN quarter IN ('Q1','Q2') THEN 1 END) AS h1_rows,
       COUNT(CASE WHEN quarter IN ('Q3','Q4') THEN 1 END) AS h2_rows
FROM quarterly_sales
GROUP BY city
ORDER BY city;
```

| city | h1_rows | h2_rows |
|---|---|---|
| Bengaluru | 2 | 1 |
| Chennai | 2 | 2 |
| Kochi | 2 | 1 |

**PIVOT clause.** Databricks (Spark SQL) has one (Databricks syntax, not run here):

```sql
SELECT *
FROM (SELECT city, quarter, revenue FROM quarterly_sales)
PIVOT (
    SUM(revenue) FOR quarter IN ('Q1' AS q1, 'Q2' AS q2, 'Q3' AS q3, 'Q4' AS q4)
);
```

SQL Server's version looks like this (SQL Server syntax, not run here):

```sql
SELECT city, [Q1], [Q2], [Q3], [Q4]
FROM (SELECT city, quarter, revenue FROM quarterly_sales) AS src
PIVOT (
    SUM(revenue) FOR quarter IN ([Q1], [Q2], [Q3], [Q4])
) AS p;
```

Two things to know about `PIVOT`:

- It groups by every input column that is not the pivot column or the value column. That is why the source is a subquery with only the three columns. If an extra column such as `sale_id` sneaks in, you get one row per sale instead of one per city.
- Missing combinations come out as NULL, not 0.

**Unpivot (columns back to rows).** The portable way is `UNION ALL`, one branch per column. With a `wide` table holding `city`, `q1` and `q2`:

```sql
SELECT city, 'Q1' AS quarter, q1 AS revenue FROM wide
UNION ALL
SELECT city, 'Q2', q2 FROM wide
ORDER BY city, quarter;
```

| city | quarter | revenue |
|---|---|---|
| Bengaluru | Q1 | 700000 |
| Bengaluru | Q2 | 650000 |
| Chennai | Q1 | 450000 |
| Chennai | Q2 | 520000 |
| Kochi | Q1 | 180000 |
| Kochi | Q2 | 0 |

SQL Server, Snowflake and Databricks also have an `UNPIVOT` clause.

## Follow-ups they ask

- **The list of quarters is not known in advance. What then?** Plain SQL needs the column names when the query is written. Build the query text dynamically (dynamic SQL, or Python generating the SQL), or keep the data long and let the BI tool pivot it.
- **Which is faster, CASE or PIVOT?** They usually produce a similar plan, a single scan with a group by. Check the execution plan on your engine.
- **Pivot two measures at once, revenue and order count.** Add a second set of `CASE` columns, for example `q1_orders`, `q2_orders`.
- **Why keep data long in the warehouse?** New categories need no table change, and filtering and joining are easier. Pivot at the reporting layer.

## Common mistakes

- Forgetting the `GROUP BY`, or grouping by `quarter` too, which gives one row per city and quarter again.
- Using `MAX(CASE ...)` when there can be several rows per cell. It returns one value instead of the total. Kochi Q1 would show 150000.
- Mixing up 0 and NULL for missing data without thinking about what the report means.
- Feeding extra columns into a `PIVOT` clause and getting more rows than expected.

## Related questions

- [Month-over-month revenue growth with LAG](sql-0009-month-over-month-growth-with-lag.md)
- [WHERE vs HAVING and the logical order of a SQL query](sql-0008-where-vs-having-and-execution-order.md)
- [UNION vs UNION ALL, and COUNT(*) vs COUNT(col) vs COUNT(DISTINCT col)](sql-0014-union-vs-union-all-and-count-variants.md)

---

**Darunz** · Darun N · Chennai
