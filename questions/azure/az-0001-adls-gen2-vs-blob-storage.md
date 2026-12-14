---
id: az-0001
title: ADLS Gen2 vs Azure Blob Storage and the hierarchical namespace
topic: azure/storage
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, azure-data-engineer, lakehouse-platform-engineer]
rounds: [screening]
platforms: [adls]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# ADLS Gen2 vs Azure Blob Storage and the hierarchical namespace

## Question

What is the difference between Azure Data Lake Storage Gen2 and Azure Blob Storage? What does the hierarchical namespace give you, and which would you use for a data lake?

## 30-second answer

ADLS Gen2 is not a separate service. It is a normal Azure storage account with the hierarchical namespace turned on. Plain Blob Storage has a flat namespace: "folders" are only prefixes in blob names. With the hierarchical namespace you get real directories, so renaming or deleting a folder is one quick atomic operation, and you can set POSIX-style ACLs on folders and files. Spark and Databricks jobs rename and list folders a lot, so for a data lake I always use ADLS Gen2. Plain Blob is fine for app files, images and backups.

## Full answer

**Flat vs hierarchical**

In a flat Blob container, `sales/2026/12/orders.parquet` is a single blob name. The `/` characters only look like folders. To rename the `sales/2026` "folder", Azure must copy and delete every blob under that prefix, one by one. For a folder with a million files, that is slow and not atomic: a failure halfway leaves half-renamed data.

With the hierarchical namespace, directories are real objects. Renaming or deleting a directory changes one entry. Spark writes job output to a temporary folder and renames it at the end, so this makes jobs faster and safer.

| | Blob Storage (flat) | ADLS Gen2 (hierarchical namespace on) |
|---|---|---|
| Folders | Virtual, name prefixes | Real directories |
| Rename or delete a folder | Copy and delete every blob, not atomic | Single atomic operation |
| Access control | Azure RBAC, SAS, at account or container level | Azure RBAC plus POSIX-like ACLs on each folder and file |
| Endpoint and driver | `https://<account>.blob.core.windows.net` | Also `https://<account>.dfs.core.windows.net`, used by Spark's ABFS driver as `abfss://` |
| Best for | Images, documents, backups, static websites, app data | Analytics data lakes: Spark, Databricks, Synapse, ADF |

**Same account, same tiers.** Both use a general-purpose v2 storage account, with hot, cool, cold and archive tiers, lifecycle rules and redundancy options (LRS, ZRS, GRS). Blob APIs still work on an ADLS Gen2 account, so most tools can read it either way.

**Path example for Databricks**

```python
path = "abfss://raw@stdarunzlake.dfs.core.windows.net/food_orders/2026/12/14/"
df = spark.read.json(path)
```

`raw` is the container (file system), `stdarunzlake` is the storage account.

**Turning it on.** Choose "Enable hierarchical namespace" when you create the account. An existing Blob account can be upgraded, but the change cannot be undone. Check first that every feature and tool you use supports hierarchical namespace accounts, because some Blob features have limits there.

**Cost.** Storage prices are similar, but transaction pricing differs a bit. Microsoft's point is that faster rename and delete operations shorten compute time, which is usually the bigger part of the bill.

Docs: [Azure Data Lake Storage hierarchical namespace](https://learn.microsoft.com/azure/storage/data-lake-storage/namespace)

## Follow-ups they ask

- **What happened to ADLS Gen1?** It was a separate service and has been retired. Gen2 is built on Blob Storage.
- **RBAC or ACLs, which wins?** Azure RBAC is checked first. If RBAC already grants the access, ACLs are not checked. ACLs give finer, folder-level control when RBAC does not grant it.
- **How do you organise containers in a lake?** Common layouts are one container per layer (`raw` or `bronze`, `silver`, `gold`) or per domain, with folders by source and date.
- **Can you turn off the hierarchical namespace later?** No. Once enabled, it stays on.

## Common mistakes

- Saying ADLS Gen2 is a different service from Blob Storage.
- Using the `blob.core.windows.net` endpoint with `wasbs://` for new Spark work instead of `abfss://` on the `dfs` endpoint.
- Creating a lake account without the hierarchical namespace, then needing an upgrade later.
- Giving everyone Storage Blob Data Contributor on the whole account instead of scoping access.

## Related questions

- [Securely connect Databricks to ADLS Gen2](az-0002-secure-databricks-to-adls.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
