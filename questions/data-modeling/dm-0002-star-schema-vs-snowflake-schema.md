---
id: dm-0002
title: Star schema vs snowflake schema
topic: data-modeling/dimensional-modeling
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [screening, data-modeling]
platforms: [generic-sql, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Star schema vs snowflake schema

## Question

What is the difference between a star schema and a snowflake schema? Which one would you use for a reporting layer, and why?

## 30-second answer

Both have a fact table in the middle with measures and foreign keys to dimensions. In a star schema each dimension is one wide, denormalized table that joins straight to the fact. In a snowflake schema the dimensions are normalized, so a product dimension is split into product, category and department tables that join to each other. Star means fewer joins and simpler queries for BI tools. Snowflake saves some repeated text but adds joins. For a reporting layer I default to a star schema and snowflake a dimension only when there is a clear reason.

## Full answer

Take a grocery sales fact for a store chain in Tamil Nadu.

**Star schema.** The product dimension carries its category and department as columns.

| product_key | product_name | category_name | department_name |
|---|---|---|---|
| 1 | Basmati Rice 5kg | Staples | Grocery |
| 2 | Toor Dal 1kg | Staples | Grocery |
| 3 | Filter Coffee 500g | Beverages | Grocery |

**Snowflake schema.** The category moves to its own table and the product keeps only a `category_key`.

| product_key | product_name | category_key |
|---|---|---|
| 1 | Basmati Rice 5kg | 10 |
| 2 | Toor Dal 1kg | 10 |
| 3 | Filter Coffee 500g | 20 |

| category_key | category_name | department_name |
|---|---|---|
| 10 | Staples | Grocery |
| 20 | Beverages | Grocery |

The fact table is the same in both:

| date_key | product_key | quantity | amount_inr |
|---|---|---|---|
| 20261201 | 1 | 2 | 1100 |
| 20261201 | 2 | 3 | 480 |
| 20261202 | 3 | 1 | 350 |
| 20261202 | 1 | 1 | 550 |

Revenue by category, star schema (one join):

```sql
SELECT p.category_name, SUM(f.amount_inr) AS revenue_inr
FROM fact_sales f
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY p.category_name
ORDER BY revenue_inr DESC;
```

Revenue by category, snowflake schema (two joins):

```sql
SELECT c.category_name, SUM(f.amount_inr) AS revenue_inr
FROM fact_sales f
JOIN sf_product  p ON p.product_key  = f.product_key
JOIN sf_category c ON c.category_key = p.category_key
GROUP BY c.category_name
ORDER BY revenue_inr DESC;
```

Both return the same result (tested in SQLite):

| category_name | revenue_inr |
|---|---|
| Staples | 2130 |
| Beverages | 350 |

How they compare:

| | Star | Snowflake |
|---|---|---|
| Dimension tables | Denormalized, one per dimension | Normalized into several tables |
| Joins per query | Fewer | More |
| Repeated text in dimensions | More | Less |
| Ease for BI users and tools | Easier | Harder, more tables to understand |
| Maintaining a shared hierarchy | Copy it into each dimension | Change it in one place |

Why star usually wins for reporting:

- Dimensions are small next to facts, so the extra storage from repeated text is tiny. Columnar storage compresses repeated values well anyway.
- Fewer joins means simpler SQL and fewer chances to join wrongly.
- BI tools work best with it. Power BI modeling guidance favours a star schema, with each dimension as one table related to the fact.

When snowflaking a dimension is reasonable:

- A large dimension where a group of low-cardinality attributes repeats on millions of rows.
- A hierarchy, like a geography of city, district and state, that several dimensions share and that must stay consistent.
- The staging or Silver layer, where normalized tables are natural. You can still publish a star on top in Gold.

## Follow-ups they ask

- **What is a galaxy or fact constellation schema?** Several fact tables, like sales and returns, that share the same conformed dimensions such as date, product and store.
- **Is "snowflake schema" related to Snowflake the product?** No. The name comes from the shape of the diagram. Snowflake the product can hold either design.
- **What is an outrigger?** A dimension that hangs off another dimension, like a date table joined to a customer dimension for the first purchase date. It is a small, controlled form of snowflaking.
- **Does a star schema break normalization rules?** Yes, on purpose. Dimensions are not in third normal form. That is fine because the data is loaded by a controlled pipeline, not edited by users row by row.

## Common mistakes

- Saying snowflake is "more advanced" or "faster". It usually means more joins, not more speed.
- Building a star schema where dimensions join to each other in chains, which turns it into a snowflake by accident.
- Putting descriptive text like product name on the fact table instead of in the dimension.

## Related questions

- [Fact table types and additive, semi-additive and non-additive measures](dm-0003-fact-table-types-and-measure-additivity.md)
- [What is the grain of a fact table, and why declare it first?](dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Surrogate keys vs natural keys](dm-0005-surrogate-keys-vs-natural-keys.md)
- [Design a dimensional model for a food delivery app](dm-0006-dimensional-model-for-food-delivery-app.md)

---

**Darunz** · Darun N · Chennai
