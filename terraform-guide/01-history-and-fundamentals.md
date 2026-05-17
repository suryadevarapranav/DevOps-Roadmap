# Part 1: History and Fundamentals

---

## 1.1 History

### Origins

Terraform was created by **Mitchell Hashimoto** and **Armon Dadgar**, co-founders of HashiCorp. Before Terraform (released in 2014), infrastructure provisioning was either manual (ClickOps), scripted (bash/Python), or limited to single-cloud tools (CloudFormation for AWS, ARM templates for Azure). Hashimoto and Dadgar envisioned a single tool that could provision infrastructure across **any** provider — cloud, on-premises, or SaaS — using a declarative configuration language.

The core insight: infrastructure should be treated as **code** — versioned, reviewed, tested, and reproducible. Terraform wasn't the first IaC tool (Puppet, Chef, and Ansible existed), but it was the first to focus specifically on **provisioning** (creating/destroying infrastructure resources) rather than **configuration management** (installing software on existing servers).

### Timeline

| Year | Event |
|------|-------|
| **2012** | HashiCorp founded by Mitchell Hashimoto and Armon Dadgar. |
| **2014** | Terraform 0.1 released. HCL (HashiCorp Configuration Language). Initial AWS, DigitalOcean, Heroku providers. |
| **2015** | Terraform 0.6 — Remote state, import. Provider ecosystem grows rapidly. |
| **2016** | Terraform 0.7 — State environments (later workspaces). Terraform Enterprise announced. |
| **2017** | Terraform 0.10 — Provider/core split (separate binaries). Plugin protocol v4. |
| **2018** | Terraform 0.12 — **Major HCL2 rewrite**: first-class expressions, `for_each`, rich type system, generalized splat operator. Eliminated most "HCL workarounds." |
| **2019** | Terraform 0.13 — `depends_on` for modules, `count`/`for_each` on modules. Provider source addresses. |
| **2020** | Terraform 0.14 — Sensitive variable handling. Terraform Cloud free tier. |
| **2021** | Terraform 1.0 — **Stability guarantee**: backward-compatible within 1.x. State format frozen. Moved blocks. |
| **2022** | Terraform 1.3 — `moved` blocks, optional object attributes. Terraform Cloud adds drift detection. |
| **2023** | **BSL License change** (August): Terraform moves from MPL 2.0 to Business Source License. Community forks **OpenTofu** under Linux Foundation. Terraform 1.6 — native testing framework (`terraform test`). |
| **2024** | Terraform 1.7-1.9 — `removed` blocks, provider-defined functions, ephemeral resources. OpenTofu 1.7+ gains feature parity. IBM acquires HashiCorp for $6.4B. |
| **2025** | Terraform 1.10+. Post-IBM era. OpenTofu continues independent development. |

### The BSL/OpenTofu Split

In August 2023, HashiCorp changed Terraform's license from Mozilla Public License 2.0 (permissive open source) to Business Source License 1.1 (source-available, but restricts competing commercial use). This triggered:

- **OpenTofu**: A community fork under the Linux Foundation, maintaining MPL 2.0 licensing. Drop-in compatible with Terraform.
- **Enterprise impact**: Companies using Terraform wrappers, managed services, or competing products needed legal review.
- **Practical impact**: For end-users, functionally identical. For vendors building on Terraform, significant licensing implications.

### Terraform vs Alternatives

| Feature | Terraform | CloudFormation | Pulumi | Crossplane | Ansible |
|---------|-----------|---------------|--------|------------|---------|
| Language | HCL (declarative) | JSON/YAML | TypeScript/Python/Go | YAML (K8s CRDs) | YAML (imperative-ish) |
| Multi-cloud | Yes (core strength) | AWS only | Yes | Yes (K8s-native) | Yes (modules) |
| State Management | Explicit state file | Managed by AWS | Explicit state | K8s etcd (implicit) | Stateless |
| Plan/Preview | `terraform plan` | Change sets | `pulumi preview` | Reconciliation | `--check --diff` |
| Ecosystem | 4,000+ providers | AWS resources | Growing | K8s-native | 40,000+ modules |
| Learning Curve | Low-Medium | Low (if AWS-only) | Medium (requires programming) | Medium (requires K8s) | Low |
| Best For | Multi-cloud infra | AWS-native shops | Developers who prefer real languages | K8s-centric orgs | Config management |

---

## 1.2 Core Concepts

### Declarative Infrastructure

Terraform is **declarative**: you describe the desired end state, and Terraform figures out the actions needed to reach it.

```hcl
# You say: "I want a VPC with this CIDR block"
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = { Name = "production" }
}

# Terraform figures out:
# - If it doesn't exist: create it
# - If it exists but differs: update it (or replace it)
# - If it exists and matches: do nothing
```

### The Core Workflow

```
Write → Plan → Apply

1. Write:  Define resources in .tf files
2. Init:   Download providers and modules
3. Plan:   Preview changes (read current state, diff with desired)
4. Apply:  Execute changes (create, update, delete resources)
5. Destroy: Tear down all managed resources (optional)
```

```bash
terraform init      # Download providers, initialize backend
terraform plan      # Show execution plan
terraform apply     # Execute the plan
terraform destroy   # Destroy all resources
```

### Providers

Providers are plugins that interface with APIs. Each provider manages a specific set of resources.

```hcl
terraform {
  required_version = ">= 1.6.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
  
  default_tags {
    tags = {
      ManagedBy   = "terraform"
      Environment = var.environment
      Project     = var.project_name
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.azure_subscription_id
}
```

### Resources

The fundamental building block. Each resource block manages one infrastructure object.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.public.id
  
  vpc_security_group_ids = [aws_security_group.web.id]
  
  root_block_device {
    volume_size = 50
    volume_type = "gp3"
    encrypted   = true
  }
  
  tags = {
    Name = "web-server"
    Role = "webserver"
  }
}
```

### Data Sources

Read-only queries to fetch information from providers or existing infrastructure.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical
  
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-arm64/ubuntu-jammy-22.04-*"]
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}
```

### Variables and Outputs

```hcl
# variables.tf
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
  
  validation {
    condition     = contains(["development", "staging", "production"], var.environment)
    error_message = "Environment must be development, staging, or production."
  }
}

variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 1
}

# outputs.tf
output "instance_ids" {
  description = "EC2 instance IDs"
  value       = aws_instance.web[*].id
}

output "load_balancer_dns" {
  description = "DNS name of the load balancer"
  value       = aws_lb.web.dns_name
}
```

```bash
# Pass variables
terraform plan -var="environment=production" -var="instance_count=3"
terraform plan -var-file="production.tfvars"

# production.tfvars
environment    = "production"
instance_count = 3
```

---

## 1.3 File Structure

```
project/
├── main.tf           # Primary resource definitions
├── variables.tf      # Input variable declarations
├── outputs.tf        # Output value declarations
├── providers.tf      # Provider configuration
├── versions.tf       # Terraform and provider version constraints
├── terraform.tfvars  # Default variable values (not committed if contains secrets)
├── locals.tf         # Local value definitions
├── data.tf           # Data source definitions
├── backend.tf        # State backend configuration
└── modules/
    ├── vpc/
    ├── ecs/
    └── rds/
```

---

*Next: [Part 2 — Architecture and Internals](02-architecture-and-internals.md)*
