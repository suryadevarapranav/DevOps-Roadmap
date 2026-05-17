# Part 8: Observability

---

## 8.1 The Three Pillars of Observability

```
                    Observability
         ┌──────────┼──────────────┐
         │          │              │
     Metrics     Logs         Traces
    (numeric    (event       (request
     time-      records)      flow
     series)                  across
                              services)
```

| Pillar | Question It Answers | Data Shape | Tool Examples |
|--------|-------------------|------------|---------------|
| **Metrics** | "How is the system performing right now?" | Numeric time series (counters, gauges, histograms) | Prometheus, Datadog, CloudWatch |
| **Logs** | "What happened?" | Unstructured or structured text events | Loki, Elasticsearch, Splunk, CloudWatch Logs |
| **Traces** | "Where did this request go and how long did each hop take?" | Distributed spans with parent-child relationships | Jaeger, Tempo, Zipkin, X-Ray |

In Kubernetes, all three must be instrumented at **infrastructure** (nodes, kubelet, API server) and **application** (your services) layers.

---

## 8.2 Metrics — Prometheus

Prometheus is the de facto standard for Kubernetes metrics. CNCF graduated project. Pull-based model: Prometheus scrapes HTTP `/metrics` endpoints.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Prometheus Server                        │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌───────────┐ │
│  │ Scraper  │  │  TSDB    │  │ Rule      │  │ Alert     │ │
│  │ (pull)   │→ │ (local   │→ │ Engine    │→ │ Manager   │ │
│  │          │  │  storage) │  │ (recording│  │ (routes   │ │
│  └────┬─────┘  └──────────┘  │  & alert) │  │  to AM)   │ │
│       │                       └───────────┘  └─────┬─────┘ │
│       │                                            │        │
└───────┼────────────────────────────────────────────┼────────┘
        │ scrape                                     │ alerts
        ▼                                            ▼
┌──────────────┐                          ┌──────────────────┐
│ Targets:     │                          │ Alertmanager     │
│ - kubelet    │                          │ - Dedup          │
│ - API server │                          │ - Group          │
│ - node-exp   │                          │ - Route          │
│ - kube-state │                          │ - Silence        │
│ - app pods   │                          │ → Slack/PD/Email │
└──────────────┘                          └──────────────────┘
```

### Prometheus Operator (kube-prometheus-stack)

The standard way to deploy Prometheus on Kubernetes. Includes Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, and pre-built dashboards and alerts.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi
```

### ServiceMonitor (Prometheus Operator CRD)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: production
  labels:
    release: kube-prometheus        # Must match Prometheus's serviceMonitorSelector
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics                 # Named port on the Service
      interval: 30s
      path: /metrics
      scrapeTimeout: 10s
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: "go_.*"            # Drop Go runtime metrics to save cardinality
          action: drop
  namespaceSelector:
    matchNames: ["production"]
```

### PodMonitor (scrape pods directly, no Service needed)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: sidecars
  namespace: production
spec:
  selector:
    matchLabels:
      monitoring: enabled
  podMetricsEndpoints:
    - port: metrics
      interval: 15s
```

### Key Kubernetes Metrics

#### Node Metrics (node-exporter)

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `node_cpu_seconds_total` | CPU usage by mode | > 90% sustained |
| `node_memory_MemAvailable_bytes` | Available memory | < 10% of total |
| `node_filesystem_avail_bytes` | Disk space available | < 15% of total |
| `node_disk_io_time_seconds_total` | Disk I/O saturation | > 80% utilization |
| `node_network_transmit_bytes_total` | Network egress | Sudden spikes |

#### Kubernetes Metrics (kube-state-metrics)

| Metric | Description | Alert Condition |
|--------|-------------|-----------------|
| `kube_pod_status_phase` | Pod phase (Running/Pending/Failed) | Pending > 5 minutes |
| `kube_pod_container_status_restarts_total` | Container restarts | > 3 in 15 minutes |
| `kube_deployment_status_replicas_unavailable` | Unavailable replicas | > 0 sustained |
| `kube_node_status_condition` | Node conditions (Ready, DiskPressure, etc.) | NotReady |
| `kube_pod_container_resource_requests` | Resource requests | For capacity planning |
| `kube_pod_container_resource_limits` | Resource limits | For capacity planning |
| `kube_horizontalpodautoscaler_status_current_replicas` | HPA current replicas | At max_replicas |
| `kube_job_status_failed` | Failed jobs | > 0 |

