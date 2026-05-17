# Part 6: Monitoring and Operations

## Table of Contents
1. [Azure Monitor Architecture](#azure-monitor-architecture)
2. [Log Analytics and KQL](#log-analytics-and-kql)
3. [Application Insights](#application-insights)
4. [Alerts and Action Groups](#alerts-and-action-groups)
5. [Azure Resource Graph](#azure-resource-graph)
6. [Azure Automation](#azure-automation)
7. [Azure Arc](#azure-arc)
8. [Operational Best Practices](#operational-best-practices)

---

## Azure Monitor Architecture

### Azure Monitor Ecosystem

```
Data Sources                  Azure Monitor                 Consumers
─────────────                ──────────────                ──────────
Azure Resources         ┌─────────────────┐
├─ Metrics (1min)  ────►│   Metrics DB    │───► Metrics Explorer
├─ Activity Logs   ────►│   (Time-series) │───► Dashboards
└─ Diagnostics     ────►└─────────────────┘───► Alerts
                                                 
Application              ┌─────────────────┐
└─ App Insights    ────►│  App Insights   │───► App Map
                         │  (APM)          │───► Live Metrics
                         └─────────────────┘───► Transaction Search

Logs                     ┌─────────────────┐
├─ Diagnostic Logs ────►│ Log Analytics   │───► KQL Queries
├─ VM Agent Logs   ────►│  Workspace      │───► Workbooks
├─ Container Logs  ────►│  (Kusto DB)     │───► Azure Sentinel
└─ Custom Logs     ────►└─────────────────┘───► Grafana
```

### Data Collection Rules (DCR)

Modern way to configure data collection (replaces legacy agents).

**Create DCR for VM:**
```bash
# Install Azure Monitor Agent (AMA) on VM
az vm extension set \
  --resource-group $RESOURCE_GROUP \
  --vm-name "vm-webapp01-prod" \
  --name AzureMonitorLinuxAgent \
  --publisher Microsoft.Azure.Monitor \
  --enable-auto-upgrade true

# Create DCR (via Portal or ARM template)
# DCR defines:
# - Data sources (performance counters, syslog, events)
# - Destinations (Log Analytics workspaces)
# - Transformations (filter, parse, enrich)
```

**DCR Example (ARM Template):**
```json
{
  "type": "Microsoft.Insights/dataCollectionRules",
  "apiVersion": "2022-06-01",
  "name": "dcr-linux-vms-prod",
  "location": "eastus2",
  "properties": {
    "dataSources": {
      "performanceCounters": [
        {
          "name": "perfCounters",
          "streams": ["Microsoft-Perf"],
          "samplingFrequencyInSeconds": 60,
          "counterSpecifiers": [
            "Processor(*)\\% Processor Time",
            "Memory(*)\\Available MBytes",
            "Logical Disk(*)\\% Free Space"
          ]
        }
      ],
      "syslog": [
        {
          "name": "syslog",
          "streams": ["Microsoft-Syslog"],
          "facilityNames": ["auth", "authpriv", "cron", "daemon", "kern", "syslog"],
          "logLevels": ["Warning", "Error", "Critical"]
        }
      ]
    },
    "destinations": {
      "logAnalytics": [
        {
          "workspaceResourceId": "/subscriptions/.../resourceGroups/.../providers/Microsoft.OperationalInsights/workspaces/log-prod-eus2-001",
          "name": "centralWorkspace"
        }
      ]
    },
    "dataFlows": [
      {
        "streams": ["Microsoft-Perf", "Microsoft-Syslog"],
        "destinations": ["centralWorkspace"]
      }
    ]
  }
}
```

---

## Log Analytics and KQL

### Log Analytics Workspaces

**Workspace Design Patterns:**

| Pattern | Description | Use Case |
|---------|-------------|----------|
| **Centralized** | One workspace for entire organization | Simplest, best for most |
| **Decentralized** | Workspace per team/app | RBAC isolation, compliance |
| **Hybrid** | Regional workspaces + central | Data residency requirements |

**Create Log Analytics Workspace:**
```bash
az monitor log-analytics workspace create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "log-prod-eus2-001" \
  --location $LOCATION \
  --retention-time 90 \
  --sku PerGB2018

# Get workspace ID
WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "log-prod-eus2-001" \
  --query customerId -o tsv)

# Get shared key (for agent configuration)
az monitor log-analytics workspace get-shared-keys \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "log-prod-eus2-001"
```

### KQL Query Language

**20+ Production-Ready KQL Queries:**

#### 1. Failed VM Logins (Security)
```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625  // Failed login
| where AccountType == "User"
| summarize FailedAttempts = count() by Account, Computer, IpAddress
| where FailedAttempts > 5
| order by FailedAttempts desc
```

#### 2. Successful VM Logins (Audit)
```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4624  // Successful login
| where LogonType in (10, 3)  // Remote interactive or network
| project TimeGenerated, Computer, Account, IpAddress, LogonType
| order by TimeGenerated desc
```

#### 3. VM CPU Utilization (Performance)
```kql
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| where InstanceName == "_Total"
| summarize AvgCPU = avg(CounterValue), MaxCPU = max(CounterValue) by Computer, bin(TimeGenerated, 5m)
| where AvgCPU > 80
| render timechart
```

#### 4. VM Memory Utilization
```kql
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Memory" and CounterName == "Available MBytes"
| summarize AvgMemory = avg(CounterValue), MinMemory = min(CounterValue) by Computer, bin(TimeGenerated, 5m)
| extend MemoryPressure = iff(MinMemory < 500, "Critical", iff(MinMemory < 1024, "Warning", "Normal"))
| where MemoryPressure != "Normal"
| render timechart
```

#### 5. VM Disk Space
```kql
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "LogicalDisk" and CounterName == "% Free Space"
| where InstanceName !in ("_Total", "HarddiskVolume1")
| summarize AvgFreeSpace = avg(CounterValue) by Computer, InstanceName, bin(TimeGenerated, 15m)
| where AvgFreeSpace < 20
| project TimeGenerated, Computer, Drive = InstanceName, FreeSpacePercent = AvgFreeSpace
| order by FreeSpacePercent asc
```

#### 6. Application Errors (Application Insights)
```kql
exceptions
| where timestamp > ago(1h)
| summarize ErrorCount = count() by type, outerMessage, cloud_RoleName
| order by ErrorCount desc
| take 20
```

#### 7. Slow API Requests
```kql
requests
| where timestamp > ago(1h)
| where duration > 3000  // Slower than 3 seconds
| summarize SlowRequests = count(), AvgDuration = avg(duration) by name, resultCode
| order by SlowRequests desc
```

#### 8. Failed HTTP Requests
```kql
requests
| where timestamp > ago(24h)
| where success == false
| summarize FailedRequests = count() by name, resultCode, cloud_RoleName
| order by FailedRequests desc
```

#### 9. Top Resource Consumers (Cost)
```kql
AzureActivity
| where TimeGenerated > ago(30d)
| where OperationNameValue endswith "/write"
| where ActivityStatusValue == "Success"
| summarize ResourceCreations = count() by Caller, ResourceProviderValue, ResourceGroup
| order by ResourceCreations desc
| take 20
```

#### 10. Resource Deletions (Audit)
```kql
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue endswith "/delete"
| where ActivityStatusValue == "Success"
| project TimeGenerated, Caller, ResourceId, ResourceProviderValue, SubscriptionId
| order by TimeGenerated desc
```

#### 11. Failed Azure Operations
```kql
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue in ("Failed", "Error")
| summarize FailureCount = count() by OperationNameValue, Caller, ResourceGroup
| order by FailureCount desc
```

#### 12. Unauthorized Access Attempts
```kql
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failure"
| where ActivitySubstatusValue contains "Unauthorized"
| project TimeGenerated, Caller, OperationNameValue, ResourceId, HTTPRequest = tostring(HTTPRequest)
| extend ClientIP = extract(@'"clientIpAddress":"([^"]+)"', 1, HTTPRequest)
| order by TimeGenerated desc
```

#### 13. Container Restarts (AKS)
```kql
KubePodInventory
| where TimeGenerated > ago(24h)
| where ClusterName == "aks-webapp-prod-eus2-001"
| extend Restarts = toint(PodRestartCount)
| where Restarts > 0
| summarize RestartCount = max(Restarts) by Namespace, Name, ControllerName
| where RestartCount > 5
| order by RestartCount desc
```

#### 14. Container OOMKilled Events
```kql
KubeEvents
| where TimeGenerated > ago(24h)
| where Reason == "OOMKilled"
| project TimeGenerated, Namespace, Name, Message, ClusterName
| order by TimeGenerated desc
```

#### 15. AKS Node Conditions (Problems)
```kql
KubeNodeInventory
| where TimeGenerated > ago(1h)
| where Status == "True"
| where Condition in ("MemoryPressure", "DiskPressure", "PIDPressure", "NetworkUnavailable")
| project TimeGenerated, Computer, Condition, Status, ClusterName
| order by TimeGenerated desc
```

#### 16. Storage Account Throttling
```kql
StorageBlobLogs
| where TimeGenerated > ago(1h)
| where StatusCode == 503 or StatusCode == 500
| summarize ThrottledRequests = count() by AccountName, OperationName, StatusCode, bin(TimeGenerated, 5m)
| render timechart
```

#### 17. SQL Database DTU Usage
```kql
AzureMetrics
| where TimeGenerated > ago(1h)
| where ResourceProvider == "MICROSOFT.SQL"
| where MetricName == "dtu_consumption_percent"
| summarize AvgDTU = avg(Average), MaxDTU = max(Maximum) by Resource, bin(TimeGenerated, 5m)
| where AvgDTU > 80
| render timechart
```

#### 18. SQL Database Connections
```kql
AzureMetrics
| where TimeGenerated > ago(1h)
| where ResourceProvider == "MICROSOFT.SQL"
| where MetricName == "connection_failed"
| summarize FailedConnections = sum(Total) by Resource, bin(TimeGenerated, 5m)
| where FailedConnections > 0
| render timechart
```

#### 19. Network Security Group Denials
```kql
AzureNetworkAnalytics_CL
| where TimeGenerated > ago(1h)
| where SubType_s == "FlowLog"
| where FlowStatus_s == "D"  // Denied
| summarize DeniedFlows = count() by NSGList_s, DestIP_s, DestPort_d, Protocol_s
| order by DeniedFlows desc
```

#### 20. Key Vault Access Audit
```kql
AzureDiagnostics
| where TimeGenerated > ago(24h)
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where OperationName in ("SecretGet", "SecretList", "SecretSet", "SecretDelete")
| summarize Operations = count() by CallerIPAddress, identity_claim_upn_s, OperationName
| order by Operations desc
```

#### 21. Resource Health Issues
```kql
AzureActivity
| where TimeGenerated > ago(24h)
| where CategoryValue == "ResourceHealth"
| where Properties contains "Unavailable" or Properties contains "Degraded"
| project TimeGenerated, ResourceId, Properties
| order by TimeGenerated desc
```

#### 22. Budget Alert Triggers
```kql
AzureActivity
| where TimeGenerated > ago(7d)
| where CategoryValue == "Administrative"
| where OperationNameValue contains "Budget"
| project TimeGenerated, Caller, OperationNameValue, Properties
| order by TimeGenerated desc
```

### Query Optimization Tips

**Performance Anti-Patterns:**
```kql
// BAD: Filtering after summarize
AzureActivity
| summarize count() by ResourceGroup
| where ResourceGroup == "rg-prod"

// GOOD: Filter first
AzureActivity
| where ResourceGroup == "rg-prod"
| summarize count()

// BAD: Using parse repeatedly
SecurityEvent
| parse EventData with * '<Data Name="TargetUserName">' User '</Data>' *
| parse EventData with * '<Data Name="IpAddress">' IP '</Data>' *

// GOOD: Use parse once with multiple captures
SecurityEvent
| parse EventData with * '<Data Name="TargetUserName">' User '</Data>' * '<Data Name="IpAddress">' IP '</Data>' *

// BAD: Large time ranges without bin()
Perf
| where TimeGenerated > ago(30d)
| summarize avg(CounterValue) by Computer

// GOOD: Use bin() for aggregation
Perf
| where TimeGenerated > ago(30d)
| summarize avg(CounterValue) by Computer, bin(TimeGenerated, 1h)
```

---

## Application Insights

### Instrumentation

**Automatic Instrumentation (Codeless):**
```bash
# Enable App Insights for App Service
az webapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --settings \
    "APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=xxxxx;IngestionEndpoint=https://eastus2-1.in.applicationinsights.azure.com/"

# For Functions
az functionapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name "func-orders-prod-001" \
  --settings \
    "APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=xxxxx"
```

**Manual Instrumentation (.NET):**
```csharp
using Microsoft.ApplicationInsights;
using Microsoft.ApplicationInsights.DataContracts;

public class OrderService
{
    private readonly TelemetryClient _telemetry;

    public OrderService(TelemetryClient telemetry)
    {
        _telemetry = telemetry;
    }

    public async Task<Order> ProcessOrder(OrderRequest request)
    {
        var stopwatch = System.Diagnostics.Stopwatch.StartNew();
        
        try
        {
            // Custom event
            _telemetry.TrackEvent("OrderProcessing", new Dictionary<string, string>
            {
                { "OrderId", request.OrderId },
                { "CustomerId", request.CustomerId }
            });

            // Custom metric
            _telemetry.TrackMetric("OrderValue", request.TotalAmount);

            // Business logic
            var order = await _orderRepository.CreateOrder(request);

            // Track dependency (external call)
            var dependency = new DependencyTelemetry
            {
                Name = "InventoryService.CheckStock",
                Type = "HTTP",
                Target = "https://inventory.contoso.com",
                Success = true,
                Duration = stopwatch.Elapsed
            };
            _telemetry.TrackDependency(dependency);

            return order;
        }
        catch (Exception ex)
        {
            // Track exception
            _telemetry.TrackException(ex, new Dictionary<string, string>
            {
                { "OrderId", request.OrderId }
            });
            throw;
        }
        finally
        {
            stopwatch.Stop();
            // Track request
            _telemetry.TrackRequest("ProcessOrder", DateTimeOffset.Now, stopwatch.Elapsed, "200", success: true);
        }
    }
}
```

### Live Metrics

View real-time telemetry:

```bash
# Enable Live Metrics in portal
# Azure Portal → Application Insights → Live Metrics
# Shows: Incoming requests/sec, outgoing requests, CPU, memory, exceptions
```

### Application Map

Visualize dependencies and performance:

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   Frontend   │──HTTP──►│   API        │──SQL───►│   Database   │
│   (React)    │         │   (ASP.NET)  │         │   (Azure SQL)│
│              │         │              │         │              │
│  100 req/min │         │  95 req/min  │         │  200 qry/min │
│  99% success │         │  98% success │         │  Avg 45ms    │
└──────────────┘         └──────────────┘         └──────────────┘
                                │
                                │ HTTP
                                ▼
                         ┌──────────────┐
                         │   Redis      │
                         │   Cache      │
                         │              │
                         │  500 cmd/min │
                         │  Avg 2ms     │
                         └──────────────┘
```

### Availability Tests

**Create Multi-Step Web Test:**
```bash
# Create availability test (URL ping)
az monitor app-insights web-test create \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-availability-test" \
  --location $LOCATION \
  --app-insights $(az monitor app-insights component show -g $RESOURCE_GROUP -n "appi-webapp-prod" --query id -o tsv) \
  --kind "ping" \
  --frequency 300 \
  --timeout 30 \
  --enabled true \
  --locations "us-ca-sjc-azr" "us-il-ch1-azr" "us-va-ash-azr" \
  --url "https://www.contoso.com"
```

---

## Alerts and Action Groups

### Action Groups

**Create Action Group:**
```bash
# Email notification
az monitor action-group create \
  --resource-group $RESOURCE_GROUP \
  --name "ag-ops-team" \
  --short-name "OpsTeam" \
  --email-receiver \
    name="OpsEmail" email-address="ops@contoso.com"

# SMS notification
az monitor action-group create \
  --resource-group $RESOURCE_GROUP \
  --name "ag-on-call" \
  --short-name "OnCall" \
  --sms-receiver \
    name="OnCallSMS" country-code="1" phone-number="5551234567"

# Webhook (PagerDuty, etc.)
az monitor action-group create \
  --resource-group $RESOURCE_GROUP \
  --name "ag-pagerduty" \
  --short-name "PagerDuty" \
  --webhook-receiver \
    name="PagerDutyWebhook" \
    service-uri="https://events.pagerduty.com/integration/xxx/enqueue"

# Azure Function
az monitor action-group create \
  --resource-group $RESOURCE_GROUP \
  --name "ag-automation" \
  --short-name "Automation" \
  --azure-function-receiver \
    name="AutoRemediate" \
    function-app-resource-id="/subscriptions/.../resourceGroups/.../providers/Microsoft.Web/sites/func-remediation" \
    function-name="HandleAlert" \
    http-trigger-url="https://func-remediation.azurewebsites.net/api/HandleAlert?code=xxx"
```

### Metric Alerts

```bash
# Get action group ID
ACTION_GROUP_ID=$(az monitor action-group show \
  --resource-group $RESOURCE_GROUP \
  --name "ag-ops-team" \
  --query id -o tsv)

# CPU alert (VM)
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-high-cpu" \
  --description "Alert when VM CPU > 90%" \
  --scopes $(az vm show -g $RESOURCE_GROUP -n "vm-webapp01-prod" --query id -o tsv) \
  --condition "avg Percentage CPU > 90" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action $ACTION_GROUP_ID \
  --severity 2

# Memory alert (VM)
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-low-memory" \
  --scopes $(az vm show -g $RESOURCE_GROUP -n "vm-webapp01-prod" --query id -o tsv) \
  --condition "avg Available Memory Bytes < 536870912" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action $ACTION_GROUP_ID

# SQL Database DTU alert
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name "sql-high-dtu" \
  --scopes $(az sql db show -g $RESOURCE_GROUP -s "sql-webapp-prod" -n "db-webapp" --query id -o tsv) \
  --condition "avg dtu_consumption_percent > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action $ACTION_GROUP_ID
```

### Log Alerts

```bash
# Failed login alert
az monitor scheduled-query create \
  --resource-group $RESOURCE_GROUP \
  --name "alert-failed-logins" \
  --scopes $(az monitor log-analytics workspace show -g $RESOURCE_GROUP -n "log-prod-eus2-001" --query id -o tsv) \
  --condition "count > 10" \
  --condition-query "SecurityEvent | where EventID == 4625 | where TimeGenerated > ago(5m) | summarize count() by Computer" \
  --description "Alert when failed logins exceed 10 in 5 minutes" \
  --evaluation-frequency 5m \
  --window-size 5m \
  --action-groups $ACTION_GROUP_ID \
  --severity 2

# Container restart alert
az monitor scheduled-query create \
  --resource-group $RESOURCE_GROUP \
  --name "alert-container-restarts" \
  --scopes $(az monitor log-analytics workspace show -g $RESOURCE_GROUP -n "log-prod-eus2-001" --query id -o tsv) \
  --condition "count > 5" \
  --condition-query "KubePodInventory | where TimeGenerated > ago(10m) | extend Restarts = toint(PodRestartCount) | where Restarts > 5 | summarize count()" \
  --evaluation-frequency 5m \
  --window-size 10m \
  --action-groups $ACTION_GROUP_ID
```

### Dynamic Thresholds

```bash
# Alert when metric deviates from normal pattern
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name "vm-abnormal-cpu" \
  --scopes $(az vm show -g $RESOURCE_GROUP -n "vm-webapp01-prod" --query id -o tsv) \
  --condition "avg Percentage CPU > dynamic High 3 of 4 violations" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action $ACTION_GROUP_ID
```

---

## Azure Resource Graph

Query resources at scale across subscriptions.

### Resource Graph Queries

**List all VMs:**
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| project name, location, resourceGroup, subscriptionId, properties.hardwareProfile.vmSize
| order by name asc
```

**Find unmanaged disks:**
```kql
Resources
| where type == "microsoft.compute/disks"
| where properties.diskState == "Unattached"
| project name, resourceGroup, location, subscriptionId, properties.diskSizeGB, properties.sku.name
| order by properties.diskSizeGB desc
```

**Non-compliant resources (Policy):**
```kql
PolicyResources
| where type == "microsoft.policyinsights/policystates"
| where properties.complianceState == "NonCompliant"
| summarize count() by tostring(properties.policyDefinitionName), tostring(properties.resourceGroup)
| order by count_ desc
```

**VMs without backup:**
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| where resourceGroup !startswith "MC_"  // Exclude AKS node pools
| project vmId = id, vmName = name, resourceGroup, subscriptionId
| join kind=leftouter (
    RecoveryServicesResources
    | where type == "microsoft.recoveryservices/vaults/backupfabrics/protectioncontainers/protecteditems"
    | project vmId = tolower(tostring(properties.sourceResourceId))
) on vmId
| where isempty(vmId1)
| project vmName, resourceGroup, subscriptionId
```

**Cost by resource type:**
```kql
Resources
| summarize count() by type
| order by count_ desc
```

---

## Azure Automation

### Runbooks

**Create Automation Account:**
```bash
az automation account create \
  --resource-group $RESOURCE_GROUP \
  --name "aa-ops-prod-eus2-001" \
  --location $LOCATION \
  --sku Basic
```

**Example PowerShell Runbook (Start/Stop VMs):**
```powershell
param(
    [Parameter(Mandatory=$true)]
    [string]$ResourceGroupName,
    
    [Parameter(Mandatory=$true)]
    [ValidateSet("Start", "Stop")]
    [string]$Action
)

# Authenticate using managed identity
Connect-AzAccount -Identity

# Get all VMs in resource group
$VMs = Get-AzVM -ResourceGroupName $ResourceGroupName

foreach ($VM in $VMs) {
    $VMName = $VM.Name
    $VMStatus = (Get-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -Status).Statuses[1].Code
    
    if ($Action -eq "Start" -and $VMStatus -eq "PowerState/deallocated") {
        Write-Output "Starting VM: $VMName"
        Start-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -NoWait
    }
    elseif ($Action -eq "Stop" -and $VMStatus -eq "PowerState/running") {
        Write-Output "Stopping VM: $VMName"
        Stop-AzVM -ResourceGroupName $ResourceGroupName -Name $VMName -Force -NoWait
    }
    else {
        Write-Output "VM $VMName already in desired state"
    }
}
```

### Update Management Center

```bash
# Enable Update Management
az vm update \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod" \
  --set "properties.osProfile.linuxConfiguration.patchSettings.patchMode=AutomaticByPlatform"

# Create maintenance configuration
az maintenance configuration create \
  --resource-group $RESOURCE_GROUP \
  --name "maintenance-weekends" \
  --location $LOCATION \
  --maintenance-scope "InGuestPatch" \
  --start-date-time "2025-01-01 02:00" \
  --duration "04:00" \
  --recur-every "Week Saturday" \
  --timezone "Eastern Standard Time"
```

---

## Azure Arc

Manage hybrid and multi-cloud resources.

### Arc-Enabled Servers

**Install Arc Agent (Linux):**
```bash
# Download installation script
wget https://aka.ms/azcmagent -O ~/Install-LinuxAzcmagent.sh

# Run installation script
bash ~/Install-LinuxAzcmagent.sh

# Connect server to Azure
azcmagent connect \
  --resource-group "rg-arc-servers-prod" \
  --tenant-id $TENANT_ID \
  --subscription-id $SUBSCRIPTION_ID \
  --location "eastus2" \
  --tags "Environment=Production,DataCenter=OnPremises"
```

**Install Arc Agent (Windows):**
```powershell
# Download installation script
Invoke-WebRequest -Uri https://aka.ms/AzureConnectedMachineAgent -OutFile AzureConnectedMachineAgent.msi

# Install agent
msiexec /i AzureConnectedMachineAgent.msi /quiet

# Connect server
& "$env:ProgramW6432\AzureConnectedMachineAgent\azcmagent.exe" connect `
  --resource-group "rg-arc-servers-prod" `
  --tenant-id $tenantId `
  --subscription-id $subscriptionId `
  --location "eastus2" `
  --tags "Environment=Production,DataCenter=OnPremises"
```

### Arc-Enabled Kubernetes

```bash
# Register providers
az provider register --namespace Microsoft.Kubernetes
az provider register --namespace Microsoft.KubernetesConfiguration
az provider register --namespace Microsoft.ExtendedLocation

# Install connectedk8s extension
az extension add --name connectedk8s

# Connect Kubernetes cluster to Azure
az connectedk8s connect \
  --resource-group "rg-arc-k8s-prod" \
  --name "k8s-onprem-prod-001" \
  --location "eastus2" \
  --tags "Environment=Production,Location=OnPremises"

# Verify connection
az connectedk8s list --resource-group "rg-arc-k8s-prod" --output table
kubectl get pods -n azure-arc
```

---

## Operational Best Practices

### Monitoring Maturity Model

| Level | Description | Capabilities |
|-------|-------------|--------------|
| **Level 1: Reactive** | Alerts on failures | Basic availability monitoring |
| **Level 2: Proactive** | Capacity planning | Performance metrics, trends |
| **Level 3: Predictive** | Anomaly detection | ML-based alerts, forecasting |
| **Level 4: Prescriptive** | Auto-remediation | Self-healing, automated responses |

### Dashboard Strategy

**Create Azure Dashboard:**
```bash
# Export dashboard (from Portal)
# Azure Portal → Dashboards → Download

# Import dashboard
az portal dashboard import \
  --resource-group $RESOURCE_GROUP \
  --name "dashboard-prod-overview" \
  --input-path "./dashboard.json"
```

### Alert Hygiene

**Best Practices:**
1. **Alert on symptoms, not causes**: Alert when users affected, not just metrics high
2. **Actionable alerts**: Every alert should have a remediation step
3. **Appropriate severity**: Critical = wakes someone up, Warning = check during business hours
4. **Alert fatigue prevention**: Tune thresholds, use dynamic baselines
5. **Runbook links**: Link alerts to remediation runbooks

---

**Next:** [Part 7 - Networking Deep Dive](07-networking-deep-dive.md)
