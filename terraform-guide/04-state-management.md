# Part 4: State Management

---

## 4.1 Remote Backends

### S3 Backend (AWS)

```hcl
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "production/network/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"    # State locking
    kms_key_id     = "arn:aws:kms:us-east-1:123456:key/abc-def"
  }
}
```

```hcl
# Bootstrap: Create the state bucket and lock table
resource "aws_s3_bucket" "terraform_state" {
  bucket = "mycompany-terraform-state"
  lifecycle { prevent_destroy = true }
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.terraform.arn
    }
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### Azure Backend

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "mycompanytfstate"
    container_name       = "tfstate"
    key                  = "production/network/terraform.tfstate"
    use_oidc             = true
  }
}
```

### GCS Backend

```hcl
terraform {
  backend "gcs" {
    bucket = "mycompany-terraform-state"
    prefix = "production/network"
  }
}
```

---

## 4.2 State Operations

### State List and Show

```bash
# List all resources in state
terraform state list

# Show details of a specific resource
terraform state show aws_instance.web
terraform state show 'aws_instance.web["app-1"]'

# Pull remote state to local file
terraform state pull > state.json
```

### State Move (Refactoring)

```bash
# Rename a resource (no destroy/recreate)
terraform state mv aws_instance.web aws_instance.application

# Move to a module
terraform state mv aws_instance.web module.compute.aws_instance.web

# Move between state files
terraform state mv -state-out=other.tfstate aws_instance.web aws_instance.web
```

### Moved Blocks (Terraform 1.1+ — Preferred)

```hcl
# Declare in configuration — Terraform handles state automatically
moved {
  from = aws_instance.web
  to   = aws_instance.application
}

moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}

moved {
  from = module.old_name
  to   = module.new_name
}
```

### Removed Blocks (Terraform 1.7+)

```hcl
# Remove from state without destroying the real resource
removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false    # Keep the real resource, just stop managing it
  }
}
```

### Import

```bash
# Import existing resource into state
terraform import aws_instance.web i-0abc123def456

# Import with for_each key
terraform import 'aws_instance.web["app-1"]' i-0abc123def456

# Import into module
terraform import module.vpc.aws_vpc.main vpc-0abc123
```

### Import Blocks (Terraform 1.5+)

```hcl
import {
  to = aws_instance.web
  id = "i-0abc123def456"
}

import {
  to = aws_s3_bucket.data
  id = "my-existing-bucket"
}
```

```bash
# Generate configuration from import
terraform plan -generate-config-out=generated.tf
```

### Taint and Replace

```bash
# Mark resource for recreation on next apply (deprecated)
terraform taint aws_instance.web

# Preferred: -replace flag
terraform plan -replace=aws_instance.web
terraform apply -replace=aws_instance.web
```

---

## 4.3 Workspaces

```bash
# List workspaces
terraform workspace list

# Create workspace
terraform workspace new staging
terraform workspace new production

# Switch workspace
terraform workspace select production

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete staging
```

```hcl
# Use workspace name in configuration
locals {
  environment = terraform.workspace
  
  config = {
    default = {
      instance_type  = "t3.small"
      instance_count = 1
    }
    staging = {
      instance_type  = "t3.medium"
      instance_count = 2
    }
    production = {
      instance_type  = "t3.large"
      instance_count = 3
    }
  }
  
  env_config = local.config[terraform.workspace]
}
```

**Workspace limitations**: Workspaces share the same backend configuration and code. For truly separate environments, use separate directories or Terragrunt.

---

## 4.4 State Security Best Practices

1. **Always use remote backend** — never local state in production.
2. **Enable encryption** at rest (S3 SSE-KMS, Azure encryption, GCS default encryption).
3. **Enable versioning** on the state bucket — allows recovery from corruption.
4. **Enable state locking** — prevents concurrent modifications (DynamoDB, Azure blob lease, GCS).
5. **Restrict access** — IAM policies limiting who can read/write state.
6. **Never commit** `terraform.tfstate` or `*.tfstate.backup` to Git.
7. **Use `sensitive` on variables** — hides values in plan output.
8. **Audit state access** — enable access logging on the state bucket.

---

*Next: [Part 5 — Modules](05-modules.md)*