#### API Server Metrics

| Metric | Description | Alert Condition |
|--------|-------------|-----------------|
| `apiserver_request_total` | API request count by verb, resource, code | 5xx rate > 1% |
| `apiserver_request_duration_seconds` | API request latency | p99 > 1s |
| `apiserver_current_inflight_requests` | In-flight requests | Near limit (400/200) |
| `etcd_request_duration_seconds` | etcd request latency | p99 > 200ms |
| `workqueue_depth` | Controller work queue depth | Growing unbounded |

### PromQL — Essential Queries

```promql
# CPU usage percentage per pod
sum(rate(container_cpu_usage_seconds_total{namespace="production"}[5m])) by (pod)
/
sum(kube_pod_container_resource_requests{resource="cpu", namespace="production"}) by (pod)
* 100

# Memory usage percentage per pod
sum(container_memory_working_set_bytes{namespace="production"}) by (pod)
/
sum(kube_pod_container_resource_limits{resource="memory", namespace="production"}) by (pod)
* 100

# Pod restart rate
sum(increase(kube_pod_container_status_restarts_total{namespace="production"}[1h])) by (pod)

# Request rate by service (using application metrics)
sum(rate(http_requests_total{namespace="production"}[5m])) by (service)

# Error rate (5xx responses)
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)

# P99 latency
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{namespace="production"}[5m])) by (le, service)
)

# Nodes with disk pressure
kube_node_status_condition{condition="DiskPressure", status="true"} == 1

# Pods in CrashLoopBackOff
kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} > 0

# Namespace resource utilization vs requests
sum(container_memory_working_set_bytes{namespace="production"}) 
/ 
sum(kube_pod_container_resource_requests{resource="memory", namespace="production"})
```

### PrometheusRule (Alerting)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: critical-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus
spec:
  groups:
    - name: kubernetes.critical
      interval: 30s
      rules:
        - alert: PodCrashLooping
          expr: |
            increase(kube_pod_container_status_restarts_total[15m]) > 3
          for: 5m
          labels:
            severity: critical
            team: platform
          annotations:
            summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is crash looping"
            description: "{{ $labels.pod }} has restarted {{ $value }} times in the last 15 minutes"
            runbook_url: "https://runbooks.example.com/pod-crash-looping"

        - alert: HighMemoryUsage
          expr: |
            container_memory_working_set_bytes{container!=""}
            / on(namespace, pod, container) kube_pod_container_resource_limits{resource="memory"}
            > 0.9
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Container {{ $labels.container }} in {{ $labels.pod }} using > 90% memory limit"

        - alert: NodeNotReady
          expr: kube_node_status_condition{condition="Ready", status="true"} == 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Node {{ $labels.node }} is not ready"

        - alert: PersistentVolumeFilling
          expr: |
            kubelet_volume_stats_available_bytes / kubelet_volume_stats_capacity_bytes < 0.15
          for: 15m
          labels:
            severity: warning
          annotations:
            summary: "PVC {{ $labels.persistentvolumeclaim }} in {{ $labels.namespace }} is > 85% full"
```

### Alertmanager Configuration

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: alert-routing
  namespace: monitoring
spec:
  route:
    receiver: default
    groupBy: [alertname, namespace]
    groupWait: 30s
    groupInterval: 5m
    repeatInterval: 4h
    routes:
      - matchers:
          - name: severity
            value: critical
        receiver: pagerduty-critical
      - matchers:
          - name: severity
            value: warning
        receiver: slack-warnings
  receivers:
    - name: default
      slackConfigs:
        - channel: '#alerts-default'
          sendResolved: true
    - name: pagerduty-critical
      pagerdutyConfigs:
        - routingKey:
            name: pagerduty-secret
            key: routing-key
          severity: critical
    - name: slack-warnings
      slackConfigs:
        - channel: '#alerts-warnings'
          sendResolved: true
```

---

## 8.3 Long-Term Metrics Storage

Prometheus local storage is not designed for long retention (months/years). Solutions:

