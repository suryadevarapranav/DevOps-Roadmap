# Part 1: History and Fundamentals

---

## 1.1 History

### Origins

CrowdStrike was founded in **2011** by George Kurtz (former McAfee CTO), Dmitri Alperovitch (former VP of Threat Research at McAfee), and Gregg Marston. The company was born from the realization that traditional signature-based antivirus was fundamentally broken — it was reactive, resource-heavy, and unable to stop sophisticated adversaries.

### Key Insight

> "The problem isn't malware — it's the adversary. You need to detect behaviors, not just signatures."
> — George Kurtz, CrowdStrike Founder

### Timeline

| Year | Event |
|------|-------|
| **2011** | CrowdStrike founded. Initial focus: threat intelligence and incident response services. |
| **2012** | CrowdStrike Intelligence launches. Begins tracking nation-state threat groups (BEARS=Russia, PANDAS=China, KITTENS=Iran, CHOLLIMAS=North Korea, SPIDERS=eCrime). |
| **2013** | Falcon platform development begins. Cloud-native architecture chosen from day one — no on-prem appliances. |
| **2014** | Falcon Prevent (NGAV) and Falcon Insight (EDR) launched. First customer deployments. |
| **2015** | CrowdStrike publishes attribution of Chinese PLA hackers targeting US corporations. Major intelligence credibility milestone. |
| **2016** | Investigated DNC breach (attributed to FANCY BEAR / APT28). CrowdStrike becomes household name in cybersecurity. |
| **2017** | NotPetya and WannaCry attacks validate endpoint detection approach. Massive customer growth. |
| **2018** | $200M Series E funding at $3B valuation. Falcon platform hits 1M+ endpoints. |
| **2019** | **IPO on NASDAQ (CRWD)** at $34/share. Revenue $481M. Threat Graph processing 4 trillion events/week. |
| **2020** | SolarWinds attack (SUNBURST) — CrowdStrike plays key role in investigation. Launches Falcon X Recon (dark web monitoring). |
| **2021** | Revenue crosses $1.4B. Acquires Humio (log management) for $400M. Launches XDR. Zero Trust (Falcon Identity Protection). |
| **2022** | Revenue $2.2B. Falcon LogScale (renamed from Humio) GA. Asset Graph technology launched. CNAPP capabilities via Falcon Cloud Security. |
| **2023** | Revenue $3B+. Charlotte AI (generative AI for security) launched. Falcon for IT expands beyond security. Counter Adversary Operations unified offering. |
| **2024** | July 19 — **CrowdStrike global outage**: faulty Falcon sensor update (Channel File 291) crashes 8.5M Windows machines worldwide. Largest IT outage in history. Response: Content Validator improvements, staged rollout, customer choice for update cadence. Revenue continues growing to $3.9B. |
| **2025** | Next-Gen SIEM (Falcon LogScale + Charlotte AI). Platform consolidation: XDR + SIEM + SOAR + Identity + Cloud in single console. Recovery from July 2024 incident largely complete. |

### The July 2024 Incident — Lessons Learned

| Aspect | What Happened | Changes Made |
|--------|--------------|-------------|
| **Root Cause** | Rapid Response Content update (Channel File 291) contained a logic error triggering null pointer in CSAgent.sys | Added content validation testing, staged deployments |
| **Impact** | 8.5M Windows devices BSOD, airlines grounded, hospitals disrupted, banks offline | Customer-configurable update rings |
| **Recovery** | Required manual boot into Safe Mode to delete channel file | Improved rollback mechanisms |
| **Timeline** | Update pushed 04:09 UTC, reverted 05:27 UTC (78 minutes) | Canary deployments for content updates |
| **Architecture** | Kernel-mode driver received untested content file | Moving more logic to user-mode, enhanced content signing |

---

## 1.2 Architecture

### Cloud-Native Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    CrowdStrike Falcon Cloud                      │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ Threat Graph │  │  Charlotte   │  │   Falcon LogScale      │ │
│  │              │  │  AI Engine   │  │   (log analytics)      │ │
│  │ 4T+ events/  │  │              │  │                        │ │
│  │ week graph   │  │  GenAI +     │  │  Real-time search      │ │
│  │ database     │  │  ML models   │  │  across all telemetry  │ │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬───────────┘ │
│         │                  │                       │             │
│  ┌──────┴──────────────────┴───────────────────────┴──────────┐ │
│  │              Falcon Platform (API + Console)                │ │
│  │  Prevent | Insight | OverWatch | Spotlight | Discover       │ │
│  │  Identity | Cloud Security | LogScale | Fusion | Recon      │ │
│  └──────────────────────────┬─────────────────────────────────┘ │
└─────────────────────────────┼───────────────────────────────────┘
                              │  TLS 1.3 (outbound only)
                              │  Compressed event stream
                              │
    ┌─────────────────────────┼─────────────────────────────┐
    │                         │                              │
