# Part 5: Enterprise Patterns

---

## 5.1 Multi-Environment Management

### Environment Strategy

| Pattern | Structure | Use Case |
|---------|-----------|----------|
| **Single env, Management Zones** | 1 environment, zones for separation | Small-medium orgs, < 500 hosts |
| **Env per stage** | Dev + Staging + Production envs | Standard SDLC separation |
| **Env per BU** | Separate env per business unit | Large enterprises, compliance isolation |
| **Hub + Spoke** | Central env for infra + per-team envs | Platform team + application teams |

### Management Zones

```json
// Management Zone: Production — Platform Services
{
  "name": "Production - Platform",
  "rules": [
    {
      "type": "ME",
      "enabled": true,
      "entitySelector": "type(HOST),tag(\"env:production\"),tag(\"team:platform\")"
    },
    {
      "type": "ME",
      "enabled": true,
      "entitySelector": "type(SERVICE),tag(\"env:production\"),tag(\"team:platform\")"
    },
    {
      "type": "ME",
      "enabled": true,
      "entitySelector": "type(KUBERNETES_CLUSTER),tag(\"env:production\")"
    }
  ]
}
```

---

## 5.2 Tagging Strategy

### Tag Taxonomy

| Tag Key | Values | Source | Purpose |
|---------|--------|--------|---------|
| `env` | production, staging, development | Auto-tag rule | Environment separation |
| `team` | platform, payments, frontend | Auto-tag rule | Ownership |
| `tier` | web, api, backend, database | Auto-tag rule | Architecture layer |
| `cost-center` | CC-1234, CC-5678 | Auto-tag rule | Chargeback |
| `criticality` | critical, high, medium, low | Manual/auto | SLA assignment |
| `compliance` | pci, hipaa, sox | Manual | Regulatory scope |
| `version` | v1.2.3, canary, stable | Deployment event | Release tracking |

### Auto-Tag Rules

```json
// Auto-tag: Environment from host group
{
  "name": "env",
  "rules": [
    {
      "type": "ME",
      "enabled": true,
      "valueFormat": "{HostGroup:Environment}",
      "propagationTypes": [
        "SERVICE_TO_PROCESS_GROUP_LIKE",
        "PROCESS_GROUP_TO_HOST",
        "SERVICE_TO_HOST_LIKE"
      ],
      "conditions": [
        {
          "key": { "attribute": "HOST_GROUP_NAME" },
          "comparisonInfo": {
            "type": "STRING",
            "operator": "EXISTS"
          }
        }
      ]
    }
  ]
}

// Auto-tag: Team from Kubernetes namespace
{
  "name": "team",
  "rules": [
    {
      "type": "ME",
      "enabled": true,
      "valueFormat": "{ProcessGroup:KubernetesNamespace}",
      "propagationTypes": ["SERVICE_TO_PROCESS_GROUP_LIKE"],
      "conditions": [
        {
          "key": { "attribute": "PROCESS_GROUP_PREDEFINED_METADATA", "dynamicKey": "KUBERNETES_NAMESPACE" },
          "comparisonInfo": {
            "type": "STRING",
            "operator": "EXISTS"
          }
        }
      ]
    }
  ]
}
```

---

## 5.3 Access Control

### Permission Model

```
Organization Account
├── Policy: Organization Admin
│   └── Full access to all environments
│
├── Policy: Environment Admin
│   └── Full access to specific environment
│
├── Group: Platform Team
│   ├── Environment: Production (Admin)
│   ├── Environment: Staging (Admin)
│   └── Management Zone: Platform Services (full access)
│
├── Group: Application Team Alpha
│   ├── Environment: Production (Viewer + limited write)
│   ├── Management Zone: Alpha Services (full access)
│   └── Management Zone: Shared Infrastructure (read-only)
│
└── Group: Security Team
    ├── Environment: All (Security Analyst role)
    └── Access: Security Problems, Vulnerabilities, Attack paths
```

### IAM Policies

```json
{
  "name": "Application Team - Limited Production",
  "tags": [],
  "statementQuery": "ALLOW environment:production:read WHERE environment:production:management-zone IN ('Alpha Services')",
  "statements": [
    {
      "effect": "ALLOW",
      "permissions": [
        "environment:roles:viewer"
      ],
      "conditions": [
        {
          "managementZone": "Alpha Services"
        }
      ]
    },
    {
      "effect": "ALLOW",
      "permissions": [
        "environment:dashboards:write",
        "environment:slos:write",
        "environment:metrics:write"
      ],
      "conditions": [
        {
          "managementZone": "Alpha Services"
        }
      ]
    }
  ]
}
```

