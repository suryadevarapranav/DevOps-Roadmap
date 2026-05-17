# Part 3: HCL Language Deep Dive

---

## 3.1 Type System

### Primitive Types

```hcl
variable "name"        { type = string }
variable "count"       { type = number }
variable "enabled"     { type = bool }
```

### Complex Types

```hcl
# List (ordered, same type)
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

# Set (unordered, unique, same type)
variable "security_group_ids" {
  type = set(string)
}

# Map (string keys, same value type)
variable "instance_types" {
  type = map(string)
  default = {
    development = "t3.small"
    staging     = "t3.medium"
    production  = "t3.large"
  }
}

# Tuple (ordered, different types)
variable "config_pair" {
  type = tuple([string, number, bool])
  default = ["web", 8080, true]
}

# Object (named attributes, different types)
variable "database" {
  type = object({
    engine         = string
    version        = string
    instance_class = string
    allocated_storage = number
    multi_az       = bool
    backup_retention = optional(number, 7)     # Optional with default
    tags           = optional(map(string), {})
  })
}

# Nested complex types
variable "services" {
  type = list(object({
    name     = string
    port     = number
    protocol = optional(string, "TCP")
    health_check = optional(object({
      path     = string
      interval = number
    }))
  }))
}
```

### any Type

```hcl
variable "tags" {
  type    = map(any)     # Accepts any value type in the map
  default = {}
}
```

---

## 3.2 Variables

### Declaration and Validation

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  nullable    = false
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "cidr_block" {
  type = string
  
  validation {
    condition     = can(cidrhost(var.cidr_block, 0))
    error_message = "Must be a valid CIDR block."
  }
}

variable "instance_count" {
  type = number
  
  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}
```

### Sensitive Variables

```hcl
variable "db_password" {
  type      = string
  sensitive = true     # Hidden in plan output and logs
}

output "db_connection_string" {
  value     = "postgresql://admin:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  sensitive = true
}
```

### Variable Precedence (Lowest to Highest)

```
1. Default values in variable declarations
2. terraform.tfvars file
3. *.auto.tfvars files (alphabetical order)
4. -var-file=... flag
5. -var="..." flag
6. TF_VAR_<name> environment variables
```

---

## 3.3 Locals

```hcl
locals {
  name_prefix = "${var.project}-${var.environment}"
  
  common_tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
    Team        = var.team
  }
  
  # Computed values
  is_production = var.environment == "prod"
  instance_type = local.is_production ? "t3.large" : "t3.small"
  
  # Complex transformations
  subnet_cidrs = {
    for idx, az in data.aws_availability_zones.available.names :
    az => cidrsubnet(var.vpc_cidr, 8, idx)
  }
  
  # Flatten nested structures
  ingress_rules = flatten([
    for service in var.services : [
      for port in service.ports : {
        description = "${service.name}-${port}"
        from_port   = port
        to_port     = port
        protocol    = "tcp"
        cidr_blocks = service.allowed_cidrs
      }
    ]
  ])
}
```

---

## 3.4 Expressions

### Conditional

```hcl
instance_type = var.environment == "prod" ? "t3.large" : "t3.small"
count         = var.create_bastion ? 1 : 0
```

### For Expressions

```hcl
# Transform list
upper_names = [for name in var.names : upper(name)]

# Filter list
prod_instances = [for i in var.instances : i if i.environment == "prod"]

# Transform to map
instance_map = { for i in var.instances : i.name => i.id }

# Nested for
all_ports = flatten([
  for service, config in var.services : [
    for port in config.ports : {
      service = service
      port    = port
    }
  ]
])

# Grouping (values are lists)
instances_by_az = { for i in aws_instance.web : i.availability_zone => i.id... }
```

### Splat Expressions

```hcl
# Get all IDs from a list of resources
instance_ids = aws_instance.web[*].id
private_ips  = aws_instance.web[*].private_ip
```

### String Templates

```hcl
# Interpolation
name = "web-${var.environment}-${count.index + 1}"

# Heredoc
user_data = <<-EOF
  #!/bin/bash
  echo "Hello from ${var.environment}"
  hostnamectl set-hostname ${var.hostname}
EOF

# Directive (for loops in strings)
config = <<-EOF
  %{ for server in var.servers }
  server ${server.name} ${server.ip}:${server.port}
  %{ endfor }
