# Part 5: Monitoring and Security

---

## 5.1 Monitor Types

### Monitor Type Matrix

| Monitor Type | Data Source | Use Case | Example |
|-------------|-----------|----------|---------|
| **Metric** | Infrastructure/custom metrics | Threshold alerting | CPU > 80% for 5m |
| **Log** | Indexed logs | Error rate spikes | Error count > 100/5m |
| **APM** | Traces and spans | Service latency | P99 > 500ms |
| **Composite** | Other monitors | Multi-condition alerts | High CPU AND high errors |
| **Anomaly** | Metrics with history | Deviation from pattern | Traffic 3σ below normal |
| **Forecast** | Metrics with history | Predictive alerting | Disk full in 7 days |
| **Outlier** | Grouped metrics | One host behaving differently | 1 of 10 pods slow |
| **Process** | Process agent | Process health | Process not running |
| **Network** | NPM data | Connectivity issues | Retransmit rate > 5% |
| **Event** | Datadog events | Infrastructure events | K8s pod restart |
| **SLO** | SLO burn rate | Error budget alerts | Error budget < 20% remaining |
| **CI** | CI Visibility | Pipeline failures | Build failure rate > 30% |

### Metric Monitor Configuration

```json
{
  "name": "High Error Rate — API Service",
  "type": "query alert",
  "query": "sum(last_5m):sum:http.requests{service:api-service,status:5xx}.as_count() / sum:http.requests{service:api-service}.as_count() * 100 > 5",
  "message": "{{#is_alert}}\n🔴 Error rate is {{value}}% for api-service in {{env.name}}\n\nDashboard: https://app.datadoghq.com/dashboard/abc-123\nRunbook: https://wiki.example.com/runbooks/high-error-rate\n\n@slack-platform-alerts @pagerduty-platform-oncall\n{{/is_alert}}\n\n{{#is_recovery}}\n✅ Error rate recovered to {{value}}%\n@slack-platform-alerts\n{{/is_recovery}}",
  "tags": ["service:api-service", "env:production", "team:platform"],
  "options": {
    "thresholds": {
      "critical": 5,
      "warning": 2,
      "critical_recovery": 3,
      "warning_recovery": 1
    },
    "notify_no_data": true,
    "no_data_timeframe": 10,
    "renotify_interval": 60,
    "renotify_occurrences": 3,
    "evaluation_delay": 60,
    "new_group_delay": 60,
    "include_tags": true,
    "require_full_window": false
  }
}
```

### Anomaly Detection Monitor

```json
{
  "name": "Anomalous Request Rate — {{service.name}}",
  "type": "query alert",
  "query": "avg(last_4h):anomalies(avg:http.requests{env:production} by {service}, 'agile', 3, direction='below', interval=60, alert_window='last_30m', count_default_zero='true') >= 1",
  "message": "Request rate for {{service.name}} is anomalously low.\nThis could indicate:\n- Upstream routing issue\n- DNS failure\n- Load balancer misconfiguration\n\n@slack-platform-alerts",
  "options": {
    "threshold_windows": {
      "trigger_window": "last_30m",
      "recovery_window": "last_30m"
    }
  }
}
```

### Forecast Monitor

```json
{
  "name": "Disk Space Forecast — {{host.name}}",
  "type": "query alert",
  "query": "max(next_7d):forecast(avg:system.disk.in_use{env:production} by {host}, 'linear', 1, interval='120m', history='2w', model='reactive') > 90",
  "message": "Disk usage on {{host.name}} is predicted to exceed 90% within 7 days.\nCurrent: {{value}}%\n\n@slack-infra-alerts"
}
```

---

## 5.2 SLO Configuration

### SLO Types

| Type | Metric | Example |
|------|--------|---------|
| **Metric-based** | Any Datadog metric | `(good_requests / total_requests) >= 99.9%` |
| **Monitor-based** | Existing monitor uptime | Monitor OK time >= 99.95% |
| **Time Slice** | Percentage of good time slices | 99% of 5-min windows meet target |

### SLO Definition (Terraform)

