# Azure Knowledge Base - Complete Guide for Principal Staff Architects

## Overview

This knowledge base represents 30+ years of collective cloud architecture experience, distilled into a comprehensive reference for senior technical leaders working with Microsoft Azure. Written for principal staff architects who need both strategic insight and tactical depth.

## Target Audience

- Principal and Staff Architects
- Cloud Platform Engineers
- Technical Leaders designing enterprise-scale Azure solutions
- Architects transitioning from AWS/GCP or traditional infrastructure
- Anyone responsible for Azure governance, security, and operations at scale

## How to Use This Guide

Each section builds from fundamentals to advanced patterns. Even experienced architects should review the fundamentals sections, as they contain historical context and design rationale that inform modern best practices.

## Document Structure

### Part 1: History and Fundamentals
**File:** `01-history-and-fundamentals.md`

Understanding where Azure came from helps predict where it's going. This section covers:

- **Azure History (2008-2025)**: Red Dog project, Windows Azure rebranding, Satya Nadella's transformation
- **Competitive Landscape**: Deep comparison with AWS and GCP - when to choose what
- **Global Infrastructure**: Regions, availability zones, paired regions, edge zones, sovereign clouds
- **Resource Hierarchy**: Management Groups, Subscriptions, Resource Groups - design patterns
- **Infrastructure as Code**: ARM templates, Bicep, Terraform integration
- **Azure CLI and PowerShell**: Command patterns, authentication, automation

**Key Topics:**
- Why Azure's fabric controller architecture matters
- The shift from IaaS-first to PaaS-first to serverless-first
- Region selection strategy for global deployments
- Subscription design patterns (single vs multi-subscription)

---

### Part 2: Core Services (Compute, Networking, Storage)
**File:** `02-core-services.md`

The foundational building blocks every Azure solution uses:

#### Compute
- **Virtual Machines**: VM sizes and series (Dv5, Ev5, NCv4), availability sets vs availability zones
- **VM Scale Sets (VMSS)**: Autoscaling patterns, orchestration modes
- **Spot VMs**: Cost optimization, interruption handling
- **App Service**: Deployment slots, scaling, App Service Environment (ASE)
- **Azure Functions**: Runtime versions, Durable Functions, scaling behavior
- **Container Instances**: Serverless containers, multi-container groups
- **Azure Container Apps**: Modern microservices platform, KEDA integration

#### Networking
- **Virtual Networks (VNets)**: CIDR planning, subnet design, service endpoints
- **Network Security Groups (NSGs)**: Rule processing order, ASG patterns
- **Load Balancer**: Standard vs Basic SKU, HA ports, outbound rules
- **Application Gateway**: WAF, multi-site hosting, URL routing, private frontend
- **Traffic Manager**: DNS-based routing, monitoring

#### Storage
- **Storage Accounts**: Blob, Files, Queue, Table - when to use each
- **Performance Tiers**: Standard vs Premium, hot/cool/archive
- **Replication**: LRS, ZRS, GRS, RA-GRS, GZRS - choosing the right one
- **Advanced Features**: Soft delete, versioning, lifecycle management, encryption

**Includes:** 50+ CLI commands, YAML/JSON examples, architecture decision trees

---

### Part 3: Identity and Security
**File:** `03-identity-and-security.md`

Security is not a feature, it's the foundation. This covers Azure's identity and security ecosystem:

#### Identity
- **Microsoft Entra ID** (formerly Azure AD): Architecture, directory synchronization, hybrid identity
- **Authentication Protocols**: OAuth 2.0, OpenID Connect, SAML 2.0 flows with sequence diagrams
- **Managed Identities**: System-assigned vs user-assigned, when to use each
- **Service Principals**: Application registration, certificate vs secret authentication
- **Conditional Access**: Policy design, MFA enforcement, location-based access

#### Access Control
- **RBAC Deep Dive**: Built-in roles (Owner, Contributor, Reader), custom role patterns
- **Privileged Identity Management (PIM)**: Just-in-time access, approval workflows
- **ABAC**: Attribute-based access control with conditions
- **Resource Locks**: CanNotDelete vs ReadOnly

#### Security Services
- **Azure Key Vault**: Secrets, keys, certificates - HSM vs software-backed
- **Microsoft Defender for Cloud**: Secure score, regulatory compliance, workload protection
- **Azure Policy**: Built-in policies, custom policy definitions, deny vs audit
- **Azure Blueprints**: Orchestrating deployments with governance
- **Microsoft Sentinel**: SIEM/SOAR, KQL hunting queries, playbooks

#### Security Frameworks
- **Zero Trust Architecture**: Verify explicitly, least privilege, assume breach
- **NIST Cybersecurity Framework**: Mapping Azure services to CSF controls
- **CIS Azure Foundations Benchmark**: Critical security controls

