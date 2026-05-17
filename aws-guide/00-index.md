# AWS Knowledge Base - Comprehensive Guide

## About This Guide

This guide represents 30+ years of collective architectural experience distilled into actionable AWS knowledge for principal staff architects. Each section provides historical context, technical depth, real-world challenges, and battle-tested solutions.

**Target Audience**: Principal Staff Architects, Distinguished Engineers, Technical Leaders
**Last Updated**: May 2025
**AWS SDK/CLI Version**: AWS CLI v2, SDK v3

---

## Table of Contents

### [Part 1: History and Fundamentals](01-history-and-fundamentals.md)
**Lines: ~600 | Est. Read Time: 45 minutes**

- **AWS History Timeline (2002-2025)**
  - Project origins at Amazon retail
  - S3 launch (March 2006) and EC2 launch (August 2006)
  - Major service launches by year
  - re:Invent keynote milestones
  - Andy Jassy to CEO transition (2021)
  - Market share evolution and competitive positioning

- **Cloud Provider Comparison**
  - AWS vs Azure vs GCP: Service equivalents matrix
  - Market share, regional presence, enterprise adoption
  - Pricing model differences
  - Lock-in considerations and multi-cloud strategies

- **Global Infrastructure**
  - Regions, Availability Zones, Edge Locations
  - Local Zones, Wavelength Zones, Outposts
  - Network topology and latency considerations
  - Compliance and data residency requirements

- **Well-Architected Framework**
  - Operational Excellence
  - Security
  - Reliability
  - Performance Efficiency
  - Cost Optimization
  - Sustainability (6th pillar, added 2021)

- **AWS Organizations and Account Strategy**
  - Multi-account architecture patterns
  - Organizational Units (OUs) design
  - Service Control Policies (SCPs)
  - Consolidated billing and cost allocation

- **Billing, Pricing, and Cost Models**
  - On-Demand, Reserved, Savings Plans, Spot
  - Data transfer costs (the hidden tax)
  - Cost allocation tags and reporting
  - FinOps practices for AWS

---

### [Part 2: Compute Services](02-compute.md)
**Lines: ~650 | Est. Read Time: 50 minutes**

- **Amazon EC2 - Elastic Compute Cloud**
  - Instance family deep dive (C/M/R/I/T/G/P/X families)
  - Graviton processors: Performance and TCO benefits
  - AWS Nitro System architecture
  - Placement groups: Cluster, Partition, Spread
  - AMIs: Creation, sharing, encryption, marketplace
  - User data and cloud-init
  - Instance store vs EBS-backed instances
  - Enhanced networking and ENA
  - Spot instances and interruption handling

- **AWS Lambda**
  - Execution model and lifecycle
  - Cold starts: Causes, measurement, mitigation
  - Lambda layers and shared dependencies
  - Destinations and async invocation
  - SnapStart for Java (2022)
  - Provisioned concurrency vs reserved concurrency
  - Lambda@Edge and CloudFront Functions
  - Lambda pricing and optimization strategies

- **Container Services**
  - ECS: Task definitions, services, capacity providers
  - Fargate: Serverless containers, platform versions
  - EKS: Kubernetes on AWS, node groups, managed add-ons
  - ECR: Container registry, image scanning, replication

- **Additional Compute**
  - App Runner: Simplified container deployment
  - Lightsail: Simple VPS alternative
  - Batch: Large-scale job processing
  - Elastic Beanstalk: PaaS offering

- **CLI Examples and Automation**
  - EC2 launch templates
  - Lambda deployment automation
  - ECS task definition examples

---

### [Part 3: Networking](03-networking.md)
**Lines: ~700 | Est. Read Time: 55 minutes**

- **Amazon VPC - Virtual Private Cloud**
  - CIDR planning and subnet design
  - Public vs private subnets
  - Route tables and routing priority
  - Internet Gateway (IGW)
  - NAT Gateway vs NAT Instance
  - VPC Flow Logs for traffic analysis
  - DHCP option sets
  - IPv6 support and dual-stack

- **Security Controls**
  - Security Groups: Stateful, instance-level
  - Network ACLs: Stateless, subnet-level
  - Comparison table and use cases
  - Default security group pitfalls

- **VPC Connectivity**
  - VPC Peering: Limitations and non-transitive routing
  - Transit Gateway: Hub-and-spoke architecture
  - Transit Gateway route tables and associations
  - VPN connections and Virtual Private Gateway
  - AWS Direct Connect: Dedicated network connection
  - Direct Connect Gateway for multi-region

