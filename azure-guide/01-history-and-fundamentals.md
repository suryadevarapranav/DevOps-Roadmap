# Part 1: Azure History and Fundamentals

## Table of Contents
1. [Azure History: 2008-2025](#azure-history-2008-2025)
2. [The Red Dog Project](#the-red-dog-project)
3. [Competitive Landscape: Azure vs AWS vs GCP](#competitive-landscape)
4. [Global Infrastructure](#global-infrastructure)
5. [Resource Hierarchy](#resource-hierarchy)
6. [Infrastructure as Code](#infrastructure-as-code)
7. [Azure CLI and PowerShell](#azure-cli-and-powershell)

---

## Azure History: 2008-2025

### The Beginning: Project Red Dog (2008-2010)

In 2008, Microsoft launched what was internally called "Project Red Dog" - the foundation of what would become Azure. The original announcement came at the Professional Developers Conference (PDC) in October 2008, with the service branded as "Windows Azure."

**Key Design Decisions That Still Matter Today:**

1. **Fabric Controller Architecture**: Azure was built around a "fabric controller" - a distributed orchestration system that manages physical infrastructure. This is fundamentally different from AWS's approach and explains why Azure's regions are structured around "stamps" or "scale units."

2. **Multi-Tenant by Design**: Unlike AWS which started with isolated VMs, Azure was designed from the ground up for multi-tenancy, which influenced everything from networking to security models.

3. **PaaS-First Approach**: Initial Azure only offered Cloud Services (PaaS) - no VMs. This was actually ahead of its time but initially hurt adoption.

**Timeline of Critical Moments:**

| Year | Event | Impact on Architecture |
|------|-------|------------------------|
| 2008 | PDC Announcement | Windows Azure brand, PaaS-only |
| 2010 | Commercial Launch | General availability, limited services |
| 2012 | IaaS Introduction | Virtual Machines added, .NET-only stigma begins to fade |
| 2013 | "Windows" Dropped | Rebranded to "Microsoft Azure", signaling cross-platform commitment |
| 2014 | Satya Nadella CEO | Cloud-first, mobile-first strategy announced |
| 2015 | Azure Resource Manager | ARM deployment model replaces Azure Service Manager (ASM) |
| 2016 | Availability Zones | Multi-datacenter resilience within regions |
| 2017 | Kubernetes (AKS) | Embracing containers and Kubernetes |
| 2018 | Azure Regions Hit 50+ | Largest global footprint among cloud providers |
| 2019 | Azure Arc | Hybrid and multi-cloud management |
| 2020 | COVID-19 Surge | Massive scale increase, some service limits tightened |
| 2021 | Confidential Computing | Hardware-encrypted VMs (DCsv3 series) |
| 2022 | OpenAI Partnership | Azure becomes primary AI infrastructure platform |
| 2023 | Azure CNI Cilium | eBPF networking for AKS becomes default recommendation |
| 2024 | Copilot Integration | AI infused across Azure portal, CLI, and services |
| 2025 | Sustainability Focus | Carbon-aware workload scheduling, renewable energy commitments |

### The Satya Nadella Transformation (2014-Present)

When Satya Nadella became CEO in February 2014, he fundamentally changed Microsoft's culture and Azure's trajectory:

**Before Nadella (2010-2014):**
- Azure was fighting internal politics with Windows Server team
- .NET and Windows-centric positioning
- Enterprise-focused but missing developer mindset
- Playing catch-up to AWS with feature parity

**After Nadella (2014-Present):**
- "Microsoft loves Linux" - cultural shift
- Open source contributions (TypeScript, VS Code, .NET Core)
- GitHub acquisition (2018) signaled developer-first approach
- Azure became investment priority over on-premises
- Hybrid cloud strategy instead of cloud-only dogma

**Architectural Implications:**

This wasn't just marketing - it changed how Azure services are built:

1. **Linux as First-Class Citizen**: Most Azure PaaS services now run on Linux internally (App Service, Functions, Azure ML)
2. **Kubernetes Adoption**: AKS became strategic instead of fighting against containers
3. **Multi-Cloud Tooling**: Azure Arc, Azure Policy for AWS/GCP
4. **Developer Experience**: VS Code, GitHub Actions, and CLI-first design

---

## The Red Dog Project

Understanding the original architecture helps explain current Azure quirks.

### Fabric Controller: The Heart of Azure

The Fabric Controller (FC) is Azure's distributed orchestration system that manages all physical resources.

**Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│                     Fabric Controller (FC)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  Inventory  │  │  Deployment │  │   Health    │        │
│  │   Manager   │  │   Manager   │  │   Monitor   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
    ┌────▼────┐        ┌────▼────┐       ┌────▼────┐
    │ Rack 1  │        │ Rack 2  │       │ Rack N  │
    │         │        │         │       │         │
    │ Compute │        │ Compute │       │ Compute │
    │ Storage │        │ Storage │       │ Storage │
    │ Network │        │ Network │       │ Network │
    └─────────┘        └─────────┘       └─────────┘
```

**Why This Matters:**

1. **Update Domains and Fault Domains**: These concepts come directly from the FC architecture
2. **Availability Sets**: Group VMs to spread across fault/update domains
3. **Region Design**: Each region contains multiple "stamps" managed by independent FCs
4. **Resource Location**: Some resources are FC-scoped, explaining why certain operations require specific regions

### The Stamp Pattern

Azure services are deployed in "stamps" - independent units of scale:

```
Region: East US 2
├── Stamp 1 (Scale Unit 1)
│   ├── 10,000 VMs capacity
│   ├── Storage services
│   └── Network resources
├── Stamp 2 (Scale Unit 2)
│   ├── 10,000 VMs capacity
│   ├── Storage services
│   └── Network resources
└── Stamp N...
```

**This explains why:**
- You sometimes see "capacity issues" in a region (specific stamp is full)
- Some resource types have per-region limits
- Certain resources can't move between regions easily

---

## Competitive Landscape

### Azure vs AWS vs GCP: Strategic Comparison

After 30+ years in enterprise architecture, here's my honest assessment:

| Dimension | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| **Market Share (2025)** | ~32% | ~23% | ~11% |
| **Primary Strength** | Breadth of services, maturity | Enterprise integration, hybrid | Innovation, ML/data, pricing |
| **Weaknesses** | Cost complexity, enterprise support | Networking complexity, documentation | Smaller ecosystem, enterprise features |
| **Best For** | Startups, web-scale apps | Enterprises, Windows shops, .NET | Data science, ML, Kubernetes-native |
| **Pricing Model** | Most complex | Moderate complexity | Simplest, sustained use discounts |
| **Support Quality** | Pay-for-premium | Included with EA | Good but smaller team |
| **Regional Coverage** | 33 regions | 60+ regions | 35 regions |
| **Service Maturity** | Most mature | Rapidly maturing | Newer, but well-designed |

### Service-by-Service Comparison

#### Compute

| Service Type | AWS | Azure | GCP | When to Choose |
|--------------|-----|-------|-----|----------------|
| Virtual Machines | EC2 | Virtual Machines | Compute Engine | Azure: Better Windows licensing, AHB |
| Managed Kubernetes | EKS | AKS | GKE | GKE is most mature, AKS best integrated |
| Serverless Functions | Lambda | Functions | Cloud Functions | Lambda most mature, Azure best for .NET |
| Container Platform | ECS/Fargate | Container Apps | Cloud Run | Azure Container Apps is excellent |
| Batch Processing | Batch | Batch | Dataflow | GCP for data pipelines, Azure for HPC |

#### Networking

| Feature | AWS | Azure | GCP | Assessment |
|---------|-----|-------|-----|------------|
| VPC/VNet | VPC | Virtual Network | VPC | AWS has better documentation |
| Private Connectivity | PrivateLink | Private Link | Private Service Connect | Azure most comprehensive |
| Global Load Balancing | CloudFront | Front Door | Cloud Load Balancing | Azure Front Door excellent |
| DNS | Route 53 | Azure DNS | Cloud DNS | Route 53 most feature-rich |
| CDN | CloudFront | Front Door/CDN | Cloud CDN | AWS/Azure comparable |

#### Databases

| Database Type | AWS | Azure | GCP | Best Choice |
|---------------|-----|-------|-----|-------------|
| Relational (Managed) | RDS | Azure SQL | Cloud SQL | Azure SQL for SQL Server, AWS otherwise |
| NoSQL Document | DocumentDB | Cosmos DB | Firestore | Cosmos DB most powerful |
| NoSQL Key-Value | DynamoDB | Cosmos DB / Table Storage | Bigtable | DynamoDB most mature |
| Data Warehouse | Redshift | Synapse Analytics | BigQuery | BigQuery best performance/price |
| In-Memory Cache | ElastiCache | Azure Cache for Redis | Memorystore | Comparable, choose by ecosystem |

#### Identity and Security

| Feature | AWS | Azure | GCP | Winner |
|---------|-----|-------|-----|--------|
| Identity Provider | IAM | Entra ID (Azure AD) | Cloud Identity | Azure for enterprise SSO |
| SSO Integration | AWS SSO | Entra ID | Cloud Identity | Azure deepest integration |
| Secrets Management | Secrets Manager | Key Vault | Secret Manager | Azure Key Vault most flexible |
| Security Posture | Security Hub | Defender for Cloud | Security Command Center | Azure most comprehensive |

### When to Choose Azure Over AWS

**Choose Azure when:**

1. **Microsoft Stack**: Using .NET, SQL Server, Windows Server, Active Directory
2. **Enterprise Agreements**: Already have Microsoft EA with Azure credits
3. **Hybrid Cloud**: Need deep on-premises integration (Azure Stack, Arc)
4. **Global Presence**: Need presence in China, Germany, Government clouds
5. **Compliance**: Specific compliance needs Azure satisfies better (HIPAA, FedRAMP)
6. **Office 365 Integration**: Building apps that integrate with M365 ecosystem
7. **Windows Virtual Desktop**: Delivering virtual desktops at scale

**Choose AWS when:**

1. **Startup/Scale-up**: Need the largest ecosystem of partners and tools
2. **Open Source**: Building with open source technologies, non-Microsoft stack
3. **Service Breadth**: Need niche services AWS has but Azure doesn't
4. **Marketplace**: Need to sell through or buy from AWS Marketplace
5. **Documentation**: Need the most mature, community-vetted documentation
6. **Spot Pricing**: Need the most mature spot/preemptible instance market

**Choose GCP when:**

1. **Machine Learning**: Heavy ML/AI workloads (Vertex AI, TPUs)
2. **Big Data**: Data analytics at scale (BigQuery, Dataflow)
3. **Kubernetes-Native**: Building cloud-native with Kubernetes focus
4. **Cost Optimization**: Want simplest pricing with sustained use discounts
5. **Google Services Integration**: Need YouTube, Maps, Firebase, etc.

### Multi-Cloud Strategy Reality Check

After implementing multi-cloud for Fortune 500 companies, here's the truth:

**Multi-Cloud Myths:**
- "Avoid vendor lock-in" - You're just locked into complexity instead
- "Better negotiating position" - Only true at massive scale ($50M+ annual spend)
- "Best-of-breed services" - Integration and data transfer costs often exceed savings

**Multi-Cloud Realities:**
- **2-3x operational cost** due to tooling, training, support contracts
- **Regulatory requirements** often drive multi-cloud (data sovereignty)
- **M&A activity** creates accidental multi-cloud
- **Strategic services** may justify multi-cloud (e.g., Azure for Office 365, AWS for everything else)

**Recommended Approach:**
- **Primary Cloud**: 80-90% of workloads
- **Secondary Cloud**: Specific use cases where clearly superior
- **Unified Management**: Azure Arc, Terraform Cloud, Datadog, etc.

---

## Global Infrastructure

### Regions, Availability Zones, and Edge

As of May 2025, Azure has the most extensive global infrastructure:

**Infrastructure Hierarchy:**
```
Geography (e.g., United States)
├── Region (e.g., East US 2)
│   ├── Availability Zone 1 (1+ datacenters)
│   ├── Availability Zone 2 (1+ datacenters)
│   └── Availability Zone 3 (1+ datacenters)
├── Region Pair (e.g., Central US)
└── Edge Zones (Metro areas)
```

### Azure Regions (60+)

**Key Regions by Geography:**

| Geography | Regions | Notable Features |
|-----------|---------|------------------|
| **Americas** | East US, East US 2, Central US, West US 2, West US 3, Canada Central, Brazil South | Most services launch here first |
| **Europe** | North Europe, West Europe, UK South, France Central, Germany West Central, Switzerland North | GDPR compliance, data residency |
| **Asia Pacific** | Southeast Asia, East Asia, Japan East, Australia East, India Central, Korea Central | Varied regulatory environments |
| **Middle East** | UAE North, Qatar Central | Oil & gas, finance hubs |
| **Africa** | South Africa North | Expanding presence |
| **Sovereign** | US Gov, China (21Vianet), Germany (closed) | Air-gapped, compliant |

### Availability Zones

**Architecture:**
```
Region: East US 2
├── AZ 1: Datacenter cluster in location A
│   ├── Independent power grid
│   ├── Independent cooling
│   └── Independent networking
├── AZ 2: Datacenter cluster in location B (10+ miles from AZ1)
├── AZ 3: Datacenter cluster in location C (10+ miles from AZ1 and AZ2)
```

**Distance Requirements:**
- **Between AZs**: 10+ miles (low latency, <2ms RTT)
- **Within AZ**: Can be multiple datacenters, but treated as single failure domain
- **Between Region Pairs**: 300+ miles (disaster recovery)

**Not All Regions Have AZs:**

| Region Type | Example | AZ Support |
|-------------|---------|------------|
| **Strategic Regions** | East US 2, West Europe | Yes (3 AZs) |
| **Standard Regions** | Central US, North Europe | Yes (3 AZs) |
| **Emerging Regions** | Brazil South, UAE North | Some have AZs |
| **Sovereign Regions** | US Gov Virginia | Yes |
| **Alternate Regions** | West US, North Central US | No (legacy regions) |

**Check AZ Availability:**
```bash
# List regions with zones
az account list-locations --output table | grep -i "true"

# List zones in a specific region
az vm list-skus --location eastus2 --zone --output table
```

### Region Pairs

Azure replicates some services between paired regions for disaster recovery:

| Primary Region | Paired Region | Distance |
|----------------|---------------|----------|
| East US 2 | Central US | ~1,000 miles |
| West US 2 | West Central US | ~600 miles |
| North Europe | West Europe | ~1,500 miles |
| Southeast Asia | East Asia | ~1,500 miles |

**What Uses Region Pairs:**
- **GRS Storage**: Geo-redundant storage replicates to paired region
- **Platform Updates**: Azure updates paired regions sequentially, never simultaneously
- **Service Restoration**: Paired region prioritized during outages
- **Azure Site Recovery**: Default target for DR

**What Doesn't Use Region Pairs:**
- **VMs**: Not automatically replicated
- **Databases**: Unless configured for geo-replication
- **Application State**: Your responsibility

### Edge Zones

Azure Edge Zones bring compute and storage closer to users:

```
┌──────────────────────────────────────────────────────────┐
│                     Azure Region                         │
│                   (e.g., West US 2)                      │
└──────────────────────────────────────────────────────────┘
              │                    │
       ┌──────▼─────┐       ┌──────▼─────┐
       │ Edge Zone  │       │ Edge Zone  │
       │ (LA Metro) │       │(SF Metro)  │
       │            │       │            │
       │ Low-latency│       │ Low-latency│
       │ 1-2ms RTT  │       │ 1-2ms RTT  │
       └────────────┘       └────────────┘
```

**Use Cases:**
- Real-time gaming
- AR/VR applications
- IoT data processing
- Live video streaming

### Region Selection Decision Tree

```
Start Here: Where are your users?
    │
    ├─► Single Country
    │   ├─► Compliance requires data residency? 
    │   │   ├─► Yes: Choose region in that country
    │   │   └─► No: Choose cheapest region with AZ support
    │   └─► Need high availability?
    │       ├─► Yes: Use Availability Zones in one region
    │       └─► No: Single region, single zone okay
    │
    └─► Multiple Countries/Continents
        ├─► Can data replicate globally?
        │   ├─► Yes: Multi-region with Cosmos DB / Front Door
        │   └─► No: Data sovereignty issues, separate deployments
        └─► What's the traffic pattern?
            ├─► Read-heavy: Use CDN / Front Door with local caching
            └─► Write-heavy: Consider Cosmos DB multi-master
```

**Region Selection Criteria Checklist:**

| Criterion | Weight | Considerations |
|-----------|--------|----------------|
| **User Latency** | High | Distance to users, RTT requirements |
| **Compliance** | Critical | Data residency, GDPR, HIPAA, FedRAMP |
| **Service Availability** | High | Not all services in all regions |
| **Availability Zones** | High | Mission-critical = AZ support required |
| **Cost** | Medium | Region pricing varies by 10-30% |
| **Disaster Recovery** | High | Use region pairs or cross-geo |
| **Sustainability** | Low-Medium | Some regions 100% renewable energy |

**Cost Differences by Region (Relative):**

| Region | Cost Multiplier | Notes |
|--------|-----------------|-------|
| West US 2 / East US 2 | 1.0x (baseline) | Cheapest US regions |
| North Europe / West Europe | 1.05x | Slight premium |
| UK South | 1.10x | Higher energy costs |
| Japan East | 1.15x | Expensive datacenter space |
| Australia East | 1.20x | Highest Azure costs |
| Brazil South | 1.15x | Import taxes, distance |

---

## Resource Hierarchy

Understanding Azure's hierarchy is fundamental to architecting solutions:

```
Azure AD Tenant (root)
    │
    ├─► Management Group (Root)
    │       │
    │       ├─► Management Group (Platform)
    │       │       ├─► Subscription (Management)
    │       │       ├─► Subscription (Connectivity)
    │       │       └─► Subscription (Identity)
    │       │
    │       └─► Management Group (Landing Zones)
    │               ├─► Management Group (Corp)
    │               │       ├─► Subscription (Corp-Prod)
    │               │       └─► Subscription (Corp-Dev)
    │               └─► Management Group (Online)
    │                       ├─► Subscription (Online-Prod)
    │                       └─► Subscription (Online-Dev)
    │
    └─► Subscription
            │
            ├─► Resource Group 1
            │       ├─► Resource A
            │       ├─► Resource B
            │       └─► Resource C
            │
            └─► Resource Group 2
                    └─► Resource D
```

### Tenant (Azure AD / Entra ID)

**Definition:** A dedicated instance of Entra ID representing your organization.

**Key Points:**
- One tenant per organization typically
- Tenant ID (GUID) is globally unique
- All subscriptions belong to exactly one tenant
- Users and groups live at tenant level

**When to Use Multiple Tenants:**
- **Mergers & Acquisitions**: Keeping organizations separate during integration
- **Business Units**: Extremely autonomous units (rare - usually bad idea)
- **Dev/Test Isolation**: Some companies use separate tenant for testing (complex)
- **Partners**: Managed service providers managing multiple customer tenants

**Get Your Tenant Information:**
```bash
# Azure CLI
az account show --query tenantId -o tsv

# PowerShell
(Get-AzContext).Tenant.Id
```

### Management Groups

**Purpose:** Organize subscriptions and apply governance at scale.

**Hierarchy Rules:**
- Maximum depth: 6 levels (not counting root)
- Any management group can contain subscriptions or other management groups
- Each subscription belongs to exactly one management group
- RBAC and Policy assignments inherit down the tree

**Example Enterprise Hierarchy:**

```
Root Management Group
├── Platform (Infrastructure)
│   ├── Management (Monitoring, logging)
│   ├── Connectivity (Networking, VPN)
│   └── Identity (Domain controllers, AD)
├── Landing Zones (Workloads)
│   ├── Corp (Internal apps)
│   │   ├── Prod
│   │   ├── Test
│   │   └── Dev
│   └── Online (External apps)
│       ├── Prod
│       ├── Test
│       └── Dev
├── Sandbox (Experiments)
└── Decommissioned (Retired subscriptions)
```

**Create Management Group:**
```bash
# Azure CLI
az account management-group create \
  --name "LandingZones" \
  --display-name "Landing Zones" \
  --parent-id "/providers/Microsoft.Management/managementGroups/RootGroup"

# PowerShell
New-AzManagementGroup -GroupName "LandingZones" `
  -DisplayName "Landing Zones" `
  -ParentId "/providers/Microsoft.Management/managementGroups/RootGroup"
```

**Best Practices:**
1. **Keep it shallow**: 3-4 levels maximum for simplicity
2. **Align with organization**: Management groups should reflect business structure
3. **Policy at top, RBAC at bottom**: Apply policies high, role assignments low
4. **Use naming conventions**: `mg-platform`, `mg-landingzones-corp-prod`

### Subscriptions

**Definition:** A billing boundary and management container for resources.

**Subscription Limits (per subscription):**
- Resource Groups: 980 per subscription
- VNets: 1,000 per region
- Public IPs: 1,000 per region (Standard SKU)
- VMs: Varies by series (e.g., 250 Dv4 vCPUs per region)
- Storage Accounts: 250 per region

**Subscription Design Patterns:**

| Pattern | Description | When to Use |
|---------|-------------|-------------|
| **Single Subscription** | All resources in one subscription | Small organizations, <100 resources |
| **Environment-Based** | Sub per environment (dev/test/prod) | Most common pattern |
| **Application-Based** | Sub per major application | Large enterprise, isolated teams |
| **Geography-Based** | Sub per region or country | Data residency requirements |
| **Business Unit-Based** | Sub per business unit | Autonomous teams, chargeback |
| **Hybrid** | Combination of above | Complex enterprises (most common) |

**Subscription Naming Convention (CAF):**
```
<Company>-<BusinessUnit>-<Environment>-<Region>-<SequenceNumber>

Examples:
contoso-finance-prod-eastus2-001
contoso-hr-dev-westus2-001
contoso-shared-platform-global-001
```

**Create Subscription (EA only):**
```bash
# Requires EA enrollment account
az account create \
  --offer-type "MS-AZR-0017P" \
  --display-name "contoso-finance-prod-eastus2-001" \
  --enrollment-account-object-id "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

**Subscription Vending Machine:**

Modern enterprises automate subscription creation:

```yaml
# Example Azure DevOps pipeline for subscription vending
trigger: none

parameters:
  - name: subscriptionName
  - name: businessUnit
  - name: environment
  - name: costCenter

jobs:
  - job: CreateSubscription
    steps:
      - task: AzureCLI@2
        inputs:
          script: |
            # Create subscription
            subId=$(az account create --offer-type "MS-AZR-0017P" \
              --display-name "$(subscriptionName)" --query id -o tsv)
            
            # Move to appropriate management group
            az account management-group subscription add \
              --name "$(businessUnit)-$(environment)" \
              --subscription "$subId"
            
            # Apply baseline policies
            az policy assignment create --name "baseline-policies" \
              --scope "/subscriptions/$subId" \
              --policy-set-definition "/providers/Microsoft.Authorization/policySetDefinitions/baseline"
            
            # Set tags
            az tag create --resource-id "/subscriptions/$subId" \
              --tags "CostCenter=$(costCenter)" "Environment=$(environment)"
```

### Resource Groups

**Definition:** A container for resources that share the same lifecycle, permissions, and policies.

**Key Characteristics:**
- Resources must belong to exactly one resource group
- Resource groups have a location (metadata only, resources can be anywhere)
- Deleting a resource group deletes all resources within
- RBAC and Tags can be applied at resource group level

**Design Patterns:**

| Pattern | Description | Example |
|---------|-------------|---------|
| **Lifecycle** | Resources deployed/deleted together | `rg-webapp-prod-eastus2` |
| **Application Tier** | Separate RG per tier | `rg-web-tier`, `rg-app-tier`, `rg-data-tier` |
| **Environment** | One RG per environment | `rg-myapp-dev`, `rg-myapp-prod` |
| **Shared Services** | Common resources | `rg-shared-networking`, `rg-shared-monitoring` |

**Naming Convention:**
```
rg-<ApplicationOrService>-<Environment>-<Region>-<SequenceNumber>

Examples:
rg-webapp-prod-eastus2-001
rg-sqlserver-dev-westus2-001
rg-shared-networking-global-001
```

**Create Resource Group:**
```bash
# Azure CLI
az group create \
  --name "rg-webapp-prod-eastus2-001" \
  --location "eastus2" \
  --tags "Environment=Production" "CostCenter=1234" "Owner=jane.doe@contoso.com"

# PowerShell
New-AzResourceGroup -Name "rg-webapp-prod-eastus2-001" `
  -Location "eastus2" `
  -Tag @{Environment="Production"; CostCenter="1234"; Owner="jane.doe@contoso.com"}
```

**Best Practices:**
1. **Align with deployment lifecycle**: Resources that deploy together, stay together
2. **Don't exceed 800 resources per RG**: Performance degrades after 800
3. **Use locks on production RGs**: Prevent accidental deletion
4. **Consistent tagging**: Cost center, owner, environment, application

**Resource Group Locks:**
```bash
# Prevent deletion (CanNotDelete)
az lock create \
  --name "DoNotDelete" \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --lock-type CanNotDelete \
  --notes "Production workload - requires approval to delete"

# Prevent all changes (ReadOnly)
az lock create \
  --name "ReadOnly" \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --lock-type ReadOnly

# List locks
az lock list --resource-group "rg-webapp-prod-eastus2-001"

# Delete lock
az lock delete --name "DoNotDelete" \
  --resource-group "rg-webapp-prod-eastus2-001"
```

### Resource Naming Conventions

Following Cloud Adoption Framework naming conventions:

| Resource Type | Prefix | Example |
|---------------|--------|---------|
| Resource Group | `rg-` | `rg-webapp-prod-eastus2-001` |
| Virtual Network | `vnet-` | `vnet-hub-prod-eastus2-001` |
| Subnet | `snet-` | `snet-web-tier-prod-eastus2-001` |
| Network Security Group | `nsg-` | `nsg-web-tier-prod-eastus2-001` |
| Virtual Machine | `vm-` | `vm-webapp01-prod-eastus2` |
| Storage Account | `st` | `stwebappprodeastus2001` (no hyphens) |
| Azure SQL Database | `sqldb-` | `sqldb-webapp-prod-eastus2-001` |
| Azure Cosmos DB | `cosmos-` | `cosmos-webapp-prod-eastus2-001` |
| Azure Key Vault | `kv-` | `kv-webapp-prod-eus2-001` |
| AKS Cluster | `aks-` | `aks-webapp-prod-eastus2-001` |
| Application Insights | `appi-` | `appi-webapp-prod-eastus2-001` |
| Log Analytics Workspace | `log-` | `log-platform-prod-eastus2-001` |

**Tagging Strategy:**

| Tag Name | Purpose | Example Values |
|----------|---------|----------------|
| `Environment` | Deployment environment | `Production`, `Development`, `Test` |
| `CostCenter` | Chargeback allocation | `1234`, `Finance`, `Engineering` |
| `Owner` | Technical owner email | `jane.doe@contoso.com` |
| `Application` | Application name | `CustomerPortal`, `InventorySystem` |
| `BusinessUnit` | Business owner | `Finance`, `HR`, `Sales` |
| `DataClassification` | Sensitivity level | `Public`, `Internal`, `Confidential`, `Restricted` |
| `Criticality` | Business criticality | `Mission-Critical`, `Business-Critical`, `Low` |
| `CostTracking` | Cost tracking ID | `Project-12345` |

---

## Infrastructure as Code

### Azure Resource Manager (ARM) Templates

ARM is Azure's native IaC format (JSON-based).

**Basic ARM Template Structure:**
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "vmName": {
      "type": "string",
      "defaultValue": "vm-webapp-prod-001"
    },
    "vmSize": {
      "type": "string",
      "defaultValue": "Standard_D4s_v5"
    }
  },
  "variables": {
    "location": "[resourceGroup().location]",
    "nicName": "[concat(parameters('vmName'), '-nic')]"
  },
  "resources": [
    {
      "type": "Microsoft.Compute/virtualMachines",
      "apiVersion": "2023-03-01",
      "name": "[parameters('vmName')]",
      "location": "[variables('location')]",
      "properties": {
        "hardwareProfile": {
          "vmSize": "[parameters('vmSize')]"
        }
      }
    }
  ],
  "outputs": {
    "vmId": {
      "type": "string",
      "value": "[resourceId('Microsoft.Compute/virtualMachines', parameters('vmName'))]"
    }
  }
}
```

**Deploying ARM Templates:**
```bash
# Deploy to resource group
az deployment group create \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --template-file "./vm-template.json" \
  --parameters vmName="vm-webapp01" vmSize="Standard_D4s_v5"

# Deploy to subscription level
az deployment sub create \
  --location "eastus2" \
  --template-file "./resource-group-template.json"

# What-if analysis (preview changes)
az deployment group what-if \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --template-file "./vm-template.json"
```

### Bicep: Modern ARM

Bicep is a DSL that transpiles to ARM (much cleaner syntax).

**Same VM in Bicep:**
```bicep
// Parameters
param vmName string = 'vm-webapp-prod-001'
param vmSize string = 'Standard_D4s_v5'
param location string = resourceGroup().location

// Variables
var nicName = '${vmName}-nic'

// Resources
resource vm 'Microsoft.Compute/virtualMachines@2023-03-01' = {
  name: vmName
  location: location
  properties: {
    hardwareProfile: {
      vmSize: vmSize
    }
    networkProfile: {
      networkInterfaces: [
        {
          id: nic.id
        }
      ]
    }
  }
}

resource nic 'Microsoft.Network/networkInterfaces@2023-04-01' = {
  name: nicName
  location: location
  properties: {
    ipConfigurations: [
      {
        name: 'ipconfig1'
        properties: {
          subnet: {
            id: subnetId
          }
        }
      }
    ]
  }
}

// Outputs
output vmId string = vm.id
```

**Deploy Bicep:**
```bash
# Bicep CLI compiles to ARM automatically
az deployment group create \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --template-file "./vm.bicep" \
  --parameters vmName="vm-webapp01"

# Compile Bicep to ARM (for inspection)
az bicep build --file ./vm.bicep

# Decompile ARM to Bicep (migration)
az bicep decompile --file ./vm-template.json
```

### Terraform with Azure

Many enterprises prefer Terraform for multi-cloud consistency.

**Same VM in Terraform:**
```hcl
# Configure Azure Provider
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.95"
    }
  }
}

provider "azurerm" {
  features {}
}

# Variables
variable "vm_name" {
  default = "vm-webapp-prod-001"
}

variable "vm_size" {
  default = "Standard_D4s_v5"
}

# Data sources
data "azurerm_resource_group" "main" {
  name = "rg-webapp-prod-eastus2-001"
}

# Resources
resource "azurerm_network_interface" "main" {
  name                = "${var.vm_name}-nic"
  location            = data.azurerm_resource_group.main.location
  resource_group_name = data.azurerm_resource_group.main.name

  ip_configuration {
    name                          = "ipconfig1"
    subnet_id                     = var.subnet_id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_linux_virtual_machine" "main" {
  name                = var.vm_name
  location            = data.azurerm_resource_group.main.location
  resource_group_name = data.azurerm_resource_group.main.name
  size                = var.vm_size
  admin_username      = "azureuser"

  network_interface_ids = [
    azurerm_network_interface.main.id
  ]

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }
}

# Outputs
output "vm_id" {
  value = azurerm_linux_virtual_machine.main.id
}
```

**Terraform Commands:**
```bash
# Initialize (download providers)
terraform init

# Plan changes
terraform plan -out=tfplan

# Apply changes
terraform apply tfplan

# Destroy resources
terraform destroy

# Format code
terraform fmt

# Validate syntax
terraform validate
```

**IaC Tool Comparison:**

| Criterion | ARM/Bicep | Terraform | Pulumi |
|-----------|-----------|-----------|--------|
| **Azure Native** | Yes | No | No |
| **Multi-Cloud** | No | Yes | Yes |
| **Language** | JSON/Bicep | HCL | TypeScript/Python/Go/C# |
| **State Management** | Azure (automatic) | Remote backend required | Cloud service |
| **Learning Curve** | Medium | Medium | Low (if you know the language) |
| **Tooling** | VS Code extension | Excellent | Good |
| **Enterprise Adoption** | High (Azure shops) | Highest | Growing |
| **Community** | Growing | Largest | Smallest |

---

## Azure CLI and PowerShell

### Azure CLI

**Installation:**
```bash
# macOS
brew update && brew install azure-cli

# Linux (Ubuntu/Debian)
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Windows (PowerShell)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'
```

**Authentication:**
```bash
# Interactive login (browser)
az login

# Service principal login
az login --service-principal \
  --username $APP_ID \
  --password $PASSWORD \
  --tenant $TENANT_ID

# Managed identity login (from Azure VM)
az login --identity

# List accounts
az account list --output table

# Set default subscription
az account set --subscription "Visual Studio Enterprise"

# Show current subscription
az account show
```

**Common CLI Patterns:**
```bash
# Create a resource group
az group create --name "rg-test-dev-eastus2-001" --location "eastus2"

# List all VMs in subscription
az vm list --output table

# List VMs in specific resource group
az vm list --resource-group "rg-webapp-prod-eastus2-001" --output table

# Get VM details (JSON)
az vm show --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01"

# Start a VM
az vm start --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01"

# Stop (deallocate) a VM
az vm deallocate --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01"

# Delete a VM (with prompt)
az vm delete --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01"

# Delete a VM (no prompt)
az vm delete --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01" --yes

# Query with JMESPath
az vm list --query "[?powerState=='VM running'].{Name:name, RG:resourceGroup}" --output table

# Use --no-wait for async operations
az vm start --resource-group "rg-webapp-prod-eastus2-001" --name "vm-webapp01" --no-wait
```

**Output Formats:**
```bash
# Table (human-readable)
az vm list --output table

# JSON (default, parseable)
az vm list --output json

# JSONC (JSON with comments)
az vm list --output jsonc

# YAML (for readability)
az vm list --output yaml

# TSV (tab-separated, for scripting)
az vm list --output tsv

# None (suppress output, for scripts)
az vm delete --name "vm-test" --resource-group "rg-test" --yes --output none
```

### Azure PowerShell

**Installation:**
```powershell
# Install Azure PowerShell module
Install-Module -Name Az -Repository PSGallery -Force

# Update to latest version
Update-Module -Name Az
```

**Authentication:**
```powershell
# Interactive login
Connect-AzAccount

# Service principal login
$credential = Get-Credential
Connect-AzAccount -ServicePrincipal -Credential $credential -Tenant $tenantId

# Managed identity login
Connect-AzAccount -Identity

# List subscriptions
Get-AzSubscription

# Set default subscription
Set-AzContext -SubscriptionId "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Show current context
Get-AzContext
```

**Common PowerShell Patterns:**
```powershell
# Create resource group
New-AzResourceGroup -Name "rg-test-dev-eastus2-001" -Location "eastus2"

# List all VMs
Get-AzVM

# List VMs in resource group
Get-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001"

# Get VM details
Get-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001" -Name "vm-webapp01"

# Start VM
Start-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001" -Name "vm-webapp01"

# Stop (deallocate) VM
Stop-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001" -Name "vm-webapp01" -Force

# Remove VM
Remove-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001" -Name "vm-webapp01" -Force

# Query and filter
Get-AzVM | Where-Object {$_.PowerState -eq "VM running"} | Select-Object Name, ResourceGroupName

# Async operations with -AsJob
Start-AzVM -ResourceGroupName "rg-webapp-prod-eastus2-001" -Name "vm-webapp01" -AsJob

# Check job status
Get-Job
```

**CLI vs PowerShell:**

| Aspect | Azure CLI | Azure PowerShell |
|--------|-----------|------------------|
| **Syntax** | Bash-friendly | PowerShell objects |
| **Platform** | Cross-platform (Python) | Cross-platform (PowerShell Core) |
| **Output** | JSON/Table/YAML | PowerShell objects |
| **Scripting** | Bash/Shell scripts | PowerShell scripts |
| **Pipeline** | Text-based | Object-based |
| **Learning Curve** | Lower | Higher (PowerShell syntax) |
| **Enterprise Windows** | Less common | More common |
| **DevOps Pipelines** | More common | Less common |

**My Recommendation:** Learn Azure CLI for automation, PowerShell for Windows admin tasks.

---

## Next Steps

Now that you understand Azure fundamentals:

1. **Next:** [Part 2 - Core Services](02-core-services.md) - Compute, networking, and storage
2. **Reference:** Keep this handy for region selection and resource hierarchy decisions
3. **Practice:** Deploy resources using CLI/Bicep to internalize hierarchy concepts

**Key Takeaways:**
- Azure's fabric controller architecture influences modern design
- Region and AZ selection is critical for resilience and compliance
- Resource hierarchy (Management Groups → Subscriptions → Resource Groups) enables governance at scale
- Choose IaC tools based on team expertise and multi-cloud strategy
- Master either CLI or PowerShell for operational efficiency

---

**Document Version:** 1.0 (May 2025)
**Last Updated:** 2025-05-13
**Next Review:** 2025-08-01 (quarterly updates recommended)