```hcl
# Availability SLO
resource "datadog_service_level_objective" "api_availability" {
  name        = "API Service Availability"
  type        = "metric"
  description = "99.9% of requests should succeed"
  
  query {
    numerator   = "sum:http.requests{service:api-service,!status:5xx}.as_count()"
    denominator = "sum:http.requests{service:api-service}.as_count()"
  }
  
  thresholds {
    timeframe = "30d"
    target    = 99.9
    warning   = 99.95
  }
  
  thresholds {
    timeframe = "7d"
    target    = 99.9
    warning   = 99.95
  }
  
  tags = ["service:api-service", "env:production", "team:platform"]
}

# Latency SLO
resource "datadog_service_level_objective" "api_latency" {
  name = "API Service Latency"
  type = "metric"
  
  query {
    numerator   = "sum:trace.http.request.duration.by_service.p99{service:api-service,resource_name:GET_/api/v1/users}.as_count().rollup(count, 60)"
    denominator = "sum:trace.http.request.duration.by_service.p99{service:api-service}.as_count().rollup(count, 60)"
  }
  
  thresholds {
    timeframe = "30d"
    target    = 99.0
  }
  
  tags = ["service:api-service", "tier:latency"]
}
```

### Error Budget Alerting

```json
{
  "name": "SLO Burn Rate Alert — API Availability",
  "type": "slo alert",
  "query": "error_budget(\"slo-id-here\").over(\"7d\").as(\"error_budget_remaining\") < 50",
  "message": "⚠️ API availability SLO has consumed over 50% of its 30-day error budget in 7 days.\n\nRemaining budget: {{value}}%\nTarget: 99.9%\n\nThis burn rate will exhaust the budget before the window ends.\n\n@pagerduty-platform-oncall @slack-slo-alerts",
  "options": {
    "thresholds": {
      "critical": 25,
      "warning": 50
    }
  }
}
```

---

## 5.3 Synthetic Monitoring

### API Test

```json
{
  "name": "API Health Check — Production",
  "type": "api",
  "subtype": "http",
  "config": {
    "request": {
      "method": "GET",
      "url": "https://api.example.com/health",
      "headers": {
        "Authorization": "Bearer {{SYNTHETIC_API_TOKEN}}"
      },
      "timeout": 10
    },
    "assertions": [
      { "type": "statusCode", "operator": "is", "target": 200 },
      { "type": "responseTime", "operator": "lessThan", "target": 2000 },
      { "type": "body", "operator": "contains", "target": "\"status\":\"healthy\"" },
      { "type": "header", "property": "content-type", "operator": "contains", "target": "application/json" }
    ]
  },
  "locations": ["aws:us-east-1", "aws:eu-west-1", "aws:ap-southeast-1"],
  "options": {
    "tick_every": 60,
    "min_failure_duration": 120,
    "min_location_failed": 2,
    "retry": { "count": 2, "interval": 500 }
  },
  "tags": ["service:api", "env:production", "team:platform"]
}
```

### Browser Test

```json
{
  "name": "User Login Flow — Production",
  "type": "browser",
  "config": {
    "request": {
      "url": "https://app.example.com/login"
    },
    "variables": [
      { "name": "TEST_USER", "type": "global", "id": "global-var-id" }
    ]
  },
  "steps": [
    {
      "type": "typeText",
      "params": { "element": "#email", "value": "{{ TEST_USER }}" }
    },
    {
      "type": "typeText",
      "params": { "element": "#password", "value": "{{ TEST_PASSWORD }}" }
    },
    {
      "type": "click",
      "params": { "element": "#login-button" }
    },
    {
      "type": "assertElementPresent",
      "params": { "element": "#dashboard", "timeout": 10000 }
    },
    {
      "type": "assertPageTitle",
      "params": { "expected": "Dashboard" }
    }
  ],
  "locations": ["aws:us-east-1"],
  "options": { "tick_every": 300 }
}
```

### Private Locations

```yaml
# Docker-based private location runner
# For testing internal endpoints not reachable from Datadog cloud
docker run -d \
  --name datadog-synthetics-worker \
  -e DATADOG_API_KEY=$DD_API_KEY \
  -e DATADOG_APP_KEY=$DD_APP_KEY \
  -e DATADOG_SITE=datadoghq.com \
  -e DATADOG_SYNTHETICS_WORKER_PRIVATE_LOCATION_ID=$LOCATION_ID \
  datadog/synthetics-private-location-worker:latest
```

---

## 5.4 Cloud Security

### CSPM (Cloud Security Posture Management)

| Check Category | Examples | Framework Mapping |
|---------------|----------|------------------|
| **Identity** | MFA not enabled, overly permissive policies | CIS, SOC 2, NIST |
| **Storage** | Public S3 buckets, unencrypted volumes | CIS, PCI DSS |
| **Network** | Open security groups, no VPC flow logs | CIS, NIST |
| **Logging** | CloudTrail disabled, no access logging | SOC 2, HIPAA |
| **Encryption** | Unencrypted RDS, missing KMS rotation | PCI DSS, HIPAA |
| **Kubernetes** | Privileged pods, no network policies | CIS K8s Benchmark |