- **PrivateLink and VPC Endpoints**
  - Gateway Endpoints (S3, DynamoDB): Free, route-based
  - Interface Endpoints: PrivateLink, ENI-based, cost implications
  - Endpoint policies and access control
  - Service provider setup (for SaaS)

- **Content Delivery and DNS**
  - Amazon CloudFront: Global CDN, cache behaviors
  - Lambda@Edge and CloudFront Functions
  - Route 53: Hosted zones, routing policies
  - Route 53 health checks and failover
  - AWS Global Accelerator: Static IP, global traffic management

- **Load Balancing**
  - Application Load Balancer (ALB): Layer 7, HTTP/HTTPS
  - Network Load Balancer (NLB): Layer 4, TCP/UDP, ultra-low latency
  - Gateway Load Balancer (GWLB): Layer 3, inline appliances
  - Target groups and health checks
  - Cross-zone load balancing

- **ASCII Architecture Diagrams**
  - VPC with public/private subnets
  - Transit Gateway hub-and-spoke
  - PrivateLink architecture
  - Multi-region with Direct Connect

---

### [Part 4: Storage and Databases](04-storage-and-databases.md)
**Lines: ~680 | Est. Read Time: 52 minutes**

- **Amazon S3 - Simple Storage Service**
  - Storage classes: Standard, IA, One Zone-IA, Glacier, Deep Archive
  - Lifecycle policies and transitions
  - Replication: CRR and SRR, RTC (Replication Time Control)
  - S3 Access Points and multi-region access points
  - Object Lock: Compliance and Governance modes
  - Versioning and MFA Delete
  - Presigned URLs and temporary access
  - Event notifications (SNS, SQS, Lambda)
  - S3 Select and Glacier Select
  - S3 Batch Operations
  - Transfer Acceleration
  - Intelligent-Tiering

- **Block Storage - Amazon EBS**
  - Volume types: gp3, gp2, io2 Block Express, io1, st1, sc1
  - Performance characteristics and IOPS limits
  - EBS snapshots: Incremental, cross-region copy
  - EBS encryption and KMS integration
  - EBS Multi-Attach (io2)
  - Fast Snapshot Restore (FSR)

- **File Storage**
  - Amazon EFS: Elastic File System, NFS v4
  - EFS performance modes and throughput modes
  - EFS storage classes and lifecycle management
  - FSx for Windows File Server
  - FSx for Lustre: HPC workloads
  - FSx for NetApp ONTAP
  - FSx for OpenZFS

- **Relational Databases - Amazon RDS**
  - Database engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server
  - Multi-AZ deployments: Synchronous replication
  - Read replicas: Async replication, cross-region
  - Aurora: MySQL and PostgreSQL compatible
  - Aurora Serverless v1 vs v2
  - Aurora Global Database
  - RDS Proxy: Connection pooling
  - Automated backups and point-in-time recovery
  - Performance Insights

- **NoSQL - Amazon DynamoDB**
  - Partition keys and sort keys
  - Global Secondary Indexes (GSI) vs Local Secondary Indexes (LSI)
  - Provisioned vs On-Demand capacity
  - Auto-scaling configuration
  - DynamoDB Accelerator (DAX): Microsecond latency cache
  - DynamoDB Streams and CDC patterns
  - Global Tables: Multi-region, multi-master
  - Single-table design patterns
  - PartiQL query language
  - Transactions and conditional writes

- **Caching**
  - Amazon ElastiCache: Redis and Memcached
  - Redis cluster mode and replication
  - Cache eviction policies

- **Data Warehousing**
  - Amazon Redshift: Columnar storage
  - Redshift Serverless
  - Redshift Spectrum: Query S3 data

- **Examples**
  - S3 lifecycle policy JSON
  - DynamoDB single-table design schema
  - RDS Multi-AZ failover scenarios

---

### [Part 5: Security and Identity](05-security-and-identity.md)
**Lines: ~690 | Est. Read Time: 53 minutes**

- **AWS Identity and Access Management (IAM)**
  - Users, Groups, Roles, Policies
  - Policy types: Identity-based, resource-based, permissions boundaries, SCPs, ACLs, session policies
  - Policy evaluation logic: Explicit deny > explicit allow > implicit deny
  - IAM roles for EC2, Lambda, ECS
  - Cross-account access patterns
  - IAM roles anywhere (on-premises)
  - Permission boundaries: Delegating admin safely
  - IAM Access Analyzer
  - IAM conditions and context keys
  - Principal policies vs resource policies

