# Part 4: Advanced Features

---

## 4.1 Hooks

```hcl
terraform {
  source = "../../../../modules/ecs-service"
  
  before_hook "tflint" {
    commands = ["plan"]
    execute  = ["tflint", "--init"]
  }
  
  before_hook "checkov" {
    commands = ["plan"]
    execute  = ["checkov", "-d", "."]
  }
  
  after_hook "cleanup" {
    commands     = ["apply", "destroy"]
    execute      = ["rm", "-f", "plan.out"]
    run_on_error = true
  }
  
  after_hook "notify_slack" {
    commands     = ["apply"]
    execute      = ["bash", "-c", "curl -X POST -H 'Content-Type: application/json' -d '{\"text\":\"Applied: ${get_terragrunt_dir()}\"}' $SLACK_WEBHOOK_URL"]
    run_on_error = false
  }
  
  error_hook "on_error" {
    commands  = ["apply"]
    execute   = ["bash", "-c", "echo 'ERROR in ${get_terragrunt_dir()}' >> /tmp/terraform-errors.log"]
    on_errors = [".*"]
  }
}
```

---

## 4.2 SOPS Integration (Encrypted Secrets)

```yaml
# secrets.yaml (encrypted with Mozilla SOPS)
# sops --encrypt --kms arn:aws:kms:us-east-1:123456:key/abc secrets.yaml
db_password: ENC[AES256_GCM,data:xxx,tag:yyy,type:str]
api_key: ENC[AES256_GCM,data:zzz,tag:www,type:str]
sops:
    kms:
      - arn: arn:aws:kms:us-east-1:123456:key/abc
```

```hcl
# terragrunt.hcl
locals {
  secrets = yamldecode(sops_decrypt_file("${get_terragrunt_dir()}/secrets.yaml"))
}

inputs = {
  db_password = local.secrets.db_password
  api_key     = local.secrets.api_key
}
```

---

## 4.3 Feature Flags

```hcl
# env.hcl
locals {
  environment = "staging"
  features = {
    enable_monitoring = true
    enable_waf        = false
    enable_cdn        = false
  }
}
```

```hcl
# monitoring/terragrunt.hcl
locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
}

# Skip this module entirely if monitoring is disabled
skip = !local.env_vars.locals.features.enable_monitoring
```

---

## 4.4 Scaffold Command

```bash
# Generate terragrunt.hcl from a module (interactive prompts)
terragrunt scaffold github.com/myorg/modules//vpc

# From a catalog
terragrunt catalog github.com/myorg/modules
```

---

## 4.5 read_terragrunt_config Patterns

```hcl
# Read another terragrunt.hcl and merge its inputs
locals {
  base_config = read_terragrunt_config("${get_terragrunt_dir()}/../base/terragrunt.hcl")
}

inputs = merge(
  local.base_config.inputs,
  {
    additional_setting = "value"
  }
)
```

---

## 4.6 Conditional Module Sources

```hcl
locals {
  env_vars    = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  environment = local.env_vars.locals.environment
  
  # Use local modules in dev, versioned modules in prod
  module_source = local.environment == "development" ? (
    "${dirname(find_in_parent_folders())}/../modules/vpc"
  ) : (
    "git::git@github.com:myorg/modules.git//vpc?ref=v2.1.0"
  )
}

terraform {
  source = local.module_source
}
```

---

*Next: [Part 5 — Operations and Best Practices](05-operations.md)*
