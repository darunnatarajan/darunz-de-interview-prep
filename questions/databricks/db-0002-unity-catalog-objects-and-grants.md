---
id: db-0002
title: Unity Catalog objects, managed vs external tables, and grants
topic: databricks/unity-catalog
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

# Unity Catalog objects, managed vs external tables, and grants

## Question

Explain the Unity Catalog object model on Databricks. What are a metastore, catalog, schema, table and volume? What is the difference between a managed and an external table? How do you give an analyst team read access to one schema only?

## 30-second answer

Unity Catalog is the governance layer for data and AI on Databricks. The metastore is the top container, one per region, and workspaces attach to it. Inside it, catalogs hold schemas, and schemas hold tables, views, volumes, functions and models. So every table has a three-level name: `catalog.schema.table`. A managed table's files live in storage that Unity Catalog controls, and dropping the table deletes the data. An external table points to a path you control, and dropping it only removes the metadata. Access is given with `GRANT`, usually to groups, and a user needs `USE CATALOG` and `USE SCHEMA` on the parents plus `SELECT` on the table.

## Full answer

**The hierarchy**

```text
Metastore (one per cloud region, shared by many workspaces)
└── Catalog            e.g. dev, prod, or one per business unit
    └── Schema         e.g. sales, finance
        ├── Table      tabular data (Delta by default)
        ├── View       saved query
        ├── Volume     non-tabular files: CSV drops, PDFs, images, checkpoints
        ├── Function   SQL or Python UDF
        └── Model      MLflow model
```

Storage access objects sit beside this tree: a **storage credential** (a cloud identity, like an Azure managed identity) and an **external location** (a storage path plus a credential). They decide which cloud paths Unity Catalog may read and write.

Three-level namespace in use:

```sql
SELECT order_id, amount_inr
FROM prod.sales.orders
WHERE order_city = 'Chennai';
```

Before Unity Catalog, each workspace had its own Hive metastore, so permissions and table lists were per workspace. Unity Catalog gives one set of permissions, lineage and audit logs across all workspaces in the region.

**Managed vs external**

| | Managed table | External table |
|---|---|---|
| Where files live | Managed storage location of the metastore, catalog or schema | A path you give with `LOCATION`, under an external location |
| Who manages files | Unity Catalog | You |
| `DROP TABLE` | Removes metadata and the data files (can be undone with `UNDROP` for a short window) | Removes only metadata; files stay |
| Auto maintenance | Can use predictive optimization (auto `OPTIMIZE`, `VACUUM`, stats) | You run maintenance yourself |
| Typical use | Default for new tables | Data shared with other tools, or data you must keep in a fixed path |

Databricks recommends managed tables for most workloads. Volumes follow the same idea: managed volumes and external volumes.

```sql
-- managed table
CREATE TABLE prod.sales.orders (order_id BIGINT, amount_inr DECIMAL(12,2), order_city STRING);

-- external table (needs an external location that covers this path)
CREATE TABLE prod.sales.orders_legacy
LOCATION 'abfss://legacy@stdarunzlake.dfs.core.windows.net/orders';

-- managed volume for raw files
CREATE VOLUME prod.sales.landing;
-- files are then at /Volumes/prod/sales/landing/...
```

**Grants: read-only access to one schema for analysts**

```sql
GRANT USE CATALOG ON CATALOG prod TO `bi-analysts`;
GRANT USE SCHEMA  ON SCHEMA  prod.sales TO `bi-analysts`;
GRANT SELECT      ON SCHEMA  prod.sales TO `bi-analysts`;   -- inherited by all current and future tables in the schema

-- check
SHOW GRANTS `bi-analysts` ON SCHEMA prod.sales;
```

Privileges flow down: a grant on a schema applies to every table in it, including tables created later. Without `USE CATALOG` and `USE SCHEMA`, the `SELECT` grant alone does nothing. Other common privileges are `MODIFY` (insert, update, delete), `CREATE TABLE`, `READ VOLUME`, `WRITE VOLUME`, and `ALL PRIVILEGES`.

Docs: [Database objects in Databricks](https://docs.databricks.com/database-objects/)

## Follow-ups they ask

- **Who owns an object and what can the owner do?** The creator is the owner by default. The owner has all privileges on it and can grant them to others. Change it with `ALTER TABLE ... OWNER TO`, often to a group.
- **How do you hide PII columns like phone number or PAN?** Use a column mask function, and a row filter for row-level rules. Dynamic views also work.
- **Can two workspaces see the same table?** Yes, if both are attached to the same metastore. Workspace-catalog binding can limit a catalog to certain workspaces, for example `prod` only in the prod workspace.
- **How do you migrate Hive metastore tables to Unity Catalog?** Tools like `SYNC` (for external tables) or `CREATE TABLE ... DEEP CLONE` / CTAS (to make managed copies), plus the UCX project for larger migrations.
- **Where do you see who accessed a table?** Audit logs in the `system.access.audit` system table, and lineage in Catalog Explorer.

## Common mistakes

- Granting `SELECT` on a table but forgetting `USE CATALOG` and `USE SCHEMA`.
- Granting to individual users instead of groups, which becomes hard to manage.
- Saying dropping an external table deletes the data. It does not.
- Calling the metastore "per workspace". In Unity Catalog it is per region and shared.
- Using one catalog for dev and prod with no separation.

## Related questions

- [Auto Loader vs COPY INTO on Databricks](db-0001-auto-loader-vs-copy-into.md)
- [Securely connect Databricks to ADLS Gen2](../azure/az-0002-secure-databricks-to-adls.md)
- [Delta time travel and VACUUM](db-0004-delta-time-travel-and-vacuum.md)

---

**Darunz** · Darun N · Chennai
