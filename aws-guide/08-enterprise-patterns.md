# Part 8: Enterprise Patterns

---

## 8.1 Landing Zone Architecture

### AWS Control Tower

```
Management Account (root)
│
├── Control Tower Managed
│   ├── Security OU
│   │   ├── Log Archive Account
│   │   │   ├── S3: CloudTrail logs (all accounts)
│   │   │   ├── S3: Config snapshots (all accounts)
│   │   │   └── S3: VPC Flow Logs (all accounts)
│   │   └── Audit Account
│   │       ├── GuardDuty delegated admin
│   │       ├── Security Hub delegated admin
│   │       └── Cross-account audit role
│   │
│   ├── Infrastructure OU
│   │   ├── Network Account
│   │   │   ├── Transit Gateway (shared via RAM)
│   │   │   ├── Direct Connect
│   │   │   ├── Route 53 private hosted zones
│   │   │   └── Network Firewall
│   │   └── Shared Services Account
│   │       ├── ECR (shared container registry)
│   │       ├── CodePipeline / CodeBuild
│   │       └── Active Directory Connector
│   │
│   └── Workloads OU
│       ├── Production OU
│       │   └── Account per application/team
│       ├── Staging OU
│       │   └── Account per application/team
│       └── Development OU
│           └── Account per application/team
│
└── Sandbox OU (optional)
    └── Developer experimentation accounts
```

### Control Tower Guardrails

| Category | Guardrail | Type |
|----------|-----------|------|
| **Data residency** | Deny access to non-approved regions | SCP (preventive) |
| **Network** | Deny internet access to VPCs without approval | SCP (preventive) |
| **Encryption** | Detect unencrypted EBS volumes | Config Rule (detective) |
| **Logging** | Deny CloudTrail modification | SCP (preventive) |
| **IAM** | Deny creation of IAM users with console access | SCP (preventive) |
| **S3** | Deny public S3 buckets | SCP (preventive) |
| **EC2** | Detect EC2 instances without required tags | Config Rule (detective) |
| **RDS** | Detect RDS instances without encryption | Config Rule (detective) |

---

## 8.2 Multi-Account Networking

### Transit Gateway Architecture

```
┌───────────────────────────────────────────────────────────┐
│                    Network Account                          │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              Transit Gateway                          │  │
│  │                                                       │  │
│  │  Route Tables:                                       │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐│  │
│  │  │ Production   │ │ Non-Prod     │ │ Shared       ││  │
│  │  │ RT           │ │ RT           │ │ Services RT  ││  │
│  │  │              │ │              │ │              ││  │
│  │  │ → Shared Svc │ │ → Shared Svc │ │ → All VPCs   ││  │
│  │  │ → On-prem    │ │ → Shared Svc │ │ → On-prem    ││  │
│  │  │ → Firewall   │ │   (no prod)  │ │              ││  │
│  │  └──────────────┘ └──────────────┘ └──────────────┘│  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────┐                                     │
│  │ Network Firewall   │ (inspect east-west traffic)        │
│  │ / Inspection VPC   │                                     │
│  └───────────────────┘                                     │
└───────────────────────────────────────────────────────────┘
       │           │           │           │
  ┌────▼───┐  ┌────▼───┐  ┌────▼───┐  ┌────▼──────┐
  │Prod VPC│  │Stg VPC │  │Dev VPC │  │On-premises│
  └────────┘  └────────┘  └────────┘  └───────────┘
```

### Resource Access Manager (RAM) Sharing

```bash
# Share Transit Gateway with organization
aws ram create-resource-share \
  --name "transit-gateway-share" \
  --resource-arns "arn:aws:ec2:us-east-1:111111111111:transit-gateway/tgw-xxx" \
  --principals "arn:aws:organizations::222222222222:organization/o-xxx" \
  --allow-external-principals false

# Share subnets (for centralized VPC pattern)
aws ram create-resource-share \
  --name "shared-subnets" \
  --resource-arns \
    "arn:aws:ec2:us-east-1:111111111111:subnet/subnet-aaa" \
    "arn:aws:ec2:us-east-1:111111111111:subnet/subnet-bbb" \
  --principals "arn:aws:organizations::222222222222:ou/o-xxx/ou-yyy"
```

---

## 8.3 Disaster Recovery

### DR Strategies

| Strategy | RTO | RPO | Cost | AWS Services |
|----------|-----|-----|------|-------------|
| **Backup & Restore** | Hours | Hours | $ | S3 cross-region, RDS snapshots |
| **Pilot Light** | 10s of minutes | Minutes | $$ | Minimal infra in DR region |
| **Warm Standby** | Minutes | Seconds | $$$ | Scaled-down copy in DR |
| **Multi-Site Active-Active** | Near-zero | Near-zero | $$$$ | Full duplicate in both regions |

### Multi-Region Active-Active Pattern

