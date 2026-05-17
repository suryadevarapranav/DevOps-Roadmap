# Part 3: Project Structure and Patterns

---

## 3.1 The Canonical Structure

```
live/                                    # "Live" infrastructure repo
├── terragrunt.hcl                       # Root config (remote_state, generate)
├── _envcommon/                          # Shared component configs
│   ├── vpc.hcl
│   ├── database.hcl
│   └── application.hcl
│
├── production/
│   ├── account.hcl                      # account_id = "111111111111"
│   ├── us-east-1/
│   │   ├── region.hcl                   # region = "us-east-1"
│   │   ├── env.hcl                      # environment = "production"
│   │   ├── vpc/
│   │   │   └── terragrunt.hcl
│   │   ├── database/
│   │   │   └── terragrunt.hcl
│   │   ├── application/
│   │   │   └── terragrunt.hcl
│   │   └── monitoring/
│   │       └── terragrunt.hcl
│   └── eu-west-1/                       # Multi-region
│       ├── region.hcl
│       ├── env.hcl
│       ├── vpc/
│       │   └── terragrunt.hcl
│       └── database/
│           └── terragrunt.hcl
│
├── staging/
│   ├── account.hcl                      # account_id = "222222222222"
│   └── us-east-1/
│       ├── region.hcl
│       ├── env.hcl
│       ├── vpc/
│       │   └── terragrunt.hcl
│       └── application/
│           └── terragrunt.hcl
│
└── development/
    ├── account.hcl                      # account_id = "333333333333"
    └── us-east-1/
        ├── region.hcl
        ├── env.hcl
        └── vpc/
            └── terragrunt.hcl

modules/                                 # Separate repo (or directory) for Terraform modules
├── vpc/
├── rds/
├── ecs-service/
└── eks/
```

### Hierarchical Configuration Files

```hcl
# live/production/account.hcl
locals {
  account_id   = "111111111111"
  account_name = "production"
}

# live/production/us-east-1/region.hcl
locals {
  region = "us-east-1"
}

# live/production/us-east-1/env.hcl
locals {
  environment = "production"
}
```

### Root Configuration

```hcl
# live/terragrunt.hcl
locals {
  account_vars = read_terragrunt_config(find_in_parent_folders("account.hcl"))
  region_vars  = read_terragrunt_config(find_in_parent_folders("region.hcl"))
  env_vars     = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  
  account_id  = local.account_vars.locals.account_id
  region      = local.region_vars.locals.region
  environment = local.env_vars.locals.environment
}

remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = "mycompany-tfstate-${local.account_id}"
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
  region = "${local.region}"
  
  allowed_account_ids = ["${local.account_id}"]
  
  default_tags {
    tags = {
      Environment = "${local.environment}"
      ManagedBy   = "terraform"
      Account     = "${local.account_id}"
    }
  }
}
EOF
}

inputs = {
  environment = local.environment
  region      = local.region
  account_id  = local.account_id
  
  common_tags = {
    Environment = local.environment
    ManagedBy   = "terraform"
  }
}
```

### Shared Component Config (_envcommon)

```hcl
# live/_envcommon/vpc.hcl
terraform {
  source = "${dirname(find_in_parent_folders())}/../modules/vpc"
}

locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  environment = local.env_vars.locals.environment
  
  vpc_config = {
    production  = { cidr = "10.0.0.0/16",  nat_gateways = 3 }
    staging     = { cidr = "10.1.0.0/16",  nat_gateways = 1 }
    development = { cidr = "10.2.0.0/16",  nat_gateways = 1 }
  }
}

inputs = {
  cidr_block         = local.vpc_config[local.environment].cidr
  nat_gateway_count  = local.vpc_config[local.environment].nat_gateways
}
```

```hcl
# live/production/us-east-1/vpc/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

include "envcommon" {
  path   = "${dirname(find_in_parent_folders())}/_envcommon/vpc.hcl"
  expose = true
}

inputs = {
  name               = "production-us-east-1"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
}
```

---

## 3.2 Multi-Account Pattern

```hcl
# For multi-account, the root config assumes a role per account
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region}"
  
  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/TerraformExecutionRole"
  }
}
EOF
}
```

---

## 3.3 Dependency Graph Example

```hcl
# application/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../../modules/ecs-service"
}

dependency "vpc" {
  config_path = "../vpc"
}

dependency "database" {
  config_path = "../database"
}

dependency "cache" {
  config_path = "../cache"
  skip_outputs = true       # Only ordering, don't read outputs
}

inputs = {
  vpc_id              = dependency.vpc.outputs.vpc_id
  private_subnet_ids  = dependency.vpc.outputs.private_subnet_ids
  database_endpoint   = dependency.database.outputs.endpoint
  database_secret_arn = dependency.database.outputs.secret_arn
}
```

```bash
# Visualize dependency graph
terragrunt graph-dependencies | dot -Tpng > deps.png

# Apply all in dependency order
cd live/production/us-east-1
terragrunt run-all apply
```

---

*Next: [Part 4 — Advanced Features](04-advanced-features.md)*
