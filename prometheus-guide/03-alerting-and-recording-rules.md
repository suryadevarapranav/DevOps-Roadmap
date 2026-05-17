# Part 3: Alerting and Recording Rules

## Table of Contents
1. [Recording Rules](#recording-rules)
2. [Alerting Rules](#alerting-rules)
3. [Alertmanager Architecture](#alertmanager-architecture)
4. [Routing and Grouping](#routing-and-grouping)
5. [Inhibition and Silences](#inhibition-and-silences)
6. [Notification Receivers](#notification-receivers)
7. [Alert Fatigue Reduction](#alert-fatigue-reduction)
8. [SLO-Based Alerting](#slo-based-alerting)
9. [Complete Examples](#complete-examples)

---

## Recording Rules

Recording rules pre-compute expensive queries and store results as new time series. Critical for performance at scale.

### Why Recording Rules?

**Benefits:**
1. **Performance** - Complex queries computed once, not on every dashboard load
2. **Consistency** - Same calculation used across dashboards and alerts
3. **Historical Data** - Aggregated data available for long retention periods
4. **Lower Query Load** - Reduces Prometheus server burden

**Use Cases:**
- Expensive aggregations used in multiple places
- High-cardinality metrics need aggregation
- Long-term trend analysis requires pre-aggregated data
- Alert queries need fast evaluation

### Basic Structure

```yaml
groups:
  - name: example_recording_rules
    interval: 30s  # Evaluation interval (default: global.evaluation_interval)
    rules:
      - record: metric:aggregation:rate_interval
        expr: |
          sum(rate(http_requests_total[5m])) by (job)
        labels:
          team: platform
```

**Fields:**
- `record` - Name of new metric to create
- `expr` - PromQL expression to evaluate
- `labels` - Additional labels to add (optional)

### Naming Conventions

Following conventions ensures maintainability and clarity.

**Format:**
```
level:metric:operations
```

**Levels (aggregation level):**
- `job:` - Aggregated to job level
- `instance:` - Per instance
- `cluster:` - Whole cluster
- Custom levels: `node:`, `pod:`, `namespace:`

**Examples:**
```yaml
# Job-level aggregation
- record: job:http_requests:rate5m
  expr: sum by (job) (rate(http_requests_total[5m]))

# Instance-level CPU
- record: instance:node_cpu:utilization
  expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Cluster-wide error rate
- record: cluster:http_errors:ratio
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[5m]))
    /
    sum(rate(http_requests_total[5m]))
```

### Multi-Level Aggregation

Build hierarchical recording rules for different granularities.

```yaml
groups:
  - name: http_requests_aggregation
    interval: 30s
    rules:
      # Level 1: Instance-level
      - record: instance:http_requests:rate5m
        expr: sum by (instance, job) (rate(http_requests_total[5m]))
      
      # Level 2: Job-level (uses Level 1)
      - record: job:http_requests:rate5m
        expr: sum by (job) (instance:http_requests:rate5m)
      
      # Level 3: Cluster-level (uses Level 2)
      - record: cluster:http_requests:rate5m
        expr: sum(job:http_requests:rate5m)
```

**Advantages:**
- Each level can be queried independently
- Efficient storage (each level pre-computed)
- Consistent aggregation semantics

### Common Recording Rule Patterns

#### 1. Request Rate by Dimension

```yaml
groups:
  - name: request_rates
    interval: 30s
    rules:
      # Total requests per second
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      
      # Requests per method
      - record: job_method:http_requests:rate5m
        expr: sum by (job, method) (rate(http_requests_total[5m]))
      
      # Requests per endpoint
      - record: job_endpoint:http_requests:rate5m
        expr: sum by (job, endpoint) (rate(http_requests_total[5m]))
```

#### 2. Error Rates

```yaml
groups:
  - name: error_rates
    interval: 30s
    rules:
      # 5xx error rate
      - record: job:http_errors_5xx:rate5m
        expr: sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
      
      # 4xx error rate
      - record: job:http_errors_4xx:rate5m
        expr: sum by (job) (rate(http_requests_total{status=~"4.."}[5m]))
      
      # Total error ratio
      - record: job:http_errors:ratio
        expr: |
          sum by (job) (rate(http_requests_total{status=~"[45].."}[5m]))
          /
          sum by (job) (rate(http_requests_total[5m]))
```

#### 3. Latency Percentiles

```yaml
groups:
  - name: latency_percentiles
    interval: 30s
    rules:
      # P50 latency
      - record: job:http_request_duration:p50
        expr: |
          histogram_quantile(
            0.5,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
      
      # P95 latency
      - record: job:http_request_duration:p95
        expr: |
          histogram_quantile(
            0.95,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
      
      # P99 latency
      - record: job:http_request_duration:p99
        expr: |
          histogram_quantile(
            0.99,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
```

#### 4. Resource Utilization

```yaml
groups:
  - name: resource_utilization
    interval: 30s
    rules:
      # CPU utilization per instance
      - record: instance:node_cpu:utilization
        expr: |
          100 - (
            avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
          )
      
      # Memory utilization per instance
      - record: instance:node_memory:utilization
        expr: |
          (
            node_memory_total_bytes - node_memory_available_bytes
          )
          /
          node_memory_total_bytes * 100
      
      # Disk utilization per instance and mountpoint
      - record: instance_mountpoint:node_disk:utilization
        expr: |
          (
            node_filesystem_size_bytes - node_filesystem_avail_bytes
          )
          /
          node_filesystem_size_bytes * 100
```

#### 5. Aggregated Kubernetes Metrics

```yaml
groups:
  - name: kubernetes_aggregations
    interval: 30s
    rules:
      # Container CPU usage per pod
      - record: pod:container_cpu:usage_rate
        expr: |
          sum by (namespace, pod) (
            rate(container_cpu_usage_seconds_total{container!=""}[5m])
          )
      
      # Container memory usage per pod
      - record: pod:container_memory:usage_bytes
        expr: |
          sum by (namespace, pod) (
            container_memory_working_set_bytes{container!=""}
          )
      
      # Namespace resource usage
      - record: namespace:container_cpu:usage_rate
        expr: sum by (namespace) (pod:container_cpu:usage_rate)
      
      - record: namespace:container_memory:usage_bytes
        expr: sum by (namespace) (pod:container_memory:usage_bytes)
```

### Best Practices

**1. Keep Recording Rules Simple**
```yaml
# GOOD - Single aggregation
- record: job:http_requests:rate5m
  expr: sum by (job) (rate(http_requests_total[5m]))

# BAD - Multiple operations (split into separate rules)
- record: job:http_complex:calculation
  expr: |
    (sum by (job) (rate(http_requests_total[5m])) > 10)
    / on (job)
    (sum by (job) (rate(http_errors_total[5m])) + 1)
```

**2. Use Consistent Time Ranges**
```yaml
# GOOD - Consistent 5m range
- record: job:http_requests:rate5m
  expr: sum by (job) (rate(http_requests_total[5m]))

- record: job:http_errors:rate5m
  expr: sum by (job) (rate(http_errors_total[5m]))

# BAD - Inconsistent ranges makes comparison invalid
- record: job:http_requests:rate5m
  expr: sum by (job) (rate(http_requests_total[5m]))

- record: job:http_errors:rate10m
  expr: sum by (job) (rate(http_errors_total[10m]))
```

**3. Document Complex Rules**
```yaml
groups:
  - name: slo_calculations
    interval: 30s
    rules:
      # SLO: 99.9% availability over 30 days
      # Error budget: 0.1% = 43.2 minutes downtime/month
      - record: job:slo_errors_budget:ratio
        expr: |
          1 - (
            sum by (job) (rate(http_requests_total{status=~"5.."}[30d]))
            /
            sum by (job) (rate(http_requests_total[30d]))
          )
        labels:
          slo_target: "99.9"
```

**4. Avoid High-Cardinality Labels in Recording Rules**
```yaml
# BAD - user_id creates millions of series
- record: user:http_requests:rate5m
  expr: sum by (user_id) (rate(http_requests_total[5m]))

# GOOD - aggregate to user_tier
- record: tier:http_requests:rate5m
  expr: sum by (user_tier) (rate(http_requests_total[5m]))
```

**5. Test Recording Rules**

Use `promtool` to validate:
```bash
# Check syntax
promtool check rules recording_rules.yml

# Test evaluation
promtool test rules recording_rules_test.yml
```

Example test file:
```yaml
# recording_rules_test.yml
rule_files:
  - recording_rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="api", instance="i1"}'
        values: '0+10x10'  # 0, 10, 20, 30...
      - series: 'http_requests_total{job="api", instance="i2"}'
        values: '0+20x10'  # 0, 20, 40, 60...
    
    promql_expr_test:
      - expr: job:http_requests:rate5m{job="api"}
        eval_time: 5m
        exp_samples:
          - labels: 'job:http_requests:rate5m{job="api"}'
            value: 0.5  # (30+60)/(5*60) = 0.5
```

---

## Alerting Rules

Alerting rules evaluate PromQL expressions and fire alerts when conditions are met.

### Basic Structure

```yaml
groups:
  - name: example_alerts
    interval: 30s
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
          /
          sum(rate(http_requests_total[5m])) by (job)
          > 0.05
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High error rate on {{ $labels.job }}"
          description: "Error rate is {{ $value | humanizePercentage }} on {{ $labels.job }}"
          runbook_url: "https://wiki.example.com/runbooks/high-error-rate"
```

**Fields:**
- `alert` - Alert name (must be unique within group)
- `expr` - PromQL expression (alert fires when true)
- `for` - Duration expression must be true before firing
- `labels` - Labels added to alert (used for routing)
- `annotations` - Human-readable information (not for routing)

### Alert States

Alerts transition through three states:

```
Inactive → Pending → Firing
```

**Inactive:**
- Expression evaluates to false
- No alert exists

**Pending:**
- Expression is true but hasn't met `for` duration
- Visible in Prometheus UI with "pending" state
- Not sent to Alertmanager

**Firing:**
- Expression true for longer than `for` duration
- Sent to Alertmanager
- Continues firing until expression becomes false

**Example Timeline:**
```
Time  Expression  State      Action
0:00  false       Inactive   -
0:01  true        Pending    Start timer
0:02  true        Pending    Continue waiting
0:05  true        Pending    Continue waiting (for: 5m not reached)
0:06  true        Firing     Send to Alertmanager
0:10  true        Firing     Continue firing
0:15  false       Inactive   Alert resolved, notify Alertmanager
```

### The `for` Duration

Critical parameter that prevents alert flapping.

**Purpose:**
- Suppress transient issues (brief spikes)
- Require sustained problems before alerting
- Reduce noise and alert fatigue

**Choosing Duration:**

```yaml
# Immediate alert (no grace period)
- alert: ServiceDown
  expr: up{job="critical-service"} == 0
  for: 0s  # Fire immediately (default if omitted)

# Short duration for critical issues
- alert: DatabaseDown
  expr: up{job="postgresql"} == 0
  for: 1m  # Allow brief restart window

# Medium duration for elevated metrics
- alert: HighErrorRate
  expr: error_rate > 0.05
  for: 5m  # Require sustained high errors

# Long duration for slow trends
- alert: DiskFillingUp
  expr: disk_usage > 0.85
  for: 30m  # Allow time for cleanup jobs
```

**Trade-offs:**
- **Too short:** False positives, alert fatigue
- **Too long:** Slow response to real issues
- **Rule of thumb:** 2-5 minutes for most alerts

### Labels in Alerts

Labels determine alert routing and grouping.

**Reserved Labels:**
- `alertname` - Automatically set to alert name
- `severity` - Common convention (page, critical, warning, info)

**Custom Labels:**
```yaml
- alert: HighMemoryUsage
  expr: memory_usage > 0.9
  labels:
    severity: warning
    team: infrastructure
    component: node
    environment: production
    oncall: true
```

**Routing by Labels:**
```yaml
# Alertmanager routes based on these labels
route:
  receiver: default
  routes:
    - match:
        severity: critical
      receiver: pagerduty
    
    - match:
        team: platform
      receiver: platform-slack
```

**Label Templating:**
```yaml
labels:
  # Dynamic label based on instance
  datacenter: '{{ $labels.datacenter }}'
  
  # Conditional label
  severity: '{{ if gt $value 0.8 }}critical{{ else }}warning{{ end }}'
```

### Annotations

Annotations provide human-readable context. Not used for routing.

**Standard Annotations:**
```yaml
annotations:
  summary: Short one-line description
  description: Detailed multi-line explanation
  runbook_url: Link to remediation steps
  dashboard_url: Link to relevant dashboard
  graph_url: Link to specific metric graph
```

**Template Variables:**

Available in annotations and labels:
- `{{ $labels.<name> }}` - Label values
- `{{ $value }}` - Alert expression value
- `{{ $externalLabels }}` - Prometheus external labels
- `{{ $externalURL }}` - Prometheus external URL

**Template Functions:**
- `{{ $value | humanize }}` - Format number (e.g., 1234567 → 1.234567M)
- `{{ $value | humanize1024 }}` - Binary format (e.g., 1536 → 1.5Ki)
- `{{ $value | humanizePercentage }}` - Percentage (e.g., 0.87 → 87%)
- `{{ $value | humanizeDuration }}` - Duration (e.g., 3661 → 1h1m1s)
- `{{ $value | humanizeTimestamp }}` - Timestamp to date

**Example:**
```yaml
annotations:
  summary: "High error rate on {{ $labels.job }}"
  description: |
    Error rate is {{ $value | humanizePercentage }} on {{ $labels.job }}.
    This exceeds the threshold of 5%.
    
    Current values:
    - Job: {{ $labels.job }}
    - Instance: {{ $labels.instance }}
    - Error Rate: {{ $value | humanizePercentage }}
    
    Check the dashboard: {{ $externalLabels.cluster }}/dashboards
  runbook_url: "https://runbooks.example.com/high-error-rate"
```

### Alert Query Best Practices

**1. Use Recording Rules**
```yaml
# BAD - Complex query in alert (slow evaluation)
- alert: HighErrorRate
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
    /
    sum(rate(http_requests_total[5m])) by (job)
    > 0.05

# GOOD - Use recording rule
- alert: HighErrorRate
  expr: job:http_errors:ratio > 0.05
```

**2. Alert on Symptoms, Not Causes**
```yaml
# BAD - Alert on underlying metric
- alert: HighCPU
  expr: cpu_usage > 0.8

# GOOD - Alert on user impact
- alert: SlowResponses
  expr: http_request_duration:p95 > 0.5
```

**3. Include Rate Window in Expression**
```yaml
# BAD - Raw counter value
- alert: HighErrors
  expr: http_errors_total > 100

# GOOD - Rate over time
- alert: HighErrorRate
  expr: rate(http_errors_total[5m]) > 1
```

**4. Make Alerts Actionable**
```yaml
# BAD - Vague, no context
- alert: ProblemDetected
  expr: bad_thing > 0
  annotations:
    summary: "Something is wrong"

# GOOD - Specific, actionable
- alert: APIHighErrorRate
  expr: job:http_errors:ratio{job="api"} > 0.05
  annotations:
    summary: "API error rate {{ $value | humanizePercentage }} exceeds 5%"
    description: |
      The API is returning errors for {{ $value | humanizePercentage }} of requests.
      
      Immediate actions:
      1. Check API server logs: kubectl logs -l app=api
      2. Check dependent services: database, cache
      3. Review recent deployments
      
      This may indicate:
      - Database connection issues
      - Memory exhaustion
      - Bad deployment
    runbook_url: "https://wiki.example.com/runbooks/api-high-error-rate"
    dashboard_url: "https://grafana.example.com/d/api-overview"
```

---

## Alertmanager Architecture

Alertmanager handles alerts sent by Prometheus:
- Deduplication
- Grouping
- Routing
- Silencing
- Inhibition
- Notification (email, Slack, PagerDuty, etc.)

### Architecture Diagram

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Prometheus A │  │ Prometheus B │  │ Prometheus C │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │ POST /api/v1/alerts
                         ↓
              ┌──────────────────────┐
              │   Alertmanager       │
              │                      │
              │  ┌────────────────┐  │
              │  │ Deduplication  │  │
              │  └────────┬───────┘  │
              │           ↓          │
              │  ┌────────────────┐  │
              │  │   Grouping     │  │
              │  └────────┬───────┘  │
              │           ↓          │
              │  ┌────────────────┐  │
              │  │   Routing      │  │
              │  └────────┬───────┘  │
              │           ↓          │
              │  ┌────────────────┐  │
              │  │  Inhibition    │  │
              │  └────────┬───────┘  │
              │           ↓          │
              │  ┌────────────────┐  │
              │  │   Silencing    │  │
              │  └────────┬───────┘  │
              │           ↓          │
              │  ┌────────────────┐  │
              │  │ Notification   │  │
              │  └────────┬───────┘  │
              └───────────┼──────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ↓                 ↓                 ↓
┌───────────────┐ ┌───────────────┐ ┌──────────────┐
│ Email         │ │ Slack         │ │ PagerDuty    │
└───────────────┘ └───────────────┘ └──────────────┘
```

### Configuration Structure

```yaml
global:
  # Default values for all routes
  resolve_timeout: 5m
  smtp_from: 'alertmanager@example.com'
  smtp_smarthost: 'smtp.example.com:587'
  smtp_auth_username: 'alertmanager'
  smtp_auth_password: 'secret'
  slack_api_url: 'https://hooks.slack.com/services/XXX'

# Root route
route:
  receiver: 'default'
  group_by: ['alertname', 'cluster']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  
  routes:
    - match:
        severity: critical
      receiver: pagerduty
      group_wait: 10s
      repeat_interval: 1h
    
    - match:
        team: platform
      receiver: platform-slack
      group_by: ['alertname', 'environment']

# Receivers define notification destinations
receivers:
  - name: 'default'
    email_configs:
      - to: 'team@example.com'
  
  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'xxx'
  
  - name: 'platform-slack'
    slack_configs:
      - channel: '#platform-alerts'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'

# Inhibition rules suppress alerts
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'cluster']
```

---

## Routing and Grouping

### Routing Tree

Alertmanager routes alerts using a tree structure. First matching route wins.

```yaml
route:
  receiver: default  # Fallback receiver
  group_by: ['alertname']
  
  routes:
    # Critical alerts to PagerDuty
    - match:
        severity: critical
      receiver: pagerduty
      group_by: ['alertname', 'cluster']
      group_wait: 10s
      repeat_interval: 5m
    
    # Database team alerts
    - match_re:
        job: '^(postgres|mysql|redis).*'
      receiver: database-team
      routes:
        # Critical DB alerts to PagerDuty
        - match:
            severity: critical
          receiver: pagerduty-database
        
        # Warning DB alerts to Slack
        - match:
            severity: warning
          receiver: slack-database
    
    # Platform team alerts
    - match:
        team: platform
      receiver: platform-slack
      group_by: ['alertname', 'environment']
    
    # All other alerts to default
    # (implicit, uses root receiver)
```

**Match Types:**
- `match:` - Exact label value match
- `match_re:` - Regex label value match
- Both must match all specified labels (AND logic)

**Continue Parameter:**
```yaml
routes:
  - match:
      severity: critical
    receiver: pagerduty
    continue: true  # Continue to next route even if matched
  
  - match:
      severity: critical
    receiver: slack  # Also send to Slack
```

### Grouping

Groups multiple alerts into single notification.

**Configuration Parameters:**

**group_by:**
```yaml
# Group alerts by these label combinations
group_by: ['alertname', 'cluster']

# Results in separate groups for:
# - alertname=HighErrorRate, cluster=prod
# - alertname=HighErrorRate, cluster=staging
# - alertname=DiskFull, cluster=prod
```

**group_wait:**
```yaml
# Wait this long before sending first notification for new group
group_wait: 30s

# Allows collecting multiple alerts into initial notification
```

**group_interval:**
```yaml
# Wait this long before sending updates for existing group
group_interval: 5m

# If new alerts added to group, wait 5m before sending update
```

**repeat_interval:**
```yaml
# Wait this long before re-sending notification for unchanged group
repeat_interval: 4h

# Prevents notification spam for ongoing issues
```

**Example Timeline:**
```
0:00 - Alert A fires, create new group
0:00 - Start group_wait timer (30s)
0:15 - Alert B fires, same group (wait continues)
0:30 - group_wait expires, send notification with A + B
0:35 - Alert C fires, same group
0:35 - Start group_interval timer (5m)
5:35 - group_interval expires, send update with A + B + C
5:40 - No new alerts
9:35 - repeat_interval (4h from last) expires, send reminder
```

### Grouping Strategies

**1. By Alert Name (Default)**
```yaml
group_by: ['alertname']

# Groups all instances of same alert together
# Good for: Infrastructure alerts affecting multiple nodes
```

**2. By Service/Job**
```yaml
group_by: ['alertname', 'job']

# Separate groups per service
# Good for: Multi-service environments, team-based routing
```

**3. By Cluster/Environment**
```yaml
group_by: ['alertname', 'cluster', 'environment']

# Separate groups per cluster and environment
# Good for: Multi-cluster deployments, staging vs production
```

**4. No Grouping**
```yaml
group_by: ['...']  # Special value: all labels

# Every unique alert is its own group
# Good for: Low alert volume, critical alerts that need immediate individual attention
```

**5. Custom Grouping**
```yaml
group_by: ['alertname', 'severity', 'team']

# Groups by multiple dimensions
# Good for: Complex routing needs, large organizations
```

---

## Inhibition and Silences

### Inhibition

Inhibition suppresses alerts when other alerts are firing. Prevents alert storms.

**Use Case:** Don't alert about high latency if service is down.

```yaml
inhibit_rules:
  # Suppress warning alerts when critical alert firing for same service
  - source_match:
      severity: critical
    target_match:
      severity: warning
    equal: ['alertname', 'job', 'instance']
  
  # Suppress dependent service alerts when main service down
  - source_match:
      alertname: ServiceDown
      job: api
    target_match_re:
      alertname: '^(HighLatency|HighErrorRate)$'
    equal: ['job']
  
  # Suppress node alerts when node is down
  - source_match:
      alertname: NodeDown
    target_match_re:
      alertname: '^Node.*'
    equal: ['instance']
```

**Fields:**
- `source_match` / `source_match_re` - Inhibiting alert labels
- `target_match` / `target_match_re` - Alerts to be suppressed
- `equal` - Labels that must match between source and target

**Example:**
```
Alerts:
1. ServiceDown {severity=critical, job=api, instance=api-1}
2. HighLatency {severity=warning, job=api, instance=api-1}

Inhibition rule matches:
- Source (alert 1) has severity=critical ✓
- Target (alert 2) has severity=warning ✓
- Equal labels match: job=api, instance=api-1 ✓

Result: Alert 2 suppressed while alert 1 is firing
```

### Silences

Silences mute alerts for specified time period. Created manually via UI or API.

**Use Cases:**
- Planned maintenance
- Known issues being worked on
- Non-business hours (for non-critical alerts)

**Creating Silence via UI:**
1. Navigate to Alertmanager UI
2. Click "New Silence"
3. Specify label matchers
4. Set start and end time
5. Add comment (reason for silence)

**Creating Silence via API:**
```bash
# Create silence
curl -X POST http://alertmanager:9093/api/v2/silences \
  -H "Content-Type: application/json" \
  -d '{
    "matchers": [
      {
        "name": "alertname",
        "value": "DiskFull",
        "isRegex": false
      },
      {
        "name": "instance",
        "value": "node-1",
        "isRegex": false
      }
    ],
    "startsAt": "2026-05-13T10:00:00Z",
    "endsAt": "2026-05-13T12:00:00Z",
    "createdBy": "alice@example.com",
    "comment": "Planned disk cleanup maintenance"
  }'
```

**Listing Silences:**
```bash
# Get all silences
curl http://alertmanager:9093/api/v2/silences

# Filter active silences
curl 'http://alertmanager:9093/api/v2/silences?filter=active'
```

**Deleting Silence:**
```bash
# Delete by ID
curl -X DELETE http://alertmanager:9093/api/v2/silence/{silenceID}
```

**amtool CLI:**
```bash
# Create silence
amtool silence add \
  alertname=DiskFull \
  instance=node-1 \
  --start="2026-05-13T10:00:00Z" \
  --end="2026-05-13T12:00:00Z" \
  --comment="Planned maintenance" \
  --author="alice@example.com"

# List silences
amtool silence query

# Expire silence
amtool silence expire {silenceID}
```

---

## Notification Receivers

### Email

```yaml
receivers:
  - name: 'email-team'
    email_configs:
      - to: 'team@example.com'
        from: 'alertmanager@example.com'
        smarthost: 'smtp.example.com:587'
        auth_username: 'alertmanager'
        auth_password: 'secret'
        require_tls: true
        
        # HTML email template
        html: |
          <!DOCTYPE html>
          <html>
          <head><title>{{ .GroupLabels.alertname }}</title></head>
          <body>
          <h1>{{ .GroupLabels.alertname }}</h1>
          <p><strong>Status:</strong> {{ .Status }}</p>
          <p><strong>Alerts:</strong> {{ .Alerts | len }}</p>
          
          {{ range .Alerts }}
          <hr>
          <h3>{{ .Labels.alertname }}</h3>
          <p>{{ .Annotations.summary }}</p>
          <p>{{ .Annotations.description }}</p>
          <p><strong>Severity:</strong> {{ .Labels.severity }}</p>
          <p><strong>Started:</strong> {{ .StartsAt }}</p>
          {{ end }}
          </body>
          </html>
        
        # Custom headers
        headers:
          Subject: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }} ({{ .Alerts | len }} alerts)'
          X-Priority: '1'
```

### Slack

```yaml
receivers:
  - name: 'slack-alerts'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/T00/B00/XXX'
        channel: '#alerts'
        username: 'Alertmanager'
        icon_emoji: ':warning:'
        
        # Message title
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
        title_link: '{{ template "slack.default.titlelink" . }}'
        
        # Message text
        text: |
          {{ range .Alerts }}
          *Summary:* {{ .Annotations.summary }}
          *Description:* {{ .Annotations.description }}
          *Severity:* {{ .Labels.severity }}
          *Instance:* {{ .Labels.instance }}
          {{ end }}
        
        # Message color based on severity
        color: '{{ if eq .Status "firing" }}{{ if eq .GroupLabels.severity "critical" }}danger{{ else }}warning{{ end }}{{ else }}good{{ end }}'
        
        # Additional fields
        fields:
          - title: 'Environment'
            value: '{{ .GroupLabels.environment }}'
            short: true
          - title: 'Cluster'
            value: '{{ .GroupLabels.cluster }}'
            short: true
        
        # Actions (buttons)
        actions:
          - type: button
            text: 'Runbook :notebook:'
            url: '{{ (index .Alerts 0).Annotations.runbook_url }}'
          - type: button
            text: 'Dashboard :chart_with_upwards_trend:'
            url: '{{ (index .Alerts 0).Annotations.dashboard_url }}'
          - type: button
            text: 'Silence :no_bell:'
            url: '{{ template "slack.default.silenceurl" . }}'
```

### PagerDuty

```yaml
receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: 'YOUR_SERVICE_KEY'  # PagerDuty integration key
        
        # Incident details
        description: '{{ .GroupLabels.alertname }}: {{ .CommonAnnotations.summary }}'
        
        # Custom details (JSON)
        details:
          firing: '{{ .Alerts.Firing | len }}'
          resolved: '{{ .Alerts.Resolved | len }}'
          alerts: |
            {{ range .Alerts }}
            - {{ .Labels.alertname }} on {{ .Labels.instance }}
            {{ end }}
        
        # Severity mapping
        severity: '{{ if eq .GroupLabels.severity "critical" }}critical{{ else }}warning{{ end }}'
        
        # Group incidents by
        group: '{{ .GroupLabels.alertname }}'
        
        # Links
        links:
          - href: '{{ (index .Alerts 0).Annotations.runbook_url }}'
            text: 'Runbook'
          - href: '{{ (index .Alerts 0).Annotations.dashboard_url }}'
            text: 'Dashboard'
```

### OpsGenie

```yaml
receivers:
  - name: 'opsgenie'
    opsgenie_configs:
      - api_key: 'YOUR_API_KEY'
        api_url: 'https://api.opsgenie.com/'
        
        # Alert message
        message: '{{ .GroupLabels.alertname }}: {{ .CommonAnnotations.summary }}'
        description: '{{ .CommonAnnotations.description }}'
        
        # Priority (P1-P5)
        priority: '{{ if eq .GroupLabels.severity "critical" }}P1{{ else if eq .GroupLabels.severity "warning" }}P3{{ else }}P5{{ end }}'
        
        # Tags
        tags: 'alertname={{ .GroupLabels.alertname }},environment={{ .GroupLabels.environment }}'
        
        # Responders
        responders:
          - type: team
            name: 'Platform Team'
          - type: user
            username: 'oncall@example.com'
```

### Webhook

```yaml
receivers:
  - name: 'webhook'
    webhook_configs:
      - url: 'https://api.example.com/alerts'
        send_resolved: true
        
        # HTTP config
        http_config:
          bearer_token: 'secret-token'
          tls_config:
            insecure_skip_verify: false
        
        # Retry settings
        max_alerts: 0  # 0 = unlimited
```

**Webhook Payload:**
```json
{
  "receiver": "webhook",
  "status": "firing",
  "alerts": [
    {
      "status": "firing",
      "labels": {
        "alertname": "HighErrorRate",
        "severity": "warning",
        "job": "api",
        "instance": "api-1:8080"
      },
      "annotations": {
        "summary": "High error rate on api",
        "description": "Error rate is 5.2% on api"
      },
      "startsAt": "2026-05-13T10:30:00Z",
      "endsAt": "0001-01-01T00:00:00Z",
      "generatorURL": "http://prometheus:9090/graph?g0.expr=...",
      "fingerprint": "abc123"
    }
  ],
  "groupLabels": {
    "alertname": "HighErrorRate"
  },
  "commonLabels": {
    "alertname": "HighErrorRate",
    "job": "api"
  },
  "commonAnnotations": {
    "summary": "High error rate on api"
  },
  "externalURL": "http://alertmanager:9093",
  "version": "4",
  "groupKey": "{}/{job=\"api\"}:{alertname=\"HighErrorRate\"}"
}
```

---

## Alert Fatigue Reduction

### Strategies

**1. Alert on Symptoms, Not Causes**
```yaml
# BAD - Low-level metric
- alert: HighCPU
  expr: cpu_usage > 0.8

# GOOD - User-visible impact
- alert: SlowResponseTime
  expr: http_request_duration:p95 > 0.5
```

**2. Use Appropriate Thresholds**
```yaml
# BAD - Alerts on normal variation
- alert: CPUSlightlyHigh
  expr: cpu_usage > 0.5
  for: 1m

# GOOD - Alerts on sustained problems
- alert: CPUSustainedlyHigh
  expr: cpu_usage > 0.9
  for: 15m
```

**3. Use `for` Duration**
```yaml
# BAD - Fires on transient spikes
- alert: HighErrorRate
  expr: error_rate > 0.01
  for: 0s

# GOOD - Requires sustained issue
- alert: HighErrorRate
  expr: error_rate > 0.01
  for: 5m
```

**4. Implement Multi-Window Alerts**
```yaml
# Alert if error rate high AND increasing
- alert: ErrorRateIncreasing
  expr: |
    error_rate > 0.01
    and
    error_rate > (error_rate offset 1h) * 1.5
  for: 5m
```

**5. Use Inhibition**
```yaml
# Suppress dependent alerts
inhibit_rules:
  - source_match:
      alertname: ServiceDown
    target_match_re:
      alertname: '^(HighLatency|HighErrors)$'
    equal: ['job']
```

**6. Consolidate Related Alerts**
```yaml
# BAD - Multiple similar alerts
- alert: CPUHigh
- alert: MemoryHigh
- alert: DiskHigh

# GOOD - Single resource alert with severity
- alert: ResourceSaturation
  expr: |
    (cpu_usage > 0.9) or
    (memory_usage > 0.9) or
    (disk_usage > 0.9)
  labels:
    severity: '{{ if or (gt cpu_usage 0.95) (gt memory_usage 0.95) (gt disk_usage 0.95) }}critical{{ else }}warning{{ end }}'
```

**7. Context-Aware Alerting**
```yaml
# Alert only during business hours
- alert: APISlowDuringBusinessHours
  expr: |
    http_request_duration:p95 > 0.5
    and
    hour() >= 9 and hour() < 17
    and
    day_of_week() > 0 and day_of_week() < 6
```

**8. Graduated Severity**
```yaml
# Warning at 80%, critical at 90%
- alert: DiskUsageHigh
  expr: disk_usage > 0.8 and disk_usage < 0.9
  labels:
    severity: warning

- alert: DiskUsageCritical
  expr: disk_usage >= 0.9
  labels:
    severity: critical
```

---

## SLO-Based Alerting

Service Level Objective (SLO) based alerting focuses on user experience rather than infrastructure metrics.

### SLO Fundamentals

**Service Level Indicator (SLI):**
- Quantitative measure of service level
- Examples: availability, latency, error rate

**Service Level Objective (SLO):**
- Target value for SLI
- Examples: 99.9% availability, P95 latency < 500ms

**Error Budget:**
- Allowed failure: 100% - SLO
- 99.9% SLO = 0.1% error budget
- Monthly downtime budget: 43.2 minutes

### Error Budget Calculation

```yaml
groups:
  - name: slo_recording_rules
    interval: 30s
    rules:
      # SLI: Request success rate
      - record: sli:request:success_rate
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[30d]))
          /
          sum(rate(http_requests_total[30d]))
      
      # Error budget remaining (1 = 100% budget left)
      - record: slo:error_budget:remaining
        expr: |
          1 - (
            (0.999 - sli:request:success_rate)
            /
            (1 - 0.999)
          )
```

### Burn Rate Alerting

**Burn Rate:** How fast error budget is being consumed.

- **1x burn rate:** Using budget at expected pace (will exhaust in 30 days)
- **2x burn rate:** Using budget 2x faster (will exhaust in 15 days)
- **10x burn rate:** Using budget 10x faster (will exhaust in 3 days)

**Multi-Window Multi-Burn-Rate Alerts:**

```yaml
groups:
  - name: slo_alerts
    interval: 30s
    rules:
      # Fast burn: 1-hour window, 14.4x burn rate
      # Detects: Major outage
      # Time to exhaustion: 2 hours
      # Detection time: ~5 minutes
      - alert: ErrorBudgetFastBurn
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > (14.4 * 0.001)
          and
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > (14.4 * 0.001)
        labels:
          severity: critical
        annotations:
          summary: "Fast burn of error budget (14.4x)"
          description: "At current rate, error budget will exhaust in 2 hours"
      
      # Slow burn: 6-hour window, 6x burn rate
      # Detects: Sustained issues
      # Time to exhaustion: 5 hours
      # Detection time: ~30 minutes
      - alert: ErrorBudgetSlowBurn
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[6h]))
            /
            sum(rate(http_requests_total[6h]))
          ) > (6 * 0.001)
          and
          (
            sum(rate(http_requests_total{status=~"5.."}[30m]))
            /
            sum(rate(http_requests_total[30m]))
          ) > (6 * 0.001)
        labels:
          severity: warning
        annotations:
          summary: "Slow burn of error budget (6x)"
          description: "At current rate, error budget will exhaust in 5 hours"
