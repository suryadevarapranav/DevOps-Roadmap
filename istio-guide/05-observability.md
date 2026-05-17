# Part 5: Observability

---

## 5.1 Istio Metrics

### Automatic Metrics

Istio generates metrics automatically for all mesh traffic — no application instrumentation required.

### Standard Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `istio_requests_total` | Counter | Total requests processed |
| `istio_request_duration_milliseconds` | Histogram | Request latency distribution |
| `istio_request_bytes` | Histogram | Request body sizes |
| `istio_response_bytes` | Histogram | Response body sizes |
| `istio_tcp_sent_bytes_total` | Counter | TCP bytes sent |
| `istio_tcp_received_bytes_total` | Counter | TCP bytes received |
| `istio_tcp_connections_opened_total` | Counter | TCP connections opened |
| `istio_tcp_connections_closed_total` | Counter | TCP connections closed |

### Standard Labels

| Label | Description | Example |
|-------|-------------|---------|
| `reporter` | Who reported (source or destination) | `source`, `destination` |
| `source_workload` | Source workload name | `frontend` |
| `source_workload_namespace` | Source namespace | `production` |
| `source_principal` | Source identity | `spiffe://cluster.local/ns/prod/sa/frontend` |
| `destination_workload` | Destination workload name | `api-service` |
| `destination_service` | Destination service | `api-service.production.svc.cluster.local` |
| `destination_service_name` | Short service name | `api-service` |
| `destination_service_namespace` | Destination namespace | `production` |
| `request_protocol` | Protocol | `http`, `grpc`, `tcp` |
| `response_code` | HTTP status code | `200`, `503` |
| `grpc_response_status` | gRPC status | `OK`, `UNAVAILABLE` |
| `response_flags` | Envoy response flags | `NR` (no route), `UO` (upstream overflow) |
| `connection_security_policy` | mTLS status | `mutual_tls`, `none` |

### Envoy Response Flags

| Flag | Meaning | Indicates |
|------|---------|-----------|
| `UH` | No healthy upstream | All endpoints unhealthy |
| `UF` | Upstream connection failure | Cannot connect to upstream |
| `UO` | Upstream overflow | Circuit breaker tripped |
| `NR` | No route configured | Missing VirtualService/route |
| `URX` | Upstream retry limit exceeded | All retries failed |
| `NC` | No cluster found | Missing DestinationRule |
| `DT` | Downstream terminated | Client disconnected |
| `DC` | Downstream connection termination | Envoy closed downstream |
| `LH` | Local service failed health check | Sidecar health check failed |
| `UT` | Upstream request timeout | Timeout exceeded |
| `LR` | Local reset | Envoy reset the connection |
| `RL` | Rate limited | Rate limit filter triggered |
| `UAEX` | Unauthorized external | External authz denied |
| `RLSE` | Rate limit service error | Rate limit service failed |

### Prometheus Queries for Istio

```promql
# Request rate by service
rate(istio_requests_total{
  destination_service_namespace="production",
  reporter="destination"
}[5m])

# Error rate (5xx) by service
sum(rate(istio_requests_total{
  response_code=~"5..",
  reporter="destination"
}[5m])) by (destination_service_name)
/
sum(rate(istio_requests_total{
  reporter="destination"
}[5m])) by (destination_service_name)

# P99 latency by service
histogram_quantile(0.99,
  sum(rate(istio_request_duration_milliseconds_bucket{
    reporter="destination",
    destination_service_namespace="production"
  }[5m])) by (le, destination_service_name)
)

# Traffic between specific services
rate(istio_requests_total{
  source_workload="frontend",
  destination_service_name="api-service",
  reporter="source"
}[5m])

# Circuit breaker trips (upstream overflow)
sum(rate(istio_requests_total{
  response_flags="UO",
  reporter="destination"
}[5m])) by (destination_service_name)

# mTLS adoption rate
sum(istio_requests_total{connection_security_policy="mutual_tls"})
/
sum(istio_requests_total)

# Retry rate
sum(rate(istio_requests_total{
  response_flags="URX",
  reporter="destination"
}[5m])) by (destination_service_name)

# Request size distribution
histogram_quantile(0.95,
  sum(rate(istio_request_bytes_bucket{
    reporter="source"
  }[5m])) by (le, destination_service_name)
)

# TCP connection metrics
rate(istio_tcp_connections_opened_total{
  reporter="source",
  source_workload_namespace="production"
}[5m])
```

### Customizing Metrics

