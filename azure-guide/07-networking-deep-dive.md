# Part 7: Networking Deep Dive

---

## 7.1 Hub-Spoke Topology

```
                    ┌─────────────────────────────┐
                    │      Hub VNet (10.0.0.0/16)  │
                    │                               │
                    │  ┌───────────┐ ┌───────────┐ │
                    │  │Azure      │ │Azure      │ │
                    │  │Firewall   │ │Bastion    │ │
                    │  │10.0.1.0/24│ │10.0.2.0/24│ │
                    │  └───────────┘ └───────────┘ │
                    │  ┌───────────┐ ┌───────────┐ │
                    │  │VPN/ER     │ │DNS Private │ │
                    │  │Gateway    │ │Resolver    │ │
                    │  │10.0.3.0/27│ │10.0.4.0/24│ │
                    │  └───────────┘ └───────────┘ │
                    └───────┬───────────┬───────────┘
                            │  Peering  │
               ┌────────────┘           └────────────┐
               │                                      │
    ┌──────────▼──────────┐            ┌──────────────▼──────────┐
    │ Spoke: Production    │            │ Spoke: Development       │
    │ (10.1.0.0/16)       │            │ (10.2.0.0/16)           │
    │                      │            │                          │
    │ ┌──────────────────┐│            │ ┌──────────────────────┐│
    │ │AKS: 10.1.0.0/20  ││            │ │AKS: 10.2.0.0/20     ││
    │ │App GW:10.1.16.0/24│            │ │App GW:10.2.16.0/24  ││
    │ │PvtEnd:10.1.17.0/24│            │ │PvtEnd:10.2.17.0/24  ││
    │ │Data:10.1.18.0/24  ││            │ │Data:10.2.18.0/24    ││
    │ └──────────────────┘│            │ └──────────────────────┘│
    └─────────────────────┘            └────────────────────────┘
```

---

## 7.2 Private Endpoints vs Service Endpoints

| Feature | Service Endpoints | Private Endpoints |
|---------|------------------|-------------------|
| **Traffic path** | Optimized route over Azure backbone | Private IP in your VNet |
| **DNS** | Public endpoint | Private DNS zone required |
| **Cross-region** | No | Yes |
| **Cross-VNet** | No (subnet-level) | Yes (via peering/VPN) |
| **On-premises access** | No | Yes (via VPN/ExpressRoute) |
| **Cost** | Free | Per-hour + per-GB |
| **NSG support** | Source filtering only | Full NSG on private endpoint |
| **Recommendation** | Legacy; use Private Endpoints | Preferred for new deployments |

### Private Endpoint Configuration

```bicep
resource privateEndpoint 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: 'pe-sqlserver'
  location: location
  properties: {
    subnet: {
      id: subnet.id
    }
    privateLinkServiceConnections: [
      {
        name: 'sql-connection'
        properties: {
          privateLinkServiceId: sqlServer.id
          groupIds: ['sqlServer']
        }
      }
    ]
  }
}

resource privateDnsZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: 'privatelink.database.windows.net'
  location: 'global'
}

resource privateDnsZoneLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  parent: privateDnsZone
  name: 'hub-vnet-link'
  location: 'global'
  properties: {
    virtualNetwork: { id: hubVnet.id }
    registrationEnabled: false
  }
}

resource dnsRecord 'Microsoft.Network/privateDnsZones/A@2020-06-01' = {
  parent: privateDnsZone
  name: sqlServerName
  properties: {
    ttl: 300
    aRecords: [
      { ipv4Address: privateEndpoint.properties.customDnsConfigs[0].ipAddresses[0] }
    ]
  }
}
```

---

## 7.3 Hybrid Connectivity

### ExpressRoute vs VPN

| Feature | ExpressRoute | VPN Gateway |
|---------|-------------|-------------|
| **Connection** | Dedicated circuit via provider | IPSec over internet |
| **Bandwidth** | 50 Mbps - 100 Gbps | Up to 10 Gbps (VpnGw5) |
| **Latency** | Predictable, low | Variable |
| **SLA** | 99.95% (standard) | 99.95% (active-active) |
| **Cost** | $$$ (circuit + gateway) | $ (gateway only) |
| **Encryption** | MACsec (link level), optional IPSec | IPSec built-in |
| **Use case** | Production, large data transfer | Dev/staging, backup connectivity |

### ExpressRoute Architecture

```
On-Premises          Provider Edge         Azure
────────────         ─────────────         ─────
                     ┌───────────┐
┌──────────┐   WAN   │ Provider  │  MSEE    ┌──────────────┐
│ Customer │────────►│ Edge      │─────────►│ ExpressRoute │
│ Edge     │         │ Router    │          │ Gateway      │
│ Router   │         │           │          │ (VNet)       │
└──────────┘         └───────────┘          └──────────────┘

Peering Types:
• Azure Private Peering — access VNets (10.x.x.x)
• Microsoft Peering — access M365, Azure PaaS (public IPs via BGP)
```

### Azure Virtual WAN

