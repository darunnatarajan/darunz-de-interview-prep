---
id: etl-0002
title: Full load vs incremental load, and the watermark approach
topic: etl-elt-pipelines/incremental-load
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, etl-bi-developer, analytics-engineer]
rounds: [screening, sql-live, scenario]
platforms: [generic-sql, sql-server, azure-data-factory]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Full load vs incremental load, and the watermark approach

## Question

What is the difference between a full load and an incremental load? Explain how a watermark column works for incremental loads, and what can go wrong with it.

## 30-second answer

A full load reads the whole source table every run and replaces the target. It is simple and always correct, but slow and costly for big tables. An incremental load reads only rows that are new or changed since the last run. The common way is a watermark: store the last `updated_at` value loaded in a control table, read rows above it, upsert them, then move the watermark forward. The pitfalls are that hard deletes are never seen, rows committed late with an older timestamp get skipped, and the column is only as good as the application that maintains it.

## Full answer

**Full load.** Truncate and reload, or load into a new table and swap. Good for small tables, master data such as a store list, and sources with no reliable change column. It also catches deletes for free, because a deleted row simply does not come back.

**Incremental load.** Read only the delta. You need some way to find changed rows:

- a watermark column such as `updated_at` or an increasing ID,
- change data capture from the database log,
- or a file-based landing zone where each new file is new data.

**Watermark steps:**

1. Read the last watermark from a control table.
2. Fix an upper bound for this run, for example the run's scheduled time. Using a fixed upper bound means a rerun reads the same rows.
3. Read rows where `updated_at > last_watermark AND updated_at <= upper_bound`.
4. Upsert them into the target on the primary key.
5. Move the watermark to the upper bound only after the load has committed, ideally in the same transaction.

Tested with Python's built-in `sqlite3` (SQLite 3.45):

```sql
CREATE TABLE src_orders (order_id INTEGER PRIMARY KEY, city TEXT, amount_inr INTEGER, updated_at TEXT);
CREATE TABLE tgt_orders (order_id INTEGER PRIMARY KEY, city TEXT, amount_inr INTEGER, updated_at TEXT);
CREATE TABLE etl_watermark (table_name TEXT PRIMARY KEY, last_value TEXT);

INSERT INTO etl_watermark VALUES ('orders', '2026-12-13 00:00:00');
INSERT INTO src_orders VALUES
 (101, 'Chennai',    1200, '2026-12-12 18:00:00'),
 (102, 'Madurai',     850, '2026-12-13 09:15:00'),
 (103, 'Coimbatore',  400, '2026-12-13 21:40:00');

-- one run of the incremental load; :run_upper is the run's upper bound,
-- :lookback is how far behind the stored watermark to start reading
INSERT INTO tgt_orders (order_id, city, amount_inr, updated_at)
SELECT order_id, city, amount_inr, updated_at
FROM src_orders
WHERE updated_at >  datetime((SELECT last_value FROM etl_watermark WHERE table_name = 'orders'), :lookback)
  AND updated_at <= :run_upper
ON CONFLICT(order_id) DO UPDATE SET
    city       = excluded.city,
    amount_inr = excluded.amount_inr,
    updated_at = excluded.updated_at;

UPDATE etl_watermark SET last_value = :run_upper WHERE table_name = 'orders';
```

The test does this:

1. Run 1 with upper bound `2026-12-14 00:00:00`.
2. Then a slow transaction commits order 104. Its `updated_at` was stamped `2026-12-13 23:58:00`, but it only became visible after run 1 had already read the table. Order 101 is also updated on the 14th.
3. Run 2 with upper bound `2026-12-15 00:00:00`.

Result with no lookback (`:lookback = '+0 minutes'`):

| order_id | city | amount_inr | updated_at |
|---|---|---|---|
| 101 | Chennai | 1500 | 2026-12-14 10:00:00 |
| 102 | Madurai | 850 | 2026-12-13 09:15:00 |
| 103 | Coimbatore | 400 | 2026-12-13 21:40:00 |

Order 104 is lost for good. Its timestamp is below the watermark of run 2.

Result with a two-hour lookback (`:lookback = '-2 hours'`):

| order_id | city | amount_inr | updated_at |
|---|---|---|---|
| 101 | Chennai | 1500 | 2026-12-14 10:00:00 |
| 102 | Madurai | 850 | 2026-12-13 09:15:00 |
| 103 | Coimbatore | 400 | 2026-12-13 21:40:00 |
| 104 | Trichy | 999 | 2026-12-13 23:58:00 |

The overlap re-reads a few rows that were already loaded, and the upsert makes that harmless.

**Pitfalls to name in the interview:**

- **Hard deletes are invisible.** A deleted row has no `updated_at`. Fix with soft deletes in the source, a periodic full compare of keys, or log-based CDC.
- **Late commits.** As shown above. Fix with a lookback overlap plus an idempotent upsert, and keep the upper bound a few minutes behind the current time.
- **The column is not always maintained.** A bulk fix script or a different app may update rows without touching `updated_at`.
- **Time zones.** The source writes IST, the pipeline thinks in UTC, and a 5.5 hour gap appears. Store and compare in one zone.
- **Watermark moved too early.** If it moves before the load commits and the load fails, those rows are skipped forever.
- **Increasing ID as a watermark.** It finds inserts but never updates, and IDs are not always committed in order.
- **NULL in the watermark column.** Rows with NULL never match `>` and are never loaded.

## Follow-ups they ask

- **The source has no `updated_at`. What now?** Use CDC if the database allows it. Otherwise do a full extract and compare with the target using a hash of the columns, or ask the source team to add the column.
- **Why `>` and not `>=`?** With `>` and an exact upper bound, each row falls in exactly one window. With `>=` you re-read boundary rows each time, which is fine only if the load is an upsert.
- **How is this done in Azure Data Factory?** A common pattern is a Lookup for the old watermark, a Lookup for the new maximum, a Copy activity with a query between the two, then a Stored Procedure activity to save the new watermark.
- **When would you still do a full load on a big table?** For a periodic reconciliation, for example weekly, to catch deletes and anything the incremental logic missed.

## Common mistakes

- Using `now()` inside the query instead of a fixed upper bound, so a rerun reads different rows.
- Appending the delta instead of upserting, which creates duplicates when a row changes twice.
- Assuming the watermark approach sees deletes.

## Related questions

- [Change data capture: log-based vs query-based vs triggers](etl-0003-change-data-capture-methods.md)
- [Idempotent pipelines and safe reruns](etl-0004-idempotent-pipelines-safe-reruns.md)
- [Late-arriving data and how to handle it](etl-0005-late-arriving-data.md)
- [Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers](../orchestration/orc-0003-adf-pipelines-activities-linked-services-triggers.md)

---

**Darunz** · Darun N · Chennai