┌───▼──────────┐  ┌──────────▼──────┐  ┌───────────────────▼┐
│  Falcon      │  │  Falcon         │  │  Falcon            │
│  Sensor      │  │  Sensor         │  │  Sensor            │
│  (Windows)   │  │  (Linux)        │  │  (macOS)           │
│              │  │                  │  │                    │
│  Kernel +    │  │  eBPF-based     │  │  System            │
│  User-mode   │  │  monitoring     │  │  Extensions        │
│  components  │  │                  │  │                    │
└──────────────┘  └─────────────────┘  └────────────────────┘
```

### Falcon Sensor Architecture

| Component | Platform | Technology |
|-----------|----------|-----------|
| **Kernel Driver** | Windows | `csagent.sys` — file system filter, network filter, process callbacks |
| **User-Mode Service** | Windows | `CSFalconService.exe` — event processing, cloud communication |
| **eBPF Programs** | Linux | Kernel tracepoints + kprobes for system call monitoring |
| **System Extension** | macOS | Endpoint Security framework (post-Catalina) |
| **Container Runtime** | Linux | Monitors container events via host-level sensor |

### Key Architecture Principles

| Principle | Implementation |
|-----------|---------------|
| **Cloud-native** | No on-prem servers. All analysis in CrowdStrike cloud. |
| **Lightweight sensor** | ~50MB install, 1-2% CPU, ~100MB RAM typical |
| **Outbound-only** | Sensor initiates all connections. No inbound ports needed. |
| **Streaming events** | Real-time event stream to Threat Graph, not periodic uploads |
| **Kernel visibility** | Deep OS-level telemetry: processes, files, network, registry |
| **ML at edge** | Local ML models for immediate prevention without cloud round-trip |
| **Cloud ML** | Deep analysis models run in cloud for advanced detection |

### Threat Graph

The Threat Graph is CrowdStrike's proprietary graph database that correlates events across all customer endpoints globally:

| Metric | Scale |
|--------|-------|
| Events processed | 4+ trillion per week |
| Endpoints monitored | 20M+ |
| Decision latency | < 1 second (cloud), < 25ms (local ML) |
| Threat indicators | 300B+ IOCs indexed |
| Data retention | 400+ PB of security telemetry |

---

## 1.3 CrowdStrike vs Competitors

| Feature | CrowdStrike Falcon | SentinelOne Singularity | Microsoft Defender for Endpoint | VMware Carbon Black | Palo Alto Cortex XDR |
|---------|-------------------|----------------------|-------------------------------|--------------------|--------------------|
| **Architecture** | Cloud-native, single agent | Cloud-native, single agent | Cloud + on-prem hybrid | Cloud + on-prem | Cloud-native |
| **Kernel Visibility** | Deep (driver/eBPF) | Deep (driver/eBPF) | Deep (built into OS) | Moderate | Moderate |
| **AI/ML** | Cloud + edge ML | On-agent ML emphasis | Cloud ML | Behavioral analysis | Cloud ML |
| **Managed Hunting** | OverWatch (elite) | Vigilance | Experts | Managed Detection | Unit 42 MDR |
| **Cloud Security** | Falcon Cloud Security | Cloud Workload Security | Defender for Cloud | Carbon Black Cloud | Prisma Cloud |
| **Identity** | Identity Protection (AD, Entra) | Identity | Defender for Identity | N/A | ITDR |
| **SIEM** | LogScale (built-in) | DataLake | Sentinel | N/A | XSIAM |
| **Threat Intel** | CrowdStrike Intel (top tier) | Basic | Microsoft TI | Basic | Unit 42 TI |
| **MITRE ATT&CK** | Consistently #1-2 | Consistently #1-2 | Strong | Good | Good |
| **Pricing** | Premium ($$$) | Mid-High ($$) | Included with E5 ($) | Mid ($$) | Mid-High ($$) |
| **Best For** | Enterprises wanting best detection + threat intel | Autonomous response emphasis | Microsoft-heavy environments | VMware shops | Palo Alto ecosystem |

### MITRE ATT&CK Performance (Enterprise Evaluations)

| Metric | CrowdStrike | SentinelOne | Microsoft |
|--------|-------------|-------------|-----------|
| Analytic detections | 98%+ | 97%+ | 93%+ |
| Visibility | 99%+ | 98%+ | 95%+ |
| Configuration changes needed | Minimal | Minimal | Moderate |
| Delayed detections | Very few | Very few | Some |

---

## 1.4 Detection Philosophy

### IOA vs IOC

| Approach | IOC (Indicators of Compromise) | IOA (Indicators of Attack) |
|----------|-------------------------------|---------------------------|
| **What** | Known-bad artifacts: hashes, IPs, domains | Behavioral patterns: process chains, techniques |
| **When** | After compromise (reactive) | During attack (proactive) |
| **Evasion** | Easy — change hash, rotate IP | Hard — attack sequence is fundamental |
| **Example** | `SHA256: abc123...` matches known malware | `cmd.exe spawned by Word.exe executing encoded PowerShell` |
| **Coverage** | Known threats only | Known + novel threats |
| **CrowdStrike focus** | Supplementary (Falcon X) | Primary detection method |

### Kill Chain Coverage

```
MITRE ATT&CK Kill Chain        CrowdStrike Detection Layer
─────────────────────────       ───────────────────────────
1. Reconnaissance          →    Falcon Recon (dark web monitoring)
2. Resource Development    →    Threat Intelligence (adversary tracking)
3. Initial Access          →    Falcon Prevent (ML + IOA at edge)
4. Execution               →    Falcon Prevent + Insight (behavioral)
5. Persistence             →    Falcon Insight (registry, services, tasks)
6. Privilege Escalation    →    Falcon Insight + Identity Protection
7. Defense Evasion         →    Falcon Insight (process hollowing, injection)
8. Credential Access       →    Falcon Identity Protection
9. Discovery               →    Falcon Insight (enumeration patterns)
10. Lateral Movement       →    Falcon Identity + Network monitoring
11. Collection             →    Falcon Insight (file access patterns)
12. C2 Communication       →    Falcon Insight (DNS, HTTP anomalies)
13. Exfiltration           →    Falcon Insight (data staging, transfer)
14. Impact                 →    Falcon Prevent (ransomware protection)
```

---

## 1.5 Deployment Models

### Falcon Sensor Deployment

| Method | Platform | Best For |
|--------|----------|----------|
| **MSI installer** | Windows | SCCM/Intune/GPO mass deployment |
| **EXE installer** | Windows | Manual installation, testing |
| **RPM/DEB package** | Linux | Ansible/Puppet/Chef automation |
| **Kernel module + eBPF** | Linux (modern) | Containers, K8s nodes |
| **PKG installer** | macOS | Jamf/Munki MDM deployment |
| **Container sensor** | Kubernetes | DaemonSet on each node |
| **Serverless** | AWS Lambda | Lambda layer integration |

### Sensor Installation

```bash
# Windows (PowerShell — silent install)
$CID = "ABCDEF123456-78"
$Token = "your-installation-token"
Start-Process -FilePath "WindowsSensor.MaverickGyr.exe" `
  -ArgumentList "/install /quiet /norestart CID=$CID ProvisionToken=$Token" `
  -Wait

