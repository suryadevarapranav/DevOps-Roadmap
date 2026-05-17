# Part 5: Operations and Scaling

---

## 5.1 TSDB Internals

### Storage Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Prometheus TSDB                         │
│                                                           │
│  ┌─────────────────┐   ┌──────────────────────────────┐ │
│  │   Head Block     │   │       Persistent Blocks       │ │
│  │  (in-memory)     │   │                               │ │
│  │                  │   │  ┌────────┐ ┌────────┐       │ │
│  │  Active writes   │   │  │Block 1 │ │Block 2 │ ...   │ │
│  │  Last 2 hours    │   │  │(2h)    │ │(2h)    │       │ │
│  │                  │   │  └────────┘ └────────┘       │ │
│  │  ┌────────────┐  │   │                               │ │
│  │  │    WAL     │  │   │  After compaction:            │ │
│  │  │(Write-Ahead│  │   │  ┌─────────────────┐         │ │
│  │  │   Log)     │  │   │  │  Compacted Block │         │ │
│  │  └────────────┘  │   │  │  (variable size) │         │ │
│  └─────────────────┘   │  └─────────────────┘         │ │
│                          └──────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

### Block Structure on Disk

```
data/
├── 01BKGV7JC0RY8A6MACW02A2PJD/     # Block directory (ULID)
│   ├── meta.json                     # Block metadata
│   ├── index                         # Inverted index (label → series)
│   ├── chunks/                       # Compressed time-series chunks
│   │   └── 000001                    # Chunk segment file
│   └── tombstones                    # Deleted series markers
├── 01BKGTZQ1SYQJTR4PB43C8PD98/
│   ├── meta.json
│   ├── index
│   ├── chunks/
│   │   └── 000001
│   └── tombstones
├── wal/                              # Write-Ahead Log
│   ├── 00000001                      # WAL segment
│   ├── 00000002
│   └── checkpoint.000001/           # WAL checkpoint
└── chunks_head/                      # Memory-mapped head chunks
    └── 000001
```

### Compaction Process

| Phase | Action | Trigger |
|-------|--------|---------|
| **Head compaction** | Head block → persistent block | Every 2 hours (or head reaches `min-block-duration`) |
| **Vertical compaction** | Merge overlapping blocks | Overlapping time ranges detected |
| **Horizontal compaction** | Merge adjacent blocks | Block count exceeds threshold |
| **Retention trim** | Delete blocks beyond retention | Blocks older than `--storage.tsdb.retention.time` |

```yaml
# prometheus.yml — storage configuration
global:
  scrape_interval: 15s
  evaluation_interval: 15s

# CLI flags for TSDB tuning
# --storage.tsdb.path=/prometheus/data
# --storage.tsdb.retention.time=30d
# --storage.tsdb.retention.size=100GB
# --storage.tsdb.min-block-duration=2h
# --storage.tsdb.max-block-duration=36h    # Max compacted block size
# --storage.tsdb.wal-compression           # Enable WAL compression
# --storage.tsdb.head-chunks-write-queue-size=0
```

---

## 5.2 Capacity Planning

### Sizing Formulas

```
Memory (bytes) ≈ 
  active_series × 8KB (head block) +
  active_series × 2KB (index) +
  query_cache + WAL_buffer

Disk (bytes/day) ≈ 
  active_series × samples_per_day × 1.5 bytes/sample

Samples per day = 
  active_series × (86400 / scrape_interval_seconds)
```

### Sizing Examples

| Deployment | Series | Scrape Interval | Memory | Disk/Day | Disk/30d |
|-----------|--------|-----------------|--------|----------|----------|
| Small (50 nodes) | 500K | 15s | 8 GB | 4 GB | 120 GB |
| Medium (200 nodes) | 2M | 15s | 24 GB | 16 GB | 480 GB |
| Large (1000 nodes) | 10M | 15s | 100 GB | 80 GB | 2.4 TB |
| XL (5000 nodes) | 50M | 30s | 400 GB | 200 GB | 6 TB |

### Cardinality Management

```promql
# Count total active series
prometheus_tsdb_head_series

# Top 10 metrics by cardinality
topk(10, count by (__name__)({__name__=~".+"}))

# Series per job
count by (job) ({__name__=~".+"})

# Check series churn rate (new series created)
rate(prometheus_tsdb_head_series_created_total[1h])

# Memory used by series
prometheus_tsdb_head_chunks_storage_size_bytes
```

**Cardinality Explosion Red Flags:**

| Pattern | Risk | Fix |
|---------|------|-----|
| User IDs as labels | Unbounded cardinality | Move to exemplars or logs |
| Request paths as labels | URL variations multiply series | Use regex grouping in relabeling |
| Timestamps as labels | Every second = new series | Never use timestamps as labels |
| Pod name without aggregation | Churn with restarts | Aggregate by deployment/service |
| High-cardinality status codes | `404`, `200`, `301`... is fine; specific error messages are not | Bucket into categories |

