---
id: wl-0001
title: Data warehouse vs data lake vs lakehouse
topic: warehousing-lakehouse/architecture
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer]
rounds: [screening, system-design]
platforms: [delta-lake, iceberg, databricks, snowflake, s3, adls]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Data warehouse vs data lake vs lakehouse

## Question

What is the difference between a data warehouse, a data lake and a lakehouse? When would you choose each?

## 30-second answer

A data warehouse stores cleaned, structured data in tables with a fixed schema and is built for fast SQL and BI. A data lake stores any kind of data, raw files of any format, cheaply in object storage, and applies a schema only when you read it. That makes it flexible but easy to turn into a mess, and plain files give you no transactions. A lakehouse keeps the data in open file formats on the same cheap storage, but adds a table format like Delta Lake or Apache Iceberg on top. That brings warehouse features such as ACID transactions, schema enforcement and time travel to the lake, so one copy of data can serve BI, data science and ML.

## Full answer

| | Data warehouse | Data lake | Lakehouse |
|---|---|---|---|
| Data kept | Structured, cleaned | Anything: CSV, JSON, Parquet, images, logs | Anything, with tables on top for structured data |
| Schema | Schema on write (checked at load) | Schema on read (applied by the reader) | Schema enforced at write for tables, raw files still allowed |
| Storage | Managed by the warehouse, often in its own format | Cheap object storage (S3, ADLS, GCS) | Cheap object storage, open formats (Parquet plus a table format) |
| Transactions | Yes | No, just files | Yes, through the table format's metadata log |
| Main users | BI analysts, finance | Data engineers, data scientists | All of them |
| Strengths | Fast SQL, governance, consistency | Low cost, any format, good for ML and raw history | One copy of data for BI and ML, open formats, no lock-in to one engine |
| Weak spots | Cost for very large raw data, less suited to unstructured data and ML | Data swamp risk, no updates or deletes without rewriting files, readers can see half-written data | Needs table maintenance (compaction, cleanup of old files), more design choices for the team |

### How each one came about, in one line each

- **Warehouse.** Built for reporting. Data is modeled (often as star schemas) before anyone queries it.
- **Lake.** Built when data volume and variety grew and storing everything in a warehouse became expensive or impossible. Store first, model later.
- **Lakehouse.** Built because teams ended up keeping two copies (a lake for raw data and ML, a warehouse for BI) and spent effort keeping them in sync. Table formats made the lake reliable enough to serve BI directly.

### Simple example

A UPI payments company in Bengaluru:

- **Lake only.** Every payment event lands as JSON files in S3. Data scientists read them for fraud models. Finance cannot easily trust totals, because files can be partly written, duplicated or later corrected.
- **Lake plus warehouse.** A nightly job loads cleaned payments into a warehouse for finance dashboards. Now there are two copies and two sets of pipelines.
- **Lakehouse.** Events are ingested into Delta or Iceberg tables in the same storage. A cleaned table and a modeled reporting layer sit on top. Finance dashboards and the fraud model read the same governed tables.

### Choosing

- Mostly structured data, BI is the main use, the team is SQL-heavy: a cloud warehouse is a fine choice.
- Lots of semi-structured or unstructured data, ML, long raw history, more than one compute engine: a lakehouse.
- A plain lake with no table format today is mostly a landing zone, not the place reports should read from.

The lines are blurring. Warehouses increasingly read and write open table formats, and lakehouse platforms offer warehouse-style SQL engines. In an interview, describe the properties rather than arguing which product belongs in which box.

## Follow-ups they ask

- **What is schema on read vs schema on write?** Schema on write checks the data against the table's schema when it is loaded and rejects bad rows. Schema on read stores the file as it is and applies a schema when a query reads it.
- **What is a data swamp?** A lake where nobody knows what files exist, who owns them, how fresh or correct they are. Catalogs, ownership and quality checks prevent it.
- **What does a table format add over plain Parquet files?** A metadata layer that lists which files make up each version of the table. That gives atomic commits, consistent reads, schema checks, time travel and row-level updates through `MERGE`.
- **Is a lakehouse always cheaper?** Storage is cheap, but compute, maintenance jobs and engineering time still cost money. Compare full cost for the actual workload.
- **Where does the medallion architecture fit?** It is a way to organize tables inside a lakehouse: raw Bronze, cleaned Silver, business-ready Gold.

## Common mistakes

- Saying a data lake "has no schema". The schema exists; it is applied when reading.
- Saying a lakehouse is a product. It is an architecture; Databricks, and engines that use Iceberg or Delta tables, are ways to build one.
- Saying a lakehouse replaces data modeling. You still need clean layers and dimensional models for BI.

## Related questions

- [Medallion architecture: what goes in Bronze, Silver and Gold?](wl-0002-medallion-architecture-bronze-silver-gold.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)
- [Delta Lake: what does the transaction log give you?](wl-0004-delta-lake-transaction-log.md)
- [Delta Lake vs Apache Iceberg vs Apache Hudi](wl-0005-delta-lake-vs-iceberg-vs-hudi.md)
- [Star schema vs snowflake schema](../data-modeling/dm-0002-star-schema-vs-snowflake-schema.md)

---

**Darunz** · Darun N · Chennai
