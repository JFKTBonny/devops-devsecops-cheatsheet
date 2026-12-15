# Terraform / OpenTofu cheatsheet

> Infrastructure as code: declare cloud and platform resources in HCL, preview the change
> with `plan`, apply it, and keep the result in **state**. (OpenTofu, the open-source fork,
> uses the same commands with `tofu`.)

## Mental model

- **Desired state (code) + recorded state (state file) + real world.** `plan` compares all
  three and proposes the minimum change.
- **State is critical and sensitive**: it maps code to real resource IDs and often contains
  secrets. Keep it in a **remote backend with locking and encryption**, never in Git.
- **Providers** talk to APIs (AWS, Azure, GCP, Kubernetes, GitHub…); **modules** are
  reusable groups of resources; **data sources** read existing things.
- **Plan in CI, review, apply the saved plan.** What was reviewed is exactly what gets applied.
- **Dependencies come from references** (`aws_subnet.a.id`); `depends_on` only for hidden ones.

## Install & verify

```bash
terraform version                  # pin with required_version + .terraform-version (tfenv)
terraform -install-autocomplete
```

```hcl
terraform {
  required_version = "~> 1.9"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket       = "org-tfstate"
    key          = "shop/prod/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true            # S3-native locking (recent versions); or dynamodb_table
  }
}
```

## Everyday commands

| Command | What it does |
|---|---|
| `terraform init` | Download providers/modules, configure the backend |
| `terraform init -upgrade` | Upgrade within version constraints (updates `.terraform.lock.hcl`) |
| `terraform fmt -recursive` / `-check` | Format / check formatting (CI) |
| `terraform validate` | Syntax and internal consistency |
| `terraform plan -out=tfplan` | Preview and save the plan |
| `terraform show tfplan` / `-json tfplan` | Read a saved plan (JSON for policy tools) |
| `terraform apply tfplan` | Apply exactly the saved plan |
| `terraform apply -auto-approve` | **⚠** No prompt (CI with a reviewed plan only) |
| `terraform plan -destroy` / `terraform destroy` | **⚠** Preview / destroy everything |
| `terraform plan -replace=aws_instance.web` | Force recreation of one resource |
| `terraform plan -target=module.vpc` | **⚠** Partial plan: emergencies only |
| `terraform output -json` | Outputs for scripts |
| `terraform console` | Evaluate expressions interactively |
| `terraform graph \| dot -Tsvg > g.svg` | Dependency graph |
| `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` | Lock hashes for all platforms |

### State
| Command | What it does |
|---|---|
| `terraform state list` | Resources in state |
| `terraform state show aws_s3_bucket.logs` | One resource's recorded attributes |
| `terraform state mv a.b a.c` | Rename/move in state (prefer `moved` blocks) |
| `terraform state rm aws_x.y` | **⚠** Forget a resource (it keeps existing) |
| `terraform import aws_s3_bucket.logs my-bucket` | Adopt an existing resource (prefer `import` blocks) |
| `terraform force-unlock <lock-id>` | **⚠** Release a stuck lock (make sure nobody is running) |
| `terraform workspace list/new/select` | Multiple states for one config |

## Recipes

**Refactor without destroying: `moved` and `import` blocks**
```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
import {
  to = aws_s3_bucket.logs
  id = "org-logs-bucket"
}
```
```bash
terraform plan -generate-config-out=generated.tf     # write HCL for imported resources
```

**A module with validated inputs**
```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["staging", "prod"], var.environment)
    error_message = "environment must be staging or prod."
  }
}
variable "db_password" {
  type      = string
  sensitive = true               # hidden in plan output (still in state!)
}
```

**Protect what must never be destroyed**
```hcl
resource "aws_db_instance" "main" {
  lifecycle {
    prevent_destroy = true
    ignore_changes  = [password]        # managed elsewhere (rotation)
  }
}
```

**CI pipeline**
```bash
terraform fmt -check -recursive
terraform init -input=false
terraform validate
tflint --recursive
checkov -d . --framework terraform        # or: trivy config .
terraform plan -input=false -out=tfplan
terraform show -json tfplan > plan.json   # policy checks (OPA/conftest) on the plan
# after approval:
terraform apply -input=false tfplan
```

**Native tests** (`*.tftest.hcl`)
```hcl
run "bucket_is_private" {
  command = plan
  assert {
    condition     = aws_s3_bucket_public_access_block.this.block_public_acls == true
    error_message = "bucket must block public ACLs"
  }
}
```
```bash
terraform test
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Error acquiring the state lock` | Another run, or a crashed one | Wait; confirm nobody runs; `force-unlock <id>` |
| Plan wants to recreate unexpectedly | A ForceNew attribute changed (name, AZ…) | Read `# forces replacement`; use `moved` for renames |
| Endless diff on every plan | Provider normalizes values / external changes | `ignore_changes`; match the API's format |
| `Provider produced inconsistent result` | Provider bug or eventual consistency | Re-run; upgrade the provider |
| `resource already exists` | Created outside Terraform | `import` block |
| Drift | Manual console changes | `terraform plan -refresh-only`, then fix code or revert |
| Debug | Need provider HTTP detail | `TF_LOG=DEBUG TF_LOG_PATH=tf.log terraform plan` |

## Security & best practices

- **Remote state, encrypted, locked, access-restricted**. State contains secrets: treat the
  bucket like a password vault.
- **No secrets in `.tf` or `.tfvars` in Git.** Read them from a secret manager (data
  sources) or CI secrets via `TF_VAR_*`.
- **CI authenticates with OIDC**, not long-lived keys. Separate plan (read) and apply (write)
  roles.
- **Scan IaC** (Checkov/Trivy/tflint) and **policy-check the plan JSON** (OPA/conftest,
  Sentinel).
- **Pin providers and modules** (`~>` constraints + committed `.terraform.lock.hcl`); modules
  by tag.
- **Small state blast radius**: split by environment and component, not one giant state.
- **`prevent_destroy`** on databases and stateful stores.

## Gotchas

- `sensitive = true` hides values in output, **not** in the state file.
- `count` with a list re-indexes on removal and recreates resources: prefer `for_each` with
  stable keys.
- `-target` creates partial applies that drift from the full config: don't make it a habit.
- Workspaces share the backend and code: they're not a substitute for separate prod
  credentials.
- `terraform destroy` respects `prevent_destroy`… unless someone removes the block first.
