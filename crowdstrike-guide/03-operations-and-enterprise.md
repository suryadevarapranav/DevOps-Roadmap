# Part 3: Operations and Enterprise Patterns

---

## 3.1 Sensor Management

### Sensor Update Policies

| Policy Type | Description | Recommended For |
|-------------|-------------|-----------------|
| **Platform Default** | CrowdStrike manages updates | Most endpoints |
| **Sensor Version Pinning** | Pin to specific sensor version | Critical servers |
| **N-1 / N-2** | One or two versions behind latest | Conservative environments |
| **Maintenance Windows** | Updates only during defined windows | Production servers |
| **Staged Rollout** | Canary → Early Adopters → General | Post-July-2024 best practice |

### Staged Deployment Strategy

```
Day 0-1: Canary Group (1% — lab/test machines)
    │
    │  Monitor 24h for stability
    ▼
Day 2-3: Early Adopters (5% — IT/Dev workstations)
    │
    │  Monitor 48h for issues
    ▼
Day 4-7: Broad Deployment Ring 1 (25% — non-critical)
    │
    │  Monitor for 72h
    ▼
Day 8-14: Broad Deployment Ring 2 (50% — general population)
    │
    │  Monitor for 1 week
    ▼
Day 15+: Full Deployment (remaining 19% — critical servers)
```

### Sensor Health Monitoring

```
# API — check sensor health across fleet
GET /devices/queries/devices/v1?filter=
  last_seen:<='2024-01-01T00:00:00Z'   # Stale sensors
  
GET /devices/queries/devices/v1?filter=
  reduced_functionality_mode:'yes'      # RFM sensors (not fully functional)

# Key health indicators
| Indicator | Healthy | Issue |
|-----------|---------|-------|
| RFM Mode | false | true = kernel driver not loaded |
| Last Seen | < 24h ago | > 7d = check connectivity |
| Sensor Version | N or N-1 | N-3+ = update needed |
| Config Applied | matches policy | mismatch = reassign |
| Agent ID | present | missing = reinstall |
```

---

## 3.2 Exclusion Policies

### Exclusion Types

| Type | Scope | Use Case |
|------|-------|----------|
| **ML Exclusion** | Specific file hash | False positive on legitimate app |
| **IOA Exclusion** | Specific behavior + context | Known-good admin tool triggering detection |
| **Sensor Visibility** | Path/process exclusion | High-I/O application (databases, build tools) |
| **Firewall Exclusion** | Network rule exception | Legitimate service communication |

### Common Exclusions for Enterprise Software

```
# Database Servers
Path: C:\Program Files\Microsoft SQL Server\**
Process: sqlservr.exe, oracle.exe, mongod.exe, postgres.exe

# Development Tools
Path: C:\Users\*\AppData\Local\JetBrains\**
Path: /home/*/\.vscode-server/**
Process: devenv.exe, idea64.exe, code.exe

# CI/CD Agents
Path: /opt/jenkins/**
Path: /home/azureagent/_work/**
Process: java.exe (with command line containing "jenkins")

# Backup Software
Process: veeam*.exe, beremote.exe, bpbkar.exe
Path: E:\Backup\**

# Monitoring Agents
Process: node_exporter, prometheus, grafana-server
Process: datadog-agent, dynatrace-oneagent
```

### Exclusion Best Practices

| Do | Don't |
|----|-------|
| Exclude specific paths + process combos | Exclude entire drives |
| Document reason for every exclusion | Create exclusions without evidence of FP |
| Review exclusions quarterly | Set exclusions and forget |
| Use ML exclusions for specific hashes | Wildcard exclude entire vendor directories |
| Test exclusions in staging first | Apply directly to production |

---

## 3.3 API Integration

### Authentication

```python
# OAuth2 Client Credentials flow
import requests

CLIENT_ID = "your-client-id"
CLIENT_SECRET = "your-client-secret"
BASE_URL = "https://api.crowdstrike.com"

# Get token
auth_response = requests.post(
    f"{BASE_URL}/oauth2/token",
    data={
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
    }
)
token = auth_response.json()["access_token"]
headers = {"Authorization": f"Bearer {token}"}
```

### Common API Operations