```yaml
# Customize which metrics are generated and their labels
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      extraStatTags:
        - request_host
      proxyStatsMatcher:
        inclusionRegexps:
          - ".*circuit_breakers.*"
          - ".*upstream_rq_retry.*"
          - ".*upstream_cx_.*"
    
    # Enable/disable specific metrics
    defaultProviders:
      metrics:
        - prometheus
    
    extensionProviders:
      - name: prometheus
        prometheus:
          metrics:
            - name: requests_total
              enabled: true
            - name: request_duration_milliseconds
              enabled: true
              tagOverrides:
                response_code:
                  operation: UPSERT
                  value: "response.code"
            - name: request_bytes
              enabled: false           # Disable if not needed

---
# Per-workload metric customization via Telemetry API
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: api-metrics
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  metrics:
    - providers:
        - name: prometheus
      overrides:
        - match:
            metric: REQUEST_COUNT
            mode: CLIENT_AND_SERVER
          tagOverrides:
            request_host:
              value: "request.host"
            custom_tag:
              value: "'my-service'"
```

---

## 5.2 Distributed Tracing

### How Tracing Works in Istio

```
Client → [Envoy A] → [Service A] → [Envoy A] → [Envoy B] → [Service B]
              │                          │             │
              │    Generates span:       │             │    Generates span:
              │    trace_id: abc123      │             │    trace_id: abc123
              │    span_id: span1        │             │    span_id: span2
              │    parent_id: (none)     │             │    parent_id: span1
              │                          │             │
              └──────────┬───────────────┘             └──────┬───────────┘
                         │                                     │
                         ▼                                     ▼
                   ┌──────────────────────────────────────────────┐
                   │           Tracing Backend                     │
                   │     (Jaeger / Zipkin / Tempo / OTEL)         │
                   └──────────────────────────────────────────────┘
```

### Trace Header Propagation

Istio propagates these headers automatically between sidecars, but **applications must propagate them** for correct trace correlation:

| Header | Protocol | Description |
|--------|----------|-------------|
| `x-request-id` | Envoy | Unique request identifier |
| `x-b3-traceid` | Zipkin (B3) | 128-bit trace ID |
| `x-b3-spanid` | Zipkin (B3) | 64-bit span ID |
| `x-b3-parentspanid` | Zipkin (B3) | Parent span ID |
| `x-b3-sampled` | Zipkin (B3) | Sampling decision |
| `b3` | Zipkin (B3 single-header) | Compact single header |
| `traceparent` | W3C Trace Context | Standard trace propagation |
| `tracestate` | W3C Trace Context | Vendor-specific state |

### Configuring Tracing

```yaml
# Mesh-wide tracing configuration
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    enableTracing: true
    defaultConfig:
      tracing:
        sampling: 1.0              # 1% sampling (production)
        # For 100% sampling (debug): 100.0
    
    extensionProviders:
      # Zipkin
      - name: zipkin
        zipkin:
          service: zipkin.istio-system.svc.cluster.local
          port: 9411
      
      # Jaeger
      - name: jaeger
        opentelemetry:
          service: jaeger-collector.observability.svc.cluster.local
          port: 4317
      
      # Grafana Tempo
      - name: tempo
        opentelemetry:
          service: tempo.observability.svc.cluster.local
          port: 4317
      
      # Generic OTLP endpoint
      - name: otel
        opentelemetry:
          service: otel-collector.observability.svc.cluster.local
          port: 4317
    
    defaultProviders:
      tracing:
        - tempo

---
# Per-namespace tracing customization via Telemetry API
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: tracing-config
  namespace: production
spec:
  tracing:
    - providers:
        - name: tempo
      randomSamplingPercentage: 10.0    # 10% sampling for production
      customTags:
        environment:
          literal:
            value: "production"
        cluster:
          environment:
            name: CLUSTER_NAME
            defaultValue: "unknown"

---
# High sampling for debugging a specific service
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: debug-tracing
  namespace: production
spec:
  selector:
    matchLabels:
      app: problematic-service
  tracing:
    - providers:
        - name: tempo
      randomSamplingPercentage: 100.0   # 100% sampling for debugging
```

### Application-Side Header Propagation

Applications MUST propagate trace headers for end-to-end tracing. Istio sidecars handle span creation but cannot correlate spans across services without header propagation.