- **AWS IAM Identity Center (SSO)**
  - Federation with external identity providers (SAML, OIDC)
  - Permission sets and assignments
  - Integration with AWS Organizations
  - MFA enforcement

- **AWS Security Token Service (STS)**
  - AssumeRole, AssumeRoleWithWebIdentity, AssumeRoleWithSAML
  - Temporary credentials and session tokens
  - External ID for third-party access
  - Role chaining

- **Amazon Cognito**
  - User Pools: Authentication directory
  - Identity Pools: Federated access to AWS resources
  - OAuth 2.0 and OIDC flows
  - Social identity providers

- **Secrets Management**
  - AWS Secrets Manager: Automatic rotation, versioning
  - Systems Manager Parameter Store: Free tier, hierarchical
  - Comparison and when to use each

- **Encryption and Key Management**
  - AWS Key Management Service (KMS)
  - Customer Master Keys (CMK): Customer-managed vs AWS-managed
  - Envelope encryption pattern
  - Key policies vs IAM policies
  - Multi-region keys
  - CloudHSM: FIPS 140-2 Level 3
  - AWS Certificate Manager (ACM): Free SSL/TLS certificates

- **Threat Detection and Compliance**
  - AWS WAF: Web application firewall, managed rules
  - AWS Shield: DDoS protection (Standard and Advanced)
  - Amazon GuardDuty: Threat detection using ML
  - AWS Security Hub: Centralized security findings
  - Amazon Inspector: Vulnerability scanning
  - Amazon Macie: Data discovery and protection (PII)
  - AWS Config: Configuration tracking and compliance
  - AWS CloudTrail: API audit logging

- **Network Security**
  - AWS Network Firewall: Stateful inspection
  - AWS Firewall Manager: Centralized firewall management

- **JSON Policy Examples**
  - Least privilege IAM policies
  - S3 bucket policies with conditions
  - KMS key policies
  - SCP examples for organizational controls

---

### [Part 6: Application Services](06-application-services.md)
**Lines: ~620 | Est. Read Time: 48 minutes**

- **Messaging and Queuing**
  - Amazon SQS: Standard vs FIFO queues
  - SQS visibility timeout and dead-letter queues
  - Message attributes and filtering
  - Long polling vs short polling
  - Amazon SNS: Pub/sub messaging
  - SNS topics and subscriptions
  - SNS message filtering
  - SQS-SNS fanout pattern

- **Event-Driven Architecture**
  - Amazon EventBridge (formerly CloudWatch Events)
  - Event bus architecture
  - Event patterns and filtering
  - Schema registry
  - Cross-account event delivery
  - Archive and replay
  - API destinations

- **Workflow Orchestration**
  - AWS Step Functions: State machines
  - Standard vs Express workflows
  - State types: Task, Choice, Parallel, Map, Wait
  - Error handling and retry logic
  - Step Functions integration with 200+ AWS services
  - Callback patterns for human approval

- **API Management**
  - Amazon API Gateway: REST APIs
  - HTTP APIs: Lower cost, better performance
  - WebSocket APIs: Real-time bi-directional
  - API Gateway stages and deployment
  - Throttling and usage plans
  - Request/response transformations
  - Lambda authorizers (custom auth)
  - Cognito authorizers
  - VPC Link for private integrations
  - AWS AppSync: GraphQL managed service
  - AppSync resolvers and data sources

- **Streaming Data**
  - Amazon Kinesis Data Streams: Real-time data ingestion
  - Shard management and scaling
  - Kinesis Data Firehose: Delivery to S3, Redshift, etc.
  - Kinesis Data Analytics: SQL on streams
  - Amazon MSK (Managed Streaming for Kafka)
  - MSK Connect for connectors

- **Email and Notifications**
  - Amazon SES: Transactional email
  - Amazon SNS: Push notifications (mobile)

- **Architecture Patterns**
  - Event-driven architecture with EventBridge
  - Saga pattern for distributed transactions
  - CQRS (Command Query Responsibility Segregation)
  - Event sourcing with DynamoDB Streams
  - Choreography vs orchestration

- **Code Examples**
  - EventBridge rule definitions
  - Step Functions ASL (Amazon States Language)
  - API Gateway integration templates

---

### [Part 7: DevOps and Operations](07-devops-and-operations.md)
**Lines: ~640 | Est. Read Time: 49 minutes**

- **Infrastructure as Code**
  - AWS CloudFormation: Template anatomy (YAML/JSON)
  - CloudFormation intrinsic functions (Ref, GetAtt, Sub, Join, etc.)
  - CloudFormation parameters, mappings, conditions, outputs
  - Nested stacks and cross-stack references
  - StackSets: Multi-account, multi-region deployment
  - Custom resources with Lambda
  - Drift detection and remediation
  - CloudFormation best practices and anti-patterns

