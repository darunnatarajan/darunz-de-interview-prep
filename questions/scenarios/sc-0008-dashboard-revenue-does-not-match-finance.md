---
id: sc-0008
title: The revenue on the dashboard does not match finance
topic: scenarios/data-reconciliation
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer, lakehouse-platform-engineer]
rounds: [scenario, sql-live, managerial]
platforms: [generic-sql, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# The revenue on the dashboard does not match finance

## Question

A sales head says: "Your dashboard shows ₹3.72 lakh revenue for 20 to 23 December. Finance says ₹3.6 lakh. Which one is right?" How do you investigate and resolve this?

## 30-second answer

Before touching code, I check that both sides mean the same thing by revenue: gross or net, with or without GST, before or after refunds and cancellations, by order date or by payment date, and in which time zone. Most mismatches are definition differences, not bugs. Then I reconcile day by day, find the days that differ, and drill down to the orders that are in one source and not the other. I explain the gap in rupees, by reason, agree one definition with finance, and document it in the semantic layer so the dashboard and finance match from then on.

## Full answer

**First 5 minutes**

1. Thank the user and get the exact details: which dashboard page, which filters, which finance report, the date range, and the two numbers.
2. Do not say "my number is right". Say you will reconcile and come back by a set time.
3. Check the dashboard filters yourself. A slicer left on one region, or a page filter on "delivered orders only", explains more cases than you would expect.

**Find the cause**

List the definitions side by side.

| Question | Dashboard | Finance |
|---|---|---|
| Gross or net of discounts? | | |
| GST included? | | |
| Refunds, returns, cancellations removed? | | |
| Order date, invoice date or payment date? | | |
| Time zone of the date: UTC or IST? | | |
| Currency conversion for foreign orders? | | |
| Test orders and internal orders removed? | | |
| Data up to which time? | | |

Then reconcile by day. Tested in SQLite (3.39 or later for `FULL OUTER JOIN`):

```sql
WITH fin AS (
    SELECT txn_date AS day, SUM(amount) AS finance_revenue
    FROM finance_ledger
    GROUP BY txn_date
),
dash AS (
    SELECT order_date AS day, SUM(net_amount) AS dashboard_revenue
    FROM gold_sales
    GROUP BY order_date
)
SELECT COALESCE(fin.day, dash.day) AS day,
       fin.finance_revenue,
       dash.dashboard_revenue,
       COALESCE(dash.dashboard_revenue, 0) - COALESCE(fin.finance_revenue, 0) AS diff
FROM fin
FULL OUTER JOIN dash ON fin.day = dash.day
ORDER BY day;
```

| day | finance_revenue | dashboard_revenue | diff |
|---|---|---|---|
| 2026-12-20 | 150000 | 150000 | 0 |
| 2026-12-21 | 120000 | 128000 | 8000 |
| 2026-12-22 | 90000 | 90000 | 0 |
| 2026-12-23 | NULL | 4000 | 4000 |

Now you have two specific gaps to explain, not one big one:

- **21 Dec, ₹8,000 more on the dashboard.** Drill down to order level and join on order id or invoice id. Look for orders that are in one side only. Typical answers: refunds that finance removed and the dashboard did not, or orders that moved across midnight because of time zones.
- **23 Dec, only on the dashboard.** Finance may close the books for a day later, so 23 Dec is not in their report yet.

The time zone trap is very common. If the source stores UTC and the business works in IST, an order at 7:15 PM UTC on 20 Dec is 12:45 AM IST on 21 Dec. Tested in SQLite (the date function is engine-specific):

```sql
SELECT order_id,
       order_ts_utc,
       DATE(order_ts_utc)                  AS utc_date,
       DATE(order_ts_utc, '+330 minutes')  AS ist_date
FROM orders
ORDER BY order_id;
```

| order_id | order_ts_utc | utc_date | ist_date |
|---|---|---|---|
| 1 | 2026-12-20 17:00:00 | 2026-12-20 | 2026-12-20 |
| 2 | 2026-12-20 19:15:00 | 2026-12-20 | 2026-12-21 |
| 3 | 2026-12-21 02:00:00 | 2026-12-21 | 2026-12-21 |

Order 2 falls on a different day depending on the time zone, so daily totals differ even when the monthly total matches. In Spark or Databricks you would use `from_utc_timestamp(order_ts_utc, 'Asia/Kolkata')`.

Other causes to check: duplicates in the fact table, a many-to-many join in the model that double counts, a measure that sums a semi-additive value, late-arriving orders, and Power BI row-level security showing a user only part of the data.

**The fix**

- If it is a definition difference, agree with finance which definition the dashboard should use, or show both clearly named ("Gross order value" and "Net revenue after refunds").
- If it is a bug (duplicates, wrong join, wrong time zone), fix it in the gold layer, backfill the affected dates, and refresh the dataset.
- Write the final definition in one place, such as a measure in the semantic model or a metric view, so every report uses the same logic.

**Talk to stakeholders**

Reply with a short, clear breakdown:

> Total gap ₹12,000 for 20 to 23 Dec. ₹8,000 on 21 Dec is refunds that finance deducts and the dashboard did not; we have fixed this and backfilled the date. ₹4,000 is 23 Dec, a day finance has not closed yet; it will match once they close it. Other days match exactly.

In a real case the reasons will differ (GST, currency and time zone are other common ones), but the shape of the message is the same: total gap, each reason with its amount, and what changes.

**Prevent it next time**

- A daily reconciliation job against the finance ledger, with an alert if the gap is above an agreed tolerance (for example 0.5%).
- A metric glossary that both business and finance sign off.
- Show "Data as of" and the definition on the dashboard itself.

## Follow-ups they ask

- **Finance is always right, so why not just copy their number?** Finance closes books later and with adjustments. The dashboard is often near real time. Both can be right for their purpose. The job is to make the difference explainable and named.
- **How do you find order-level differences on millions of rows?** Reconcile by day first, then by hour or by store for the bad days, then go to order level only there.
- **What if the source systems disagree with each other?** Agree which system is the source of truth for each measure (for example the payment gateway for collected amount) and document it.
- **How do you handle currency?** Convert at an agreed rate (daily rate from a rates table) and store both original and converted amounts.
- **Can Power BI cause the mismatch?** Yes: report or page filters, relationships in the wrong direction, many-to-many relationships, and row-level security.

## Common mistakes

- Defending your number before understanding the definitions.
- Comparing only the total, so two opposite errors cancel out and hide.
- Ignoring time zones because "everything is in India".
- Fixing the logic in one report only, so other reports still show the old number.

## Related questions

- [The gold table row count dropped 40% overnight](sc-0003-gold-table-row-count-dropped-40-percent.md)
- [Duplicates appeared in a fact table after a rerun](sc-0005-duplicates-in-fact-table-after-rerun.md)
- [Fact table types and additive, semi-additive and non-additive measures](../data-modeling/dm-0003-fact-table-types-and-measure-additivity.md)
- [SQL join types and how many rows a join returns](../sql/sql-0007-join-types-and-row-counts.md)

---

**Darunz** · Darun N · Chennai
