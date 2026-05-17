# Part 11: Observability and ITSI

---

## 11.1 IT Service Intelligence (ITSI) Overview

ITSI is Splunk's premium application for **service-level monitoring** and **IT operations analytics**. It provides a business-service-centric view of IT health using KPIs, service trees, and predictive analytics.

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Service** | A business or IT service (e.g., "Payment Processing", "Email Service") |
| **KPI** | Key Performance Indicator — a measurable metric tied to a service (e.g., response time, error rate, throughput) |
| **Entity** | A specific infrastructure component (server, container, pod, database) |
| **Service Health Score** | Aggregated health of all KPIs for a service (0–100 scale) |
| **Glass Table** | Visual dashboard showing service topology and health |
| **Episode** | A group of related notable events in ITSI |
| **Threshold** | Static or adaptive boundary that determines KPI health state |

---

## 11.2 Service Modeling

### Service Hierarchy

```
Business Service: "E-Commerce Platform"
├── IT Service: "Web Frontend"
│   ├── KPI: Response Time (p95 < 500ms)
│   ├── KPI: Error Rate (< 1%)
│   └── KPI: Throughput (> 100 req/s)
├── IT Service: "Payment Gateway"
│   ├── KPI: Transaction Success Rate (> 99.5%)
│   ├── KPI: Processing Time (< 2s)
│   └── KPI: Queue Depth (< 1000)
├── IT Service: "Database Cluster"
│   ├── KPI: Query Latency (< 50ms)
│   ├── KPI: Replication Lag (< 1s)
│   └── KPI: Connection Pool Usage (< 80%)
└── IT Service: "CDN"
    ├── KPI: Cache Hit Rate (> 90%)
    └── KPI: Origin Fetch Time (< 200ms)
```

### Service Dependencies

```
                ┌──────────────────┐
                │  E-Commerce      │ Health: 85
                │  Platform        │
                └────────┬─────────┘
           ┌─────────────┼──────────────┐
           ▼             ▼              ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │Web       │  │Payment   │  │Database  │
    │Frontend  │  │Gateway   │  │Cluster   │ Health: 60 ⚠️
    │Health:92 │  │Health:88 │  │          │
    └──────────┘  └──────────┘  └──────────┘
```

When a dependent service degrades, the parent service health reflects the impact.

---

## 11.3 KPI Configuration

### KPI Definition

```
KPI: "Web Response Time P95"
├── Base Search: index=web sourcetype=apache:access | stats perc95(response_time) AS p95_rt by host
├── Entity Split: by host
├── Aggregate: avg(p95_rt) across all entities
├── Thresholds:
│   ├── Normal:   0–200 ms   (green)
│   ├── Low:      200–500 ms (yellow)
│   ├── Medium:   500–1000 ms (orange)
│   ├── High:     1000–5000 ms (red)
│   └── Critical: > 5000 ms  (purple)
└── Weight: 30 (contributes 30% to service health score)
```

### KPI Base Search SPL

```spl
# Response time KPI
index=web sourcetype=apache:access
| stats perc95(response_time) AS p95_rt, avg(response_time) AS avg_rt, count AS requests by host
| eval p95_rt = round(p95_rt, 0)

# Error rate KPI
index=web sourcetype=apache:access
| stats count(eval(status>=500)) AS errors, count AS total by host
| eval error_rate = round(errors/total*100, 2)

# Throughput KPI
index=web sourcetype=apache:access
| timechart span=1m count AS requests by host
| eval rps = requests / 60
```

### Adaptive Thresholds

Instead of static thresholds, ITSI can learn normal patterns and alert on deviations:

- **Standard Deviation**: Alert when value exceeds N standard deviations from mean.
- **Percentile-Based**: Alert when value exceeds the Nth percentile of historical data.
- **Time-Based Patterns**: Account for time-of-day and day-of-week patterns.

---

## 11.4 Glass Tables

Glass Tables are visual service health dashboards with drag-and-drop widgets.

### Widget Types

| Widget | Purpose |
|--------|---------|
| **Service Health** | Shows service health score with color |
| **KPI Single Value** | Displays a single KPI value |
| **KPI Sparkline** | Mini time-series chart for a KPI |
| **KPI Comparison** | Compare KPI to threshold |
| **Icon** | Static or dynamic icon (changes color by health) |
| **Text** | Labels and descriptions |
| **Shape** | Rectangles, circles for layout |
| **Image** | Background images, network diagrams |

---

## 11.5 Notable Events and Episodes in ITSI

### ITSI vs ES Notable Events

| Feature | ES Notable | ITSI Episode |
|---------|-----------|-------------|
| **Source** | Correlation searches | KPI threshold violations |
| **Grouping** | Manual or by rule | Automatic episode grouping |
| **Focus** | Security incidents | Service health incidents |
| **Lifecycle** | Analyst-driven workflow | Policy-driven automation |

### Episode Policies

Episode policies define how ITSI groups and manages related notable events:

```
Policy: "Web Frontend Degradation"
├── Trigger: KPI "Response Time" > high threshold for 3+ consecutive checks
├── Group by: Service name
├── Breaking condition: KPI returns to normal for 5+ minutes
├── Severity: Highest severity of any grouped notable
└── Actions: Create PagerDuty incident, send Slack notification
```