---

## 5.4 SLO/SLI Framework

### SLO Design Patterns

| SLI Type | Metric | Example Target |
|----------|--------|---------------|
| **Availability** | Successful requests / total requests | 99.9% over 30 days |
| **Latency** | Requests < threshold / total requests | 95% of requests < 200ms |
| **Error Rate** | Failed requests / total requests | < 0.1% over 30 days |
| **Throughput** | Requests per second | > 100 RPS sustained |
| **Saturation** | Resource utilization | CPU < 80% |

### SLO Configuration via DQL

```
// DQL for SLO evaluation — Availability
fetch dt.entity.service
| filter entity.name == "api-service" AND tags.env == "production"
| lookup [
    timeseries ratio = (
      builtin:service.errors.server.successCount / builtin:service.requestCount.server
    ), from:-30d
  ], sourceField:id, lookupField:dt.entity.service
| fields entity.name, ratio

// DQL for SLO — Latency (P95 < 200ms)
timeseries p95 = avg(dt.service.request.response_time, default:0), 
  filter: { dt.entity.service.name == "api-service" },
  by: { dt.entity.service },
  from: -30d, interval: 5m
| fields good = arrayCount(p95[], {element < 200}), 
         total = arrayCount(p95[], {true})
| fields sli = (good / total) * 100
```

### Alerting on Error Budget

```yaml
# Monaco config for SLO alert
configs:
  - id: api-availability-slo
    type:
      settings:
        schema: builtin:monitoring.slo
        scope: environment
    config:
      name: API Availability SLO
      template: api-availability-slo.json

# api-availability-slo.json
{
  "name": "API Service Availability",
  "enabled": true,
  "customDescription": "99.9% of requests to api-service should succeed",
  "evaluationType": "AGGREGATE",
  "filter": "type(\"SERVICE\"),entityName(\"api-service\")",
  "target": 99.9,
  "warning": 99.95,
  "timeframe": "-30d",
  "metricExpression": "(100)*(builtin:service.errors.server.successCount:splitBy())/(builtin:service.requestCount.server:splitBy())",
  "errorBudgetBurnRate": {
    "burnRateVisualizationEnabled": true,
    "fastBurnThreshold": 10
  }
}
```

---

## 5.5 Davis Data Units (DDU) Management

### DDU Consumption by Data Type

| Data Type | DDU Cost | Optimization |
|-----------|----------|-------------|
| **Metrics (built-in)** | Included | N/A |
| **Metrics (custom)** | 0.001 DDU per data point | Reduce cardinality, increase interval |
| **Log ingest** | 0.0009 DDU per event | Filter noisy logs |
| **Log storage** | Included up to 35 days | Reduce retention for non-critical |
| **Traces (Distributed)** | Included with OneAgent | N/A |
| **Traces (OpenTelemetry)** | 0.001 DDU per span | Implement sampling |
| **Events** | 0.01 DDU per event | Filter informational events |
| **Business Events** | 0.01 DDU per event | Only send business-relevant |

### Cost Optimization Strategies

```
Strategy 1: Metric Cardinality Reduction
────────────────────────────────────────
Before: custom.http.requests[method, path, status, host, pod, version]
        = 5 × 500 × 10 × 100 × 300 × 3 = 2.25 billion series 💀

After:  custom.http.requests[method, path_group, status_class, service]
        = 5 × 20 × 5 × 50 = 25,000 series ✓

Strategy 2: Log Filtering
─────────────────────────
- Drop DEBUG/TRACE logs before ingest
- Use log processing rules to exclude health checks
- Archive raw logs, ingest only ERROR+

Strategy 3: OpenTelemetry Sampling
──────────────────────────────────
- Head-based sampling at 10% for normal traffic
- Always sample errors and slow requests
- Use Dynatrace adaptive traffic management
```

---

## 5.6 Migration from Legacy APM

### Migration Path

