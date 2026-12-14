---
id: db-0001
title: Auto Loader vs COPY INTO on Databricks
topic: databricks/ingestion
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, scenario]
platforms: [databricks, delta-lake, adls, s3]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Auto Loader vs COPY INTO on Databricks

## Question

Files land in cloud storage every few minutes. How would you load them incrementally into a Delta table on Databricks, and when would you pick Auto Loader over `COPY INTO`?

## 30-second answer

Both load only new files and skip files already loaded. `COPY INTO` is a SQL command that is simple and fits a few thousand files loaded on a schedule. Auto Loader is a Structured Streaming source (`cloudFiles`) that scales to millions of files, can use file notifications instead of listing the folder, and handles schema inference and schema evolution. For most new pipelines, and anything large or growing, I use Auto Loader, usually with `trigger(availableNow=True)` so it runs like a batch job.

## Full answer

| | Auto Loader | COPY INTO |
|---|---|---|
| Interface | Structured Streaming source `cloudFiles` (Python, SQL, declarative pipelines) | SQL command |
| Tracks loaded files in | The stream's checkpoint | The target table's load history |
| Scale | Millions of files | Thousands of files |
| Finding new files | Directory listing or file notification mode | Lists the source folder |
| Schema | Inference, evolution and a `_rescued_data` column for unexpected fields | Schema from the table, with options to merge new columns |
| Run style | Continuous or scheduled (`availableNow`) | Scheduled |

Auto Loader, run as an incremental batch:

```python
(spark.readStream
      .format("cloudFiles")
      .option("cloudFiles.format", "json")
      .option("cloudFiles.schemaLocation", "/Volumes/main/sales/checkpoints/orders_schema")
      .load("/Volumes/main/sales/landing/orders")
      .writeStream
      .option("checkpointLocation", "/Volumes/main/sales/checkpoints/orders")
      .trigger(availableNow=True)
      .toTable("main.sales.bronze_orders"))
```

COPY INTO:

```sql
COPY INTO main.sales.bronze_orders
FROM '/Volumes/main/sales/landing/orders'
FILEFORMAT = JSON
COPY_OPTIONS ('mergeSchema' = 'true');
```

Running `COPY INTO` again loads only files it has not loaded before.

## Follow-ups they ask

- **What is file notification mode?** Auto Loader subscribes to storage events (through a queue) instead of listing the folder, which is faster when the folder holds very many files.
- **What happens when a new column appears?** By default Auto Loader stops the stream, updates the stored schema, and continues on restart with the new column; other modes rescue or ignore new columns.
- **How do you reprocess everything?** Use a new checkpoint location for Auto Loader. For `COPY INTO`, the `force` copy option reloads files.
- **Where does this fit in a medallion design?** It is the Bronze ingestion step; cleaning happens in Silver.

## Common mistakes

- Sharing one checkpoint location between two streams.
- Putting the checkpoint inside the landing folder that Auto Loader reads.
- Saying Auto Loader must run all the time; `availableNow` runs it as a batch and stops.

## Related questions

- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