| Tool | Architecture | Best For |
|------|-------------|----------|
| **Thanos** | Sidecar to Prometheus, object storage (S3/GCS), global query | Multi-cluster federation, long retention |
| **Cortex / Mimir** | Write-ahead to object storage, horizontally scalable | High-cardinality, multi-tenant |
| **VictoriaMetrics** | Drop-in Prometheus replacement, compression-optimized | Cost-efficient long retention |

### Thanos Architecture

```
Prometheus + Sidecar ──┬──► Object Storage (S3/GCS)
Prometheus + Sidecar ──┘         │
                                 │
                        Thanos Compact (downsample, deduplicate)
                                 │
                        Thanos Store Gateway (serve historical data)
                                 │
                        Thanos Query (global PromQL endpoint)
                                 │
                              Grafana
```

---

## 8.4 Logging

### Logging Architecture Patterns

#### Pattern 1: Node-level DaemonSet (Recommended)

```
┌──────────────────── Node ────────────────────┐
│                                               │
│  Pod A ──► stdout/stderr ──► /var/log/pods/   │
│  Pod B ──► stdout/stderr ──► /var/log/pods/   │
│                                    │          │
│  ┌───────────────────────────┐     │          │
│  │ Log Collector (DaemonSet) │◄────┘          │
│  │ (Fluent Bit / Fluentd /   │                │
│  │  Vector / Promtail)       │                │
│  └─────────────┬─────────────┘                │
│                │                              │
└────────────────┼──────────────────────────────┘
                 │
                 ▼
         Log Storage
         (Loki / Elasticsearch / Splunk)
```

#### Pattern 2: Sidecar (for custom log files)

```yaml
spec:
  containers:
    - name: app
      image: myapp:1.0.0
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
    - name: log-shipper
      image: fluent/fluent-bit:latest
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
          readOnly: true
        - name: fluent-bit-config
          mountPath: /fluent-bit/etc
  volumes:
    - name: logs
      emptyDir: {}
    - name: fluent-bit-config
      configMap:
        name: fluent-bit-sidecar
```

### Loki (Log Aggregation — Prometheus for Logs)

Loki is lightweight — it indexes labels only (not full-text), stores log data in object storage. Pairs with Grafana.

```yaml
# Promtail DaemonSet config (ships logs to Loki)
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: promtail
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: promtail
  template:
    metadata:
      labels:
        app: promtail
    spec:
      containers:
        - name: promtail
          image: grafana/promtail:latest
          args:
            - -config.file=/etc/promtail/promtail.yaml
          volumeMounts:
            - name: logs
              mountPath: /var/log
              readOnly: true
            - name: pods
              mountPath: /var/log/pods
              readOnly: true
            - name: config
              mountPath: /etc/promtail
      volumes:
        - name: logs
          hostPath:
            path: /var/log
        - name: pods
          hostPath:
            path: /var/log/pods
        - name: config
          configMap:
            name: promtail-config
```

```yaml
# promtail.yaml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki.monitoring.svc:3100/loki/api/v1/push

scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    pipeline_stages:
      - cri: {}                    # Parse CRI log format
      - json:                       # Parse JSON logs
          expressions:
            level: level
            msg: message
      - labels:
          level:
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

### LogQL — Loki Query Language

```logql
# All logs from production namespace
{namespace="production"}

# Logs from a specific app with error level
{app="api", namespace="production"} |= "error"

# JSON parsing + filtering
{app="api"} | json | level="error" | status >= 500

# Rate of error logs per service (for alerting)
sum(rate({namespace="production"} |= "error" [5m])) by (app)

# Top 10 most frequent error messages
topk(10, sum(count_over_time({app="api"} |= "error" [1h])) by (msg))

