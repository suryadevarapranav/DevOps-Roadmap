# Part 1: History and Fundamentals

---

## 1.1 Why Terragrunt Exists

Terraform has fundamental DRY (Don't Repeat Yourself) problems at scale:

1. **Backend configuration**: Every root module repeats the same `backend "s3" {}` block with only the `key` changing.
2. **Provider configuration**: Every root module repeats `provider "aws" {}` with the same settings.
3. **Common variables**: Environment, region, account ID — repeated everywhere.
4. **Cross-module dependencies**: No native way to say "apply module A before module B" across separate state files.
5. **Multi-environment management**: No way to DRY up the differences between dev/staging/prod.

Terragrunt solves all of these with a thin wrapper around Terraform.

### History

| Year | Event |
|------|-------|
| **2016** | Gruntwork (founded by Yevgeniy Brikman and Josh Padnick) creates Terragrunt as an open-source tool |
| **2017** | Terragrunt adoption grows. `terragrunt.hcl` replaces `terraform.tfvars` as config format |
| **2018** | Dependency management between modules added |
| **2019** | `generate` blocks, `read_terragrunt_config`, major DRY improvements |
| **2020** | `run-all` command (formerly `xxx-all`), improved dependency graph |
| **2021-2023** | Scaffold command, catalog, improved caching, engine mode |
| **2024** | Terragrunt supports OpenTofu. Terragrunt stacks concept introduced |
| **2025** | Terragrunt continues as the standard Terraform/OpenTofu orchestration layer |

### Terragrunt vs Alternatives

| Feature | Terragrunt | Terraform Workspaces | Terraform Cloud | Atlantis |
|---------|-----------|---------------------|----------------|----------|
| DRY backend config | Yes | Partial | Yes | No |
| DRY provider config | Yes | No | No | No |
| Cross-module dependencies | Yes (dependency blocks) | No | Run triggers | No |
| Multi-environment | Yes (include hierarchy) | Workspace names | Workspace per env | Per-directory |
| Execution orchestration | run-all (dependency-aware) | N/A | Run triggers | Per-PR |
| Cost | Free (OSS) | Free | Paid (at scale) | Free (self-hosted) |

---

## 1.2 How Terragrunt Works

```
terragrunt plan
    │
    ├── 1. Parse terragrunt.hcl (and all includes)
    ├── 2. Generate backend.tf, provider.tf if configured
    ├── 3. Copy terraform module to .terragrunt-cache/
    ├── 4. Set TF_VAR_* or generate terraform.tfvars from inputs
    ├── 5. Run terraform init (if needed)
    └── 6. Run terraform plan
```

Terragrunt does NOT replace Terraform. It wraps it. Every `terragrunt` command maps to a `terraform` command. Terragrunt generates files, sets variables, and handles orchestration — then calls `terraform` underneath.

### Installation

```bash
# macOS
brew install terragrunt

# Linux
curl -L https://github.com/gruntwork-io/terragrunt/releases/latest/download/terragrunt_linux_amd64 -o /usr/local/bin/terragrunt
chmod +x /usr/local/bin/terragrunt

# Verify
terragrunt --version
```

---

## 1.3 Minimal Example

```
infrastructure/
├── terragrunt.hcl                   # Root config (backend, provider)
├── production/
│   ├── vpc/
│   │   └── terragrunt.hcl           # Child config
│   ├── database/
│   │   └── terragrunt.hcl
│   └── application/
│       └── terragrunt.hcl
└── modules/                          # Terraform modules (or use registry)
    ├── vpc/
    ├── rds/
    └── ecs/
```

```hcl
# Root: infrastructure/terragrunt.hcl
remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = "mycompany-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = {
      ManagedBy = "terraform"
    }
  }
}
EOF
}
```

```hcl
# Child: infrastructure/production/vpc/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../modules/vpc"
}

inputs = {
  name               = "production"
  cidr_block         = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
}
```

```bash
cd infrastructure/production/vpc
terragrunt plan
terragrunt apply
```

The state key automatically becomes `production/vpc/terraform.tfstate` thanks to `path_relative_to_include()`.

---

*Next: [Part 2 — Core Concepts](02-core-concepts.md)*