---

## 11.6 Splunk Observability Cloud

### Components

| Component | Purpose | Telemetry Type |
|-----------|---------|---------------|
| **Infrastructure Monitoring (IM)** | Server, container, cloud resource monitoring | Metrics |
| **APM** | Application performance monitoring, distributed tracing | Traces |
| **RUM** | Real User Monitoring — browser/mobile performance | User sessions |
| **Synthetic Monitoring** | Proactive uptime and performance testing | Synthetic tests |
| **Log Observer Connect** | Correlation between logs and traces/metrics | Logs |
| **On-Call** | Incident response management | Alerts |

### Infrastructure Monitoring

```
┌──────────────────────────────────────────┐
│          Splunk Observability Cloud       │
│  ┌────────────────────────────────────┐  │
│  │    Infrastructure Monitoring       │  │
│  │  ┌──────┐ ┌──────┐ ┌──────┐      │  │
│  │  │ Host │ │ K8s  │ │ Cloud│      │  │
│  │  │Agents│ │Agents│ │Integ.│      │  │
│  │  └──┬───┘ └──┬───┘ └──┬───┘      │  │
│  │     └────────┼────────┘           │  │
│  │              ▼                    │  │
│  │     ┌──────────────┐             │  │
│  │     │ OTel Collector│             │  │
│  │     └──────┬───────┘             │  │
│  │            ▼                      │  │
│  │     Dashboards, Detectors,        │  │
│  │     Navigators                    │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

### APM — Distributed Tracing

```
User Request → API Gateway → Auth Service → Database
                    │
                    └──→ Product Service → Cache
                                    │
                                    └──→ Database
```

**Key APM Concepts:**

| Concept | Description |
|---------|-------------|
| **Trace** | Full journey of a request through all services |
| **Span** | A single operation within a trace (function call, DB query, HTTP request) |
| **Service Map** | Auto-discovered topology of service dependencies |
| **RED Metrics** | Rate, Errors, Duration — the three golden signals per service |
| **Tag Spotlight** | Automatic identification of tags correlated with errors or latency |

### OpenTelemetry Integration

Splunk is heavily invested in OpenTelemetry (OTel) as the standard for telemetry collection.

```yaml
# Splunk OTel Collector configuration (agent mode)
receivers:
  hostmetrics:
    collection_interval: 10s
    scrapers:
      cpu:
      disk:
      filesystem:
      memory:
      network:
      load:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 10s
  resourcedetection:
    detectors: [system, env, gcp, ec2]
  memory_limiter:
    check_interval: 5s
    limit_mib: 512

exporters:
  splunk_hec:
    token: "${SPLUNK_HEC_TOKEN}"
    endpoint: "https://ingest.signalfx.com/v1/log"
  signalfx:
    access_token: "${SPLUNK_ACCESS_TOKEN}"
    realm: us1
  sapm:
    access_token: "${SPLUNK_ACCESS_TOKEN}"
    endpoint: "https://ingest.us1.signalfx.com/v2/trace"

service:
  pipelines:
    metrics:
      receivers: [hostmetrics]
      processors: [batch, resourcedetection]
      exporters: [signalfx]
    traces:
      receivers: [otlp]
      processors: [batch, memory_limiter]
      exporters: [sapm]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [splunk_hec]
```

### RUM (Real User Monitoring)

```javascript
// Browser instrumentation
import { SplunkRum } from '@splunk/otel-web';

SplunkRum.init({
  realm: 'us1',
  rumAccessToken: '<RUM_TOKEN>',
  applicationName: 'my-web-app',
  version: '1.0.0',
  environment: 'production'
});
```

**Key RUM Metrics:**
- **LCP** (Largest Contentful Paint): How fast the main content loads
- **FID** (First Input Delay): How quickly the page responds to interaction
- **CLS** (Cumulative Layout Shift): Visual stability of the page
- **TTFB** (Time to First Byte): Server response time
- **JS Errors**: JavaScript errors captured from user sessions

---

## 11.7 ITSI vs Observability Cloud — When to Use Which

| Scenario | ITSI | Observability Cloud |
|----------|------|-------------------|
| **Business service health** | Best — service modeling, KPIs | Limited |
| **Log-based monitoring** | Strong — leverages Splunk platform | Log Observer Connect (limited) |
| **Cloud-native microservices** | Can work but complex | Best — built for this |
| **Distributed tracing** | Not supported | Best — full APM |
| **Real user monitoring** | Not supported | Best — RUM included |
| **Infrastructure metrics** | Via Splunk metrics index | Best — SignalFx heritage |
| **Existing Splunk investment** | Leverages existing data | Separate platform |
| **On-premises workloads** | Strong | Requires OTel Collector |
| **Cost model** | Splunk license-based | Host + trace volume based |

### Integration Pattern

```
On-Premises ──→ Splunk Enterprise + ITSI (service health, log analytics)
     │
     └──→ OTel Collector ──→ Splunk Observability Cloud (APM, metrics, RUM)
                                      │
                                      └──→ Log Observer Connect ──→ Splunk Cloud/Enterprise
```

---

*Next: [Part 12 — Splunk Cloud and Migration](12-splunk-cloud-and-migration.md)*