EOF
```

---

## 3.5 Built-in Functions

### String Functions

```hcl
format("web-%s-%02d", var.env, count.index + 1)     # "web-prod-01"
join(", ", var.names)                                 # "a, b, c"
split(",", "a,b,c")                                   # ["a", "b", "c"]
replace("hello-world", "-", "_")                      # "hello_world"
regex("^([a-z]+)-([0-9]+)$", "web-123")             # ["web", "123"]
trimprefix("helloworld", "hello")                     # "world"
lower("HELLO")                                        # "hello"
upper("hello")                                        # "HELLO"
substr("hello", 0, 3)                                 # "hel"
startswith("hello", "he")                             # true
endswith("hello.txt", ".txt")                         # true
```

### Numeric Functions

```hcl
min(5, 12, 3)           # 3
max(5, 12, 3)           # 12
ceil(4.3)               # 5
floor(4.7)              # 4
abs(-5)                 # 5
parseint("FF", 16)      # 255
pow(2, 10)              # 1024
```

### Collection Functions

```hcl
length(var.list)                               # List/map/string length
contains(var.list, "value")                    # Check membership
element(var.list, 2)                           # Index access (wraps)
index(var.list, "value")                       # Find index
lookup(var.map, "key", "default")              # Map lookup with default
merge(var.map1, var.map2)                      # Merge maps (last wins)
keys(var.map)                                  # Map keys
values(var.map)                                # Map values
zipmap(var.keys, var.values)                   # Create map from two lists
flatten([["a","b"],["c"]])                     # ["a","b","c"]
distinct(var.list)                             # Remove duplicates
sort(var.list)                                 # Sort strings
reverse(var.list)                              # Reverse list
slice(var.list, 0, 3)                          # Sublist
concat(var.list1, var.list2)                   # Concatenate lists
compact(["a", "", "b", null])                  # ["a", "b"] — remove empty/null
coalesce("", "hello", "world")                 # "hello" — first non-empty
coalescelist([], ["a"], ["b"])                 # ["a"] — first non-empty list
setintersection(var.set1, var.set2)            # Set intersection
setunion(var.set1, var.set2)                   # Set union
setsubtract(var.set1, var.set2)                # Set difference
one(var.list)                                  # Single element or null
```

### Type Conversion

```hcl
tostring(42)            # "42"
tonumber("42")          # 42
tobool("true")          # true
tolist(var.set)         # Set → List
toset(var.list)         # List → Set
tomap(var.object)       # Object → Map
nonsensitive(var.val)   # Remove sensitive marking
sensitive(local.val)    # Mark as sensitive
```

### Encoding / Hashing

```hcl
jsonencode(var.config)          # HCL → JSON string
jsondecode(var.json_string)     # JSON string → HCL
yamlencode(var.config)          # HCL → YAML string
yamldecode(var.yaml_string)     # YAML string → HCL
base64encode("hello")           # "aGVsbG8="
base64decode("aGVsbG8=")       # "hello"
sha256("hello")                 # SHA-256 hash
md5("hello")                    # MD5 hash (avoid for security)
uuid()                          # Generate random UUID
```

### IP Network Functions

```hcl
cidrhost("10.0.0.0/24", 5)           # "10.0.0.5"
cidrnetmask("10.0.0.0/24")           # "255.255.255.0"
cidrsubnet("10.0.0.0/16", 8, 1)      # "10.0.1.0/24"
cidrsubnets("10.0.0.0/16", 8, 8, 8)  # ["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24"]
```

### Filesystem Functions

```hcl
file("${path.module}/files/config.txt")              # Read file contents
fileexists("${path.module}/files/config.txt")         # Check if file exists
templatefile("${path.module}/templates/user_data.sh", {
  hostname = var.hostname
  packages = var.packages
})                                                     # Render template
fileset(path.module, "templates/*.tpl")               # Glob for files
filebase64("${path.module}/files/binary.zip")         # Base64-encode file
```

---

## 3.6 Meta-Arguments

### count

```hcl
resource "aws_instance" "web" {
  count = var.instance_count
  
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  
  tags = {
    Name = "web-${count.index + 1}"
  }
}

# Access: aws_instance.web[0], aws_instance.web[1], etc.
# All IDs: aws_instance.web[*].id
```

### for_each

```hcl
resource "aws_s3_bucket" "data" {
  for_each = toset(["logs", "backups", "artifacts"])
  
  bucket = "${var.project}-${each.value}-${var.environment}"
}

# With map
resource "aws_iam_user" "team" {
  for_each = {
    alice = { groups = ["developers", "admins"] }
    bob   = { groups = ["developers"] }
    carol = { groups = ["ops", "admins"] }
  }
  
  name = each.key
  tags = { groups = join(",", each.value.groups) }
}

# Access: aws_iam_user.team["alice"], aws_iam_user.team["bob"]
```

### count vs for_each

| Feature | count | for_each |
|---------|-------|----------|
| Identified by | Index (0, 1, 2...) | Key (string) |
| Reordering impact | Destroys/recreates all after removed index | Only affects the specific key |
| Use when | Simple scaling, conditional creation | Named resources, stable identity |

**Best practice**: Use `for_each` whenever possible. `count` should only be used for `count = var.enabled ? 1 : 0` patterns.

### depends_on

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  
  depends_on = [
    aws_iam_role_policy_attachment.web,
    aws_security_group_rule.allow_http,
  ]
}
```

### provider (Non-Default)

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "eu"
  region = "eu-west-1"
}

resource "aws_instance" "eu_web" {
  provider      = aws.eu
  ami           = "ami-eu-12345"
  instance_type = "t3.medium"
}
```

---

## 3.7 Dynamic Blocks

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  vpc_id      = aws_vpc.main.id
  
  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      description = ingress.value.description
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
  
  dynamic "egress" {
    for_each = var.egress_rules
    content {
      from_port   = egress.value.from_port
      to_port     = egress.value.to_port
      protocol    = egress.value.protocol
      cidr_blocks = egress.value.cidr_blocks
    }
  }
}
```

---

*Next: [Part 4 — State Management](04-state-management.md)*
