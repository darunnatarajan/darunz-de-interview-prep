---
id: wl-0004
title: "Delta Lake: what does the transaction log give you?"
topic: warehousing-lakehouse/delta-lake
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, lakehouse-platform-engineer, azure-data-engineer, big-data-engineer]
rounds: [screening, scenario]
platforms: [delta-lake, databricks, spark]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Delta Lake: what does the transaction log give you?

## Question

A Delta table is just Parquet files plus a `_delta_log` folder. What is in that log, and how does it give you ACID transactions, time travel, schema enforcement and `MERGE`?

## 30-second answer

The `_delta_log` folder holds one JSON commit file per table version. Each commit lists which Parquet files were added and removed, plus schema and operation details. The table's current state is whatever files are added and not yet removed, after replaying the log. Because a write only becomes visible when its commit file is created, and only one writer can create a given version, a write is all or nothing and readers always see a complete snapshot. Old versions stay listed in the log, so I can query or restore them. The schema is stored in the log, so writes that do not match are rejected. And `MERGE` works by writing new files for changed data and committing the removes and adds together.

## Full answer

### What the log looks like

```
orders/
├── _delta_log/
│   ├── 00000000000000000000.json     <- version 0: create table, first files
│   ├── 00000000000000000001.json     <- version 1: an append
│   ├── 00000000000000000002.json     <- version 2: a MERGE
│   ├── ...
│   ├── 00000000000000000010.checkpoint.parquet
│   └── _last_checkpoint
├── part-00000-....snappy.parquet
└── part-00001-....snappy.parquet
```

Each commit file has one action per line. A simplified `MERGE` commit, with most fields trimmed, looks like this:

```json
{"commitInfo": {"operation": "MERGE", "timestamp": 1765350000000}}
{"remove": {"path": "part-00000-aaa.snappy.parquet", "dataChange": true}}
{"add": {"path": "part-00000-bbb.snappy.parquet", "dataChange": true, "stats": "{\"numRecords\":1200}"}}
```

Other actions include `metaData` (schema, partition columns, table properties) and `protocol` (which reader and writer features the table needs). Every so often Delta writes a Parquet **checkpoint** that sums up the state so far, so a reader starts from the latest checkpoint and replays only the newer JSON files.

### What each feature comes from

| Feature | How the log provides it |
|---|---|
| **Atomicity** | Data files are written first, but nobody sees them until the commit file for the next version is created. If the job dies before that, the stray files are simply not part of the table. |
| **Consistency and isolation** | Readers pick a version and read exactly the files listed for it, so they never see half of a write. Writers use optimistic concurrency: if two try to create the same version, one wins and the other checks for conflicts, then retries on top or fails. |
| **Durability** | Commits and data files are in durable cloud storage. |
| **Time travel** | Older versions are still described in the log, and their data files stay until `VACUUM` removes them. |
| **Schema enforcement** | The table schema is in the `metaData` action. A write with an unknown column or wrong type is rejected unless schema evolution is turned on. |
| **MERGE, UPDATE, DELETE** | Find the files holding affected rows, write replacements, commit `remove` for old files and `add` for new ones in one version. Newer Delta versions can instead record deleted rows in deletion vectors, which avoids rewriting whole files for small changes. |
| **Audit** | `DESCRIBE HISTORY` reads `commitInfo`: who ran what operation and when. |
| **Data skipping** | `add` actions carry column statistics such as min and max, so queries can skip files without opening them. |

### Commands you should know

These are Delta SQL commands for Spark or Databricks. They do not run in SQLite, so no output is shown.

```sql
-- see the versions
DESCRIBE HISTORY main.sales.orders;

-- read an older version
SELECT * FROM main.sales.orders VERSION AS OF 12;
SELECT * FROM main.sales.orders TIMESTAMP AS OF '2026-12-01';

-- undo a bad load
RESTORE TABLE main.sales.orders TO VERSION AS OF 12;

-- upsert from a staging table
MERGE INTO main.sales.orders AS t
USING main.sales.stg_orders AS s
  ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

-- remove data files no longer referenced by recent versions
VACUUM main.sales.orders;
```

Schema evolution on write in PySpark, when a new column is expected:

```python
(new_df.write
       .format("delta")
       .mode("append")
       .option("mergeSchema", "true")
       .saveAsTable("main.sales.orders"))
```

Without `mergeSchema`, an append with an extra column fails, which is schema enforcement doing its job.

### Limits to mention

- Time travel only goes back as far as the log and data files are kept. By default the log keeps about 30 days of history, and `VACUUM` deletes unreferenced files older than 7 days. After a `VACUUM`, older versions may no longer be readable.
- A Delta commit covers one table. Writing two tables as one atomic unit needs extra support from the platform, so check what yours offers before promising it.
- Many tiny commits create many small files. Compaction (`OPTIMIZE`) and well-sized writes keep reads fast.

## Follow-ups they ask

- **What happens when two jobs write to the same table at once?** Both write their data files. Whichever creates the next commit file first wins. The other checks whether the winner touched the same data. If not, it commits as the following version. If it did, it fails with a concurrent modification error and must retry.
- **Why do checkpoints exist?** Replaying thousands of small JSON files on every read would be slow. A checkpoint stores the full state at one version in Parquet.
- **Is `VACUUM` dangerous?** It permanently deletes files. Running it with a very short retention can break time travel and long-running readers, which is why a safety check blocks very short retention by default.
- **How is this different from a Hive table on Parquet?** A Hive-style table finds its files by listing folders and has no commit log, so readers can see partial writes and there is no built-in time travel or row-level `MERGE`.
- **What is Change Data Feed?** A table property that records row-level inserts, updates and deletes per version, so downstream jobs can read only what changed.

## Common mistakes

- Saying time travel keeps history forever.
- Deleting or editing files in the table folder by hand, which breaks the link between the log and the data.
- Thinking schema enforcement means the schema can never change. It can, through `mergeSchema` or `ALTER TABLE`, on purpose.
- Explaining ACID with words only. Tie each letter to the commit file, the snapshot and optimistic concurrency.

## Related questions

- [Delta Lake vs Apache Iceberg vs Apache Hudi](wl-0005-delta-lake-vs-iceberg-vs-hudi.md)
- [Data warehouse vs data lake vs lakehouse](wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
