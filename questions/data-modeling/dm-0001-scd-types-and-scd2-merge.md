---
id: dm-0001
title: Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE
topic: data-modeling/slowly-changing-dimensions
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, azure-data-engineer, lakehouse-platform-engineer, etl-bi-developer]
rounds: [data-modeling, sql-live, scenario]
platforms: [delta-lake, databricks, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE

## Question

What are slowly changing dimensions? Explain Type 1, Type 2 and Type 3 with an example, and write the load for a Type 2 customer dimension.

## 30-second answer

A slowly changing dimension is a dimension whose attributes change now and then, like a customer's city. Type 1 overwrites the old value, so there is no history. Type 2 closes the old row and inserts a new one, with start and end dates and a current flag, so facts can join to the version that was true at the time. Type 3 keeps a "previous value" column, so only one earlier value is kept. I load Type 2 with one `MERGE`: it expires the changed current rows and inserts the new versions in the same statement.

## Full answer

Example: customer 42 moves from Chennai to Bengaluru on 2026-12-01.

| Type | What happens | Table after the change |
|---|---|---|
| 1 | Overwrite | one row: 42, Bengaluru |
| 2 | Expire old row, insert new row | 42, Chennai, 2025-03-10 to 2026-12-01, current = false; 42, Bengaluru, 2026-12-01 to NULL, current = true |
| 3 | Keep the previous value in a column | one row: 42, city = Bengaluru, previous_city = Chennai |

Use Type 1 for corrections and attributes nobody reports on historically (a phone number typo). Use Type 2 when reports must show the value as it was at the time of the fact (sales by the customer's city at order time). Type 3 is rare; it fits a single planned change such as a sales territory reorganization.

**Type 2 load with Delta Lake `MERGE`.** `stg_customer` holds the latest snapshot with `customer_id`, `city`, `email` and `effective_date`. The trick is to send each changed customer twice: once with its key, to expire the current row, and once with a NULL key, so it does not match and gets inserted as the new current row.

```sql
MERGE INTO dim_customer AS t
USING (
    -- 1. every staged row, keyed by customer_id:
    --    expires the current row if something changed; inserts brand-new customers
    SELECT s.customer_id AS merge_key, s.*
    FROM stg_customer s

    UNION ALL

    -- 2. changed customers again, with a NULL key, so they are inserted as the new version
    SELECT NULL AS merge_key, s.*
    FROM stg_customer s
    JOIN dim_customer d
      ON s.customer_id = d.customer_id
     AND d.is_current = true
    WHERE NOT (s.city <=> d.city AND s.email <=> d.email)
) AS src
ON t.customer_id = src.merge_key AND t.is_current = true
WHEN MATCHED AND NOT (t.city <=> src.city AND t.email <=> src.email) THEN
    UPDATE SET t.is_current = false,
               t.end_date   = src.effective_date
WHEN NOT MATCHED THEN
    INSERT (customer_id, city, email, effective_date, end_date, is_current)
    VALUES (src.customer_id, src.city, src.email, src.effective_date, NULL, true);
```

`<=>` is the NULL-safe equals operator in Spark SQL, so a change from NULL to a value is detected. In standard SQL the same check is `IS NOT DISTINCT FROM`.

On Databricks, Lakeflow declarative pipelines can do this declaratively with AUTO CDC (formerly APPLY CHANGES) and SCD type 2, which also handles out-of-order records using a sequence column.

## Follow-ups they ask

- **How do facts join to a Type 2 dimension?** Either store the dimension's surrogate key on the fact at load time, or join on the business key where the fact date falls between `effective_date` and `end_date`.
- **Why a surrogate key?** The business key repeats across versions, so each version needs its own key.
- **What if the same customer changes twice in one batch?** Keep only the latest row per key in the staging step, or use a sequence-aware method such as AUTO CDC.
- **What is Type 4 or Type 6?** Type 4 keeps history in a separate table; Type 6 combines 1, 2 and 3.

## Common mistakes

- Comparing columns with `=`, which misses changes to or from NULL.
- Running the update and the insert as two separate statements without a transaction, which can leave a customer with no current row if the second fails.
- Forgetting to filter on `is_current = true`, which updates old history rows.

## Related questions

- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
