---
id: etl-0001
title: ETL vs ELT and when to choose each
topic: etl-elt-pipelines/etl-vs-elt
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer, azure-data-engineer]
rounds: [screening]
platforms: [generic-sql, dbt, snowflake, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# ETL vs ELT and when to choose each

## Question

What is the difference between ETL and ELT? In which situations would you choose one over the other?

## 30-second answer

Both move data from sources into an analytics store. The difference is where the transform happens. In ETL, data is cleaned and shaped on a separate engine before it is loaded, so only finished data lands in the warehouse. In ELT, raw data is loaded first and then transformed inside the warehouse or lakehouse, usually with SQL. I pick ELT by default on cloud platforms because compute scales and keeping the raw copy lets me reprocess. I pick ETL, or a light transform before loading, when sensitive fields must be masked before they land, or when the target cannot do the heavy work.

## Full answer

| | ETL | ELT |
|---|---|---|
| Order | Extract, transform, load | Extract, load, transform |
| Where the transform runs | A separate engine: an ETL tool, a Spark cluster, a Python service | Inside the target: a cloud warehouse or lakehouse |
| What lands in the target | Only cleaned, modelled data | Raw data first, then cleaned layers built on top |
| Reprocessing | Must re-extract from the source | Re-run the transform on the raw copy already loaded |
| Typical tools | SSIS, Informatica, custom Spark jobs | Snowflake, BigQuery, Databricks SQL, with dbt for the T |

**Why ETL came first.** Older on-premise warehouses had costly storage and limited compute. It made sense to shrink and clean data outside, then load only what reports needed.

**Why ELT is common now.** Cloud warehouses and lakehouses separate storage from compute. Storage is cheap and compute scales up for a big transform and back down after. Loading raw data first gives you:

- a full history to replay when business rules change,
- faster onboarding of a new source (load it now, model it later),
- transforms written in SQL that analytics engineers can own, test and version, often with dbt.

**Choose ETL (or transform before load) when:**

- Personal data such as PAN, Aadhaar numbers or phone numbers must be masked or dropped before it reaches a shared platform.
- The logic is not a good fit for SQL, for example parsing binary files, calling an API per record, or running a model.
- The network link is slow or costly, so filtering and compressing before the load saves a lot.
- The target is an operational database that should not run heavy transforms.

**Choose ELT when:**

- The target is a cloud warehouse or lakehouse that can scale compute.
- You want raw data kept for audits and replays.
- Requirements change often and the team works mostly in SQL.

In practice most pipelines are a mix. A medallion design on Databricks is ELT at heart: raw files land in Bronze and are transformed into Silver and Gold inside the lakehouse. But a small step before landing, such as masking a column, is still an ETL-style step. Saying "it is hybrid, and here is where I would put each step" is a strong answer.

## Follow-ups they ask

- **Is a Spark job ETL or ELT?** It depends on where the data lands first. If Spark reads the source and writes only cleaned output, it is ETL. If raw data lands in the lake first and Spark transforms it there, it is ELT.
- **Where does dbt fit?** dbt is only the T in ELT. It runs SQL models inside the warehouse. It does not extract or load data; another tool does that.
- **What is the main risk of ELT?** Raw data, including sensitive fields, sits in the platform, so access control and masking on the raw layer matter. Warehouse compute cost can also grow if transforms are not tuned.
- **What is reverse ETL?** Sending modelled data from the warehouse back into operational tools, such as a CRM or a marketing tool, so business teams use it where they work.

## Common mistakes

- Saying ELT means no transformation. The transform still happens, only later and in a different place.
- Saying ETL is obsolete. Masking before load and non-SQL processing are still valid reasons to transform first.
- Loading raw personal data into a shared raw layer with open access because "it is just the raw zone".

## Related questions

- [Full load vs incremental load, and the watermark approach](etl-0002-full-vs-incremental-load-watermark.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)
- [Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers](../orchestration/orc-0003-adf-pipelines-activities-linked-services-triggers.md)

---

**Darunz** · Darun N · Chennai
