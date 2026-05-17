# Part 3: Operations and Integration

---

## 3.1 Issue Management

### Issue Lifecycle

```
┌───────────┐    ┌───────────┐    ┌──────────────┐    ┌──────────┐
│  Created   │───►│  Open     │───►│  In Progress │───►│ Resolved │
│ (auto by   │    │ (triaged) │    │ (assigned)   │    │ (fixed)  │
│  scanner)  │    │           │    │              │    │          │
└───────────┘    └─────┬─────┘    └──────────────┘    └──────────┘
                       │
                       ▼
                 ┌───────────┐
                 │  Rejected │
                 │ (risk     │
                 │ accepted) │
                 └───────────┘
```

### Issue Severity Mapping

| Wiz Severity | CVSS Range | SLA (Recommended) | Typical Findings |
|-------------|-----------|-------------------|------------------|
| **Critical** | 9.0-10.0 | 24 hours | Publicly exposed + exploitable RCE, admin credentials exposed |
| **High** | 7.0-8.9 | 7 days | Privilege escalation, lateral movement paths |
| **Medium** | 4.0-6.9 | 30 days | Misconfigurations without direct attack path |
| **Low** | 0.1-3.9 | 90 days | Informational, best-practice deviations |
| **Informational** | 0 | No SLA | Visibility items, posture tracking |

### Issue Filtering and Queries

```
# Wiz Query Language examples (in the Issues view)

# Critical vulnerabilities with exploit available
severity = "CRITICAL" AND has_exploit = true AND status = "OPEN"

# Publicly exposed resources with high-severity issues
networkExposure = "INTERNET_FACING" AND severity IN ("CRITICAL", "HIGH")

# Container vulnerabilities in production
resourceType = "CONTAINER" AND
environment = "production" AND
severity = "CRITICAL"

# Issues by cloud account
cloudAccount.name = "prod-account-001" AND status = "OPEN"

# CIEM excessive permissions
category = "IDENTITY" AND
subcategory = "EXCESSIVE_PERMISSIONS" AND
severity IN ("CRITICAL", "HIGH")

# Data exposure risks
category = "DATA" AND
subcategory = "SENSITIVE_DATA_EXPOSURE"
```

---

## 3.2 Projects and Subscription Architecture

### Multi-Tenant Project Design

```
Wiz Organization
├── Project: Platform Engineering
│   ├── Subscription: AWS prod-platform (123456789012)
│   ├── Subscription: Azure prod-platform (sub-guid-1)
│   └── Scope: K8s namespaces matching "platform-*"
│
├── Project: Application Team Alpha
│   ├── Subscription: AWS prod-alpha (234567890123)
│   ├── Subscription: Azure prod-alpha (sub-guid-2)
│   └── Scope: K8s namespaces matching "alpha-*"
│
├── Project: Security Team
│   ├── Subscription: ALL (read-only cross-project)
│   └── Scope: Security-relevant findings only
│
└── Project: Compliance
    ├── Subscription: ALL
    └── Scope: Compliance framework findings
```

---

## 3.3 Automation and Orchestration

### Wiz CLI

```bash
# Authentication
wiz auth login --client-id $WIZ_CLIENT_ID --client-secret $WIZ_CLIENT_SECRET

# List issues
wiz issue list --severity CRITICAL --status OPEN --format json

# Get issue details
wiz issue get --id "issue-uuid" --format json

# IaC scanning
wiz iac scan --path ./terraform/ --format sarif --output results.sarif
wiz iac scan --path ./kubernetes/ --policy "Default IaC policy"

# Container image scanning
wiz docker scan --image myapp:latest --policy "Default vulnerabilities policy"
wiz docker tag --image myapp:latest --tag "scanned=true"

# CLI in CI/CD
wiz docker scan --image $IMAGE \
  --policy "CI/CD Vulnerability Policy" \
  --format json \
  --output scan-results.json \
  --fail-on "CRITICAL,HIGH"
```

### Terraform Provider

```hcl
terraform {
  required_providers {
    wiz = {
      source  = "tf-registry.app.wiz.io/wizsec/wiz"
      version = "~> 1.0"
    }
  }
}

provider "wiz" {
  client_id     = var.wiz_client_id
  client_secret = var.wiz_client_secret
}

# Create a project
resource "wiz_project" "platform" {
  name        = "Platform Engineering"
  description = "Cloud platform team resources"
  
  cloud_account_link {
    cloud_account_id = "aws-account-id"
    environment      = "PRODUCTION"
    shared           = false
  }
  
  kubernetes_cluster_link {
    kubernetes_cluster = "arn:aws:eks:us-east-1:123456789012:cluster/prod"
    namespaces         = ["platform-*"]
    environment        = "PRODUCTION"
  }
}

# Create automation rule
resource "wiz_automation_rule" "critical_vuln_jira" {
  name        = "Create Jira for Critical Vulns"
  description = "Auto-create Jira tickets for critical vulnerabilities"
  enabled     = true
  
  trigger_type = "CREATED"
  trigger_source = "ISSUES"
  
  filters = jsonencode({
    severity = ["CRITICAL"]
    status   = ["OPEN"]
    type     = ["VULNERABILITY"]
  })
  
  action_type = "JIRA"
  action_params = jsonencode({
    project_key  = "SEC"
    issue_type   = "Bug"
    priority     = "Highest"
    assignee     = "security-oncall"
  })
}

# Create custom security rule
resource "wiz_security_rule" "no_public_s3" {
  name        = "S3 Buckets Must Not Be Public"
  description = "Ensures no S3 bucket has public access enabled"
  severity    = "CRITICAL"
  enabled     = true
  
  target_native_types = ["aws_s3_bucket"]
  
  rego_code = <<-REGO
    package wiz
    
    default result = "pass"
    
    result = "fail" {
      input.PublicAccessBlockConfiguration.BlockPublicAcls == false
    }
    result = "fail" {
      input.PublicAccessBlockConfiguration.BlockPublicPolicy == false
    }
  REGO
}
```

