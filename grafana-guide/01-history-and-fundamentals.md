# Part 1: History and Fundamentals

---

## 1.1 History

### Origins

Grafana was created by **Torkel Ödegaard** in late 2013 as a fork of Kibana 3. Ödegaard, a Swedish developer working at a company using Graphite for metrics, was frustrated that Kibana only supported Elasticsearch. He forked Kibana's frontend codebase and rewrote the backend to support Graphite as a data source. He named it Grafana — a portmanteau of "Graphite" and "Kibana."

The project resonated immediately. Within months, Prometheus support was added, and Grafana became the de facto visualization layer for the Prometheus ecosystem. When Kubernetes and cloud-native monitoring exploded in 2016-2018, Grafana rode the wave.

### Timeline

| Year | Event |
|------|-------|
| **2013** | Torkel Ödegaard forks Kibana 3, adds Graphite support. Grafana 1.0. |
| **2014** | Grafana 2.0 — Dashboard sharing, annotations, alerting preview. |
| **2015** | Grafana Labs (originally raintank) founded. Elasticsearch data source added. |
| **2016** | Grafana 3.0 — Plugin system, new panel types, mixed data sources. |
| **2017** | Grafana 4.0 — Alerting GA. CloudWatch, Azure Monitor data sources. |
| **2018** | Grafana 5.0 — Dashboard folders, permissions, provisioning. |
| **2019** | Grafana 6.0 — Explore mode, Loki integration. **Grafana Labs raises $24M Series A.** Loki and Tempo projects launched. |
| **2020** | Grafana 7.0 — Transformations, field overrides, new time series panel. Grafana Cloud launches. |
| **2021** | Grafana 8.0 — Unified alerting, Grafana Agent. **Series C: $220M, $3B valuation.** |
| **2022** | Grafana 9.0 — New navigation, public dashboards, Prometheus/Loki alerting unified. |
| **2023** | Grafana 10.0 — Subfolders, correlations, improved Explore. **Series D: $240M, $6B valuation.** |
| **2024** | Grafana 11.0 — Scenes (dynamic dashboards), improved alerting, Grafana Alloy (OpenTelemetry collector). |
| **2025** | Grafana continues as the dominant observability frontend. LGTM stack (Loki, Grafana, Tempo, Mimir) competes with Datadog/Splunk. |

### The LGTM Stack

Grafana Labs maintains a full observability stack:

| Component | Role | Competes With |
|-----------|------|--------------|
| **Grafana** | Visualization, dashboards, alerting | Datadog dashboards, Kibana |
| **Loki** | Log aggregation (label-indexed) | Elasticsearch, Splunk |
| **Tempo** | Distributed tracing (trace ID-based) | Jaeger, Zipkin, X-Ray |
| **Mimir** | Long-term Prometheus metrics storage | Thanos, Cortex, VictoriaMetrics |
| **Alloy** | Telemetry collector (OTEL-native) | OTel Collector, Datadog Agent |
| **Pyroscope** | Continuous profiling | Parca |
| **Beyla** | eBPF auto-instrumentation | Pixie, Tetragon |
| **OnCall** | Incident management | PagerDuty, OpsGenie |
| **k6** | Load testing | JMeter, Locust, Gatling |

---

## 1.2 Architecture

```
┌─────────────────────────────────────────────┐
│                  Grafana Server              │
│                                              │
│  ┌────────────┐  ┌───────────┐  ┌────────┐ │
│  │  Frontend   │  │  Alerting │  │ Auth   │ │
│  │  (React)    │  │  Engine   │  │ Module │ │
│  └──────┬──────┘  └─────┬─────┘  └────────┘ │
│         │               │                    │
│  ┌──────┴───────────────┴───────────────┐   │
│  │         Data Source Plugins           │   │
│  │  ┌────────┐ ┌─────┐ ┌────────────┐  │   │
│  │  │Promethe│ │Loki │ │Elasticsearch│  │   │
│  │  │us      │ │     │ │            │  │   │
│  │  └───┬────┘ └──┬──┘ └─────┬──────┘  │   │
│  └──────┼─────────┼──────────┼──────────┘   │
│         │         │          │               │
│  ┌──────┴─────────┴──────────┴───────────┐  │
│  │         Grafana Database               │  │
│  │  (SQLite / PostgreSQL / MySQL)         │  │
│  │  - Dashboard JSON, users, orgs,       │  │
│  │    alert rules, annotations            │  │
│  └────────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Data Sources

| Category | Data Sources |
|----------|-------------|
| **Time Series** | Prometheus, InfluxDB, Graphite, OpenTSDB, Mimir |
| **Logs** | Loki, Elasticsearch, CloudWatch Logs, Splunk |
| **Traces** | Tempo, Jaeger, Zipkin, X-Ray |
| **SQL** | PostgreSQL, MySQL, MSSQL, Oracle, Snowflake |
| **Cloud** | CloudWatch, Azure Monitor, Google Cloud Monitoring |
| **Other** | JSON API, CSV, Google Sheets, TestData |

### Installation

```bash
# Docker
docker run -d -p 3000:3000 --name grafana grafana/grafana-oss:latest

# Helm (Kubernetes)
helm install grafana grafana/grafana \
  --namespace monitoring --create-namespace \
  --set adminPassword='admin' \
  --set persistence.enabled=true \
  --set persistence.size=10Gi

# apt (Ubuntu/Debian)
sudo apt-get install -y apt-transport-https software-properties-common
sudo apt-get install grafana
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

Default: `http://localhost:3000` — admin/admin

---

## 1.3 Core Concepts

| Concept | Description |
|---------|-------------|
| **Dashboard** | Collection of panels arranged in rows/columns, with variables and time range |
| **Panel** | Single visualization (graph, table, stat, gauge, etc.) with a query |
| **Data Source** | Plugin that connects to a backend (Prometheus, Loki, etc.) |
| **Variable** | Template parameter (dropdown) that dynamically filters queries |
| **Alert Rule** | Condition that triggers notifications when met |
| **Organization** | Tenant isolation (separate dashboards, data sources, users) |
| **Folder** | Dashboard grouping with permission inheritance |
| **Annotation** | Event marker on graphs (deploy, incident, etc.) |
| **Playlist** | Auto-rotating set of dashboards (for wall displays) |
| **Snapshot** | Point-in-time dashboard capture (shareable without live data access) |

---

*Next: [Part 2 — Dashboards and Panels](02-dashboards-and-panels.md)*