```python
# List detections
detections = requests.get(
    f"{BASE_URL}/detects/queries/detects/v1",
    headers=headers,
    params={
        "filter": "status:'new'+severity:>3",
        "limit": 100,
        "sort": "last_behavior|desc"
    }
)

# Get detection details
det_ids = detections.json()["resources"]
details = requests.post(
    f"{BASE_URL}/detects/entities/summaries/GET/v1",
    headers=headers,
    json={"ids": det_ids}
)

# Host search
hosts = requests.get(
    f"{BASE_URL}/devices/queries/devices-scroll/v1",
    headers=headers,
    params={
        "filter": "platform_name:'Windows'+os_version:'Windows 11'",
        "limit": 5000
    }
)

# Contain a host
requests.post(
    f"{BASE_URL}/devices/entities/devices-actions/v2",
    headers=headers,
    params={"action_name": "contain"},
    json={"ids": ["device-id-here"]}
)

# Lift containment
requests.post(
    f"{BASE_URL}/devices/entities/devices-actions/v2",
    headers=headers,
    params={"action_name": "lift_containment"},
    json={"ids": ["device-id-here"]}
)

# IOC Management — add custom IOC
requests.post(
    f"{BASE_URL}/iocs/entities/indicators/v1",
    headers=headers,
    json={
        "indicators": [{
            "type": "sha256",
            "value": "abc123...",
            "action": "prevent",
            "severity": "high",
            "description": "Known ransomware hash",
            "platforms": ["windows"],
            "expiration": "2025-12-31T00:00:00Z"
        }]
    }
)
```

### FalconPy SDK (Python)

```python
from falconpy import Hosts, Detects, RealTimeResponse

# Initialize
hosts = Hosts(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)
detects = Detects(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)
rtr = RealTimeResponse(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)

# Search hosts
response = hosts.query_devices_by_filter(
    filter="platform_name:'Linux'",
    limit=100
)

# Get host details
host_ids = response["body"]["resources"]
host_details = hosts.get_device_details(ids=host_ids)

# List recent detections
recent = detects.query_detects(
    filter="created_timestamp:>='2025-01-01'",
    sort="max_severity_displayname|desc",
    limit=50
)

# RTR session
session = rtr.init_session(
    body={"device_id": "target-device-id", "origin": "api"}
)
session_id = session["body"]["resources"][0]["session_id"]

# Execute RTR command
cmd = rtr.execute_command(
    body={
        "session_id": session_id,
        "base_command": "ps",
        "command_string": "ps"
    }
)
```

---

## 3.4 SIEM Integration

### Event Streaming (Falcon Data Replicator / Event Streams)

```python
# Streaming API — real-time event consumption
from falconpy import EventStreams

streams = EventStreams(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)

# Discover available streams
available = streams.list_available_streams_o_auth2(app_id="my-siem-app")
stream_url = available["body"]["resources"][0]["dataFeedURL"]
session_token = available["body"]["resources"][0]["sessionToken"]["token"]

# Consume events (HTTP streaming)
import requests
response = requests.get(
    stream_url,
    headers={
        "Authorization": f"Token {session_token}",
        "Accept": "application/json"
    },
    stream=True
)

for line in response.iter_lines():
    if line:
        event = json.loads(line)
        # Forward to SIEM (Splunk, Elastic, Sentinel, etc.)
        forward_to_siem(event)
```

### Splunk Integration

```
# Splunk searches for CrowdStrike data
# (using CrowdStrike Falcon Event Search app)

index=crowdstrike sourcetype="crowdstrike:events:sensor"
| where event_simpleName="ProcessRollup2"
| where CommandLine="*mimikatz*" OR CommandLine="*sekurlsa*"
| table _time, ComputerName, UserName, FileName, CommandLine

# Detection summary dashboard
index=crowdstrike sourcetype="crowdstrike:events:detect"
| stats count by DetectName, Severity, Tactic
| sort - count

# Host containment tracking
index=crowdstrike sourcetype="crowdstrike:events:incident"
| where fine_score > 70
| table _time, hostname, fine_score, status
```

---

## 3.5 Falcon Fusion (SOAR Workflows)

### Built-in Workflow Examples

```
Workflow: Auto-Contain Ransomware
─────────────────────────────────
Trigger: Detection with tactic="Ransomware" AND severity>=4
  │
  ├── Action 1: Contain host (network isolation)
  ├── Action 2: Create ServiceNow incident (P1)
  ├── Action 3: Send Slack alert to #security-incidents
  ├── Action 4: Notify OverWatch for priority hunting
  └── Action 5: Create Jira ticket for forensic investigation

Workflow: Phishing Response
───────────────────────────
Trigger: Detection with technique="Spearphishing Attachment"
  │
  ├── Action 1: Quarantine suspicious file
  ├── Action 2: Search all hosts for same file hash
  ├── Action 3: If found → contain affected hosts
  ├── Action 4: Submit file to Falcon Sandbox
  ├── Action 5: Email security team with analysis results
  └── Action 6: If malicious → create IOC block rule

Workflow: Vulnerability SLA Enforcement
───────────────────────────────────────
Trigger: Spotlight vulnerability with ExPRT > 80 AND age > 7 days
  │
  ├── Action 1: Create patch ticket in ServiceNow
  ├── Action 2: Assign to asset owner
  ├── Action 3: If age > 14 days → escalate to manager
  ├── Action 4: If age > 30 days → escalate to CISO
  └── Action 5: Track in compliance dashboard
```

