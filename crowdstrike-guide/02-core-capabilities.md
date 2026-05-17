# Part 2: Core Capabilities

---

## 2.1 Falcon Prevent (NGAV)

### Detection Layers

```
Inbound File/Process
    │
    ▼
┌────────────────────────┐
│ 1. Known Malware       │ ← Cloud-based hash lookup (IOC)
│    (ML + signatures)   │
└──────────┬─────────────┘
           │ (not known-bad)
           ▼
┌────────────────────────┐
│ 2. On-Sensor ML        │ ← Local ML model (no cloud needed)
│    (static analysis)   │    Analyzes file structure, entropy, imports
└──────────┬─────────────┘
           │ (ML allows)
           ▼
┌────────────────────────┐
│ 3. Behavioral IOA      │ ← Process execution monitoring
│    (runtime analysis)  │    Detects attack techniques, not just files
└──────────┬─────────────┘
           │ (behavior allowed)
           ▼
┌────────────────────────┐
│ 4. Cloud ML            │ ← Deep analysis in CrowdStrike cloud
│    (advanced analysis) │    Ensemble models, threat correlation
└──────────┬─────────────┘
           │
           ▼
       Allowed / Blocked
```

### Prevention Policies

| Category | Settings | Recommended (Production) |
|----------|----------|--------------------------|
| **Cloud ML** | Aggressive / Moderate / Cautious / Disabled | Moderate (balance FP/FN) |
| **On-Sensor ML** | Aggressive / Moderate / Cautious / Disabled | Moderate |
| **Behavioral (IOA)** | Enable/Disable per technique | All enabled |
| **Exploit Mitigation** | Stack pivot, ROP, heap spray | All enabled |
| **Script Protection** | PowerShell, VBScript, JS, WMI | Enabled (monitor first) |
| **Ransomware** | File system protection, backup shadow copies | Enabled |
| **USB Device** | Block/Allow/Monitor | Monitor → Block by policy |
| **Lateral Movement** | Credential theft, pass-the-hash | Enabled |

---

## 2.2 Falcon Insight (EDR)

### Event Telemetry Collected

| Category | Events Captured |
|----------|----------------|
| **Process** | Create, terminate, injection, hollowing, handle operations |
| **File** | Create, write, delete, rename, attribute change |
| **Registry** | Create key, set value, delete key (Windows) |
| **Network** | Connect, listen, DNS query, DNS response |
| **Authentication** | Login success/failure, credential access, Kerberos |
| **Module** | DLL/SO load, driver load, image modification |
| **Script** | PowerShell, WMI, AMSI events, command-line args |
| **User** | Account creation, privilege change, group membership |
| **Scheduled Task** | Task creation, modification, execution |

### CrowdStrike Query Language (CQL / Event Search)

```
# Basic event search — process creation
event_simpleName=ProcessRollup2
| CommandLine=*powershell* AND CommandLine=*-enc*

# Suspicious PowerShell encoded commands
event_simpleName=ProcessRollup2
| ParentBaseFileName=cmd.exe
| FileName=powershell.exe
| CommandLine=*-encodedcommand* OR CommandLine=*-enc* OR CommandLine=*-e *

# Network connections to suspicious ports
event_simpleName=NetworkConnectIP4
| RemotePort IN (4444, 5555, 8888, 1337)
| NOT RemoteAddressIP4=10.*

# DNS queries for DGA-like domains
event_simpleName=DnsRequest
| DomainName=/.{20,}\./ 
| NOT DomainName=*microsoft.com
| NOT DomainName=*windows.com

# Lateral movement detection — remote service creation
event_simpleName=ServiceStarted
| ServiceStartType=AUTO_START
| ServiceImagePath=*\\ADMIN$* OR ServiceImagePath=*\\C$*

# File writes to startup locations
event_simpleName=NewExecutableWritten
| FilePath=*\\Startup\\* OR FilePath=*\\Start Menu\\*

# Credential dumping indicators
event_simpleName=ProcessRollup2
| FileName IN (mimikatz.exe, procdump.exe, rundll32.exe)
| CommandLine=*sekurlsa* OR CommandLine=*lsass* OR CommandLine=*comsvcs*

# Ransomware indicators — mass file encryption
event_simpleName=RansomwareFileAccessPattern
| FileCount > 100

# Process injection
event_simpleName=CreateRemoteThreadApiCall
| TargetProcessId != CallingProcessId

# Living-off-the-land binaries (LOLBins)
event_simpleName=ProcessRollup2
| FileName IN (certutil.exe, mshta.exe, regsvr32.exe, rundll32.exe, wmic.exe)
| ParentBaseFileName != explorer.exe
```

### Falcon LogScale Queries (SPL-like)

