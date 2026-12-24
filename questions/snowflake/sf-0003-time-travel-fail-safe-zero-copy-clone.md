---
id: sf-0003
title: Snowflake Time Travel, Fail-safe and zero-copy cloning
topic: snowflake/time-travel
level: [fresher, 1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, snowflake-developer, analytics-engineer]
rounds: [screening, scenario]
platforms: [snowflake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Snowflake Time Travel, Fail-safe and zero-copy cloning

## Question

Someone ran `DELETE FROM payments` without a `WHERE` clause on a production Snowflake table an hour ago. How do you get the data back? Explain Time Travel, Fail-safe and the difference between them. What is zero-copy cloning and how would you use it here and for test environments?

## 30-second answer

Time Travel lets me query or restore data as it was at an earlier point, within the table's retention period. The default is 1 day; on Enterprise Edition and above, permanent tables can keep up to 90 days. Here I would query the table `AT` or `BEFORE` the bad statement, check the rows, and insert them back or clone the old state and swap. Fail-safe is a further 7 days after Time Travel ends, only for permanent tables, and only Snowflake support can recover from it, so it is a last resort, not a tool. Zero-copy cloning makes a new table, schema or database that points to the same micro-partitions, so it is instant and costs no extra storage until the data changes.

## Full answer

**How it works underneath.** Micro-partitions are never changed in place. A `DELETE` or `UPDATE` writes new micro-partitions and marks the old ones as replaced. Snowflake keeps the old ones for the retention period, so it can rebuild any earlier state.

**Retention by table type**

| Table type | Time Travel | Fail-safe |
|---|---|---|
| Permanent, Standard Edition | 0 or 1 day (default 1) | 7 days |
| Permanent, Enterprise Edition and higher | 0 to 90 days (default 1) | 7 days |
| Transient | 0 or 1 day (default 1) | none |
| Temporary | 0 or 1 day (default 1), ends with the session | none |

Retention is set with `DATA_RETENTION_TIME_IN_DAYS` on the account, database, schema or table.

**Recovering the deleted payments**

```sql
-- 1. find the bad statement and its query id
SELECT query_id, query_text, start_time
FROM TABLE(information_schema.query_history())
WHERE query_text ILIKE 'delete from payments%'
ORDER BY start_time DESC;

-- 2. look at the data just before it ran
SELECT COUNT(*) FROM payments BEFORE (STATEMENT => '<query_id>');

-- other ways to point in time
SELECT * FROM payments AT (OFFSET => -60*60);                        -- one hour ago
SELECT * FROM payments AT (TIMESTAMP => '2026-12-24 09:00:00'::TIMESTAMP_LTZ);

-- 3a. put the rows back into the live table
INSERT INTO payments
SELECT * FROM payments BEFORE (STATEMENT => '<query_id>');

-- 3b. or clone the old state and swap it in
CREATE TABLE payments_restored CLONE payments BEFORE (STATEMENT => '<query_id>');
ALTER TABLE payments SWAP WITH payments_restored;
```

This SQL was not run here; replace `<query_id>` with the real id. Use 3a when good rows were inserted after the delete and you must keep them. Use 3b when nothing else changed and you want the exact old table back quickly.

**Dropped objects**

```sql
DROP TABLE payments;      -- mistake
UNDROP TABLE payments;    -- works within the retention period
```

`UNDROP` also works for schemas and databases. It fails if a new object with the same name already exists; rename that one first.

**Fail-safe**

- Starts when Time Travel ends, lasts 7 days, for permanent tables only.
- You cannot query it. Only Snowflake support can try to recover data from it, for disasters.
- It costs storage. High-churn staging tables that can be reloaded are often made transient to avoid Fail-safe storage.

**Zero-copy cloning**

```sql
-- full test copy of production in seconds
CREATE DATABASE analytics_test CLONE analytics_prod;

-- a table as it was yesterday, for comparison
CREATE TABLE payments_yesterday CLONE payments AT (OFFSET => -86400);
```

- A clone copies metadata only. It shares micro-partitions with the source, so it is fast and adds no storage at first.
- After cloning, the two are independent. Changes in either write new micro-partitions, and only those new ones add storage.
- Good uses: test and UAT environments from production data, a safe copy before a risky migration, and debugging "what did this table look like yesterday".
- Be careful with clones of production for testing: masking and access rules still matter, because the data is real.

Docs: [Understanding and using Time Travel](https://docs.snowflake.com/en/user-guide/data-time-travel), [Temporary and transient tables](https://docs.snowflake.com/en/user-guide/tables-temp-transient)

## Follow-ups they ask

- **Can you time travel 30 days back on Standard Edition?** No. Standard Edition is limited to 1 day.
- **What happens if you lower retention from 30 days to 1 day?** Data older than the new window moves out of Time Travel (into Fail-safe for permanent tables) and can no longer be queried.
- **Does Time Travel cost money?** Yes. Changed and deleted micro-partitions are kept and billed as storage for the retention and Fail-safe periods. Tables with frequent updates can have large Time Travel storage.
- **Is a clone a backup?** Not a full one. It lives in the same account and region. For disaster recovery, use replication to another account or region.
- **How would you stop this from happening again?** Remove `DELETE` rights from human roles on production, run changes through reviewed pipelines, and keep a higher retention on critical tables.

## Common mistakes

- Saying Fail-safe can be queried like Time Travel.
- Saying transient tables have Fail-safe.
- Restoring the whole table with a swap and losing rows inserted after the mistake.
- Thinking a clone doubles storage immediately.
- Setting 90 days of retention on every staging table and paying for storage nobody needs.

## Related questions

- [Delta time travel and VACUUM](../databricks/db-0004-delta-time-travel-and-vacuum.md)
- [Explain Snowflake architecture and micro-partitions](sf-0001-snowflake-architecture-three-layers.md)
- [Streams and Tasks for incremental pipelines in Snowflake](sf-0005-streams-and-tasks-incremental-pipeline.md)

---

**Darunz** · Darun N · Chennai
