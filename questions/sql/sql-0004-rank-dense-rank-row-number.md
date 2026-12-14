---
id: sql-0004
title: RANK vs DENSE_RANK vs ROW_NUMBER
topic: sql/window-functions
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

# RANK vs DENSE_RANK vs ROW_NUMBER

## Question

What is the difference between `ROW_NUMBER()`, `RANK()` and `DENSE_RANK()`? Show it on a table of exam marks that has ties, and tell me when you would use each one.

## 30-second answer

All three number rows in the order I give in `OVER (ORDER BY ...)`. They only differ on ties. `ROW_NUMBER` gives every row a different number, even when values tie. `RANK` gives tied rows the same number and then skips numbers, like 1, 2, 2, 4. `DENSE_RANK` gives tied rows the same number with no gap, like 1, 2, 2, 3. I use `ROW_NUMBER` to pick exactly one row, such as removing duplicates, and `DENSE_RANK` for questions like "the Nth highest value".

## Full answer

Sample data:

| student | marks |
|---|---|
| Anitha | 95 |
| Bala | 92 |
| Charan | 92 |
| Deepa | 88 |
| Ezhil | 85 |
| Farhan | 85 |
| Gowri | 80 |

```sql
SELECT student, marks,
       ROW_NUMBER() OVER (ORDER BY marks DESC) AS row_num,
       RANK()       OVER (ORDER BY marks DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY marks DESC) AS dense_rnk
FROM exam_scores
ORDER BY marks DESC, student;
```

Output:

| student | marks | row_num | rnk | dense_rnk |
|---|---|---|---|---|
| Anitha | 95 | 1 | 1 | 1 |
| Bala | 92 | 2 | 2 | 2 |
| Charan | 92 | 3 | 2 | 2 |
| Deepa | 88 | 4 | 4 | 3 |
| Ezhil | 85 | 5 | 5 | 4 |
| Farhan | 85 | 6 | 5 | 4 |
| Gowri | 80 | 7 | 7 | 5 |

How to read it:

- Bala and Charan tie on 92. `ROW_NUMBER` still gives them 2 and 3. Which of them gets 2 is not guaranteed, because the `ORDER BY` does not separate them.
- `RANK` gives both of them 2, then jumps to 4 for Deepa, because two people are ahead of her. `RANK` answers "how many rows are above me, plus one".
- `DENSE_RANK` gives both 2 and Deepa 3. It answers "which distinct value am I", so it counts distinct marks, not people.

The choice changes the answer to "top 3 students". Filtering `rnk <= 3` returns:

| student | marks | rnk |
|---|---|---|
| Anitha | 95 | 1 |
| Bala | 92 | 2 |
| Charan | 92 | 2 |

Filtering `dense_rnk <= 3` returns four rows, because Deepa's 88 is the third highest distinct mark:

| student | marks | dense_rnk |
|---|---|---|
| Anitha | 95 | 1 |
| Bala | 92 | 2 |
| Charan | 92 | 2 |
| Deepa | 88 | 3 |

`ROW_NUMBER() <= 3` would return exactly three rows, and drop one of Bala or Charan at random. Ask the interviewer how ties should be handled before you pick.

When to use each:

| Need | Function |
|---|---|
| Exactly one row per group (dedupe, latest record) | `ROW_NUMBER` |
| Competition style ranking, where a tie uses up places | `RANK` |
| Nth highest distinct value, top N distinct values | `DENSE_RANK` |

## Follow-ups they ask

- **How do you make ROW_NUMBER give the same result every run?** Add a tie-breaker column to the `ORDER BY`, for example `ORDER BY marks DESC, student`.
- **Rank inside each class instead of the whole school.** Add `PARTITION BY class`. The numbering restarts at 1 for each class.
- **Can you use these in a WHERE clause?** No. Window functions are computed after `WHERE`. Wrap the query in a subquery or CTE and filter outside, or use `QUALIFY` in engines that have it, such as Snowflake and Databricks.
- **What is NTILE?** `NTILE(4)` splits the ordered rows into 4 groups of nearly equal size and returns the group number, useful for quartiles.

## Common mistakes

- Using `ROW_NUMBER` for "Nth highest salary". Ties make it return the wrong person.
- Assuming the order between tied rows is stable without a tie-breaker.
- Forgetting `PARTITION BY` when the question says "per department" or "per category".

## Related questions

- [Find the second highest salary in each department](sql-0001-second-highest-salary-per-department.md)
- [Top 3 products by revenue in each category](sql-0006-top-3-products-per-category.md)
- [Delete duplicate rows and keep only one copy](sql-0003-delete-duplicate-rows.md)

---

**Darunz** · Darun N · Chennai
