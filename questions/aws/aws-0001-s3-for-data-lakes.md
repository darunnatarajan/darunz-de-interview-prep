---
id: aws-0001
title: "S3 for data lakes: buckets, prefixes, storage classes, lifecycle and consistency"
topic: aws/s3
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, aws-data-engineer, big-data-engineer]
rounds: [screening, scenario]
platforms: [s3]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# S3 for data lakes: buckets, prefixes, storage classes, lifecycle and consistency

## Question

You are building a data lake on Amazon S3 for an e-commerce company. Explain buckets, keys and prefixes. How would you lay out the folders? Which storage classes would you use for fresh data and for 3-year-old data, and how do lifecycle rules help? Is S3 consistent if a job writes a file and another job reads it straight after?

## 30-second answer

A bucket is a top-level container in one region, and every object has a key, which is its full path. S3 has no real folders; a prefix is just the start of the key, like `raw/orders/`. I lay the lake out by zone and table, with Hive-style partitions such as `order_date=2026-12-24/`, so engines like Athena and Spark can prune. Fresh data stays in S3 Standard; older data moves to cheaper classes such as Standard-IA or Glacier with lifecycle rules, and temporary files expire automatically. Since December 2020, S3 gives strong read-after-write consistency for PUTs and DELETEs, so a reader sees a new or overwritten object as soon as the write succeeds.

## Full answer

**Buckets, keys and prefixes**

- A bucket name is globally unique, and the bucket lives in one AWS region. Keep the lake in the same region as your compute to avoid transfer cost and latency.
- An object key is the full name, for example `curated/orders/order_date=2026-12-24/part-0001.parquet`. The console shows `/` as folders, but it is one flat namespace.
- S3 scales request rates per prefix. AWS documents at least 3,500 write requests per second per partitioned prefix, with higher limits for reads, and it scales further as traffic grows. Spreading load across many prefixes helps very hot workloads. Sudden spikes can return `503 Slow Down` while S3 scales; SDK retries handle this.

**A common layout**

```text
s3://shopkart-lake-prod/
  raw/            # exact copy of source, never edited
    orders/ingest_date=2026-12-24/orders_0130.json.gz
  bronze/         # same data as Parquet, with load metadata
  silver/         # cleaned, deduped, typed
    orders/order_date=2026-12-24/part-0000.snappy.parquet
  gold/           # facts, dimensions, aggregates for BI
  tmp/            # job scratch, expires after 7 days
```

Many teams use one bucket per zone instead, so each zone can have its own access policy and lifecycle. Either works; be consistent.

**Storage classes (pick by how often data is read)**

| Class | Fit |
|---|---|
| S3 Standard | Hot data read often, default |
| S3 Intelligent-Tiering | Access pattern unknown; S3 moves objects between tiers for you |
| S3 Standard-IA | Read rarely but needed fast; per-GB retrieval fee |
| S3 One Zone-IA | Rarely read data you can recreate; stored in one AZ only |
| S3 Glacier Instant Retrieval | Archive read a few times a year, millisecond access |
| S3 Glacier Flexible Retrieval | Archive, retrieval takes minutes to hours |
| S3 Glacier Deep Archive | Compliance copies kept for years, retrieval takes hours |
| S3 Express One Zone | Very low latency, single AZ, uses a different kind of bucket |

The infrequent access and Glacier classes have minimum storage durations and retrieval fees, so moving small or short-lived files there can cost more, not less.

**Lifecycle rules**

```json
{
  "Rules": [
    {
      "ID": "raw-to-cheaper-storage",
      "Filter": { "Prefix": "raw/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 90,  "StorageClass": "STANDARD_IA" },
        { "Days": 365, "StorageClass": "GLACIER" }
      ]
    },
    {
      "ID": "expire-tmp",
      "Filter": { "Prefix": "tmp/" },
      "Status": "Enabled",
      "Expiration": { "Days": 7 }
    },
    {
      "ID": "abort-stuck-multipart",
      "Filter": {},
      "Status": "Enabled",
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 3 }
    }
  ]
}
```

This was not applied here. `GLACIER` is the API name of Glacier Flexible Retrieval. Keep curated and gold data that Athena or Redshift Spectrum queries in Standard or Intelligent-Tiering, since objects in Glacier Flexible Retrieval or Deep Archive cannot be read by these engines until they are restored.

**Consistency**

- Strong read-after-write consistency for PUT and DELETE of objects, in all regions, at no extra cost. After a successful write, a GET or a LIST shows the new object.
- Each single object update is atomic: a reader gets the old or the new version, never half a file.
- There is no locking. If two writers PUT the same key at the same time, the last one wins. Updates across many keys are not atomic, which is why table formats such as Delta Lake, Iceberg or Hudi add a transaction log on top.

**Security basics to mention**

- Block Public Access on, bucket policies plus IAM roles for each job, encryption at rest (SSE-S3 or SSE-KMS), and versioning on raw zones so an accidental delete can be undone.

Docs: [What is Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Optimizing Amazon S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)

## Follow-ups they ask

- **Is a "folder" in S3 a real object?** No. The console may create an empty object ending in `/` to show one, but keys are flat. Prefixes exist only because keys share a start.
- **Why is partitioning by `order_id` a bad idea?** It creates millions of tiny prefixes and files. Partition by low cardinality columns used in filters, usually date.
- **How do you protect raw data from accidental deletes?** Turn on versioning, limit delete rights, and consider Object Lock for compliance data.
- **What is S3 Transfer Acceleration or multipart upload?** Multipart upload splits large files into parts uploaded in parallel and is recommended for big files. Transfer Acceleration speeds up long-distance uploads through edge locations.
- **Why are there so many small files in the lake, and why care?** Streaming and frequent writes create them. They slow down listing and query planning; compact them into files of a few hundred MB.

## Common mistakes

- Saying S3 is eventually consistent for new objects. That has not been true since 2020.
- Moving everything to Glacier to save money, then finding Athena queries fail on archived files.
- No lifecycle rule for temp folders and incomplete multipart uploads, so cost quietly grows.
- Partitioning on high-cardinality columns.
- Keeping the lake in a different region from the compute.

## Related questions

- [The small files problem in Spark and how to fix it](../spark-pyspark/sp-0013-small-files-problem.md)
- [partitionBy on write vs bucketing, and partition pruning](../spark-pyspark/sp-0008-partitionby-vs-bucketing-partition-pruning.md)
- [AWS Glue Data Catalog, crawlers, ETL jobs and job bookmarks](aws-0002-glue-catalog-crawlers-jobs-bookmarks.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)

---

**Darunz** · Darun N · Chennai
