# Part 3: Deployment Topologies

---

## 3.1 Standalone Deployment (Single Instance)

A single Splunk Enterprise instance performing all roles: ingestion, indexing, searching, and serving the web UI.

```
┌─────────────────────────────┐
│       Single Instance       │
│  ┌───────┐ ┌─────────────┐ │
│  │Indexer │ │ Search Head │ │
│  └───────┘ └─────────────┘ │
│  ┌──────────────────┐      │
│  │ Web UI (port 8000)│      │
│  └──────────────────┘      │
└──────────────┬──────────────┘
               │ :9997
       ┌───────┴───────┐
       │  Forwarders   │
       └───────────────┘
```

**When appropriate:**
- Development and testing environments
- Small teams with <20 GB/day ingestion
- POC / evaluation deployments
- Personal lab environments

**Limitations:**
- Single point of failure — no HA
- Search and indexing compete for the same CPU/memory/disk I/O
- Cannot scale search and indexing independently
- Maximum practical ingestion: ~50 GB/day (depending on hardware)

---

## 3.2 Basic Distributed Deployment

Separates search heads from indexers, allowing independent scaling.

```
                ┌──────────────┐
                │  Search Head │
                │  (port 8000) │
                └──────┬───────┘
                       │ distributed search (:8089)
          ┌────────────┼────────────┐
          │            │            │
    ┌─────┴─────┐ ┌───┴─────┐ ┌───┴─────┐
    │ Indexer 1  │ │ Indexer 2│ │ Indexer 3│
    │ :9997      │ │ :9997   │ │ :9997   │
    └─────┬─────┘ └────┬────┘ └────┬────┘
          │             │           │
          └─────────────┼───────────┘
                        │
                ┌───────┴───────┐
                │  Forwarders   │
                │  (auto LB)   │
                └───────────────┘
```

**Configuration — Search Head (distsearch.conf):**

```ini
[distributedSearch]
servers = https://idx1.example.com:8089,https://idx2.example.com:8089,https://idx3.example.com:8089
```

**Configuration — Forwarders (outputs.conf):**

```ini
[tcpout]
defaultGroup = indexers

[tcpout:indexers]
server = idx1.example.com:9997,idx2.example.com:9997,idx3.example.com:9997
autoLBFrequency = 30
forceTimebasedAutoLB = true
```

**When appropriate:**
- 20–200 GB/day ingestion
- Need to separate search from indexing workloads
- Small to medium enterprise deployments
- No strict HA requirements

---

## 3.3 Full Distributed Deployment (All Components)

```
                          ┌──────────────┐
                          │ Load Balancer│
                          │ (L7/L4)     │
                          └──────┬───────┘
                                 │ :443
              ┌──────────────────┼──────────────────┐
              │                  │                  │
        ┌─────┴─────┐    ┌──────┴─────┐    ┌──────┴─────┐
        │ SH 1      │    │ SH 2       │    │ SH 3       │
        │ (Captain)  │    │ (Member)   │    │ (Member)   │
        └─────┬─────┘    └──────┬─────┘    └──────┬─────┘
              └──────────────────┼──────────────────┘
                                 │ :8089 (dist search)
        ┌────────────────────────┼────────────────────────┐
        │            │           │           │            │
  ┌─────┴───┐ ┌─────┴───┐ ┌────┴────┐ ┌────┴────┐ ┌────┴────┐
  │ IDX 1   │ │ IDX 2   │ │ IDX 3   │ │ IDX 4   │ │ IDX 5   │
  │ (peer)  │ │ (peer)  │ │ (peer)  │ │ (peer)  │ │ (peer)  │
  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘
        │                                                 │
        └──────────────────┬──────────────────────────────┘
                           │ :9997
        ┌──────────────────┼──────────────────┐
        │                  │                  │
  ┌─────┴──────┐   ┌──────┴──────┐   ┌──────┴──────┐
  │ UFs/HFs    │   │ HEC (LB)   │   │ Syslog (HF) │
  │ (servers)  │   │ (apps/APIs)│   │ (network)   │
  └────────────┘   └─────────────┘   └─────────────┘

  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
  │ Cluster      │ │ License      │ │ Deployment   │
  │ Manager      │ │ Manager      │ │ Server       │
  └──────────────┘ └──────────────┘ └──────────────┘
  ┌──────────────┐ ┌──────────────┐
  │ Deployer     │ │ Monitoring   │
  │ (for SHC)    │ │ Console      │
  └──────────────┘ └──────────────┘
```

