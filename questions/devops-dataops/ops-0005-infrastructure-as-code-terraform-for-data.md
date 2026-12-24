---
id: ops-0005
title: Infrastructure as code with Terraform for data platforms
topic: devops-dataops/infrastructure-as-code
level: [3-5y, 5-8y, 8y-plus]
difficulty: medium
roles: [data-engineer, lakehouse-platform-engineer, dataops-engineer, aws-data-engineer, azure-data-engineer]
rounds: [screening, system-design]
platforms: [s3, adls, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Infrastructure as code with Terraform for data platforms

## Question

What is infrastructure as code? How would you use Terraform to manage a data platform, for example the storage, permissions and workspaces, across dev, test and prod?

## 30-second answer

Infrastructure as code means the cloud resources, like storage buckets, networks, Databricks workspaces and access rules, are written as code in Git and created by a tool, not by clicking in a portal. Terraform reads that code, compares it with what exists, shows a plan of what it will add, change or destroy, and applies it. The same code with different variable files gives identical dev, test and prod, every change is reviewed in a pull request, and you can rebuild an environment if it is lost. The state file that tracks what Terraform created must be stored remotely, locked, and protected, because it can hold secrets.

## Full answer

**Why data teams care.**

- **Same setup everywhere:** dev, test and prod differ only in names and sizes, so "works in dev" means something.
- **Review and history:** a change to a storage firewall or a grant goes through a pull request like code.
- **Repeatable:** a new region or a new team's workspace is a new variables file, not a week of clicking.
- **No drift:** Terraform shows when someone changed something by hand.

**How Terraform works, in four words: write, init, plan, apply.**

1. You write resources in `.tf` files using HCL.
2. `terraform init` downloads the providers (plugins for AWS, Azure, Databricks and others) and connects to the state backend.
3. `terraform plan` compares your code with the state and the real cloud, and lists what it will create, change or destroy.
4. `terraform apply` makes those changes and updates the state.

**A tiny example: a versioned, private S3 bucket for the lake in Mumbai (`ap-south-1`).** Not run here, because it needs Terraform and an AWS account.

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  backend "s3" {
    bucket       = "darunz-tf-state"
    key          = "data-platform/dev.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}

variable "env" {
  type = string
}

provider "aws" {
  region = "ap-south-1"
}

locals {
  tags = {
    project = "darunz-sales"
    env     = var.env
    owner   = "data-platform"
  }
}

resource "aws_s3_bucket" "lake" {
  bucket = "darunz-sales-lake-${var.env}"
  tags   = local.tags
}

resource "aws_s3_bucket_versioning" "lake" {
  bucket = aws_s3_bucket.lake.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "lake" {
  bucket                  = aws_s3_bucket.lake.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "lake_bucket" {
  value = aws_s3_bucket.lake.bucket
}
```

With `envs/dev.tfvars` holding `env = "dev"`:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -var-file=envs/dev.tfvars -out=tfplan
terraform apply tfplan
```

On a fresh account the plan lists three resources to add: the bucket, its versioning setting and its public access block. Run the plan again after applying and it shows no changes. That is the point: the code describes the end state, not steps.

Notes on the example:

- Bucket names are global, so the environment goes into the name.
- `aws_s3_bucket.lake.id` links resources, so Terraform knows to create the bucket first.
- The backend block cannot use variables. Keep a separate state per environment, by passing a different `key` with `-backend-config` at `init`, or by keeping one folder per environment.
- `use_lockfile` turns on S3's own state locking, available in recent Terraform versions. Older setups used a DynamoDB table for locking.

**The Azure version looks the same.** The `azurerm` provider, a resource group, and a storage account with the hierarchical namespace turned on (`is_hns_enabled = true`) for ADLS Gen2.

**Databricks.** The `databricks/databricks` provider manages workspace-level and account-level objects: workspaces, Unity Catalog metastores, catalogs, schemas, grants, cluster policies, service principals. A common split is:

- **Terraform** for the platform that rarely changes and is owned by a platform team: networks, storage, workspaces, catalogs, permissions.
- **Bundles** (Databricks Asset Bundles, now Declarative Automation Bundles) for the jobs and pipelines that data engineers change every week.

**State: the part people get wrong.**

- The state file maps your code to real resource IDs. Lose it and Terraform no longer knows what it owns.
- Store it remotely (an S3 bucket, an Azure storage container, or a managed service), with locking so two applies cannot run at once.
- It can contain secrets in plain text, so restrict who can read it, and never commit it to Git.

**In CI/CD.** A pull request runs `fmt -check`, `validate` and `plan`, and posts the plan for review. After approval, the pipeline runs `apply` with a service principal or role, not a person's credentials.

## Follow-ups they ask

- **Someone changed a setting in the portal. What happens?** The next `plan` shows the difference (drift) and `apply` puts it back to what the code says. Either make the change in code or revert it.
- **What is a module?** A reusable folder of Terraform code with inputs and outputs, like a function. For example, one "lake storage" module used for every environment and team.
- **How do you bring existing resources under Terraform?** Write the resource code and import it into state, with `terraform import` or an `import` block, then run `plan` until it shows no changes.
- **Terraform vs ARM, Bicep or CloudFormation?** Those are tied to one cloud. Terraform works across clouds and also manages Databricks, Snowflake and many other tools with one workflow.
- **Should Terraform create tables?** Usually not. Tables and their data change with the pipelines, so they belong to the pipeline code, migrations or bundles. Terraform handles the containers and permissions around them.

## Common mistakes

- Keeping state on a laptop or in Git.
- Running `apply` without reading the plan, which is how storage accounts get destroyed.
- One huge Terraform project for everything, so every small change plans hundreds of resources. Split by area and environment.
- Hard-coding secrets in `.tf` files instead of reading them from a secret store.

## Related questions

- [CI/CD for a data pipeline, from pull request to production](ops-0002-ci-cd-for-data-pipelines.md)
- [ADLS Gen2 vs Azure Blob Storage and the hierarchical namespace](../azure/az-0001-adls-gen2-vs-blob-storage.md)
- [Securely connect Databricks to ADLS Gen2](../azure/az-0002-secure-databricks-to-adls.md)
- [Unity Catalog objects, managed vs external tables, and grants](../databricks/db-0002-unity-catalog-objects-and-grants.md)

---

**Darunz** · Darun N · Chennai
