# Part 8: Enterprise Patterns and Governance

---

## 8.1 Cloud Adoption Framework (CAF)

### Azure Landing Zones

```
Tenant Root Group
├── Platform (Management Group)
│   ├── Management
│   │   └── Sub: management-001
│   │       ├── Log Analytics workspace (central)
│   │       ├── Automation account
│   │       └── Microsoft Sentinel
│   ├── Connectivity
│   │   └── Sub: connectivity-001
│   │       ├── Hub VNet + Azure Firewall
│   │       ├── ExpressRoute/VPN Gateways
│   │       ├── Azure DNS Private Resolver
│   │       └── DDoS Protection Plan
│   └── Identity
│       └── Sub: identity-001
│           ├── Domain Controllers
│           └── Microsoft Entra Connect
│
├── Landing Zones (Management Group)
│   ├── Corp (connected to hub)
│   │   ├── Sub: prod-corp-001 (Production)
│   │   ├── Sub: staging-corp-001 (Staging)
│   │   └── Sub: dev-corp-001 (Development)
│   └── Online (internet-facing)
│       ├── Sub: prod-online-001
│       └── Sub: staging-online-001
│
├── Sandbox (Management Group)
│   └── Sub: sandbox-* (experimentation, no connectivity)
│
└── Decommissioned (Management Group)
    └── Sub: decom-* (being cleaned up)
```

---

## 8.2 Azure Policy

### Policy Categories

| Category | Purpose | Example |
|----------|---------|---------|
| **Allowed locations** | Data sovereignty | Only deploy to US East, US West |
| **Allowed resource types** | Cost control | No GPU VMs in dev subscriptions |
| **Tag enforcement** | Governance | Require `env`, `team`, `cost-center` tags |
| **Security** | Compliance | Require encryption, HTTPS only |
| **Network** | Segmentation | Deny public IPs, require NSGs |
| **Monitoring** | Observability | Deploy diagnostic settings automatically |

### Custom Policy Definition

```json
{
  "mode": "All",
  "policyRule": {
    "if": {
      "allOf": [
        {
          "field": "type",
          "equals": "Microsoft.Storage/storageAccounts"
        },
        {
          "field": "Microsoft.Storage/storageAccounts/allowBlobPublicAccess",
          "notEquals": false
        }
      ]
    },
    "then": {
      "effect": "deny"
    }
  },
  "parameters": {},
  "displayName": "Storage accounts must not allow public blob access",
  "description": "Denies creation or modification of storage accounts that allow public blob access"
}
```

### DeployIfNotExists Policy

```json
{
  "mode": "Indexed",
  "policyRule": {
    "if": {
      "field": "type",
      "equals": "Microsoft.KeyVault/vaults"
    },
    "then": {
      "effect": "DeployIfNotExists",
      "details": {
        "type": "Microsoft.Insights/diagnosticSettings",
        "existenceCondition": {
          "field": "Microsoft.Insights/diagnosticSettings/logs.enabled",
          "equals": true
        },
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/b24988ac-6180-42a0-ab88-20f7382dd24c"
        ],
        "deployment": {
          "properties": {
            "mode": "incremental",
            "template": {
              "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
              "resources": [
                {
                  "type": "Microsoft.KeyVault/vaults/providers/diagnosticSettings",
                  "apiVersion": "2021-05-01-preview",
                  "name": "[concat(parameters('vaultName'), '/Microsoft.Insights/setByPolicy')]",
                  "properties": {
                    "workspaceId": "[parameters('logAnalyticsWorkspace')]",
                    "logs": [
                      {
                        "category": "AuditEvent",
                        "enabled": true
                      }
                    ]
                  }
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

---

## 8.3 Cost Management

### Cost Optimization Strategies

| Strategy | Savings | Effort |
|----------|---------|--------|
| **Reserved Instances (1yr)** | 30-40% | Low |
| **Reserved Instances (3yr)** | 55-65% | Low |
| **Azure Savings Plans** | 15-30% (flexible) | Low |
| **Spot VMs** | 60-90% | Medium (handle eviction) |
| **Auto-shutdown (dev/test)** | 60-70% | Low |
| **Right-sizing** | 20-40% | Medium |
| **Azure Hybrid Benefit** | 40-80% (Windows/SQL) | Low (existing licenses) |
| **Dev/Test pricing** | 40-55% | Low (eligible subscriptions) |

### Cost Alert Configuration

```bash
# Create budget with alerts
az consumption budget create \
  --budget-name "production-monthly" \
  --amount 50000 \
  --time-grain monthly \
  --start-date "2025-01-01" \
  --end-date "2025-12-31" \
  --resource-group "production-rg" \
  --notifications '{
    "80percent": {
      "enabled": true,
      "operator": "GreaterThanOrEqualTo",
      "threshold": 80,
      "contactEmails": ["platform-team@example.com"],
      "contactRoles": ["Owner"]
    },
    "100percent": {
      "enabled": true,
      "operator": "GreaterThanOrEqualTo",
      "threshold": 100,
      "contactEmails": ["platform-team@example.com", "finance@example.com"],
      "contactRoles": ["Owner", "Contributor"]
    }
  }'
