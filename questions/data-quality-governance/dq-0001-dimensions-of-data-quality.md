---
id: dq-0001
title: The dimensions of data quality, with a check for each
topic: data-quality-governance/quality-dimensions
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer, dataops-engineer]
rounds: [screening, sql-live]
platforms: [generic-sql, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# The dimensions of data quality, with a check for each

## Question

What are the main dimensions of data quality? For each one, tell me how you would check it on a real table.

## 30-second answer

I use six dimensions. Completeness: required values are present. Uniqueness: no duplicate keys. Validity: values follow the rules, like a 6-digit pincode or a positive amount. Consistency: the same fact agrees across tables, like every order pointing to a real customer. Accuracy: the data matches the real world or the source system, which I check by reconciling totals. Timeliness: the data arrives when the business needs it. Each one turns into a small SQL query that returns a count, and the pipeline acts on that count.

## Full answer

| Dimension | Question it answers | Typical check |
|---|---|---|
| Completeness | Is anything missing? | Count NULLs in required columns. Compare row counts with the source. |
| Uniqueness | Is anything counted twice? | Count keys that appear more than once. |
| Validity | Does each value follow the rules? | Format, range and allowed-values checks. |
| Consistency | Do related tables agree? | Orphan foreign keys. The same total in two tables. |
| Accuracy | Is it true? | Reconcile with the source system or a trusted report. |
| Timeliness | Is it fresh enough? | Time between the newest event and the load, against the agreed limit. |

Some teams also name **integrity** (relationships hold) and **conformity** (standard formats). These overlap with consistency and validity, so I do not argue about the names in an interview. I show the check.

**A worked example.** An `orders` table loaded at 2 AM with a few planted problems, plus a `customers` table and the total the billing system reports for the day. Tested with Python's built-in `sqlite3`:

| order_id | customer_id | city | pincode | amount_inr | order_ts |
|---|---|---|---|---|---|
| O1 | C1 | Chennai | 600097 | 450 | 2026-12-23 10:05 |
| O2 | C2 | Chennai | 60009 | 300 | 2026-12-23 11:10 |
| O3 | NULL | Bengaluru | 560001 | 700 | 2026-12-23 12:00 |
| O3 | C3 | Bengaluru | 560001 | 700 | 2026-12-23 12:00 |
| O4 | C4 | Madurai | 625001 | -50 | 2026-12-23 13:30 |
| O5 | C9 | Chennai | 600042 | 999 | 2026-12-23 14:00 |

Customers C1 to C4 exist. The billing system says the day's total is 2399 INR. All rows were loaded at `2026-12-24 02:00`.

```sql
-- completeness
SELECT COUNT(*) FROM orders WHERE customer_id IS NULL;

-- uniqueness
SELECT COUNT(*) FROM (
  SELECT order_id FROM orders GROUP BY order_id HAVING COUNT(*) > 1
);

-- validity
SELECT COUNT(*) FROM orders WHERE length(pincode) <> 6 OR amount_inr < 0;

-- consistency (orphan customer ids)
SELECT COUNT(*)
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id
WHERE o.customer_id IS NOT NULL AND c.customer_id IS NULL;

-- accuracy (difference from the source system's total)
SELECT ABS((SELECT SUM(amount_inr) FROM orders)
         - (SELECT total_inr FROM source_totals));

-- timeliness (hours between the newest order and the load)
SELECT CAST((julianday(MAX(loaded_at)) - julianday(MAX(order_ts))) * 24 AS INTEGER)
FROM orders;
```

Output:

```text
completeness: null customer_id                -> 1
uniqueness: duplicate order_id                -> 1
validity: bad pincode or negative amount      -> 2
consistency: customer_id not in customers     -> 1
accuracy: total differs from source system    -> 700
timeliness: hours from newest order to load   -> 12
```

Reading the results:

- One order has no customer. One `order_id` appears twice.
- O2 has a 5-digit pincode and O4 has a negative amount.
- O5 points to customer C9, who does not exist.
- The total is 700 INR higher than billing. That is exactly the duplicate O3 row. One root cause often fails two dimensions, so accuracy checks are a good backstop.
- The newest order is 12 hours older than the load. Whether that is fine depends on the agreement with the business. For a next-morning sales report it is fine. For a fraud dashboard it is not.

**Turn checks into numbers that you track.** Each check returns a count. Store it with the table name, check name and run date. Then you can alert on a threshold and also see if quality is getting worse over weeks.

## Follow-ups they ask

- **Which dimension is hardest to check?** Accuracy, because you need something trusted to compare with. Reconciling counts and sums with the source system is the practical answer.
- **Should every failed check stop the pipeline?** No. Decide per check: fail, quarantine the bad rows or warn. A duplicate primary key in a fact table should fail. A missing optional city can warn.
- **What is the difference between validity and accuracy?** Validity is about form: `600097` is a valid pincode. Accuracy is about truth: it is the customer's real pincode.
- **How would you check a column of percentages?** A range check: between 0 and 100, and not NULL if required.
- **What tools do this for you?** dbt tests, Great Expectations, Lakeflow pipeline expectations on Databricks. They still run checks like the ones above underneath.

## Common mistakes

- Listing the dimensions without saying how to measure any of them.
- Checking only for NULLs and calling the data clean.
- Checking uniqueness on the whole row instead of on the business key, so two rows with the same `order_id` and different amounts slip through.
- Using a hard-coded threshold forever. Volumes change with festivals and sale days, so compare with a recent baseline.

## Related questions

- [Where to put data quality checks and what to do when they fail](dq-0002-where-to-put-quality-checks-and-on-failure.md)
- [Deduplication: exactly-once vs at-least-once plus dedupe](../etl-elt-pipelines/etl-0007-deduplication-exactly-once-vs-at-least-once.md)
- [Lakeflow declarative pipelines with expectations](../databricks/db-0006-lakeflow-declarative-pipelines-expectations.md)
- [Monitoring and alerting for data pipelines](../devops-dataops/ops-0004-monitoring-alerting-freshness-volume-slas.md)

---

**Darunz** · Darun N · Chennai