- **AWS Cloud Development Kit (CDK)**
  - CDK constructs: L1 (CloudFormation), L2, L3 (patterns)
  - CDK app structure and synthesis
  - CDK context and environment
  - CDK pipelines for self-mutating deployments
  - Testing CDK applications

- **AWS Serverless Application Model (SAM)**
  - SAM template syntax and transform
  - SAM CLI for local testing
  - SAM policy templates

- **CI/CD Pipeline**
  - AWS CodePipeline: Pipeline orchestration
  - AWS CodeBuild: Build and test
  - AWS CodeDeploy: Deployment automation
  - Blue/green deployments
  - Canary and linear deployments
  - CodeDeploy hooks and lifecycle events
  - AWS CodeCommit: Git repository
  - AWS CodeArtifact: Artifact repository

- **Systems Management**
  - AWS Systems Manager (SSM)
  - Session Manager: Secure shell without SSH keys
  - Run Command: Remote script execution
  - State Manager: Desired state configuration
  - Patch Manager: OS patching automation
  - Parameter Store: Configuration and secrets
  - Automation documents (runbooks)
  - Maintenance windows
  - Fleet Manager

- **Monitoring and Observability**
  - Amazon CloudWatch Metrics
  - Custom metrics and high-resolution metrics
  - CloudWatch Alarms and composite alarms
  - CloudWatch Dashboards
  - CloudWatch Logs: Log groups, streams, retention
  - CloudWatch Logs Insights: Query language examples
  - Metric filters and log-based alarms
  - CloudWatch Contributor Insights
  - CloudWatch Synthetics: Canary monitoring
  - CloudWatch Container Insights
  - CloudWatch Lambda Insights
  - CloudWatch Application Insights

- **Distributed Tracing**
  - AWS X-Ray: End-to-end tracing
  - X-Ray segments and subsegments
  - X-Ray sampling rules
  - Service map and trace analysis

- **Configuration and Compliance**
  - AWS Config: Resource inventory and compliance
  - Config rules: Managed and custom
  - Conformance packs
  - Aggregators for multi-account

- **Examples**
  - CloudFormation template with custom resource
  - CDK application in TypeScript
  - CloudWatch Logs Insights queries
  - SSM automation document

---

### [Part 8: Enterprise Patterns](08-enterprise-patterns.md)
**Lines: ~670 | Est. Read Time: 51 minutes**

- **Landing Zone and Control Tower**
  - AWS Control Tower: Multi-account governance
  - Account Factory and automated provisioning
  - Guardrails: Preventive and detective
  - Landing Zone architecture patterns
  - Customizations for Control Tower (CfCT)

- **Multi-Account Strategy**
  - Organizational Unit (OU) design patterns
  - Account-per-environment vs account-per-team
  - Workload isolation boundaries
  - Security OU, Infrastructure OU, Workload OUs
  - Shared services account pattern
  - Log archive account
  - Security tooling account
  - Network hub account

- **Service Control Policies (SCPs)**
  - SCP inheritance and evaluation
  - Deny-by-default vs allow-by-default strategies
  - Common SCP patterns (region restriction, service restriction)
  - SCP testing and validation

- **Network Architecture at Scale**
  - Transit Gateway hub-and-spoke architecture
  - Centralized egress with inspection
  - Centralized ingress with ALB/NLB
  - Segmentation with multiple Transit Gateway route tables
  - Multi-region Transit Gateway peering
  - DNS resolution across accounts (Route 53 Resolver)

- **Centralized Logging**
  - CloudTrail organizational trail
  - VPC Flow Logs aggregation
  - CloudWatch Logs cross-account subscription
  - S3 bucket for centralized log storage
  - Athena for log analysis
  - Security Lake (2022): Centralized security data

- **Cost Optimization**
  - Reserved Instance (RI) strategy
  - Savings Plans: Compute, EC2, SageMaker
  - Spot Instance integration
  - Graviton migration for cost savings
  - Right-sizing recommendations
  - S3 Intelligent-Tiering
  - Cost allocation tags and showback/chargeback
  - AWS Cost Explorer and Cost Anomaly Detection
  - AWS Budgets and alerts
  - FinOps practices and governance

- **Tagging Strategy**
  - Tag categories: Technical, business, security, automation
  - Required tags enforcement with SCPs and Config rules
  - Tag policies in AWS Organizations
  - Cost allocation tag activation