```

**Burn Rate Table (99.9% SLO, 30-day window):**

| Burn Rate | Error Rate | Budget Exhaustion | Detection Window | Alert Severity |
|-----------|------------|-------------------|------------------|----------------|
| 1x | 0.1% | 30 days | 3 days | info |
| 2x | 0.2% | 15 days | 1 day | warning |
| 6x | 0.6% | 5 days | 6 hours | warning |
| 14.4x | 1.44% | 2 hours | 1 hour | critical |

### Complete SLO Alert Configuration

```yaml
groups:
  - name: slo_error_budget
    interval: 30s
    rules:
      # Recording rules for SLI
      - record: sli:request:success_rate:1h
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[1h]))
          /
          sum(rate(http_requests_total[1h]))
      
      - record: sli:request:success_rate:6h
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[6h]))
          /
          sum(rate(http_requests_total[6h]))
      
      - record: sli:request:success_rate:30d
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[30d]))
          /
          sum(rate(http_requests_total[30d]))
      
      # Error budget remaining
      - record: slo:error_budget:remaining:30d
        expr: |
          1 - (
            (0.999 - sli:request:success_rate:30d)
            /
            (1 - 0.999)
          )
        labels:
          slo_target: "99.9"
      
      # Alerting rules
      - alert: ErrorBudgetCriticalBurn
        expr: |
          (1 - sli:request:success_rate:1h) > (14.4 * 0.001)
          and
          (1 - sli:request:success_rate:5m) > (14.4 * 0.001)
        for: 2m
        labels:
          severity: critical
          slo_target: "99.9"
        annotations:
          summary: "Critical burn rate on error budget"
          description: |
            Error rate is {{ $value | humanizePercentage }} over 1 hour.
            This is 14.4x the expected burn rate.
            At this rate, error budget will be exhausted in 2 hours.
            
            Current SLO status:
            - Target: 99.9% over 30 days
            - Current: {{ sli:request:success_rate:30d | humanizePercentage }}
            - Budget remaining: {{ slo:error_budget:remaining:30d | humanizePercentage }}
          runbook_url: "https://wiki.example.com/slo-critical-burn"
      
      - alert: ErrorBudgetWarningBurn
        expr: |
          (1 - sli:request:success_rate:6h) > (6 * 0.001)
          and
          (1 - sli:request:success_rate:30m) > (6 * 0.001)
        for: 15m
        labels:
          severity: warning
          slo_target: "99.9"
        annotations:
          summary: "Elevated burn rate on error budget"
          description: |
            Error rate is {{ $value | humanizePercentage }} over 6 hours.
            This is 6x the expected burn rate.
            At this rate, error budget will be exhausted in 5 days.
          runbook_url: "https://wiki.example.com/slo-warning-burn"
      
      - alert: ErrorBudgetNearlyExhausted
        expr: slo:error_budget:remaining:30d < 0.1
        for: 5m
        labels:
          severity: warning
          slo_target: "99.9"
        annotations:
          summary: "Error budget < 10% remaining"
          description: |
            Only {{ $value | humanizePercentage }} of error budget remains for this 30-day window.
            Consider:
            - Freezing risky deployments
            - Focus on reliability improvements
            - Review recent incidents
          runbook_url: "https://wiki.example.com/slo-budget-low"
