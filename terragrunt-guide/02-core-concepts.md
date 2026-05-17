# Part 2: Core Concepts

---

## 2.1 terragrunt.hcl Blocks

### terraform Block

```hcl
terraform {
  # Module source (Terraform module to use)
  source = "../../../modules/vpc"
  
  # Registry module
  # source = "tfr:///terraform-aws-modules/vpc/aws?version=5.5.0"
  
  # Git module
  # source = "git::git@github.com:myorg/modules.git//vpc?ref=v2.0.0"
  
  # Extra arguments passed to terraform commands
  extra_arguments "common_vars" {
    commands = get_terraform_commands_that_need_vars()
    
    required_var_files = [
      "${get_terragrunt_dir()}/../../common.tfvars",
    ]
    
    optional_var_files = [
      "${get_terragrunt_dir()}/override.tfvars",
    ]
  }
  
  extra_arguments "retry" {
    commands  = ["apply"]
    arguments = ["-lock-timeout=20m"]
  }
  
  # Before/after hooks
  before_hook "validate" {
    commands = ["plan", "apply"]
    execute  = ["terraform", "validate"]
  }
  
  after_hook "notify" {
    commands     = ["apply"]
    execute      = ["bash", "-c", "echo 'Applied: ${get_terragrunt_dir()}'"]
    run_on_error = false
  }
}
```

### include Block

```hcl
# Include parent terragrunt.hcl
include "root" {
  path   = find_in_parent_folders()
  expose = true     # Expose parent locals/inputs to this config
}

# Multiple includes (Terragrunt 0.37+)
include "env" {
  path   = find_in_parent_folders("env.hcl")
  expose = true
  merge_strategy = "deep"   # no_merge | shallow | deep
}
```

### dependency Block

```hcl
dependency "vpc" {
  config_path = "../vpc"
  
  # Mock outputs for `terragrunt plan` when dependency hasn't been applied yet
  mock_outputs = {
    vpc_id             = "vpc-mock-12345"
    private_subnet_ids = ["subnet-mock-1", "subnet-mock-2"]
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
  mock_outputs_merge_strategy_with_state  = "shallow"
}

dependency "database" {
  config_path = "../database"
}

inputs = {
  vpc_id             = dependency.vpc.outputs.vpc_id
  private_subnet_ids = dependency.vpc.outputs.private_subnet_ids
  database_endpoint  = dependency.database.outputs.endpoint
}
```

### dependencies Block (Ordering Only)

```hcl
# Just controls execution order — doesn't pass outputs
dependencies {
  paths = ["../vpc", "../security-groups"]
}
```

### generate Block

```hcl
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region}"
  
  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/TerraformRole"
  }
  
  default_tags {
    tags = {
      Environment = "${local.environment}"
      ManagedBy   = "terraform"
    }
  }
}
EOF
}

generate "versions" {
  path      = "versions.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
EOF
}
```

### remote_state Block

```hcl
remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = "mycompany-terraform-state-${local.account_id}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region
    encrypt        = true
    dynamodb_table = "terraform-locks"
    
    s3_bucket_tags = {
      ManagedBy = "terragrunt"
    }
  }
}
```

### locals Block

```hcl
locals {
  # Parse parent configs
  account_vars     = read_terragrunt_config(find_in_parent_folders("account.hcl"))
  region_vars      = read_terragrunt_config(find_in_parent_folders("region.hcl"))
  environment_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  
  account_id  = local.account_vars.locals.account_id
  region      = local.region_vars.locals.region
  environment = local.environment_vars.locals.environment
  
  name_prefix = "${local.environment}-${local.region}"
}
```

---

## 2.2 Built-in Functions

| Function | Description | Example |
|----------|-------------|---------|
| `find_in_parent_folders()` | Find file walking up directory tree | `find_in_parent_folders("root.hcl")` |
| `path_relative_to_include()` | Path from root config to current dir | `production/vpc` |
| `path_relative_from_include()` | Path from current dir to root config | `../../` |
| `get_terragrunt_dir()` | Absolute path of current terragrunt.hcl | `/home/user/infra/prod/vpc` |
| `get_parent_terragrunt_dir()` | Absolute path of included parent | `/home/user/infra` |
| `get_original_terragrunt_dir()` | Original dir (before any includes) | Same as `get_terragrunt_dir()` usually |
| `get_terraform_commands_that_need_vars()` | Commands that accept -var | `["apply", "plan", "destroy", ...]` |
| `get_terraform_commands_that_need_input()` | Commands that accept -input | `["apply", "plan", ...]` |
| `read_terragrunt_config()` | Parse another terragrunt.hcl | Returns config object with `.locals`, `.inputs` |
| `get_env()` | Read environment variable | `get_env("AWS_REGION", "us-east-1")` |
| `run_cmd()` | Execute shell command | `run_cmd("aws", "sts", "get-caller-identity")` |
| `sops_decrypt_file()` | Decrypt SOPS-encrypted file | Integrates with Mozilla SOPS |

---

## 2.3 inputs Block

```hcl
# Inputs are passed to terraform as TF_VAR_* or terraform.tfvars
inputs = {
  # Static values
  environment = local.environment
  region      = local.region
  
  # From dependencies
  vpc_id      = dependency.vpc.outputs.vpc_id
  subnet_ids  = dependency.vpc.outputs.private_subnet_ids
  
  # Computed
  name_prefix = "${local.environment}-${local.region}"
  
  # Merged from parent (if using include with expose)
  tags = merge(
    include.root.inputs.common_tags,
    {
      Component = "database"
    }
  )
}
```

---

*Next: [Part 3 — Project Structure and Patterns](03-project-structure.md)*
