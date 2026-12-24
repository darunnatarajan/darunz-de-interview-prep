---
id: sd-0001
title: How do you approach a data engineering system design round?
topic: system-design/approach
level: [3-5y, 5-8y, 8y-plus]
difficulty: medium
roles: [data-engineer, lakehouse-platform-engineer, big-data-engineer]
rounds: [system-design, managerial]
platforms: []
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# How do you approach a data engineering system design round?

## Question

In the system design round the interviewer says: "Design a data platform for X." Before you get into any specific design, how do you structure the next 45 minutes? What do you ask, what do you calculate, and what do you make sure to cover?

## 30-second answer

I follow a fixed order. First I clarify the goal, the users and the questions the data must answer. Then I pin down requirements: sources, volume, freshness, history, accuracy and compliance. I do quick back-of-envelope sizing for events per second, data per day and storage per year, because that decides batch or streaming and which tools make sense. Then I draw the design from left to right: sources, ingestion, storage layers, processing, serving, plus orchestration, quality and security. Finally I discuss trade-offs, and how the system handles failures, late data, reprocessing, cost and monitoring. I keep checking with the interviewer so I solve their problem, not mine.

## Full answer

### The flow

```mermaid
flowchart LR
    A[Step 1<br/>Clarify<br/>goal, users,<br/>key questions] --> B[Step 2<br/>Requirements<br/>functional and<br/>non-functional]
    B --> C[Step 3<br/>Size it<br/>events per second,<br/>GB per day, TB per year]
    C --> D[Step 4<br/>High-level design<br/>sources to serving]
    D --> E[Step 5<br/>Deep dive<br/>one or two parts]
    E --> F[Step 6<br/>Trade-offs and<br/>failure handling]
    F --> G[Step 7<br/>Operate it<br/>monitoring, cost,<br/>security, evolution]
```

### A rough time plan for 45 minutes

| Minutes | Step | Output on the whiteboard |
|---|---|---|
| 0 to 5 | Clarify | Two or three key questions the business wants answered |
| 5 to 10 | Requirements and sizing | A short list of numbers: volume, freshness, retention |
| 10 to 25 | High-level design | A left-to-right diagram with named layers |
| 25 to 35 | Deep dive | Data model, partitioning, one tricky part such as dedupe or late data |
| 35 to 45 | Trade-offs, failures, questions | What breaks, how you recover, what you would do next |

### Step 1. Clarify

Ask about the business, not the tools:

- Who uses the data? Analysts with dashboards, data scientists training models, an app that needs an API, finance that needs exact numbers?
- What are the top three questions they want answered?
- What does "done" look like? A dashboard by 7 AM, an alert within seconds, a model retrained weekly?

### Step 2. Requirements

| Type | Questions |
|---|---|
| Sources | Databases, files, APIs, app events, IoT? Who owns them? Can we use CDC? |
| Volume | Rows or events per day, size per event, growth per year, peak vs average |
| Freshness | Daily, hourly, minutes, seconds? For which use case? |
| History | How many years? Do we need to see how a record looked last month (SCD)? |
| Accuracy | Is approximate fine, or must it match finance to the rupee? Duplicates allowed? |
| Compliance | PII, data residency in India, retention and deletion rules, who can see what |
| Constraints | Existing cloud, team skills, budget |

### Step 3. Back-of-envelope sizing

Handy numbers:

- One day is 86,400 seconds, close to 100,000 for quick mental math.
- 1 million events a day is about 12 per second on average.
- Peak is usually 3 to 10 times the average, more on sale days or festivals.
- Columnar formats like Parquet with compression often shrink raw JSON several times. Use a factor like 5 to 10 for estimates, and say it is an assumption.

Worked example: an app with 10 million orders a day, 2 KB per order event.