```
# LogScale query syntax (formerly Humio)

# Search for specific detection
#repo=crowdstrike #type=detection
| DetectName = "*Credential*"
| groupBy(ComputerName, function=count())

# Process tree analysis
#repo=crowdstrike event_simpleName=ProcessRollup2
| ParentProcessId = "target_pid"
| table([timestamp, FileName, CommandLine, UserName])

# Network activity from a specific host
#repo=crowdstrike event_simpleName=NetworkConnectIP4
| ComputerName = "workstation-001"
| RemoteAddressIP4 != 10.0.0.0/8
| RemoteAddressIP4 != 172.16.0.0/12
| RemoteAddressIP4 != 192.168.0.0/16
| groupBy(RemoteAddressIP4, function=[count(), collect(RemotePort)])
| sort(field=_count, order=desc)

# Detection timeline
#repo=crowdstrike #type=detection
| timechart(DetectName, span=1h, function=count())

# Top attacked techniques (MITRE mapping)
#repo=crowdstrike #type=detection
| Tactic != ""
| groupBy([Tactic, Technique], function=count())
| sort(field=_count, order=desc, limit=20)

# User authentication anomalies
#repo=crowdstrike event_simpleName=UserLogon
| LogonType = "10"     // RDP
| groupBy([UserName, ComputerName], function=[count(), earliest(timestamp), latest(timestamp)])
| UserName != /svc-.*/  // Exclude service accounts
```

---

## 2.3 Falcon OverWatch (Managed Threat Hunting)

### How OverWatch Works

```
┌─────────────────────────────────────────────────────┐
│              CrowdStrike OverWatch                    │
│              (24/7/365 Human Hunters)                 │
│                                                       │
│  ┌───────────────┐  ┌────────────────┐  ┌─────────┐ │
│  │  Threat Intel │  │ Behavioral     │  │ Custom  │ │
│  │  Driven Hunts │  │ Pattern Hunts  │  │ Hunts   │ │
│  │               │  │                │  │ (per    │ │
│  │  Known TTPs   │  │  Anomaly       │  │ customer│ │
│  │  from latest  │  │  detection     │  │ request)│ │
│  │  campaigns    │  │  across all    │  │         │ │
│  │               │  │  customers     │  │         │ │
│  └───────┬───────┘  └────────┬───────┘  └────┬────┘ │
│          │                   │                │      │
│          └───────────┬───────┘                │      │
│                      │                        │      │
│              ┌───────▼──────────────────────── │ ──┐  │
│              │     Alert → Customer Console    │   │  │
│              │     with full context and       │   │  │
│              │     recommended response        │   │  │
│              └────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### OverWatch Tiers

| Tier | Service | What You Get |
|------|---------|-------------|
| **OverWatch** | 24/7 threat hunting | Hunting, alerting, monthly reports |
| **OverWatch Elite** | + Dedicated analyst | Named analyst, custom hunts, quarterly reviews |
| **Complete** | Managed EDR | Full management: triage, investigation, response |

---

## 2.4 Falcon Spotlight (Vulnerability Management)

### Agentless Vulnerability Assessment

```
┌──────────────┐    ┌──────────────────────────┐
│ Falcon Sensor │───►│ Software Inventory        │
│ (on endpoint) │    │ Collected automatically   │
└──────────────┘    │ via sensor telemetry      │
                     └──────────┬───────────────┘
                                │
                     ┌──────────▼───────────────┐
                     │ CrowdStrike Cloud         │
                     │ CVE correlation engine    │
                     │ NVD + CrowdStrike Intel   │
                     │ Exploit availability      │
                     └──────────┬───────────────┘
                                │
                     ┌──────────▼───────────────┐
                     │ ExPRT Rating              │
                     │ (Exploit Prediction)      │
                     │ AI-based exploitability   │
                     │ scoring + risk context    │
                     └──────────────────────────┘
```

### ExPRT vs CVSS

| Factor | CVSS | CrowdStrike ExPRT |
|--------|------|------------------|
| Base score | Static from NVD | Dynamic, updated daily |
| Exploit availability | Not considered | Weighted heavily |
| Threat actor usage | Not considered | Factored from Threat Intel |
| Asset context | Not considered | Host criticality, exposure |
| Time to exploit | Not considered | Trending exploitation data |
| Recommendation | Patch by CVSS severity | Patch by actual risk |

---

## 2.5 Falcon Identity Protection

### Capabilities

| Feature | Description |
|---------|-------------|
| **Identity Threat Detection** | Detect credential theft, lateral movement, privilege escalation |
| **Conditional Access** | Risk-based MFA challenges at authentication time |
| **AD Monitoring** | Real-time Active Directory security monitoring |
| **Password Security** | Detect weak, breached, or shared passwords |
| **Service Account Monitoring** | Track non-human identities and anomalous usage |
| **Entra ID Integration** | Extend coverage to cloud identity |
| **Honey Tokens** | Deception-based detection of credential abuse |

### Identity Attack Detection

```
Detection Scenario: Kerberoasting
─────────────────────────────────
1. Falcon Identity monitors Kerberos TGS requests
2. Detects anomalous volume of service ticket requests
3. Correlates with requesting user's normal behavior
4. Alerts: "Possible Kerberoasting from user jsmith on DC01"
5. Optional: Force MFA challenge on next authentication