**Includes:** Policy examples, RBAC role definitions, Key Vault access patterns

---

### Part 4: Database and Data Services
**File:** `04-data-services.md`

Data is the heart of modern applications. Comprehensive coverage of Azure's data platform:

#### Relational Databases
- **Azure SQL Database**: DTU vs vCore, elastic pools, serverless compute, Hyperscale tier
- **Azure SQL Managed Instance**: Lift-and-shift from SQL Server, SQL Agent, linked servers
- **PostgreSQL Flexible Server**: HA configurations, read replicas, extensions
- **MySQL Flexible Server**: Same-zone vs zone-redundant HA

#### NoSQL and Distributed Databases
- **Cosmos DB Deep Dive**: 
  - Partition key design patterns
  - Consistency levels (Strong, Bounded Staleness, Session, Consistent Prefix, Eventual)
  - API selection (Core SQL, MongoDB, Cassandra, Gremlin, Table)
  - Request Units (RUs) and cost optimization
  - Multi-region writes and conflict resolution
- **Azure Cache for Redis**: Clustering, persistence, geo-replication

#### Analytics and Big Data
- **Azure Synapse Analytics**: Dedicated SQL pools, serverless SQL, Spark pools
- **Azure Data Factory**: Copy activities, mapping data flows, integration runtimes
- **Azure Databricks**: Delta Lake, Unity Catalog, cluster configuration
- **Azure Data Explorer (Kusto)**: Time-series analytics, IoT data ingestion

#### Messaging and Streaming
- **Event Hubs**: Partitions, consumer groups, capture, Kafka integration
- **Service Bus**: Queues vs topics, sessions, dead-lettering, duplicate detection
- **Event Grid**: Event-driven architecture, custom topics, filtering

#### Data Engineering Patterns
- **Lambda vs Kappa architecture**
- **Medallion architecture** (Bronze/Silver/Gold)
- **Data lake design patterns**
- **Real-time vs batch processing**

**Includes:** Connection strings, partition strategies, query optimization examples

---

### Part 5: Azure Kubernetes Service (AKS)
**File:** `05-aks.md`

Kubernetes is the de facto container orchestration platform. This section covers AKS from fundamentals to production hardening:

#### AKS Architecture
- **Control Plane vs Data Plane**: What Microsoft manages vs what you manage
- **Node Pools**: System node pools vs user node pools, taints and tolerations
- **Node VM Sizes**: When to use memory-optimized vs compute-optimized
- **Cluster Autoscaler**: Configuration and best practices
- **Availability Zones**: Zone-redundant node pools

#### Networking in AKS
- **kubenet**: Simple, limited, legacy
- **Azure CNI**: Full Azure integration, IP exhaustion considerations
- **Azure CNI Overlay**: Solves IP exhaustion, recommended for new clusters
- **Azure CNI Powered by Cilium**: eBPF-based, best performance and security
- **Network Policies**: Azure NPM vs Calico vs Cilium
- **Ingress Controllers**: NGINX, Application Gateway Ingress Controller (AGIC), Istio

#### Identity and Security
- **Azure AD Integration**: RBAC with Entra ID
- **Pod Identity**: Legacy approach using aad-pod-identity
- **Workload Identity**: Modern, recommended approach using federated identity
- **Key Vault Provider for Secrets Store CSI Driver**: Injecting secrets as volumes
- **Azure Policy for AKS**: Enforcing pod security standards

#### Operations
- **Container Insights**: Monitoring with Prometheus and Grafana integration
- **Upgrade Strategies**: Blue-green, rolling, surge upgrades
- **GitOps with Flux**: Declarative cluster management
- **Backup and DR**: Velero patterns
- **Cost Optimization**: Spot node pools, autoscaling, right-sizing

#### Advanced Patterns
- **Multi-cluster management**: Arc-enabled Kubernetes
- **Service Mesh**: Istio, Linkerd, Open Service Mesh
- **Dapr Integration**: Building microservices with Dapr on AKS
- **Virtual Nodes**: Serverless AKS with ACI

**Includes:** Helm charts, kubectl commands, YAML manifests, troubleshooting guide

---

### Part 6: Monitoring and Operations
**File:** `06-monitoring-and-operations.md`

Observability is critical for production systems. This section covers the full Azure monitoring stack:

#### Azure Monitor Ecosystem
- **Architecture**: Data collection, storage, and analysis
- **Metrics vs Logs**: When to use each, retention policies
- **Data Collection Rules (DCRs)**: Replacing legacy agents

#### Log Analytics and KQL
- **KQL Query Language**: 20+ production-ready query examples
  - Performance analysis queries
  - Security hunting queries
  - Cost analysis queries
  - Resource inventory queries
- **Workspaces**: Design patterns (centralized vs distributed)
- **Data Retention**: Cost vs compliance tradeoffs