| Source | Complexity | Key Challenges |
|--------|-----------|---------------|
| **New Relic** | Medium | Dashboard recreation, alert migration, custom instrumentation |
| **AppDynamics** | Medium | Business transaction mapping → service detection, policy migration |
| **Datadog** | Medium | Tag taxonomy mapping, monitor migration, dashboard rebuild |
| **Splunk APM** | Low-Medium | Different data model, SPL → DQL translation |
| **No APM (greenfield)** | Low | OneAgent auto-discovers everything |

### Migration Checklist

| Phase | Tasks | Duration |
|-------|-------|----------|
| **Discovery** | Inventory current monitoring, identify gaps | 1-2 weeks |
| **Pilot** | Deploy OneAgent on 10% of hosts, validate auto-discovery | 2-3 weeks |
| **Configuration** | Management zones, tagging, alerting, dashboards | 2-4 weeks |
| **Rollout** | Deploy to remaining hosts in waves | 2-6 weeks |
| **Validation** | Compare detection parity, tune false positives | 2 weeks |
| **Cutover** | Decommission legacy tool, redirect teams | 1 week |
| **Optimization** | Tune DDU consumption, custom metrics, SLOs | Ongoing |

---

## 5.7 Grail Data Lakehouse

### Architecture

```
┌──────────────────────────────────────────────────┐
│                   Grail                            │
│         (Dynatrace Data Lakehouse)                 │
│                                                    │
│  ┌────────────────┐  ┌──────────────────────────┐ │
│  │  Data Ingest   │  │  Query Engine (DQL)       │ │
│  │                │  │                            │ │
│  │  • Logs        │  │  • Federated query across │ │
│  │  • Metrics     │  │    all data types          │ │
│  │  • Traces      │  │  • Sub-second on hot data  │ │
│  │  • Events      │  │  • Minutes on cold data    │ │
│  │  • BizEvents   │  │  • Auto-scaling compute    │ │
│  │  • Entities    │  │                            │ │
│  └────────┬───────┘  └──────────┬───────────────┘ │
│           │                      │                  │
│  ┌────────▼──────────────────────▼───────────────┐ │
│  │            Unified Storage Layer               │ │
│  │  • Columnar format (optimized for analytics)  │ │
│  │  • Automatic tiering (hot → warm → cold)      │ │
│  │  • 10-year retention capability               │ │
│  │  • No external storage needed                 │ │
│  └───────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### DQL Queries on Grail

```
// Cross-data-type correlation: logs + metrics + traces
fetch logs
| filter loglevel == "ERROR" AND dt.entity.service == "SERVICE-ABC123"
| sort timestamp desc
| limit 10
| lookup [
    fetch dt.entity.service
    | fields id, entity.name, tags
  ], sourceField:dt.entity.service, lookupField:id, prefix:"svc."

// Business event analysis
fetch bizevents
| filter event.type == "com.example.order.completed"
| summarize total_revenue = sum(toDouble(event.data.amount)),
            order_count = count(),
            avg_order = avg(toDouble(event.data.amount)),
  by: { bin(timestamp, 1h), event.data.region }
| sort timestamp desc

// Security: find all services with vulnerabilities
fetch dt.entity.service
| filter hasVulnerabilities == true
| expand vulnerabilities = dt.security.vulnerabilities
| fields entity.name, vulnerabilities.cveId, 
         vulnerabilities.risk.level, vulnerabilities.risk.score
| sort vulnerabilities.risk.score desc
```

---

## 5.8 OpenPipeline

### Custom Log Processing

```yaml
# OpenPipeline: process and route incoming data

# Pipeline: Kubernetes audit logs
pipeline:
  name: k8s-audit-processing
  source: logs
  
  stages:
    - name: parse_json
      type: json-parser
      
    - name: extract_fields
      type: field-extraction
      rules:
        - field: user
          expression: jsonPath("$.user.username")
        - field: verb
          expression: jsonPath("$.verb")
        - field: resource
          expression: jsonPath("$.objectRef.resource")
    
    - name: security_filter
      type: filter
      condition: verb IN ["delete", "patch", "create"] AND resource IN ["secrets", "roles", "clusterroles"]
    
    - name: route_to_security
      type: route
      destination: security-events
      
    - name: enrich
      type: lookup
      table: team-ownership
      key: namespace
      fields: [team, cost_center, criticality]
```

---

*This completes the Dynatrace Knowledge Base.*

*Return to [Index](00-index.md)*
