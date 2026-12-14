---
id: etl-0007
title: "Deduplication: exactly-once vs at-least-once plus dedupe"
topic: etl-elt-pipelines/deduplication
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, streaming-engineer, big-data-engineer, lakehouse-platform-engineer]
rounds: [scenario, system-design, sql-live]
platforms: [kafka, spark, delta-lake, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Deduplication: exactly-once vs at-least-once plus dedupe

## Question

Where do duplicates come from in a data pipeline, and how do you remove them? What is the difference between exactly-once and at-least-once delivery, and which one do you design for?

## 30-second answer

Duplicates come from retries: a producer resends after a timeout, a consumer reprocesses after a crash, a job is rerun, or an incremental load uses an overlap window. At-least-once means nothing is lost but some records may come twice. Exactly-once means each record affects the result once. In practice I design for at-least-once delivery and make the write idempotent: every record carries a unique ID, I deduplicate within the batch with `ROW_NUMBER`, and I insert only IDs the target does not already have. That gives an exactly-once result without relying on every system in the chain.

## Full answer

**Delivery guarantees:**

| Guarantee | Meaning | Typical cause |
|---|---|---|
| At-most-once | May lose records, never duplicates | Offsets committed before processing |
| At-least-once | Never loses, may duplicate | Offsets committed after processing; retries |
| Exactly-once | Each record affects the output once | At-least-once plus idempotent or transactional writes |

"Exactly-once" is really a statement about the end result. Some systems help:

- **Kafka:** an idempotent producer stops duplicates caused by producer retries within a partition. Kafka transactions let a read-process-write job inside Kafka commit its output and its consumer offsets together.
- **Spark Structured Streaming:** with a replayable source, a checkpoint and an idempotent sink such as Delta Lake, the output is exactly-once. Inside `foreachBatch` you get at-least-once unless you make the write idempotent yourself, for example with Delta's `txnAppId` and `txnVersion` write options or a `MERGE`.

None of this covers an outside system that does not take part, such as a REST API you call. So the safe default is: assume at-least-once, and dedupe.

**Where duplicates come from:**

- Source app sends the same event twice (mobile retry on a weak network).
- Producer or consumer retries.
- Incremental loads with a lookback overlap.
- Reruns of a job that appends.
- The same rows in two files, such as a re-sent daily extract.
- Joins that fan out because a dimension has two rows for one key. This is a bug, not a delivery problem, but it shows up as duplicates.

**Layered dedupe in a lakehouse:**

1. Bronze keeps everything as received, for audit.
2. Silver removes exact redelivery by event ID, and keeps one row per business key where needed.
3. The write into Silver inserts only new IDs, so a rerun adds nothing.

Tested with Python's built-in `sqlite3`. A UPI payment event `e1` is delivered twice:

```sql
CREATE TABLE stg_payment_events (
    event_id TEXT, upi_txn_id TEXT, status TEXT, amount_inr INTEGER,
    event_ts TEXT, ingested_at TEXT
);
INSERT INTO stg_payment_events VALUES
 ('e1', 'T100', 'PENDING', 499, '2026-12-14 10:00:00', '2026-12-14 10:00:05'),
 ('e1', 'T100', 'PENDING', 499, '2026-12-14 10:00:00', '2026-12-14 10:00:09'),  -- redelivered
 ('e2', 'T100', 'SUCCESS', 499, '2026-12-14 10:00:04', '2026-12-14 10:00:10'),
 ('e3', 'T200', 'SUCCESS', 120, '2026-12-14 10:01:00', '2026-12-14 10:01:02');

CREATE TABLE payment_events (
    event_id TEXT PRIMARY KEY, upi_txn_id TEXT, status TEXT, amount_inr INTEGER, event_ts TEXT
);
-- e3 was already loaded by an earlier batch
INSERT INTO payment_events VALUES ('e3', 'T200', 'SUCCESS', 120, '2026-12-14 10:01:00');

INSERT INTO payment_events (event_id, upi_txn_id, status, amount_inr, event_ts)
SELECT event_id, upi_txn_id, status, amount_inr, event_ts
FROM (
    SELECT s.*,
           ROW_NUMBER() OVER (PARTITION BY event_id ORDER BY ingested_at) AS rn
    FROM stg_payment_events s
) AS d
WHERE rn = 1
  AND NOT EXISTS (SELECT 1 FROM payment_events t WHERE t.event_id = d.event_id);
```

Output of `SELECT * FROM payment_events ORDER BY event_ts`:

| event_id | upi_txn_id | status | amount_inr | event_ts |
|---|---|---|---|---|
| e1 | T100 | PENDING | 499 | 2026-12-14 10:00:00 |
| e2 | T100 | SUCCESS | 499 | 2026-12-14 10:00:04 |
| e3 | T200 | SUCCESS | 120 | 2026-12-14 10:01:00 |

Running the same `INSERT` a second time leaves the count at 3.

Note that `e1` and `e2` are not duplicates. They are two real status changes of the same payment. If you need the current status per payment, that is a second step, keyed on the business key:

```sql
SELECT upi_txn_id, status, amount_inr
FROM (
    SELECT p.*,
           ROW_NUMBER() OVER (PARTITION BY upi_txn_id ORDER BY event_ts DESC) AS rn
    FROM payment_events p
)
WHERE rn = 1
ORDER BY upi_txn_id;
```

| upi_txn_id | status | amount_inr |
|---|---|---|
| T100 | SUCCESS | 499 |
| T200 | SUCCESS | 120 |

**In streaming.** Spark's `dropDuplicates` on an event ID keeps state for every ID it has seen, so pair it with a watermark to bound that state. Spark 3.5 added `dropDuplicatesWithinWatermark` for the case where duplicates arrive within a known delay.

## Follow-ups they ask

- **The source has no event ID. How do you dedupe?** Build one from the columns that define the record, for example a hash of the transaction ID, status and event time. Agree the definition with the source team.
- **Two rows share a key but have different values. Which one wins?** The one with the latest source sequence or update time. Use a deterministic tie-breaker, such as ingestion time and then file name, so reruns pick the same row.
- **Why not just `SELECT DISTINCT`?** It only removes rows that match in every column. A redelivered event with a different ingestion time survives it.
- **How do you find duplicates already in a table?** `GROUP BY` the key `HAVING COUNT(*) > 1`, then trace them back to the load that wrote them.

## Common mistakes

- Treating two status updates of the same payment as duplicates and deleting real history.
- Deduplicating within each batch only, so a record that arrives in two different batches is still loaded twice.
- Calling a pipeline exactly-once because Kafka is configured for it, while the final sink is a plain append.

## Related questions

- [Idempotent pipelines and safe reruns](etl-0004-idempotent-pipelines-safe-reruns.md)
- [Change data capture: log-based vs query-based vs triggers](etl-0003-change-data-capture-methods.md)
- [Find the second highest salary in each department](../sql/sql-0001-second-highest-salary-per-department.md)

---

**Darunz** · Darun N · Chennai
