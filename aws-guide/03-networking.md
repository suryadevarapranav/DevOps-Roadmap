# Part 3: Networking

---

## 3.1 VPC Architecture

### VPC Components

```
┌──────────────────── VPC (10.0.0.0/16) ────────────────────┐
│                                                              │
│  ┌──── AZ-a ─────┐  ┌──── AZ-b ─────┐  ┌──── AZ-c ─────┐│
│  │                │  │                │  │                ││
│  │ Public Subnet  │  │ Public Subnet  │  │ Public Subnet  ││
│  │ 10.0.1.0/24   │  │ 10.0.2.0/24   │  │ 10.0.3.0/24   ││
│  │ (ALB, NAT GW) │  │ (ALB, NAT GW) │  │ (ALB)          ││
│  │                │  │                │  │                ││
│  │ Private Subnet │  │ Private Subnet │  │ Private Subnet ││
│  │ 10.0.11.0/24  │  │ 10.0.12.0/24  │  │ 10.0.13.0/24  ││
│  │ (App/EKS)     │  │ (App/EKS)     │  │ (App/EKS)     ││
│  │                │  │                │  │                ││
│  │ Data Subnet    │  │ Data Subnet    │  │ Data Subnet    ││
│  │ 10.0.21.0/24  │  │ 10.0.22.0/24  │  │ 10.0.23.0/24  ││
│  │ (RDS, ElastiC) │  │ (RDS, ElastiC) │  │ (RDS, ElastiC) ││
│  └────────────────┘  └────────────────┘  └────────────────┘│
│                                                              │
│  ┌────────────┐  ┌────────────┐  ┌─────────────────────┐  │
│  │ Internet   │  │ NAT        │  │ VPC Endpoints       │  │
│  │ Gateway    │  │ Gateway    │  │ (S3, DynamoDB, ECR, │  │
│  │            │  │ (per AZ)   │  │  STS, Logs, etc.)   │  │
│  └────────────┘  └────────────┘  └─────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### CIDR Planning Best Practices

| Principle | Recommendation |
|-----------|---------------|
| VPC size | /16 (65,536 IPs) for production |
| Subnet size | /24 (251 usable) for most; /20 for EKS pods |
| Reserved IPs | AWS reserves 5 per subnet (.0, .1, .2, .3, .255) |
| No overlap | Never overlap CIDRs between VPCs or with on-prem |
| Growth | Plan for 3-5x current capacity |
| Secondary CIDR | Supported (up to 5 per VPC) for expansion |

---

## 3.2 Security Groups and NACLs

| Feature | Security Groups | Network ACLs |
|---------|----------------|-------------|
| **Level** | ENI (instance) | Subnet |
| **State** | Stateful (return traffic auto-allowed) | Stateless (must allow both directions) |
| **Rules** | Allow only | Allow and Deny |
| **Evaluation** | All rules evaluated | Rules evaluated in order (by number) |
| **Default** | Deny all inbound, allow all outbound | Allow all |
| **Limit** | 60 rules per SG, 5 SGs per ENI | 20 rules per NACL |

```bash
# Create security group
aws ec2 create-security-group \
  --group-name "api-service-sg" \
  --description "API service security group" \
  --vpc-id vpc-abc123

# Allow HTTPS from ALB security group
aws ec2 authorize-security-group-ingress \
  --group-id sg-111 \
  --protocol tcp \
  --port 8080 \
  --source-group sg-222    # ALB security group (SG-to-SG reference)

# Allow outbound to specific CIDR
aws ec2 authorize-security-group-egress \
  --group-id sg-111 \
  --protocol tcp \
  --port 5432 \
  --cidr 10.0.21.0/24     # Database subnet
```

---

## 3.3 VPC Connectivity

### Transit Gateway

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ VPC Prod │     │ VPC Dev  │     │ VPC Shared│
│10.1.0.0  │     │10.2.0.0  │     │10.0.0.0   │
└────┬─────┘     └────┬─────┘     └────┬──────┘
     │                │                 │
     └────────┬───────┴─────────────────┘
              │
     ┌────────▼────────┐
     │ Transit Gateway │
     │                 │
     │ Route Tables:   │
     │  • Prod RT      │──── On-prem ────► VPN/DX
     │  • Dev RT       │
     │  • Shared RT    │
     └─────────────────┘
```

