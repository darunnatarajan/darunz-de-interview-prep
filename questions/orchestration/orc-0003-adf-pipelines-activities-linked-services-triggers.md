---
id: orc-0003
title: "Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers"
topic: orchestration/azure-data-factory
level: [1-3y, 3-5y]
difficulty: medium
roles: [azure-data-engineer, data-engineer, etl-bi-developer]
rounds: [screening, scenario]
platforms: [azure-data-factory, adls, sql-server]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers

## Question

Explain the main building blocks of Azure Data Factory: pipelines, activities, linked services, datasets and integration runtimes. What are the trigger types, and when would you use a tumbling window trigger instead of a schedule trigger?

## 30-second answer

A pipeline is a group of activities that run together. Activities are the steps: Copy moves data, others run transformations such as a Databricks notebook or a stored procedure, and control activities such as ForEach and If Condition handle the flow. A linked service holds connection details for a data store or compute, a dataset points at the specific data inside it, and the integration runtime is the compute that actually does the work: Azure IR in the cloud, self-hosted IR for private networks, Azure-SSIS IR for SSIS packages. Triggers start pipelines: schedule triggers run on a clock, tumbling window triggers run once per fixed time window and keep state so they can backfill and retry windows, and event triggers fire when a file lands in storage or a custom event arrives.

## Full answer

**Building blocks:**

| Piece | What it is | Example |
|---|---|---|
| Pipeline | A logical group of activities, with parameters and variables | `pl_load_orders_daily` |
| Activity | One step in a pipeline | Copy, Lookup, ForEach, Databricks Notebook |
| Linked service | Connection information, like a connection string, for a store or a compute service | `ls_sqlserver_onprem`, `ls_adls_raw` |
| Dataset | A named reference to data inside a linked service: a table, a folder, a file pattern | `ds_sql_orders`, `ds_adls_orders_parquet` |
| Integration runtime | The compute that runs the activity | Azure IR, self-hosted IR, Azure-SSIS IR |
| Trigger | What starts a pipeline run | Schedule, tumbling window, storage event |

A dataset does not hold data. It only describes where the data is and its format.

**Activity types:**

- *Data movement:* Copy activity, from a source dataset to a sink dataset.
- *Data transformation:* Mapping Data Flow (visual transforms that run on Spark managed by ADF), Databricks Notebook, Stored Procedure, Azure Function and others.
- *Control flow:* Lookup (read a small result, up to 5,000 rows), Get Metadata, ForEach, If Condition, Switch, Until, Wait, Execute Pipeline, Set Variable, Web.

Activities connect with dependency conditions: Succeeded, Failed, Completed, Skipped. Each activity has a policy with timeout, retry count and retry interval.

**Integration runtimes:**

- **Azure IR:** fully managed, for cloud stores reachable from Azure. Also runs Mapping Data Flows.
- **Self-hosted IR:** software you install on a Windows machine inside your network, for sources such as an on-premise SQL Server that the cloud cannot reach directly.
- **Azure-SSIS IR:** a managed cluster to run existing SSIS packages.

**Triggers:**

| | Schedule | Tumbling window | Storage event |
|---|---|---|---|
| Fires | On a wall-clock schedule | Once per fixed-size, non-overlapping, back-to-back window | When a blob is created or deleted in a storage account |
| Pipelines per trigger | Many | One | Many |
| Past start time | Only future runs | Creates runs for past windows (backfill) | Not applicable |
| Window values | No | `@trigger().outputs.windowStartTime` and `windowEndTime` | `@triggerBody().folderPath` and `@triggerBody().fileName` |
| Retry and dependency | No | Retry policy, max concurrency, dependency on other tumbling window triggers | No |

There is also a custom event trigger for events published to an Event Grid topic. Event triggers depend on Azure Event Grid.

**When to pick tumbling window.** When each run must process exactly one time slice and no slice may be skipped: hourly loads of `[start, end)`, or a backfill of the last 90 days. Each window keeps its own state, so you can rerun one failed window. A schedule trigger is fine when the run simply means "go now" and the pipeline works out what to load itself.

**A trimmed example.** A pipeline parameterized by window, with a Copy from SQL Server to ADLS. The tumbling window trigger passes `@trigger().outputs.windowStartTime` and `@trigger().outputs.windowEndTime` into the two parameters:

```json
{
  "name": "pl_copy_orders_window",
  "properties": {
    "parameters": {
      "windowStart": { "type": "string" },
      "windowEnd":   { "type": "string" }
    },
    "activities": [
      {
        "name": "CopyOrders",
        "type": "Copy",
        "policy": { "timeout": "0.02:00:00", "retry": 2, "retryIntervalInSeconds": 120 },
        "inputs":  [ { "referenceName": "ds_sql_orders",          "type": "DatasetReference" } ],
        "outputs": [ { "referenceName": "ds_adls_orders_parquet", "type": "DatasetReference" } ],
        "typeProperties": {
          "source": {
            "type": "SqlServerSource",
            "sqlReaderQuery": {
              "value": "SELECT * FROM dbo.orders WHERE updated_at >= '@{pipeline().parameters.windowStart}' AND updated_at < '@{pipeline().parameters.windowEnd}'",
              "type": "Expression"
            }
          },
          "sink": { "type": "ParquetSink" }
        }
      }
    ]
  }
}
```

Store settings and format settings are left out to keep it short. The linked service behind `ds_sql_orders` would use a self-hosted IR, because the SQL Server is on-premise.

**Metadata-driven pattern.** For fifty tables, do not build fifty pipelines. Keep a control table with source, target and watermark per table. A Lookup reads it, a ForEach loops over the rows, and inside the loop a Copy activity uses parameterized datasets.

## Follow-ups they ask

- **How do you keep passwords out of linked services?** Store secrets in Azure Key Vault and reference them from the linked service, or use managed identity where the store supports it.
- **How do you rerun only the failed part?** In the monitoring view you can rerun a pipeline from the failed activity. With a tumbling window trigger you can rerun one window.
- **How does ForEach run in parallel?** By default it runs iterations in parallel. `batchCount` sets how many at once (up to 50), and `isSequential` makes it run one by one.
- **How is ADF deployed across dev, test and prod?** Connect the dev factory to Git, publish, and promote with ARM templates or a CI/CD pipeline, with parameters for each environment's linked services.
- **Schedule trigger with a past start time: will it backfill?** No. Use a tumbling window trigger for that.

## Common mistakes

- Saying a dataset stores data.
- Trying to reach an on-premise database with the Azure IR instead of a self-hosted IR.
- Using a schedule trigger for windowed loads and losing a window when a run fails.
- Using Lookup to read a large table, which is limited to 5,000 rows.
- Hardcoding connection strings in linked services instead of using Key Vault.

## Related questions

- [Full load vs incremental load, and the watermark approach](../etl-elt-pipelines/etl-0002-full-vs-incremental-load-watermark.md)
- [Dependencies, retries, SLAs and failure alerts in an orchestrator](orc-0002-dependencies-retries-slas-alerts.md)
- [Airflow basics: DAG, task, operator, sensor and scheduler](orc-0001-airflow-dag-task-operator-sensor-scheduler.md)
- [ETL vs ELT and when to choose each](../etl-elt-pipelines/etl-0001-etl-vs-elt.md)

---

**Darunz** · Darun N · Chennai
