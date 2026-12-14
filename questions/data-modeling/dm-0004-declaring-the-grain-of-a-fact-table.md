---
id: dm-0004
title: What is the grain of a fact table, and why declare it first?
topic: data-modeling/grain
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [data-modeling, scenario]
platforms: [generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# What is the grain of a fact table, and why declare it first?

## Question

What does "grain" mean in dimensional modeling? Why should you declare it before choosing dimensions and measures? Show it with an e-commerce orders example.

## 30-second answer

The grain is a plain sentence saying what one row of the fact table means, for example "one row per product line on a customer order". I declare it first because it decides everything else: which dimensions can attach to a row, which measures make sense, and how rows add up. If the grain is unclear, people mix order-level and line-level numbers in one table and totals get double counted. I usually pick the most detailed grain the source supports, because you can always roll up later but you cannot drill down below the grain.

## Full answer

### The usual order of steps

1. Pick the business process (taking orders, shipping, payments).
2. Declare the grain in one sentence.
3. Choose the dimensions that are true for exactly one value at that grain.
4. Choose the measures that are true at that grain.

Steps 3 and 4 only make sense after step 2. "Product" is a valid dimension at line grain but not at order grain, because an order can have many products.

### E-commerce example

A fashion site sells to customers across India. The source has an order header and order lines.

`orders` (one row per order):

| order_id | customer_id | order_date | shipping_fee_inr |
|---|---|---|---|
| 1001 | 7 | 2026-12-01 | 50 |
| 1002 | 8 | 2026-12-01 | 40 |

`order_lines` (one row per product on an order):

| order_id | line_no | product | qty | line_amount_inr |
|---|---|---|---|---|
| 1001 | 1 | Kurta | 1 | 300 |
| 1001 | 2 | Dupatta | 1 | 200 |
| 1002 | 1 | Phone cover | 2 | 400 |

Two possible grains:

| Grain | Dimensions possible | Questions it answers | Questions it cannot answer |
|---|---|---|---|
| One row per order | Customer, order date, payment method, city | Orders per day, average order value | Sales by product, by brand, by size |
| One row per order line | All of the above plus product, brand, size, seller | Everything above plus product analysis | None of the above |

I would choose order-line grain: `fact_order_line`, one row per `order_id` + `line_no`.

### The trap: a measure from a different grain

Shipping fee belongs to the order, not the line. If you copy it onto every line, or join the header to the lines and sum it, it is counted once per line:

```sql
SELECT SUM(o.shipping_fee_inr) AS shipping_inr
FROM orders o
JOIN order_lines l ON l.order_id = o.order_id;
```

| shipping_inr |
|---|
| 140 |

The real total is 90 (50 + 40). Order 1001 has two lines, so its fee was counted twice.

Two clean fixes:

1. **Allocate it down to the line grain**, for example in proportion to line value. Then every measure in the table is true at line grain and sums correctly.

```sql
WITH order_totals AS (
    SELECT order_id, SUM(line_amount_inr) AS order_amount_inr
    FROM order_lines
    GROUP BY order_id
)
SELECT l.order_id,
       l.line_no,
       l.product,
       l.line_amount_inr,
       ROUND(o.shipping_fee_inr * 1.0 * l.line_amount_inr / t.order_amount_inr, 2) AS allocated_shipping_inr
FROM order_lines l
JOIN orders o       ON o.order_id = l.order_id
JOIN order_totals t ON t.order_id = l.order_id
ORDER BY l.order_id, l.line_no;
```

| order_id | line_no | product | line_amount_inr | allocated_shipping_inr |
|---|---|---|---|---|
| 1001 | 1 | Kurta | 300 | 30.0 |
| 1001 | 2 | Dupatta | 200 | 20.0 |
| 1002 | 1 | Phone cover | 400 | 40.0 |

The allocated column now sums to 90. With real money, rounding can leave a paisa or two over, so put the remainder on one line per order.

2. **Keep a separate fact at order grain** (`fact_order`) for order-level measures such as shipping fee and order-level coupons. Both facts share the same customer and date dimensions.

### Test the grain in the pipeline

Once declared, the grain is a uniqueness rule you can check on every load. This query must return no rows:

```sql
SELECT order_id, line_no, COUNT(*) AS rows_per_grain
FROM order_lines
GROUP BY order_id, line_no
HAVING COUNT(*) > 1;
```

On the sample data it returns no rows. All queries above were tested in SQLite.

## Follow-ups they ask

- **What is an atomic grain?** The lowest level the source records, here the order line. Aggregated grains like "sales per product per day" are fine for speed, but build them from the atomic fact.
- **How would you model returns?** Either as a separate returns fact at return-line grain, or as rows with negative quantity and amount in the same fact. Do not overwrite the original sale.
- **Can one fact table hold two grains?** It should not. Mixed grains are the most common cause of double counting. Use two facts that share conformed dimensions.
- **What is a degenerate dimension?** A key like `order_id` that sits on the fact with no dimension table of its own. It lets you group lines back into orders.
- **The business wants "orders per day" from a line-grain fact. How?** `COUNT(DISTINCT order_id)`, not `COUNT(*)`.

## Common mistakes

- Starting with a list of columns from the source and calling it a fact table, without stating the grain.
- Putting header-level amounts (shipping, order coupon, wallet cashback) on every line without allocating them.
- Choosing a summary grain to save space and later finding the business needs product-level detail.
- Counting rows in a line-grain table and calling it the number of orders.

## Related questions

- [Fact table types and additive, semi-additive and non-additive measures](dm-0003-fact-table-types-and-measure-additivity.md)
- [Star schema vs snowflake schema](dm-0002-star-schema-vs-snowflake-schema.md)
- [Design a dimensional model for a food delivery app](dm-0006-dimensional-model-for-food-delivery-app.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)

---

**Darunz** · Darun N · Chennai
