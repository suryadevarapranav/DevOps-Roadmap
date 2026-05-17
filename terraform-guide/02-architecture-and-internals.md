# Part 2: Architecture and Internals

---

## 2.1 How Terraform Works

```
┌─────────────────────────────────────────────────────────┐
│                    Terraform CLI                         │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐   │
│  │ Config    │    │ State    │    │ Provider Plugins  │   │
│  │ Parser    │    │ Manager  │    │ (gRPC protocol)   │   │
│  │ (HCL)    │    │          │    │                    │   │
│  └────┬─────┘    └────┬─────┘    └────────┬───────────┘  │
│       │               │                   │              │
│  ┌────┴───────────────┴───────────────────┴───────────┐  │
│  │              Dependency Graph (DAG)                  │  │
│  │                                                      │  │
│  │  1. Build graph from configuration                   │  │
│  │  2. Walk graph in parallel (respecting dependencies) │  │
│  │  3. For each node: diff desired vs current state     │  │
│  │  4. Generate plan (create/update/delete actions)     │  │
│  │  5. Execute plan via provider API calls              │  │
│  │  6. Update state file                                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### The Plan/Apply Cycle

```
terraform plan:
  1. Read .tf files → build configuration model
  2. Read state file → current known state
  3. Refresh: query each provider for real-world state
  4. Diff: compare desired (config) vs actual (refreshed state)
  5. Generate execution plan: list of actions
  
terraform apply:
  1. Execute plan actions in dependency order
  2. Call provider CRUD APIs
  3. Update state file after each resource
  4. Report results
```

### Dependency Graph

Terraform builds a Directed Acyclic Graph (DAG) of all resources, automatically determining execution order based on references.

```hcl
# Terraform automatically knows:
# VPC must be created before Subnet
# Subnet must be created before Instance
# Security Group must be created before Instance

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id        # ← depends on VPC
  cidr_block = "10.0.1.0/24"
}

resource "aws_security_group" "web" {
  vpc_id = aws_vpc.main.id            # ← depends on VPC
}

resource "aws_instance" "web" {
  subnet_id              = aws_subnet.web.id           # ← depends on Subnet
  vpc_security_group_ids = [aws_security_group.web.id] # ← depends on SG
}
```

```bash
# Visualize the graph
terraform graph | dot -Tpng > graph.png
terraform graph -type=plan | dot -Tsvg > plan-graph.svg
```

### Provider Architecture

Providers are separate binaries that communicate with Terraform core via gRPC (Plugin Protocol v6).

```
Terraform Core ←──gRPC──→ Provider Plugin Binary
                           │
                           ├── GetProviderSchema()
                           ├── ValidateResourceConfig()
                           ├── PlanResourceChange()
                           ├── ApplyResourceChange()
                           ├── ReadResource()
                           ├── ImportResourceState()
                           └── ReadDataSource()
```

Providers are downloaded during `terraform init` and cached in `.terraform/providers/`.

---

## 2.2 State File

The state file is Terraform's record of what it has created. It maps configuration to real-world resources.

### State File Structure (JSON)

```json
{
  "version": 4,
  "terraform_version": "1.9.0",
  "serial": 42,
  "lineage": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "outputs": {
    "vpc_id": {
      "value": "vpc-0abc123def456",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "aws_vpc",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "schema_version": 1,
          "attributes": {
            "id": "vpc-0abc123def456",
            "cidr_block": "10.0.0.0/16",
            "tags": { "Name": "production" }
          }
        }
      ]
    }
  ]
}
```

### Why State Matters

1. **Maps config to reality**: Terraform knows that `aws_vpc.main` = `vpc-0abc123def456`.
2. **Tracks metadata**: Dependencies, provider info, schema versions.
3. **Performance**: Caches attribute values to avoid querying the API for every plan.
4. **Detects drift**: Compares cached state with refreshed real-world state.

### State Security Concerns

The state file contains **everything** — including sensitive values like database passwords, API keys, and private keys in plaintext. **Never** commit state files to Git.

---

## 2.3 Resource Lifecycle

```
Resource Lifecycle:
  
  Create:    Config exists, State doesn't    → provider.Create()
  Read:      Refresh real-world state        → provider.Read()
  Update:    Config differs from State       → provider.Update() (in-place)
  Delete:    State exists, Config removed    → provider.Delete()
  Replace:   Attribute change forces new     → provider.Delete() then Create()
             resource (ForceNew)                (or Create then Delete with
                                                create_before_destroy)
```

### Lifecycle Meta-Argument

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  
  lifecycle {
    create_before_destroy = true     # Create replacement before destroying old
    prevent_destroy       = true     # Prevent accidental deletion
    ignore_changes        = [tags]   # Ignore changes to specific attributes
    
    # Replace when expression changes (even if resource attributes don't)
    replace_triggered_by = [
      aws_ami.ubuntu.id
    ]
    
    # Precondition: must be true before applying
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "arm64"
      error_message = "AMI must be ARM64 architecture."
    }
    
    # Postcondition: must be true after applying
    postcondition {
      condition     = self.public_ip != ""
      error_message = "Instance must have a public IP."
    }
  }
}
```

---

## 2.4 Terraform Init Deep Dive

```bash
terraform init
```

What `init` does:
1. **Backend initialization**: Configures state storage (local, S3, etc.)
2. **Provider download**: Fetches provider plugins matching version constraints
3. **Module download**: Fetches referenced modules (registry, Git, local)
4. **Lock file**: Creates/updates `.terraform.lock.hcl` with exact provider versions and checksums

```hcl
# .terraform.lock.hcl (committed to Git — ensures reproducibility)
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.40.0"
  constraints = "~> 5.0"
  hashes = [
    "h1:ABCDEF...",
    "zh:123456...",
  ]
}
```

```bash
# Upgrade providers to latest matching constraints
terraform init -upgrade

# Reconfigure backend
terraform init -reconfigure

# Migrate state to new backend
terraform init -migrate-state
```

---

*Next: [Part 3 — HCL Language Deep Dive](03-hcl-language.md)*