### Role Co-location Rules

| Component | Can Co-locate With | Should NOT Co-locate With |
|-----------|-------------------|--------------------------|
| Cluster Manager | License Manager, Monitoring Console, Deployer | Indexers, Search Heads |
| License Manager | Cluster Manager, Monitoring Console, Deployer | Indexers, Search Heads |
| Deployment Server | Cluster Manager, License Manager | Heavy load environments |
| Deployer | Cluster Manager, License Manager | Search Head Cluster members |
| Monitoring Console | Any management role | Heavy load environments |

**Common co-location pattern for management tier:**

```
Management Server 1: Cluster Manager + License Manager + Monitoring Console
Management Server 2: Deployment Server + Deployer
```

---

## 3.4 Indexer Clustering — Deep Dive

### Single-Site Indexer Cluster

```ini
# Cluster Manager — server.conf
[clustering]
mode = manager
replication_factor = 3
search_factor = 2
pass4SymmKey = <your_secret_key>
cluster_label = production_cluster

# Peer Nodes (Indexers) — server.conf
[clustering]
mode = peer
manager_uri = https://cm.example.com:8089
pass4SymmKey = <your_secret_key>
replication_port = 9887

# Search Heads — server.conf
[clustering]
mode = searchhead
manager_uri = https://cm.example.com:8089
pass4SymmKey = <your_secret_key>
```

### Multi-Site Indexer Cluster

```ini
# Cluster Manager — server.conf
[clustering]
mode = manager
multisite = true
available_sites = site1,site2
site_replication_factor = origin:2,site1:1,site2:1,total:3
site_search_factor = origin:1,site1:1,site2:1,total:2
pass4SymmKey = <your_secret_key>
cluster_label = multisite_production

[general]
site = site1

# Peer Node (Site 1) — server.conf
[clustering]
mode = peer
manager_uri = https://cm.example.com:8089
pass4SymmKey = <your_secret_key>
replication_port = 9887

[general]
site = site1

# Peer Node (Site 2) — server.conf
[clustering]
mode = peer
manager_uri = https://cm.example.com:8089
pass4SymmKey = <your_secret_key>
replication_port = 9887

[general]
site = site2

# Search Head — server.conf
[clustering]
mode = searchhead
manager_uri = https://cm.example.com:8089
pass4SymmKey = <your_secret_key>
multisite = true

[general]
site = site1
```

### Bucket Fixup Process

When a peer goes down or comes back, the Cluster Manager initiates **bucket fixup** to restore RF and SF:

| Fixup Type | Trigger | Action |
|-----------|---------|--------|
| **Replicate rawdata** | RF not met (peer lost) | Copy rawdata to another peer |
| **Generate tsidx** | SF not met | Build tsidx on a peer that has rawdata but no tsidx |
| **Re-assign primaries** | Primary peer lost | Assign a new primary for affected buckets |
| **Remove excess** | Peer returns, copies exceed RF/SF | Remove redundant copies |

**Monitor bucket fixup:**

```spl
index=_internal source=*splunkd.log component=CMBucketFixup
| stats count by fixup_type status
```

```bash
# CLI command to check cluster status
splunk show cluster-status --verbose
```

---

## 3.5 Search Head Clustering — Deep Dive

### SHC Architecture

```
                    ┌──────────────┐
                    │  Deployer    │ (pushes apps)
                    └──────┬───────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
    ┌─────┴─────┐  ┌──────┴─────┐  ┌──────┴─────┐
    │ SH 1      │  │ SH 2       │  │ SH 3       │
    │ (Captain)  │──│ (Member)   │──│ (Member)   │
    │            │  │            │  │            │
    └───────────┘  └────────────┘  └────────────┘
          │◄─── Raft consensus, artifact replication ───►│
```

### SHC Configuration

