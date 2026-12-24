---
id: sc-0003
title: The gold table row count dropped 40% overnight
topic: scenarios/data-volume-anomaly
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, etl-bi-developer, dataops-engineer]
rounds: [scenario, sql-live]
platforms: [generic-sql, delta-lake, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# The gold table row count dropped 40% overnight

## Question

Your `gold.fact_orders` table usually gets about 1,000 orders a day. This morning yesterday's load has only about 600 rows. The job did not fail. How do you find out what happened?

## 30-second answer

A job that succeeds with less data is worse than a failed job, because nobody notices. I first check if the drop is real (a holiday, an outage, a marketing change) or a data problem. Then I walk the layers backwards: gold, silver, bronze and the source, and compare counts at each step to see where the rows went missing. I split the drop by a dimension such as channel or region, because a drop is usually in one segment. Common causes are a partial source extract, an inner join to a dimension that was not loaded yet, a new filter, or a late file.

## Full answer

**First 5 minutes**

1. Confirm the number. Count again and compare with the same weekday last week, not only with yesterday. Mondays and festival days look different.
2. Ask: did anything change? A deployment, a source system release, a known outage at the app?
3. Tell the main users of the table that numbers for yesterday are under check, so nobody presents them yet.

**Find the cause**

Step 1: split the drop. In a real table you would compare yesterday with the same day last week; here we compare two days. Tested in SQLite:

```sql
WITH daily AS (
    SELECT order_date, channel, COUNT(*) AS cnt
    FROM fact_orders
    WHERE order_date IN ('2026-12-22', '2026-12-23')
    GROUP BY order_date, channel
)
SELECT channel,
       SUM(CASE WHEN order_date = '2026-12-22' THEN cnt ELSE 0 END) AS prev_day,
       SUM(CASE WHEN order_date = '2026-12-23' THEN cnt ELSE 0 END) AS last_day,
       ROUND(100.0 * (SUM(CASE WHEN order_date = '2026-12-23' THEN cnt ELSE 0 END)
                    - SUM(CASE WHEN order_date = '2026-12-22' THEN cnt ELSE 0 END))
             / SUM(CASE WHEN order_date = '2026-12-22' THEN cnt ELSE 0 END), 1) AS pct_change
FROM daily
GROUP BY channel
ORDER BY pct_change;
```

| channel | prev_day | last_day | pct_change |
|---|---|---|---|
| app | 600 | 150 | -75.0 |
| web | 300 | 290 | -3.3 |
| store | 100 | 100 | 0.0 |

Almost the whole drop is in the `app` channel. That points to one source feed, not to the whole pipeline.

Step 2: count at each layer for that day and that channel. Source extract, bronze, silver, gold. The layer where the count falls is where the rows are lost.

Step 3: if silver has the rows and gold does not, check the joins. An inner join to a dimension drops rows whose key is missing there. Tested in SQLite:

```sql
SELECT COUNT(*) AS orphan_orders,
       SUM(CASE WHEN o.customer_id IS NULL THEN 1 ELSE 0 END) AS null_keys
FROM silver_orders o
LEFT JOIN dim_customer c
       ON o.customer_id = c.customer_id
WHERE o.order_date = '2026-12-23'
  AND c.customer_id IS NULL;
```

| orphan_orders | null_keys |
|---|---|
| 3 | 1 |

Here 3 orders have no matching customer, and 1 of them has a NULL key. An inner join would silently drop all 3.

Step 4: on Delta tables, look at what each write did:

```sql
-- Databricks SQL / Delta Lake
DESCRIBE HISTORY gold.fact_orders LIMIT 5;
```

The `operationMetrics` column shows rows written, updated and deleted for each write. A `DELETE` or an overwrite you did not expect stands out.

Usual causes:

- The source extract ran before the source system finished its day, so it was partial.
- A file for one region or channel arrived late and the job did not wait.
- A new customer or product was not in the dimension yet, so an inner join dropped orders.
- Someone added a filter, for example to remove test orders, and it matched real orders too.
- A source changed a code value, for example `APP` became `MOBILE_APP`, and a `WHERE channel = 'APP'` stopped matching.
- An overwrite replaced the whole partition with only the new increment.

**The fix**

- Reload the missing source data for that day, then rerun the day idempotently (overwrite that date partition or MERGE).
- For joins to dimensions, use a LEFT JOIN and map missing keys to an "Unknown" member (for example key `-1`), so facts are never lost. Fix the dimension later and the facts link up.
- If a filter or code mapping was wrong, fix it and backfill the affected days.

**Talk to stakeholders**

- Say which numbers are affected (app orders for 23 Dec), by how much, and when the corrected numbers will be ready.
- Once fixed, say what changed and whether any report sent earlier needs to be resent.

**Prevent it next time**

- Add a volume check: alert if today's count is more than, say, 25% away from the average of the same weekday over the last 4 weeks.
- Reconcile counts between layers (source to bronze to silver to gold) in every run and log them.
- Check for orphan keys before the gold load and fail or warn above a threshold.
- Agree a "load complete" signal with the source team, such as a control file or a status table, instead of running at a fixed time.

## Follow-ups they ask

- **The job succeeded. Why didn't anything alert?** Because most alerts only watch for failure. Volume, freshness and null checks catch silent problems.
- **How do you pick the threshold for a volume alert?** Start from history, such as same weekday average plus or minus a few standard deviations, and tune it so it does not fire on every festival sale.
- **Could the drop be real?** Yes: an app outage, a payment gateway issue or a holiday. Check with the business or the app team before you "fix" real data.
- **How would you restore the old version quickly on Delta?** Use time travel to read the previous version, or `RESTORE TABLE ... TO VERSION AS OF n` if the last write was wrong.
- **Where would you run these checks?** As a task in the pipeline before publish, using expectations, Great Expectations, dbt tests or plain SQL checks.

## Common mistakes

- Comparing only with yesterday, which hides weekly patterns.
- Starting to debug code before splitting the drop by segment.
- Using an inner join to dimensions in a fact load, so missing keys silently remove facts.
- Fixing the data but not adding a check, so the next silent drop is found by a business user again.

## Related questions

- [SQL join types and how many rows a join returns](../sql/sql-0007-join-types-and-row-counts.md)
- [Late-arriving data and how to handle it](../etl-elt-pipelines/etl-0005-late-arriving-data.md)
- [Delta time travel and VACUUM](../databricks/db-0004-delta-time-travel-and-vacuum.md)
- [The revenue on the dashboard does not match finance](sc-0008-dashboard-revenue-does-not-match-finance.md)

---

**Darunz** · Darun N · Chennai
