# Part 7: DevOps and Operations

---

## 7.1 Infrastructure as Code

### CloudFormation vs CDK vs Terraform

| Feature | CloudFormation | CDK | Terraform |
|---------|---------------|-----|-----------|
| **Language** | YAML/JSON | TypeScript, Python, Java, Go, C# | HCL |
| **State** | Managed by AWS (stack) | CloudFormation backend | S3 + DynamoDB |
| **Multi-cloud** | AWS only | AWS only | Yes |
| **Drift detection** | Built-in | Via CloudFormation | `terraform plan` |
| **Rollback** | Automatic on failure | Via CloudFormation | Manual |
| **Best for** | AWS-native teams | Developers who prefer code over YAML | Multi-cloud, existing Terraform |

### CDK Example (TypeScript)

```typescript
import * as cdk from 'aws-cdk-lib';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as ecs_patterns from 'aws-cdk-lib/aws-ecs-patterns';

export class ApiServiceStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const vpc = new ec2.Vpc(this, 'Vpc', {
      maxAzs: 3,
      natGateways: 2,
    });

    const cluster = new ecs.Cluster(this, 'Cluster', { vpc });

    new ecs_patterns.ApplicationLoadBalancedFargateService(this, 'ApiService', {
      cluster,
      cpu: 512,
      memoryLimitMiB: 1024,
      desiredCount: 3,
      taskImageOptions: {
        image: ecs.ContainerImage.fromEcrRepository(ecrRepo, 'latest'),
        containerPort: 8080,
        environment: {
          NODE_ENV: 'production',
        },
      },
      publicLoadBalancer: true,
      circuitBreaker: { rollback: true },
    });
  }
}
```

---

## 7.2 CI/CD on AWS

### CodePipeline + CodeBuild

```yaml
# buildspec.yml for CodeBuild
version: 0.2

env:
  variables:
    ECR_REPO: "123456789012.dkr.ecr.us-east-1.amazonaws.com/api-service"
  secrets-manager:
    DB_PASSWORD: "prod/api-service:db_password"

phases:
  pre_build:
    commands:
      - echo Logging in to ECR...
      - aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REPO
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}
  
  build:
    commands:
      - echo Building Docker image...
      - docker build -t $ECR_REPO:$IMAGE_TAG .
      - docker build -t $ECR_REPO:latest .
  
  post_build:
    commands:
      - echo Pushing Docker image...
      - docker push $ECR_REPO:$IMAGE_TAG
      - docker push $ECR_REPO:latest
      - printf '{"ImageURI":"%s"}' $ECR_REPO:$IMAGE_TAG > imageDetail.json

artifacts:
  files:
    - imageDetail.json
    - taskdef.json
    - appspec.yaml

cache:
  paths:
    - '/root/.docker/**/*'
```

---

## 7.3 EKS Operations

### EKS Architecture

```
┌────────────────────────────────────────────────────────┐
│                   AWS Account                           │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │          EKS Control Plane (AWS-managed)          │  │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────────────┐│  │
│  │  │ API      │ │ etcd     │ │ Controllers       ││  │
│  │  │ Server   │ │ (3 AZ)   │ │ (scheduler, etc.) ││  │
│  │  └──────────┘ └──────────┘ └───────────────────┘│  │
│  └──────────────────────────┬───────────────────────┘  │
│                              │ ENI (cross-account)      │
│  ┌──────────────────────────┼───────────────────────┐  │
│  │          Customer VPC     │                       │  │
│  │                           │                       │  │
│  │  ┌──── AZ-a ────┐  ┌─────┼── AZ-b ───┐         │  │
│  │  │ Managed Node  │  │     │           │         │  │
│  │  │ Group (m6i)   │  │ Managed Node   │         │  │
│  │  │               │  │ Group (m6i)    │         │  │
│  │  │ Karpenter     │  │               │         │  │
│  │  │ Provisioner   │  │ Karpenter     │         │  │
│  │  │ (spot + OD)   │  │ Provisioner   │         │  │
│  │  └───────────────┘  └───────────────┘         │  │
│  └───────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### EKS Add-ons

| Add-on | Purpose | Managed? |
|--------|---------|----------|
| **vpc-cni** | Pod networking (ENI/prefix delegation) | Yes |
| **kube-proxy** | Service networking | Yes |
| **CoreDNS** | Cluster DNS | Yes |
| **EBS CSI Driver** | EBS persistent volumes | Yes |
| **EFS CSI Driver** | EFS shared volumes | Yes |
| **AWS Load Balancer Controller** | ALB/NLB integration | Self-managed (Helm) |
| **Cluster Autoscaler** | Node autoscaling | Self-managed |
| **Karpenter** | Advanced node autoscaling | Self-managed |
| **Metrics Server** | HPA metrics | Self-managed |
| **External Secrets Operator** | Secrets Manager integration | Self-managed |
| **cert-manager** | Certificate management | Self-managed |

### EKS CLI Operations

```bash
# Create cluster
eksctl create cluster \
  --name production \
  --region us-east-1 \
  --version 1.30 \
  --vpc-cidr 10.0.0.0/16 \
  --managed \
  --node-type m6i.xlarge \
  --nodes-min 3 \
  --nodes-max 10 \
  --with-oidc \
  --alb-ingress-access