---

## 5.3 Federation and Remote Write

### Hierarchical Federation

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Prometheus    │  │ Prometheus    │  │ Prometheus    │
│ (team-a)     │  │ (team-b)     │  │ (team-c)     │
│ scrape local  │  │ scrape local  │  │ scrape local  │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       │  /federate       │  /federate       │  /federate
       └──────────┬───────┴──────────────────┘
                  │
         ┌────────▼────────┐
         │   Global        │
         │   Prometheus    │
         │  (aggregated)   │
         └─────────────────┘
```

```yaml
# Global Prometheus scrape config for federation
scrape_configs:
  - job_name: 'federate-team-a'
    scrape_interval: 30s
    honor_labels: true
    metrics_path: '/federate'
    params:
      'match[]':
        - '{job=~".+"}'                    # All metrics (expensive)
        - 'up'                              # Specific metric
        - '{__name__=~"job:.*"}'           # Pre-aggregated recording rules
    static_configs:
      - targets:
          - 'prometheus-team-a:9090'
  
  - job_name: 'federate-team-b'
    scrape_interval: 30s
    honor_labels: true
    metrics_path: '/federate'
    params:
      'match[]':
        - '{__name__=~"job:.*"}'           # Only recording rules
    static_configs:
      - targets:
          - 'prometheus-team-b:9090'
```

### Remote Write / Remote Read

```yaml
# Remote write to long-term storage
remote_write:
  - url: "http://thanos-receive:19291/api/v1/receive"
    queue_config:
      capacity: 10000
      max_shards: 200
      min_shards: 1
      max_samples_per_send: 5000
      batch_send_deadline: 5s
      min_backoff: 30ms
      max_backoff: 5s
    write_relabel_configs:
      - source_labels: [__name__]
        regex: 'go_.*'
        action: drop                       # Don't send Go runtime metrics

  # Remote write to Grafana Mimir
  - url: "https://mimir.example.com/api/v1/push"
    headers:
      X-Scope-OrgID: "tenant-1"
    basic_auth:
      username: "prometheus"
      password_file: /etc/prometheus/remote-write-password

remote_read:
  - url: "http://thanos-query:9090/api/v1/read"
    read_recent: false                     # Don't read recent data from remote
```

---

## 5.4 Long-Term Storage Solutions

### Thanos Architecture

```
┌────────────┐  ┌────────────┐  ┌────────────┐
│Prometheus 1 │  │Prometheus 2 │  │Prometheus 3 │
│ + Sidecar   │  │ + Sidecar   │  │ + Sidecar   │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       │   Upload       │   Upload       │   Upload
       │   blocks       │   blocks       │   blocks
       ▼                ▼                ▼
┌──────────────────────────────────────────────┐
│              Object Storage (S3)              │
│         (unlimited retention, cheap)          │
└──────────────────────┬───────────────────────┘
                       │
            ┌──────────┼──────────┐
            │          │          │
     ┌──────▼──┐  ┌────▼───┐  ┌──▼───────┐
     │  Store  │  │Compactor│  │  Ruler   │
     │ Gateway │  │         │  │          │
     └────┬────┘  └────────┘  └──────────┘
          │
     ┌────▼────┐
     │ Querier │ ◄── StoreAPI fan-out to Sidecars + Store Gateway
     │(global  │
     │ query)  │
     └─────────┘
```

```yaml
# Thanos Sidecar deployment alongside Prometheus
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
spec:
  template:
    spec:
      containers:
        - name: prometheus
          image: prom/prometheus:v2.53.0
          args:
            - '--config.file=/etc/prometheus/prometheus.yml'
            - '--storage.tsdb.path=/prometheus'
            - '--storage.tsdb.retention.time=6h'        # Short local retention
            - '--storage.tsdb.min-block-duration=2h'
            - '--storage.tsdb.max-block-duration=2h'    # Disable local compaction
            - '--web.enable-lifecycle'
        
        - name: thanos-sidecar
          image: thanosio/thanos:v0.36.0
          args:
            - 'sidecar'
            - '--tsdb.path=/prometheus'
            - '--prometheus.url=http://localhost:9090'
            - '--objstore.config-file=/etc/thanos/objstore.yml'
          volumeMounts:
            - name: prometheus-data
              mountPath: /prometheus
            - name: thanos-config
              mountPath: /etc/thanos
