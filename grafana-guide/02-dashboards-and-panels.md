# Part 2: Dashboards and Panels

---

## 2.1 Panel Types

| Panel | Best For | Data Shape |
|-------|----------|-----------|
| **Time series** | Metrics over time (default, most common) | Time series |
| **Stat** | Single big number with optional sparkline | Single value or time series |
| **Gauge** | Current value relative to min/max | Single value |
| **Bar gauge** | Multiple values as horizontal/vertical bars | Multiple series |
| **Table** | Tabular data, multi-column | Any |
| **Bar chart** | Categorical comparison | Labels + values |
| **Pie chart** | Proportional breakdown | Labels + values |
| **Heatmap** | Distribution over time (histogram buckets) | Histogram time series |
| **State timeline** | State changes over time (up/down/degraded) | Time series with discrete states |
| **Status history** | Colored grid of state over time per entity | Multiple time series |
| **Logs** | Log lines with search and context | Loki/Elasticsearch |
| **Traces** | Distributed trace visualization | Tempo/Jaeger |
| **Node graph** | Service dependency graphs | Graph data |
| **Geomap** | Geographic data on a map | Lat/lon coordinates |
| **Canvas** | Free-form layout (diagrams, floor plans) | Any |
| **Text** | Markdown documentation within dashboard | N/A |
| **Alert list** | Current firing alerts | Alert rules |

---

## 2.2 Variables (Template Variables)

```
Dashboard Settings → Variables → Add variable
```

### Variable Types

| Type | Description | Example |
|------|-------------|---------|
| **Query** | Populated from a data source query | `label_values(up, job)` |
| **Custom** | Static list of values | `production, staging, development` |
| **Constant** | Single hidden value | `my-cluster` |
| **Text box** | Free-text input | User types a regex |
| **Data source** | Select from configured data sources | Prometheus-1, Prometheus-2 |
| **Interval** | Time interval | `1m, 5m, 15m, 1h` |
| **Ad hoc** | Dynamic label filter (Prometheus/Loki) | Adds filters to all queries |

### Query Variable Examples (Prometheus)

```promql
# All namespaces
label_values(kube_namespace_labels, namespace)

# All pods in selected namespace
label_values(kube_pod_info{namespace="$namespace"}, pod)

# All nodes
label_values(kube_node_info, node)

# All jobs
label_values(up, job)

# Instance list for a job
label_values(up{job="$job"}, instance)
```

### Using Variables in Queries

```promql
# In panel queries
sum(rate(http_requests_total{namespace="$namespace", job="$job"}[5m])) by (pod)

# Multi-value: use regex match
sum(rate(http_requests_total{namespace=~"$namespace"}[5m])) by (namespace)

# With __auto interval
sum(rate(http_requests_total[$__rate_interval])) by (job)

# With custom interval variable
sum(rate(http_requests_total[${interval}])) by (job)
```

### Built-in Variables

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `$__from` | Dashboard start time (epoch ms) | `1710500000000` |
| `$__to` | Dashboard end time (epoch ms) | `1710503600000` |
| `$__interval` | Auto-calculated interval | `30s` |
| `$__rate_interval` | Recommended interval for rate() | `1m` |
| `$__timeFilter()` | Time filter for SQL | `time BETWEEN '2025-03-15' AND '2025-03-16'` |
| `${__from:date}` | Formatted start date | `2025-03-15T10:00:00Z` |
| `$__name` | Series name in legend | `web-pod-1` |

---

## 2.3 Transformations

Transformations modify query results before visualization.

| Transformation | Use Case |
|---------------|----------|
| **Merge** | Combine multiple queries into one table |
| **Organize fields** | Rename, reorder, hide columns |
| **Filter by name** | Include/exclude specific series |
| **Filter by value** | Filter rows by field values |
| **Group by** | Aggregate rows by a field |
| **Sort by** | Sort by a field |
| **Reduce** | Collapse time series to single values (last, avg, max) |
| **Join by field** | SQL-like join between queries |
| **Calculate field** | Add computed columns (math, binary operations) |
| **Rename by regex** | Regex-based series renaming |
| **Convert field type** | Change data types |
| **Extract fields** | Parse JSON/logfmt from a field |
| **Rows to fields** | Pivot rows into columns |

