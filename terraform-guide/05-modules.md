# Part 5: Modules

---

## 5.1 Module Structure

```
modules/
└── vpc/
    ├── main.tf           # Resources
    ├── variables.tf      # Input variables
    ├── outputs.tf        # Output values
    ├── versions.tf       # Required providers
    ├── locals.tf         # Computed values
    ├── data.tf           # Data sources
    └── README.md         # Documentation
```

### Module Example: VPC

```hcl
# modules/vpc/variables.tf
variable "name" {
  description = "VPC name"
  type        = string
}

variable "cidr_block" {
  description = "VPC CIDR block"
  type        = string
  validation {
    condition     = can(cidrhost(var.cidr_block, 0))
    error_message = "Must be a valid CIDR block."
  }
}

variable "availability_zones" {
  description = "List of AZs"
  type        = list(string)
}

variable "enable_nat_gateway" {
  description = "Enable NAT gateway for private subnets"
  type        = bool
  default     = true
}

variable "single_nat_gateway" {
  description = "Use a single NAT gateway (cost saving for non-prod)"
  type        = bool
  default     = false
}

variable "tags" {
  description = "Additional tags"
  type        = map(string)
  default     = {}
}
```

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "this" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = merge(var.tags, {
    Name = var.name
  })
}

resource "aws_subnet" "public" {
  for_each = { for idx, az in var.availability_zones : az => idx }
  
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.cidr_block, 8, each.value)
  availability_zone = each.key
  
  map_public_ip_on_launch = true
  
  tags = merge(var.tags, {
    Name = "${var.name}-public-${each.key}"
    Tier = "public"
  })
}

resource "aws_subnet" "private" {
  for_each = { for idx, az in var.availability_zones : az => idx + length(var.availability_zones) }
  
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.cidr_block, 8, each.value)
  availability_zone = each.key
  
  tags = merge(var.tags, {
    Name = "${var.name}-private-${each.key}"
    Tier = "private"
  })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = merge(var.tags, { Name = "${var.name}-igw" })
}

resource "aws_eip" "nat" {
  for_each = var.enable_nat_gateway ? (
    var.single_nat_gateway ? { single = 0 } : { for az in var.availability_zones : az => az }
  ) : {}
  
  domain = "vpc"
  tags   = merge(var.tags, { Name = "${var.name}-nat-${each.key}" })
}

resource "aws_nat_gateway" "this" {
  for_each = aws_eip.nat
  
  allocation_id = each.value.id
  subnet_id     = aws_subnet.public[var.single_nat_gateway ? var.availability_zones[0] : each.key].id
  
  tags = merge(var.tags, { Name = "${var.name}-nat-${each.key}" })
}
```

```hcl
# modules/vpc/outputs.tf
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.this.id
}

output "vpc_cidr_block" {
  description = "VPC CIDR block"
  value       = aws_vpc.this.cidr_block
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = [for s in aws_subnet.public : s.id]
}

output "private_subnet_ids" {
  description = "Private subnet IDs"
  value       = [for s in aws_subnet.private : s.id]
}
```

### Using the Module

```hcl
module "vpc" {
  source = "./modules/vpc"
  
  name               = "production"
  cidr_block         = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  enable_nat_gateway = true
  single_nat_gateway = false
  
  tags = {
    Environment = "production"
    Team        = "platform"
  }
}

# Reference outputs
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_ids[0]
}
```

---

## 5.2 Module Sources

```hcl
# Local path
module "vpc" { source = "./modules/vpc" }

# Terraform Registry
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
}

# GitHub
module "vpc" { source = "github.com/myorg/terraform-aws-vpc?ref=v2.0.0" }

# Generic Git
module "vpc" { source = "git::https://git.example.com/modules/vpc.git?ref=v1.0.0" }

# S3 bucket
module "vpc" { source = "s3::https://s3-us-east-1.amazonaws.com/mybucket/vpc.zip" }
```

---

## 5.3 Module Composition

```hcl
# Root module composes child modules
module "network" {
  source = "./modules/network"
  
  vpc_cidr           = var.vpc_cidr
  availability_zones = var.availability_zones
}

module "database" {
  source = "./modules/database"
  
  vpc_id             = module.network.vpc_id
  subnet_ids         = module.network.private_subnet_ids
  security_group_ids = [module.network.database_sg_id]
}

module "application" {
  source = "./modules/application"
  
  vpc_id             = module.network.vpc_id
  subnet_ids         = module.network.private_subnet_ids
  database_endpoint  = module.database.endpoint
  lb_target_group    = module.network.web_target_group_arn
}
```

---

## 5.4 Module Best Practices

1. **Small, focused modules** — one module per logical component (VPC, ECS service, RDS, etc.).
2. **Expose everything useful** via outputs — callers shouldn't need to reach inside the module.
3. **Use `variable` validation** to catch errors early.
4. **Pin module versions** — always use `version = "~> X.Y"` for registry modules.
5. **Don't hardcode providers** — let the caller configure providers.
6. **Use `for_each` on modules** for creating multiple instances.
7. **Document** — README.md with usage examples.
8. **Test** — use `terraform test` or Terratest.

---

*Next: [Part 6 — Provider Deep Dives](06-providers.md)*