Detection Scenario: Pass-the-Hash
─────────────────────────────────
1. Falcon sensor detects NTLM authentication with suspicious pattern
2. Identity Protection correlates with known-good authentication patterns
3. Detects: Authentication using hash, not interactive credentials
4. Alerts + blocks lateral movement in real-time

Detection Scenario: DCSync
──────────────────────────
1. Monitors Directory Replication Service (DRS) RPC calls
2. Detects non-DC machine requesting replication data
3. Alerts: "DCSync attack detected from workstation-005"
4. Can automatically isolate the host via Falcon RTR
```

---

## 2.6 Falcon Cloud Security

### CWPP (Cloud Workload Protection)

```yaml
# Kubernetes DaemonSet — Falcon Container Sensor
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: falcon-node-sensor
  namespace: falcon-system
spec:
  selector:
    matchLabels:
      app: falcon-node-sensor
  template:
    spec:
      nodeSelector:
        kubernetes.io/os: linux
      tolerations:
        - operator: Exists
          effect: NoSchedule
      containers:
        - name: falcon-node-sensor
          image: falcon-node-sensor:latest
          securityContext:
            privileged: true
          volumeMounts:
            - name: falconstore
              mountPath: /opt/CrowdStrike
          env:
            - name: FALCONCTL_OPT_CID
              valueFrom:
                secretKeyRef:
                  name: falcon-cid
                  key: cid
      volumes:
        - name: falconstore
          hostPath:
            path: /opt/CrowdStrike
```

### Container Detection Capabilities

| Capability | Description |
|-----------|-------------|
| **Container drift** | Detect runtime changes not in original image |
| **Crypto mining** | Detect mining processes in containers |
| **Container escape** | Detect privilege escalation to host |
| **Malicious images** | Scan images in registry and at runtime |
| **Network anomalies** | Unexpected container-to-container traffic |
| **Kubernetes API abuse** | Unauthorized kubectl, service account abuse |

### CSPM (Cloud Security Posture Management)

| Cloud | Coverage |
|-------|----------|
| **AWS** | EC2, S3, IAM, RDS, Lambda, EKS, VPC, CloudTrail, KMS, SQS, SNS |
| **Azure** | VMs, Storage, Entra ID, AKS, SQL, Key Vault, NSGs, Activity Log |
| **GCP** | Compute, GCS, IAM, GKE, Cloud SQL, VPC, Audit Logs |

---

## 2.7 Real-Time Response (RTR)

### RTR Commands

```bash
# Connect to host
# (done through Falcon Console → Host → Real Time Response)

# File system operations
ls C:\Users\
cd C:\Windows\Temp
get C:\Users\admin\Desktop\suspicious.exe      # Download file for analysis
put remediation_script.ps1                       # Upload file to host
rm C:\Users\admin\AppData\Local\Temp\malware.dll # Remove file
memdump                                           # Dump process memory

# Process operations
ps                                                # List processes
kill <pid>                                        # Kill process

# Network operations
netstat                                           # Show network connections
ipconfig                                          # Network configuration

# Registry operations (Windows)
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
reg delete HKLM\Software\Microsoft\Windows\CurrentVersion\Run /v MaliciousEntry

# Run scripts
runscript --CloudFile="Remediation_CryptoMiner"  # Run pre-approved script
runscript --Raw="Get-Process | Where-Object {$_.CPU -gt 90}" # Inline script

# Host containment
containment --on                                  # Network-isolate host
containment --off                                 # Release from containment
# Note: Contained hosts can only communicate with CrowdStrike cloud
```

### RTR Permission Levels

| Level | Capabilities | Use Case |
|-------|-------------|----------|
| **Read Only** | ls, ps, netstat, filehash, reg query | Tier 1 investigation |
| **Active Responder** | + get, put, rm, kill, runscript (pre-approved) | Tier 2 investigation |
| **Admin** | + runscript (any), mount, xmemdump, containment | Incident response |

---

*Next: [Part 3 — Operations and Enterprise Patterns](03-operations-and-enterprise.md)*
