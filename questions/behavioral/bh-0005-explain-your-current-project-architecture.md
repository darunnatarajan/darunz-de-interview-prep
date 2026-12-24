---
id: bh-0005
title: Explain your current project architecture
topic: behavioral/project-architecture
level: [1-3y, 3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, analytics-engineer, big-data-engineer, azure-data-engineer, aws-data-engineer, gcp-data-engineer, lakehouse-platform-engineer, etl-bi-developer]
rounds: [managerial, screening, system-design, behavioral]
platforms: []
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Explain your current project architecture

## Question

"Explain the architecture of your current project. Draw it if you like." This is asked in almost every data engineering interview, often in the first technical round. How do you answer it well?

## 30-second answer

I follow the data from left to right: sources, ingestion, storage layers, transformation, serving and consumers, plus orchestration, monitoring and security around them. For each part I say the tool, the volume and why we chose it. Then I make clear what I personally built or owned, and I mention one real problem I solved with a number. I keep the overview to about two minutes and let the interviewer pick where to go deeper.

## Full answer

**What interviewers look for**

- That you understand the whole flow, not just your one notebook.
- Numbers: data volume, number of sources and tables, run frequency, SLA.
- Reasons: why this tool or design, and what the trade-off was.
- Your part: what you built, owned or improved.
- Depth: when they push on one box, can you go two levels deeper?
- Honesty: if you do not know a part, say so and say who owns it.

**A template you can fill in**

1. **Business context (one line).** "It is a data platform for an e-commerce company, used for sales, inventory and marketing reporting."
2. **Sources.** Which systems, how many, what format. "Orders from a MySQL database, clickstream events from the app, and payment data from a payment gateway API."
3. **Ingestion.** How and how often. "Batch CDC every hour for the database, streaming for clickstream, a daily API pull for payments."
4. **Storage and layers.** "Raw data lands in cloud storage in bronze as Delta tables, cleaned and conformed in silver, and business tables in gold."
5. **Transformation.** Tools and key logic. "PySpark and SQL on Databricks, dedupe, SCD Type 2 for customers, incremental MERGE for facts."
6. **Serving.** "Gold tables exposed through a SQL warehouse to Power BI, and a few tables shared with the data science team."
7. **Orchestration and monitoring.** "Workflows or Airflow, retries, SLA alerts to Teams, data quality checks before publish."
8. **Security and governance.** "Unity Catalog for access, service principals, secrets in a key vault."
9. **Scale.** "About 80 GB a day, 250 tables, gold ready by 7 AM IST."
10. **Your part and one win.** "I owned the orders and payments pipelines. I moved them from full loads to incremental MERGE, which cut run time from 90 to 15 minutes."

**Sample answer (fictional, about 3 years of experience)**

> I work on the data platform of an online fashion retailer. It serves sales, inventory and marketing dashboards for about 200 business users.
>
> We have three main sources: the orders database in MySQL, clickstream events from the website and app, and a daily file from the payment gateway. Orders come in through hourly CDC with Azure Data Factory, clickstream comes through Event Hubs into a streaming job, and payment files land in ADLS and are picked up by Auto Loader.
>
> Everything lands in bronze as Delta tables. In silver we deduplicate, fix types, and keep a customer dimension as SCD Type 2. Gold has a star schema: an order line fact, daily sales aggregates, and dimensions for product, customer, store and date. Transformations are PySpark and SQL on Databricks, orchestrated with Databricks Workflows. Power BI reads gold through a SQL warehouse.
>
> Volume is around 60 GB a day across about 180 tables, and the gold layer has to be ready by 7 AM IST.
>
> I own the orders and returns pipelines from bronze to gold. My main contribution was replacing a nightly full reload of the order line fact with an incremental MERGE on order line id. Run time dropped from about 70 minutes to 12, and it let us refresh sales every hour during big sale days. I also added data quality checks for duplicates and orphan keys that run before publish.
>
> Happy to go deeper into any part, for example the SCD Type 2 logic or how we handle late-arriving returns.

**Draw it like this**

```
Sources            Ingestion            Lakehouse (Delta)                  Serving
---------          -----------          ------------------------------     -----------
MySQL orders  -->  ADF hourly CDC  -->  Bronze --> Silver --> Gold   -->  SQL warehouse --> Power BI
App events    -->  Event Hubs      -->    |          |         |
Payment files -->  Auto Loader     -->    +-- data quality checks -+       Data science
                                   Orchestration: Workflows | Alerts: Teams | Access: Unity Catalog
```

A clear left-to-right sketch on a whiteboard or a shared screen is worth more than any slide.

**Questions you should be ready for**

- Why Delta and not plain Parquet?
- How do you handle late-arriving data and reruns?
- How is the incremental load designed? What is the watermark or key?
- What happens when a job fails at 3 AM?
- How much does the platform cost per month, roughly, and what did you do to reduce it?
- How do you control who sees which data?
- What would you change if you redesigned it today?

**If you are a fresher**

Explain your best project the same way, with the same template. Be clear it is a personal or college project, and keep the numbers honest ("about 5 million rows from a public dataset").

**If your project is under NDA**

Describe the architecture in general terms, without client names, internal system names or exact business numbers. Say: "I'll keep client details out, but the architecture was like this." Interviewers respect that.

## Follow-ups they ask

- **"What was the hardest problem in this project?"** Pick a technical one with a measurable fix, told with STAR.
- **"What would you redesign?"** Show judgment: for example, move from a fixed hourly schedule to event-driven loads, or add a data contract with the source team.
- **"What exactly was your role versus the team's?"** Be precise. Inflating your part gets exposed when they go deeper.
- **"How do you deploy changes?"** Git, pull requests, a CI pipeline, and Databricks Asset Bundles or similar to deploy to dev, test and prod.
- **"How do you test your pipelines?"** Unit tests for transformation functions, data quality checks on outputs, and a run on sample data in a test environment.

## Common mistakes

- Listing tools with no flow: "We use ADF, Databricks, Power BI and Kafka."
- No numbers at all.
- Describing the whole platform as if you built all of it.
- Going into deep detail on one box for five minutes before giving the overview.
- Sharing client names or confidential business numbers.

## Related questions

- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)
- [Migrate an on-prem SQL Server warehouse to a cloud lakehouse with no report downtime](../scenarios/sc-0009-migrate-sql-server-warehouse-to-lakehouse.md)
- [Tell me about yourself, for a data engineer](bh-0001-tell-me-about-yourself-data-engineer.md)

---

**Darunz** · Darun N · Chennai
