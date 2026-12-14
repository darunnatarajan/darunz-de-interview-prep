---
id: dm-0005
title: Surrogate keys vs natural keys
topic: data-modeling/keys
level: [fresher, 1-3y, 3-5y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer, lakehouse-platform-engineer]
rounds: [screening, data-modeling, sql-live]
platforms: [generic-sql, delta-lake, databricks, spark]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Surrogate keys vs natural keys

## Question

What is the difference between a surrogate key and a natural key? Why do dimension tables in a warehouse usually use surrogate keys, and how do you generate them?

## 30-second answer

A natural key, also called a business key, comes from the source system and means something, like a customer id from the app or a GSTIN. A surrogate key is a meaningless number the warehouse creates for each dimension row. I use surrogate keys in dimensions because one customer can have many rows in an SCD Type 2 table, because two source systems can reuse the same id, and because it lets me add an "unknown" row for facts that arrive before their dimension. I still keep the natural key as a column, since that is how I look up the surrogate key when loading facts.

## Full answer

| | Natural key | Surrogate key |
|---|---|---|
| Comes from | Source system or real world | The warehouse or pipeline |
| Meaning | Has business meaning (customer id, PAN, email, SKU) | None, just a number or hash |
| Unique per | Business entity | Dimension row (one per version in SCD2) |
| Can change? | Yes, sources sometimes change or reuse ids | No, never changes once assigned |
| Used for | Matching incoming data | Joining facts to dimensions |

### Why surrogate keys

1. **History.** In an SCD Type 2 dimension, customer `C-501` has one row in Chennai and a newer row in Bengaluru. The natural key repeats, so each version needs its own key.
2. **Many sources.** The app and the call-centre system may both have a customer `1001` who are different people. A surrogate key gives each a distinct row.
3. **Protection from source changes.** If the source renumbers its ids or changes their format, only the dimension's mapping changes. Facts keep their keys.
4. **Unknown and late members.** A reserved row such as `-1 = Unknown` lets a fact load even when its customer is not in the dimension yet, instead of dropping the fact or storing NULL.
5. **Join cost.** A single integer is small and fast to join compared with a long text key or a key made of several columns.

### Looking up the surrogate key when loading facts

`dim_customer` is a Type 2 dimension with an unknown row:

| customer_key | customer_id | city | effective_date | end_date | is_current |
|---|---|---|---|---|---|
| -1 | UNKNOWN | Unknown | 1900-01-01 | NULL | 1 |
| 1 | C-501 | Chennai | 2025-03-10 | 2026-12-01 | 0 |
| 2 | C-501 | Bengaluru | 2026-12-01 | NULL | 1 |
| 3 | C-502 | Coimbatore | 2025-06-01 | NULL | 1 |

Staged orders arrive with only the natural key:

| order_id | customer_id | order_date | amount_inr |
|---|---|---|---|
| 9001 | C-501 | 2026-11-20 | 1200 |
| 9002 | C-501 | 2026-12-05 | 800 |
| 9003 | C-502 | 2026-12-05 | 450 |
| 9004 | C-999 | 2026-12-05 | 300 |

The fact load picks the dimension version that was valid on the order date, and falls back to `-1`:

```sql
SELECT o.order_id,
       o.customer_id,
       o.order_date,
       COALESCE(d.customer_key, -1) AS customer_key,
       o.amount_inr
FROM stg_orders o
LEFT JOIN dim_customer d
       ON d.customer_id = o.customer_id
      AND o.order_date >= d.effective_date
      AND (d.end_date IS NULL OR o.order_date < d.end_date)
ORDER BY o.order_id;
```

Output (tested in SQLite):

| order_id | customer_id | order_date | customer_key | amount_inr |
|---|---|---|---|---|
| 9001 | C-501 | 2026-11-20 | 1 | 1200 |
| 9002 | C-501 | 2026-12-05 | 2 | 800 |
| 9003 | C-502 | 2026-12-05 | 3 | 450 |
| 9004 | C-999 | 2026-12-05 | -1 | 300 |

Order 9001 points to the Chennai version and 9002 to the Bengaluru version, so sales by city stay correct over time. Order 9004 loads with the unknown key and can be fixed later.

### How to generate surrogate keys

| Method | Good | Watch out for |
|---|---|---|
| Database sequence or identity column | Simple, small integers | In Delta Lake, an identity column gives unique values but not always consecutive ones, and on Databricks it limits concurrent writes to the table |
| `ROW_NUMBER()` plus the current max key | Works in any SQL engine | Two loads running at once can create the same keys |
| Hash of the natural key (and source system), such as `sha2(concat_ws('\|', source, customer_id), 256)` | Same input gives the same key every run, easy to compute in parallel | Longer key; for SCD2 you must add the version start date to the hash |
| Spark `monotonically_increasing_id()` | Unique within one run | Not consecutive and not stable between runs, so not a good dimension key on its own |

## Follow-ups they ask

- **Should facts store the surrogate key or the natural key?** The surrogate key. It fixes the exact dimension version at the time of the fact and keeps joins simple.
- **When is a natural key fine?** For small, stable reference data like country codes or currency codes, or in staging and Silver tables before dimensional modeling.
- **What is a late-arriving dimension?** A fact arrives before its dimension row. Load it with `-1`, or insert a placeholder dimension row with only the natural key and fill in attributes later, then the fact keeps a real key.
- **What is a smart key?** A key that encodes meaning, like `20261205` for a date. It is common and accepted for the date dimension, but avoid it elsewhere.
- **Do you need a surrogate key in a Type 1 dimension?** It is still useful for unknown rows and for multiple sources, though the natural key would be unique there.

## Common mistakes

- Dropping the natural key from the dimension, which makes fact lookups impossible.
- Joining facts to an SCD2 dimension on the natural key only, which multiplies rows by the number of versions.
- Regenerating all surrogate keys on every full reload, which breaks existing facts that point to the old keys.
- Using NULL instead of an unknown member row, so inner joins silently drop facts.

## Related questions

- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](dm-0001-scd-types-and-scd2-merge.md)
- [Star schema vs snowflake schema](dm-0002-star-schema-vs-snowflake-schema.md)
- [What is the grain of a fact table, and why declare it first?](dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Design a dimensional model for a food delivery app](dm-0006-dimensional-model-for-food-delivery-app.md)

---

**Darunz** · Darun N · Chennai