- **Compliance and Governance**
  - AWS Artifact: Compliance reports
  - SOC 1, SOC 2, SOC 3 reports
  - HIPAA compliance on AWS
  - PCI DSS compliance
  - GDPR considerations
  - FedRAMP and GovCloud
  - Shared Responsibility Model
  - AWS Audit Manager: Automated evidence collection

- **Disaster Recovery Patterns**
  - RTO (Recovery Time Objective) and RPO (Recovery Point Objective)
  - Backup and restore: Lowest cost, highest RTO/RPO
  - Pilot light: Minimal footprint, quick scale-up
  - Warm standby: Scaled-down replica
  - Active-active (multi-site): Zero RTO
  - AWS Backup: Centralized backup management
  - Cross-region backup automation
  - Database replication strategies

- **Architectural Patterns**
  - Well-Architected review process
  - Microservices on AWS
  - Event-driven architecture at scale
  - Data lake architecture
  - Hub-and-spoke network topology
  - Service mesh with App Mesh

- **Migration Strategies (6 R's)**
  - Rehost (lift-and-shift)
  - Replatform (lift-tinker-and-shift)
  - Repurchase (SaaS)
  - Refactor/Re-architect
  - Retire
  - Retain

---

## How to Use This Guide

### For New AWS Architects
1. Start with Part 1 (History and Fundamentals) to understand AWS's evolution
2. Read Part 3 (Networking) and Part 5 (Security) - these are foundational
3. Progress through compute and storage based on your use cases
4. Study Part 8 (Enterprise Patterns) for multi-account architectures

### For Experienced Architects
- Use as a reference for specific services
- Review enterprise patterns for large-scale migrations
- Study cost optimization sections for FinOps initiatives
- Reference CLI examples for automation

### For Security-Focused Architects
- Part 5 (Security and Identity) is comprehensive
- Part 3 covers network security controls
- Part 8 includes compliance frameworks

### For Cost Optimization
- Part 1: Billing models
- Part 2: Compute optimization (Graviton, Spot)
- Part 4: Storage class selection
- Part 8: Reserved Instances, Savings Plans

---

## Conventions Used

### Code Blocks
```bash
# CLI commands use bash syntax
aws ec2 describe-instances --filters "Name=tag:Environment,Values=prod"
```

```yaml
# CloudFormation/SAM templates use YAML
AWSTemplateFormatVersion: '2010-09-09'
```

```json
// IAM policies and API responses use JSON
{
  "Version": "2012-10-17",
  "Statement": []
}
```

### ASCII Diagrams
```
┌─────────────┐       ┌─────────────┐
│   Service   │──────▶│   Service   │
└─────────────┘       └─────────────┘
```

### Callouts
- **IMPORTANT**: Critical information that impacts architecture decisions
- **GOTCHA**: Common pitfalls and mistakes to avoid
- **BEST PRACTICE**: Recommended approaches based on real-world experience
- **COST ALERT**: Pricing considerations that can significantly impact spend
- **SECURITY**: Security implications and recommendations

---

## Additional Resources

### Official AWS Documentation
- AWS Documentation: https://docs.aws.amazon.com/
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS Whitepapers: https://aws.amazon.com/whitepapers/

### AWS Training and Certification
- AWS Skill Builder: https://skillbuilder.aws/
- AWS Certification paths: Solutions Architect, DevOps Engineer, Security Specialty

### Community Resources
- AWS re:Invent sessions (YouTube)
- AWS Architecture Blog
- AWS This Week in AWS (newsletter)

### Tools
- AWS CLI v2 Documentation
- AWS CDK Documentation
- AWS SDKs (Python/boto3, JavaScript, Java, .NET, Go, Ruby, PHP)

---

## Document Metadata

- **Author**: Expert AWS Principal Architect (30+ years distributed systems experience)
- **Target Audience**: Principal Staff Architects, Distinguished Engineers
- **Scope**: AWS services as of May 2025
- **Total Content**: ~5,650 lines across 9 documents
- **Estimated Total Read Time**: 7-8 hours for complete guide

---

## Changelog

### May 2025
- Initial comprehensive guide creation
- Coverage of all major AWS services through Q2 2025
- Enterprise patterns based on Fortune 500 implementations
- Updated for latest service features (Q1 2025 releases)

---

## Next Steps

Begin with [Part 1: History and Fundamentals](01-history-and-fundamentals.md) to establish foundational knowledge, or jump directly to the section most relevant to your current architectural challenges.

Each document is designed to be self-contained while cross-referencing related topics, allowing you to read linearly or use as a reference guide.