| Quantity | Math | Result |
|---|---|---|
| Average rate | 10,000,000 / 86,400 | about 116 events per second |
| Peak rate (3x) | 116 x 3 | about 350 events per second |
| Raw data per day | 10,000,000 x 2 KB | 20 GB per day |
| Compressed per day (assume 8x) | 20 GB / 8 | 2.5 GB per day |
| Per year | 2.5 GB x 365 | about 0.9 TB per year |

These numbers tell you that a single well-sized cluster or warehouse can handle it, and that you do not need exotic tools. Saying this out loud shows judgement.

### Step 4. High-level design

Draw from left to right and name each layer:

1. **Sources.**
2. **Ingestion.** Batch copies, CDC, or an event stream such as Kafka, Kinesis or Event Hubs.
3. **Storage.** A landing or Bronze layer with raw history, a cleaned Silver layer, and a business-ready Gold layer in a lakehouse table format, or a warehouse.
4. **Processing.** Spark, SQL or a streaming engine, with the schedule or trigger.
5. **Serving.** BI tool, SQL warehouse, feature store, API, reverse ETL.
6. **Cross-cutting.** Orchestration, data quality checks, catalog and access control, monitoring, CI/CD.

### Step 5. Deep dive

The interviewer will pick something, or you offer one: the data model and grain, partitioning and clustering, how CDC is merged, how streaming state works, or how you make loads idempotent.

### Step 6. Trade-offs and failure handling

Every design question has a "what if" part. Cover these even if not asked:

- **Failures.** What happens if a job fails at 3 AM? Retries, alerts, safe reruns.
- **Duplicates.** At-least-once delivery is normal. Where do you dedupe?
- **Late data.** Events from phones that were offline. How late can they be, and which outputs get corrected?
- **Reprocessing.** A bug in yesterday's logic. Can you replay from Bronze for a date range without breaking today's run?
- **Schema changes.** A source adds or renames a column.
- **Cost.** Which part costs most, and how do you control it?

State trade-offs as choices: "I chose micro-batches every minute instead of record-by-record streaming because the dashboard only needs one-minute freshness and it is simpler to operate."

### Step 7. Operate and evolve

Mention monitoring (freshness, row counts, failed runs, SLA misses), data quality rules, lineage, access control, and how the design grows if volume goes up ten times.

## Follow-ups they ask

- **Why did you pick streaming here?** Only because a requirement needed it, for example alerts within seconds. If the users look at a dashboard once a day, batch is cheaper and simpler.
- **What happens if volume grows 10 times?** Walk through the bottleneck in order: ingestion partitions, compute size, file sizes and compaction, serving concurrency. A good design scales by adding partitions and nodes, not by rewriting.
- **Which tool would you use?** Name one per layer, say why, and name an alternative. Interviewers care more about the reason than the brand.
- **What would you build first?** A thin slice end to end for the most important question, then widen it. This shows you can deliver, not just draw.
- **How do you know the numbers are right?** Reconciliation with the source, data quality checks per layer, and a published freshness and quality status for users.

## Common mistakes

- Drawing boxes in the first minute before knowing users, volume or freshness.
- Choosing streaming because it sounds senior, when the requirement is a daily report.
- Doing sizing in your head and not writing the numbers down, so the interviewer cannot follow.
- Forgetting failure handling, late data and reprocessing, which is where most real pipelines break.
- Listing ten tools without saying why each is needed.
- Not checking in with the interviewer, and spending 20 minutes on a part they did not care about.

## Related questions

- [Design a clickstream analytics platform for an e-commerce site](sd-0002-design-clickstream-analytics-platform.md)
- [Design a near real-time fraud alert pipeline for UPI-style payments](sd-0003-design-upi-payments-fraud-alert-pipeline.md)
- [Design a daily sales reporting warehouse for a retail chain with 500 stores](sd-0004-design-daily-sales-warehouse-retail-chain.md)
- [Design a data platform for a food delivery app that serves analysts and ML](sd-0005-design-food-delivery-data-platform-analytics-and-ml.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)

---

**Darunz** · Darun N · Chennai