# Update kubeconfig
aws eks update-kubeconfig --name production --region us-east-1

# Create IRSA (IAM Role for Service Account)
eksctl create iamserviceaccount \
  --cluster production \
  --namespace production \
  --name api-service \
  --attach-policy-arn arn:aws:iam::123456789012:policy/ApiServicePolicy \
  --approve

# Managed node group upgrade
aws eks update-nodegroup-version \
  --cluster-name production \
  --nodegroup-name workers \
  --kubernetes-version 1.30
```

---

## 7.4 Monitoring and Observability

### AWS Observability Stack

| Tool | Purpose | Alternative |
|------|---------|-------------|
| **CloudWatch Metrics** | Infrastructure metrics | Prometheus + Grafana |
| **CloudWatch Logs** | Log aggregation | OpenSearch + Fluentd |
| **CloudWatch Logs Insights** | Log querying | OpenSearch Dashboards |
| **X-Ray** | Distributed tracing | Jaeger, Tempo |
| **CloudWatch Synthetics** | Synthetic monitoring | Datadog Synthetics |
| **CloudWatch RUM** | Real user monitoring | Datadog RUM |
| **Amazon Managed Prometheus** | Prometheus-compatible metrics | Self-hosted Prometheus |
| **Amazon Managed Grafana** | Dashboards | Self-hosted Grafana |
| **AWS Distro for OpenTelemetry** | OTEL collector | Vanilla OTEL Collector |

### CloudWatch Alarms Best Practices

```bash
# Composite alarm: high error rate AND high latency
aws cloudwatch put-composite-alarm \
  --alarm-name "api-service-degraded" \
  --alarm-rule 'ALARM("api-high-error-rate") AND ALARM("api-high-latency")' \
  --alarm-actions "arn:aws:sns:us-east-1:123456789012:platform-oncall"

# Anomaly detection alarm
aws cloudwatch put-anomaly-detector \
  --namespace "AWS/ApplicationELB" \
  --metric-name "RequestCount" \
  --stat "Sum" \
  --dimensions Name=LoadBalancer,Value=app/api-alb/xxx

aws cloudwatch put-metric-alarm \
  --alarm-name "api-traffic-anomaly" \
  --metric-name "RequestCount" \
  --namespace "AWS/ApplicationELB" \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 3 \
  --threshold-metric-id "ad1" \
  --comparison-operator LessThanLowerOrGreaterThanUpperThreshold \
  --metrics '[{"Id":"m1","MetricStat":{"Metric":{"MetricName":"RequestCount","Namespace":"AWS/ApplicationELB"},"Period":300,"Stat":"Sum"}},{"Id":"ad1","Expression":"ANOMALY_DETECTION_BAND(m1, 2)"}]'
```

---

## 7.5 Cost Optimization

### Cost Saving Strategies

| Strategy | Service | Savings | Commitment |
|----------|---------|---------|-----------|
| **Savings Plans (Compute)** | EC2, Fargate, Lambda | 30-60% | 1yr or 3yr |
| **Reserved Instances** | RDS, ElastiCache, OpenSearch | 30-60% | 1yr or 3yr |
| **Spot Instances** | EC2, EKS node groups, EMR | 60-90% | None (can be interrupted) |
| **Graviton** | EC2, RDS, ElastiCache, Lambda | 20-40% | None |
| **S3 Intelligent-Tiering** | S3 | 20-50% | None (auto) |
| **Right-sizing** | EC2, RDS | 20-40% | None |
| **Scheduled scaling** | ASG, ECS | 40-60% | None |

### AWS Cost Explorer Queries

```bash
# Get monthly cost by service
aws ce get-cost-and-usage \
  --time-period Start=2025-01-01,End=2025-02-01 \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE

# Get cost by tag
aws ce get-cost-and-usage \
  --time-period Start=2025-01-01,End=2025-02-01 \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=TAG,Key=team \
  --filter '{"Tags":{"Key":"env","Values":["production"]}}'
```

---

*Next: [Part 8 — Enterprise Patterns](08-enterprise-patterns.md)*
