---
id: dq-0003
title: Data contracts between producers and consumers, and handling schema changes
topic: data-quality-governance/data-contracts
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, streaming-engineer, dataops-engineer]
rounds: [scenario, system-design, managerial]
platforms: [kafka, delta-lake, dbt, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Data contracts between producers and consumers, and handling schema changes

## Question

The checkout team renamed a column in their orders feed last week and your revenue dashboard broke for two days. What is a data contract, what goes in one, and how would you handle schema changes so this does not happen again?

## 30-second answer

A data contract is an agreement, written as a file and checked by code, between the team that produces a dataset and the teams that use it. It says what the columns are, their types, which are required, the quality rules, how fresh the data will be, and who owns it. Changes are sorted into non-breaking ones, like adding an optional column, which can ship at any time, and breaking ones, like renaming, removing or changing a type, which need a new version and a notice period while both versions run. The key part is enforcement: the producer's CI checks every change against the contract, so a rename fails their build instead of my dashboard.

## Full answer

**Why it is needed.** Most pipeline breaks are not bugs in the pipeline. Someone upstream changed something they thought was internal. A contract makes the dataset a product with an interface, the same way an API has one.

**What goes in a contract.**

- Dataset name, version and owner (a team and an on-call contact, not one person).
- Schema: column names, types, required or optional, allowed values, the primary key.
- Meaning: what one row is (the grain) and what each column means, for example "amount_inr is the order total after discount, in rupees, including GST".
- Quality rules: no duplicate `order_id`, `amount_inr` greater than 0.
- Service levels: data for a day is complete by 6 AM IST.
- Sensitivity: which columns are personal data.
- How changes are announced and how long old versions are kept.

There are open formats for writing this down, such as the Open Data Contract Standard, but a simple YAML file in the producer's repo works as a start.

**Breaking vs non-breaking changes.**

| Change | Breaking? | Why |
|---|---|---|
| Add an optional column | No | Old consumers ignore it |
| Add a required column | Yes, for anyone who writes or validates rows | Old rows and old writers do not have it |
| Remove or rename a column | Yes | Queries that use it fail or return NULL |
| Change a type, like number to text | Yes | Sums and joins break or silently change |
| Make a required column optional | Yes | Consumers that assumed it is never NULL get wrong results |
| Change the meaning, like amount now excludes GST | Yes, and the worst kind | Nothing errors, numbers are just wrong |

**A small contract check.** This is the kind of check the producer's CI runs before a change merges. Plain Python, run with `python3`:

```python
contract = {
    "dataset": "orders_v1",
    "owner": "checkout-team",
    "columns": {
        "order_id":   {"type": "str",   "required": True},
        "amount_inr": {"type": "float", "required": True},
        "city":       {"type": "str",   "required": False},
    },
}

def compare(contract_cols, new_cols):
    breaking, safe = [], []
    for name, spec in contract_cols.items():
        if name not in new_cols:
            breaking.append(f"removed column {name}")
        elif new_cols[name]["type"] != spec["type"]:
            breaking.append(f"type of {name} changed {spec['type']} -> {new_cols[name]['type']}")
        elif new_cols[name]["required"] is False and spec["required"]:
            breaking.append(f"{name} became optional")
    for name, spec in new_cols.items():
        if name not in contract_cols:
            (breaking if spec["required"] else safe).append(
                f"added {'required' if spec['required'] else 'optional'} column {name}")
    return breaking, safe
```

Run against three proposed changes:

```text
add optional payment_mode: non-breaking, ship it
   - added optional column payment_mode
rename amount_inr to amount: BREAKING, needs orders_v2
   - removed column amount_inr
   - added required column amount
amount_inr as str: BREAKING, needs orders_v2
   - type of amount_inr changed float -> str
```

Notice that a rename shows up as a remove plus an add. That is how every tool sees it, which is why renames are always breaking.

**How a breaking change should roll out.**

1. Producer publishes `orders_v2` next to `orders_v1`, or adds the new column while keeping the old one filled.
2. Consumers are told, with a date. They move to v2.
3. After the notice period, v1 is retired.

**Where enforcement happens in common tools.**

- **Kafka with a schema registry:** each topic has a compatibility mode, such as backward compatible, and the registry rejects a new schema version that breaks it.
- **Delta Lake:** schema enforcement rejects writes with unexpected columns or types by default. Schema evolution, such as the `mergeSchema` option, allows new columns only when you ask for it. Turn it on deliberately, not everywhere.
- **dbt:** model contracts (`contract: {enforced: true}`) make a model fail to build if its output columns and types do not match what is declared.

**On the consumer side,** still defend yourself: select columns by name, never `SELECT *`, and run your own checks on arrival (see the related question on where to put checks).

## Follow-ups they ask

- **Who owns the contract?** The producer owns it and is on the hook for keeping it. Consumers review changes that affect them.
- **What if the producer team will not adopt contracts?** Start on the consumer side: write the expected schema yourself, check it on every load and fail loudly. Share the failures. That data usually makes the case.
- **How do you catch a change in meaning?** Schema checks cannot. Use quality rules on values, like reconciling totals with billing, and require meaning changes to go through the same versioning as a breaking schema change.
- **Is a contract the same as a schema?** No. A schema is one part. A contract also has meaning, quality rules, freshness, ownership and the change process.
- **What is backward compatible in a schema registry?** Consumers using the new schema can still read data written with the old one. Adding an optional field with a default is usually backward compatible.

## Common mistakes

- Writing the contract in a wiki page that no code checks. It goes out of date within weeks.
- Turning on automatic schema evolution everywhere, so any upstream change flows straight to gold.
- Treating a rename as a small change. It is a breaking change.
- Using `SELECT *` downstream, so a new or reordered column changes the output silently.

## Related questions

- [Where to put data quality checks in a pipeline](dq-0002-where-to-put-quality-checks-and-on-failure.md)
- [Data lineage and a data catalog](dq-0005-data-lineage-and-catalog-for-incident-response.md)
- [Delta Lake: what does the transaction log give you?](../warehousing-lakehouse/wl-0004-delta-lake-transaction-log.md)
- [CI/CD for a data pipeline](../devops-dataops/ops-0002-ci-cd-for-data-pipelines.md)

---

**Darunz** · Darun N · Chennai
