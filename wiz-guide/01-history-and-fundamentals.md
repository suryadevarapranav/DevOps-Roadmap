# Wiz: History and Fundamentals

## Table of Contents
1. [Company History and Founding](#company-history-and-founding)
2. [Founding Team Background](#founding-team-background)
3. [Market Disruption and Growth](#market-disruption-and-growth)
4. [Architectural Foundations](#architectural-foundations)
5. [Agentless Architecture Deep Dive](#agentless-architecture-deep-dive)
6. [Wiz vs Traditional CSPM Solutions](#wiz-vs-traditional-cspm-solutions)
7. [CNAPP Category Definition](#cnapp-category-definition)
8. [Deployment Model](#deployment-model)
9. [Multi-Cloud Support Architecture](#multi-cloud-support-architecture)

---

## Company History and Founding

### Origins (2020)
Wiz was founded in January 2020 by four former Microsoft executives who led the development of Microsoft Azure Security Center (now Microsoft Defender for Cloud). The founding team identified critical gaps in cloud security tooling that existing solutions failed to address:

- **Fragmentation:** Multiple point solutions (CSPM, CWPP, CIEM, vulnerability management) created operational silos
- **Agent fatigue:** Traditional security required deploying and maintaining agents across thousands of workloads
- **Context loss:** Security tools operated in isolation without understanding relationships between cloud resources
- **Alert overload:** High-fidelity signal detection was poor, leading to thousands of low-priority alerts

### The Microsoft Connection
The founding team's experience building Azure Security Center provided unique insights into cloud provider architecture and security primitives. They understood:

- Cloud provider API capabilities and limitations
- Native cloud disk scanning mechanisms
- Scale challenges at hyperscale cloud operations
- Customer pain points with agent-based security

This insider knowledge became Wiz's competitive moat, enabling them to build a solution that leveraged cloud-native capabilities rather than fighting against them.

### Stealth Phase (Jan 2020 - March 2020)
- Initial product conceptualization
- Seed funding of $100M led by Sequoia Capital and Index Ventures (largest-ever seed round for a cybersecurity startup at the time)
- Early customer design partnerships with Fortune 500 companies
- MVP development focusing on AWS support

---

## Founding Team Background

### Assaf Rappaport - CEO and Co-Founder
**Microsoft tenure:** Corporate VP, led Azure Security Center and Microsoft Threat Intelligence

**Pre-Microsoft:** 
- Israeli Defense Forces (IDF) Unit 8200 (elite intelligence unit)
- Founded Adallom (acquired by Microsoft for $320M in 2015, became Microsoft Cloud App Security)

**Key contributions to Wiz:**
- Product vision and CNAPP category creation
- Customer relationships and go-to-market strategy
- Fundraising and valuation milestones

### Ami Luttwak - CTO and Co-Founder
**Microsoft tenure:** Chief Technology Officer, Microsoft Cloud Security Group

**Pre-Microsoft:**
- Co-founded Adallom with Assaf Rappaport
- Led engineering for cloud access security broker (CASB) technology

**Key contributions to Wiz:**
- Wiz Security Graph architecture design
- Agentless scanning technology
- Graph database and relationship modeling

### Yinon Costica - VP Product and Co-Founder
**Microsoft tenure:** General Manager, Azure Security Center and Microsoft Defender for Cloud

**Pre-Microsoft:**
- Product management for security analytics

**Key contributions to Wiz:**
- Product roadmap and feature prioritization
- Security Graph query language design
- Customer feedback integration

### Roy Reznik - VP R&D and Co-Founder
**Microsoft tenure:** Senior Director of Engineering, Azure Security Center

**Pre-Microsoft:**
- Software engineering leadership roles
- IDF Unit 8200

**Key contributions to Wiz:**
- Engineering team scaling (0 to 500+ engineers)
- Multi-cloud connector architecture
- High-scale data processing pipelines

---

## Market Disruption and Growth

### Record-Breaking Milestones

#### Fastest to $100M ARR in SaaS History
- **Timeline:** 18 months from founding (March 2020 to September 2021)
- **Previous record holder:** Slack (24 months)
- **Factors enabling velocity:**
  - Team's existing relationships with Fortune 500 CISOs
  - Product-market fit from day one
  - Multi-cloud support from launch
  - Immediate value demonstration (findings within hours of deployment)

#### Growth Trajectory
```
2020 Q2: Product launch (6 months from founding)
2020 Q4: $20M ARR
2021 Q3: $100M ARR (fastest in SaaS history)
2022 Q2: $300M ARR
2023 Q1: $500M ARR
2024 Q1: $700M ARR (estimated)
2024 Q4: $900M ARR (estimated)
```

#### Funding History
```
Series A (March 2020): $100M led by Sequoia, Index
  Valuation: $500M post-money

Series B (December 2021): $250M led by Insight Partners, Sequoia
  Valuation: $6B post-money

Series C (October 2021): $250M led by Greenoaks, Salesforce Ventures
  Valuation: $6B post-money

Series D (March 2022): $300M led by Lightspeed, Index
  Valuation: $10B post-money

Series E (February 2024): $300M led by Andreessen Horowitz, Lightspeed
  Valuation: $12B post-money
```

#### Google Acquisition Attempt (2024)
- **Timeline:** July 2024
- **Proposed price:** $23-27B (reports varied)
- **Outcome:** Negotiations discontinued
- **Reasoning:** Wiz leadership opted for independence, IPO trajectory
- **Market impact:** Validated cloud security market size and Wiz's category leadership

### Customer Adoption Metrics
- 40% of Fortune 100 (as of 2024)
- 45% of Fortune 500 (as of 2024)
- Customers across 80+ countries
- Average deployment time: 2-4 hours for initial cloud account connection
- Average time to first findings: <1 hour

---

## Architectural Foundations

### Core Design Principles

#### 1. Agentless by Default
**Philosophy:** Security visibility should not require workload modification

**Implementation:**
- Read-only cloud API access for metadata collection
- Cloud-native disk scanning (AWS EBS snapshots, Azure Disk snapshots, GCP Persistent Disk snapshots)
- Runtime sensor as optional enhancement, not requirement

**Benefits:**
- Zero performance impact on production workloads
- No agent deployment or maintenance overhead
- Immediate visibility into unmanaged/shadow IT resources
- Works with ephemeral workloads (containers, serverless)

#### 2. Graph-First Architecture
**Philosophy:** Security context requires understanding relationships, not just individual findings

**Implementation:**
```
Graph Schema Example:

[VM Instance]
  ├─ HAS_VULNERABILITY → [CVE-2024-1234]
  ├─ HAS_IAM_ROLE → [IAM Role]
  │   └─ HAS_PERMISSION → [S3 Bucket Access]
  │       └─ CONTAINS → [Sensitive Data]
  ├─ EXPOSED_TO → [Internet Gateway]
  ├─ IN_SUBNET → [Public Subnet]
  └─ RUNS → [Container]
      └─ FROM_IMAGE → [Docker Image]
          └─ HAS_VULNERABILITY → [CVE-2024-5678]

Wiz Query:
"Find internet-exposed VMs with critical vulnerabilities that have access to S3 buckets containing PII"

Traditional CSPM Query:
"Find VMs with security group 0.0.0.0/0" 
"Find VMs with critical CVEs"
"Find IAM roles with S3 access"
"Find S3 buckets with PII"
[Manual correlation required]
```

**Technology Stack:**
- Neo4j-based graph database (rumored, not officially confirmed)
- Custom graph query language (Wiz Query Language - WQL)
- Real-time graph updates via event streams from cloud APIs

#### 3. Unified Data Model
**Philosophy:** Multi-cloud security requires a cloud-agnostic abstraction layer

**Implementation:**
```yaml
# AWS EC2 Instance mapped to Wiz Universal Model
wiz_resource:
  type: "VirtualMachine"
  id: "wiz://vm/aws/us-east-1/i-1234567890abcdef0"
  cloud_provider: "AWS"
  cloud_resource_type: "ec2:instance"
  region: "us-east-1"
  properties:
    name: "prod-web-01"
    operating_system: "Ubuntu 22.04"
    ip_addresses:
      private: ["10.0.1.50"]
      public: ["54.123.45.67"]
    network_exposure: "INTERNET"
    
# Azure VM mapped to same model
wiz_resource:
  type: "VirtualMachine"
  id: "wiz://vm/azure/eastus/vm-prod-web-01"
  cloud_provider: "Azure"
  cloud_resource_type: "Microsoft.Compute/virtualMachines"
  region: "eastus"
  properties:
    name: "prod-web-01"
    operating_system: "Ubuntu 22.04"
    ip_addresses:
      private: ["10.0.1.50"]
      public: ["52.234.56.78"]
    network_exposure: "INTERNET"
```

This enables queries like: `type=VirtualMachine AND networkExposure=INTERNET AND operatingSystem contains "Windows"` to work identically across AWS, Azure, GCP.

#### 4. SaaS-Only Delivery
**Philosophy:** Cloud security should be delivered via cloud

**Implementation:**
- Multi-tenant SaaS platform hosted in AWS (US, EU, APAC regions)
- No on-premises components
- API-driven architecture for all integrations
- GraphQL API for queries, REST API for integrations

**Infrastructure:**
```
Customer Cloud Accounts → Wiz Connectors (in customer accounts)
                          ↓ (read-only API calls)
                        Wiz Ingestion Layer
                          ↓
                        Wiz Security Graph
                          ↓
                        Wiz Analysis Engine
                          ↓
                        Wiz UI / API
                          ↓
                        Customer Users / Integrations
```

---

## Agentless Architecture Deep Dive

### How Agentless Scanning Works

#### Phase 1: Cloud Metadata Collection
**Frequency:** Continuous (real-time event streaming + periodic polling)

**Data Sources (AWS Example):**
```python
# AWS APIs Wiz Calls (read-only)
import boto3

# Compute metadata
ec2 = boto3.client('ec2')
instances = ec2.describe_instances()
amis = ec2.describe_images(Owners=['self'])
launch_templates = ec2.describe_launch_templates()

# Network configuration
security_groups = ec2.describe_security_groups()
network_acls = ec2.describe_network_acls()
vpc_endpoints = ec2.describe_vpc_endpoints()

# IAM configuration
iam = boto3.client('iam')
roles = iam.list_roles()
policies = iam.list_policies(Scope='All')
users = iam.list_users()

# Storage
s3 = boto3.client('s3')
buckets = s3.list_buckets()
for bucket in buckets:
    acl = s3.get_bucket_acl(Bucket=bucket['Name'])
    encryption = s3.get_bucket_encryption(Bucket=bucket['Name'])
    policy = s3.get_bucket_policy(Bucket=bucket['Name'])

# Container registries
ecr = boto3.client('ecr')
repositories = ecr.describe_repositories()

# Serverless
lambda_client = boto3.client('lambda')
functions = lambda_client.list_functions()

# Kubernetes (EKS)
eks = boto3.client('eks')
clusters = eks.list_clusters()
```

**Azure APIs:**
- Azure Resource Manager (ARM) REST API
- Azure Active Directory Graph API
- Azure Monitor APIs
- Azure Security Center APIs

**GCP APIs:**
- Cloud Asset Inventory API
- Compute Engine API
- IAM API
- GKE API
- Security Command Center API

#### Phase 2: Disk-Level Scanning (Vulnerability Detection)
**Process:**

1. **Snapshot Creation**
   ```bash
   # AWS Example (Wiz automates this)
   aws ec2 create-snapshot \
     --volume-id vol-1234567890abcdef0 \
     --description "Wiz security scan - automated"
     --tag-specifications 'ResourceType=snapshot,Tags=[{Key=WizScan,Value=true}]'
   ```

2. **Snapshot Attachment to Wiz Scanner Instance**
   ```bash
   # Wiz operates scanner VMs in customer accounts (optional) or Wiz-managed accounts
   aws ec2 attach-volume \
     --volume-id vol-snapshot-based \
     --instance-id i-wiz-scanner-instance \
     --device /dev/sdf
   ```

3. **File System Mounting**
   ```bash
   # Wiz scanner mounts snapshot read-only
   mount -o ro,noexec,nosuid /dev/sdf1 /mnt/scan
   ```

4. **Vulnerability Scanning**
   ```bash
   # Wiz scans:
   # - OS packages (dpkg, rpm, apk, etc.)
   # - Application dependencies (package.json, requirements.txt, pom.xml, etc.)
   # - Container images
   # - Binaries (PE, ELF analysis)
   
   # Example: Debian/Ubuntu package inventory
   dpkg-query -W -f='${Package} ${Version}\n' > /tmp/packages.txt
   
   # Wiz matches against vulnerability database
   # CVE-2024-1234: affects package openssh-server versions 1:8.0-1 to 1:8.2-4
   ```

5. **Secret Scanning**
   ```bash
   # Wiz scans for secrets in configuration files
   grep -r -E "AKIA[0-9A-Z]{16}" /mnt/scan/home/  # AWS access keys
   grep -r -E "AIzaSy[0-9A-Za-z_-]{33}" /mnt/scan/  # Google API keys
   grep -r -E "sk_live_[0-9a-zA-Z]{24}" /mnt/scan/  # Stripe API keys
   ```

6. **Snapshot Cleanup**
   ```bash
   # Automatic cleanup after scan
   umount /mnt/scan
   aws ec2 detach-volume --volume-id vol-snapshot-based
   aws ec2 delete-snapshot --snapshot-id snap-1234567890abcdef0
   ```

**Performance:**
- Scan duration: 2-15 minutes per VM (depends on disk size)
- Network impact: Minimal (only snapshot API calls)
- Compute impact: Zero on target workload (scanning happens on separate instance)
- Cost: Snapshot creation/deletion costs (typically <$0.05 per scan)

#### Phase 3: Container Image Scanning
**Registry Integration:**
```yaml
# Wiz connects to container registries
supported_registries:
  - AWS ECR
  - Azure Container Registry
  - Google Artifact Registry / GCR
  - Docker Hub
  - JFrog Artifactory
  - Harbor
  - Quay.io
  - GitHub Container Registry

# Image scanning process
1. Registry inventory via API
2. Image pull (or layer manifest analysis)
3. Layer-by-layer vulnerability scanning
4. Malware detection
5. Secret scanning
6. License compliance checking
```

**Example: ECR Scanning**
```bash
# Wiz automates this
aws ecr describe-images --repository-name my-app

# For each image:
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1.2.3

# Scan image layers
docker save my-app:v1.2.3 -o /tmp/image.tar
tar -xf /tmp/image.tar
# Analyze each layer's filesystem
```

#### Phase 4: Kubernetes Scanning
**Data Collection:**
```bash
# Wiz connects to Kubernetes API server via kubeconfig or service account

# Collect cluster configuration
kubectl get nodes -o json
kubectl get pods --all-namespaces -o json
kubectl get services --all-namespaces -o json
kubectl get networkpolicies --all-namespaces -o json
kubectl get rolebindings --all-namespaces -o json
kubectl get clusterrolebindings -o json

# Analyze RBAC
kubectl auth can-i --list --as=system:serviceaccount:default:my-service-account

# Image references from pod specs
kubectl get pods --all-namespaces -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}'
```

**Security Checks:**
- Privileged containers
- Host network/IPC/PID namespace usage
- Insecure capabilities
- Missing security contexts
- Admission controller gaps
- RBAC over-permissiveness

#### Phase 5: Serverless Scanning
**AWS Lambda Example:**
```python
import boto3
import zipfile
import tempfile

lambda_client = boto3.client('lambda')

# Get Lambda function code
response = lambda_client.get_function(FunctionName='my-function')
code_location = response['Code']['Location']  # Pre-signed S3 URL

# Download and scan
import requests
zip_data = requests.get(code_location).content

with tempfile.TemporaryDirectory() as tmpdir:
    with zipfile.ZipFile(io.BytesIO(zip_data)) as zf:
        zf.extractall(tmpdir)
    
    # Scan for vulnerabilities in dependencies
    # Python: requirements.txt
    # Node.js: package.json
    # .NET: *.csproj
    # Java: pom.xml / build.gradle
```

---

## Wiz vs Traditional CSPM Solutions

### Comparative Analysis

#### Prisma Cloud (Palo Alto Networks)
**Architecture:**
- Agent-based + agentless hybrid
- Defenders (agents) required for runtime protection
- Compute Console for container/serverless security

**Comparison:**

| Feature | Wiz | Prisma Cloud |
|---------|-----|--------------|
| Deployment Model | Pure SaaS | Hybrid (SaaS + on-prem console option) |
| Agent Requirement | Optional (Runtime Sensor) | Required for full features |
| Graph Database | Native | Limited (added later) |
| Multi-cloud Parity | Full parity across AWS/Azure/GCP | AWS strongest, Azure/GCP catching up |
| Container Scanning | Agentless + registry | Agent-based Defenders |
| Time to Value | <1 day | 1-2 weeks |
| Code Security | IaC + CSPM | Prisma Cloud Code Security (separate) |
| Attack Path Analysis | Core feature | Added in 2023 |
| Annual Cost (1000 VMs) | $150K-300K | $200K-400K |

**Wiz Advantages:**
- Faster deployment
- No agent management overhead
- Superior graph visualization
- Better UX/UI

**Prisma Cloud Advantages:**
- Runtime protection built-in (Wiz Runtime Sensor is newer)
- Web Application and API Security (WAAS)
- Deeper container runtime controls
- Network visibility via Defenders

#### Microsoft Defender for Cloud (formerly Azure Security Center)
**Architecture:**
- Log Analytics workspace based
- Azure Arc for multi-cloud
- Microsoft Defender agents

**Comparison:**

| Feature | Wiz | Defender for Cloud |
|---------|-----|--------------------|
| Best Cloud Support | All (equal) | Azure (native), AWS/GCP (via Arc) |
| Agent | Optional | Required for servers |
| CSPM Coverage | Excellent | Excellent (Azure), Good (AWS/GCP) |
| CIEM | Native | Via Entra Permissions Management (separate SKU) |
| Attack Paths | Native | Added 2023 |
| Pricing Model | Per-workload | Per-resource + multiple SKUs |
| Graph Query | Wiz Query Language | Kusto (KQL) + Azure Resource Graph |
| Integration | API-first | Azure-native, external requires work |

**Wiz Advantages:**
- True multi-cloud parity
- Unified CIEM/CSPM/CWPP licensing
- Better non-Azure coverage
- Simpler licensing

**Defender for Cloud Advantages:**
- Native Azure integration
- Microsoft 365 Defender integration
- Cost (if already in Microsoft ecosystem)
- Sentinel integration

#### AWS Security Hub
**Architecture:**
- AWS-native aggregation service
- Integrates findings from AWS services (GuardDuty, Inspector, Macie, IAM Access Analyzer)
- Custom findings via API

**Comparison:**

| Feature | Wiz | AWS Security Hub |
|---------|-----|------------------|
| Cloud Coverage | Multi-cloud | AWS only |
| Vulnerability Scanning | Agentless | Inspector (agent or agentless) |
| Attack Paths | Native | None |
| CIEM | Native | IAM Access Analyzer (basic) |
| Compliance Frameworks | 30+ | 10+ (AWS-focused) |
| Remediation | Auto-remediation workflows | EventBridge integrations |
| Cost | Per-workload | Per-finding ingestion |

**When to Use Security Hub:**
- AWS-only environment
- Already using AWS security services
- Budget-conscious (Security Hub is inexpensive)

**When to Use Wiz:**
- Multi-cloud or cloud-agnostic strategy
- Need attack path analysis
- Want unified security graph
- Require advanced CIEM

---

## CNAPP Category Definition

### What is CNAPP?

Cloud-Native Application Protection Platform (CNAPP) is a category coined by Gartner in 2021 to describe the consolidation of multiple cloud security tools into a unified platform.

**CNAPP Components:**
```
┌─────────────────────────────────────────────────────────────┐
│                        CNAPP Platform                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   CSPM   │  │   CWPP   │  │   CIEM   │  │   DSPM   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                               │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  IaC Scanning    │  │  Container Sec   │                │
│  └──────────────────┘  └──────────────────┘                │
│                                                               │
│  ┌─────────────────────────────────────────────┐            │
│  │      Security Graph / Attack Paths          │            │
│  └─────────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

**Component Definitions:**

1. **CSPM (Cloud Security Posture Management)**
   - Cloud resource misconfigurations
   - Compliance benchmarks (CIS, NIST, PCI-DSS)
   - Policy violations

2. **CWPP (Cloud Workload Protection Platform)**
   - Vulnerability management
   - Malware detection
   - Runtime protection
   - Network security

3. **CIEM (Cloud Infrastructure Entitlement Management)**
   - Over-permissioned identities
   - Privilege escalation paths
   - Unused permissions
   - Toxic combinations

4. **DSPM (Data Security Posture Management)**
   - Sensitive data discovery (PII, PHI, PCI)
   - Data access analysis
   - Data flow mapping
   - Encryption validation

### Wiz's CNAPP Approach

Wiz was architecturally designed as a CNAPP from day one, unlike competitors who bolted together acquired point solutions.

**Unified Architecture Benefits:**
- Single data model across all capabilities
- Correlated findings (e.g., vulnerable VM + internet exposure + access to PII = high risk)
- One agent (optional Runtime Sensor)
- Unified RBAC and projects
- Single pane of glass

**Contrast with Competitors:**
```
Palo Alto CNAPP (Prisma Cloud):
- Prisma Cloud (acquired RedLock 2018) - CSPM
- Twistlock (acquired 2019) - Container
- Bridgecrew (acquired 2021) - IaC
- Cider Security (acquired 2022) - Supply Chain

Result: Integration challenges, multiple consoles (historically), licensing complexity

Wiz CNAPP:
- All capabilities built on Security Graph from day 1
- Unified architecture
- Single console
- Simplified licensing
```

---

## Deployment Model

### SaaS-Only Architecture

**Wiz Regions:**
```
US Region: us1.wiz.io (AWS us-east-1 backed)
EU Region: eu1.wiz.io (AWS eu-west-1 backed)
APAC Region: apac1.wiz.io (AWS ap-southeast-2 backed)
Gov Region: gov.wiz.io (AWS GovCloud - FedRAMP authorized)
```

**Data Residency:**
- Customer chooses region during onboarding
- All customer data stays in chosen region
- Cross-region replication not supported
- Compliance: SOC 2 Type II, ISO 27001, FedRAMP Moderate (Gov)

### Customer Cloud Connector Architecture

**Deployment Options:**

#### Option 1: API-Only Connector (Recommended)
```
Customer AWS Account
  └─ IAM Role: WizConnectorRole
      ├─ Trust Relationship: Wiz AWS Account (197171649850)
      ├─ Permission Policy: ReadOnlyAccess + specific write permissions for snapshot creation
      └─ External ID: customer-specific-guid

Wiz SaaS → AssumeRole → Customer Account → API Calls
```

**IAM Role Policy (AWS Example):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "ec2:Get*",
        "ec2:List*",
        "iam:Get*",
        "iam:List*",
        "s3:GetBucket*",
        "s3:GetObject*",
        "s3:ListBucket",
        "lambda:List*",
        "lambda:Get*",
        "eks:Describe*",
        "eks:List*",
        "rds:Describe*",
        "elasticloadbalancing:Describe*",
        "cloudtrail:LookupEvents",
        "cloudtrail:GetEventSelectors"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSnapshot",
        "ec2:CreateSnapshots",
        "ec2:DeleteSnapshot",
        "ec2:CreateTags"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:CreateAction": ["CreateSnapshot", "CreateSnapshots"]
        }
      }
    }
  ]
}
```

**Azure Service Principal:**
```bash
az ad sp create-for-rbac --name WizConnector --role "Reader" --scopes /subscriptions/{subscription-id}

# Additional permissions for disk scanning
az role assignment create \
  --assignee {service-principal-id} \
  --role "Disk Snapshot Contributor" \
  --scope /subscriptions/{subscription-id}
```

**GCP Service Account:**
```bash
gcloud iam service-accounts create wiz-connector

gcloud projects add-iam-policy-binding {project-id} \
  --member="serviceAccount:wiz-connector@{project-id}.iam.gserviceaccount.com" \
  --role="roles/viewer"

gcloud projects add-iam-policy-binding {project-id} \
  --member="serviceAccount:wiz-connector@{project-id}.iam.gserviceaccount.com" \
  --role="roles/compute.storageAdmin"
```

#### Option 2: In-Account Scanner (For Environments Without Cross-Account Role Support)
```
Customer VPC
  └─ Private Subnet
      └─ Wiz Scanner VM (EC2 t3.large)
          ├─ Outbound HTTPS to Wiz SaaS (443)
          ├─ IAM Instance Profile: WizScannerRole
          └─ Security Group: Outbound only

Wiz SaaS → Commands → Scanner VM → Scans local account resources
```

**Network Requirements:**
- Outbound HTTPS (443) to `*.wiz.io`
- No inbound connectivity required
- Proxy support available

### Multi-Account / Multi-Subscription Deployment

**AWS Organizations Integration:**
```
Management Account
  └─ CloudFormation StackSet
      ├─ Deploy WizConnectorRole to all accounts
      ├─ Automatic new account provisioning via EventBridge
      └─ Centralized logging to S3

Wiz Terraform Example:
terraform {
  required_providers {
    wiz = {
      source = "AxtonGrams/wiz"
    }
  }
}

provider "wiz" {
  auth_client_id = var.wiz_client_id
  auth_client_secret = var.wiz_client_secret
  url = "https://api.us1.wiz.io"
}

resource "wiz_connector_aws" "org_accounts" {
  for_each = toset(data.aws_organizations_organization.org.accounts[*].id)
  
  name = "AWS-${each.value}"
  external_id = each.value
  role_arn = "arn:aws:iam::${each.value}:role/WizConnectorRole"
}
```

**Azure Management Group Integration:**
```powershell
# Deploy Wiz Service Principal across all subscriptions
$subscriptions = Get-AzSubscription

foreach ($sub in $subscriptions) {
    Set-AzContext -SubscriptionId $sub.Id
    
    New-AzRoleAssignment `
        -ObjectId <WizServicePrincipalObjectId> `
        -RoleDefinitionName "Reader" `
        -Scope "/subscriptions/$($sub.Id)"
}
```

---

## Multi-Cloud Support Architecture

### Cloud Parity Matrix

| Feature | AWS | Azure | GCP | OCI | Alibaba |
|---------|-----|-------|-----|-----|---------|
| CSPM | ✓ | ✓ | ✓ | ✓ | ✓ |
| Agentless VM Scanning | ✓ | ✓ | ✓ | ✓ | ✗ |
| Container Registry | ✓ | ✓ | ✓ | ✗ | ✗ |
| Kubernetes | ✓ (EKS) | ✓ (AKS) | ✓ (GKE) | ✓ (OKE) | ✗ |
| Serverless | ✓ (Lambda) | ✓ (Functions) | ✓ (Cloud Functions) | ✗ | ✗ |
| CIEM | ✓ | ✓ | ✓ | Limited | Limited |
| DSPM | ✓ | ✓ | ✓ | ✗ | ✗ |

### Cross-Cloud Scenarios

**Example: Multi-Cloud Attack Path**
```
[Internet] 
    ↓
[AWS ALB - Public]
    ↓
[AWS ECS Task - Has AWS IAM Role]
    ↓ (cross-cloud service account key)
[GCP Service Account Key in Container]
    ↓
[GCP Storage Bucket]
    ↓
[PII Data - 10M records]

Wiz Detection:
"Internet-exposed container with critical CVE contains GCP service account key with access to GCS bucket containing PII"

Risk Score: CRITICAL (99/100)
Toxic Combinations: 4
- Internet exposure
- Critical vulnerability
- Cross-cloud credential
- PII access
```

This cross-cloud detection is unique to Wiz's unified graph architecture.

---

## Summary

Wiz disrupted the cloud security market through:

1. **Technical Innovation:** Agentless architecture powered by graph database
2. **Category Creation:** Defined and led CNAPP category
3. **Execution Velocity:** Fastest SaaS growth ever (18 months to $100M ARR)
4. **Team Pedigree:** Ex-Microsoft Azure Security leadership
5. **Market Validation:** $12B valuation, 40% Fortune 100 adoption

The architectural decisions made in 2020 (agentless, graph-first, SaaS-only) proved prescient as cloud adoption accelerated and security teams demanded consolidation over point solutions.

---

**Next:** [Part 2 - Core Capabilities](02-core-capabilities.md)