### CI/CD Integration

```yaml
# GitHub Actions — Wiz IaC scanning
name: Wiz IaC Scan
on:
  pull_request:
    paths:
      - 'terraform/**'
      - 'kubernetes/**'

jobs:
  wiz-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Wiz IaC Scan
        uses: wizsec/wiz-iac-scan-action@v1
        with:
          wiz-client-id: ${{ secrets.WIZ_CLIENT_ID }}
          wiz-client-secret: ${{ secrets.WIZ_CLIENT_SECRET }}
          path: ./terraform
          policy: "Default IaC policy"
          fail-on: "CRITICAL,HIGH"
      
      - name: Wiz Container Scan
        uses: wizsec/wiz-docker-scan-action@v1
        with:
          wiz-client-id: ${{ secrets.WIZ_CLIENT_ID }}
          wiz-client-secret: ${{ secrets.WIZ_CLIENT_SECRET }}
          image: ${{ env.IMAGE_TAG }}
          policy: "CI/CD Vulnerability Policy"
          fail-on: "CRITICAL"
```

### GraphQL API

```graphql
# Query issues with filters
query GetCriticalIssues {
  issues(
    filterBy: {
      severity: [CRITICAL]
      status: [OPEN, IN_PROGRESS]
    }
    first: 100
    orderBy: { field: SEVERITY, direction: DESC }
  ) {
    nodes {
      id
      severity
      status
      title
      sourceRule {
        name
      }
      entity {
        name
        type
        cloudAccount {
          name
          cloudProvider
        }
      }
      firstDetectedAt
      dueAt
    }
    pageInfo {
      hasNextPage
      endCursor
    }
  }
}

# Get attack paths for a resource
query GetAttackPaths($resourceId: String!) {
  graphSearch(
    query: {
      type: [VIRTUAL_MACHINE]
      where: { id: { equals: [$resourceId] } }
    }
  ) {
    nodes {
      entities {
        name
        type
        attackPaths {
          severity
          steps {
            entity { name type }
            finding { title severity }
          }
        }
      }
    }
  }
}
```

---

## 3.4 Compliance Framework Mapping

### Supported Frameworks

| Framework | Coverage | Use Case |
|-----------|----------|----------|
| CIS Benchmarks | AWS, Azure, GCP, K8s | Technical hardening |
| SOC 2 Type II | Trust services criteria | SaaS compliance |
| PCI DSS 4.0 | Payment card requirements | Financial services |
| HIPAA | Health data protection | Healthcare |
| ISO 27001 | Information security | Enterprise certification |
| NIST 800-53 | Federal security controls | Government |
| NIST CSF | Cybersecurity framework | Risk management |
| GDPR | Data protection | EU operations |
| FedRAMP | Federal cloud authorization | US government |

### Compliance Reporting

```bash
# Export compliance report via API
curl -X POST "https://api.us1.app.wiz.io/graphql" \
  -H "Authorization: Bearer ${WIZ_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query { complianceFrameworks { nodes { name overallPassPercentage controlGroups { name passPercentage controls { name status findings { totalCount } } } } } }"
  }'
```

---

## 3.5 Wiz Defend (Runtime Protection)

### Sensor Architecture

```
┌─────────────── Kubernetes Node ─────────────────┐
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  Pod A   │  │  Pod B   │  │  Pod C   │      │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│       │              │              │             │
│  ┌────┴──────────────┴──────────────┴──────────┐ │
│  │         Wiz Runtime Sensor (DaemonSet)       │ │
│  │  - eBPF-based system call monitoring         │ │
│  │  - Network flow capture                      │ │
│  │  - File integrity monitoring                 │ │
│  │  - Process execution tracking                │ │
│  └──────────────────┬──────────────────────────┘ │
│                      │                            │
└──────────────────────┼────────────────────────────┘
                       │
              ┌────────▼────────┐
              │  Wiz Cloud      │
              │  (correlation   │
              │   with graph)   │
              └─────────────────┘
```

### Runtime Detection Rules

| Category | Detection | Response |
|----------|-----------|----------|
| **Crypto Mining** | Known miner binaries, CPU spike patterns | Alert + auto-kill |
| **Reverse Shell** | Outbound shell connections | Alert + block |
| **Privilege Escalation** | Container escape attempts, setuid abuse | Alert + block |
| **Lateral Movement** | Unexpected network connections, credential access | Alert |
| **Data Exfiltration** | Large outbound transfers, DNS tunneling | Alert |
| **Malware** | Known signatures, behavioral patterns | Alert + quarantine |

---

*This completes the Wiz Knowledge Base.*

*Return to [Index](00-index.md)*
