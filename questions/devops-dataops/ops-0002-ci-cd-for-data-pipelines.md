---
id: ops-0002
title: CI/CD for a data pipeline, from pull request to production
topic: devops-dataops/ci-cd
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, dataops-engineer, azure-data-engineer, aws-data-engineer]
rounds: [screening, scenario, system-design]
platforms: [databricks, dbt, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# CI/CD for a data pipeline, from pull request to production

## Question

Explain how you would set up CI/CD for a data pipeline. What runs when someone opens a pull request, and how does the code get to dev, test and prod?

## 30-second answer

CI runs on every pull request: lint the Python and SQL, run unit tests, and validate the deployment config, all without touching production data. After merge, CD deploys the same version to dev, runs an integration test on sample data, then promotes to test and, after an approval, to prod. Everything that defines the pipeline, the code, the job definitions and the schedules, lives in Git and is deployed by a tool, for example Databricks Asset Bundles, now called Declarative Automation Bundles, or dbt with separate targets. Environments differ only by config, and the pipeline deploys with a service principal, not a person's account.

## Full answer

**What makes CI/CD for data different from apps.** The code is only half of it. A change can be correct code and still break things because the data changed, so you test logic with small fixed data, and you check real data with quality checks in each environment. Also, a deploy can change tables, so schema changes need care.

**The stages.**

| Stage | When | What runs | Touches real data? |
|---|---|---|---|
| CI | Every pull request | Formatters and linters (for example Ruff for Python, SQLFluff for SQL), unit tests, config validation, a secret scan | No |
| Deploy to dev | Merge to `main` | Deploy jobs and code to the dev workspace or schema, run an integration test on a sample | Sample or dev data |
| Deploy to test (or staging) | After dev passes | Same build, test config, run against a realistic copy, run data quality checks | Masked or test data |
| Deploy to prod | After approval | Same build, prod config, run with a service principal | Yes |

The rule that matters most: **build once, promote the same version.** Do not rebuild or edit between test and prod.

**A minimal pipeline in GitHub Actions** (a sketch to show the shape, not run here; Azure DevOps or GitLab look similar):

```yaml
name: data-pipeline
on:
  pull_request:
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: ruff check .
      - run: sqlfluff lint sql/
      - run: pytest -q

  deploy-dev:
    needs: ci
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: actions/checkout@v4
      - uses: databricks/setup-cli@main
      - run: databricks bundle validate -t dev
      - run: databricks bundle deploy -t dev
```

A `deploy-prod` job looks the same with `-t prod`, `needs: deploy-dev`, and a protected `prod` environment that requires a manual approval.

**Databricks bundles at a high level.** A bundle is a folder with a `databricks.yml` file that declares jobs, pipelines and other resources, plus targets for each environment:

```yaml
bundle:
  name: darunz_sales

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://<dev-workspace-url>
  prod:
    mode: production
    workspace:
      host: https://<prod-workspace-url>
```

`databricks bundle validate` checks the config, `databricks bundle deploy -t <target>` creates or updates the resources in that workspace, and `databricks bundle run` starts a job. In development mode, resources get a prefix with your user name and schedules are paused, so many developers can deploy to dev without clashing.

**dbt at a high level.** `profiles.yml` holds one target per environment. CI runs `dbt build` (models plus tests) against a temporary CI schema. A common trick is "slim CI": build only the changed models and their children, using the production manifest for the rest (`--select state:modified+` with `--defer --state <prod artifacts>`). CD runs `dbt build --target prod` from the orchestrator.

**Credentials.** The pipeline deploys as a service principal with only the permissions it needs. Where the platform supports it, use OIDC federation from the CI tool instead of storing long-lived tokens. Never deploy prod with a developer's personal token.

**Schema changes.** Adding a nullable column is easy. Dropping or renaming one needs a plan: deploy the new column, backfill, move consumers, then remove the old one in a later release. Treat it like a breaking change in a data contract.

**Rollback.** Redeploy the previous release tag. For data, use table history (Delta or Iceberg time travel) to restore a table if the bad version wrote wrong data, then rerun the affected dates.

## Follow-ups they ask

- **What is the difference between continuous delivery and continuous deployment?** Delivery means every change is ready to release and a person approves prod. Deployment means it goes to prod automatically. Most data teams keep a manual approval for prod.
- **How do you test against data in CI without production data?** Small fixture data checked into the repo for unit tests, and a masked or synthetic sample in a test schema for integration tests.
- **Someone changed a job in the prod UI. What happens?** The next deploy overwrites it, which is correct. Lock down prod so only the service principal can edit jobs, and make people raise a pull request.
- **How long should CI take?** A few minutes. If it takes 40, people stop waiting for it. Move slow integration tests to after merge.
- **What do you deploy for ADF or Fabric?** The same idea: pipeline definitions are exported to Git and deployed by the CI tool or the platform's own deployment feature, with environment parameters swapped per stage.

## Common mistakes

- Different code in each environment because people edit dev, test and prod separately.
- Running CI tests against the production database.
- Using a personal access token of one engineer for prod deploys, which breaks the day they leave.
- No plan for schema changes, so a deploy drops a column that a dashboard needs.

## Related questions

- [Git branching for data teams and code review for SQL and notebooks](ops-0001-git-branching-and-code-review-for-data.md)
- [Unit testing PySpark and SQL transformations](ops-0003-unit-testing-pyspark-and-sql-transformations.md)
- [Infrastructure as code with Terraform for data platforms](ops-0005-infrastructure-as-code-terraform-for-data.md)
- [Data contracts between producers and consumers, and handling schema changes](../data-quality-governance/dq-0003-data-contracts-and-schema-changes.md)
- [Job clusters vs all-purpose clusters vs serverless, and how to cut cost](../databricks/db-0005-job-vs-all-purpose-vs-serverless-compute.md)

---

**Darunz** · Darun N · Chennai
