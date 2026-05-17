# Part 2: Core Services - Compute, Networking, and Storage

## Table of Contents
1. [Compute Services](#compute-services)
2. [Virtual Machines Deep Dive](#virtual-machines-deep-dive)
3. [Platform Services (PaaS)](#platform-services)
4. [Containers and Orchestration](#containers-and-orchestration)
5. [Networking Services](#networking-services)
6. [Storage Services](#storage-services)
7. [Architecture Patterns](#architecture-patterns)

---

## Compute Services

### Azure Compute Service Decision Tree

```
What are you running?
    │
    ├─► Legacy application (can't modify)
    │   └─► Virtual Machines (IaaS)
    │
    ├─► Web application
    │   ├─► Existing code (minimal changes)
    │   │   └─► App Service
    │   ├─► Containerized
    │   │   ├─► Simple, single container
    │   │   │   └─► Container Instances or Container Apps
    │   │   └─► Microservices, complex
    │   │       └─► AKS (Kubernetes)
    │   └─► Event-driven, short tasks
    │       └─► Azure Functions
    │
    ├─► Batch processing
    │   ├─► Simple jobs
    │   │   └─► Azure Batch or Functions
    │   └─► Complex workflows
    │       └─► Azure Batch with VMs
    │
    └─► High-performance computing (HPC)
        └─► HB/HC/ND series VMs + Azure Batch
```

---

## Virtual Machines Deep Dive

### VM Series and Sizing

Azure VMs are organized by "series" optimized for different workloads.

| Series | vCPU:Memory Ratio | Use Case | Example Size | Price/Month* |
|--------|-------------------|----------|--------------|--------------|
| **B-Series** | Variable (burstable) | Dev/test, low CPU | B2s (2 vCPU, 4 GB) | $30 |
| **D-Series** | 1:4 (general purpose) | Web servers, app servers | D4s_v5 (4 vCPU, 16 GB) | $140 |
| **E-Series** | 1:8 (memory optimized) | Databases, caching | E4s_v5 (4 vCPU, 32 GB) | $190 |
| **F-Series** | 1:2 (compute optimized) | Batch, analytics, gaming | F4s_v2 (4 vCPU, 8 GB) | $120 |
| **M-Series** | 1:28 (ultra-memory) | SAP HANA, SQL large | M128s (128 vCPU, 2 TB) | $24,000 |
| **L-Series** | 1:8 (storage optimized) | NoSQL, data warehousing | L8s_v3 (8 vCPU, 64 GB) | $480 |
| **N-Series** | GPU-enabled | AI/ML, rendering, HPC | NC6s_v3 (6 vCPU, 112 GB, V100 GPU) | $3,000 |

*Approximate US East 2 pricing for Linux VMs (as of 2025)

### VM Size Naming Convention

Understanding VM names: `Standard_D4s_v5`

```
Standard_D4s_v5
│        │││ ││
│        │││ │└─► Version (v5 = latest)
│        │││ └──► Generation (sometimes)
│        ││└────► 's' = Premium SSD support
│        │└─────► Number of vCPUs (4)
│        └──────► Series (D = General Purpose)
└───────────────► SKU tier (Standard vs Basic)
```

**Suffixes:**
- `s` = Premium SSD support
- `a` = AMD processor
- `i` = Isolated (dedicated hardware)
- `m` = Memory-intensive (higher RAM)
- `t` = Tiny memory (lower RAM)
- `d` = Local temp disk included
- `l` = Low memory (lower RAM/vCPU ratio)

### Creating Virtual Machines

**CLI - Complete VM with all dependencies:**

```bash
#!/bin/bash
# Variables
RESOURCE_GROUP="rg-vm-prod-eastus2-001"
LOCATION="eastus2"
VM_NAME="vm-webapp01-prod"
VM_SIZE="Standard_D4s_v5"
IMAGE="Ubuntu2204"  # Canonical Ubuntu 22.04
ADMIN_USER="azureuser"
VNET_NAME="vnet-prod-eastus2-001"
SUBNET_NAME="snet-web-tier"
NSG_NAME="nsg-web-tier"
PUBLIC_IP_NAME="${VM_NAME}-pip"

# Create resource group
az group create \
  --name $RESOURCE_GROUP \
  --location $LOCATION

# Create virtual network
az network vnet create \
  --resource-group $RESOURCE_GROUP \
  --name $VNET_NAME \
  --address-prefix 10.0.0.0/16 \
  --subnet-name $SUBNET_NAME \
  --subnet-prefix 10.0.1.0/24

# Create network security group
az network nsg create \
  --resource-group $RESOURCE_GROUP \
  --name $NSG_NAME

# Create NSG rules
az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name $NSG_NAME \
  --name "AllowSSH" \
  --priority 1000 \
  --source-address-prefixes "*" \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 22 \
  --access Allow \
  --protocol Tcp

az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name $NSG_NAME \
  --name "AllowHTTPS" \
  --priority 1100 \
  --destination-port-ranges 443 \
  --access Allow \
  --protocol Tcp

# Associate NSG with subnet
az network vnet subnet update \
  --resource-group $RESOURCE_GROUP \
  --vnet-name $VNET_NAME \
  --name $SUBNET_NAME \
  --network-security-group $NSG_NAME

# Create public IP
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name $PUBLIC_IP_NAME \
  --sku Standard \
  --allocation-method Static

# Create VM
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name $VM_NAME \
  --size $VM_SIZE \
  --image $IMAGE \
  --vnet-name $VNET_NAME \
  --subnet $SUBNET_NAME \
  --public-ip-address $PUBLIC_IP_NAME \
  --admin-username $ADMIN_USER \
  --generate-ssh-keys \
  --os-disk-name "${VM_NAME}-osdisk" \
  --os-disk-size-gb 128 \
  --storage-sku Premium_LRS \
  --nsg "" \
  --tags "Environment=Production" "Application=WebApp" "Owner=ops@contoso.com"

# Enable boot diagnostics
az vm boot-diagnostics enable \
  --resource-group $RESOURCE_GROUP \
  --name $VM_NAME

# Get VM details
az vm show \
  --resource-group $RESOURCE_GROUP \
  --name $VM_NAME \
  --show-details

# Get public IP
az vm list-ip-addresses \
  --resource-group $RESOURCE_GROUP \
  --name $VM_NAME \
  --output table
```

**PowerShell - Same VM:**

```powershell
# Variables
$resourceGroup = "rg-vm-prod-eastus2-001"
$location = "eastus2"
$vmName = "vm-webapp01-prod"
$vmSize = "Standard_D4s_v5"
$vnetName = "vnet-prod-eastus2-001"
$subnetName = "snet-web-tier"
$nsgName = "nsg-web-tier"
$publicIpName = "$vmName-pip"

# Create resource group
New-AzResourceGroup -Name $resourceGroup -Location $location

# Create network security group rules
$nsgRuleSSH = New-AzNetworkSecurityRuleConfig `
  -Name "AllowSSH" `
  -Protocol Tcp `
  -Direction Inbound `
  -Priority 1000 `
  -SourceAddressPrefix * `
  -SourcePortRange * `
  -DestinationAddressPrefix * `
  -DestinationPortRange 22 `
  -Access Allow

$nsgRuleHTTPS = New-AzNetworkSecurityRuleConfig `
  -Name "AllowHTTPS" `
  -Protocol Tcp `
  -Direction Inbound `
  -Priority 1100 `
  -SourceAddressPrefix * `
  -SourcePortRange * `
  -DestinationAddressPrefix * `
  -DestinationPortRange 443 `
  -Access Allow

# Create NSG
$nsg = New-AzNetworkSecurityGroup `
  -ResourceGroupName $resourceGroup `
  -Location $location `
  -Name $nsgName `
  -SecurityRules $nsgRuleSSH,$nsgRuleHTTPS

# Create subnet with NSG
$subnetConfig = New-AzVirtualNetworkSubnetConfig `
  -Name $subnetName `
  -AddressPrefix "10.0.1.0/24" `
  -NetworkSecurityGroup $nsg

# Create virtual network
$vnet = New-AzVirtualNetwork `
  -ResourceGroupName $resourceGroup `
  -Location $location `
  -Name $vnetName `
  -AddressPrefix "10.0.0.0/16" `
  -Subnet $subnetConfig

# Create public IP
$publicIp = New-AzPublicIpAddress `
  -ResourceGroupName $resourceGroup `
  -Location $location `
  -Name $publicIpName `
  -AllocationMethod Static `
  -Sku Standard

# Create NIC
$nic = New-AzNetworkInterface `
  -ResourceGroupName $resourceGroup `
  -Location $location `
  -Name "$vmName-nic" `
  -SubnetId $vnet.Subnets[0].Id `
  -PublicIpAddressId $publicIp.Id

# Create VM configuration
$vmConfig = New-AzVMConfig -VMName $vmName -VMSize $vmSize | `
  Set-AzVMOperatingSystem -Linux -ComputerName $vmName -Credential (Get-Credential) | `
  Set-AzVMSourceImage -PublisherName "Canonical" -Offer "0001-com-ubuntu-server-jammy" -Skus "22_04-lts-gen2" -Version "latest" | `
  Add-AzVMNetworkInterface -Id $nic.Id | `
  Set-AzVMOSDisk -CreateOption FromImage -StorageAccountType Premium_LRS

# Create VM
New-AzVM -ResourceGroupName $resourceGroup -Location $location -VM $vmConfig

# Enable boot diagnostics
Set-AzVMBootDiagnostic -ResourceGroupName $resourceGroup -VMName $vmName -Enable

# Get VM details
Get-AzVM -ResourceGroupName $resourceGroup -Name $vmName -Status
```

### Availability Options

| Option | Uptime SLA | Protection Against | Use Case |
|--------|------------|---------------------|----------|
| **Single VM** | 99.9% (Premium SSD) | None | Dev/test |
| **Availability Set** | 99.95% | Hardware failure, updates | Traditional HA |
| **Availability Zones** | 99.99% | Datacenter failure | Mission-critical |
| **VM Scale Set** | 99.95% (AS) / 99.99% (AZ) | Hardware, datacenter, autoscaling | Scalable apps |

### Availability Sets

**Architecture:**
```
Availability Set
├── Fault Domain 1 (Rack 1)
│   ├── VM 1
│   └── VM 4
├── Fault Domain 2 (Rack 2)
│   ├── VM 2
│   └── VM 5
└── Fault Domain 3 (Rack 3)
    └── VM 3

Update Domains (logical):
- UD 1: VM 1, VM 2
- UD 2: VM 3, VM 4
- UD 3: VM 5
```

**Create Availability Set:**
```bash
# Create availability set with 3 fault domains and 5 update domains
az vm availability-set create \
  --resource-group $RESOURCE_GROUP \
  --name "avset-webapp-prod-001" \
  --platform-fault-domain-count 3 \
  --platform-update-domain-count 5

# Create VM in availability set
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod" \
  --availability-set "avset-webapp-prod-001" \
  --size "Standard_D4s_v5" \
  --image "Ubuntu2204"
```

### Availability Zones

**Create zone-redundant VMs:**
```bash
# Create VM in Zone 1
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod-z1" \
  --zone 1 \
  --size "Standard_D4s_v5" \
  --image "Ubuntu2204"

# Create VM in Zone 2
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp02-prod-z2" \
  --zone 2 \
  --size "Standard_D4s_v5" \
  --image "Ubuntu2204"

# Create VM in Zone 3
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp03-prod-z3" \
  --zone 3 \
  --size "Standard_D4s_v5" \
  --image "Ubuntu2204"
```

**Zone-redundant Public IP and Load Balancer:**
```bash
# Create zone-redundant public IP
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name "pip-lb-prod-zr" \
  --sku Standard \
  --zone 1 2 3

# Create zone-redundant load balancer
az network lb create \
  --resource-group $RESOURCE_GROUP \
  --name "lb-webapp-prod-zr" \
  --sku Standard \
  --public-ip-address "pip-lb-prod-zr" \
  --frontend-ip-name "fe-webapp" \
  --backend-pool-name "be-webapp"
```

### Virtual Machine Scale Sets (VMSS)

VMSS = Auto-scaling groups of identical VMs.

**Orchestration Modes:**

| Mode | Description | Use Case |
|------|-------------|----------|
| **Uniform** | Identical VMs from template | Stateless apps, horizontal scale |
| **Flexible** | Mix of VM sizes, manual control | Stateful apps, gradual migration |

**Create VMSS with autoscale:**

```bash
# Create VMSS
az vmss create \
  --resource-group $RESOURCE_GROUP \
  --name "vmss-webapp-prod-001" \
  --image "Ubuntu2204" \
  --instance-count 3 \
  --vm-sku "Standard_D4s_v5" \
  --vnet-name $VNET_NAME \
  --subnet $SUBNET_NAME \
  --lb "lb-webapp-prod" \
  --backend-pool-name "be-webapp" \
  --upgrade-policy-mode Automatic \
  --zones 1 2 3 \
  --admin-username azureuser \
  --generate-ssh-keys

# Configure autoscale
az monitor autoscale create \
  --resource-group $RESOURCE_GROUP \
  --name "autoscale-vmss-webapp" \
  --resource "vmss-webapp-prod-001" \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --min-count 3 \
  --max-count 10 \
  --count 3

# Scale out rule (CPU > 70%)
az monitor autoscale rule create \
  --resource-group $RESOURCE_GROUP \
  --autoscale-name "autoscale-vmss-webapp" \
  --condition "Percentage CPU > 70 avg 5m" \
  --scale out 1

# Scale in rule (CPU < 30%)
az monitor autoscale rule create \
  --resource-group $RESOURCE_GROUP \
  --autoscale-name "autoscale-vmss-webapp" \
  --condition "Percentage CPU < 30 avg 5m" \
  --scale in 1

# Update VMSS instances
az vmss update-instances \
  --resource-group $RESOURCE_GROUP \
  --name "vmss-webapp-prod-001" \
  --instance-ids "*"

# Manual scaling
az vmss scale \
  --resource-group $RESOURCE_GROUP \
  --name "vmss-webapp-prod-001" \
  --new-capacity 5
```

### Spot VMs (Cost Optimization)

Spot VMs use excess Azure capacity at up to 90% discount.

**Eviction Policy:**
- **Deallocate**: VM stopped, disk preserved (can restart)
- **Delete**: VM and disk deleted (lose everything)

**Create Spot VM:**
```bash
az vm create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-batch-spot-001" \
  --priority Spot \
  --max-price 0.05 \
  --eviction-policy Deallocate \
  --size "Standard_D4s_v5" \
  --image "Ubuntu2204"
```

**Best Practices for Spot VMs:**
1. **Use for interruptible workloads**: Batch jobs, dev/test, rendering
2. **Implement checkpointing**: Save state periodically
3. **Set reasonable max price**: Balance cost vs availability
4. **Use VMSS**: Spread across multiple VM types and zones
5. **Monitor evictions**: Azure Monitor alerts on eviction events

---

## Platform Services

### Azure App Service

Fully managed web app hosting (PaaS).

**App Service Plan Tiers:**

| Tier | Use Case | Features | Price/Month* |
|------|----------|----------|--------------|
| **Free (F1)** | Dev/test | 1 GB RAM, 60 min/day CPU | $0 |
| **Shared (D1)** | Dev/test | 1 GB RAM, 240 min/day CPU | $10 |
| **Basic (B1)** | Low-traffic prod | 1.75 GB RAM, always on | $55 |
| **Standard (S1)** | Production | Custom domains, SSL, slots | $70 |
| **Premium (P1v3)** | High-traffic | 8 GB RAM, 2 vCPU, VNet integration | $215 |
| **Isolated (I1v2)** | Enterprise | Dedicated env, ASE, compliance | $930 |

*US East 2 pricing (2025)

**Create App Service:**
```bash
# Create App Service Plan
az appservice plan create \
  --resource-group $RESOURCE_GROUP \
  --name "plan-webapp-prod-001" \
  --location $LOCATION \
  --sku P1V3 \
  --is-linux

# Create Web App
az webapp create \
  --resource-group $RESOURCE_GROUP \
  --plan "plan-webapp-prod-001" \
  --name "webapp-contoso-prod-001" \
  --runtime "NODE:18-lts"

# Configure custom domain
az webapp config hostname add \
  --resource-group $RESOURCE_GROUP \
  --webapp-name "webapp-contoso-prod-001" \
  --hostname "www.contoso.com"

# Enable HTTPS only
az webapp update \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --https-only true

# Create deployment slot (staging)
az webapp deployment slot create \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --slot staging

# Swap slots (staging → production)
az webapp deployment slot swap \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --slot staging \
  --target-slot production
```

**App Service Configuration:**
```bash
# Set app settings (environment variables)
az webapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --settings \
    "NODE_ENV=production" \
    "DATABASE_CONNECTION_STRING=@Microsoft.KeyVault(SecretUri=https://kv-prod.vault.azure.net/secrets/db-conn/)"

# Enable App Service logs
az webapp log config \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --application-logging filesystem \
  --level information \
  --web-server-logging filesystem

# Stream logs
az webapp log tail \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001"

# Configure autoscale
az monitor autoscale create \
  --resource-group $RESOURCE_GROUP \
  --resource "plan-webapp-prod-001" \
  --resource-type Microsoft.Web/serverfarms \
  --name "autoscale-webapp-prod" \
  --min-count 2 \
  --max-count 10 \
  --count 2
```

### Azure Functions

Serverless compute - pay per execution.

**Hosting Plans:**

| Plan | Use Case | Pricing Model | Cold Start |
|------|----------|---------------|------------|
| **Consumption** | Sporadic workloads | Per execution | Yes (~1-2s) |
| **Premium** | Production, VNet | Per vCPU-second, always warm | No |
| **Dedicated** | App Service Plan | Plan cost | No |

**Create Function App:**
```bash
# Create storage account (required for Functions)
az storage account create \
  --resource-group $RESOURCE_GROUP \
  --name "stfuncprodeus2001" \
  --location $LOCATION \
  --sku Standard_LRS

# Create Function App (Consumption plan)
az functionapp create \
  --resource-group $RESOURCE_GROUP \
  --name "func-orderprocessing-prod-001" \
  --storage-account "stfuncprodeus2001" \
  --consumption-plan-location $LOCATION \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4

# Create Function App (Premium plan)
az functionapp plan create \
  --resource-group $RESOURCE_GROUP \
  --name "plan-func-prod-001" \
  --location $LOCATION \
  --sku EP1

az functionapp create \
  --resource-group $RESOURCE_GROUP \
  --name "func-orderprocessing-prod-002" \
  --storage-account "stfuncprodeus2001" \
  --plan "plan-func-prod-001" \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4
```

**Example Function (JavaScript):**
```javascript
// HttpTrigger function
module.exports = async function (context, req) {
    context.log('Processing order...');
    
    const order = req.body;
    
    if (!order || !order.id) {
        context.res = {
            status: 400,
            body: "Please provide order in request body"
        };
        return;
    }
    
    // Process order logic here
    
    context.res = {
        status: 200,
        body: {
            message: "Order processed successfully",
            orderId: order.id
        }
    };
};
```

**function.json (bindings):**
```json
{
  "bindings": [
    {
      "authLevel": "function",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": ["post"]
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    },
    {
      "type": "queue",
      "direction": "out",
      "name": "orderQueue",
      "queueName": "orders",
      "connection": "AzureWebJobsStorage"
    }
  ]
}
```

---

## Containers and Orchestration

### Azure Container Instances (ACI)

Simplest way to run containers - no orchestration.

**Create Container:**
```bash
az container create \
  --resource-group $RESOURCE_GROUP \
  --name "aci-webapp-prod-001" \
  --image "nginx:latest" \
  --cpu 2 \
  --memory 4 \
  --ports 80 443 \
  --ip-address Public \
  --dns-name-label "webapp-contoso-prod" \
  --environment-variables \
    "API_KEY"="secretkey" \
  --secure-environment-variables \
    "DB_PASSWORD"="VerySecretPassword"

# Multi-container group (sidecar pattern)
az container create \
  --resource-group $RESOURCE_GROUP \
  --name "aci-multi-prod-001" \
  --image "nginx:latest" \
  --cpu 1 \
  --memory 1 \
  --file container-group.yaml
```

**container-group.yaml (multi-container):**
```yaml
apiVersion: '2021-09-01'
location: eastus2
name: aci-multi-prod-001
properties:
  containers:
  - name: nginx
    properties:
      image: nginx:latest
      resources:
        requests:
          cpu: 1
          memoryInGb: 1.5
      ports:
      - port: 80
  - name: logger
    properties:
      image: fluent/fluentd:latest
      resources:
        requests:
          cpu: 0.5
          memoryInGb: 0.5
  osType: Linux
  ipAddress:
    type: Public
    ports:
    - protocol: tcp
      port: 80
tags: {}
type: Microsoft.ContainerInstance/containerGroups
```

### Azure Container Apps

Modern serverless container platform (built on DAPR + Kubernetes).

**Features:**
- HTTP/HTTPS ingress
- Auto-scaling (0 to N)
- Revisions (versioning)
- DAPR integration
- Event-driven scaling (KEDA)

**Create Container App:**
```bash
# Create Container App Environment
az containerapp env create \
  --resource-group $RESOURCE_GROUP \
  --name "cae-prod-eastus2-001" \
  --location $LOCATION

# Create Container App
az containerapp create \
  --resource-group $RESOURCE_GROUP \
  --name "ca-webapp-prod-001" \
  --environment "cae-prod-eastus2-001" \
  --image "mcr.microsoft.com/azuredocs/containerapps-helloworld:latest" \
  --target-port 80 \
  --ingress external \
  --min-replicas 2 \
  --max-replicas 10 \
  --cpu 0.5 \
  --memory 1.0Gi

# Update Container App with new image
az containerapp update \
  --resource-group $RESOURCE_GROUP \
  --name "ca-webapp-prod-001" \
  --image "myregistry.azurecr.io/webapp:v2.0"

# Enable DAPR
az containerapp dapr enable \
  --resource-group $RESOURCE_GROUP \
  --name "ca-webapp-prod-001" \
  --dapr-app-id "webapp" \
  --dapr-app-port 80
```

---

## Networking Services

### Virtual Networks (VNets)

**CIDR Planning Best Practices:**

| Environment | VNet CIDR | Subnets | Notes |
|-------------|-----------|---------|-------|
| **Hub (Prod)** | 10.0.0.0/16 | /24 subnets | 65,536 IPs, shared services |
| **Spoke 1 (Prod App)** | 10.1.0.0/16 | /24 subnets | One VNet per major app |
| **Spoke 2 (Prod Data)** | 10.2.0.0/16 | /24 subnets | Separate data tier |
| **Dev/Test** | 10.100.0.0/16 | /24 subnets | Non-prod environments |

**Reserved IPs per Subnet:**
Azure reserves 5 IPs per subnet:
- `.0` - Network address
- `.1` - Default gateway
- `.2`, `.3` - Azure DNS
- `.255` - Broadcast address

So a `/24` (256 IPs) has only 251 usable IPs.

**Create VNet:**
```bash
# Create VNet with multiple subnets
az network vnet create \
  --resource-group $RESOURCE_GROUP \
  --name "vnet-prod-eastus2-001" \
  --location $LOCATION \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name "snet-web-tier" \
  --subnet-prefixes 10.0.1.0/24

# Add additional subnets
az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-prod-eastus2-001" \
  --name "snet-app-tier" \
  --address-prefixes 10.0.2.0/24

az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-prod-eastus2-001" \
  --name "snet-data-tier" \
  --address-prefixes 10.0.3.0/24

# Create subnet with service endpoints
az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-prod-eastus2-001" \
  --name "snet-data-tier" \
  --address-prefixes 10.0.3.0/24 \
  --service-endpoints Microsoft.Sql Microsoft.Storage
```

### Network Security Groups (NSGs)

**Rule Processing Order:**
1. Priority (100-4096, lower = higher priority)
2. Inbound rules processed first, then outbound
3. First matching rule wins (no further evaluation)
4. Default rules applied last (lowest priority)

**Default NSG Rules:**

| Priority | Name | Source | Dest | Port | Action |
|----------|------|--------|------|------|--------|
| 65000 | AllowVnetInBound | VirtualNetwork | VirtualNetwork | Any | Allow |
| 65001 | AllowAzureLoadBalancerInBound | AzureLoadBalancer | Any | Any | Allow |
| 65500 | DenyAllInBound | Any | Any | Any | Deny |

**Create NSG with Rules:**
```bash
# Create NSG
az network nsg create \
  --resource-group $RESOURCE_GROUP \
  --name "nsg-web-tier-prod-001"

# Allow HTTP from Internet
az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name "nsg-web-tier-prod-001" \
  --name "Allow-HTTP-Inbound" \
  --priority 100 \
  --source-address-prefixes "Internet" \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 80 \
  --access Allow \
  --protocol Tcp \
  --direction Inbound

# Allow HTTPS from Internet
az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name "nsg-web-tier-prod-001" \
  --name "Allow-HTTPS-Inbound" \
  --priority 110 \
  --destination-port-ranges 443 \
  --access Allow \
  --protocol Tcp

# Deny all other inbound (explicit, though default denies anyway)
az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name "nsg-web-tier-prod-001" \
  --name "Deny-All-Inbound" \
  --priority 4000 \
  --access Deny \
  --direction Inbound

# Associate NSG with subnet
az network vnet subnet update \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-prod-eastus2-001" \
  --name "snet-web-tier" \
  --network-security-group "nsg-web-tier-prod-001"
```

**Application Security Groups (ASGs):**

ASGs let you group VMs logically for NSG rules.

```bash
# Create ASGs
az network asg create \
  --resource-group $RESOURCE_GROUP \
  --name "asg-web-servers"

az network asg create \
  --resource-group $RESOURCE_GROUP \
  --name "asg-app-servers"

az network asg create \
  --resource-group $RESOURCE_GROUP \
  --name "asg-db-servers"

# Create NSG rule using ASG
az network nsg rule create \
  --resource-group $RESOURCE_GROUP \
  --nsg-name "nsg-prod-001" \
  --name "Allow-Web-to-App" \
  --priority 200 \
  --source-asgs "asg-web-servers" \
  --destination-asgs "asg-app-servers" \
  --destination-port-ranges 8080 \
  --access Allow \
  --protocol Tcp

# Associate NIC with ASG
az network nic ip-config update \
  --resource-group $RESOURCE_GROUP \
  --nic-name "vm-web01-nic" \
  --name "ipconfig1" \
  --application-security-groups "asg-web-servers"
```

### Load Balancer

**Standard vs Basic Load Balancer:**

| Feature | Basic | Standard |
|---------|-------|----------|
| **SLA** | None | 99.99% |
| **Backend Size** | 300 instances | 1000 instances |
| **Availability Zones** | No | Yes |
| **Health Probes** | HTTP, TCP | HTTP, HTTPS, TCP |
| **HA Ports** | No | Yes |
| **Security** | Open by default | Closed by default (NSG required) |
| **Price** | Free | Paid |

**Create Standard Load Balancer:**
```bash
# Create public IP
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name "pip-lb-prod-001" \
  --sku Standard \
  --allocation-method Static

# Create load balancer
az network lb create \
  --resource-group $RESOURCE_GROUP \
  --name "lb-webapp-prod-001" \
  --sku Standard \
  --public-ip-address "pip-lb-prod-001" \
  --frontend-ip-name "fe-webapp" \
  --backend-pool-name "be-webapp"

# Create health probe
az network lb probe create \
  --resource-group $RESOURCE_GROUP \
  --lb-name "lb-webapp-prod-001" \
  --name "probe-http-80" \
  --protocol Http \
  --port 80 \
  --path "/"

# Create load balancing rule
az network lb rule create \
  --resource-group $RESOURCE_GROUP \
  --lb-name "lb-webapp-prod-001" \
  --name "rule-http" \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name "fe-webapp" \
  --backend-pool-name "be-webapp" \
  --probe-name "probe-http-80"

# Add VMs to backend pool
az network nic ip-config address-pool add \
  --resource-group $RESOURCE_GROUP \
  --nic-name "vm-web01-nic" \
  --ip-config-name "ipconfig1" \
  --lb-name "lb-webapp-prod-001" \
  --address-pool "be-webapp"
```

### Application Gateway

Layer 7 load balancer with WAF capabilities.

**Features:**
- URL-based routing
- Multi-site hosting
- SSL termination
- Web Application Firewall (WAF)
- Cookie-based session affinity
- Private frontend IP (internal ALB)

**Create Application Gateway:**
```bash
# Create public IP
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name "pip-appgw-prod-001" \
  --sku Standard \
  --allocation-method Static

# Create Application Gateway subnet
az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-prod-eastus2-001" \
  --name "snet-appgw" \
  --address-prefixes 10.0.10.0/24

# Create Application Gateway
az network application-gateway create \
  --resource-group $RESOURCE_GROUP \
  --name "appgw-prod-eastus2-001" \
  --location $LOCATION \
  --sku WAF_v2 \
  --capacity 2 \
  --vnet-name "vnet-prod-eastus2-001" \
  --subnet "snet-appgw" \
  --public-ip-address "pip-appgw-prod-001" \
  --frontend-port 80 \
  --http-settings-cookie-based-affinity Enabled \
  --http-settings-port 80 \
  --http-settings-protocol Http

# Enable WAF
az network application-gateway waf-config set \
  --resource-group $RESOURCE_GROUP \
  --gateway-name "appgw-prod-eastus2-001" \
  --enabled true \
  --firewall-mode Prevention \
  --rule-set-version 3.2
```

---

## Storage Services

### Storage Account Types

| Type | Use Case | Protocols | Performance |
|------|----------|-----------|-------------|
| **Standard (v2)** | General purpose | Blob, File, Queue, Table | HDD-backed |
| **Premium Block Blob** | High IOPS blobs | Blob only | SSD-backed |
| **Premium File Share** | High IOPS files | SMB/NFS only | SSD-backed |
| **Premium Page Blob** | VM disks | Page blob only | SSD-backed |

### Blob Storage

**Access Tiers:**

| Tier | Use Case | Storage Cost | Access Cost |
|------|----------|--------------|-------------|
| **Hot** | Frequently accessed | Highest | Lowest |
| **Cool** | 30+ days retention | Medium | Medium |
| **Cold** | 90+ days retention | Low | High |
| **Archive** | Rare access (180+ days) | Lowest | Highest (rehydration) |

**Create Storage Account:**
```bash
# Create storage account
az storage account create \
  --resource-group $RESOURCE_GROUP \
  --name "stwebappprodeus2001" \
  --location $LOCATION \
  --sku Standard_GRS \
  --kind StorageV2 \
  --access-tier Hot \
  --https-only true \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false

# Create blob container
az storage container create \
  --account-name "stwebappprodeus2001" \
  --name "images" \
  --auth-mode login

# Upload blob
az storage blob upload \
  --account-name "stwebappprodeus2001" \
  --container-name "images" \
  --name "logo.png" \
  --file "./logo.png" \
  --auth-mode login

# Set blob tier
az storage blob set-tier \
  --account-name "stwebappprodeus2001" \
  --container-name "images" \
  --name "old-logo.png" \
  --tier Cool

# Create lifecycle management policy
az storage account management-policy create \
  --account-name "stwebappprodeus2001" \
  --policy @policy.json
```

**Lifecycle Policy (policy.json):**
```json
{
  "rules": [
    {
      "enabled": true,
      "name": "move-to-cool",
      "type": "Lifecycle",
      "definition": {
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        },
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"]
        }
      }
    }
  ]
}
```

### Azure Files

Managed SMB/NFS file shares.

**Create File Share:**
```bash
# Create file share
az storage share create \
  --account-name "stwebappprodeus2001" \
  --name "appdata" \
  --quota 100

# Mount on Linux
sudo mkdir /mnt/appdata
sudo mount -t cifs //stwebappprodeus2001.file.core.windows.net/appdata /mnt/appdata \
  -o username=stwebappprodeus2001,password=$STORAGE_KEY,serverino,nosharesock

# Mount on Windows
net use Z: \\stwebappprodeus2001.file.core.windows.net\appdata /user:Azure\stwebappprodeus2001 $STORAGE_KEY
```

---

## Architecture Patterns

### Three-Tier Web Application

```
                    Internet
                       │
                  ┌────▼────┐
                  │ Azure   │
                  │  Front  │
                  │  Door   │
                  └────┬────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
     ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
     │  App    │  │  App    │  │  App    │
     │ Gateway │  │ Gateway │  │ Gateway │
     │  (AZ1)  │  │  (AZ2)  │  │  (AZ3)  │
     └────┬────┘  └────┬────┘  └────┬────┘
          │            │            │
          └────────────┼────────────┘
                       │
                  VNet Peering
                       │
     ┌─────────────────┼─────────────────┐
     │                 │                 │
┌────▼────┐       ┌────▼────┐       ┌────▼────┐
│ Web Tier│       │ App Tier│       │Data Tier│
│ (VMSS)  │       │ (VMSS)  │       │ (SQL MI)│
│10.0.1.0 │       │10.0.2.0 │       │10.0.3.0 │
└─────────┘       └─────────┘       └─────────┘
```

**Best Practices Summary:**

1. **Compute**: Use PaaS (App Service, Functions, Container Apps) unless IaaS required
2. **Availability**: Zone-redundant for prod, availability sets minimum
3. **Scaling**: Horizontal (VMSS/autoscale) better than vertical
4. **Networking**: Hub-spoke topology, NSGs everywhere, use ASGs
5. **Storage**: Choose tier based on access patterns, enable lifecycle policies
6. **Security**: Managed identities, private endpoints, Key Vault for secrets

---

**Next:** [Part 3 - Identity and Security](03-identity-and-security.md)
