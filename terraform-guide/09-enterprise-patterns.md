# Part 9: Enterprise Patterns

---

## 9.1 Terraform Cloud / Enterprise

| Feature | Open Source | Cloud (Free) | Cloud (Plus) | Enterprise |
|---------|-----------|-------------|-------------|------------|
| Remote State | S3/GCS/Azure (DIY) | Yes | Yes | Yes |
| State Locking | DynamoDB (DIY) | Yes | Yes | Yes |
| Remote Execution | No | Yes | Yes | Yes |
| VCS Integration | No | Yes | Yes | Yes |
| Private Registry | No | Yes | Yes | Yes |
| Team Management | No | No | Yes | Yes |
| Sentinel Policies | No | No | Yes | Yes |
| Cost Estimation | No | No | Yes | Yes |
| Drift Detection | No | No | Yes | Yes |
| Audit Logging | No | No | No | Yes |
| SSO / SAML | No | No | No | Yes |
| Self-Hosted | N/A | No | No | Yes |

---

## 9.2 Workspace Strategy

### Per-Environment Workspaces

```
Workspace: production-network     → infrastructure/network/
Workspace: production-compute     → infrastructure/compute/
Workspace: production-database    → infrastructure/database/
Workspace: staging-network        → infrastructure/network/
Workspace: staging-compute        → infrastructure/compute/
```

### Repository Structure for Multi-Environment

```
infrastructure/
├── modules/                    # Shared modules
│   ├── vpc/
│   ├── ecs-service/
│   ├── rds/
│   └── eks/
├── environments/
│   ├── production/
│   │   ├── network/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   ├── backend.tf     # S3 key: prod/network/terraform.tfstate
│   │   │   └── terraform.tfvars
│   │   ├── compute/
│   │   ├── database/
│   │   └── monitoring/
│   ├── staging/
│   └── development/
└── global/                     # Shared resources (IAM, DNS, etc.)
    ├── iam/
    ├── route53/
    └── ecr/
```

### State File Segmentation

**Key principle**: Split state by blast radius and change frequency.

| Layer | Changes | Risk | Example State Key |
|-------|---------|------|-------------------|
| **Network** | Rarely | High (affects everything) | `prod/network/terraform.tfstate` |
| **Data stores** | Rarely | High (data loss risk) | `prod/database/terraform.tfstate` |
| **Compute** | Frequently | Medium | `prod/compute/terraform.tfstate` |
| **Application** | Very frequently | Low | `prod/app/terraform.tfstate` |

### Cross-State References

```hcl
# In compute/main.tf — read network state
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "mycompany-terraform-state"
    key    = "production/network/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "web" {
  subnet_id = data.terraform_remote_state.network.outputs.public_subnet_ids[0]
}
```

---

## 9.3 Team Workflow

### PR-Based Workflow (Recommended)

```
Developer → Feature Branch → PR → terraform plan (automated)
                                      │
                               Review plan output in PR comment
                                      │
                               Approve → Merge to main
                                      │
                               terraform apply (automated)
```

### Atlantis (Self-Hosted PR Automation)

```yaml
# atlantis.yaml (repo-level config)
version: 3
projects:
  - name: production-network
    dir: environments/production/network
    workspace: default
    autoplan:
      when_modified: ["*.tf", "*.tfvars", "../../../modules/vpc/**"]
      enabled: true
    apply_requirements: [approved, mergeable]
    
  - name: production-compute
    dir: environments/production/compute
    workspace: default
    autoplan:
      when_modified: ["*.tf", "*.tfvars", "../../../modules/ecs/**"]
      enabled: true
    apply_requirements: [approved, mergeable]
```

---

## 9.4 Cost Estimation

### Infracost

```bash
# Install and run
brew install infracost
infracost auth login

# Generate cost estimate
infracost breakdown --path=. --format=table

# Compare costs (before/after)
infracost diff --path=. --compare-to=infracost-base.json

# CI integration: comment on PR
infracost comment github --path=. \
  --github-token=$GITHUB_TOKEN \
  --repo=$GITHUB_REPOSITORY \
  --pull-request=$PR_NUMBER
```

---

## 9.5 Security Best Practices

1. **State encryption**: Enable at-rest encryption on state backend.
2. **State access control**: Restrict IAM policies for state bucket.
3. **Sensitive variables**: Mark all secrets as `sensitive = true`.
4. **No secrets in code**: Use `data` sources to fetch from Secrets Manager / Key Vault.
5. **Pin provider versions**: Prevent supply-chain attacks via malicious provider updates.
6. **Review `.terraform.lock.hcl`**: Committed to Git, ensures consistent provider hashes.
7. **Use OIDC auth** for CI/CD (GitHub Actions → AWS OIDC, no long-lived credentials).
8. **Policy as code**: Sentinel or OPA to enforce compliance.
9. **Audit trail**: Terraform Cloud audit logs or CI/CD pipeline logs.
10. **Separate apply credentials**: More restricted than plan credentials.

---

*Next: [Part 10 — Operations and Troubleshooting](10-operations.md)*
