---
id: sc-0009
title: Migrate an on-prem SQL Server warehouse to a cloud lakehouse with no report downtime
topic: scenarios/warehouse-migration
level: [5-8y, 8y-plus]
difficulty: hard
roles: [data-engineer, lakehouse-platform-engineer, azure-data-engineer, etl-bi-developer]
rounds: [system-design, scenario, managerial]
platforms: [sql-server, databricks, delta-lake, azure-data-factory, adls, power-bi]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Migrate an on-prem SQL Server warehouse to a cloud lakehouse with no report downtime

## Question

A retail company runs its warehouse on an on-prem SQL Server: about 400 tables, 300 stored procedures, SSIS packages for loads, and 60 Power BI reports. You are asked to move it to a cloud lakehouse (say Azure Data Lake Storage plus Databricks). Reports must keep working the whole time. How do you plan and run this migration?

## 30-second answer

I would not do a big-bang switch. I first inventory everything and group it by business area, then build the lakehouse alongside the old warehouse and keep both running in parallel. Data is copied with an initial load plus change data capture, so the lakehouse stays in sync. For each business area I rebuild the logic, reconcile counts and totals against SQL Server every day for a few weeks, then move its reports one group at a time behind a stable view or semantic layer, with a tested rollback. SQL Server is switched off only when the last report has moved and been stable for an agreed period.

## Full answer

This is a scenario that tests planning and risk handling more than any one tool. Answer it in phases.

**First 5 minutes (the first week, really)**

1. Ask the scope questions: data size, daily change volume, SLAs of each report, who owns each report, any hard deadline such as a data centre exit or licence renewal.
2. Agree what "no downtime" means: reports always open and show data that is at most as old as today. Freshness may not get worse.
3. Name owners: one engineering lead, one business owner per area, and a sign-off person for each cutover.

**Phase 1: Assess and inventory**

- List every table, view, stored procedure, SSIS package, SQL Agent job and report. Pull usage from query history, so you know which tables are really used. Often 20 to 30% are dead and need not move.
- Map dependencies: report to dataset to view to table to load job to source.
- Group into waves by business area (for example sales first, then inventory, then finance), starting with a medium-risk area, not the most critical one.

**Phase 2: Build the landing and sync**

- Set up the lakehouse: storage, workspaces, Unity Catalog, networking (private endpoints, a self-hosted integration runtime to reach on-prem), and CI/CD.
- Do a one-time historical load of each table into bronze.
- Keep it in sync with change data capture from SQL Server. Enable it in T-SQL:

  ```sql
  -- SQL Server (T-SQL), not runnable in SQLite
  EXEC sys.sp_cdc_enable_db;

  EXEC sys.sp_cdc_enable_table
       @source_schema = N'dbo',
       @source_name   = N'FactSales',
       @role_name     = NULL;
  ```

  Then read the change tables with Azure Data Factory, Lakeflow Connect, or a CDC tool, and apply them to Delta with MERGE. For small tables, a nightly full copy is simpler.
- Better still, for each source system, load from the original source into the lakehouse directly, so the lakehouse does not depend on SQL Server long term. Use CDC from SQL Server only where the source is hard to reach.

**Phase 3: Rebuild the logic**

- Convert stored procedures and SSIS logic into SQL or PySpark notebooks, or dbt models, in silver and gold. Do not copy them line by line; fix known issues as you go, but keep the output the same, or document every intended difference.
- Keep the gold table names and columns close to the old warehouse, so reports need few changes.

**Phase 4: Parallel run and reconcile**

Run both systems for each wave for at least two to four weeks, covering a month end. Compare counts and sums every day. Tested in SQLite (`SUBSTR` for the month; use `DATE_TRUNC` or `FORMAT` in other engines):

```sql
WITH both_sides AS (
    SELECT 'legacy' AS src, SUBSTR(order_date, 1, 7) AS month, COUNT(*) AS cnt, SUM(amount) AS amt
    FROM legacy_fact_sales
    GROUP BY SUBSTR(order_date, 1, 7)
    UNION ALL
    SELECT 'lake', SUBSTR(order_date, 1, 7), COUNT(*), SUM(amount)
    FROM lake_fact_sales
    GROUP BY SUBSTR(order_date, 1, 7)
)
SELECT month,
       SUM(CASE WHEN src = 'legacy' THEN cnt END) AS legacy_rows,
       SUM(CASE WHEN src = 'lake'   THEN cnt END) AS lake_rows,
       SUM(CASE WHEN src = 'legacy' THEN amt END) AS legacy_amount,
       SUM(CASE WHEN src = 'lake'   THEN amt END) AS lake_amount
FROM both_sides
GROUP BY month
HAVING COALESCE(legacy_rows, 0) <> COALESCE(lake_rows, 0)
    OR COALESCE(legacy_amount, 0) <> COALESCE(lake_amount, 0)
ORDER BY month;
```