#### Application Performance Monitoring
- **Application Insights**: Auto-instrumentation, custom telemetry, distributed tracing
- **Live Metrics**: Real-time monitoring
- **Application Map**: Dependency visualization
- **Availability Tests**: Multi-step web tests

#### Alerting and Automation
- **Alert Rules**: Metric alerts vs log alerts, dynamic thresholds
- **Action Groups**: Notifications, webhooks, Logic Apps, Azure Functions
- **Smart Groups**: Alert correlation and noise reduction
- **Autoscaling**: Metric-based and schedule-based

#### Azure Resource Graph
- **Querying Resources at Scale**: KQL queries across subscriptions
- **Compliance Reporting**: Policy compliance queries
- **Inventory Management**: Asset tracking

#### Automation and Management
- **Azure Automation**: Runbooks, hybrid workers, update management
- **Update Management Center**: Patching VMs at scale
- **Azure Arc**: Managing hybrid and multi-cloud resources

**Includes:** 20+ KQL query examples, alert rule templates, runbook scripts

---

### Part 7: Networking Deep Dive
**File:** `07-networking-deep-dive.md`

Networking is where many Azure projects encounter complexity. This section provides deep architectural guidance:

#### Virtual Network Architecture
- **Hub-Spoke Topology**: Central hub for shared services, spokes for workloads
- **VNet Peering**: Regional vs global, transit routing limitations
- **CIDR Planning**: IP address space design for growth
- **Subnets**: Delegation, service endpoints, private endpoints

#### Private Connectivity
- **Private Endpoints**: Private Link service architecture
- **Service Endpoints**: Comparison with private endpoints
- **Private Link Service**: Publishing your own services privately
- **DNS Configuration**: Private DNS zones, resolution architecture

#### Hybrid Connectivity
- **ExpressRoute**: Dedicated connections, circuit types, peering types
  - Private peering vs Microsoft peering
  - FastPath for high throughput
  - Global Reach for cross-premises connectivity
- **VPN Gateway**: Site-to-site, point-to-site, VNet-to-VNet
  - Active-active vs active-passive
  - BGP configuration
- **Azure Virtual WAN**: Simplified hub-and-spoke management

#### Application Delivery
- **Azure Front Door**: Global load balancing, WAF, CDN, routing rules
- **Application Gateway**: Regional load balancing, WAF v2, URL routing
- **Traffic Manager**: DNS-based routing, endpoint monitoring
- **Azure Load Balancer**: Layer 4 load balancing, HA ports

#### Security and Filtering
- **Azure Firewall**: FQDN filtering, application rules, network rules
  - Standard vs Premium (TLS inspection, IDPS)
  - Forced tunneling
- **Network Security Groups**: Rule processing, service tags, ASGs
- **DDoS Protection**: Basic vs Standard tier

#### Monitoring and Troubleshooting
- **Network Watcher**: Packet capture, NSG flow logs, connection monitor
- **VNet Flow Logs**: Traffic analytics
- **Connection Troubleshoot**: Diagnosing connectivity issues

**Includes:** ASCII architecture diagrams, routing tables, NSG rule examples

---

### Part 8: Enterprise Patterns and Governance
**File:** `08-enterprise-patterns.md`

This is where architecture becomes strategy. Enterprise-scale Azure deployment patterns:

#### Cloud Adoption Framework (CAF)
- **Strategy Phase**: Business justification, cloud economics
- **Plan Phase**: Digital estate assessment, migration planning
- **Ready Phase**: Azure landing zones, operating model
- **Adopt Phase**: Migration and innovation
- **Govern Phase**: Policy and compliance
- **Manage Phase**: Operations management

#### Azure Landing Zones
- **Reference Architecture**: Management, connectivity, identity, and application landing zones
- **Management Group Hierarchy**: Design patterns for 10-10,000 subscriptions
  - Root → Platform → Management/Connectivity/Identity
  - Root → Landing Zones → Corp/Online
- **Subscription Vending**: Automated subscription creation with governance
- **Networking Topology**: Hub-spoke vs Virtual WAN

#### Governance at Scale
- **Azure Policy**: Policy-driven governance
  - Initiative definitions (policy sets)
  - Deny vs audit vs append vs modify effects
  - Exemptions and waivers
- **Blueprints**: Repeatable environment creation
- **Management Groups**: RBAC and policy inheritance
- **Resource Locks**: Preventing accidental deletion

#### Cost Management and FinOps
- **Cost Management + Billing**: Budgets, cost analysis, recommendations
- **Tagging Strategy**: Cost center, environment, owner, project tags
- **Reservation Planning**: 1-year vs 3-year reserved instances
- **Savings Plans**: Compute savings plans vs reserved instances
- **Spot VMs and Low-Priority**: Cost optimization patterns
- **FinOps Practices**: Showback, chargeback, anomaly detection

