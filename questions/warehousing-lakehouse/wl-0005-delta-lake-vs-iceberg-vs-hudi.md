---
id: wl-0005
title: Delta Lake vs Apache Iceberg vs Apache Hudi
topic: warehousing-lakehouse/table-formats
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, lakehouse-platform-engineer, big-data-engineer]
rounds: [system-design, screening]
platforms: [delta-lake, iceberg, spark, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Delta Lake vs Apache Iceberg vs Apache Hudi

## Question

Delta Lake, Apache Iceberg and Apache Hudi are all open table formats. What do they have in common, how do they differ at a high level, and how would you choose one for a new platform?

## 30-second answer

All three add a metadata layer over data files, usually Parquet, in object storage. That gives ACID commits, snapshots and time travel, schema evolution and row-level updates and deletes. They differ mainly in how the metadata is organized and where each grew up. Delta Lake uses an ordered transaction log and is closest to Spark and Databricks. Iceberg uses a tree of metadata and manifest files tracked by a catalog, has hidden partitioning and partition evolution, and is supported by many engines. Hudi was built for fast incremental upserts and has copy-on-write and merge-on-read table types with built-in table services. Their features have grown closer over time, so I choose mainly by the engines and catalog the platform uses, not by a feature checklist.

## Full answer

### What they share

- Data stays in open file formats in your own storage (S3, ADLS, GCS).
- A commit is atomic: readers see the whole change or none of it.
- Each commit creates a new snapshot, so you can read older versions.
- Schema changes such as adding a column are tracked in metadata.
- `MERGE`, `UPDATE` and `DELETE` are supported, at least through Spark.
- Maintenance is needed: compacting small files and cleaning up files from old snapshots.

### How they differ, at a high level

| | Delta Lake | Apache Iceberg | Apache Hudi |
|---|---|---|---|
| Where it started | Databricks | Netflix | Uber |
| Metadata design | Ordered log of JSON commits in `_delta_log`, with periodic Parquet checkpoints | Table metadata file pointing to snapshots; each snapshot has a manifest list and manifest files that list data files | Timeline of actions in a `.hoodie` folder, plus indexes that map record keys to files |
| How the current version is found | Read the log in the table folder | The catalog stores a pointer to the current metadata file and swaps it atomically on commit | Read the timeline in the table folder |
| Stand-out ideas | Tight Spark and Databricks integration, Change Data Feed, deletion vectors, liquid clustering | Hidden partitioning, partition evolution without rewriting old data, a catalog REST specification, wide engine support | Record-level indexing, copy-on-write and merge-on-read table types, incremental queries, built-in compaction, clustering and cleaning services |
| Natural fit | Teams built on Databricks or Spark | Multi-engine platforms where Spark, Trino, Flink and warehouse engines share tables | Upsert-heavy pipelines such as CDC from databases with frequent updates |

### Two ideas interviewers like to probe

**Copy-on-write vs merge-on-read.** With copy-on-write, an update rewrites the affected data files, so reads are simple and fast but writes cost more. With merge-on-read, an update writes a small file of changes or deletes, and readers merge it with the base files until compaction runs. Hudi made this choice explicit as two table types. Iceberg (delete files in its newer spec versions) and Delta Lake (deletion vectors) now also offer merge-on-read style options.

**Hidden partitioning in Iceberg.** You declare a partition as a transform of a column, such as `days(order_ts)`. Queries filter on `order_ts` directly and Iceberg prunes partitions for you, so users do not need to know a separate partition column exists. You can also change the partition scheme later, and old data keeps its old layout.

### Interoperability

The formats are no longer islands. Some tools can expose one format's tables to readers of another. For example, Delta Lake has a feature (UniForm) that can also write Iceberg metadata so Iceberg readers can query the same data. Check your platform's current documentation before relying on any such feature, since support levels change quickly.

### How I would choose

1. **Engines.** List every engine that must read and write the tables (Spark, Databricks, Trino, Flink, a cloud warehouse, a serverless query service). Pick the format they all support well for writing, not just reading.
2. **Catalog and governance.** The catalog decides access control, discovery and lineage. The format must fit the catalog you plan to run.
3. **Workload.** Mostly append and batch analytics, or heavy upserts and deletes from CDC? Test the real update pattern.
4. **Team and operations.** Who will run compaction, cleanup and upgrades? A managed platform that handles these for one format may matter more than small feature gaps.
5. **Proof of concept.** Load a realistic slice of data, run the real queries and `MERGE` jobs, and measure. Avoid choosing on blog benchmarks.

## Follow-ups they ask

- **Which one is fastest?** It depends on the engine, data layout, file sizes and workload. Published benchmarks often reflect one vendor's setup. I would test my own workload.
- **Why does Iceberg need a catalog?** The catalog holds the pointer to the current metadata file and makes the commit atomic by swapping that pointer. Without a reliable catalog, two writers could both think they committed.
- **What is a Hudi record key?** A key that identifies each record, which Hudi uses with its index to find the file holding that record during an upsert.
- **Can you migrate between formats?** Yes, by rewriting the data or, in some cases, by converting or generating metadata over the existing Parquet files. Plan for testing, since features and partition layouts differ.
- **Do these replace a warehouse?** They give lakehouse tables warehouse-like reliability. You still need modeling, governance and a query engine on top.

## Common mistakes

- Treating one format as "the best" without naming the engines and workload.
- Quoting precise benchmark numbers or feature gaps from memory. They change with each release.
- Forgetting that all three still need maintenance jobs for small files and old snapshots.
- Saying any of the three is owned by one vendor. All three are open source: Iceberg and Hudi are Apache Software Foundation projects, and Delta Lake is a Linux Foundation project.

## Related questions

- [Delta Lake: what does the transaction log give you?](wl-0004-delta-lake-transaction-log.md)
- [Data warehouse vs data lake vs lakehouse](wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Parquet vs Avro vs ORC vs CSV and JSON](wl-0003-parquet-vs-avro-vs-orc-vs-csv-json.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](wl-0002-medallion-architecture-bronze-silver-gold.md)

---

**Darunz** · Darun N · Chennai
