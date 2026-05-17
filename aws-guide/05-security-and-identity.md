# Part 5: Security and Identity

---

## 5.1 IAM Architecture

### IAM Policy Evaluation

```
Request
  │
  ▼
┌──────────────────────────┐
│ 1. Explicit Deny?         │───► YES → DENY
│    (any policy)           │
└──────────┬───────────────┘
           │ NO
           ▼
┌──────────────────────────┐
│ 2. SCP Allow?             │───► NO → DENY (implicit)
│    (Organizations)        │
└──────────┬───────────────┘
           │ YES
           ▼
┌──────────────────────────┐
│ 3. Resource Policy Allow? │───► YES → ALLOW (cross-account)
│    (bucket policy, etc.)  │
└──────────┬───────────────┘
           │ NO explicit allow
           ▼
┌──────────────────────────┐
│ 4. Identity Policy Allow? │───► NO → DENY (implicit)
│    (user/role policy)     │
└──────────┬───────────────┘
           │ YES
           ▼
┌──────────────────────────┐
│ 5. Permission Boundary?   │───► NOT in boundary → DENY
│    (if set)               │
└──────────┬───────────────┘
           │ IN boundary
           ▼
┌──────────────────────────┐
│ 6. Session Policy?        │───► NOT allowed → DENY
│    (if AssumeRole used)   │
└──────────┬───────────────┘
           │
           ▼
        ALLOW
```

### IAM Best Practices

| Practice | Implementation |
|----------|---------------|
| **No root access** | MFA on root, no access keys, use IAM Identity Center |
| **Least privilege** | Start with zero permissions, add based on need |
| **Use roles, not users** | Roles for services, SSO for humans |
| **Permission boundaries** | Cap maximum permissions for delegated admins |
| **SCPs** | Organization-level guardrails |
| **Condition keys** | Restrict by IP, VPC, MFA, region, tag |
| **Regular review** | IAM Access Analyzer, credential report |

### Common IAM Policies

```json
// Role for EKS pods (IRSA — IAM Roles for Service Accounts)
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::data-bucket",
        "arn:aws:s3:::data-bucket/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/env": "production"
        }
      }
    }
  ]
}

// Trust policy for EKS IRSA
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:sub": "system:serviceaccount:production:api-service"
        }
      }
    }
  ]
}

// SCP: Deny actions outside allowed regions
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "sts:*",
        "support:*",
        "budgets:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2", "eu-west-1"]
        }
      }
    }
  ]
}

// Permission boundary for developer roles
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "dynamodb:*",
        "lambda:*",
        "logs:*",
        "sqs:*",
        "sns:*",
        "ecr:*",
        "ecs:*"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateAccessKey",
        "organizations:*",
        "account:*"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## 5.2 AWS Organizations and SCPs

### Multi-Account Strategy

```
Root
├── Security OU
│   ├── Log Archive Account (centralized logging)
│   ├── Security Tooling Account (GuardDuty, SecurityHub, Config)
│   └── Audit Account (read-only cross-account access)
│
├── Infrastructure OU
│   ├── Network Account (Transit Gateway, Direct Connect)
│   ├── Shared Services Account (AD, DNS, CI/CD)
│   └── Backup Account (centralized backups)
│
├── Workloads OU
│   ├── Production OU
│   │   ├── Prod-App-1 Account
│   │   ├── Prod-App-2 Account
│   │   └── Prod-Data Account
│   ├── Staging OU
│   │   └── Staging Account(s)
│   └── Development OU
│       └── Dev Account(s)
│
├── Sandbox OU
│   └── Developer sandbox accounts
│
└── Suspended OU
    └── Decommissioned accounts
