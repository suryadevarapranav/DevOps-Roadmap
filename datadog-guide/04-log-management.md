# Part 4: Log Management

---

## 4.1 Log Collection Architecture

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Application  │  │  Container    │  │  Cloud       │
│  Logs         │  │  Logs         │  │  Logs        │
│  (file/stdout)│  │  (Docker/K8s) │  │  (CloudWatch)│
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       └──────────┬───────┘                  │
                  │                          │
         ┌────────▼────────┐        ┌────────▼────────┐
         │  Datadog Agent  │        │  AWS/Azure/GCP  │
         │  (log collector)│        │  Integration    │
         └────────┬────────┘        └────────┬────────┘
                  │                           │
                  └─────────┬─────────────────┘
                            │
                   ┌────────▼────────┐
                   │  Datadog Log    │
                   │  Pipeline       │
                   │  (parse, enrich,│
                   │   filter, route)│
                   └────────┬────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
    ┌─────────▼───┐  ┌─────▼─────┐  ┌───▼──────────┐
    │  Live Tail  │  │  Indexed  │  │  Archived     │
    │  (real-time)│  │  (search) │  │  (S3/GCS/     │
    │             │  │           │  │   Azure Blob) │
    └─────────────┘  └───────────┘  └──────────────┘
```

### Agent Log Collection Configuration

```yaml
# datadog.yaml — main agent config
logs_enabled: true
logs_config:
  container_collect_all: true
  processing_rules:
    - type: exclude_at_match
      name: exclude_healthcheck
      pattern: "GET /health"

# conf.d/app.d/conf.yaml — application log collection
logs:
  - type: file
    path: /var/log/app/application.log
    service: api-service
    source: java
    sourcecategory: application
    tags:
      - env:production
      - team:platform
    log_processing_rules:
      - type: multi_line
        name: java_stack_trace
        pattern: '^\d{4}-\d{2}-\d{2}'
      - type: exclude_at_match
        name: exclude_debug
        pattern: "DEBUG"

  - type: journald
    path: /var/log/journal
    include_units:
      - docker.service
      - kubelet.service

  - type: tcp
    port: 10514
    service: syslog
    source: syslog
```

### Kubernetes Log Collection

```yaml
# Datadog Agent Helm values for K8s log collection
datadog:
  logs:
    enabled: true
    containerCollectAll: true
    containerCollectUsingFiles: true   # Use file-based collection (more reliable)
  
  env:
    - name: DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL
      value: "true"

# Pod annotations for log configuration
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ad.datadoghq.com/app.logs: |
      [{
        "source": "python",
        "service": "payment-service",
        "tags": ["env:production", "team:payments"],
        "log_processing_rules": [{
          "type": "multi_line",
          "name": "python_traceback",
          "pattern": "^Traceback|^\\s+"
        }]
      }]
```

---

## 4.2 Log Pipeline Processing

### Pipeline Processor Types

| Processor | Purpose | Example |
|-----------|---------|---------|
| **Grok Parser** | Extract structured fields from raw logs | Parse Apache access logs |
| **JSON Parser** | Parse JSON-formatted logs | Application structured logs |
| **Date Remapper** | Set log timestamp from a field | `@timestamp` → official timestamp |
| **Status Remapper** | Set log severity from a field | `level` → log status |
| **Service Remapper** | Set service name from a field | `app_name` → service |
| **Message Remapper** | Set message from a field | `msg` → log message |
| **Attribute Remapper** | Rename/retype attributes | `response_time` → `duration` |
| **Category Processor** | Classify logs by rules | Error categorization |
| **Arithmetic Processor** | Compute values | `request_time_ms / 1000` |
| **Geo-IP Parser** | Enrich IP with location | Client IP → country, city |
| **Lookup Table** | Enrich from reference data | Status code → description |
| **String Builder** | Create new attributes | Concatenate fields |
| **Trace ID Remapper** | Link logs to APM traces | `trace_id` → trace correlation |

### Grok Patterns

```
# Apache access log
%{clientip:network.client.ip} %{ident} %{auth} \[%{httpdate:timestamp}\] "%{word:http.method} %{notSpace:http.url} HTTP/%{number:http.version}" %{number:http.status_code} %{number:network.bytes_written}

# Java exception
%{date("yyyy-MM-dd HH:mm:ss.SSS"):timestamp} \[%{notSpace:thread}\] %{word:level}\s+%{notSpace:logger} - %{data:message}

# NGINX error log
%{date("yyyy/MM/dd HH:mm:ss"):timestamp} \[%{word:level}\] %{number:pid}#%{number:tid}: \*%{number:connection_id} %{data:message}

# Custom application log
\[%{date("ISO8601"):timestamp}\] \[%{word:level}\] \[%{notSpace:service}\] \[trace_id=%{notSpace:dd.trace_id}\] %{data:message}

# Kubernetes pod log
%{date("ISO8601"):timestamp} %{word:stream} %{word:logtag} %{data:message}
```

### Exclusion Filters (Cost Optimization)

```
# Exclude debug logs from indexing (still archived)
Pipeline: Production Application
  └── Exclusion Filter: "Exclude debug logs"
      Query: status:debug
      Retention: Excluded from indexing
      
# Exclude health check logs
Pipeline: Web Services
  └── Exclusion Filter: "Health checks"
      Query: @http.url:("/health" OR "/ready" OR "/live")
      
# Exclude repetitive noisy logs
Pipeline: Infrastructure  
  └── Exclusion Filter: "K8s event noise"
      Query: source:kubernetes @msg:"Successfully assigned*"
