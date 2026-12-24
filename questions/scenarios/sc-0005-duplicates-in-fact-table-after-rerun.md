---
id: sc-0005
title: Duplicates appeared in a fact table after a rerun
topic: scenarios/duplicates-after-rerun
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer, lakehouse-platform-engineer]
rounds: [scenario, sql-live, screening]
platforms: [generic-sql, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Duplicates appeared in a fact table after a rerun

## Question

Last night's load failed halfway. Someone reran it in the morning. Now the sales dashboard shows revenue that is too high, and you find the same `order_id` twice in `fact_orders`. How do you clean it up, and how do you design the load so a rerun never does this again?

## 30-second answer

The load was not idempotent. It appended rows, so the part that succeeded the first time was inserted again on the rerun. I first confirm the duplicates and which run created them, then delete the extra copies keeping one row per business key. The real fix is to make the load idempotent: either overwrite the date partition being loaded, or MERGE on the business key. I also add a uniqueness check on `order_id` so duplicates fail the load before reaching the dashboard.

## Full answer

**First 5 minutes**

1. Tell the dashboard users that today's revenue is overstated and being fixed, so nobody quotes it.
2. Pause any further reruns or downstream jobs that read from this table.
3. Confirm the grain: one row per `order_id`? Or one row per order line? Duplicates only make sense against the real grain.

**Find the cause**

Find the keys that appear more than once. Tested in SQLite:

```sql
SELECT order_id, COUNT(*) AS copies
FROM fact_orders
GROUP BY order_id
HAVING COUNT(*) > 1
ORDER BY order_id;
```

| order_id | copies |
|---|---|
| 1002 | 2 |
| 1003 | 2 |

Then see which load created them:

```sql
SELECT load_ts, COUNT(*) AS rows_loaded
FROM fact_orders
WHERE order_date = '2026-12-23'
GROUP BY load_ts
ORDER BY load_ts;
```

| load_ts | rows_loaded |
|---|---|
| 2026-12-24 02:10:00 | 3 |
| 2026-12-24 06:45:00 | 2 |

The 2:10 AM run wrote all 3 rows and then failed on a later step. The 6:45 AM rerun appended 2 of them again. Without a `load_ts` or batch id column, this would be much harder to see, which is a good reason to always add one.

**The fix: remove the extra copies**

Keep the latest copy per key. In SQLite (tested), using `rowid`:

```sql
DELETE FROM fact_orders
WHERE rowid IN (
    SELECT rid
    FROM (
        SELECT rowid AS rid,
               ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY load_ts DESC) AS rn
        FROM fact_orders
    )
    WHERE rn > 1
);
```

Result:

| order_id | amount | load_ts |
|---|---|---|
| 1001 | 499 | 2026-12-24 02:10:00 |
| 1002 | 1299 | 2026-12-24 06:45:00 |
| 1003 | 250 | 2026-12-24 06:45:00 |

On Delta Lake there is no `rowid`. The simple, safe way is to rebuild the affected date from the source or from a deduplicated select, and overwrite only that date (`replaceWhere`). Take a note of the table version first, so you can restore if needed.

**The fix: make the load idempotent**

Option 1, overwrite the partition you load. Every run for 23 Dec replaces all of 23 Dec:

```python
(df.write.format("delta")
   .mode("overwrite")
   .option("replaceWhere", "order_date = '2026-12-23'")
   .saveAsTable("gold.fact_orders"))
```

Option 2, MERGE on the business key (Delta Lake, Snowflake, SQL Server and others):

```sql
MERGE INTO gold.fact_orders AS t
USING staged_orders AS s
  ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

`UPDATE SET *` and `INSERT *` are Delta and Databricks syntax. Other engines need the column list. Also deduplicate `staged_orders` first, because MERGE fails or misbehaves when one target row matches many source rows.

The same idea in SQLite (tested) uses a unique index and an upsert:

```sql
CREATE UNIQUE INDEX ux_fact_orders ON fact_orders(order_id);

INSERT INTO fact_orders (order_id, order_date, amount, load_ts)
VALUES (1002, '2026-12-23', 1299, '2026-12-24 09:00:00')
ON CONFLICT (order_id) DO UPDATE SET
    amount  = excluded.amount,
    load_ts = excluded.load_ts;
```

Running it again does not add a row. It only updates the existing one.

**Talk to stakeholders**

- Say which dates were overstated, by roughly how much (in rupees and as a percentage), and that it is corrected now.
- If a report with the wrong number already went out, tell its owner so they can send a correction.

**Prevent it next time**

- Every load writes with overwrite-partition or MERGE. No blind appends to fact tables.
- Add a uniqueness test on the grain (`order_id`, or `order_id` plus `line_no`) before publishing.
- Store a `batch_id` or `load_ts` on every row.
- Make "rerun" a documented, safe action, so nobody is scared of it.

## Follow-ups they ask

- **Overwrite partition or MERGE, which one?** Overwrite is simpler when you can rebuild the whole partition from source. MERGE fits when data comes in small increments or updates old rows.
- **What if the duplicates are not exact copies?** Decide which version wins (latest `updated_at`, or the source of truth), then use `ROW_NUMBER` with that order.
- **Would `SELECT DISTINCT` fix it?** Only for exact copies, and it hides the root cause. Fix the load.
- **How do you check for duplicates on a billion-row table?** Check only the dates loaded in this run, not the whole table.
- **Does a primary key in Delta prevent this?** No. Delta and most lakehouse tables do not enforce primary keys. You enforce uniqueness with MERGE and tests.

## Common mistakes

- Deleting duplicates without first saving the table version or a backup.
- Running `DISTINCT` over the whole table as a "fix", which can hide real repeated orders at a finer grain.
- Leaving the load as append, so the next rerun does the same thing.
- Not telling anyone that an earlier report was wrong.

## Related questions

- [Delete duplicate rows and keep only one copy](../sql/sql-0003-delete-duplicate-rows.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Dedupe keeping the latest record per key with a window](../spark-pyspark/sp-0010-dedupe-latest-record-per-key-window.md)

---

**Darunz** · Darun N · Chennai