```python
# Python (Flask) example
from flask import Flask, request
import requests

app = Flask(__name__)

TRACE_HEADERS = [
    'x-request-id',
    'x-b3-traceid',
    'x-b3-spanid',
    'x-b3-parentspanid',
    'x-b3-sampled',
    'x-b3-flags',
    'b3',
    'traceparent',
    'tracestate',
]

@app.route('/api/orders')
def get_orders():
    headers = {h: request.headers.get(h) for h in TRACE_HEADERS if request.headers.get(h)}
    response = requests.get('http://inventory-service:8080/api/stock', headers=headers)
    return response.json()
```

```go
// Go example
func handler(w http.ResponseWriter, r *http.Request) {
    traceHeaders := []string{
        "x-request-id", "x-b3-traceid", "x-b3-spanid",
        "x-b3-parentspanid", "x-b3-sampled", "x-b3-flags",
        "b3", "traceparent", "tracestate",
    }
    
    req, _ := http.NewRequest("GET", "http://inventory:8080/api/stock", nil)
    for _, h := range traceHeaders {
        if v := r.Header.Get(h); v != "" {
            req.Header.Set(h, v)
        }
    }
    
    client := &http.Client{}
    resp, _ := client.Do(req)
    // ... handle response
}
```

---

## 5.3 Access Logging

### Configuring Access Logs

```yaml
# Mesh-wide access logging
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    accessLogFile: /dev/stdout
    accessLogEncoding: JSON           # TEXT or JSON
    accessLogFormat: |
      {
        "timestamp": "%START_TIME%",
        "method": "%REQ(:METHOD)%",
        "path": "%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%",
        "protocol": "%PROTOCOL%",
        "response_code": "%RESPONSE_CODE%",
        "response_flags": "%RESPONSE_FLAGS%",
        "bytes_received": "%BYTES_RECEIVED%",
        "bytes_sent": "%BYTES_SENT%",
        "duration": "%DURATION%",
        "upstream_service_time": "%RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%",
        "upstream_host": "%UPSTREAM_HOST%",
        "upstream_cluster": "%UPSTREAM_CLUSTER%",
        "source_workload": "%REQ(X-ENVOY-PEER-METADATA;SOURCE_WORKLOAD)%",
        "destination_service": "%REQ(:AUTHORITY)%",
        "trace_id": "%REQ(X-B3-TRACEID)%",
        "user_agent": "%REQ(USER-AGENT)%",
        "request_id": "%REQ(X-REQUEST-ID)%"
      }

---
# Per-workload access logging via Telemetry API
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: access-log-config
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  accessLogging:
    - providers:
        - name: envoy
      filter:
        expression: "response.code >= 400"    # Only log errors
```

### Envoy Access Log Variables

| Variable | Description |
|----------|-------------|
| `%START_TIME%` | Request start timestamp |
| `%REQ(:METHOD)%` | HTTP method |
| `%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%` | URL path |
| `%PROTOCOL%` | HTTP protocol (HTTP/1.1, HTTP/2) |
| `%RESPONSE_CODE%` | HTTP status code |
| `%RESPONSE_FLAGS%` | Envoy flags (UH, UO, NR, etc.) |
| `%BYTES_RECEIVED%` | Request body bytes |
| `%BYTES_SENT%` | Response body bytes |
| `%DURATION%` | Total request duration (ms) |
| `%RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%` | Upstream processing time |
| `%UPSTREAM_HOST%` | Upstream host IP:port |
| `%UPSTREAM_CLUSTER%` | Upstream cluster name |
| `%DOWNSTREAM_REMOTE_ADDRESS%` | Client address |
| `%REQ(X-REQUEST-ID)%` | Request ID header |

---

## 5.4 Kiali — Service Mesh Visualization

### What Kiali Provides

| Feature | Description |
|---------|-------------|
| **Service Graph** | Real-time topology showing services, traffic flow, error rates |
| **Traffic Animation** | Visual traffic flow with request rates and response times |
| **Health Status** | Service, workload, and app health indicators |
| **Configuration Validation** | Validates Istio resources for correctness |
| **Wizards** | Generate traffic routing, circuit breaking configs via UI |
| **Distributed Tracing** | Integrated with Jaeger/Tempo for trace viewing |
| **Metrics** | Integrated Grafana dashboards per service |

### Installing Kiali

```bash
# Install Kiali with Istio addons
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/kiali.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/grafana.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/jaeger.yaml

# Access Kiali dashboard
istioctl dashboard kiali
```

### Kiali Configuration

