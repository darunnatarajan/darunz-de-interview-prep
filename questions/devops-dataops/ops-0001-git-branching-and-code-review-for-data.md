---
id: ops-0001
title: Git branching for data teams and code review for SQL and notebooks
topic: devops-dataops/git-and-code-review
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer]
rounds: [screening, managerial]
platforms: [generic-sql, databricks, dbt, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Git branching for data teams and code review for SQL and notebooks

## Question

How does your team use Git? Which branching approach do you follow, and what do you look for when you review someone's SQL or notebook change?

## 30-second answer

We keep `main` always deployable and work on short-lived feature branches, one per ticket, merged through a pull request after review and green CI. We do not keep a long-lived branch per environment. The same commit moves from dev to test to prod through the pipeline, with config deciding the target. In review I check correctness first: the grain, joins that could multiply rows, filters, NULL handling and whether a rerun is safe. Then performance, like partition filters and avoiding `SELECT *`. Then readability and tests. For notebooks, we store them as source files so the diff is readable, with outputs stripped.

## Full answer

**A simple branching flow (trunk-based with short branches).**

```bash
git switch main && git pull
git switch -c feature/DE-142-add-upi-refunds
# make changes, commit small steps
git add models/silver/payments.sql tests/test_payments.py
git commit -m "DE-142 add refunds to silver payments"
git push -u origin feature/DE-142-add-upi-refunds
# open a pull request to main, get review, CI must pass, then merge
```

- **Short-lived branches** (a day or a few days) avoid painful merges.
- **Protect `main`:** no direct pushes, at least one approval, CI must pass.
- **Small pull requests** get real reviews. A 2,000-line change gets a rubber stamp.
- **Release tags** (`v1.4.0`) mark what is in production, so a rollback is "deploy the previous tag".

**Why not one branch per environment (`dev`, `test`, `prod` branches)?** They drift apart, fixes get applied to one and not another, and you end up testing code that is not what goes to prod. Promote the same build through environments instead.

**GitFlow** (with `develop`, release and hotfix branches) still exists in some teams with planned releases. It works, but for pipelines that deploy often it adds overhead. Be ready to say which one your team used and why.

**What to keep out of Git.** Secrets and keys, data files, notebook outputs that contain data, local config. Use `.gitignore`, a secret scanner in CI, and a secret store for credentials.

**Reviewing a SQL change: my checklist.**

| Area | What I check |
|---|---|
| Grain | What is one row in the output? Does it still match after this change? |
| Joins | Can this join multiply rows? Is the join key unique on one side? Is `LEFT` vs `INNER` intended? |
| Filters | Are filters on the right side of a `LEFT JOIN` (in `ON`, not `WHERE`, if rows must be kept)? Is there a date filter on the partition column? |
| NULLs | `NOT IN` with NULLs, `COUNT(col)` vs `COUNT(*)`, `=` comparisons with NULL |
| Reruns | Is the write idempotent: overwrite a partition or `MERGE`, not plain append? Does it use the run date, not today? |
| Performance | No `SELECT *`, no needless `DISTINCT` hiding a bad join, no huge cross joins |
| Tests | Is there a test or data check for the new logic? |
| Readability | CTEs with clear names, consistent formatting. Leave formatting to a linter like SQLFluff, not to review comments. |

A real example comment: "This joins `orders` to `payments` on `order_id`, but one order can have several payment attempts. That will double the order amount. Can we pick the successful payment first?"

**Reviewing notebooks.**

- Store notebooks in a source format. Databricks Git folders (formerly Repos) can keep notebooks as `.py` or `.sql` source files, which diff like normal code. Raw `.ipynb` files mix code with JSON and outputs.
- Strip outputs before committing (for example with a tool like `nbstripout`), because outputs can hold customer data and make diffs unreadable.
- Move reusable logic out of notebooks into Python modules with tests. Keep the notebook as a thin entry point.
- No hard-coded paths, workspace URLs or credentials. Read them from parameters or config.

**Useful automation.**

- Pre-commit hooks that run formatters and linters before a commit.
- A `CODEOWNERS` file so changes to `gold/` automatically ask the owning team to review.
- A pull request template with "how was this tested" and "does this need a backfill".

## Follow-ups they ask

- **Merge, squash or rebase?** Squash merge gives one clean commit per pull request on `main`, which is easy to revert. Rebase keeps a linear history but rewrites commits, so never rebase a branch others are using.
- **Two people changed the same model. How do you resolve the conflict?** Pull the latest `main` into your branch, fix the conflict by understanding both changes, rerun the tests, then push. Do not just accept "mine".
- **How do you review a change you cannot run?** Ask for the test output or row counts before and after, on a dev copy. A reviewer should not have to guess the impact.
- **A hotfix is needed in prod right now.** Branch from `main` (or the prod tag), make the smallest fix, get a fast review, deploy through the same pipeline. Do not edit prod by hand, or the next deploy wipes your fix.
- **How do you version the data itself?** Git versions code, not data. Use table versions (Delta or Iceberg time travel) and record which code version produced which run.

## Common mistakes

- Editing jobs or notebooks directly in the production workspace, so Git and prod differ.
- Long-running branches that merge once a month with huge conflicts.
- Committing notebooks with outputs that include customer data.
- Reviews that only comment on formatting and miss a join that doubles revenue.

## Related questions

- [CI/CD for a data pipeline](ops-0002-ci-cd-for-data-pipelines.md)
- [Unit testing PySpark and SQL transformations](ops-0003-unit-testing-pyspark-and-sql-transformations.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [SQL join types and how many rows a join returns](../sql/sql-0007-join-types-and-row-counts.md)

---

**Darunz** · Darun N · Chennai