#### Well-Architected Framework
- **Reliability**: SLAs, SLOs, SLIs, fault tolerance patterns
- **Security**: Defense in depth, identity perimeter, encryption
- **Cost Optimization**: Right-sizing, automation, commitment discounts
- **Operational Excellence**: DevOps, IaC, monitoring
- **Performance Efficiency**: Scaling patterns, caching, CDN

#### Compliance and Regulatory
- **Compliance Manager**: GDPR, HIPAA, PCI-DSS, SOC 2
- **Azure Compliance Documentation**: Shared responsibility model
- **Data Residency**: Region selection for compliance
- **Sovereign Clouds**: Azure Government, Azure China, Azure Germany

#### Multi-Tenant Architectures
- **Tenant Isolation Patterns**: Subscription per tenant, resource group per tenant, app-level
- **B2B vs B2C**: Entra ID B2B collaboration, Azure AD B2C for customers
- **SaaS Architecture**: Stamp pattern, multi-tenant databases

**Includes:** Management group structures, policy definitions, cost allocation queries

---

## Appendices

### Appendix A: Command Reference
Quick reference for common Azure CLI and PowerShell commands across all sections.

### Appendix B: Decision Trees
Flowcharts for common architecture decisions:
- VM vs App Service vs AKS vs Functions
- SQL Database vs Cosmos DB vs PostgreSQL
- Load Balancer vs Application Gateway vs Front Door
- VNet peering vs ExpressRoute vs VPN

### Appendix C: Naming Conventions
Microsoft's Cloud Adoption Framework naming conventions and abbreviations.

### Appendix D: Azure Limits and Quotas
Subscription limits, resource limits, and how to request increases.

### Appendix E: Migration Patterns
- **AWS to Azure Service Mapping**
- **GCP to Azure Service Mapping**
- **On-premises to Azure Migration Strategies**

---

## Maintenance and Updates

This knowledge base is current as of May 2025. Azure releases new features and updates weekly. Key areas to watch:

1. **Compute**: Azure Container Apps evolution, VM series updates
2. **Networking**: Azure CNI Powered by Cilium adoption
3. **Security**: Entra ID feature additions, Defender for Cloud enhancements
4. **Data**: Cosmos DB optimization features, Synapse Link improvements
5. **AKS**: Kubernetes version updates (quarterly), workload identity GA features
6. **AI/ML**: Azure OpenAI service integration patterns (not covered in this guide)

---

## Prerequisites for Maximum Value

To get the most from this guide, you should have:

- Familiarity with cloud computing concepts (IaaS, PaaS, SaaS)
- Basic understanding of networking (TCP/IP, DNS, routing)
- Experience with at least one cloud provider (Azure, AWS, or GCP)
- Understanding of identity and access management concepts
- Basic knowledge of containers and Kubernetes (for AKS section)

---

## Conventions Used in This Guide

### Command Examples
```bash
# Azure CLI commands (bash/zsh)
az vm create --resource-group myRG --name myVM

# PowerShell commands
New-AzVM -ResourceGroupName "myRG" -Name "myVM"
```

### Configuration Examples
```yaml
# YAML configurations for ARM/Bicep/Kubernetes
apiVersion: apps/v1
kind: Deployment
```

### Architecture Diagrams
```
[ASCII diagrams for network topology and data flows]
```

### Tables
| Service | Use Case | Cost Model |
|---------|----------|------------|
| Example | Description | Pricing |

### Callouts
**Important:** Critical information
**Note:** Additional context
**Warning:** Potential pitfalls
**Best Practice:** Recommended approach

---

## Contributing and Feedback

This is a living document. As Azure evolves and you gain experience with these patterns, consider:

- Adding your own organization-specific patterns
- Documenting lessons learned from production incidents
- Updating with new Azure features and deprecation notices
- Adding cost analysis specific to your workloads

---

## Quick Navigation

- Part 1: [History and Fundamentals](01-history-and-fundamentals.md)
- Part 2: [Core Services](02-core-services.md)
- Part 3: [Identity and Security](03-identity-and-security.md)
- Part 4: [Database and Data Services](04-data-services.md)
- Part 5: [Azure Kubernetes Service](05-aks.md)
- Part 6: [Monitoring and Operations](06-monitoring-and-operations.md)
- Part 7: [Networking Deep Dive](07-networking-deep-dive.md)
- Part 8: [Enterprise Patterns](08-enterprise-patterns.md)

---

**Version:** 1.0 (May 2025)
**Author:** Principal Staff Architect Knowledge Base
**Expertise Level:** Advanced (Principal/Staff level)

---

Begin with Part 1 to understand Azure's foundation, or jump directly to the section most relevant to your current challenge.