---

## 3.6 Multi-Tenant Architecture

### Flight Control (Multi-CID Management)

```
┌──────────────────────────────────────┐
│         Flight Control Console        │
│       (Parent CID — Global View)      │
│                                        │
│  ┌──────────┐ ┌──────────┐ ┌───────┐ │
│  │ Child CID│ │ Child CID│ │ Child │ │
│  │ (BU-1)   │ │ (BU-2)   │ │ (BU-3)│ │
│  │ 5K hosts │ │ 10K hosts│ │ 2K    │ │
│  │          │ │          │ │ hosts │ │
│  └──────────┘ └──────────┘ └───────┘ │
└──────────────────────────────────────┘
```

| Feature | Single CID | Multi-CID (Flight Control) |
|---------|-----------|---------------------------|
| **Visibility** | Single tenant | Cross-tenant aggregated |
| **Policy** | One set of policies | Per-CID policies with inheritance |
| **Reporting** | Single scope | Roll-up reporting across CIDs |
| **RBAC** | Single RBAC model | Per-CID + global admin roles |
| **Use Case** | Single organization | MSSPs, large enterprises with BU separation |

---

## 3.7 Performance Tuning

### Sensor Resource Consumption

| Metric | Typical (Workstation) | Typical (Server) | Acceptable Max |
|--------|----------------------|-------------------|----------------|
| CPU | 1-2% average | 1-3% average | < 5% sustained |
| Memory | 80-120 MB | 100-200 MB | < 500 MB |
| Disk I/O | Minimal | Moderate (event volume) | N/A |
| Network | 5-10 MB/day | 20-50 MB/day | < 100 MB/day |

### Reducing Sensor Overhead

| Technique | Impact | When to Use |
|-----------|--------|-------------|
| Sensor visibility exclusions | Reduces file/process monitoring for high-I/O paths | Database servers, build agents |
| ML sensitivity to Cautious | Fewer on-sensor ML evaluations | High FP environments after investigation |
| Disable unused features | Reduces telemetry | If not using Spotlight, Identity, etc. |
| Network bandwidth throttling | Limits upload rate | Low-bandwidth sites |
| Content update rings | Controls update timing | Critical servers |

---

## 3.8 Migration from Legacy AV

### Migration Approach

```
Phase 1: Deploy (2 weeks)
├── Install Falcon sensor alongside existing AV
├── Set Falcon to DETECT ONLY (no prevention)
├── Monitor for false positives
└── Tune exclusions based on findings

Phase 2: Validate (2 weeks)
├── Enable Falcon prevention in parallel
├── Keep legacy AV in passive/report mode
├── Compare detection rates
├── Validate all critical apps function correctly
└── Build exclusion whitelist

Phase 3: Cutover (1 week per group)
├── Disable legacy AV real-time scanning
├── Enable full Falcon prevention
├── Monitor closely for 48h
├── Remove legacy AV agent
└── Verify Falcon sensor health

Phase 4: Optimize (ongoing)
├── Review and reduce exclusions
├── Tune ML sensitivity levels
├── Enable additional modules (Spotlight, Identity)
└── Configure Fusion workflows
```

### Pre-Migration Checklist

| Item | Required | Notes |
|------|----------|-------|
| Network connectivity to CrowdStrike cloud | Yes | `ts01-b.cloudsink.net:443` and related |
| Proxy configuration (if applicable) | Conditional | Sensor supports PAC, explicit proxy |
| Kernel compatibility (Linux) | Yes | Check supported kernel versions |
| Disk space | 500 MB minimum | For sensor + event cache |
| Admin/root access | Yes | For installation |
| Existing AV removal plan | Yes | Schedule uninstall after validation |
| Exclusion catalog from legacy AV | Recommended | Port relevant exclusions |
| Rollback plan | Required | Document uninstall procedure |

---

*This completes the CrowdStrike Knowledge Base.*

*Return to [Index](00-index.md)*