```ini
# On each SHC member — server.conf
[shclustering]
pass4SymmKey = <shc_secret_key>
shcluster_label = shc_production
replication_factor = 3
conf_deploy_fetch_url = https://deployer.example.com:8089
mgmt_uri = https://sh1.example.com:8089
replication_port = 8181

[clustering]
mode = searchhead
manager_uri = https://cm.example.com:8089
pass4SymmKey = <cluster_secret_key>
```

**Bootstrap the captain (run once, on one member):**

```bash
splunk bootstrap shcluster-captain -servers_list "https://sh1:8089,https://sh2:8089,https://sh3:8089"
```

### SHC Minimum Requirements

| Setting | Minimum | Recommended |
|---------|---------|-------------|
| Members | 3 | 3–5 (odd number preferred) |
| Replication Factor | 1 | Match member count |
| Deployer | 1 (dedicated) | 1 (dedicated) |

### Captain Election

- Uses **Raft consensus algorithm**.
- A captain must receive votes from a **majority** (quorum) of members.
- If the captain is lost, a new election is triggered after `election_timeout_ms` (default: 60000 ms).
- During election, the cluster continues to serve searches but cannot replicate artifacts.
- **Split-brain prevention**: requires majority quorum; 2 of 3, 3 of 5, etc.

---

## 3.6 Sizing and Capacity Planning

### Indexer Sizing — Rules of Thumb

| Daily Ingestion | Indexers (Standalone) | Indexers (RF=3, SF=2) |
|----------------|----------------------|----------------------|
| 50 GB/day | 1 | 3 (minimum for clustering) |
| 100 GB/day | 2 | 4 |
| 250 GB/day | 3–4 | 6–8 |
| 500 GB/day | 6–8 | 10–14 |
| 1 TB/day | 10–14 | 18–24 |
| 5 TB/day | 50–60 | 80–100 |
| 10 TB/day | 100+ | 150+ |

### Reference Hardware Specifications

**Indexer (per node):**

| Resource | Minimum | Recommended | High Performance |
|----------|---------|-------------|-----------------|
| CPU | 12 cores | 16–24 cores | 32+ cores |
| RAM | 12 GB | 32 GB | 64 GB |
| Hot/Warm Storage | SSD/NVMe, 800 IOPS | NVMe, 2000+ IOPS | NVMe RAID, 5000+ IOPS |
| Cold Storage | HDD/SAS acceptable | SSD preferred | SmartStore (S3) |
| Network | 1 Gbps | 10 Gbps | 10 Gbps+ |
| OS | 64-bit Linux | RHEL/CentOS 8+, Ubuntu 20+ | Same |

**Search Head (per node):**

| Resource | Minimum | Recommended | High Performance |
|----------|---------|-------------|-----------------|
| CPU | 16 cores | 24–32 cores | 48+ cores |
| RAM | 16 GB | 32–64 GB | 128 GB |
| Storage | SSD, 200 GB | NVMe, 500 GB | NVMe, 1 TB |
| Network | 1 Gbps | 10 Gbps | 10 Gbps |

**Universal Forwarder:**

| Resource | Requirement |
|----------|-------------|
| CPU | Minimal (1–2 cores) |
| RAM | 256 MB–1 GB |
| Disk | 50 MB (binary) + space for queue persistence |
| Network | Proportional to data volume |

### Storage Calculations

**Formula:**

```
Daily Storage = (Daily_Ingestion_GB × Compression_Ratio × Replication_Factor) + tsidx_overhead
```

- **Compression Ratio**: ~0.5 (Splunk compresses to ~50% of raw size, but tsidx adds back)
- **Net storage ratio**: ~1.5× raw data size (compression saves, but tsidx adds overhead)
- **Replication Factor multiplier**: RF copies of rawdata, SF copies of tsidx

**Example calculation — 500 GB/day, RF=3, SF=2, 90-day retention:**

```
Per-day storage per copy = 500 GB × 1.5 = 750 GB
Rawdata copies = 3 (RF) × 500 GB × 0.5 (compression) = 750 GB/day
tsidx copies = 2 (SF) × 500 GB × 0.35 = 350 GB/day
Bloom + metadata ≈ 5% overhead = ~55 GB/day

Total per day ≈ 750 + 350 + 55 = 1,155 GB/day
90-day retention = 1,155 × 90 = ~104 TB total cluster storage
Per indexer (12 indexers) = 104 / 12 = ~8.7 TB per indexer
```