```

---

## 5.3 Security Services

### Security Services Matrix

| Service | Category | What It Does |
|---------|----------|-------------|
| **GuardDuty** | Threat Detection | ML-based threat detection across CloudTrail, VPC Flow Logs, DNS |
| **Security Hub** | Posture Management | Aggregates findings, CIS/PCI compliance checks |
| **Inspector** | Vulnerability Mgmt | Automated vulnerability scanning for EC2, Lambda, ECR |
| **Config** | Compliance | Tracks resource configuration changes, evaluates rules |
| **CloudTrail** | Audit | API call logging across all AWS services |
| **Macie** | Data Security | ML-based sensitive data discovery in S3 |
| **IAM Access Analyzer** | Access Analysis | Identifies resources shared externally |
| **Detective** | Investigation | Visualizes and investigates security findings |
| **KMS** | Encryption | Key management for encryption at rest |
| **Secrets Manager** | Secrets | Rotate and manage secrets, database credentials |
| **WAF** | Web Protection | Layer 7 firewall for CloudFront, ALB, API Gateway |
| **Shield** | DDoS | DDoS protection (Standard = free, Advanced = managed) |
| **Firewall Manager** | Central Mgmt | Centrally manage WAF, SG, Network Firewall policies |
| **Network Firewall** | Network Security | Stateful inspection, IDS/IPS for VPC traffic |

### GuardDuty Configuration

```bash
# Enable GuardDuty with all protection features
aws guardduty create-detector \
  --enable \
  --finding-publishing-frequency FIFTEEN_MINUTES \
  --data-sources '{
    "S3Logs": {"Enable": true},
    "Kubernetes": {"AuditLogs": {"Enable": true}},
    "MalwareProtection": {"ScanEc2InstanceWithFindings": {"EbsVolumes": true}},
    "RuntimeMonitoring": {"Enable": true}
  }'

# Enable across organization (from delegated admin)
aws guardduty enable-organization-admin-account \
  --admin-account-id 123456789012
```

---

## 5.4 Encryption

### Encryption at Rest

| Service | Default | Recommended | Key Type |
|---------|---------|-------------|----------|
| S3 | SSE-S3 (AES-256) | SSE-KMS | CMK |
| EBS | Not encrypted | Encrypted (account default) | CMK |
| RDS | Not encrypted | Encrypted | CMK |
| DynamoDB | AWS owned key | CMK | CMK |
| EFS | Not encrypted | Encrypted | CMK |
| Lambda env vars | AWS managed | CMK | CMK |
| Secrets Manager | AWS managed | CMK | CMK |

### KMS Key Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/KeyAdminRole"
      },
      "Action": [
        "kms:Create*",
        "kms:Describe*",
        "kms:Enable*",
        "kms:List*",
        "kms:Put*",
        "kms:Update*",
        "kms:Revoke*",
        "kms:Disable*",
        "kms:Get*",
        "kms:Delete*",
        "kms:TagResource",
        "kms:UntagResource",
        "kms:ScheduleKeyDeletion",
        "kms:CancelKeyDeletion"
      ],
      "Resource": "*"
    },
    {
      "Sid": "KeyUsage",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/AppRole"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## 5.5 Security Best Practices Checklist

| Category | Check | Implementation |
|----------|-------|---------------|
| **Identity** | No root API keys | Delete root access keys |
| **Identity** | MFA everywhere | Enforce MFA via SCP/Conditional Access |
| **Identity** | SSO for humans | IAM Identity Center + external IdP |
| **Network** | No public subnets for data | Private subnets + NAT Gateway |
| **Network** | VPC endpoints for AWS services | Interface endpoints for S3, ECR, STS |
| **Encryption** | Default EBS encryption | Account-level setting |
| **Encryption** | S3 bucket encryption | Bucket policy enforcing SSE-KMS |
| **Logging** | CloudTrail in all regions | Organization trail to log archive |
| **Logging** | VPC Flow Logs enabled | All VPCs, sent to S3 + CloudWatch |
| **Detection** | GuardDuty enabled | All accounts, all regions |
| **Compliance** | AWS Config enabled | All regions, conformance packs |
| **Response** | Security Hub aggregation | Delegated admin in security account |

---

*Next: [Part 6 — Application Services](06-application-services.md)*