```

---

## Complete Examples

### Production-Ready Alert Suite

```yaml
groups:
  # === Recording Rules ===
  - name: api_recording_rules
    interval: 30s
    rules:
      # Request rates
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      
      - record: job_status:http_requests:rate5m
        expr: sum by (job, status) (rate(http_requests_total[5m]))
      
      # Error rates
      - record: job:http_errors:rate5m
        expr: sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
      
      - record: job:http_errors:ratio
        expr: |
          job:http_errors:rate5m
          /
          job:http_requests:rate5m
      
      # Latency percentiles
      - record: job:http_request_duration:p50
        expr: |
          histogram_quantile(
            0.5,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
      
      - record: job:http_request_duration:p95
        expr: |
          histogram_quantile(
            0.95,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
      
      - record: job:http_request_duration:p99
        expr: |
          histogram_quantile(
            0.99,
            sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
          )
  
  # === Infrastructure Alerts ===
  - name: infrastructure_alerts
    interval: 30s
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: |
            {{ $labels.job }} instance {{ $labels.instance }} has been down for more than 5 minutes.
            
            Immediate actions:
            1. Check instance health: ssh {{ $labels.instance }}
            2. Check logs: journalctl -u {{ $labels.job }} -n 100
            3. Verify network connectivity
            4. Check cloud provider status
          runbook_url: "https://wiki.example.com/runbooks/instance-down"
      
      - alert: HighMemoryUsage
        expr: |
          (
            node_memory_total_bytes - node_memory_available_bytes
          )
          /
          node_memory_total_bytes > 0.9
        for: 10m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: |
            Memory usage is {{ $value | humanizePercentage }} on {{ $labels.instance }}.
            
            Current: {{ humanize $value }}%
            Threshold: 90%
            
            Actions:
            - Identify memory-hungry processes: top -o %MEM
            - Check for memory leaks
            - Consider scaling up instance
          runbook_url: "https://wiki.example.com/runbooks/high-memory"
      
      - alert: DiskWillFillIn4Hours
        expr: |
          predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4 * 3600) < 0
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Disk on {{ $labels.instance }} will fill in 4 hours"
          description: |
            Based on current trend, disk {{ $labels.device }} on {{ $labels.instance }} will fill within 4 hours.
            
            Current available: {{ $value | humanize1024 }}B
            Mountpoint: {{ $labels.mountpoint }}
            
            Actions:
            - Check large files: du -h / | sort -rh | head -20
            - Check log rotation
            - Clean up old data
            - Increase disk size
          runbook_url: "https://wiki.example.com/runbooks/disk-filling"
  
  # === Application Alerts ===
  - name: application_alerts
    interval: 30s
    rules:
      - alert: HighErrorRate
        expr: job:http_errors:ratio > 0.05
        for: 5m
        labels:
          severity: critical
          team: application
        annotations:
          summary: "High error rate on {{ $labels.job }}"
          description: |
            Error rate is {{ $value | humanizePercentage }} on {{ $labels.job }}.
            Threshold: 5%
            
            Current metrics:
            - Error rate: {{ $value | humanizePercentage }}
            - Total RPS: {{ query "job:http_requests:rate5m{job=\"$labels.job\"}" | first | value }}
            - Error RPS: {{ query "job:http_errors:rate5m{job=\"$labels.job\"}" | first | value }}
            
            Check:
            1. Application logs for errors
            2. Dependent service health (database, cache, etc.)
            3. Recent deployments
            4. Infrastructure issues
          runbook_url: "https://wiki.example.com/runbooks/high-error-rate"
          dashboard_url: "https://grafana.example.com/d/api-overview"
      
      - alert: HighLatency
        expr: job:http_request_duration:p95 > 0.5
        for: 10m
        labels:
          severity: warning
          team: application
        annotations:
          summary: "High latency on {{ $labels.job }}"
          description: |
            P95 latency is {{ $value | humanizeDuration }} on {{ $labels.job }}.
            Threshold: 500ms
            
            Current percentiles:
            - P50: {{ query "job:http_request_duration:p50{job=\"$labels.job\"}" | first | value | humanizeDuration }}
            - P95: {{ $value | humanizeDuration }}
            - P99: {{ query "job:http_request_duration:p99{job=\"$labels.job\"}" | first | value | humanizeDuration }}
            
            Investigate:
            1. Slow database queries
            2. External API latency
            3. Resource contention (CPU, memory)
            4. Network issues
          runbook_url: "https://wiki.example.com/runbooks/high-latency"
      
      - alert: LowRequestRate
        expr: |
          job:http_requests:rate5m < 10
          and
          hour() >= 9 and hour() < 17
        for: 10m
        labels:
          severity: warning
          team: application
        annotations:
          summary: "Unusually low request rate on {{ $labels.job }}"
          description: |
            Request rate is {{ $value }} requests/sec on {{ $labels.job }}.
            Expected: > 10 requests/sec during business hours.
            
            This may indicate:
            - Service is unreachable
            - Load balancer misconfiguration
            - DNS issues
            - Client-side problems
          runbook_url: "https://wiki.example.com/runbooks/low-traffic"
  
  # === Database Alerts ===
  - name: database_alerts
    interval: 30s
    rules:
      - alert: DatabaseDown
        expr: up{job="postgresql"} == 0
        for: 1m
        labels:
          severity: critical
          team: database
        annotations:
          summary: "Database {{ $labels.instance }} is down"
          description: |
            PostgreSQL instance {{ $labels.instance }} is not responding.
            
            Immediate actions:
            1. Check database process: systemctl status postgresql
            2. Check logs: tail -f /var/log/postgresql/postgresql.log
            3. Verify disk space
            4. Check for OOM killer: dmesg | grep -i kill
            5. Attempt restart if safe
          runbook_url: "https://wiki.example.com/runbooks/database-down"
      
      - alert: DatabaseTooManyConnections
        expr: |
          pg_stat_database_numbackends
          /
          pg_settings_max_connections > 0.8
        for: 5m
        labels:
          severity: warning
          team: database
        annotations:
          summary: "Database connection pool near capacity"
          description: |
            Database {{ $labels.instance }} is using {{ $value | humanizePercentage }} of max connections.
            
            Current: {{ pg_stat_database_numbackends }} connections
            Max: {{ pg_settings_max_connections }} connections
            
            Actions:
            - Check for connection leaks in applications
            - Identify long-running queries: SELECT * FROM pg_stat_activity WHERE state = 'active'
            - Consider increasing max_connections
            - Review connection pooling configuration
          runbook_url: "https://wiki.example.com/runbooks/db-connections"
```

**Alertmanager Configuration:**
```yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/XXX'

route:
  receiver: 'default'
  group_by: ['alertname', 'cluster']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  
  routes:
    # Critical alerts to PagerDuty
    - match:
        severity: critical
      receiver: pagerduty
      group_wait: 10s
      repeat_interval: 5m
      continue: true
    
    # Critical alerts also to Slack
    - match:
        severity: critical
      receiver: slack-critical
      group_wait: 10s
    
    # Application team alerts
    - match:
        team: application
      receiver: app-team-slack
      group_by: ['alertname', 'job']
    
    # Database team alerts
    - match:
        team: database
      receiver: db-team-slack
      routes:
        - match:
            severity: critical
          receiver: db-team-pagerduty
    
    # Platform team alerts
    - match:
        team: platform
      receiver: platform-slack

inhibit_rules:
  # Suppress warnings when critical firing
  - source_match:
      severity: critical
    target_match:
      severity: warning
    equal: ['alertname', 'job', 'instance']
  
  # Suppress app alerts when instance down
  - source_match:
      alertname: InstanceDown
    target_match_re:
      alertname: '^(HighErrorRate|HighLatency)$'
    equal: ['instance']
  
  # Suppress DB connection alert when DB down
  - source_match:
      alertname: DatabaseDown
    target_match:
      alertname: DatabaseTooManyConnections
    equal: ['instance']

receivers:
  - name: 'default'
    email_configs:
      - to: 'ops-team@example.com'
  
  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
        description: '{{ .GroupLabels.alertname }}: {{ .CommonAnnotations.summary }}'
  
  - name: 'slack-critical'
    slack_configs:
      - channel: '#alerts-critical'
        title: ':fire: [CRITICAL] {{ .GroupLabels.alertname }}'
        text: |
          {{ range .Alerts }}
          *Summary:* {{ .Annotations.summary }}
          *Description:* {{ .Annotations.description }}
          {{ end }}
        color: 'danger'
  
  - name: 'app-team-slack'
    slack_configs:
      - channel: '#app-team-alerts'
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
  
  - name: 'db-team-slack'
    slack_configs:
      - channel: '#db-team-alerts'
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
  
  - name: 'db-team-pagerduty'
    pagerduty_configs:
      - service_key: 'DB_TEAM_PAGERDUTY_KEY'
  
  - name: 'platform-slack'
    slack_configs:
      - channel: '#platform-alerts'
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
```

---

**Next:** [Part 4: Service Discovery and Exporters](04-service-discovery-and-exporters.md)