```

---

## 4.3 Log Analytics Queries

### Application Error Investigation

```
# Find all errors for a service in last hour
service:api-service status:error

# Error breakdown by exception type
service:api-service status:error
| group by @error.kind
| count()
| sort by count desc

# Trace errors to specific endpoints
service:api-service status:error @http.url:*
| group by @http.url, @http.status_code
| count()

# Correlate errors with deployments
service:api-service status:error @version:*
| timeseries count() by @version

# Find stack traces containing specific class
service:api-service *NullPointerException*
| sort by timestamp desc

# Error rate spike detection
service:api-service status:(error OR critical)
| timeseries count() / timeshift(count(), -1d) as ratio
```

### Security and Access Analysis

```
# Failed login attempts by IP
source:auth @action:login @outcome:failure
| group by @network.client.ip
| count() as failed_attempts
| filter failed_attempts > 10
| sort by failed_attempts desc

# Brute force detection — multiple users from same IP
source:auth @action:login @outcome:failure
| group by @network.client.ip
| count_unique(@usr.name) as unique_users
| filter unique_users > 5

# Privilege escalation
source:audit @action:role_change @role:admin
| sort by timestamp desc

# API key usage from unusual locations
source:api @auth.type:api_key
| geo_ip(@network.client.ip)
| group by @network.client.geo.country
| count()

# Suspicious user agent strings
source:nginx @http.useragent:(*curl* OR *wget* OR *python-requests* OR *sqlmap*)
| group by @http.useragent, @network.client.ip
| count()
```

### Kubernetes and Container Logs

```
# OOMKilled container logs
source:kubernetes kube_namespace:production @status:OOMKilled
| group by kube_container_name
| count()
| sort by count desc

# Pod restart reasons
source:kubernetes @event.reason:BackOff
| group by kube_namespace, pod_name
| count()

# Container crash loops
source:kubernetes @msg:*CrashLoopBackOff*
| group by pod_name, kube_namespace
| count() as crash_count
| filter crash_count > 3

# Slow database queries from app logs
service:* @db.statement:* @duration:>1000
| group by @db.statement
| avg(@duration) as avg_ms
| percentile(@duration, 0.95) as p95_ms
| count() as query_count
| sort by p95_ms desc

# Ingress controller errors
source:nginx-ingress status:(502 OR 503 OR 504)
| group by @http.url, @upstream_addr
| count()
| sort by count desc
```

### Business Metrics from Logs

```
# Orders per minute by region
service:order-service @action:order_placed
| timeseries count() by @region

# Revenue tracking from transaction logs
service:payment-service @action:payment_completed
| timeseries sum(@amount) by @currency

# User signup funnel
service:auth-service @action:(signup_started OR email_verified OR profile_completed)
| timeseries count() by @action

# API response time by endpoint
service:api-gateway @http.url:* @duration:*
| group by @http.url
| avg(@duration) as avg_ms
| percentile(@duration, 0.99) as p99_ms
| count() as requests
| filter requests > 100
| sort by p99_ms desc
```

---

## 4.4 Log-Based Metrics

```yaml
# Generate metrics from logs (reduce cost by not indexing)

# Count of errors per service
Metric Name: logs.error.count
Query: status:error
Group By: service, env
Metric Type: count

# Latency percentile from access logs
Metric Name: logs.request.duration
Query: source:nginx @http.status_code:* @duration:*
Value: @duration
Group By: @http.url, @http.method
Metric Type: distribution     # Enables percentile calculations

# Business KPI: orders per minute
Metric Name: logs.orders.count  
Query: service:order-service @action:order_placed
Group By: @region, @order_type
Metric Type: count

# Security: failed auth attempts
Metric Name: logs.auth.failures
Query: source:auth @outcome:failure
Group By: @network.client.ip, @usr.name
Metric Type: count
```

---

## 4.5 Archive and Rehydration

### Archive Configuration

| Storage | Use Case | Cost |
|---------|----------|------|
| AWS S3 | Primary archive for AWS workloads | $0.023/GB/month (Standard) |
| AWS S3 Glacier | Long-term compliance retention | $0.004/GB/month |
| Azure Blob | Primary archive for Azure workloads | $0.018/GB/month (Hot) |
| Google Cloud Storage | Primary archive for GCP workloads | $0.020/GB/month |

### Rehydration Process

```
1. Navigate to Logs > Configuration > Archives
2. Select archive and time range to rehydrate
3. Define rehydration query (optional — filter what to restore)
4. Set retention period for rehydrated logs (typically 15 days)
5. Rehydrated logs appear as a historical index
6. Query with: index:rehydrated-archive-name
```

---

## 4.6 Sensitive Data Scanning

```yaml
# Scanner rules for PII/sensitive data

# Credit card numbers
- name: credit_card_masking
  pattern: '\b(?:4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13})\b'
  action: hash      # Options: hash, partial_redact, redact
  
# Social Security Numbers
- name: ssn_redaction
  pattern: '\b\d{3}-\d{2}-\d{4}\b'
  action: redact
  replacement: "[REDACTED_SSN]"

# Email addresses
- name: email_partial_redact
  pattern: '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
  action: partial_redact
  
# API keys
- name: api_key_redaction
  pattern: '(?:api[_-]?key|apikey|token)["\s:=]+["\']?([a-zA-Z0-9_\-]{20,})'
  action: redact
```

---

*Next: [Part 5 — Monitoring and Security](05-monitoring-and-security.md)*