### Search Head Sizing — Rules of Thumb

| Concurrent Users | Concurrent Searches | Search Heads |
|-----------------|--------------------|--------------| 
| 1–10 | 5–20 | 1 |
| 10–50 | 20–100 | 3 (SHC minimum) |
| 50–200 | 100–500 | 5–7 |
| 200–500 | 500–1500 | 9–15 |
| 500+ | 1500+ | 15+ (consider multiple SHCs) |

### Network Bandwidth Requirements

| Data Path | Bandwidth Calculation |
|-----------|----------------------|
| Forwarder → Indexer | Sustained: (daily_GB / 86400) × 8 Mbps + 30% overhead |
| Indexer → Indexer (replication) | RF × ingestion_rate (peer-to-peer replication) |
| Search Head → Indexer (search) | Variable; 1–10 Gbps for large result sets |
| SHC member ↔ SHC member (replication) | Low-moderate; knowledge bundle and artifact replication |

**Example: 1 TB/day ingestion**

```
Forwarder → Indexer:
  1,000 GB / 86,400 sec = 11.6 MB/s = 92.6 Mbps sustained
  With 30% overhead = ~120 Mbps

Indexer → Indexer (RF=3, so 2 additional copies):
  2 × 92.6 Mbps = ~185 Mbps sustained replication traffic
  → 10 Gbps links recommended between indexers
```

---

## 3.7 Multi-Site / Disaster Recovery Topologies

### Active-Active (Both Sites Serve Users)

```
        Site 1 (Primary)                    Site 2 (DR)
┌──────────────────────────┐    ┌──────────────────────────┐
│ ┌──────┐ ┌──────┐       │    │ ┌──────┐ ┌──────┐       │
│ │ SH 1 │ │ SH 2 │       │    │ │ SH 3 │ │ SH 4 │       │
│ └──┬───┘ └──┬───┘       │    │ └──┬───┘ └──┬───┘       │
│    └────┬───┘            │    │    └────┬───┘            │
│ ┌──────┐┌──────┐┌──────┐│    │ ┌──────┐┌──────┐┌──────┐│
│ │IDX 1 ││IDX 2 ││IDX 3 ││    │ │IDX 4 ││IDX 5 ││IDX 6 ││
│ └──────┘└──────┘└──────┘│    │ └──────┘└──────┘└──────┘│
│                          │    │                          │
│ ┌──────────────┐         │    │ ┌──────────────┐         │
│ │Cluster Mgr   │         │    │ │CM Standby    │         │
│ └──────────────┘         │    │ └──────────────┘         │
└──────────────────────────┘    └──────────────────────────┘
           │                               │
           └───────── WAN Link ────────────┘
               (replication traffic)
```

**Multisite configuration for active-active:**

```ini
site_replication_factor = origin:2,site1:1,site2:1,total:3
site_search_factor = origin:1,site1:1,site2:1,total:2
```

This means:
- 2 copies at the origin site, 1 copy at the remote site (total 3).
- At least 1 searchable copy at each site.
- If Site 1 fails, Site 2 has at least 1 copy of all data and can serve searches.

### Active-Passive (DR Standby)

```
site_replication_factor = origin:2,site2:1,total:3
site_search_factor = origin:2,site2:0,total:2
```

- Site 2 has rawdata copies but no tsidx (not searchable until promoted).
- Lower cost (less compute at Site 2) but slower failover (tsidx must be built).

---

## 3.8 DMZ and Network Segmentation Patterns

### Forwarder Placement for Segmented Networks

```
┌─────────────────────────────────────────────────────┐
│                    DMZ                               │
│  ┌─────┐ ┌─────┐ ┌─────┐                           │
│  │Web1 │ │Web2 │ │Web3 │  (UFs on each server)     │
│  │ UF  │ │ UF  │ │ UF  │                           │
│  └──┬──┘ └──┬──┘ └──┬──┘                           │
│     └───────┼───────┘                               │
│             │ :9997 (outbound only)                  │
└─────────────┼───────────────────────────────────────┘
              │ Firewall (allow 9997 outbound)
┌─────────────┼───────────────────────────────────────┐
│             │           Internal Network             │
│     ┌───────┴───────┐                               │
│     │ Heavy Forwarder│ (optional: intermediate)      │
│     │ or direct to   │                               │
│     │ Indexers        │                               │
│     └───────┬───────┘                               │
│             │                                        │
│     ┌───────┴───────┐                               │
│     │   Indexers     │                               │
│     └───────────────┘                               │
└─────────────────────────────────────────────────────┘
```