# Linux (RPM)
sudo rpm -ivh falcon-sensor-7.x.x.rpm
sudo /opt/CrowdStrike/falconctl -s --cid=ABCDEF123456-78
sudo /opt/CrowdStrike/falconctl -s --provisioning-token=your-token
sudo systemctl start falcon-sensor
sudo systemctl enable falcon-sensor

# Linux (DEB)
sudo dpkg -i falcon-sensor_7.x.x_amd64.deb
sudo /opt/CrowdStrike/falconctl -s --cid=ABCDEF123456-78
sudo systemctl start falcon-sensor

# Verify sensor is running and connected
sudo /opt/CrowdStrike/falconctl -g --rfm-state     # Should show "false"
sudo /opt/CrowdStrike/falconctl -g --version
sudo /opt/CrowdStrike/falconctl -g --aid            # Agent ID

# Kubernetes DaemonSet
helm repo add crowdstrike https://crowdstrike.github.io/falcon-helm
helm install falcon-sensor crowdstrike/falcon-sensor \
  --namespace falcon-system --create-namespace \
  --set falcon.cid="ABCDEF123456-78" \
  --set node.backend=bpf \
  --set node.image.repository=falcon-node-sensor \
  --set node.image.tag=7.x.x
```

---

*Next: [Part 2 — Core Capabilities](02-core-capabilities.md)*