# Latency extracted from log lines
{app="api"} | json | unwrap duration_ms | avg_over_time([5m]) by (endpoint)
```

### EFK Stack (Elasticsearch + Fluentd/Fluent Bit + Kibana)

| Component | Role |
|-----------|------|
| **Fluent Bit** | Lightweight log collector (DaemonSet) — parses, filters, forwards |
| **Fluentd** | Heavier log aggregator — complex routing, buffering, transformation |
| **Elasticsearch** | Full-text search and storage |
| **Kibana** | Visualization and exploration |

### Logging Stack Comparison

| Feature | Loki + Grafana | EFK/ELK | Splunk |
|---------|---------------|---------|--------|
| Indexing | Labels only | Full-text | Full-text |
| Storage Cost | Low (object storage) | High (indexed data) | High (licensed by volume) |
| Query Power | LogQL (label + grep) | KQL/Lucene (full-text) | SPL (most powerful) |
| Resource Usage | Light | Heavy (Elasticsearch) | Medium-Heavy |
| Best For | K8s-native, cost-conscious | Full-text search, compliance | Enterprise, SIEM, correlation |

### Structured Logging Best Practices

```json
{
  "timestamp": "2025-03-15T14:30:00.123Z",
  "level": "error",
  "message": "Failed to process order",
  "service": "order-service",
  "trace_id": "abc123def456",
  "span_id": "789ghi",
  "order_id": "ORD-12345",
  "error": "connection timeout",
  "duration_ms": 5023,
  "kubernetes": {
    "namespace": "production",
    "pod": "order-service-7d8f9b6c4-x2k9j",
    "node": "ip-10-0-1-42"
  }
}
```

1. **Always use JSON** — structured logs are parseable and queryable.
2. **Include trace_id/span_id** — links logs to distributed traces.
3. **Use consistent field names** across all services.
4. **Log at appropriate levels** — DEBUG in dev, INFO/WARN/ERROR in production.
5. **Never log secrets**, PII, or credentials.

---

## 8.5 Distributed Tracing

### OpenTelemetry (OTel)

OpenTelemetry is the CNCF standard for telemetry (metrics, logs, traces). It provides SDKs, a collector, and a protocol (OTLP).

```
Application (OTel SDK) ──OTLP──► OTel Collector ──► Backend
                                     │                (Jaeger, Tempo,
                                     │                 Zipkin, Datadog)
                                     └──► Prometheus (metrics)
                                     └──► Loki (logs)
```

### OpenTelemetry Collector

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: monitoring
spec:
  replicas: 2
  selector:
    matchLabels:
      app: otel-collector
  template:
    metadata:
      labels:
        app: otel-collector
    spec:
      containers:
        - name: collector
          image: otel/opentelemetry-collector-contrib:latest
          ports:
            - containerPort: 4317     # OTLP gRPC
            - containerPort: 4318     # OTLP HTTP
            - containerPort: 8889     # Prometheus metrics
          volumeMounts:
            - name: config
              mountPath: /etc/otelcol
      volumes:
        - name: config
          configMap:
            name: otel-collector-config
```

```yaml
# OTel Collector configuration
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  resource:
    attributes:
      - key: cluster
        value: production-us-east-1
        action: upsert
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: error-traces
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow-traces
        type: latency
        latency:
          threshold_ms: 1000
      - name: sample-rest
        type: probabilistic
        probabilistic:
          sampling_percentage: 10

exporters:
  otlp/tempo:
    endpoint: tempo.monitoring.svc:4317
    tls:
      insecure: true
  prometheusremotewrite:
    endpoint: http://prometheus.monitoring.svc:9090/api/v1/write
  loki:
    endpoint: http://loki.monitoring.svc:3100/loki/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, tail_sampling, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheusremotewrite]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [loki]
```

### Grafana Tempo (Trace Backend)

Tempo is a cost-efficient trace backend — stores traces in object storage (S3/GCS), no indexing needed. Relies on trace IDs for lookups and uses Grafana for visualization.

```yaml
# Tempo Helm values
tempo:
  storage:
    trace:
      backend: s3
      s3:
        bucket: tempo-traces
        endpoint: s3.amazonaws.com
        region: us-east-1
  retention:
    global: 168h                    # 7 days
```

### Connecting Metrics, Logs, and Traces

The power of observability comes from **correlating** the three pillars:

```
Metric alert fires → "error rate > 5%"
    │
    ├──► Exemplar on metric links to trace_id
    │       └──► View full request trace in Grafana/Jaeger
    │               └──► See which service/span is slow or erroring
    │
    └──► Query Loki: {app="api"} | json | trace_id="abc123"
            └──► See application logs for that exact request
```