### CWS (Cloud Workload Security)

```yaml
# CWS Agent rules — detect runtime threats

# Detect reverse shell
- id: reverse_shell
  expression: >
    exec.file.name in ["bash", "sh", "zsh", "dash"] &&
    exec.args_flags in ["i"] &&
    network.destination.port in [4444, 5555, 8888]
  message: "Reverse shell detected on {{@host}}"
  tags:
    - "technique:T1059"
    - "tactic:execution"

# Detect crypto mining
- id: crypto_miner
  expression: >
    exec.file.name in ["xmrig", "minerd", "cpuminer"] ||
    exec.args matches "*stratum+tcp*" ||
    exec.args matches "*--coin*"
  message: "Crypto miner detected: {{@exec.file.name}} on {{@host}}"
  tags:
    - "technique:T1496"
    - "tactic:impact"

# Container drift detection
- id: container_drift
  expression: >
    exec.file.path not in exec.container.image.files &&
    exec.file.name not in ["sh", "bash"]
  message: "New executable not in original image: {{@exec.file.path}}"
```

### ASM (Application Security Management)

| Feature | Detection | Response |
|---------|-----------|----------|
| **WAF** | SQL injection, XSS, path traversal | Block / Monitor |
| **Threat Management** | Attack attempts per IP | Auto-block IPs |
| **Software Composition** | Vulnerable libraries in traces | Alert + CVE details |
| **Code Security** | IAST-like detection in traces | Alert + code location |
| **API Security** | Shadow APIs, sensitive data exposure | Catalog + alert |

---

## 5.5 Workflows (Automation)

### Workflow Examples

```yaml
# Auto-remediate: Scale up on high CPU
Trigger: Monitor "High CPU on ECS Service" enters ALERT
Steps:
  1. Get current task count via AWS API
  2. If count < max_capacity:
     - Call AWS ECS UpdateService (desired_count + 2)
     - Post Slack message: "Auto-scaled {{service}} from {{old}} to {{new}} tasks"
  3. If count >= max_capacity:
     - Page oncall: "Service at max capacity, manual intervention needed"
     - Create Jira ticket

# Security response: Quarantine compromised host
Trigger: CWS signal with severity >= HIGH
Steps:
  1. Get host details from Datadog
  2. Isolate host via CrowdStrike API (contain)
  3. Create PagerDuty incident
  4. Snapshot host (AWS API: create-snapshot)
  5. Send Slack notification with forensic links

# SLO breach response
Trigger: SLO burn rate alert enters WARNING
Steps:
  1. Query recent deployments from CI Visibility
  2. If deployment in last 2h:
     - Post to Slack with deployment details
     - Suggest rollback with deployment link
  3. Gather top errors from APM
  4. Create incident with auto-populated context
```

---

## 5.6 Cost Optimization

### Pricing Components

| Component | Pricing Model | Optimization Strategy |
|-----------|-------------|----------------------|
| **Infrastructure** | Per host/month | Use containers (5 container hosts = 1 host) |
| **APM** | Per host + ingested spans | Use head-based sampling, ingestion controls |
| **Logs** | Per ingested GB + indexed GB | Archive all, index selectively |
| **Custom Metrics** | Per unique metric | Reduce cardinality, aggregate |
| **Synthetics** | Per 10K test runs | Optimize check frequency |
| **RUM** | Per 1K sessions | Sample non-critical pages |

### Cost Reduction Techniques

| Technique | Savings | Effort |
|-----------|---------|--------|
| Log exclusion filters | 30-70% on log indexing | Low |
| APM ingestion controls | 40-60% on trace ingestion | Medium |
| Custom metric aggregation | 20-50% on custom metrics | Medium |
| Tag cardinality reduction | 10-30% on metrics | Low |
| Container-based monitoring | 5x host density improvement | High |
| Committed use discounts | 20-30% overall | Low |

### Estimated Monthly Costs (Enterprise)

| Scale | Hosts | Log Volume | APM Hosts | Estimated Monthly |
|-------|-------|-----------|-----------|------------------|
| Small | 50 | 100 GB/day | 20 | $8K-15K |
| Medium | 200 | 500 GB/day | 100 | $30K-60K |
| Large | 1000 | 2 TB/day | 500 | $150K-300K |
| Enterprise | 5000+ | 10 TB/day | 2000+ | $500K-1M+ |

---

*This completes the Datadog Knowledge Base.*

*Return to [Index](00-index.md)*
