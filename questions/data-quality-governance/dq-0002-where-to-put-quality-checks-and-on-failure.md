---
id: dq-0002
title: Where to put data quality checks in a pipeline, and what to do when they fail
topic: data-quality-governance/quality-checks-in-pipelines
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, scenario]
platforms: [generic-sql, databricks, delta-lake, dbt]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Where to put data quality checks in a pipeline, and what to do when they fail

## Question

You own a pipeline that loads UPI payment data from source to bronze, silver and gold. Where do you put data quality checks? When a check fails, how do you decide whether to fail the run, quarantine the rows or just warn?

## 30-second answer

I check at each boundary, and each layer checks different things. At ingestion I check the file or batch: schema, row count, that it arrived. Between bronze and silver I check rows: nulls, formats, ranges, duplicates. Before gold is published I check the result: reconcile totals with the source and compare volume with recent days. On failure, I pick by impact. If the whole batch is wrong or a key rule breaks, I fail and do not publish. If only some rows are bad, I quarantine them with a reason and load the rest, but I fail if the bad share crosses a threshold. If it is a soft rule, I warn and keep going.

## Full answer

**Where the checks go.**

| Stage | What to check | Why here |
|---|---|---|
| Source or landing | File arrived, not empty, expected columns, row count matches the control file or source count | Cheapest place to catch a missing or truncated extract |
| Bronze to silver | NULLs in required columns, formats, ranges, allowed values, duplicate keys, orphan keys | Row-level rules belong where rows get cleaned |
| Silver to gold | Totals reconcile with the source, volume within a normal band, no duplicate grain | Business numbers must be right before anyone sees them |
| After publish | Freshness, and the same metrics over time | Catches slow drift and late loads |

Keep bronze close to raw. If you drop rows on the way into bronze, you cannot replay them later.

**The three actions on failure.**

| Action | When to use it | Example |
|---|---|---|
| Fail (stop, do not publish) | The batch is untrustworthy, or a rule that protects the business breaks | Primary key duplicated in a fact table. Total does not match billing. Schema changed. |
| Quarantine (drop bad rows into a side table, load the rest) | A few rows are bad and the rest are fine on their own | A handful of payments with a blank UPI ID |
| Warn (load everything, alert) | Soft rule, or a check you are still tuning | Optional city is missing more often than usual |

Two extra rules make this work in practice:

- **A threshold on quarantine.** If 2 bad rows out of a lakh is normal, 60% bad is not. Above the threshold, fail the run. Usually it means the source changed.
- **Every quarantined row gets a reason and a run date,** so someone can fix and replay it.

**A worked example of quarantine with a threshold.** Tested with Python's built-in `sqlite3`. Bronze holds five payments for 23 December.

```sql
-- one CASE gives the first rule each row breaks, or NULL if it passes
-- reason :=
--   CASE
--     WHEN amount_inr IS NULL THEN 'amount_inr is null'
--     WHEN amount_inr <= 0   THEN 'amount_inr not positive'
--     WHEN upi_id IS NULL OR upi_id NOT LIKE '%_@_%' THEN 'bad upi_id'
--   END

-- in one transaction:
INSERT INTO quarantine_payments
SELECT *, <reason>, :run_date
FROM bronze_payments
WHERE txn_date = :run_date AND <reason> IS NOT NULL;

INSERT INTO silver_payments
SELECT *
FROM bronze_payments
WHERE txn_date = :run_date AND <reason> IS NULL;
```

The Python driver then counts both sides and compares the bad share with a 5% threshold. Output:

```text
silver rows: 2 | quarantined: 3
('T2', 'amount_inr is null')
('T4', 'bad upi_id')
('T5', 'amount_inr not positive')
bad row rate: 60%
decision: FAIL the run
```

With 3 bad rows out of 5 the job stops and gold is not refreshed. In a real run you would also stop silver from being visible, by doing the check in a staging table first. That is the **write, audit, publish** pattern: write to a staging table or branch, run the checks, and only then swap or merge into the table people read.

**How tools map to the three actions.**

- **Lakeflow declarative pipelines on Databricks:** `expect` keeps the row and records the violation (warn), `expect_or_drop` drops it (quarantine without a side table, unless you build one), `expect_or_fail` stops the update (fail).
- **dbt:** each test has a `severity` of `error` or `warn`, and `store_failures` saves the failing rows to a table so you can inspect them.
- **Great Expectations and similar tools:** run a suite of checks and return pass or fail, and your orchestrator decides the action.

## Follow-ups they ask

- **Who decides fail vs warn?** The data owner and the consumers, written down per check. The engineer should not guess the business impact.
- **What happens to quarantined rows later?** An owner fixes them at the source or in a correction table, and the pipeline replays them. Track the quarantine table's size like any other metric.
- **Do checks slow the pipeline?** Some do. Push simple checks into the same pass as the transform, and run heavy ones like full reconciliation once per batch, not per row.
- **Why not just fix bad values in the pipeline?** Small, safe fixes are fine, like trimming spaces. Guessing a missing amount hides a source problem and makes numbers untrustworthy.
- **How do you stop a bad batch reaching the dashboard?** Check before publishing. Write to staging, audit, then swap. Never load into the reporting table and check afterwards.

## Common mistakes

- Checking only at the end, so a bad file has already polluted silver and gold.
- Quarantining with no threshold, so a broken source silently drops most of a day's data.
- Dropping bad rows without keeping them, so nothing can be fixed or replayed.
- Making every check fail the run, which leads to people disabling checks to get the job green.

## Related questions

- [The dimensions of data quality, with a check for each](dq-0001-dimensions-of-data-quality.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)
- [Handling corrupt or bad records when reading files in Spark](../spark-pyspark/sp-0011-handling-corrupt-records.md)
- [Lakeflow declarative pipelines with expectations](../databricks/db-0006-lakeflow-declarative-pipelines-expectations.md)
- [Data contracts between producers and consumers](dq-0003-data-contracts-and-schema-changes.md)

---

**Darunz** · Darun N · Chennai
