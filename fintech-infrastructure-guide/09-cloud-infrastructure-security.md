# Cloud Infrastructure, Security & DevSecOps

## 9.1 Cloud Adoption in Financial Services

### Regulatory Evolution

Financial regulators have evolved from skepticism to conditional acceptance of cloud computing. Key regulatory guidance includes:

**OCC Bulletin 2013-29** (Third-Party Relationships: Risk Management Guidance)
- Establishes risk management framework for cloud service providers
- Requires due diligence, contract terms, and ongoing monitoring
- Applies heightened standards to critical activities

**Federal Reserve SR 13-19** (Guidance on Managing Outsourcing Risk)
- Emphasizes board and senior management oversight
- Requires written agreements with clear service level expectations
- Mandates audit rights and regulatory examination access

**FFIEC Cloud Computing Guidance** (July 2012, updated 2020)
- Defines cloud deployment models (public, private, hybrid, community)
- Outlines risk considerations: security, compliance, concentration risk
- Requires vendor management and exit strategy planning

**European Banking Authority Guidelines** (EBA/GL/2019/02)
- Material outsourcing arrangements require risk assessment
- Registers of ICT third-party providers mandatory
- Cloud providers must allow full audit access

### Shared Responsibility Model

Cloud security operates under shared responsibility between provider and customer:

```
┌─────────────────────────────────────────────────────────────┐
│                     FINANCIAL INSTITUTION                   │
│                                                             │
│  • Data Classification & Handling                           │
│  • Application Security                                     │
│  • Identity & Access Management                             │
│  • Customer Data Protection                                 │
│  • Regulatory Compliance                                    │
│  • Security Configuration                                   │
│  • Network Controls (Security Groups, NACLs)                │
├─────────────────────────────────────────────────────────────┤
│                    SHARED RESPONSIBILITY                    │
│                                                             │
│  • Patch Management (varies by service model)               │
│  • Configuration Management                                 │
│  • Awareness & Training                                     │
├─────────────────────────────────────────────────────────────┤
│                     CLOUD PROVIDER                          │
│                                                             │
│  • Physical Security                                        │
│  • Infrastructure Hardware                                  │
│  • Network Infrastructure                                   │
│  • Virtualization Layer                                     │
│  • Service Availability                                     │
│  • Hypervisor Security                                      │
└─────────────────────────────────────────────────────────────┘
```

**Critical Misconceptions:**
- "Cloud provider handles compliance" - False. Compliance is always customer responsibility
- "Data is automatically encrypted" - Customer must enable and manage encryption
- "Cloud is automatically secure" - Misconfigurations are the leading cause of breaches
- "We can't audit cloud providers" - SOC 2 Type II, ISO 27001, and custom audits are available

### Multi-Cloud Strategies

Most Tier 1 banks operate multi-cloud architectures:

**Strategic Rationales:**
1. Vendor risk diversification
2. Best-of-breed service selection
3. Regulatory diversification (geographic data residency)
4. Acquisition integration
5. Avoid vendor lock-in

**Common Patterns:**

| Bank Tier | Primary Cloud | Secondary | Workload Distribution |
|-----------|---------------|-----------|----------------------|
| Tier 1 Global | AWS + Azure + GCP | On-prem | 40% / 30% / 10% / 20% |
| Tier 1 Regional | AWS + Azure | On-prem | 50% / 30% / 20% |
| Tier 2 | Single cloud + on-prem | - | 60% / 40% |
| Digital Banks | Cloud-native (single) | Multi-region | 95% / 5% |

**Multi-Cloud Challenges:**
- Disparate IAM models
- Network connectivity complexity
- Tooling fragmentation
- Skills gap multiplication
- Cost management across platforms
- Data gravity and egress costs

### Cloud Risk Assessment Framework

Financial institutions should assess cloud risks across multiple dimensions:

```
Risk Domain              Assessment Criteria                 Mitigation
────────────────────────────────────────────────────────────────────────
Data Security           • Encryption at rest/transit         • BYOK/HYOK
                        • Key management ownership           • HSM integration
                        • Data residency controls            • Regional deployment

Access Control          • Identity federation               • MFA enforcement
                        • Privileged access                 • PAM solutions
                        • API security                      • Zero Trust

Availability            • SLA guarantees                    • Multi-region
                        • Provider track record             • Chaos engineering
                        • Redundancy architecture           • Active-active

Compliance              • Audit rights                      • Continuous monitoring
                        • Regulatory alignment              • Policy as Code
                        • Evidence collection               • Automated reporting

Vendor Concentration    • Provider market share             • Multi-cloud
                        • Service dependencies              • Abstraction layers
                        • Exit complexity                   • Portability design

Operational             • Configuration management          • GitOps
                        • Change control                    • Immutable infra
                        • Incident response                 • Runbook automation
```

### Major Bank Cloud Adoption Timeline

**2012-2014: Early Experimenters**
- Capital One begins AWS migration (development workloads)
- Goldman Sachs starts private cloud buildout

**2015-2017: Measured Adoption**
- Capital One commits to public cloud exit from data centers
- JPMC announces $10.8B tech investment including cloud
- Commonwealth Bank of Australia selects AWS

**2018-2020: Mainstream Acceptance**
- Goldman Sachs partners with AWS, Azure (2019)
- HSBC announces cloud-first strategy (2019)
- Citi commits to public cloud for 60% of workloads by 2023
- DBS Bank (Singapore) achieves 50% cloud migration (2020)

**2021-2023: Cloud-Native Transformation**
- JPMC moves 30% of applications to cloud (2021)
- BNY Mellon multi-cloud partnership (AWS, Azure, GCP)
- Deutsche Bank commits to GCP for retail and corporate banking
- Wells Fargo accelerates cloud migration post-asset cap lift

**2024-Present: Production Critical Systems**
- Core banking systems migrating to cloud
- Real-time payment systems on cloud infrastructure
- AI/ML workloads predominantly cloud-based

**Lessons Learned:**
1. Lift-and-shift is expensive; re-architect for cloud
2. Cultural transformation harder than technical migration
3. Skills development is critical path
4. Regulatory engagement early prevents delays
5. Start with lower-risk workloads, build confidence

### Financial Services Cloud Offerings

**AWS Financial Services**
- AWS FS Cloud: Pre-configured landing zone
- Compliance Accelerators: PCI-DSS, SOC, GDPR blueprints
- Dedicated FS Solutions Architects
- Services: Amazon Quantum Ledger Database (QLDB), Amazon Managed Blockchain
- Customers: Capital One, Fannie Mae, Nationwide, AIG

**Microsoft Azure for Financial Services**
- Azure Financial Services Cloud
- Confidential Computing for sensitive workloads
- Compliance Manager with FS templates
- Open banking APIs and Dynamics 365 integration
- Customers: HSBC, London Stock Exchange, NASDAQ

**Google Cloud for Financial Services**
- Anti-Money Laundering AI
- Risk and Compliance Analytics
- Payments infrastructure (partnership with Visa)
- BigQuery for financial data analytics
- Customers: Deutsche Bank, PayPal, HSBC

**Specialized Providers:**
- IBM Cloud for Financial Services: Built on secure compliance framework
- Oracle Cloud Infrastructure: Core banking (Oracle FLEXCUBE, Temenos)
- Alibaba Cloud: Asia-Pacific financial services

---

## 9.2 Cloud Architecture for Financial Workloads

### Landing Zone Design

A landing zone is the foundational multi-account/subscription environment for cloud workloads.

**AWS Control Tower Landing Zone:**

```
Organization Root
│
├── Security OU
│   ├── Security Tooling Account (GuardDuty, Security Hub, Config)
│   ├── Log Archive Account (Immutable S3 logging)
│   └── Audit Account (Read-only access for auditors)
│
├── Infrastructure OU
│   ├── Shared Services Account (AD, DNS, monitoring)
│   ├── Network Account (Transit Gateway, Direct Connect)
│   └── Backup Account (Centralized AWS Backup)
│
├── Workloads OU
│   ├── Production OU
│   │   ├── Prod-Payments Account
│   │   ├── Prod-Lending Account
│   │   └── Prod-Core-Banking Account
│   │
│   ├── Non-Production OU
│   │   ├── Dev-Shared Account
│   │   ├── Test-Shared Account
│   │   └── UAT-Payments Account
│   │
│   └── Sandbox OU
│       └── Developer Sandbox Accounts (auto-provisioned)
│
└── Suspended OU (Decommissioned accounts)
```

**Service Control Policies (SCPs) at OU Level:**
- Prevent IAM policy changes in Production OU
- Restrict instance types (only approved)
- Enforce encryption (deny unencrypted S3, EBS)
- Geo-restrictions (prevent deployment outside allowed regions)
- Prevent security service disabling (GuardDuty, Config, CloudTrail)

**Azure Financial Services Landing Zone:**

```
Management Groups
│
├── Platform
│   ├── Management (Log Analytics, Automation)
│   ├── Identity (Azure AD DS)
│   ├── Connectivity (Hub VNet, ExpressRoute)
│   └── Security (Sentinel, Defender for Cloud)
│
└── Landing Zones
    ├── Corp (internal apps)
    │   ├── Production
    │   ├── UAT
    │   └── Development
    │
    └── Online (external-facing)
        ├── Production-Payments
        ├── Production-Digital-Banking
        └── Non-Production
```

**Design Principles:**
1. Account/subscription per environment per application (blast radius)
2. Centralized logging (immutable, cross-region replication)
3. Centralized security tooling with cross-account access
4. Network isolation with hub-and-spoke
5. Automated account provisioning via IaC
6. Guardrails via policy (preventive + detective)

### Network Architecture

**Hub-and-Spoke with Transit Gateway (AWS):**

```
                    ┌──────────────────────┐
                    │   On-Premises DC     │
                    │   10.0.0.0/8         │
                    └──────────┬───────────┘
                               │
                        Direct Connect
                               │
                    ┌──────────▼───────────┐
                    │   Transit Gateway    │
                    │   (Multi-region)     │
                    └─┬─────┬─────┬───┬───┘
                      │     │     │   │
        ┌─────────────┘     │     │   └─────────────┐
        │                   │     │                 │
   ┌────▼─────┐      ┌─────▼──┐  │         ┌───────▼────┐
   │  Shared  │      │Network │  │         │   Prod     │
   │ Services │      │Security│  │         │  Payments  │
   │   VPC    │      │  VPC   │  │         │    VPC     │
   │          │      │        │  │         │            │
   │  - AD    │      │ - NGFW │  │         │ 100.64.1.0 │
   │  - DNS   │      │ - IDS  │  │         │    /16     │
   │  - Tools │      │ - Proxy│  │         │            │
   └──────────┘      └────────┘  │         └────────────┘
                                  │
                         ┌────────▼────────┐
                         │   Prod Core     │
                         │   Banking VPC   │
                         │                 │
                         │  100.64.10.0/16 │
                         └─────────────────┘
```