```bicep
resource virtualWan 'Microsoft.Network/virtualWans@2023-09-01' = {
  name: 'global-vwan'
  location: location
  properties: {
    type: 'Standard'                    // Basic or Standard
    allowBranchToBranchTraffic: true
    allowVnetToVnetTraffic: true
  }
}

resource hub 'Microsoft.Network/virtualHubs@2023-09-01' = {
  name: 'hub-eastus'
  location: 'eastus'
  properties: {
    virtualWan: { id: virtualWan.id }
    addressPrefix: '10.100.0.0/24'
    sku: 'Standard'
  }
}
```

---

## 7.4 Azure Firewall

### Firewall Policy

```bicep
resource firewallPolicy 'Microsoft.Network/firewallPolicies@2023-09-01' = {
  name: 'fw-policy-production'
  location: location
  properties: {
    sku: { tier: 'Premium' }           // Standard or Premium
    threatIntelMode: 'Deny'
    intrusionDetection: {
      mode: 'Deny'                     // Premium only: IDPS
      configuration: {
        signatureOverrides: []
        bypassTrafficSettings: []
      }
    }
    dnsSettings: {
      enableProxy: true
      servers: ['10.0.4.4']            // Custom DNS
    }
  }
}

resource ruleCollectionGroup 'Microsoft.Network/firewallPolicies/ruleCollectionGroups@2023-09-01' = {
  parent: firewallPolicy
  name: 'DefaultApplicationRuleCollectionGroup'
  properties: {
    priority: 300
    ruleCollections: [
      {
        name: 'allow-internet'
        ruleCollectionType: 'FirewallPolicyFilterRuleCollection'
        action: { type: 'Allow' }
        priority: 100
        rules: [
          {
            ruleType: 'ApplicationRule'
            name: 'allow-azure-services'
            sourceAddresses: ['10.0.0.0/8']
            protocols: [{ protocolType: 'Https', port: 443 }]
            targetFqdns: [
              '*.microsoft.com'
              '*.azure.com'
              '*.windows.net'
            ]
          }
          {
            ruleType: 'ApplicationRule'
            name: 'allow-container-registries'
            sourceAddresses: ['10.1.0.0/20']      // AKS subnet
            protocols: [{ protocolType: 'Https', port: 443 }]
            targetFqdns: [
              '*.azurecr.io'
              'mcr.microsoft.com'
              '*.docker.io'
            ]
          }
        ]
      }
      {
        name: 'deny-all'
        ruleCollectionType: 'FirewallPolicyFilterRuleCollection'
        action: { type: 'Deny' }
        priority: 65000
        rules: [
          {
            ruleType: 'NetworkRule'
            name: 'deny-all-traffic'
            sourceAddresses: ['*']
            destinationAddresses: ['*']
            destinationPorts: ['*']
            ipProtocols: ['Any']
          }
        ]
      }
    ]
  }
}
```

---

## 7.5 Application Delivery

### Azure Front Door

| Feature | Front Door Standard | Front Door Premium |
|---------|-------------------|-------------------|
| Custom domains | Yes | Yes |
| SSL offloading | Yes | Yes |
| WAF | Basic rule sets | Managed + custom rules, bot protection |
| Private Link origins | No | Yes |
| Reports & analytics | Basic | Advanced |
| DDoS protection | L7 | L3/L4/L7 |

### Application Gateway with WAF

```bash
# Create Application Gateway with WAF v2
az network application-gateway create \
  --name "appgw-production" \
  --resource-group "production-rg" \
  --location "eastus" \
  --sku WAF_v2 \
  --capacity 2 \
  --vnet-name "spoke-prod-vnet" \
  --subnet "appgw-subnet" \
  --http-settings-cookie-based-affinity Disabled \
  --frontend-port 443 \
  --http-settings-port 8080 \
  --http-settings-protocol Http \
  --public-ip-address "appgw-pip" \
  --priority 100 \
  --waf-policy "waf-policy-production"
```

---

## 7.6 Network Troubleshooting

### Common Issues and Diagnostics

| Issue | Diagnostic Tool | Command |
|-------|----------------|---------|
| VM can't reach internet | Effective routes | `az network nic show-effective-route-table` |
| NSG blocking traffic | NSG flow logs | `az network watcher flow-log show` |
| DNS resolution failing | DNS diagnostic | `az network dns record-set list` |
| Private endpoint not resolving | nslookup in VNet | Check private DNS zone links |
| ExpressRoute circuit down | Circuit status | `az network express-route show` |
| VPN tunnel disconnected | Connection status | `az network vpn-connection show` |

```bash
# Check effective routes for a NIC
az network nic show-effective-route-table \
  --resource-group "production-rg" \
  --name "vm-nic-01" \
  --output table

# Check effective NSG rules
az network nic list-effective-nsg \
  --resource-group "production-rg" \
  --name "vm-nic-01"

# IP flow verify (Network Watcher)
az network watcher test-ip-flow \
  --direction Outbound \
  --local 10.1.0.4:* \
  --protocol TCP \
  --remote 10.2.0.4:443 \
  --vm "vm-01" \
  --resource-group "production-rg"

# Connection troubleshoot
az network watcher troubleshooting start \
  --resource "vpn-gateway-01" \
  --resource-type vpnGateway \
  --resource-group "hub-rg" \
  --storage-account "diagnosticsstorage" \
  --storage-path "https://diagnosticsstorage.blob.core.windows.net/troubleshoot"
```

---

*Next: [Part 8 — Enterprise Patterns and Governance](08-enterprise-patterns.md)*
