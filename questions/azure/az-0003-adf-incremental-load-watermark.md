---
id: az-0003
title: Incremental load in Azure Data Factory with a watermark and Lookup
topic: azure/data-factory
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, azure-data-engineer, etl-bi-developer]
rounds: [screening, scenario]
platforms: [azure-data-factory, sql-server, adls]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Incremental load in Azure Data Factory with a watermark and Lookup

## Question

A SQL Server `orders` table gets new and updated rows every day, with a `last_modified` column. Design an Azure Data Factory pipeline that copies only the new or changed rows to ADLS each run, instead of the full table.

## 30-second answer

I keep a watermark table that stores the last `last_modified` value loaded for each source table. The pipeline has a Lookup that reads the old watermark and a second Lookup that reads the current `MAX(last_modified)` from the source. The Copy activity copies rows where `last_modified` is greater than the old value and up to the new value. Only if the copy succeeds, a Stored Procedure activity writes the new value back to the watermark table. So a failed run does not move the watermark, and the next run picks up the same rows again.

## Full answer

**1. Watermark (control) table**

```sql
CREATE TABLE etl.watermark (
    table_name      VARCHAR(100) PRIMARY KEY,
    watermark_value DATETIME2    NOT NULL
);
INSERT INTO etl.watermark VALUES ('dbo.orders', '1900-01-01');

CREATE PROCEDURE etl.usp_update_watermark
    @table_name VARCHAR(100), @new_value DATETIME2
AS
BEGIN
    UPDATE etl.watermark
    SET watermark_value = @new_value
    WHERE table_name = @table_name;
END;
```

**2. Pipeline activities**

```text
LookupOldWatermark ─┐
                    ├─> CopyIncremental ──(on success)──> UpdateWatermark
LookupNewWatermark ─┘
```

- **LookupOldWatermark** (Lookup, first row only):
  `SELECT watermark_value FROM etl.watermark WHERE table_name = 'dbo.orders'`
- **LookupNewWatermark** (Lookup, first row only):
  `SELECT MAX(last_modified) AS new_value FROM dbo.orders`
- **CopyIncremental** (Copy activity). Source query, as dynamic content:

  ```sql
  SELECT *
  FROM dbo.orders
  WHERE last_modified >  '@{activity('LookupOldWatermark').output.firstRow.watermark_value}'
    AND last_modified <= '@{activity('LookupNewWatermark').output.firstRow.new_value}'
  ```

  Sink: Parquet in ADLS, with a dated folder, for example
  `raw/orders/load_date=@{formatDateTime(utcNow(), 'yyyy-MM-dd')}/orders_@{pipeline().RunId}.parquet`
- **UpdateWatermark** (Stored Procedure activity, on Copy success): calls `etl.usp_update_watermark` with `table_name = 'dbo.orders'` and `new_value = @{activity('LookupNewWatermark').output.firstRow.new_value}`.

**Why read the new watermark before copying.** If you set the watermark to "now" after the copy, rows inserted while the copy was running could be skipped. Taking `MAX(last_modified)` first and copying up to that value gives a closed window. Rows that arrive during the copy are picked up next run.

**Many tables.** Put the list of tables, their watermark columns and target folders in a control table. A Lookup reads the list, and a ForEach runs a parameterised child pipeline for each table. One pipeline then loads 50 tables.

**Connecting to on-premises SQL Server.** Use a self-hosted integration runtime installed on a machine that can reach the database. Store the database password in Azure Key Vault and reference it from the linked service.

**After the copy.** The files in ADLS hold inserts and updates mixed together. A Databricks job then runs `MERGE` on the order key into a Delta table so updated orders replace old versions.

Docs: [Incrementally copy data with a watermark (ADF tutorial)](https://learn.microsoft.com/azure/data-factory/tutorial-incremental-copy-portal)

## Follow-ups they ask

- **How do you catch deleted rows?** A watermark cannot see deletes. Use soft deletes in the source (`is_deleted` flag), SQL Server change tracking or CDC, or a periodic full key comparison.
- **What if the source has no `last_modified` column?** Use an increasing ID for insert-only tables, change tracking or CDC in the database, or a full load with a hash comparison for small tables.
- **Can rows be missed at the boundary?** With `>` old and `<=` new, a row stamped exactly at the new value is copied in this run and skipped next time, so there are no duplicates. The real risk is a row that commits late with an older timestamp. Add a small overlap (for example re-read the last 10 minutes) and make the target load idempotent with `MERGE`.
- **How do you rerun a failed day?** Because the watermark only moves on success, simply rerun. For a manual backfill, set the watermark value back and run again, with a `MERGE` target so duplicates are not created.
- **Is there a built-in option?** Yes. ADF and Fabric have change data capture features and a metadata-driven copy tool, but interviewers still expect you to explain the watermark pattern.

## Common mistakes

- Updating the watermark even when the copy fails, so rows are lost.
- Using `utcNow()` as the new watermark instead of the source's max value, which mixes server clocks and time zones.
- Forgetting an index on `last_modified`, so every incremental query scans the whole source table.
- Appending incremental files to the target without a `MERGE`, so updated orders appear twice.
- Hard-coding the table name in every pipeline instead of using parameters and a control table.

## Related questions

- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Design an Azure batch data pipeline end to end](az-0005-design-azure-batch-pipeline-end-to-end.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