---

## 2.4 Dashboard as Code

### JSON Model

```json
{
  "dashboard": {
    "title": "My Dashboard",
    "uid": "my-dashboard-uid",
    "tags": ["production", "web"],
    "timezone": "utc",
    "refresh": "30s",
    "time": { "from": "now-6h", "to": "now" },
    "panels": [
      {
        "type": "timeseries",
        "title": "Request Rate",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
        "datasource": { "type": "prometheus", "uid": "prometheus-1" },
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{namespace=\"$namespace\"}[5m])) by (job)",
            "legendFormat": "{{job}}"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "reqps",
            "custom": { "drawStyle": "line", "fillOpacity": 10 }
          }
        }
      }
    ],
    "templating": {
      "list": [
        {
          "name": "namespace",
          "type": "query",
          "datasource": { "type": "prometheus", "uid": "prometheus-1" },
          "query": "label_values(kube_namespace_labels, namespace)",
          "multi": true,
          "includeAll": true,
          "refresh": 2
        }
      ]
    }
  }
}
```

### Provisioning (File-Based)

```yaml
# /etc/grafana/provisioning/dashboards/default.yml
apiVersion: 1
providers:
  - name: default
    orgId: 1
    folder: 'Kubernetes'
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: true

# /etc/grafana/provisioning/datasources/prometheus.yml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus.monitoring.svc:9090
    isDefault: true
    jsonData:
      httpMethod: POST
      timeInterval: '15s'

  - name: Loki
    type: loki
    access: proxy
    url: http://loki.monitoring.svc:3100
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"trace_id":"(\w+)"'
          url: '$${__value.raw}'
          datasourceUid: tempo
```

### Terraform Provider

```hcl
resource "grafana_dashboard" "web" {
  config_json = file("dashboards/web.json")
  folder      = grafana_folder.production.id
}

resource "grafana_data_source" "prometheus" {
  type = "prometheus"
  name = "Prometheus"
  url  = "http://prometheus.monitoring.svc:9090"
  
  json_data_encoded = jsonencode({
    httpMethod   = "POST"
    timeInterval = "15s"
  })
}

resource "grafana_folder" "production" {
  title = "Production"
}

resource "grafana_alert_rule" "high_error_rate" {
  name      = "High Error Rate"
  folder_uid = grafana_folder.production.uid
  rule_group = "critical"
  org_id     = 1
  
  condition = "C"
  for       = "5m"
  
  data {
    ref_id = "A"
    relative_time_range {
      from = 600
      to   = 0
    }
    datasource_uid = grafana_data_source.prometheus.uid
    model = jsonencode({
      expr = "sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m]))"
    })
  }
  
  data {
    ref_id = "C"
    relative_time_range {
      from = 0
      to   = 0
    }
    datasource_uid = "__expr__"
    model = jsonencode({
      type       = "threshold"
      expression = "A"
      conditions = [{
        evaluator = { type = "gt", params = [0.05] }
      }]
    })
  }
}
```

---

## 2.5 Dashboard Best Practices

1. **Top row**: Key metrics as Stat panels (error rate, p99 latency, throughput, availability).
2. **Use variables** for namespace, service, environment — one dashboard serves many contexts.
3. **RED method per service**: Rate, Errors, Duration in consistent panel layout.
4. **Link to Explore**: "Explore" link on time series panels for ad-hoc investigation.
5. **Annotations**: Mark deploys, incidents, config changes on all dashboards.
6. **Version control**: Store dashboard JSON in Git, provision via CI/CD.
7. **Don't overcrowd**: Max 15-20 panels per dashboard. Use linking for drill-down.
8. **Consistent units**: Always set units (reqps, bytes, seconds, percent).

---

*Next: [Part 3 — Data Sources and Querying](03-data-sources.md)*
