---
id: dm-0003
title: Fact table types and additive, semi-additive and non-additive measures
topic: data-modeling/fact-tables
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [data-modeling, screening]
platforms: [generic-sql, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Fact table types and additive, semi-additive and non-additive measures

## Question

What types of fact tables do you know? Explain transactional, periodic snapshot and accumulating snapshot facts with examples. Then explain additive, semi-additive and non-additive measures.

## 30-second answer

A transactional fact has one row per event, like one row per UPI payment. A periodic snapshot has one row per thing per period, like each bank account's closing balance every day. An accumulating snapshot has one row per process, like an order, and that row is updated as the order moves through stages such as packed, shipped and delivered. On measures: additive ones like amount can be summed across every dimension. Semi-additive ones like a balance can be summed across accounts but not across days. Non-additive ones like a percentage cannot be summed at all, so I store the numerator and denominator and compute the ratio at query time.

## Full answer

### The three fact table types

| | Transactional | Periodic snapshot | Accumulating snapshot |
|---|---|---|---|
| One row per | Event | Entity per period | Process instance |
| Example | Each UPI payment | Each account's balance at end of day | Each e-commerce order from placed to delivered |
| Rows change after insert? | No, insert only | No, a new set of rows each period | Yes, updated at each milestone |
| Date columns | One event date | One snapshot date | Several, one per milestone |
| Typical measures | Amount, quantity | Balance, stock on hand, count of open tickets | Days from placed to shipped, days from shipped to delivered |

**Transactional.** The most detailed and the most common. You can roll it up to anything. But some questions are slow or awkward from events alone, such as "what was the stock in every warehouse on every day", because you would have to replay all movements.

**Periodic snapshot.** Built on a schedule. A row exists for every account or product even on days with no activity, which makes trends and "as of" questions easy. It grows by (number of entities x number of periods), so pick the period with care.

**Accumulating snapshot.** Built for pipelines with a known set of steps. Example order row:

| order_id | placed_date_key | packed_date_key | shipped_date_key | delivered_date_key | days_placed_to_delivered |
|---|---|---|---|---|---|
| 1001 | 20261201 | 20261202 | 20261202 | 20261205 | 4 |

When the order is placed, the later date keys point to a special "not yet happened" date row. Each stage updates the same row. In a lakehouse that update is a `MERGE` on `order_id`.

A fourth kind worth naming is the **factless fact**: rows with keys but no measure, like student attendance or which products were on promotion. You count rows to answer questions.

### Additive, semi-additive and non-additive measures

| Type | Can you SUM it across... | Examples | How to aggregate over time |
|---|---|---|---|
| Additive | Every dimension | Sales amount, quantity, delivery fee | SUM |
| Semi-additive | Some dimensions, not time | Account balance, stock on hand, headcount | Closing value, opening value or average |
| Non-additive | No dimension | Percentages, ratios, unit price, distinct counts | Recompute from additive parts |

**Semi-additive example.** A daily balance snapshot for two accounts:

| balance_date | account_id | closing_balance_inr |
|---|---|---|
| 2026-11-28 | A1 | 40000 |
| 2026-11-29 | A1 | 42000 |
| 2026-11-30 | A1 | 45000 |
| 2026-11-28 | A2 | 10000 |
| 2026-11-29 | A2 | 8000 |
| 2026-11-30 | A2 | 9000 |

Summing across days is wrong:

```sql
SELECT SUM(closing_balance_inr) AS wrong_total_inr
FROM fact_account_balance_daily
WHERE balance_date BETWEEN '2026-11-28' AND '2026-11-30';
```

| wrong_total_inr |
|---|
| 154000 |

Nobody had ₹1,54,000. The right "balance for the period" is the balance on the last day, summed across accounts:

```sql
SELECT SUM(closing_balance_inr) AS closing_balance_inr
FROM fact_account_balance_daily
WHERE balance_date = (
    SELECT MAX(balance_date)
    FROM fact_account_balance_daily
    WHERE balance_date BETWEEN '2026-11-28' AND '2026-11-30'
);
```

| closing_balance_inr |
|---|
| 54000 |

Or the average daily balance per account:

```sql
SELECT account_id,
       ROUND(AVG(closing_balance_inr), 2) AS avg_daily_balance_inr
FROM fact_account_balance_daily
WHERE balance_date BETWEEN '2026-11-28' AND '2026-11-30'
GROUP BY account_id
ORDER BY account_id;
```

| account_id | avg_daily_balance_inr |
|---|---|
| A1 | 42333.33 |
| A2 | 9000.0 |

**Non-additive example.** Late delivery percentage for two cities. Chennai had 1,000 orders with 100 late (10%). Madurai had 50 orders with 25 late (50%). Averaging the two percentages gives 30%, which is far from the truth.

```sql
SELECT ROUND(AVG(100.0 * late_orders / orders), 1)      AS avg_of_city_pct,
       ROUND(100.0 * SUM(late_orders) / SUM(orders), 1) AS overall_late_pct
FROM fact_delivery_daily;
```

| avg_of_city_pct | overall_late_pct |
|---|---|
| 30.0 | 11.9 |

So the fact stores `orders` and `late_orders` (both additive), and the percentage is a measure computed after summing.

All queries above were tested in SQLite.

## Follow-ups they ask

- **How do you handle a semi-additive measure in Power BI?** Write a DAX measure that takes the value on the last date of the selected period, for example with `LASTDATE` or `CLOSINGBALANCEMONTH`, instead of a plain SUM.
- **Is a distinct count additive?** No. Distinct customers in Chennai plus distinct customers in Bengaluru can count the same customer twice. Recompute it at each level.
- **Is unit price additive?** No. Store the extended amount (quantity x price), which is additive, and derive the average price as amount divided by quantity.
- **How do you load an accumulating snapshot?** Insert the row when the process starts, then `MERGE` on the process key as each milestone event arrives, filling the date key and recomputing the lag columns.
- **Which fact type would you build first?** The transactional fact at the lowest grain, because snapshots can be derived from it later.

## Common mistakes

- Summing a balance or stock level over days or months.
- Storing only a percentage in the fact and losing the counts behind it.
- Using NULL for "not yet happened" dates in an accumulating snapshot without a matching dimension row, which drops rows on inner joins.
- Calling a periodic snapshot an aggregate table. It can be built from events, but its point is to have a row per entity per period, even with no activity.

## Related questions

- [Star schema vs snowflake schema](dm-0002-star-schema-vs-snowflake-schema.md)
- [What is the grain of a fact table, and why declare it first?](dm-0004-declaring-the-grain-of-a-fact-table.md)
- [Design a dimensional model for a food delivery app](dm-0006-dimensional-model-for-food-delivery-app.md)
- [Delta Lake: what does the transaction log give you?](../warehousing-lakehouse/wl-0004-delta-lake-transaction-log.md)

---

**Darunz** · Darun N · Chennai