In Grafana, this is achieved via:
- **Exemplars**: Prometheus metrics include trace_id references.
- **Derived fields**: Loki log lines link to Tempo traces by trace_id.
- **Data source correlations**: Click from one signal to another.

---

## 8.6 Grafana Dashboards

### Essential Kubernetes Dashboards

The kube-prometheus-stack ships with pre-built dashboards. The most important ones:

| Dashboard | What It Shows |
|-----------|--------------|
| **Kubernetes / Compute Resources / Cluster** | Cluster-wide CPU, memory, network by namespace |
| **Kubernetes / Compute Resources / Namespace (Pods)** | Per-pod resource usage within a namespace |
| **Kubernetes / Compute Resources / Node (Pods)** | Per-node resource breakdown |
| **Kubernetes / Networking / Cluster** | Network I/O, drops, errors by namespace |
| **Kubernetes / Persistent Volumes** | PVC utilization, IOPS |
| **Node Exporter / Full** | Detailed node hardware metrics |
| **CoreDNS** | DNS query rate, latency, errors |
| **etcd** | Leader changes, proposal rate, DB size, WAL fsync duration |

### USE Method Dashboard (Brendan Gregg)

For every resource (CPU, memory, disk, network), measure:

| Signal | Question | Prometheus Metric |
|--------|----------|------------------|
| **Utilization** | How busy is it? | `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes` |
| **Saturation** | Is there queuing? | `node_cpu_guest_seconds_total`, `node_memory_SwapTotal_bytes` |
| **Errors** | Are there errors? | `node_network_transmit_errs_total`, `node_disk_io_time_weighted_seconds_total` |

### RED Method Dashboard (Tom Wilkie)

For every service, measure:

| Signal | Question | Prometheus Metric |
|--------|----------|------------------|
| **Rate** | How many requests per second? | `sum(rate(http_requests_total[5m])) by (service)` |
| **Errors** | What's the error rate? | `sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)` |
| **Duration** | How long do requests take? | `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))` |

### SLO-Based Dashboards

```yaml
# PrometheusRule for SLO tracking
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: slo-rules
  namespace: monitoring
spec:
  groups:
    - name: slo.api
      rules:
        # Error budget: 99.9% availability = 0.1% error budget
        - record: slo:api:error_budget_remaining
          expr: |
            1 - (
              sum(rate(http_requests_total{job="api", status=~"5.."}[30d]))
              /
              sum(rate(http_requests_total{job="api"}[30d]))
            ) / (1 - 0.999)

        # Burn rate: how fast are we consuming error budget?
        - record: slo:api:burn_rate_1h
          expr: |
            sum(rate(http_requests_total{job="api", status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total{job="api"}[1h]))
            / (1 - 0.999)

        # Alert: fast burn (> 14.4x in 1h AND > 14.4x in 5m)
        - alert: SLOHighBurnRate
          expr: |
            slo:api:burn_rate_1h > 14.4
            and
            sum(rate(http_requests_total{job="api", status=~"5.."}[5m]))
            / sum(rate(http_requests_total{job="api"}[5m]))
            / (1 - 0.999) > 14.4
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "API SLO burn rate is critically high"
```

---

## 8.7 Kubernetes Events

Kubernetes Events are often overlooked but invaluable for debugging. They capture what the control plane is doing (scheduling, pulling images, scaling, failing probes).

```bash
# Recent events in a namespace
kubectl get events -n production --sort-by='.lastTimestamp'

# Watch events in real-time
kubectl get events -n production --watch

# Events for a specific pod
kubectl describe pod my-app-7d8f9b6c4-x2k9j -n production | grep -A 20 Events
```

### Exporting Events

Events are ephemeral (default TTL: 1 hour). Export them for retention:

| Tool | Description |
|------|-------------|
| **kubernetes-event-exporter** | Exports events to Elasticsearch, Loki, Slack, webhooks |
| **Eventrouter** | Routes events to a logging backend via stdout |
| **Kubewatch** | Sends event notifications to Slack, Hipchat, webhook |