**Key firewall rules:**

| Source | Destination | Port | Protocol | Purpose |
|--------|-------------|------|----------|---------|
| UF (DMZ) | Indexers / HF (Internal) | 9997 | TCP | Data forwarding |
| UF (DMZ) | Deployment Server | 8089 | TCP | Config management (phone home) |
| Indexers | UF (DMZ) | — | — | No inbound connections needed |

**Best practice**: Forwarders always initiate outbound connections. Indexers and deployment servers never initiate inbound connections to the DMZ.

---

## 3.9 Splunk on Kubernetes

### Splunk Operator for Kubernetes

Splunk provides an official Kubernetes operator that manages Splunk Enterprise deployments on Kubernetes.

**Supported topologies:**
- Standalone
- Indexer Cluster + Search Head Cluster
- Multisite Clustering

**Custom Resource Definitions (CRDs):**

```yaml
apiVersion: enterprise.splunk.com/v4
kind: IndexerCluster
metadata:
  name: idxc
  namespace: splunk
spec:
  replicas: 3
  clusterManagerRef:
    name: cm
  volumes:
    - name: hot
      storageClassName: gp3-ssd
      storageCapacity: 500Gi
    - name: cold
      storageClassName: standard
      storageCapacity: 2Ti
  resources:
    requests:
      memory: 16Gi
      cpu: 8
    limits:
      memory: 32Gi
      cpu: 16
---
apiVersion: enterprise.splunk.com/v4
kind: SearchHeadCluster
metadata:
  name: shc
  namespace: splunk
spec:
  replicas: 3
  clusterManagerRef:
    name: cm
  resources:
    requests:
      memory: 16Gi
      cpu: 8
```

**Considerations for Kubernetes deployments:**
- **Persistent volumes** are critical — Splunk data must survive pod restarts.
- **Anti-affinity rules** ensure indexer peers don't land on the same physical node.
- **SmartStore** is strongly recommended — local storage in K8s is ephemeral; SmartStore offloads to S3.
- **Resource limits** must be generous — Splunk is memory and CPU intensive.
- **Network policies** should allow inter-pod communication on management (8089), replication (9887), and data (9997) ports.

---

## 3.10 Hybrid Cloud Architecture

```
┌─────────────────────────────┐
│       Splunk Cloud          │
│  (Managed Search + Index)   │
│                             │
│  ┌─SH─┐ ┌─SH─┐ ┌─SH─┐   │
│  └──┬──┘ └──┬──┘ └──┬──┘   │
│     └───────┼───────┘       │
│  ┌─IDX┐┌─IDX┐┌─IDX┐       │
│  └────┘└────┘└────┘         │
└──────────────┬──────────────┘
               │ Federated Search / HEC
┌──────────────┼──────────────┐
│    On-Premises              │
│                             │
│  ┌──────────────────────┐   │
│  │ Heavy Forwarder(s)   │   │
│  │ - Parse + route      │   │
│  │ - Send to cloud HEC  │   │
│  └──────────┬───────────┘   │
│             │               │
│  ┌──────┐ ┌──────┐         │
│  │ UFs  │ │ UFs  │         │
│  └──────┘ └──────┘         │
│                             │
│  ┌──────────────────────┐   │
│  │ On-prem Indexers     │   │  (for data that can't leave premises)
│  │ (regulated data)     │   │
│  └──────────────────────┘   │
└─────────────────────────────┘
```

**Hybrid use cases:**
- **Compliance**: Regulated data stays on-prem; operational data goes to cloud.
- **Migration transition**: Run both during migration; forwarders dual-ship.
- **Cost optimization**: High-volume/low-value data stays on-prem; security data goes to cloud (where ES runs).

**Federated search** allows cloud search heads to query on-prem indexers (or vice versa) without data movement.

---

*Next: [Part 4 — Data Ingestion and Onboarding](04-data-ingestion-and-onboarding.md)*
