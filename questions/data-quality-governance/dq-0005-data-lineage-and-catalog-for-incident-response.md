---
id: dq-0005
title: Data lineage and a data catalog, why they matter and how they help in an incident
topic: data-quality-governance/lineage-and-catalog
level: [3-5y, 5-8y, 8y-plus]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, scenario, system-design]
platforms: [databricks, dbt]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Data lineage and a data catalog, why they matter and how they help in an incident

## Question

What is data lineage, and what is a data catalog? Your sales dashboard shows numbers that are clearly wrong this morning. Walk me through how lineage and the catalog help you find the cause and tell the right people.

## 30-second answer

Lineage is the map of how data flows: which tables and jobs feed which tables, down to dashboards and models, and at column level, which columns a column is built from. A catalog is the searchable inventory of datasets with owners, descriptions, tags like PII, and freshness. In an incident, I walk the lineage upstream from the dashboard to find the first table that looks wrong, which gives me the root cause. Then I walk downstream from that table to find everything else it affects, the blast radius. The catalog tells me who owns each broken table and who uses the affected ones, so I can tell them before they find out from a wrong report.

## Full answer

**Lineage.**

- **Table level:** `silver.payments` feeds `gold.daily_city_sales`, which feeds the sales dashboard.
- **Column level:** `gold.daily_city_sales.total_inr` is `SUM(silver.payments.amount_inr)`. This matters when a single column goes wrong.
- **Where it comes from:** the best lineage is captured automatically from the queries and jobs that actually ran, not drawn by hand. Unity Catalog records lineage for workloads that run on Databricks. dbt builds a lineage graph from `ref()` and `source()`. OpenLineage is an open standard that many orchestrators and engines can emit events in. Hand-drawn diagrams go stale.

**Catalog.** For each dataset: what it is, its owner and on-call contact, its grain, column descriptions, tags (PII, certified, deprecated), who can access it, when it was last updated, and its quality checks. It is how a new analyst finds the right table instead of building a fifth copy of it.

**Why they matter outside incidents.**

- **Change impact:** before dropping a column, see who reads it.
- **Compliance:** find every table that holds a person's phone number when they ask to be deleted.
- **Trust:** a "certified" tag and a visible owner stop people from using random tables.
- **Cost:** find tables nobody reads and stop building them.

**An incident, walked through.** A small lineage graph and two walks over it, in plain Python run with `python3`:

```python
from collections import deque

lineage = {
    "src.pos_orders":        ["bronze.orders"],
    "src.upi_payments":      ["bronze.payments"],
    "bronze.orders":         ["silver.orders"],
    "bronze.payments":       ["silver.payments"],
    "silver.orders":         ["gold.daily_city_sales", "gold.customer_ltv"],
    "silver.payments":       ["gold.daily_city_sales"],
    "gold.daily_city_sales": ["dashboard.sales_overview"],
    "gold.customer_ltv":     ["ml.churn_features"],
}

def downstream(node):
    seen, queue = [], deque([node])
    while queue:
        for child in lineage.get(queue.popleft(), []):
            if child not in seen:
                seen.append(child)
                queue.append(child)
    return seen

def upstream(node):
    parents = {c: [p for p, kids in lineage.items() if c in kids]
               for kids in lineage.values() for c in kids}
    seen, queue = [], deque([node])
    while queue:
        for p in parents.get(queue.popleft(), []):
            if p not in seen:
                seen.append(p)
                queue.append(p)
    return seen

print("Dashboard looks wrong, check:", upstream("dashboard.sales_overview"))
print("If silver.payments is bad, impact:", downstream("silver.payments"))
```

Output:

```text
Dashboard looks wrong, check: ['gold.daily_city_sales', 'silver.orders', 'silver.payments', 'bronze.orders', 'bronze.payments', 'src.pos_orders', 'src.upi_payments']
If silver.payments is bad, impact: ['gold.daily_city_sales', 'dashboard.sales_overview']
```

How I use this in the incident:

1. **Upstream, nearest first.** Check `gold.daily_city_sales`, then both silver parents. Use the catalog's freshness and check results to spot which one changed. Say `silver.payments` loaded only half the usual rows.
2. **Find the first bad table.** If `bronze.payments` is also half, the problem is at ingestion or the source. If bronze is fine, it is the silver job.
3. **Downstream for blast radius.** From `silver.payments`, the impact is the daily sales table and the dashboard. `gold.customer_ltv` and the churn features are not affected, so the data science team does not need to stop.
4. **Tell people.** The catalog gives the owners of the bad tables and the users of affected ones. Mark the dashboard as "data issue, being fixed" if your tool allows.
5. **Fix and backfill** only the affected tables and dates, in lineage order.
6. **Prevent it.** Add the missing check, like a volume check on `silver.payments`.

## Follow-ups they ask

- **Why do you need column-level lineage?** When one column is wrong, table-level lineage shows every downstream table, most of which do not use that column. Column level narrows the search and the impact.
- **What breaks automatic lineage?** Work done outside the tracked engine: a Python script that copies files, a stored procedure in another system, an export to Excel. Those gaps need manual entries or the tools need to emit lineage events.
- **Who keeps the catalog up to date?** Owners write the descriptions. Automation fills the technical parts: schema, lineage, freshness, usage. Make an owner and description required before a table is marked certified.
- **How do you know who uses a table?** Query history and access logs, which many catalogs show as usage. Lineage shows tables and dashboards built from it.
- **Lineage vs data provenance?** Lineage is the flow between datasets. Provenance is the origin and history of specific records or values. They overlap and some people use the words loosely.

## Common mistakes

- Treating lineage as a diagram in a slide deck. It must be generated from real runs or it is wrong within a month.
- Searching for the cause from the source forward. Start from the broken output and walk back.
- Fixing the root table but not backfilling the downstream tables built from the bad data.
- A catalog full of tables with no owner, so in an incident nobody knows whom to call.

## Related questions

- [Data contracts between producers and consumers, and handling schema changes](dq-0003-data-contracts-and-schema-changes.md)
- [Handling PII with masking, tokenization, column and row security, retention and deletion](dq-0004-pii-masking-tokenization-security-deletion.md)
- [Unity Catalog objects, managed vs external tables, and grants](../databricks/db-0002-unity-catalog-objects-and-grants.md)
- [Monitoring and alerting for data pipelines](../devops-dataops/ops-0004-monitoring-alerting-freshness-volume-slas.md)
- [Backfill a year of history without breaking the daily job](../etl-elt-pipelines/etl-0006-backfill-a-year-without-breaking-daily-job.md)

---

**Darunz** · Darun N · Chennai