```yaml
apiVersion: kiali.io/v1alpha1
kind: Kiali
metadata:
  name: kiali
  namespace: istio-system
spec:
  auth:
    strategy: openid                 # anonymous | token | openid | header
    openid:
      client_id: kiali
      issuer_uri: https://auth.example.com
      scopes: ["openid", "email"]
  
  external_services:
    prometheus:
      url: http://prometheus.monitoring:9090
    grafana:
      url: http://grafana.monitoring:3000
      dashboards:
        - name: "Istio Service Dashboard"
    tracing:
      url: http://tempo.observability:3100
      provider: tempo
  
  deployment:
    view_only_mode: false
    accessible_namespaces:
      - "production"
      - "staging"
  
  server:
    web_root: /kiali
```

---

## 5.5 Grafana Dashboards for Istio

### Pre-built Istio Dashboards

| Dashboard | ID | Shows |
|-----------|-----|-------|
| Istio Mesh Dashboard | 7639 | Mesh-wide overview, global request rates, error rates |
| Istio Service Dashboard | 7636 | Per-service metrics, latency, traffic |
| Istio Workload Dashboard | 7630 | Per-workload metrics, inbound/outbound |
| Istio Performance Dashboard | 11829 | Control plane and data plane performance |
| Istio Control Plane | 7645 | istiod metrics, xDS push times, cert rotation |

### Key Dashboard Panels (PromQL)

```promql
# Mesh Overview — Total Request Rate
sum(rate(istio_requests_total{reporter="destination"}[5m]))

# Mesh Overview — Global Success Rate
sum(rate(istio_requests_total{reporter="destination",response_code!~"5.."}[5m]))
/
sum(rate(istio_requests_total{reporter="destination"}[5m]))

# Service Dashboard — Inbound Request Rate
sum(rate(istio_requests_total{
  reporter="destination",
  destination_service_name="$service"
}[5m])) by (source_workload)

# Service Dashboard — P50/P90/P99 Latency
histogram_quantile(0.50,
  sum(rate(istio_request_duration_milliseconds_bucket{
    reporter="destination",
    destination_service_name="$service"
  }[5m])) by (le)
)

# Workload Dashboard — Outbound Traffic by Destination
sum(rate(istio_requests_total{
  reporter="source",
  source_workload="$workload"
}[5m])) by (destination_service_name, response_code)

# Control Plane — xDS Push Time
histogram_quantile(0.99,
  sum(rate(pilot_xds_push_time_bucket[5m])) by (le, type)
)

# Control Plane — Active Proxy Connections
sum(pilot_xds_pushes{type="cds"}) by (type)

# Data Plane — Proxy CPU Usage
sum(rate(container_cpu_usage_seconds_total{
  container="istio-proxy"
}[5m])) by (pod)

# Data Plane — Proxy Memory
sum(container_memory_working_set_bytes{
  container="istio-proxy"
}) by (pod)
```

---

## 5.6 Observability Best Practices

### Sampling Strategy

| Environment | Sampling Rate | Rationale |
|-------------|--------------|-----------|
| Development | 100% | Full visibility for debugging |
| Staging | 50% | Near-production visibility |
| Production | 1-10% | Balance between visibility and overhead |
| Incident Debug | 100% (temporary) | Full visibility during incidents |

### Metric Cardinality Management

```yaml
# Reduce cardinality by dropping unused labels
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: reduce-cardinality
  namespace: istio-system
spec:
  metrics:
    - providers:
        - name: prometheus
      overrides:
        - match:
            metric: REQUEST_COUNT
          tagOverrides:
            request_protocol:
              operation: REMOVE
            source_principal:
              operation: REMOVE
            destination_principal:
              operation: REMOVE
```

### Monitoring the Mesh Itself

| What to Monitor | Metric | Alert Threshold |
|-----------------|--------|-----------------|
| istiod health | `pilot_healthy` | `== 0` |
| xDS push errors | `pilot_xds_push_errors` | `> 0 for 5m` |
| xDS push latency | `pilot_xds_push_time` P99 | `> 10s` |
| Proxy CPU | container CPU for `istio-proxy` | `> 1 core sustained` |
| Proxy memory | container memory for `istio-proxy` | `> 512Mi` |
| Certificate expiry | `citadel_server_root_cert_expiry_seconds` | `< 30 days` |
| Config validation errors | `galley_validation_failed` | `> 0` |
| Sidecar injection failures | `sidecar_injection_failure_total` | `> 0` |

---

*Next: [Part 6 — Operations and Advanced Patterns](06-operations.md)*
