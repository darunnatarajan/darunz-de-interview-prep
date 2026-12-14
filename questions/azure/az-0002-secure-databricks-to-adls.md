---
id: az-0002
title: Securely connect Databricks to ADLS Gen2
topic: azure/security
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, azure-data-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, scenario, system-design]
platforms: [databricks, adls]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Securely connect Databricks to ADLS Gen2

## Question

How do you give Azure Databricks access to data in ADLS Gen2 securely? A teammate has put the storage account key directly in a notebook. What is wrong with that, and what setup would you use instead?

## 30-second answer

A key in a notebook gives full access to the whole storage account to anyone who can read the notebook or its Git history, and it never rotates. With Unity Catalog, the recommended way is an Access Connector for Azure Databricks with a managed identity. I give that identity a storage role such as Storage Blob Data Contributor, register it in Unity Catalog as a storage credential, and create external locations for the container paths. Then access is controlled with Unity Catalog grants, and no secret exists in code at all. If a service principal is needed, its secret lives in Azure Key Vault and is read through a Key Vault-backed secret scope, never typed into code.

## Full answer

**Why the account key is bad**

- It is full admin access to every container in the account.
- It sits in notebook source, revisions and Git, often for years.
- It bypasses Unity Catalog, so there is no per-user permission or audit trail.
- Rotating it breaks every place it was pasted.

**Recommended setup: Unity Catalog with a managed identity**

1. **Create an Access Connector for Azure Databricks** in the same region as the storage account. It carries a system-assigned (or user-assigned) managed identity. No password to store or rotate.
2. **Assign a role on the storage account** (or on a single container) to that identity: Storage Blob Data Contributor for read and write, or Storage Blob Data Reader for read only.
3. **Create a storage credential** in Unity Catalog that points to the access connector.
4. **Create external locations** for the paths, and grant them to groups.
5. **Create catalogs, schemas, tables and volumes** that use those locations. Users get access through grants, not through storage keys.

```sql
-- storage credential is usually created in Catalog Explorer, CLI or Terraform,
-- pointing to the access connector's resource id

CREATE EXTERNAL LOCATION raw_landing
URL 'abfss://raw@stdarunzlake.dfs.core.windows.net/'
WITH (STORAGE CREDENTIAL adls_lake_mi)
COMMENT 'Raw landing zone for ADF copies';

GRANT READ FILES, WRITE FILES ON EXTERNAL LOCATION raw_landing TO `data-engineers`;
GRANT CREATE EXTERNAL TABLE  ON EXTERNAL LOCATION raw_landing TO `data-engineers`;

-- a managed storage location for a catalog
CREATE CATALOG prod
MANAGED LOCATION 'abfss://lake@stdarunzlake.dfs.core.windows.net/prod';
```

Now a notebook just reads the path or the table. Unity Catalog checks the user's grants and hands out short-lived credentials behind the scenes.

```python
df = spark.read.format("json").load("abfss://raw@stdarunzlake.dfs.core.windows.net/orders/")
# or, better, through a volume or table
df = spark.read.table("prod.sales.bronze_orders")
```

**Why a managed identity over a service principal.** Both can back a storage credential. A managed identity has no client secret to rotate, and it can reach storage accounts behind a firewall using a resource instance rule, which a service principal cannot.

**When you must use a service principal (for example a legacy, non-Unity Catalog cluster or another tool)**

Store the client secret in Azure Key Vault, create a Key Vault-backed secret scope in Databricks, and read it at run time:

```python
sa = "stdarunzlake"
client_id = dbutils.secrets.get(scope="kv-lake", key="sp-client-id")
secret    = dbutils.secrets.get(scope="kv-lake", key="sp-client-secret")
tenant_id = dbutils.secrets.get(scope="kv-lake", key="tenant-id")

base = f"{sa}.dfs.core.windows.net"
spark.conf.set(f"fs.azure.account.auth.type.{base}", "OAuth")
spark.conf.set(f"fs.azure.account.oauth.provider.type.{base}",
               "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider")
spark.conf.set(f"fs.azure.account.oauth2.client.id.{base}", client_id)
spark.conf.set(f"fs.azure.account.oauth2.client.secret.{base}", secret)
spark.conf.set(f"fs.azure.account.oauth2.client.endpoint.{base}",
               f"https://login.microsoftonline.com/{tenant_id}/oauth2/token")
```

Databricks redacts secret values in notebook output. Treat this as a fallback; it gives every user of the cluster the service principal's access.

**Network layer**

- Turn off public network access on the storage account, or restrict it with a firewall.
- Use private endpoints (`dfs` and `blob`) from the Databricks VNet, or VNet injection with service endpoints.
- Add the access connector as a resource instance exception on the storage firewall.
- If serverless compute or serverless SQL warehouses need the data, allow them through the documented network setup.

**Least privilege.** Separate identities, credentials and containers for dev and prod. Scope roles to the container, not the account, where possible. Grant to groups.

Docs: [Use Azure managed identities in Unity Catalog to access storage](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities)

## Follow-ups they ask

- **What about mounts (`dbutils.fs.mount`)?** Mounts are a legacy pattern. Anyone on the workspace can use a mount with the mount's credential, and Unity Catalog does not govern them. Use external locations and volumes instead.
- **What is the difference between a storage credential and an external location?** The storage credential is the identity. The external location is a specific path plus the credential, and it is what you grant on.
- **What does READ FILES allow?** Reading files directly by path under that location. Table and volume access is granted separately on those objects.
- **How do you rotate a service principal secret without downtime?** Add a new secret in Entra ID, update the Key Vault value, let jobs pick it up, then delete the old secret. The secret scope does not change.
- **How does ADF reach the same storage?** With its own managed identity and a storage role, not a key.

## Common mistakes

- Pasting the account key or SAS token in a notebook "just for testing", then committing it.
- Giving the access connector Owner or Contributor. Those are control-plane roles; data access needs the Storage Blob Data roles.
- Creating one external location on the whole account and granting it to everyone.
- Using mounts with a shared service principal in a Unity Catalog workspace.
- Forgetting the storage firewall, so the data is reachable from the public internet with any valid credential.

## Related questions

- [ADLS Gen2 vs Azure Blob Storage and the hierarchical namespace](az-0001-adls-gen2-vs-blob-storage.md)
- [Unity Catalog objects, managed vs external tables, and grants](../databricks/db-0002-unity-catalog-objects-and-grants.md)
- [Design an Azure batch data pipeline end to end](az-0005-design-azure-batch-pipeline-end-to-end.md)

---

**Darunz** · Darun N · Chennai