| month | legacy_rows | lake_rows | legacy_amount | lake_amount |
|---|---|---|---|---|
| 2026-11 | 2 | 1 | 2000 | 1500 |

Only months that differ come back, so an empty result is a pass. Drill into the bad month by day and by key. Publish the results to a small reconciliation dashboard that the business owner can see.

**Phase 5: Cut over reports, one wave at a time**

- Point Power BI datasets at the new gold tables. If reports read from SQL Server views, a neat trick is to keep the view names stable and switch what is behind them, or switch the dataset's connection, so report pages do not change.
- Move a few reports first, ask their users to check them for a week, then move the rest of the wave.
- Keep the old load running for that wave until sign-off. Rollback is then just pointing the dataset back.
- Freeze changes to the old warehouse logic during a wave, or every change has to be made twice.

**Phase 6: Decommission**

- When all waves are moved and stable for an agreed period (for example one full month end and quarter end), stop the old loads, take a final backup, keep it read only for audit for a while, then switch it off.

**Talk to stakeholders**

- A one-page plan with waves, dates and what each team must do (mostly: test your reports in the parallel window).
- A weekly status: tables synced, reconciliation pass rate, reports moved, risks.
- Clear go or no-go meetings before each cutover, with the business owner signing off.

**Prevent problems (risks and how to handle them)**

| Risk | Mitigation |
|---|---|
| Numbers differ after cutover | Parallel run with daily reconciliation, sign-off per wave |
| Hidden logic in old procedures or report queries | Inventory from code and query history, test with real month-end data |
| CDC falls behind | Monitor lag, alert above a threshold, plan a re-sync process |
| Freshness gets worse | Measure load end times in both systems during parallel run |
| Users lose trust | Early communication, a visible reconciliation dashboard, quick rollback |
| Cost surprise in cloud | Tags, budgets and job clusters from day one |
| Security gaps | Map SQL Server roles to catalog grants and row filters before the first cutover |

## Follow-ups they ask

- **How long would 400 tables take?** It depends on logic more than on size. A rough shape is a few weeks for setup and the first wave, then a few weeks per wave. Give ranges and the assumptions behind them.
- **Lift and shift or redesign?** Lift and shift the structure first to reduce risk, then improve the model in later steps. A full redesign during migration mixes two risks.
- **How do you convert T-SQL stored procedures?** Manually for complex ones, with help from code conversion tools for the routine ones, and always validated by reconciliation, not by reading the code.
- **What about SSIS?** Rebuild the orchestration in Databricks Workflows or ADF. ADF can also run SSIS packages through an Azure-SSIS integration runtime as a temporary bridge.
- **What do you compare besides counts and sums?** Distinct counts of keys, min and max dates, NULL counts per column, and for key tables a hash of each row compared on a sample.

## Common mistakes

- A big-bang weekend cutover with no parallel run.
- Moving every table, including the ones nobody has queried in a year.
- Comparing only row counts, which hides wrong amounts.
- Turning off SQL Server before a month end has been reconciled.
- Forgetting security: row-level rules and roles must move too.

## Related questions

- [Change data capture: log-based vs query-based vs triggers](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)
- [Design an Azure batch data pipeline end to end](../azure/az-0005-design-azure-batch-pipeline-end-to-end.md)
- [Data warehouse vs data lake vs lakehouse](../warehousing-lakehouse/wl-0001-warehouse-vs-lake-vs-lakehouse.md)
- [Unity Catalog objects, managed vs external tables, and grants](../databricks/db-0002-unity-catalog-objects-and-grants.md)
- [The revenue on the dashboard does not match finance](sc-0008-dashboard-revenue-does-not-match-finance.md)
- [Explain your current project architecture](../behavioral/bh-0005-explain-your-current-project-architecture.md)

---

**Darunz** · Darun N · Chennai
