# Part 3: Data Sources and Querying

---

## 3.1 Prometheus Queries in Grafana

```promql
# Rate of requests per second
sum(rate(http_requests_total{namespace="$namespace"}[$__rate_interval])) by (service)

# Error rate percentage
sum(rate(http_requests_total{status=~"5.."}[$__rate_interval])) by (service)
/ sum(rate(http_requests_total[$__rate_interval])) by (service) * 100

# P99 latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{namespace="$namespace"}[$__rate_interval])) by (le, service))

# CPU usage per pod
sum(rate(container_cpu_usage_seconds_total{namespace="$namespace", container!=""}[$__rate_interval])) by (pod)

# Memory usage percentage
sum(container_memory_working_set_bytes{namespace="$namespace", container!=""}) by (pod)
/ sum(kube_pod_container_resource_limits{resource="memory", namespace="$namespace"}) by (pod) * 100

# Pod restart rate
sum(increase(kube_pod_container_status_restarts_total{namespace="$namespace"}[$__rate_interval])) by (pod) > 0

# Node disk utilization
1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
```

---

## 3.2 Loki Queries (LogQL) in Grafana

```logql
# All logs from namespace
{namespace="$namespace"}

# Error logs
{namespace="$namespace", app="$app"} |= "error"

# JSON parsing with filter
{namespace="$namespace"} | json | level="error" | status >= 500

# Log volume (for graph panels)
sum(count_over_time({namespace="$namespace"} |= "error" [$__interval])) by (app)

# Extract and aggregate latency from logs
{app="api"} | json | unwrap duration_ms | avg_over_time([$__interval]) by (endpoint)

# Top error messages
topk(10, sum(count_over_time({namespace="$namespace"} | json | level="error" [$__range])) by (msg))

# Logs with trace correlation
{app="$app"} | json | line_format "{{.timestamp}} [{{.level}}] {{.message}} trace={{.trace_id}}"
```

---

## 3.3 Elasticsearch Queries

```json
// Lucene query
status:500 AND service:api

// KQL (Kibana Query Language) — if enabled
response.status_code >= 500 and service.name: "api"
```

| Feature | Configuration |
|---------|--------------|
| **Index pattern** | `logs-*` or `[logs-]YYYY.MM.DD` |
| **Time field** | `@timestamp` |
| **Query type** | Lucene or KQL |
| **Metrics** | Count, Average, Sum, Min, Max, Percentiles, Unique Count |
| **Group by** | Terms, Date Histogram, Histogram, Filters |

---

## 3.4 CloudWatch Queries

```
# In Grafana CloudWatch data source
Namespace: AWS/ECS
Metric: CPUUtilization
Dimensions: ClusterName=$cluster, ServiceName=$service
Statistic: Average
Period: $__interval

# CloudWatch Logs Insights
fields @timestamp, @message
| filter @message like /ERROR/
| stats count(*) as errorCount by bin(5m)
| sort @timestamp desc
```

---

## 3.5 SQL Data Sources

```sql
-- PostgreSQL / MySQL
SELECT
  $__timeGroup(created_at, $__interval) AS time,
  count(*) as orders,
  sum(amount) as revenue
FROM orders
WHERE $__timeFilter(created_at)
  AND status = 'completed'
GROUP BY 1
ORDER BY 1

-- With variable
SELECT
  $__timeGroup(created_at, $__interval) AS time,
  count(*) as value,
  region as metric
FROM orders
WHERE $__timeFilter(created_at)
  AND region IN ($region)
GROUP BY 1, 3
ORDER BY 1
```

---

## 3.6 Mixed Data Sources

A single panel can query multiple data sources using the "Mixed" data source:

- Query A: Prometheus (error rate metric)
- Query B: Loki (log count of errors)
- Query C: Annotations from Elasticsearch (deploy events)

This enables correlation across pillars within a single view.

---

## 3.7 Data Source Correlations

Link between data sources for seamless investigation:

```yaml
# Loki → Tempo (trace correlation)
datasource: Loki
derivedFields:
  - name: TraceID
    matcherRegex: '"trace_id":"(\w+)"'
    url: '$${__value.raw}'
    datasourceUid: tempo-uid

# Prometheus → Loki (exemplars)
datasource: Prometheus
exemplarTraceIdDestinations:
  - name: trace_id
    datasourceUid: tempo-uid
```

---

*Next: [Part 4 — Alerting](04-alerting.md)*