**VPC Design for Regulated Workloads:**

```
Production VPC (100.64.0.0/16)
│
├── Public Subnets (100.64.0.0/20) - 3 AZs
│   └── NAT Gateways, Load Balancers (internet-facing)
│
├── Private Application Subnets (100.64.16.0/20) - 3 AZs
│   └── Application servers, containers
│
├── Private Data Subnets (100.64.32.0/20) - 3 AZs
│   └── Databases, caching layers (no internet route)
│
└── Management Subnets (100.64.48.0/24) - 3 AZs
    └── Bastion hosts, monitoring agents
```

**Subnet Design Principles:**
- Multi-AZ for all tiers (minimum 3 AZs)
- Data tier has no route to internet (even via NAT)
- Separate subnets per function for micro-segmentation
- /20 or larger for application tiers (future growth)
- Reserved IP space for on-premises integration

**Network Security Groups (Layered Defense):**

```
Layer 1: Edge Protection
├── AWS WAF on CloudFront/ALB
├── AWS Shield Advanced (DDoS)
└── Route 53 Resolver DNS Firewall

Layer 2: Perimeter
├── Network Firewall (stateful inspection)
├── VPC Flow Logs → Security Lake
└── NACLs (subnet-level deny rules)

Layer 3: Workload Protection
├── Security Groups (stateful, least privilege)
├── PrivateLink for AWS service access
└── Endpoint policies

Layer 4: Application
├── mTLS between services
├── API Gateway with WAF
└── Service mesh (Istio, App Mesh)
```

### Private Connectivity

**AWS Direct Connect Architecture:**

```
On-Premises                       AWS
─────────────                    ─────
                                        
Corporate DC ─────► Direct       ┌──► VGW (Virtual Private Gateway)
              │    Connect       │    - Legacy VPN attachment
    10Gbps x2 │    Location     ─┤
    (LACP)    │                  │
              └────►              └──► Direct Connect Gateway
                                      │
                                      ├──► Transit Gateway (us-east-1)
                                      ├──► Transit Gateway (eu-west-1)
                                      └──► Transit Gateway (ap-southeast-1)
                                      
Redundancy: Dual DX connections, different facilities
Encryption: MACsec Layer 2 encryption + IPsec over DX (Layer 3)
```

**Connection Comparison:**

| Connectivity Type | Latency | Bandwidth | Encryption | Use Case |
|-------------------|---------|-----------|------------|----------|
| Direct Connect | 5-15ms | 1-100 Gbps | MACsec/IPsec | Production, bulk data |
| VPN over Internet | 20-100ms | Up to 1.25 Gbps/tunnel | IPsec | DR, non-critical |
| AWS Transit Gateway VPN | 10-50ms | 50 Gbps (ECMP) | IPsec | Multi-region hybrid |
| PrivateLink | <5ms (intra-region) | 100 Gbps | TLS | Service-to-service |

### Multi-Region Architecture

**Active-Active for Payment Processing:**

```
                        ┌─────────────────┐
                        │  Route 53 GLB   │
                        │ Health Checks   │
                        └───┬─────────┬───┘
                            │         │
                    ┌───────┘         └───────┐
                    │                         │
            ┌───────▼────────┐        ┌───────▼────────┐
            │   us-east-1    │        │   eu-west-1    │
            │   Primary      │◄──────►│   Secondary    │
            │                │        │                │
            │ - ALB          │  DDB   │ - ALB          │
            │ - ECS/EKS      │ Global │ - ECS/EKS      │
            │ - Aurora Global│ Tables │ - Aurora Global│
            │   (write)      │        │   (write)      │
            │ - ElastiCache  │        │ - ElastiCache  │
            └────────────────┘        └────────────────┘
            
Data Replication:
- Aurora Global: <1 sec replication lag
- DynamoDB Global Tables: Typically <1 sec
- S3 Cross-Region Replication: Near real-time
- Application-level conflict resolution required
```

**RPO/RTO by Region Strategy:**

| Strategy | RPO | RTO | Cost | Complexity |
|----------|-----|-----|------|------------|
| Backup & Restore | Hours | 4-12 hours | $ | Low |
| Pilot Light | Minutes | 1-2 hours | $$ | Medium |
| Warm Standby | Seconds | 10-30 min | $$$ | Medium-High |
| Active-Active | Zero | Seconds | $$$$ | High |

---

## 9.3 Identity and Access Management

### IAM Architecture for Financial Services

**Federated Identity Model:**

```
┌──────────────────────────────────────────────────────────────┐
│                   Corporate Identity Provider                │
│              (Azure AD / Okta / Ping Federate)               │
│                                                              │
│  User Attributes:                                            │
│  - EmployeeID, Department, CostCenter                        │
│  - DataClassificationLevel (Confidential, Restricted)        │
│  - JobFunction (Developer, DBA, Auditor)                     │
└────────────┬──────────────────────────────┬──────────────────┘
             │ SAML 2.0                     │ OIDC
             │                              │
    ┌────────▼────────┐          ┌─────────▼──────────┐
    │  AWS IAM IdP    │          │ Azure AD Connect   │
    │  Trust Policy   │          │ Conditional Access │
    └────────┬────────┘          └─────────┬──────────┘
             │                              │
    ┌────────▼────────┐          ┌─────────▼──────────┐
    │  IAM Role       │          │ Azure RBAC Role    │
    │  Assumption     │          │ Assignment         │
    │  (STS)          │          │                    │
    └────────┬────────┘          └─────────┬──────────┘
             │                              │
    ┌────────▼────────┐          ┌─────────▼──────────┐
    │ Session Token   │          │ Access Token       │
    │ (1-12 hours)    │          │ (1 hour default)   │
    └─────────────────┘          └────────────────────┘
```

**Zero Trust Principles:**
1. Verify explicitly (every request authenticated & authorized)
2. Least privilege access (JIT, JEA - Just Enough Admin)
3. Assume breach (segment access, verify end-to-end)

### Privileged Access Management

**PAM Architecture:**

```
┌─────────────────────────────────────────────────────────┐
│             PAM Solution (CyberArk, BeyondTrust)        │
│                                                         │
│  Capabilities:                                          │
│  - Password vaulting & rotation                         │
│  - Session recording & monitoring                       │
│  - Break-glass access workflows                         │
│  - Privileged session analytics                         │
└────────────┬──────────────────┬────────────────────────┘
             │                  │
    ┌────────▼────────┐  ┌──────▼──────┐
    │  AWS SSM        │  │ Azure JIT   │
    │  Session Mgr    │  │ VM Access   │
    └────────┬────────┘  └──────┬──────┘
             │                  │
    ┌────────▼──────────────────▼────────┐
    │     Production Infrastructure       │
    │  (No standing admin privileges)     │
    └─────────────────────────────────────┘
```

**Just-In-Time Access Pattern:**

1. **Request:** User requests elevated privilege via ServiceNow/JIRA
2. **Approval:** Manager + Security approves (automated for low-risk)
3. **Provision:** Time-bound role assigned (1-8 hours)
4. **Monitor:** All actions logged (CloudTrail, Azure Activity Log)
5. **Revoke:** Automatic removal at expiration
6. **Audit:** Quarterly review of access patterns

**Implementation (AWS):**

```yaml
# Lambda function grants temporary IAM role
# Triggered by approved ServiceNow ticket

def grant_access(user_id, role_arn, duration):
    # Add user to temporary IAM group
    iam.add_user_to_group(
        UserName=user_id,
        GroupName='temporary-privileged-access'
    )
    
    # Schedule removal via EventBridge
    scheduler.create_schedule(
        Name=f'revoke-{user_id}-{timestamp}',
        ScheduleExpression=f'at({expiry_time})',
        Target={'Arn': revoke_lambda_arn}
    )
    
    # Alert SOC of privilege escalation
    sns.publish(
        Topic='privileged-access-monitoring',
        Message=f'{user_id} granted {role_arn} until {expiry_time}'
    )
```

### Service Account Management

**Best Practices:**

| Principle | Implementation | Audit Requirement |
|-----------|----------------|-------------------|
| No long-lived credentials | IAM Roles, Workload Identity | Quarterly scan |
| Automatic rotation | AWS Secrets Manager, Azure Key Vault | 90-day max |
| Scope to minimum | Resource-based policies | Annual review |
| Tag ownership | CostCenter, Owner tags mandatory | Orphan detection |
| Centralized inventory | CMDB integration | Real-time sync |

**Service Account Lifecycle:**

```
Create → Approve → Provision → Monitor → Rotate → Decommission
  │         │          │          │         │          │
  │         │          │          │         │          └─► Remove after
  │         │          │          │         │              90 days unused
  │         │          │          │         │
  │         │          │          │         └─► Auto-rotate 90 days
  │         │          │          │
  │         │          │          └─► Anomaly detection (Macie, Sentinel)
  │         │          │
  │         │          └─► Terraform/CloudFormation provisioning
  │         │
  │         └─► Security & App owner sign-off
  │
  └─► IaC repository pull request
```

### Role-Based vs. Attribute-Based Access Control

**RBAC (Traditional):**
- User → Role → Permissions
- Static assignments
- Role explosion problem (hundreds of roles)

**ABAC (Modern Financial Services):**

```
Policy Decision: ALLOW if ALL conditions met

User Attributes:
- Department == "Trading"
- ClearanceLevel >= "Secret"
- EmploymentStatus == "Active"

Resource Attributes:
- DataClassification == "Internal"
- Compliance == "PCI-DSS"
- Region IN ["us-east-1", "us-west-2"]

Environment Attributes:
- Time BETWEEN 06:00 AND 20:00 EST
- SourceIP IN CorporateIPRange
- MFAAuthenticated == TRUE

Action:
- READ allowed
- WRITE denied (requires elevated clearance)
```

