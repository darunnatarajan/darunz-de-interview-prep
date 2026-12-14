---
id: etl-0003
title: "Change data capture: log-based vs query-based vs triggers"
topic: etl-elt-pipelines/change-data-capture
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, streaming-engineer, azure-data-engineer, aws-data-engineer]
rounds: [scenario, system-design]
platforms: [postgres, mysql, sql-server, kafka, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Change data capture: log-based vs query-based vs triggers

## Question

What is change data capture? Compare query-based, trigger-based and log-based CDC, and explain how you would apply a stream of changes to a target table.

## 30-second answer

CDC means capturing inserts, updates and deletes from a source database so the target can stay in sync without full reloads. Query-based CDC polls the table with a timestamp or version column; it is easy but misses hard deletes and any changes between polls. Trigger-based CDC writes every change to an audit table from a database trigger; it sees deletes but slows every write on the source. Log-based CDC reads the database's own transaction log, such as the MySQL binlog or the Postgres WAL; it sees every change in commit order with little load on the source, so it is the usual choice, but it needs admin setup and careful log retention.

## Full answer

| | Query-based | Trigger-based | Log-based |
|---|---|---|---|
| How | `SELECT ... WHERE updated_at > last_value` on a schedule | Triggers on the table write each change to a change table | A reader follows the transaction log |
| Sees hard deletes | No | Yes | Yes |
| Sees every change | No, only the state at poll time | Yes | Yes, in commit order |
| Load on source | Query load at every poll | Extra write on every transaction | Low; reads the log |
| Needs | A reliable change column | Rights to create triggers; trigger upkeep on schema change | Log settings, replication rights, log retention |
| Latency | Poll interval | Near real time | Near real time |

**Log-based in practice:**

- **MySQL:** the binlog, in row format.
- **PostgreSQL:** logical decoding of the WAL, which needs `wal_level = logical` and a replication slot.
- **SQL Server:** the built-in Change Data Capture feature reads the transaction log and fills change tables. SQL Server also has Change Tracking, which only says which keys changed, not the old and new values.
- **Tools:** Debezium on Kafka Connect is a common open-source reader. Cloud services such as AWS DMS also do log-based CDC.

A log-based pipeline starts with an initial snapshot of the table, notes the log position at that moment, and then streams changes from that position. Each event usually carries the operation, the row before and after the change, and the source position. In Debezium the operation codes are `c` (create), `u` (update), `d` (delete) and `r` (a row read during the snapshot).

**Applying changes to a target.** Order by the source's log sequence, not by a wall clock timestamp. Within a batch, keep only the latest change per key, then apply deletes and upserts. Tested with Python's built-in `sqlite3`:

```sql
CREATE TABLE customers (customer_id INTEGER PRIMARY KEY, name TEXT, city TEXT);
INSERT INTO customers VALUES (1, 'Anitha', 'Chennai'), (2, 'Rahul', 'Pune'), (3, 'Farhan', 'Hyderabad');

-- change events read from the log, in commit order (seq)
CREATE TABLE cdc_customers (seq INTEGER, op TEXT, customer_id INTEGER, name TEXT, city TEXT);
INSERT INTO cdc_customers VALUES
 (501, 'U', 1, 'Anitha', 'Coimbatore'),
 (502, 'I', 4, 'Deepa',  'Kochi'),
 (503, 'U', 1, 'Anitha', 'Bengaluru'),
 (504, 'D', 3, NULL,     NULL),
 (505, 'U', 4, 'Deepa',  'Madurai');

-- keep only the last change per key in this batch
CREATE TEMP VIEW latest_change AS
SELECT seq, op, customer_id, name, city
FROM (
    SELECT c.*,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY seq DESC) AS rn
    FROM cdc_customers c
)
WHERE rn = 1;

-- run these two in one transaction
DELETE FROM customers
WHERE customer_id IN (SELECT customer_id FROM latest_change WHERE op = 'D');

INSERT INTO customers (customer_id, name, city)
SELECT customer_id, name, city
FROM latest_change
WHERE op IN ('I', 'U')
ON CONFLICT(customer_id) DO UPDATE SET
    name = excluded.name,
    city = excluded.city;
```

Output of `SELECT * FROM customers ORDER BY customer_id`:

| customer_id | name | city |
|---|---|---|
| 1 | Anitha | Bengaluru |
| 2 | Rahul | Pune |
| 4 | Deepa | Madurai |

Anitha changed twice and only the latest city survives. Farhan is deleted. Deepa was inserted and then updated in the same batch. On Delta Lake the same logic is one `MERGE` with `WHEN MATCHED AND op = 'D' THEN DELETE`. On Databricks, Lakeflow declarative pipelines offer AUTO CDC, which applies changes using a sequence column and can keep SCD Type 2 history.

## Follow-ups they ask

- **What happens if the CDC reader stops for a day?** The source must keep the log until the reader catches up. If the log is purged first, you need a fresh snapshot. On Postgres the opposite risk applies: a replication slot holds WAL until it is consumed, so a stopped reader can fill the source disk. Monitor lag on both.
- **Why order by log sequence and not by timestamp?** Two changes can share a timestamp, and clocks can differ. The log sequence is the real commit order.
- **How do schema changes flow through?** Log-based tools emit the new column in later events. The pipeline needs a schema evolution policy: add the column automatically, or stop and alert.
- **Do you keep history or only current state?** Keep the raw change events in a Bronze table for audit and replay, and build both a current-state table and, if needed, an SCD Type 2 table from them.

## Common mistakes

- Calling an `updated_at` poll "CDC" and claiming it captures deletes.
- Applying a batch of changes in arrival order without collapsing to the latest change per key.
- Forgetting the initial snapshot, so the target only has rows that changed after CDC was switched on.

## Related questions

- [Full load vs incremental load, and the watermark approach](etl-0002-full-vs-incremental-load-watermark.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