```yaml
# kubernetes-event-exporter config
apiVersion: v1
kind: ConfigMap
metadata:
  name: event-exporter-cfg
  namespace: monitoring
data:
  config.yaml: |
    logLevel: error
    route:
      routes:
        - match:
            - receiver: loki
          drop:
            - type: "Normal"         # Only export Warning events
    receivers:
      - name: loki
        loki:
          streamLabels:
            source: kubernetes-events
          url: http://loki.monitoring.svc:3100/loki/api/v1/push
```

---

## 8.8 Cost Observability

Understanding resource usage vs. allocation is critical for cost optimization.

### Tools

| Tool | Description | Approach |
|------|-------------|----------|
| **Kubecost** | Real-time cost monitoring and allocation | Prometheus metrics + cloud billing APIs |
| **OpenCost** | CNCF sandbox, open-source cost monitoring | Prometheus-based, standard cost model |
| **Cloud provider tools** | AWS Cost Explorer, GCP Billing, Azure Cost Management | Tag-based allocation |

### Key Cost Metrics

```promql
# CPU request vs actual usage (over-provisioning indicator)
sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace)
-
sum(rate(container_cpu_usage_seconds_total[5m])) by (namespace)

# Memory request vs actual usage
sum(kube_pod_container_resource_requests{resource="memory"}) by (namespace)
-
sum(container_memory_working_set_bytes) by (namespace)

# Idle CPU cost per namespace (requests paid for but unused)
(
  sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace)
  -
  sum(rate(container_cpu_usage_seconds_total[24h])) by (namespace)
)
/ sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace) * 100
```

---

## 8.9 Observability Stack — Reference Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        Applications                               │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌──────────────┐  │
│  │ OTel SDK  │  │ OTel SDK  │  │ OTel SDK  │  │ Prometheus   │  │
│  │ (traces + │  │ (traces + │  │ (traces + │  │ client_lib   │  │
│  │  metrics) │  │  metrics) │  │  metrics) │  │ (/metrics)   │  │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └──────┬───────┘  │
└────────┼──────────────┼──────────────┼────────────────┼──────────┘
         │              │              │                │
         └──────────────┼──────────────┘                │
                        ▼                               │
              ┌──────────────────┐                      │
              │  OTel Collector  │                      │
              │  (gateway mode)  │                      │
              └─┬──────┬──────┬─┘                      │
                │      │      │                        │
         ┌──────┘      │      └──────┐                 │
         ▼             ▼             ▼                 │
  ┌────────────┐ ┌──────────┐ ┌──────────┐           │
  │   Tempo    │ │   Loki   │ │Prometheus│◄──────────┘
  │  (traces)  │ │  (logs)  │ │(metrics) │  (scrape)
  └──────┬─────┘ └────┬─────┘ └────┬─────┘
         │            │            │
         └────────────┼────────────┘
                      ▼
              ┌──────────────┐
              │   Grafana    │
              │ (dashboards, │
              │  alerting,   │
              │  explore)    │
              └──────────────┘
```

### Helm Install (Grafana LGTM Stack)

```bash
# Prometheus + Alertmanager + Grafana + node-exporter + kube-state-metrics
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# Loki (log aggregation)
helm install loki grafana/loki-stack \
  -n monitoring --set promtail.enabled=true

# Tempo (distributed tracing)
helm install tempo grafana/tempo \
  -n monitoring

# OpenTelemetry Collector
helm install otel-collector open-telemetry/opentelemetry-collector \
  -n monitoring
```

---

## 8.10 Observability Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Metrics without alerts | Dashboard exists but no one watches it 24/7 | Alert on symptoms (SLO burn rate), not causes |
| Alert on every metric | Alert fatigue → team ignores alerts | Only alert on conditions requiring human action |
| No correlation between signals | Can't trace from alert to root cause | Use trace_id across logs/metrics/traces |
| Logging everything at DEBUG | Storage cost explodes, noise drowns signal | INFO in production, structured JSON, sample verbose paths |
| No resource limits on monitoring stack | Prometheus OOMs during incident (when you need it most) | Set resource limits, use PDBs for monitoring pods |
| No long-term storage for metrics | Can't do month-over-month capacity planning | Use Thanos/Mimir for long-term retention |
| Missing namespace/service labels | Can't attribute cost or triage by team | Enforce labels via admission policy |

---

*Next: [Part 9 — Operations and Troubleshooting](09-operations-and-troubleshooting.md)*