**AWS ABAC Example:**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::financial-data/*",
    "Condition": {
      "StringEquals": {
        "s3:ExistingObjectTag/DataClassification": "${aws:PrincipalTag/MaxDataClassification}",
        "s3:ExistingObjectTag/CostCenter": "${aws:PrincipalTag/CostCenter}"
      },
      "IpAddress": {
        "aws:SourceIp": ["10.0.0.0/8", "100.64.0.0/16"]
      },
      "Bool": {
        "aws:MultiFactorAuthPresent": "true"
      }
    }
  }]
}
```

### Break-Glass Procedures

**Emergency Access Protocol:**

```
┌─────────────────────────────────────────────────────────────┐
│                     BREAK-GLASS SCENARIO                    │
│  Critical system down, normal access unavailable            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Physical Safe   │
                    │ Contains:       │
                    │ - Root password │
                    │ - Break-glass   │
                    │   account creds │
                    └────────┬────────┘
                             │
                    Two-person integrity
                    (Manager + Infra Lead)
                             │
                             ▼
                    ┌─────────────────┐
                    │ Access Granted  │
                    │ + Auto-alerts:  │
                    │   - CISO        │
                    │   - CTO         │
                    │   - SOC         │
                    │   - Audit       │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Session Record  │
                    │ - Video capture │
                    │ - Command log   │
                    │ - Justification │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Post-Incident   │
                    │ - Rotate creds  │
                    │ - Review access │
                    │ - Update docs   │
                    └─────────────────┘
```

**Break-Glass Account Configuration:**

- Stored in physical safe, dual control
- Separate from normal IAM identity source
- Cannot be federated (local account only)
- MFA required (hardware token, not app)
- All actions trigger real-time alerts
- Session recording mandatory
- 24-hour post-incident review required
- Credentials rotated after each use

---

## 9.4 Data Security and Encryption

### Encryption at Rest

**Key Management Hierarchy:**

```
                    ┌──────────────────────┐
                    │   Master Key (HSM)   │
                    │   Rotated annually   │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │ Customer Master Key  │
                    │   (CMK) in KMS       │
                    │  Multi-region key    │
                    └─┬──────────────────┬─┘
                      │                  │
        ┌─────────────▼──────┐    ┌──────▼─────────────┐
        │  Data Encryption   │    │  Data Encryption   │
        │  Key (DEK) - AES256│    │  Key (DEK) - AES256│
        │  Generated per obj │    │  Generated per obj │
        └─────────┬──────────┘    └──────┬─────────────┘
                  │                      │
        ┌─────────▼──────────┐    ┌──────▼─────────────┐
        │  Encrypted Data    │    │  Encrypted Data    │
        │  (S3, EBS, RDS)    │    │  (S3, EBS, RDS)    │
        └────────────────────┘    └────────────────────┘
```

**Encryption Options:**

| Method | Key Management | Performance | Compliance | Use Case |
|--------|----------------|-------------|------------|----------|
| Cloud-managed (SSE-S3) | AWS owns keys | Highest | Basic | Non-sensitive |
| KMS (SSE-KMS) | Customer controls | High | Most regulations | Standard |
| Customer-managed (SSE-C) | Customer provides key | Medium | High assurance | Legacy systems |
| BYOK (Bring Your Own Key) | Customer HSM → Cloud | Medium | PCI-DSS L1 | Payment data |
| HYOK (Hold Your Own Key) | Customer HSM only | Low | Highly regulated | Confidential |

**AWS KMS for Financial Services:**

```
Key Policy (CMK):
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM permissions",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::ACCOUNT:root"},
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow use for RDS encryption",
      "Effect": "Allow",
      "Principal": {"Service": "rds.amazonaws.com"},
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "rds.us-east-1.amazonaws.com",
          "kms:EncryptionContext:aws:rds:db-id": "prod-payment-db"
        }
      }
    },
    {
      "Sid": "Prevent key deletion",
      "Effect": "Deny",
      "Principal": {"AWS": "*"},
      "Action": ["kms:ScheduleKeyDeletion", "kms:DeleteAlias"],
      "Resource": "*"
    }
  ]
}
```

**Key Rotation Strategy:**

- Automatic rotation: Enabled (AWS KMS rotates yearly, keeps old versions)
- Manual rotation: Application-managed keys (90 days)
- HSM master keys: Annual rotation with dual control
- Audit: CloudTrail logs all key usage

### Hardware Security Modules

**Payment Processing HSM Architecture:**

```
┌────────────────────────────────────────────────────────────┐
│                   Payment Application (PCI-DSS Scope)      │
└────────────────────────────┬───────────────────────────────┘
                             │ API Call (PIN verification,
                             │ key exchange, encryption)
                             │
┌────────────────────────────▼───────────────────────────────┐
│                   AWS CloudHSM Cluster                      │
│                   (FIPS 140-2 Level 3)                      │
│                                                             │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐         │
│  │   HSM    │      │   HSM    │      │   HSM    │         │
│  │  AZ-1    │◄────►│  AZ-2    │◄────►│  AZ-3    │         │
│  │          │      │          │      │          │         │
│  │ - KEK    │      │ - KEK    │      │ - KEK    │         │
│  │ - ZMK    │      │ - ZMK    │      │ - ZMK    │         │
│  │ - PVK    │      │ - PVK    │      │ - PVK    │         │
│  └──────────┘      └──────────┘      └──────────┘         │
│                                                             │
│  Key replication, automatic failover                       │
└─────────────────────────────────────────────────────────────┘

KEK: Key Encryption Key
ZMK: Zone Master Key (ATM network key management)
PVK: PIN Verification Key
```

**HSM vs. KMS:**

| Feature | AWS CloudHSM | AWS KMS |
|---------|--------------|---------|
| FIPS Certification | Level 3 (single-tenant hardware) | Level 2 (multi-tenant) |
| Control | Customer manages keys entirely | AWS manages infrastructure |
| Integration | Custom (PKCS#11, JCE, CNG) | Native AWS service integration |
| Cost | $1.45/hour per HSM (~$1,000/mo) | $1/month + $0.03/10k requests |
| Use Case | Payment processing, PKI root CA | General-purpose encryption |
| Compliance | PCI-DSS, eIDAS | Most regulations |

### Encryption in Transit

**TLS Configuration for Banking:**

```
Minimum TLS Version: 1.3 (TLS 1.2 for legacy, explicitly documented)

Cipher Suites (Ordered by preference):
1. TLS_AES_256_GCM_SHA384 (TLS 1.3)
2. TLS_CHACHA20_POLY1305_SHA256 (TLS 1.3)
3. TLS_AES_128_GCM_SHA256 (TLS 1.3)
4. TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 (TLS 1.2)
5. TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 (TLS 1.2)

Disabled:
- All SSL versions (SSLv2, SSLv3, TLS 1.0, TLS 1.1)
- Export ciphers
- Anonymous ciphers (aNULL, eNULL)
- Weak ciphers (RC4, DES, 3DES)

Certificate Requirements:
- RSA 2048-bit minimum (4096-bit recommended)
- ECC P-256 or P-384 for performance
- Certificate transparency (CT) logging mandatory
- OCSP stapling enabled
- CAA DNS records published
- 398-day maximum validity (per CA/B Forum)
```

**Mutual TLS for Service-to-Service:**

```
┌──────────────┐                              ┌──────────────┐
│  Service A   │                              │  Service B   │
│              │                              │              │
│ Client Cert  │─────── TLS Handshake ───────→│ Server Cert  │
│ (issued by   │←─────── Challenge ───────────│ (issued by   │
│  private CA) │                              │  private CA) │
│              │─────── Cert Response ────────→│              │
│              │←─────── Verify & Accept ─────│              │
│              │                              │              │
│              │═══ Encrypted Communication ══│              │
└──────────────┘                              └──────────────┘

Private CA Hierarchy:
Root CA (offline, air-gapped) → Intermediate CA → Issuing CA → Service Certs

Certificate Attributes:
- Subject Alternative Name (SAN): service-a.internal.bank.com
- Extended Key Usage: TLS Web Client Authentication
- Validity: 90 days (auto-rotation)
- Revocation: OCSP + CRL distribution points
```

### Secrets Management

**HashiCorp Vault Architecture for Banking:**

```
┌─────────────────────────────────────────────────────────────┐
│                      Vault Cluster (HA)                     │
│                                                             │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐              │
│  │ Vault   │◄───►│ Vault   │◄───►│ Vault   │              │
│  │ Node 1  │     │ Node 2  │     │ Node 3  │              │
│  │(Active) │     │(Standby)│     │(Standby)│              │
│  └────┬────┘     └─────────┘     └─────────┘              │
│       │                                                     │
│       └──► Auto-unseal via AWS KMS                          │
│                                                             │
│  Secret Engines:                                            │
│  - Database (dynamic credentials, 1-hour TTL)               │
│  - AWS (STS temporary credentials)                          │
│  - PKI (internal certificate issuance)                      │
│  - Transit (encryption as a service)                        │
│  - KV v2 (versioned secrets, rollback capability)           │
│                                                             │
│  Auth Methods:                                              │
│  - Kubernetes (pod identity)                                │
│  - AWS IAM (EC2/Lambda)                                     │
│  - OIDC (human access via SSO)                              │
└─────────────────────┬───────────────────────────────────────┘
                      │ Audit logs → SIEM
                      │
           ┌──────────▼──────────┐
           │   Consul (backend)  │
           │   Multi-DC, encrypted│
           └─────────────────────┘
```

**Dynamic Secrets Pattern (Database):**

```
Application Request Flow:
1. App authenticates to Vault (IAM role, Kubernetes SA)
2. Vault generates unique DB credentials (username, password)
3. Vault provisions credentials in RDS (CREATE USER)
4. App receives credentials (valid for 1 hour)
5. App connects to database
6. After 1 hour, Vault automatically revokes credentials

Benefits:
- No static passwords in configuration
- Credentials unique per application instance
- Automatic rotation and revocation
- Full audit trail of credential usage
- Compromised credentials expire automatically
```

### Crypto-Agility and Post-Quantum Readiness

**Post-Quantum Threat:**

Current asymmetric encryption (RSA, ECC) vulnerable to quantum computers using Shor's algorithm. Timeline: 10-15 years until practical attacks.

**NIST Post-Quantum Standards (2024):**
- CRYSTALS-Kyber (key encapsulation)
- CRYSTALS-Dilithium (digital signatures)
- FALCON (digital signatures)
- SPHINCS+ (stateless hash-based signatures)

**Migration Strategy:**

```
Phase 1 (2024-2026): Inventory & Assessment
├── Catalog all cryptographic systems
├── Identify long-lived encrypted data (>10 year retention)
├── Map dependencies (certificates, keys, algorithms)
└── Prioritize high-risk systems (PKI roots, HSMs)

Phase 2 (2026-2028): Hybrid Cryptography
├── Deploy hybrid TLS (classical + PQ algorithms)
├── Implement PQ-safe key encapsulation
├── Test performance impact (PQ keys are larger)
└── Update certificate infrastructure

Phase 3 (2028-2030): Full Migration
├── Replace RSA/ECC with PQ algorithms
├── Re-encrypt long-lived data with PQ-safe keys
├── Retire legacy cryptographic systems
└── Continuous monitoring for quantum threats
```

**Crypto-Agility Design Patterns:**

```python
# Abstract cryptography interface
class CryptoProvider(ABC):
    @abstractmethod
    def encrypt(self, plaintext: bytes) -> bytes:
        pass
    
    @abstractmethod
    def decrypt(self, ciphertext: bytes) -> bytes:
        pass

# Implementations can be swapped without application changes
class RSACryptoProvider(CryptoProvider):
    def encrypt(self, plaintext: bytes) -> bytes:
        return rsa_encrypt(plaintext, self.public_key)
    
class KyberCryptoProvider(CryptoProvider):  # Post-quantum
    def encrypt(self, plaintext: bytes) -> bytes:
        return kyber_encrypt(plaintext, self.public_key)

# Configuration-driven selection
crypto = CryptoProvider.factory(config['algorithm'])  # 'rsa' or 'kyber'
ciphertext = crypto.encrypt(data)
```

**Metadata for Future Decryption:**

```json
{
  "encrypted_data": "<base64>",
  "crypto_metadata": {
    "algorithm": "AES-256-GCM",
    "key_id": "arn:aws:kms:...",
    "key_rotation_date": "2025-06-01",
    "quantum_safe": false,
    "migration_required_by": "2030-01-01"
  }
}
```

---

## 9.5 Network Security

### Web Application Firewall

**AWS WAF for Banking Applications:**

```
┌──────────────────────────────────────────────────────────────┐
│                        AWS WAF Rules                         │
│                                                              │
│  Priority 1: Rate Limiting (DDoS Protection)                │
│  - 2,000 requests per 5 minutes per IP                       │
│  - 10,000 requests per 5 minutes per country                 │
│                                                              │
│  Priority 2: Geo-Blocking                                    │
│  - Block countries: North Korea, Iran, Syria (OFAC)          │
│  - Allow-list: US, UK, EU, customer service regions          │
│                                                              │
│  Priority 3: IP Reputation Lists                             │
│  - AWS Managed Rules: Anonymous IP list                      │
│  - Threat intelligence feeds (Proofpoint, Recorded Future)   │
│                                                              │
│  Priority 4: OWASP Top 10                                    │
│  - SQL injection patterns                                    │
│  - Cross-site scripting (XSS)                                │
│  - Local file inclusion (LFI)                                │
│  - Remote code execution (RCE)                               │
│                                                              │
│  Priority 5: Application-Specific Rules                      │
│  - Block user-agent: curl, wget, python-requests             │
│  - Require specific headers (X-API-Key, X-Client-Version)    │
│  - Validate JSON schema for API endpoints                    │
│                                                              │
│  Priority 6: Bot Management                                  │
│  - AWS Managed Rules: Bot Control                            │
│  - CAPTCHA challenge for suspicious behavior                 │
│  - Allow verified bots (GoogleBot, BingBot with verification)│
│                                                              │
│  Logging: All requests → S3 → Athena → QuickSight dashboards │
└──────────────────────────────────────────────────────────────┘
```

**WAF Rule Testing Process:**

1. Deploy in COUNT mode (log only, no blocking)
2. Analyze false positives for 2 weeks
3. Tune rules (add exceptions for legitimate traffic)
4. Deploy in BLOCK mode for canary traffic (10%)
5. Monitor error rates and customer complaints
6. Gradual rollout to 100% traffic
7. Quarterly rule review and tuning

### API Security

**API Gateway Security Layers:**

```
External Client (Mobile App, Web Browser, Partner API)
           │
           ▼
┌──────────────────────────────────────────────────────────────┐
│  Layer 1: Edge Protection                                    │
│  - AWS CloudFront (CDN + DDoS protection)                    │
│  - AWS WAF (rate limiting, geo-blocking)                     │
│  - AWS Shield Advanced                                       │
└─────────────────────────┬────────────────────────────────────┘
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Layer 2: API Gateway                                        │
│  - Mutual TLS (verify client certificates)                   │
│  - API key validation                                        │
│  - Usage plans & throttling (10,000 req/sec per client)      │
│  - Request/response validation (JSON schema)                 │
│  - AWS WAF integration                                       │
└─────────────────────────┬────────────────────────────────────┘
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Layer 3: Authorization                                      │
│  - OAuth 2.0 / JWT validation                                │
│  - Token introspection (check revocation)                    │
│  - Scope validation (read:accounts, write:transactions)      │
│  - Custom authorizer Lambda (check entitlements)             │
└─────────────────────────┬────────────────────────────────────┘
                          ▼
┌──────────────────────────────────────────────────────────────┐
│  Layer 4: Application                                        │
│  - Input validation (defense in depth)                       │
│  - Rate limiting per user (not just per IP)                  │
│  - Audit logging (who, what, when, result)                   │
│  - Data masking in responses (PII, PAN redaction)            │
└──────────────────────────────────────────────────────────────┘
```

**OAuth 2.0 for Open Banking APIs:**

```
┌─────────────┐                              ┌──────────────┐
│  Customer   │                              │   Bank API   │
│             │                              │              │
│  (Resource  │                              │  (Resource   │
│   Owner)    │                              │   Server)    │
└──────┬──────┘                              └──────▲───────┘
       │                                            │
       │ 1. Authorization request                   │
       │                                            │
       ▼                                            │
┌──────────────┐  2. User consent  ┌───────────────┴──────┐
│ Third-Party  │◄─────────────────►│ Authorization Server │
│     App      │                   │ (OAuth 2.0 + OIDC)   │
│             │  3. Authorization  │                      │
│ (Client)    │◄───── code ────────│ - Consent screen     │
│             │                   │ - Scope approval     │
│             │  4. Exchange code  │ - Token issuance     │
│             │───── for token ───→│                      │
│             │                   │                      │
│             │  5. Access token  │                      │
│             │◄──────────────────│                      │
└──────┬───────┘                   └──────────────────────┘
       │
       │ 6. API call with Bearer token
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│                      Bank API Endpoints                      │
│                                                              │
│  GET /accounts          (scope: read:accounts)               │
│  GET /transactions      (scope: read:transactions)           │
│  POST /payments         (scope: write:payments + SCA)        │
│                                                              │
│  Token validation:                                           │
│  - Signature verification (RS256, public key from JWKS)      │
│  - Expiration check (typ ically 1 hour)                      │
│  - Scope validation                                          │
│  - Token revocation check (Redis cache of revoked JTIs)      │
└──────────────────────────────────────────────────────────────┘
```

### DNS Security

**DNS Architecture for Banking:**

```
┌──────────────────────────────────────────────────────────────┐
│                    Route 53 (Public DNS)                     │
│                                                              │
│  bank.com                                                    │
│  ├── DNSSEC enabled (signed with KSK/ZSK)                    │
│  ├── CAA records (only allow DigiCert, Let's Encrypt)        │
│  ├── SPF, DKIM, DMARC (email authentication)                 │
│  └── Alias records → CloudFront distributions                │
│                                                              │
│  api.bank.com                                                │
│  ├── Geolocation routing (US → us-east-1, EU → eu-west-1)   │
│  ├── Health checks (fail over to secondary region)           │
│  └── Query logging → S3 → Athena (DGA detection)             │
└──────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│            Route 53 Resolver (Hybrid DNS)                    │
│                                                              │
│  Inbound Endpoints (on-premises queries cloud resources)     │
│  ├── internal-app.aws.bank.local → 100.64.1.50              │
│  └── Conditional forwarding rules                            │
│                                                              │
│  Outbound Endpoints (cloud queries on-premises resources)    │
│  ├── mainframe.bank.local → 10.1.1.10 (on-premises DNS)     │
│  └── Firewall rules (only allow approved domains)            │
│                                                              │
│  DNS Firewall (block malicious domains)                      │
│  ├── AWS Managed Domain Lists (malware, phishing)            │
│  ├── Custom block list (threat intel feeds)                  │
│  └── Alert on queries to newly registered domains (NRD)      │
└──────────────────────────────────────────────────────────────┘
```

**DNSSEC Validation:**

```
Client query: api.bank.com A record

1. Query root servers (.) → return .com NS + RRSIG
2. Verify .com signature with root DS record
3. Query .com servers → return bank.com NS + RRSIG
4. Verify bank.com signature with .com DS record
5. Query bank.com servers → return A record + RRSIG
6. Verify A record signature with bank.com DNSKEY
7. Return IP address (cryptographically verified chain)

Protection against:
- DNS spoofing / cache poisoning
- Man-in-the-middle attacks
- DNS hijacking
```

---

## 9.6 DevSecOps for Financial Services

### Secure SDLC

**SDLC Phases with Security Gates:**

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Design    │────→│ Development │────→│   Testing   │
│             │     │             │     │             │
│ - Threat    │     │ - SAST      │     │ - DAST      │
│   modeling  │     │ - SCA       │     │ - Pen test  │
│ - Security  │     │ - Secrets   │     │ - Fuzzing   │
│   arch      │     │   scan      │     │             │
│   review    │     │ - Pre-commit│     │             │
│             │     │   hooks     │     │             │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                               ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Production  │◄────│   Staging   │◄────│  Build/CI   │
│             │     │             │     │             │
│ - Runtime   │     │ - Final     │     │ - Container │
│   security  │     │   security  │     │   scan      │
│ - WAF       │     │   validation│     │ - Sign      │
│ - Monitoring│     │ - Compliance│     │   artifacts │
│             │     │   check     │     │ - SBOM      │
└─────────────┘     └─────────────┘     └─────────────┘
```

**Mandatory Security Gates:**

| Phase | Gate | Threshold | Override Authority |
|-------|------|-----------|-------------------|
| Commit | Secrets scan | 0 secrets detected | N/A (hard fail) |
| PR | SAST | 0 critical, <5 high | Security Architect |
| PR | SCA (dependencies) | 0 critical vulnerabilities | AppSec Lead |
| Build | Container scan | 0 critical OS vulnerabilities | CISO delegate |
| Deploy to Prod | Compliance validation | 100% policy adherence | Change Advisory Board |
| Post-deploy | Penetration test | 0 high-risk findings | CISO |

### CI/CD Pipeline Security

**Jenkins/GitLab CI Pipeline with Security:**

```yaml
# .gitlab-ci.yml for payment service

stages:
  - security-scan
  - build
  - test
  - security-test
  - deploy

variables:
  IMAGE_NAME: $CI_REGISTRY/payments/payment-service
  SCAN_SEVERITY_THRESHOLD: "CRITICAL,HIGH"

# Stage 1: Pre-build security
secrets-scan:
  stage: security-scan
  image: trufflesecurity/trufflehog:latest
  script:
    - trufflehog filesystem . --fail --json
  allow_failure: false  # Hard fail on secrets

sast:
  stage: security-scan
  image: returntocorp/semgrep:latest
  script:
    - semgrep --config=auto --json --output=sast-results.json
    - |
      CRITICAL=$(jq '[.results[] | select(.extra.severity=="CRITICAL")] | length' sast-results.json)
      if [ "$CRITICAL" -gt 0 ]; then exit 1; fi
  artifacts:
    reports:
      sast: sast-results.json

sca-dependencies:
  stage: security-scan
  image: aquasec/trivy:latest
  script:
    - trivy fs --severity CRITICAL,HIGH --exit-code 1 --format json --output trivy-deps.json .
  artifacts:
    reports:
      dependency_scanning: trivy-deps.json

# Stage 2: Build
build-image:
  stage: build
  image: docker:latest
  script:
    - docker build -t $IMAGE_NAME:$CI_COMMIT_SHA .
    - docker tag $IMAGE_NAME:$CI_COMMIT_SHA $IMAGE_NAME:latest

# Stage 3: Container security
container-scan:
  stage: test
  image: aquasec/trivy:latest
  script:
    - trivy image --severity CRITICAL,HIGH --exit-code 1 $IMAGE_NAME:$CI_COMMIT_SHA
    - trivy image --format json --output container-scan.json $IMAGE_NAME:$CI_COMMIT_SHA
  artifacts:
    reports:
      container_scanning: container-scan.json

image-signing:
  stage: test
  image: sigstore/cosign:latest
  script:
    # Sign with Sigstore keyless signing (OIDC-based)
    - cosign sign --yes $IMAGE_NAME:$CI_COMMIT_SHA
    # Generate SBOM
    - syft $IMAGE_NAME:$CI_COMMIT_SHA -o spdx-json > sbom.spdx.json
    # Attest SBOM
    - cosign attest --yes --predicate sbom.spdx.json --type spdx $IMAGE_NAME:$CI_COMMIT_SHA
  artifacts:
    paths:
      - sbom.spdx.json

# Stage 4: Dynamic security testing
dast:
  stage: security-test
  image: owasp/zap2docker-stable
  script:
    - |
      docker run -d --name payment-app \
        -e DATABASE_URL=postgresql://test \
        $IMAGE_NAME:$CI_COMMIT_SHA
    - zap-baseline.py -t http://payment-app:8080 -r dast-report.html
  artifacts:
    paths:
      - dast-report.html
  only:
    - merge_requests

# Stage 5: Deploy with compliance check
deploy-production:
  stage: deploy
  image: hashicorp/terraform:latest
  script:
    # Validate infrastructure compliance
    - terraform init
    - terraform plan -out=tfplan
    - terraform show -json tfplan > tfplan.json
    - |
      # Check with Open Policy Agent
      opa eval --data policy/ --input tfplan.json \
        'data.terraform.deny' | jq -e '. == []'
    # Deploy
    - terraform apply -auto-approve tfplan
    # Update deployment tracking
    - |
      curl -X POST https://cmdb.bank.com/api/deployments \
        -H "Authorization: Bearer $API_TOKEN" \
        -d "{
          \"service\": \"payment-service\",
          \"version\": \"$CI_COMMIT_SHA\",
          \"image\": \"$IMAGE_NAME:$CI_COMMIT_SHA\",
          \"sbom_url\": \"$CI_PROJECT_URL/-/jobs/$CI_JOB_ID/artifacts/file/sbom.spdx.json\",
          \"deployed_by\": \"$GITLAB_USER_LOGIN\",
          \"deployed_at\": \"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"
        }"
  environment:
    name: production
  only:
    - main
  when: manual  # Require approval for production
```

### Infrastructure as Code Security

**Terraform Security Scanning:**

```hcl
# policy/terraform.rego (Open Policy Agent)

package terraform

# Deny unencrypted S3 buckets
deny[msg] {
  resource := input.planned_values.root_module.resources[_]
  resource.type == "aws_s3_bucket"
  not resource.values.server_side_encryption_configuration
  msg := sprintf("S3 bucket '%s' must have encryption enabled", [resource.name])
}

# Deny publicly accessible RDS instances
deny[msg] {
  resource := input.planned_values.root_module.resources[_]
  resource.type == "aws_db_instance"
  resource.values.publicly_accessible == true
  msg := sprintf("RDS instance '%s' must not be publicly accessible", [resource.name])
}

# Require MFA delete for S3 buckets with sensitive data
deny[msg] {
  resource := input.planned_values.root_module.resources[_]
  resource.type == "aws_s3_bucket"
  contains(resource.values.tags.DataClassification, "Confidential")
  not resource.values.versioning[_].mfa_delete
  msg := sprintf("S3 bucket '%s' with Confidential data must have MFA delete enabled", [resource.name])
}

# Enforce IMDSv2 for EC2 instances
deny[msg] {
  resource := input.planned_values.root_module.resources[_]
  resource.type == "aws_instance"
  resource.values.metadata_options[_].http_tokens != "required"
  msg := sprintf("EC2 instance '%s' must use IMDSv2 (http_tokens=required)", [resource.name])
}

# Require encryption for EBS volumes
deny[msg] {
  resource := input.planned_values.root_module.resources[_]
  resource.type == "aws_ebs_volume"
  resource.values.encrypted != true
  msg := sprintf("EBS volume '%s' must be encrypted", [resource.name])
}
```

**Terraform Cloud Sentinel Policy:**

```hcl
# sentinel.hcl

policy "require-kms-encryption" {
  enforcement_level = "hard-mandatory"
}

policy "restrict-instance-types" {
  enforcement_level = "soft-mandatory"  # Can override with reason
}

policy "require-tags" {
  enforcement_level = "hard-mandatory"
}
```

```python
# require-kms-encryption.sentinel

import "tfplan/v2" as tfplan

# Find all resources that support KMS encryption
encrypted_resources = {
  "aws_s3_bucket": "server_side_encryption_configuration",
  "aws_ebs_volume": "encrypted",
  "aws_rds_cluster": "storage_encrypted",
  "aws_dynamodb_table": "server_side_encryption",
}

main = rule {
  all encrypted_resources as resource_type, attr {
    all tfplan.resource_changes as _, rc {
      rc.type != resource_type or
      rc.change.after[attr] is not null
    }
  }
}
```

### Supply Chain Security (SLSA Framework)

**SLSA Level 3 Compliance:**

```
Source → Build → Publish → Deploy

Requirements:
1. Source: Git commit SHA, signed tags
2. Build: Isolated build environment (ephemeral runners)
3. Provenance: Build metadata signed and attached to artifact
4. Verification: Deployment validates signature before running
```

**Build Provenance Generation:**

```json
{
  "_type": "https://in-toto.io/Statement/v0.1",
  "predicateType": "https://slsa.dev/provenance/v0.2",
  "subject": [{
    "name": "payment-service",
    "digest": {
      "sha256": "a3f8d7e2b1c4..."
    }
  }],
  "predicate": {
    "builder": {
      "id": "https://gitlab.bank.com/ci/builder/v1"
    },
    "buildType": "https://gitlab.bank.com/ci/build-types/docker/v1",
    "invocation": {
      "configSource": {
        "uri": "git+https://gitlab.bank.com/payments/service.git",
        "digest": {"sha1": "abc123..."},
        "entryPoint": ".gitlab-ci.yml"
      }
    },
    "metadata": {
      "buildStartedOn": "2026-05-16T10:30:00Z",
      "buildFinishedOn": "2026-05-16T10:35:12Z",
      "completeness": {
        "parameters": true,
        "environment": true,
        "materials": true
      },
      "reproducible": false
    },
    "materials": [{
      "uri": "pkg:npm/express@4.18.2",
      "digest": {"sha256": "b2f9c3..."}
    }]
  }
}
```

**Deployment Verification:**

```bash
#!/bin/bash
# Pre-deployment hook: verify image signature and provenance

IMAGE=$1

# Verify image signature
cosign verify --certificate-identity-regexp='.*@bank.com' \
  --certificate-oidc-issuer=https://gitlab.bank.com \
  $IMAGE || exit 1

# Verify SLSA provenance
cosign verify-attestation --type slsaprovenance \
  --certificate-identity-regexp='.*@bank.com' \
  --certificate-oidc-issuer=https://gitlab.bank.com \
  $IMAGE || exit 1

# Extract and validate provenance claims
cosign download attestation $IMAGE | jq -r '.payload' | base64 -d > provenance.json

# Verify build from trusted CI system
BUILDER=$(jq -r '.predicate.builder.id' provenance.json)
if [[ "$BUILDER" != "https://gitlab.bank.com/ci/builder/v1" ]]; then
  echo "ERROR: Image not built by trusted builder"
  exit 1
fi

# Verify source repository
SOURCE_URI=$(jq -r '.predicate.invocation.configSource.uri' provenance.json)
if [[ "$SOURCE_URI" != git+https://gitlab.bank.com/* ]]; then
  echo "ERROR: Image not built from approved source"
  exit 1
fi

echo "✓ Image signature and provenance verified"
```

---

## 9.7 Security Operations

### SOC Architecture

**Three-Tier SOC Model for Regional Bank:**

```
┌─────────────────────────────────────────────────────────────────┐
│                         Tier 3: Threat Hunting                  │
│                                                                 │
│  Advanced threat analysts, purple team                          │
│  Proactive threat hunting, TTPs analysis                        │
│  Intelligence-driven investigations                             │
│  Custom detection logic development                             │
│                                                                 │
│  Tools: Splunk, AWS GuardDuty, custom Python scripts            │
│  Staffing: 2-3 senior analysts                                  │
└────────────────────────────────┬────────────────────────────────┘
                                 │ Escalation (complex incidents)
┌────────────────────────────────▼────────────────────────────────┐
│                      Tier 2: Incident Response                  │
│                                                                 │
│  Incident validation, scoping, containment                      │
│  Forensic data collection                                       │
│  Coordination with IT, legal, compliance                        │
│  Post-incident reporting                                        │
│                                                                 │
│  Tools: SIEM playbooks, EDR, SOAR                               │
│  Staffing: 6-8 analysts (24x7 coverage)                         │
│  SLA: Initial response <15 min, containment <1 hour             │
└────────────────────────────────┬────────────────────────────────┘
                                 │ Escalation (confirmed incidents)
┌────────────────────────────────▼────────────────────────────────┐
│                       Tier 1: Alert Triage                      │
│                                                                 │
│  Alert monitoring, initial classification                       │
│  False positive filtering                                       │
│  Enrichment (IP reputation, user context)                       │
│  Ticket creation for confirmed events                           │
│                                                                 │
│  Tools: SIEM dashboards, automated playbooks                    │
│  Staffing: 12-15 analysts (24x7 follow-the-sun)                │
│  SLA: Alert review <5 min, triage <15 min                       │
└─────────────────────────────────────────────────────────────────┘
```

### SIEM Platform Design

**Splunk Architecture for Banking (100TB/day ingestion):**

```
┌──────────────────────────── Data Sources ─────────────────────────┐
│                                                                    │
│  AWS: CloudTrail, VPC Flow, GuardDuty, Config, ALB logs           │
│  Azure: Activity Logs, NSG Flow, Defender, App Insights           │
│  On-Prem: Firewall, IDS/IPS, AD, Mainframe audit logs             │
│  Applications: App logs, database audit, API gateway              │
│  Endpoints: EDR (CrowdStrike, SentinelOne), AV                    │
│  Network: NetFlow, DNS, Proxy (Zscaler)                           │
│                                                                    │
└────────────────────────────────┬──────────────────────────────────┘
                                 │ Forwarding (Splunk UF, HTTP Event Collector)
┌────────────────────────────────▼──────────────────────────────────┐
│                        Heavy Forwarders                           │
│                                                                    │
│  Pre-processing, filtering, routing                               │
│  PII masking (credit card, SSN redaction)                         │
│  Load balancing across indexers                                   │
│                                                                    │
│  Deployment: EC2 Auto Scaling Group (6 instances)                 │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
┌────────────────────────────────▼──────────────────────────────────┐
│                          Indexer Cluster                          │
│                                                                    │
│  24 indexers (replication factor 3, search factor 2)              │
│  Hot/Warm/Cold storage tiers (S3 Intelligent-Tiering)             │
│  Retention: 90 days hot/warm, 7 years cold (compliance)           │
│  Index design: by data source and compliance requirement          │
│    - pci_logs (PCI-DSS data, restricted access)                   │
│    - aws_logs (CloudTrail, Config, GuardDuty)                     │
│    - application_logs (app and API logs)                          │
│    - network_logs (firewalls, IDS, NetFlow)                       │
│                                                                    │
│  Storage: 500TB SSD (hot), 2PB HDD (warm), unlimited S3 (cold)    │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
┌────────────────────────────────▼──────────────────────────────────┐
│                         Search Head Cluster                       │
│                                                                    │
│  6 search heads (load balanced)                                   │
│  Splunk Enterprise Security (ES) app                              │
│  Correlation searches (600+ rules)                                │
│  Notable event generation                                         │
│  Dashboards: SOC operations, compliance, threat intel             │
│                                                                    │
│  Key Searches:                                                    │
│  - Brute force detection (>10 failed logins, 5 min)               │
│  - Privilege escalation (IAM policy changes, sudo usage)          │
│  - Data exfiltration (large outbound transfers)                   │
│  - Anomalous geography (user login from unusual country)          │
│  - Compliance violations (PCI, SOX, GDPR)                         │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
┌────────────────────────────────▼──────────────────────────────────┐
│                        SOAR Integration                           │
│                    (Splunk Phantom / Palo Alto XSOAR)             │
│                                                                    │
│  Automated Playbooks:                                             │
│  - Phishing email analysis (extract IOCs, sandbox URLs)           │
│  - Account lockout (disable compromised user, reset password)     │
│  - IP blocking (update firewall, WAF, API gateway)                │
│  - Malware containment (isolate endpoint via EDR)                 │
│  - Threat intel enrichment (VirusTotal, MISP, FS-ISAC)            │
│                                                                    │
│  Integration: 100+ connectors (AWS, Azure, AD, EDR, firewalls)    │
└────────────────────────────────────────────────────────────────────┘
```

### Incident Response Playbooks

**Ransomware Incident Response:**

```
┌─────────────────────────────────────────────────────────────────┐
│                PHASE 1: DETECTION & IDENTIFICATION              │
│                         (0-15 minutes)                          │
├─────────────────────────────────────────────────────────────────┤
│ Triggers:                                                       │
│ - EDR alert: Mass file encryption detected                      │
│ - User report: Files inaccessible, ransom note                  │
│ - SIEM correlation: Unusual file access + network SMB activity  │
│                                                                 │
│ Actions:                                                        │
│ 1. Analyst validates alert (not false positive)                 │
│ 2. Identify patient zero (initial infected system)              │
│ 3. Declare P1 incident, notify IR team                          │
│ 4. Activate incident bridge (Zoom, Slack channel)               │
└─────────────────────────────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│                  PHASE 2: CONTAINMENT                           │
│                    (15-60 minutes)                              │
├─────────────────────────────────────────────────────────────────┤
│ Immediate Actions (automated via SOAR):                         │
│ 1. Isolate infected systems (EDR network isolation)             │
│ 2. Disable compromised accounts (Active Directory)              │
│ 3. Block C2 domains/IPs (firewall, DNS sinkhole)                │
│ 4. Snapshot affected systems (forensics preservation)           │
│                                                                 │
│ Extended Containment:                                           │
│ 5. Identify lateral movement scope (network traffic analysis)   │
│ 6. Isolate affected network segments (VLAN isolation)           │
│ 7. Disable backup system access (prevent backup encryption)     │
│ 8. Reset VPN credentials (external access prevention)           │
│                                                                 │
│ Notifications:                                                  │
│ - CISO, CTO (immediate)                                         │
│ - Legal, PR (within 1 hour for SEC/breach assessment)           │
│ - Cyber insurance carrier                                       │
└─────────────────────────────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│                   PHASE 3: ERADICATION                          │
│                      (1-24 hours)                               │
├─────────────────────────────────────────────────────────────────┤
│ Investigation:                                                  │
│ 1. Identify ransomware variant (hash, ransom note analysis)     │
│ 2. Determine initial access vector (phishing, vuln, RDP brute?) │
│ 3. Map full attack timeline (SIEM, EDR telemetry)               │
│ 4. Identify persistence mechanisms (registry, scheduled tasks)  │
│                                                                 │
│ Remediation:                                                    │
│ 5. Remove malware from infected systems                         │
│ 6. Patch exploited vulnerabilities                              │
│ 7. Rebuild compromised systems from gold image                  │
│ 8. Validate backups (integrity, no malware)                     │
│                                                                 │
│ External Engagement:                                            │
│ - Forensics firm (Mandiant, CrowdStrike Services)               │
│ - Law enforcement (FBI, Secret Service)                         │
│ - Decryption tool research (No More Ransom project)             │
└─────────────────────────────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│                    PHASE 4: RECOVERY                            │
│                     (24-72 hours)                               │
├─────────────────────────────────────────────────────────────────┤
│ Restoration Priority:                                           │
│ 1. Critical Tier 1 systems (payments, core banking)             │
│ 2. Customer-facing systems (mobile, web banking)                │
│ 3. Internal operations (email, CRM)                             │
│ 4. Development/test environments                                │
│                                                                 │
│ Recovery Steps (per system):                                    │
│ 1. Restore from last clean backup                               │
│ 2. Validate system integrity (file hashes, malware scan)        │
│ 3. Apply security patches                                       │
│ 4. Reconnect to network (quarantine VLAN first)                 │
│ 5. Monitor for 48 hours (elevated threat hunting)               │
│                                                                 │
│ Network Hygiene:                                                │
│ - Force password resets (all privileged accounts)               │
│ - Rotate API keys, service account credentials                  │
│ - Review and tighten firewall rules                             │
│ - Deploy additional EDR sensors                                 │
└─────────────────────────────────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│                 PHASE 5: POST-INCIDENT                          │
│                     (1-2 weeks)                                 │
├─────────────────────────────────────────────────────────────────┤
│ Documentation:                                                  │
│ - Incident timeline (detailed minute-by-minute)                 │
│ - Root cause analysis                                           │
│ - Financial impact assessment                                   │
│ - Regulatory notifications (if required)                        │
│                                                                 │
│ Lessons Learned:                                                │
│ - IR team retrospective                                         │
│ - Playbook updates                                              │
│ - Technical control improvements                                │
│ - Training gaps identified                                      │
│                                                                 │
│ Preventive Measures:                                            │
│ - Deploy email filtering improvements                           │
│ - Implement application allowlisting                            │
│ - Enhance backup segmentation                                   │
│ - Conduct tabletop exercise (6 months)                          │
└─────────────────────────────────────────────────────────────────┘
```

### Vulnerability Management Program

**Vulnerability Remediation SLAs:**

| Severity | CVSS Score | Remediation SLA | Exception Process |
|----------|------------|-----------------|-------------------|
| Critical | 9.0-10.0 | 7 days | CISO approval required |
| High | 7.0-8.9 | 30 days | VP Engineering approval |
| Medium | 4.0-6.9 | 90 days | Director approval |
| Low | 0.1-3.9 | 180 days or deferred | Manager discretion |

**Additional Factors:**

- External-facing systems: SLA reduced by 50%
- Exploited in the wild: Immediate patching (0-24 hours)
- PCI-DSS scope: High/Critical within 30 days (regulatory requirement)
- Compensating controls: May extend SLA (with documentation)

**Vulnerability Workflow:**

```
Scan (Tenable, Qualys) → CMDB Enrichment → Risk Scoring
        │                       │                 │
        └───────────────────────┴─────────────────┘
                                │
                    ┌───────────▼──────────┐
                    │   Jira Ticket Auto   │
                    │   Creation           │
                    │                      │
                    │   Assigned to:       │
                    │   - System owner     │
                    │   - Security liaison │
                    └───────────┬──────────┘
                                │
                    ┌───────────▼──────────┐
                    │  Remediation         │
                    │  - Patch             │
                    │  - Config change     │
                    │  - Compensating ctrl │
                    └───────────┬──────────┘
                                │
                    ┌───────────▼──────────┐
                    │  Validation Scan     │
                    │  (7 days post-fix)   │
                    └───────────┬──────────┘
                                │
                            Closed ✓
```

---

## 9.8 Compliance Automation

### Policy as Code

**AWS Config Rules for PCI-DSS:**

```python
# Custom Config rule: Verify database encryption with approved KMS key

import boto3
import json

def lambda_handler(event, context):
    config = boto3.client('config')
    rds = boto3.client('rds')
    
    # Get RDS instance from Config
    configuration_item = json.loads(event['configurationItem'])
    db_instance_id = configuration_item['resourceId']
    
    # Check encryption
    response = rds.describe_db_instances(
        DBInstanceIdentifier=db_instance_id
    )
    db = response['DBInstances'][0]
    
    if not db.get('StorageEncrypted'):
        return {
            'compliance_type': 'NON_COMPLIANT',
            'annotation': 'RDS instance is not encrypted (PCI-DSS 3.4)'
        }
    
    # Verify KMS key is from approved list
    kms_key_id = db.get('KmsKeyId')
    approved_keys = [
        'arn:aws:kms:us-east-1:123456789012:key/abcd-1234',  # PCI prod key
        'arn:aws:kms:us-west-2:123456789012:key/efgh-5678',  # PCI DR key
    ]
    
    if kms_key_id not in approved_keys:
        return {
            'compliance_type': 'NON_COMPLIANT',
            'annotation': f'RDS encrypted with non-approved key: {kms_key_id}'
        }
    
    # Verify backup encryption
    if not db.get('BackupRetentionPeriod') or db['BackupRetentionPeriod'] < 7:
        return {
            'compliance_type': 'NON_COMPLIANT',
            'annotation': 'RDS backup retention must be >= 7 days (PCI-DSS 3.1)'
        }
    
    return {
        'compliance_type': 'COMPLIANT',
        'annotation': 'RDS instance meets PCI-DSS encryption requirements'
    }
```

**OPA Policy for Kubernetes (Financial Services):**

```rego
package kubernetes.admission

# Deny pods without resource limits (prevent noisy neighbor)
deny[msg] {
  input.request.kind.kind == "Pod"
  container := input.request.object.spec.containers[_]
  not container.resources.limits.cpu
  msg := sprintf("Container '%s' must have CPU limit", [container.name])
}

# Require pod security context (non-root, read-only root filesystem)
deny[msg] {
  input.request.kind.kind == "Pod"
  not input.request.object.spec.securityContext.runAsNonRoot
  msg := "Pod must run as non-root user (PCI-DSS 2.2.4)"
}

# Deny privileged containers
deny[msg] {
  input.request.kind.kind == "Pod"
  container := input.request.object.spec.containers[_]
  container.securityContext.privileged
  msg := sprintf("Container '%s' cannot run in privileged mode", [container.name])
}

# Require image signing verification
deny[msg] {
  input.request.kind.kind == "Pod"
  container := input.request.object.spec.containers[_]
  image := container.image
  not image_signed(image)
  msg := sprintf("Image '%s' must be signed with approved key", [image])
}

image_signed(image) {
  # Query Sigstore/Cosign via external data
  response := http.send({
    "method": "POST",
    "url": "https://cosign-verifier.bank.com/verify",
    "body": {"image": image}
  })
  response.status_code == 200
  response.body.signed == true
}

# Require network policy for all namespaces
deny[msg] {
  input.request.kind.kind == "Namespace"
  namespace := input.request.object.metadata.name
  not namespace_has_network_policy(namespace)
  msg := sprintf("Namespace '%s' must have a NetworkPolicy defined", [namespace])
}
```

### Cloud Security Posture Management

**CSPM Tools Comparison:**

| Capability | Prisma Cloud (Palo Alto) | Wiz | Orca Security | Cloud Custodian |
|------------|-------------------------|-----|---------------|-----------------|
| Multi-cloud support | AWS, Azure, GCP, Alibaba | AWS, Azure, GCP, OCI | AWS, Azure, GCP | AWS (+ limited Azure) |
| Agentless scanning | Yes | Yes | Yes | N/A (API-based) |
| Vulnerability mgmt | Yes | Yes (w/ SCA) | Yes | No |
| IaC scanning | Yes (Checkov) | Yes | Limited | Yes |
| Runtime protection | Yes (Defender) | Yes | Yes | No |
| Pricing model | Per-resource | Per-workload | Per-workload | Open source |
| Best for | Enterprises w/ Palo firewalls | Cloud-native startups | Mid-market banks | Custom automation |

**CSPM Implementation Pattern:**

```
┌──────────────────────────────────────────────────────────────┐
│                  Cloud Accounts (AWS/Azure/GCP)              │
│                                                              │
│  Read-only access (SecurityAudit role, no write)            │
└────────────────────────────┬─────────────────────────────────┘
                             │ API Polling (every 15 min)
┌────────────────────────────▼─────────────────────────────────┐
│                        CSPM Platform                         │
│                                                              │
│  Configuration Assessment:                                   │
│  - CIS Benchmarks (AWS, Azure, GCP)                          │
│  - PCI-DSS technical requirements                            │
│  - NIST CSF controls                                         │
│  - Custom policies (bank-specific)                           │
│                                                              │
│  Findings:                                                   │
│  - 1,247 total findings                                      │
│  -   42 critical (unencrypted S3, public RDS)                │
│  -  315 high (missing MFA, overly permissive IAM)            │
│  -  890 medium/low                                           │
│                                                              │
│  Drift Detection:                                            │
│  - Terraform state vs. actual config                         │
│  - Alert on out-of-band changes                              │
└────────────────────────────┬─────────────────────────────────┘
                             │ Webhooks / API
┌────────────────────────────▼─────────────────────────────────┐
│                     Integration Layer                        │
│                                                              │
│  - Jira (auto-create tickets for critical findings)          │
│  - Slack (daily digest to #security channel)                 │
│  - PagerDuty (alert on new critical findings)                │
│  - ServiceNow (CMDB enrichment)                              │
│  - Splunk (SIEM correlation)                                 │
└──────────────────────────────────────────────────────────────┘
```

### Compliance Dashboard and Reporting

**Executive Compliance Dashboard (PowerBI/Tableau):**

```
┌──────────────────────── Compliance Posture ────────────────────────┐
│                                                                    │
│  Overall Compliance Score: 94% ▲ 2%                                │
│  ■■■■■■■■■■■■■■■■■■□□                                              │
│                                                                    │
│  By Framework:                    By Environment:                  │
│  PCI-DSS:       98% (Target: 100%)   Production:   97%             │
│  SOX:           96% (Target: 100%)   UAT:          93%             │
│  GDPR:          92% (Target: 95%)    Development:  87%             │
│  SOC 2 Type II: 95% (Target: 98%)                                  │
│                                                                    │
├────────────────────── Open Findings ──────────────────────────────┤
│                                                                    │
│  Critical: 3 (↓2 from last week)                                   │
│    • S3 bucket 'customer-data' publicly accessible (14 days open)  │
│    • RDS instance unencrypted in prod-payments (7 days open)       │
│    • Root account without MFA (3 days open)                        │
│                                                                    │
│  High: 18 (↑4 from last week)                                      │
│  Medium: 127                                                       │
│                                                                    │
├────────────────────── Remediation Velocity ──────────────────────┤
│                                                                    │
│  Mean Time to Remediate (MTTR):                                    │
│    Critical: 5.2 days (SLA: 7 days) ✓                              │
│    High: 22 days (SLA: 30 days) ✓                                  │
│    Medium: 68 days (SLA: 90 days) ✓                                │
│                                                                    │
│  Overdue Items: 2 (both with approved exceptions)                  │
│                                                                    │
├────────────────────── Audit Readiness ───────────────────────────┤
│                                                                    │
│  Next Audits:                                                      │
│    SOC 2 Type II: June 2026 (30 days)                              │
│    PCI-DSS QSA:   July 2026 (45 days)                              │
│                                                                    │
│  Evidence Collection: 94% complete                                 │
│    ■■■■■■■■■■■■■■■■■■■□                                            │
│                                                                    │
│  Automated Evidence:  3,247 artifacts collected this quarter       │
│  Manual Evidence Required: 12 documents (links below)              │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 9.9 Disaster Recovery and Business Continuity

### DR Strategies for Cloud

**RPO/RTO Requirements by System Tier:**

| System Tier | Examples | RPO | RTO | DR Strategy | Estimated Cost |
|-------------|----------|-----|-----|-------------|----------------|
| Tier 0 (Critical) | Payment processing, fraud detection | 0 sec | <1 min | Active-Active multi-region | $$$$$ |
| Tier 1 (Essential) | Core banking, mobile app backend | <1 min | <15 min | Hot standby (pilot light+) | $$$$ |
| Tier 2 (Important) | CRM, lending origination | <15 min | <4 hours | Warm standby | $$$ |
| Tier 3 (Standard) | Internal tools, reporting | <1 hour | <24 hours | Cold standby / backup & restore | $$ |
| Tier 4 (Non-essential) | Development/test environments | <24 hours | <72 hours | Rebuild from IaC | $ |

### Multi-Region Failover Architecture

**Payment Processing (Active-Active):**

```
Primary Region (us-east-1)                Secondary Region (us-west-2)
─────────────────────────                 ──────────────────────────

┌─────────────────────┐                   ┌─────────────────────┐
│  Route 53 (Global)  │◄─────────────────►│  Route 53 (Global)  │
│  Latency-based +    │   Health checks   │  Failover routing   │
│  Weighted routing   │   every 30 sec    │                     │
└──────────┬──────────┘                   └──────────┬──────────┘
           │                                         │
           │  50% traffic                            │  50% traffic
           │                                         │
┌──────────▼──────────┐                   ┌──────────▼──────────┐
│  ALB                │                   │  ALB                │
│  (3 AZs)            │                   │  (3 AZs)            │
└──────────┬──────────┘                   └──────────┬──────────┘
           │                                         │
┌──────────▼──────────┐                   ┌──────────▼──────────┐
│  EKS Cluster        │                   │  EKS Cluster        │
│  - 20 nodes         │                   │  - 20 nodes         │
│  - Payment service  │                   │  - Payment service  │
│  - Fraud detection  │                   │  - Fraud detection  │
└──────────┬──────────┘                   └──────────┬──────────┘
           │                                         │
           │                                         │
┌──────────▼──────────┐   Replication    ┌──────────▼──────────┐
│  Aurora Global DB   │◄────────────────►│  Aurora Global DB   │
│  (Primary)          │  <1 sec lag       │  (Secondary)        │
│  - Transactions     │                   │  - Transactions     │
│  - Customer data    │                   │  - Customer data    │
│  - Can promote      │                   │  - Read replica     │
│    to standalone    │                   │  - Auto-promote on  │
│                     │                   │    primary failure  │
└─────────────────────┘                   └─────────────────────┘
           │                                         │
┌──────────▼──────────┐   Replication    ┌──────────▼──────────┐
│  DynamoDB Global    │◄────────────────►│  DynamoDB Global    │
│  Tables             │  Active-active    │  Tables             │
│  - Session data     │  writes both      │  - Session data     │
│  - Real-time state  │  regions          │  - Real-time state  │
└─────────────────────┘                   └─────────────────────┘

Cross-Region VPC Peering (encrypted)
AWS Transit Gateway Inter-Region peering

Failover Triggers:
- Route 53 health check failures (3 consecutive)
- Manual failover via runbook
- CloudWatch synthetic monitoring alerts
- Load balancer 5XX error rate >5%

Failover Time: <60 seconds (DNS TTL 60 sec, automatic)
```

### Data Replication Strategies

**Synchronous vs. Asynchronous Replication:**

```
Synchronous (Zero RPO)
──────────────────────

Application ──► Write ──► Primary DB ──► Replicate ──► Secondary DB
                 │                          │                │
                 │                          │                │
                 └────── Wait for both ─────┴────────────────┘
                         ACK before commit

Pros: No data loss (RPO=0)
Cons: Higher latency (cross-region: +50-100ms), throughput impact
Use Case: Financial transactions, payments


Asynchronous (Non-Zero RPO)
───────────────────────────

Application ──► Write ──► Primary DB ──► Replicate ──► Secondary DB
                 │            │                             │
                 │            │                             │
                 └────ACK─────┘         (background)        ▼
                                                     Eventually
                                                     consistent

Pros: Low latency, no performance impact
Cons: Potential data loss during outage (RPO: seconds to minutes)
Use Case: Reporting, analytics, non-critical systems
```

**Aurora Global Database Replication:**

- Physical replication (redo log shipping, not logical SQL replication)
- Typical lag: <1 second (99th percentile)
- Replicates to up to 5 secondary regions
- Secondary region promotion: ~1 minute (managed failover)
- No impact on primary region performance

### DR Testing Approaches

**Annual DR Test Schedule:**

| Month | Test Type | Scope | Duration | Success Criteria |
|-------|-----------|-------|----------|------------------|
| Jan | Tabletop exercise | All critical systems | 4 hours | 100% team participation |
| Apr | Backup restore test | Random Tier 1 system | 1 day | RTO met, data integrity verified |
| Jul | Full regional failover | Payment processing only | 8 hours | RPO/RTO met, <1% transaction loss |
| Oct | Organization-wide DR drill | All systems (Tier 0-2) | 2 days | All systems online, <5% SLA impact |

**Quarterly | Automated DR verification (Chaos Engineering):**

```python
# AWS Fault Injection Simulator (FIS) experiment

{
  "description": "Quarterly DR Test - Simulate AZ failure",
  "targets": {
    "prod-asg": {
      "resourceType": "aws:ec2:autoscaling-group",
      "resourceArns": ["arn:aws:autoscaling:us-east-1:123456789012:autoScalingGroup:..."],
      "selectionMode": "ALL"
    }
  },
  "actions": {
    "terminate-instances-az-a": {
      "actionId": "aws:ec2:terminate-instances",
      "parameters": {
        "availabilityZone": "us-east-1a"
      },
      "target": "prod-asg"
    }
  },
  "stopConditions": [{
    "source": "aws:cloudwatch:alarm",
    "value": "arn:aws:cloudwatch:us-east-1:123456789012:alarm:HighErrorRate"
  }],
  "roleArn": "arn:aws:iam::123456789012:role/FISExperimentRole",
  "tags": {
    "Test": "DR-Quarterly",
    "ChangeTicket": "CHG0012345"
  }
}
```

**Post-Test Validation:**

1. Verify all services recovered to healthy state
2. Check data consistency (transaction reconciliation)
3. Review logs for errors or warnings
4. Validate monitoring and alerting triggered correctly
5. Document lessons learned and update runbooks
6. Report to executive leadership and regulators (if required)

### Runbook Automation

**Failover Runbook (AWS Systems Manager Automation):**

```yaml
# SSM Automation Document: Regional Failover for Payment Service

schemaVersion: '0.3'
description: 'Failover payment processing from us-east-1 to us-west-2'
parameters:
  ApprovalToken:
    type: String
    description: 'CAB approval ticket number'
  NotificationTopic:
    type: String
    default: 'arn:aws:sns:us-east-1:123456789012:DR-Notifications'

mainSteps:
  - name: VerifyApproval
    action: 'aws:approve'
    inputs:
      Message: 'Approve failover to us-west-2? Approval token: {{ApprovalToken}}'
      MinRequiredApprovals: 2
      Approvers:
        - 'arn:aws:iam::123456789012:role/DR-Approver'
    
  - name: NotifyStart
    action: 'aws:publish SNSMessage'
    inputs:
      TopicArn: '{{NotificationTopic}}'
      Message: 'DR Failover initiated for payment service. Approval: {{ApprovalToken}}'
  
  - name: PromoteAuroraSecondary
    action: 'aws:executeAwsApi'
    inputs:
      Service: rds
      Api: FailoverGlobalCluster
      GlobalClusterIdentifier: 'payment-global-cluster'
      TargetDbClusterIdentifier: 'payment-cluster-us-west-2'
    
  - name: WaitForDatabasePromotion
    action: 'aws:waitForAwsResourceProperty'
    inputs:
      Service: rds
      Api: DescribeDBClusters
      DBClusterIdentifier: 'payment-cluster-us-west-2'
      PropertySelector: '$.DBClusters[0].Status'
      DesiredValues: ['available']
  
  - name: UpdateRoute53
    action: 'aws:executeAwsApi'
    inputs:
      Service: route53
      Api: ChangeResourceRecordSets
      HostedZoneId: 'Z1234567890ABC'
      ChangeBatch:
        Changes:
          - Action: UPSERT
            ResourceRecordSet:
              Name: 'payment-api.bank.com'
              Type: A
              SetIdentifier: 'us-west-2-primary'
              Weight: 100
              AliasTarget:
                HostedZoneId: 'Z2ABCD1234EFGH'
                DNSName: 'alb-us-west-2.elb.amazonaws.com'
                EvaluateTargetHealth: true
  
  - name: ScaleUpCapacity
    action: 'aws:executeAwsApi'
    inputs:
      Service: autoscaling
      Api: SetDesiredCapacity
      AutoScalingGroupName: 'payment-service-us-west-2'
      DesiredCapacity: 20  # Match primary region capacity
  
  - name: WaitForHealthyInstances
    action: 'aws:waitForAwsResourceProperty'
    inputs:
      Service: elbv2
      Api: DescribeTargetHealth
      TargetGroupArn: 'arn:aws:elasticloadbalancing:us-west-2:123456789012:targetgroup/payment'
      PropertySelector: '$.TargetHealthDescriptions[?(@.TargetHealth.State == "healthy")] | length(@)'
      DesiredValues: ['20']
  
  - name: RunSmokeTests
    action: 'aws:runCommand'
    inputs:
      DocumentName: 'AWS-RunShellScript'
      InstanceIds: ['i-smoke-test-runner']
      Parameters:
        commands:
          - 'cd /opt/tests'
          - './smoke-test.sh --env production --region us-west-2'
  
  - name: ValidateSmokeTests
    action: 'aws:assertAwsResourceProperty'
    inputs:
      Service: ssm
      Api: GetCommandInvocation
      CommandId: '{{RunSmokeTests.CommandId}}'
      InstanceId: 'i-smoke-test-runner'
      PropertySelector: '$.Status'
      DesiredValues: ['Success']
  
  - name: UpdateStatusPage
    action: 'aws:executeScript'
    inputs:
      Runtime: python3.8
      Handler: update_status
      Script: |
        import boto3, requests
        def update_status(events, context):
          requests.post('https://status.bank.com/api/update',
            json={'status': 'operational', 'message': 'Failover complete'})
  
  - name: NotifyComplete
    action: 'aws:publish SNSMessage'
    inputs:
      TopicArn: '{{NotificationTopic}}'
      Message: |
        DR Failover to us-west-2 SUCCESSFUL
        
        Database promotion: COMPLETE
        DNS update: COMPLETE
        Capacity scaling: COMPLETE (20 instances healthy)
        Smoke tests: PASSED
        
        Payment service now operating from us-west-2
        Approval: {{ApprovalToken}}

outputs:
  - PromoteAuroraSecondary.Output
  - RunSmokeTests.Output
```

---

## Summary

Cloud infrastructure security for financial services demands a comprehensive, defense-in-depth approach spanning:

1. **Regulatory Compliance**: Understanding OCC, FFIEC, and EBA guidance; implementing shared responsibility model appropriately.

2. **Architecture**: Multi-region, highly available designs with appropriate network segmentation and landing zone governance.

3. **Identity**: Zero Trust with federated identity, ABAC policies, PAM, and JIT access patterns.

4. **Data Protection**: Encryption at rest and in transit with HSMs for payment data, comprehensive secrets management, and crypto-agility for post-quantum readiness.

5. **Network Security**: Layered controls including WAF, API security, mTLS, DNSSEC, and micro-segmentation.

6. **DevSecOps**: Secure SDLC with automated security gates, IaC scanning, container security, and supply chain verification (SLSA).

7. **SecOps**: 24x7 SOC with SIEM, SOAR, threat hunting, and documented incident response playbooks.

8. **Compliance Automation**: Policy as Code, CSPM, continuous compliance monitoring, and evidence collection for audits.

9. **DR/BC**: RPO/RTO-driven architecture with automated failover, regular testing, and runbook automation.

Financial institutions must balance innovation velocity with regulatory requirements and risk management. Cloud adoption is no longer optional but requires thoughtful architecture, robust security controls, and continuous validation to meet the trust expectations of customers and regulators.