```

---

## 8.4 Disaster Recovery Patterns

### DR Strategies by Tier

| Tier | Strategy | RTO | RPO | Azure Pattern |
|------|----------|-----|-----|--------------|
| **Tier 1** (Mission Critical) | Active-Active | < 5 min | 0 | Multi-region with Traffic Manager, Cosmos DB multi-write |
| **Tier 2** (Business Critical) | Warm Standby | < 30 min | < 5 min | ASR, Geo-replicated SQL, paired regions |
| **Tier 3** (Important) | Pilot Light | < 4 hours | < 1 hour | ASR, geo-redundant storage, scripted recovery |
| **Tier 4** (Non-Critical) | Backup & Restore | < 24 hours | < 24 hours | Geo-redundant backup, IaC rebuild |

### Azure Site Recovery (ASR)

```bash
# Enable replication for VMs
az site-recovery replication-protected-item create \
  --fabric-name "primary-fabric" \
  --protection-container "primary-container" \
  --name "vm-01-replication" \
  --vault-name "recovery-vault" \
  --resource-group "dr-rg" \
  --policy-id "/subscriptions/.../replicationPolicies/24-hour-policy" \
  --provider-specific-details '{
    "instanceType": "A2A",
    "fabricObjectId": "/subscriptions/.../virtualMachines/vm-01",
    "recoveryResourceGroupId": "/subscriptions/.../resourceGroups/dr-rg",
    "recoveryAvailabilityZone": "2"
  }'

# Test failover
az site-recovery replication-protected-item test-failover \
  --name "vm-01-replication" \
  --vault-name "recovery-vault" \
  --resource-group "dr-rg" \
  --fabric-name "primary-fabric" \
  --protection-container "primary-container" \
  --network-id "/subscriptions/.../virtualNetworks/dr-test-vnet"
```

---

## 8.5 Well-Architected Framework Assessment

### Reliability Checklist

| Check | Azure Service | Implementation |
|-------|-------------|----------------|
| Multi-AZ deployment | Availability Zones | Zone-redundant resources |
| Health probes | Load Balancer / App Gateway | Custom health endpoints |
| Auto-healing | App Service / VMSS | Automatic instance replacement |
| Circuit breaker | Application-level | Polly (.NET), resilience4j (Java) |
| Bulkhead isolation | Separate resource groups | Blast radius containment |
| Chaos engineering | Azure Chaos Studio | Fault injection experiments |

### Security Checklist

| Check | Implementation |
|-------|---------------|
| Zero Trust network | Private endpoints, NSGs, Azure Firewall |
| Identity-first security | Managed Identity, Conditional Access |
| Encryption at rest | Azure-managed keys (default), CMK for sensitive |
| Encryption in transit | TLS 1.2+, enforced on all services |
| Secret management | Key Vault with RBAC, no secrets in code |
| Security monitoring | Defender for Cloud, Sentinel |
| Vulnerability scanning | Defender for Servers, Container registries |
| Compliance | Azure Policy, Blueprints, Regulatory compliance dashboard |

---

## 8.6 Azure CLI Quick Reference

```bash
# Authentication
az login                                    # Interactive login
az login --identity                         # Managed Identity
az login --service-principal -u $APP_ID -p $SECRET --tenant $TENANT

# Subscription management
az account list --output table
az account set --subscription "Production"

# Resource operations
az resource list --resource-group "prod-rg" --output table
az resource show --ids "/subscriptions/.../resourceGroups/prod-rg/..."
az tag create --resource-id $RESOURCE_ID --tags env=production team=platform

# VM operations
az vm list --resource-group "prod-rg" --output table
az vm start --resource-group "prod-rg" --name "vm-01"
az vm deallocate --resource-group "prod-rg" --name "vm-01"
az vm run-command invoke --resource-group "prod-rg" --name "vm-01" \
  --command-id RunShellScript --scripts "df -h"

# AKS operations
az aks get-credentials --resource-group "prod-rg" --name "aks-prod"
az aks nodepool scale --resource-group "prod-rg" --cluster-name "aks-prod" \
  --name "userpool" --node-count 5
az aks update --resource-group "prod-rg" --name "aks-prod" \
  --enable-defender

# Networking
az network vnet list --output table
az network nsg rule list --resource-group "prod-rg" --nsg-name "prod-nsg"
az network private-endpoint list --resource-group "prod-rg"

# Storage
az storage account list --output table
az storage blob list --account-name "prodstore" --container-name "data"

# Monitoring
az monitor metrics list --resource $RESOURCE_ID --metric "Percentage CPU"
az monitor log-analytics query --workspace $WORKSPACE_ID \
  --analytics-query "Heartbeat | summarize count() by Computer"
```

---

*This completes the Azure Knowledge Base.*

*Return to [Index](00-index.md)*