```
                   ┌───────────────┐
                   │  Route 53     │
                   │  (latency or  │
                   │   failover)   │
                   └───────┬───────┘
                           │
              ┌────────────┼────────────┐
              │                         │
     ┌────────▼────────┐      ┌────────▼────────┐
     │   us-east-1     │      │   eu-west-1     │
     │                  │      │                  │
     │ CloudFront       │      │ CloudFront       │
     │ ALB + ECS/EKS   │      │ ALB + ECS/EKS   │
     │ Aurora Global    │      │ Aurora Global    │
     │ (primary writer) │◄────►│ (read replica)  │
     │ DynamoDB Global  │      │ DynamoDB Global  │
     │ ElastiCache      │      │ ElastiCache      │
     │ S3 (replication) │◄────►│ S3 (replication) │
     └─────────────────┘      └─────────────────┘
```

### Aurora Global Database

```bash
# Create global cluster
aws rds create-global-cluster \
  --global-cluster-identifier "app-global-db" \
  --source-db-cluster-identifier "arn:aws:rds:us-east-1:123456789012:cluster:app-db" \
  --engine aurora-postgresql

# Add secondary region
aws rds create-db-cluster \
  --db-cluster-identifier "app-db-eu" \
  --engine aurora-postgresql \
  --global-cluster-identifier "app-global-db" \
  --region eu-west-1 \
  --availability-zones eu-west-1a eu-west-1b eu-west-1c

# Failover to secondary (planned)
aws rds failover-global-cluster \
  --global-cluster-identifier "app-global-db" \
  --target-db-cluster-identifier "arn:aws:rds:eu-west-1:123456789012:cluster:app-db-eu"
```

---

## 8.4 Well-Architected Review

### Reliability Pillar Checklist

| Check | Service/Feature | Implementation |
|-------|----------------|----------------|
| Multi-AZ deployment | ALB, RDS, ElastiCache | Deploy across 3 AZs |
| Auto-scaling | ASG, ECS, Aurora Serverless | Scale on CPU/request metrics |
| Health checks | ALB target groups | Custom health endpoint |
| Circuit breaker | ECS deployment circuit breaker | Automatic rollback on failure |
| Backup and recovery | RDS snapshots, S3 versioning | Automated daily backups |
| Chaos engineering | AWS FIS (Fault Injection Service) | Monthly game days |
| Dependency management | SQS dead-letter queues | DLQ + alerting |

### Performance Pillar Checklist

| Check | Recommendation |
|-------|---------------|
| Compute right-sizing | Use Compute Optimizer recommendations |
| Database right-sizing | Aurora Serverless v2 for variable workloads |
| Caching | ElastiCache for read-heavy, CloudFront for static |
| CDN | CloudFront for all web traffic |
| Connection pooling | RDS Proxy for Lambda → RDS |
| Async processing | SQS/EventBridge for non-critical paths |

---

## 8.5 AWS CLI Quick Reference

```bash
# Identity
aws sts get-caller-identity
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/Admin --role-session-name mysession

# EC2
aws ec2 describe-instances --filters "Name=tag:env,Values=production" --query 'Reservations[].Instances[].[InstanceId,State.Name,PrivateIpAddress]' --output table
aws ec2 start-instances --instance-ids i-xxx
aws ec2 stop-instances --instance-ids i-xxx

# ECS
aws ecs list-clusters
aws ecs list-services --cluster production
aws ecs update-service --cluster production --service api-service --desired-count 5 --force-new-deployment
aws ecs execute-command --cluster production --task $TASK_ID --container app --interactive --command "/bin/bash"

# EKS
aws eks list-clusters
aws eks update-kubeconfig --name production
aws eks describe-cluster --name production --query 'cluster.{Version:version,Status:status,Endpoint:endpoint}'

# Lambda
aws lambda invoke --function-name process-order --payload '{"orderId":"123"}' output.json
aws lambda list-functions --query 'Functions[].[FunctionName,Runtime,MemorySize]' --output table

# S3
aws s3 ls s3://bucket-name/prefix/ --human-readable --summarize
aws s3 sync ./dist s3://static-bucket/ --delete --cache-control "max-age=31536000"

# RDS
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,Engine,DBInstanceStatus]' --output table
aws rds create-db-snapshot --db-instance-identifier prod-db --db-snapshot-identifier prod-db-manual-$(date +%Y%m%d)

# CloudWatch
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-xxx --start-time $(date -u -d '1 hour ago' +%FT%TZ) --end-time $(date -u +%FT%TZ) --period 300 --statistics Average

# SSM (Session Manager)
aws ssm start-session --target i-xxx
aws ssm send-command --instance-ids i-xxx --document-name "AWS-RunShellScript" --parameters 'commands=["df -h"]'

# Secrets
aws secretsmanager get-secret-value --secret-id prod/api/db-password --query SecretString --output text
```

---

*This completes the AWS Knowledge Base.*

*Return to [Index](00-index.md)*
