---
id: wl-0003
title: Parquet vs Avro vs ORC vs CSV and JSON
topic: warehousing-lakehouse/file-formats
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, aws-data-engineer, azure-data-engineer, streaming-engineer]
rounds: [screening, scenario]
platforms: [spark, kafka, delta-lake, athena]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Parquet vs Avro vs ORC vs CSV and JSON

## Question

Compare Parquet, Avro, ORC, CSV and JSON. What is the difference between row-based and columnar formats, and which would you use for raw ingestion, streaming messages and analytics tables?

## 30-second answer

CSV and JSON are text formats: easy to read and produce, but large, slow to parse and weak on types. Avro is a binary row format that stores its schema with the data and handles schema changes well, so it suits writing whole records, like Kafka messages and landing data. Parquet and ORC are binary columnar formats: they store each column together, compress very well, and let engines read only the columns and row groups a query needs. For analytics tables I use Parquet, which is also what Delta Lake and Iceberg tables usually store underneath. ORC is similar and is common in Hive-based stacks.

## Full answer

### Row vs columnar, with one picture in words

Three payments: (T1, Chennai, 250), (T2, Pune, 1200), (T3, Chennai, 80).

- **Row layout** stores them as `T1,Chennai,250 | T2,Pune,1200 | T3,Chennai,80`. Writing a full new record is one append. Reading one whole record is one place.
- **Columnar layout** stores `T1,T2,T3 | Chennai,Pune,Chennai | 250,1200,80`. A query like `SUM(amount)` reads only the amount column. Values of one column look alike (many repeated city names), so they compress much better.

Analytics queries usually read a few columns across many rows, so columnar wins. Transactional writes and message passing deal with whole records, so row formats fit.

### The formats

| | CSV | JSON (lines) | Avro | Parquet | ORC |
|---|---|---|---|---|---|
| Layout | Row, text | Row, text | Row, binary | Columnar, binary | Columnar, binary |
| Schema | None (header at most) | None, self-describing keys | Stored in the file header | Stored in the file footer | Stored in the file footer |
| Types | Everything is text | Strings, numbers, booleans, nested objects | Rich types, nested | Rich types, nested | Rich types, nested |
| Nested data | No | Yes | Yes | Yes | Yes |
| Compression | Whole-file only (gzip etc.) | Whole-file only | Per block | Per column chunk, plus encodings | Per column stream, plus encodings |
| Column pruning | No | No | No | Yes | Yes |
| Skipping data with min/max stats | No | No | No | Yes, per row group | Yes, per stripe and finer |
| Schema evolution | Fragile | Flexible but untyped | Strong, with clear rules for adding and removing fields | Adding columns is easy; table formats help with more | Similar to Parquet |
| Human readable | Yes | Yes | No | No | No |
| Typical use | Exports, small files from business users | APIs, logs, events | Kafka messages, landing raw records | Analytics, lakehouse tables | Hive and older Hadoop warehouses |

### Why Parquet is fast for analytics

- **Column pruning.** Only the columns in the query are read from storage.
- **Predicate pushdown.** Each row group stores min and max values per column. A filter like `txn_date = '2026-12-10'` lets the reader skip row groups whose range cannot match.
- **Encodings.** Dictionary encoding stores a repeated value like "Chennai" once and uses small codes after that. Run-length encoding packs repeated values tightly.
- **Splittable.** Engines like Spark can split one large Parquet file across many tasks by row group.

### A note on compression and splitting

A large `.csv.gz` file cannot be split, so one Spark task must read it all. Parquet and Avro compress inside the file in blocks, so the file stays splittable. Common codecs are Snappy (fast) and Zstandard or gzip (smaller files, more CPU).

### What I would choose

| Stage | Format | Why |
|---|---|---|
| Messages on Kafka | Avro (often with a schema registry), or JSON for simple cases | Compact rows, schema checked between producer and consumer |
| Raw landing from source | Whatever the source gives (CSV, JSON, Avro) | Keep it faithful for replay |
| Bronze, Silver and Gold tables | Delta Lake or Iceberg tables, which use Parquet files | Columnar speed plus transactions |
| Files for business users | CSV or Excel | They can open it |

Converting in PySpark is a one-liner, for example `spark.read.json(path).write.format("delta").save(target)` or `.parquet(target)`.

## Follow-ups they ask

- **Why not update one row in a Parquet file?** Parquet files are immutable. Changing a row means writing a new file. Table formats like Delta Lake track which files are current so updates look like row changes.
- **What is the small files problem?** Thousands of tiny Parquet files mean more metadata, more file opens and poor compression. Fix it by compacting files (for example `OPTIMIZE` on Delta Lake) and by tuning write sizes.
- **Is Avro or Parquet better for schema evolution?** Avro has the most complete rules for reading old data with a new schema, which is why it is common in messaging. For tables, the table format (Delta, Iceberg) manages schema changes over Parquet.
- **How does Spark get a schema from CSV or JSON?** By inference, which scans data and can guess wrong (an employee code like 00123 read as a number becomes 123). Give an explicit schema in production.
- **What is a row group?** A horizontal slice of a Parquet file, holding a chunk of each column for a set of rows, with its own statistics.

## Common mistakes

- Saying Parquet is "compressed CSV". It is a different, columnar layout with metadata and statistics.
- Keeping analytics data in JSON because "it is flexible", and paying for slow scans every day.
- Writing one huge gzip CSV and wondering why Spark uses one task to read it.
- Forgetting that Delta Lake and Iceberg tables are made of Parquet files, so Parquet knowledge still matters.

## Related questions

- [Data warehouse vs data lake vs lakehouse](wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Delta Lake: what does the transaction log give you?](wl-0004-delta-lake-transaction-log.md)
- [Delta Lake vs Apache Iceberg vs Apache Hudi](wl-0005-delta-lake-vs-iceberg-vs-hudi.md)
- [Difference between repartition and coalesce in Spark](../spark-pyspark/sp-0001-repartition-vs-coalesce.md)

---

**Darunz** · Darun N · Chennai
