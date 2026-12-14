---
id: db-0004
title: Delta time travel and VACUUM
topic: databricks/delta-lake
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, scenario]
platforms: [databricks, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Delta time travel and VACUUM

## Question

What is time travel in Delta Lake? Someone ran a wrong `UPDATE` on the `orders` table yesterday. How do you see the old data and restore it? What does `VACUUM` do, and how does it affect time travel?

## 30-second answer

Every write to a Delta table creates a new version in the transaction log, and old data files are kept. Time travel lets you query an older version with `VERSION AS OF` or `TIMESTAMP AS OF`, and `RESTORE` brings the table back to that version. `VACUUM` deletes data files that are no longer used by the current version and are older than the retention period, 7 days by default. After that, versions that needed those files cannot be read. So the real time travel window is set by the file retention, not by how long the log is kept.

## Full answer

**How it works.** A Delta table is Parquet data files plus a `_delta_log` folder. Each commit (insert, update, merge, delete, optimize) adds a JSON entry that says which files were added and which were removed. An `UPDATE` does not change files in place. It writes new files and marks the old ones as removed. The old files stay on storage, so older versions can still be read.

**Fixing yesterday's wrong update**

```sql
-- 1. find the bad commit
DESCRIBE HISTORY prod.sales.orders;
-- version | timestamp           | operation | operationParameters
-- 41      | 2026-12-13 18:05:10 | UPDATE    | predicate: city = 'Chennai'
-- 40      | 2026-12-13 02:00:03 | MERGE     | ...

-- 2. look at the data before it
SELECT * FROM prod.sales.orders VERSION AS OF 40 WHERE order_id = 1001;
SELECT * FROM prod.sales.orders TIMESTAMP AS OF '2026-12-13 18:00:00';

-- 3a. restore the whole table
RESTORE TABLE prod.sales.orders TO VERSION AS OF 40;

-- 3b. or fix only the affected rows, keeping later good writes
MERGE INTO prod.sales.orders t
USING (SELECT * FROM prod.sales.orders VERSION AS OF 40 WHERE city = 'Chennai') s
ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET *;
```

`RESTORE` is itself a new commit, so you can undo a restore too. Use option 3b if other good writes happened after the bad one; a full restore would throw those away.

In PySpark:

```python
df = spark.read.option("versionAsOf", 40).table("prod.sales.orders")
```

**VACUUM**

```sql
VACUUM prod.sales.orders DRY RUN;   -- list files that would be deleted
VACUUM prod.sales.orders;           -- delete unreferenced files older than the retention (7 days default)
```

**Two retention settings**

| Table property | Default | Controls |
|---|---|---|
| `delta.deletedFileRetentionDuration` | 7 days | How old a removed data file must be before `VACUUM` can delete it |
| `delta.logRetentionDuration` | 30 days | How long commit history is kept in the log |

Time travel needs both the log entry and the data files. After a normal `VACUUM`, you can go back about 7 days, even though `DESCRIBE HISTORY` still shows 30 days. To keep 30 days of time travel, raise both:

```sql
ALTER TABLE prod.sales.orders SET TBLPROPERTIES (
  'delta.deletedFileRetentionDuration' = 'interval 30 days',
  'delta.logRetentionDuration'         = 'interval 30 days'
);
```

The trade-off is storage cost, since old files stay longer.

**Safety check.** `VACUUM ... RETAIN 0 HOURS` is blocked by default. You can turn the check off, but a short retention can delete files that a long-running query or stream still needs, and it kills time travel. On Unity Catalog managed tables, predictive optimization can run `VACUUM` for you.

Docs: [Remove unused data files with vacuum](https://docs.databricks.com/aws/en/delta/vacuum)

## Follow-ups they ask

- **Is time travel a backup?** No. It lives in the same storage and is limited by retention. For real backups use deep clones or storage-level copies in another location.
- **Does VACUUM delete log files?** No. Log files are cleaned up automatically after checkpoints, based on `delta.logRetentionDuration`.
- **Why did OPTIMIZE not reduce storage?** It writes new compacted files and marks old ones removed. Storage drops only after `VACUUM`.
- **Can a streaming job read an old version?** A stream can start from a given version with the `startingVersion` option, as long as those files still exist.
- **What happens if you query a version whose files were vacuumed?** The query fails with a file-not-found style error.

## Common mistakes

- Saying time travel goes back 30 days by default. In practice, it is about 7 days once `VACUUM` runs.
- Running `VACUUM RETAIN 0 HOURS` in production to save space.
- Using `RESTORE` when later good writes exist, and losing them.
- Treating time travel as a replacement for backups.

## Related questions

- [Delta OPTIMIZE, Z-ORDER and liquid clustering](db-0003-optimize-zorder-liquid-clustering.md)
- [Unity Catalog objects, managed vs external tables, and grants](db-0002-unity-catalog-objects-and-grants.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