```bash
# Create Transit Gateway
aws ec2 create-transit-gateway \
  --description "Hub Transit Gateway" \
  --options AmazonSideAsn=64512,AutoAcceptSharedAttachments=enable,DefaultRouteTableAssociation=disable,DefaultRouteTablePropagation=disable,DnsSupport=enable

# Attach VPC
aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id tgw-abc123 \
  --vpc-id vpc-prod \
  --subnet-ids subnet-az-a subnet-az-b subnet-az-c
```

### VPC Endpoints

| Type | Services | Cost | Mechanism |
|------|----------|------|-----------|
| **Gateway** | S3, DynamoDB | Free | Route table entry |
| **Interface** | 100+ services (ECR, STS, SSM, CloudWatch, etc.) | ~$0.01/hr + $0.01/GB | ENI with private IP |
| **Gateway LB** | Third-party appliances | Per-hour + per-GB | GWLB endpoint |

```bash
# Gateway endpoint for S3 (free)
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-abc123 \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-private

# Interface endpoint for ECR (private pull)
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-abc123 \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.ecr.dkr \
  --subnet-ids subnet-az-a subnet-az-b \
  --security-group-ids sg-vpce \
  --private-dns-enabled
```

---

## 3.4 Load Balancing

### ALB vs NLB vs GWLB

| Feature | ALB | NLB | GWLB |
|---------|-----|-----|------|
| **Layer** | 7 (HTTP/HTTPS) | 4 (TCP/UDP/TLS) | 3 (IP) |
| **Latency** | ~10ms added | ~1ms added | Inline |
| **Static IP** | No (use Global Accelerator) | Yes | N/A |
| **WebSocket** | Yes | Yes (TCP) | N/A |
| **gRPC** | Yes | Yes (TCP) | N/A |
| **WAF** | Yes | No | No |
| **Path routing** | Yes | No | No |
| **TLS termination** | Yes | Yes (TLS listener) | No |
| **Use case** | Web apps, APIs | TCP services, IoT, gaming | Firewalls, IDS/IPS |

### ALB Configuration

```bash
# Create ALB
aws elbv2 create-load-balancer \
  --name "api-alb" \
  --type application \
  --subnets subnet-pub-a subnet-pub-b subnet-pub-c \
  --security-groups sg-alb

# Create target group
aws elbv2 create-target-group \
  --name "api-targets" \
  --protocol HTTP \
  --port 8080 \
  --vpc-id vpc-abc123 \
  --target-type ip \
  --health-check-path "/health" \
  --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# Create HTTPS listener with rules
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTPS \
  --port 443 \
  --certificates CertificateArn=$ACM_CERT_ARN \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
```

---

## 3.5 Route 53 and CloudFront

### Route 53 Routing Policies

| Policy | Use Case | Example |
|--------|----------|---------|
| **Simple** | Single resource | `api.example.com` → ALB |
| **Weighted** | Traffic splitting | 90% v1, 10% v2 |
| **Latency** | Lowest latency region | Route to nearest region |
| **Failover** | Active-passive DR | Primary → us-east-1, Secondary → us-west-2 |
| **Geolocation** | Country-based routing | EU users → eu-west-1 |
| **Geoproximity** | Bias-based proximity | Shift traffic toward specific region |
| **Multi-value** | Simple load balancing | Up to 8 healthy records |

### CloudFront Distribution

```bash
# Create CloudFront distribution for S3 + ALB origin
aws cloudfront create-distribution --distribution-config '{
  "Origins": {
    "Quantity": 2,
    "Items": [
      {
        "Id": "S3-static",
        "DomainName": "static.s3.amazonaws.com",
        "S3OriginConfig": {
          "OriginAccessIdentity": "origin-access-identity/cloudfront/EXXXXX"
        }
      },
      {
        "Id": "ALB-api",
        "DomainName": "api-alb.us-east-1.elb.amazonaws.com",
        "CustomOriginConfig": {
          "HTTPPort": 80,
          "HTTPSPort": 443,
          "OriginProtocolPolicy": "https-only"
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-static",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
  },
  "CacheBehaviors": {
    "Quantity": 1,
    "Items": [
      {
        "PathPattern": "/api/*",
        "TargetOriginId": "ALB-api",
        "ViewerProtocolPolicy": "https-only",
        "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad"
      }
    ]
  },
  "Enabled": true,
  "Comment": "Production distribution"
}'
```

---

*Next: [Part 4 — Storage and Databases](04-storage-and-databases.md)*