```

### Comparison: Thanos vs Cortex/Mimir vs VictoriaMetrics

| Feature | Thanos | Cortex/Mimir | VictoriaMetrics |
|---------|--------|-------------|-----------------|
| **Architecture** | Sidecar + object storage | Write path + read path | Monolithic or cluster |
| **Multi-tenancy** | Limited | Native | Native |
| **Query** | Global query (fan-out) | Centralized | Centralized |
| **Storage** | Object store (S3/GCS) | Object store | Local disk or object store |
| **Downsampling** | Automatic (5m, 1h) | Compactor | Automatic |
| **Deployment Complexity** | Medium (many components) | High (stateful) | Low |
| **Write Path** | Prometheus → Sidecar upload | Remote write → Ingester | Remote write → vminsert |
| **Best For** | Existing Prometheus + HA | Large multi-tenant platforms | High performance, simplicity |

---

## 5.5 Prometheus Operator on Kubernetes

```yaml
# ServiceMonitor for automatic scrape target discovery
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: api-service
  namespace: production
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: api-service
  namespaceSelector:
    matchNames:
      - production
  endpoints:
    - port: metrics
      interval: 15s
      path: /metrics
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_label_version]
          targetLabel: version
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: 'go_gc_.*'
          action: drop

---
# PodMonitor for pods without services
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: batch-jobs
  namespace: production
spec:
  selector:
    matchLabels:
      type: batch-job
  podMetricsEndpoints:
    - port: metrics
      interval: 30s

---
# PrometheusRule for alerting
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: api-alerts
  namespace: production
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: api.rules
      rules:
        - alert: HighErrorRate
          expr: |
            sum(rate(http_requests_total{job="api-service",code=~"5.."}[5m]))
            /
            sum(rate(http_requests_total{job="api-service"}[5m])) > 0.05
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High 5xx error rate on {{ $labels.job }}"
            runbook_url: "https://wiki.example.com/runbooks/high-error-rate"
```

---

## 5.6 High Availability

### HA Pair Pattern

```
┌────────────────┐    ┌────────────────┐
│ Prometheus A    │    │ Prometheus B    │
│ (replica=a)     │    │ (replica=b)     │
│                 │    │                 │
│ Same config     │    │ Same config     │
│ Same targets    │    │ Same targets    │
│ Independent     │    │ Independent     │
│ scraping        │    │ scraping        │
└────────┬───────┘    └────────┬───────┘
         │                      │
         └──────────┬───────────┘
                    │
            ┌───────▼───────┐
            │  Thanos Query │    deduplicates by replica label
            │  (or similar) │
            └───────────────┘
```

```yaml
# Prometheus Operator HA configuration
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: production
spec:
  replicas: 2                          # HA pair
  replicaExternalLabelName: __replica__
  prometheusExternalLabelName: cluster
  externalLabels:
    cluster: us-east-1
  retention: 6h
  
  thanos:
    image: thanosio/thanos:v0.36.0
    objectStorageConfig:
      key: objstore.yml
      name: thanos-objstore-secret
  
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: prometheus
                operator: In
                values: [production]
          topologyKey: kubernetes.io/hostname
  
  resources:
    requests:
      cpu: 2
      memory: 8Gi
    limits:
      cpu: 4
      memory: 16Gi
  
  storage:
    volumeClaimTemplate:
      spec:
        storageClassName: gp3
        resources:
          requests:
            storage: 200Gi
```

---

## 5.7 Performance Tuning

| Parameter | Default | Tuned | Impact |
|-----------|---------|-------|--------|
| `scrape_interval` | 15s | 30s for low-priority | 50% fewer samples |
| `scrape_timeout` | 10s | Match to target response time | Avoid slow scrape blocking |
| `sample_limit` per scrape | 0 (unlimited) | 10000 | Prevent cardinality bombs |
| `--query.max-concurrency` | 20 | Match CPU cores | Query parallelism |
| `--query.timeout` | 2m | 30s for dashboards | Prevent runaway queries |
| `--storage.tsdb.wal-compression` | false | true | 50% WAL disk reduction |
| `--web.max-connections` | 512 | Increase for heavy API use | Connection limit |
| Recording rules | N/A | Pre-aggregate hot queries | 10-100x query speedup |

### Troubleshooting

```promql
# TSDB health
prometheus_tsdb_head_series                        # Active series count
prometheus_tsdb_head_chunks                        # Active chunks
prometheus_tsdb_compactions_total                   # Compaction count
prometheus_tsdb_compaction_duration_seconds         # Compaction duration

# Scrape health
up == 0                                            # Down targets
scrape_duration_seconds > 10                       # Slow scrapes
scrape_samples_scraped                             # Samples per scrape
prometheus_target_scrapes_exceeded_sample_limit_total  # Sample limit hits

# Query performance
prometheus_engine_query_duration_seconds            # Query latency
prometheus_engine_queries                           # Active queries
prometheus_engine_queries_concurrent_max            # Concurrency limit

# Remote write health
prometheus_remote_storage_samples_pending           # Write backlog
prometheus_remote_storage_samples_failed_total      # Failed writes
prometheus_remote_storage_shards                    # Active shards
```

---

*This completes the Prometheus Knowledge Base.*

*Return to [Index](00-index.md)*
