# Part 4: Automation and Integration

---

## 4.1 Dynatrace API v2

### API Architecture

```
┌──────────────────────────────────────────────────────┐
│                 Dynatrace Environment                  │
│                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ Environment  │  │ Configuration│  │ Cluster     │ │
│  │ API v2       │  │ API v2       │  │ API v2      │ │
│  │              │  │ (Settings    │  │ (Managed    │ │
│  │ Metrics,     │  │  2.0)        │  │  only)      │ │
│  │ Logs, Events,│  │              │  │              │ │
│  │ Entities,    │  │ Alerting,    │  │ Cluster     │ │
│  │ Problems,    │  │ Management   │  │ operations  │ │
│  │ SLOs, BizEvt │  │ Zones, Tags  │  │              │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘ │
│         │                  │                  │        │
│         └──────────┬───────┘                  │        │
│                    │                          │        │
│            ┌───────▼──────────────────────────▼──────┐ │
│            │        API Gateway (OAuth2 / Token)      │ │
│            └─────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

### Authentication

```bash
# API Token (classic)
curl -X GET "https://{env-id}.live.dynatrace.com/api/v2/metrics/query" \
  -H "Authorization: Api-Token dt0c01.xxxxx.yyyyy"

# OAuth2 Client Credentials (recommended for automation)
TOKEN=$(curl -s -X POST "https://sso.dynatrace.com/sso/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=${CLIENT_ID}" \
  -d "client_secret=${CLIENT_SECRET}" \
  -d "scope=storage:metrics:read storage:entities:read" \
  | jq -r '.access_token')

curl -X GET "https://{env-id}.apps.dynatrace.com/api/v2/metrics/query" \
  -H "Authorization: Bearer ${TOKEN}"
```

### Metrics API v2

```bash
# Query CPU metric for all hosts
GET /api/v2/metrics/query?
  metricSelector=builtin:host.cpu.usage
  &from=now-2h
  &to=now
  &resolution=5m

# Query with entity selector
GET /api/v2/metrics/query?
  metricSelector=builtin:service.response.time:percentile(95)
  &entitySelector=type("SERVICE"),tag("env:production")
  &from=now-1h

# Ingest custom metric
POST /api/v2/metrics/ingest
Content-Type: text/plain

custom.business.orders.count,region=us-east,product=widget 42 1705000000000
custom.business.revenue.total,currency=usd 15423.50 1705000000000

# List available metrics
GET /api/v2/metrics?
  metricSelector=builtin:host.*
  &fields=+description,+unit,+tags
```

### Entities API v2

```bash
# Get all services in production
GET /api/v2/entities?
  entitySelector=type("SERVICE"),tag("env:production")
  &fields=+properties,+tags,+managementZones,+fromRelationships,+toRelationships

# Get host with full topology
GET /api/v2/entities/{entityId}?
  fields=+properties,+toRelationships.isProcessOf,+fromRelationships.runsOn

# Entity type: HOST, SERVICE, PROCESS_GROUP, APPLICATION, SYNTHETIC_TEST,
#              KUBERNETES_CLUSTER, KUBERNETES_NODE, CLOUD_APPLICATION,
#              HTTP_CHECK, CUSTOM_DEVICE
```

### Events API v2

```bash
# Send deployment event
POST /api/v2/events/ingest
{
  "eventType": "CUSTOM_DEPLOYMENT",
  "title": "Deployed api-service v2.3.1",
  "entitySelector": "type(SERVICE),entityName(\"api-service\")",
  "properties": {
    "dt.event.deployment.name": "api-service",
    "dt.event.deployment.version": "v2.3.1",
    "dt.event.deployment.ci_back_link": "https://jenkins.example.com/job/api-service/123",
    "dt.event.deployment.remediation_action_link": "https://jenkins.example.com/job/api-service/rollback",
    "approver": "jsmith",
    "change_ticket": "CHG-12345"
  }
}

# Send custom info event
POST /api/v2/events/ingest
{
  "eventType": "CUSTOM_INFO",
  "title": "Configuration change applied",
  "entitySelector": "type(HOST),tag(\"role:webserver\")",
  "properties": {
    "configuration": "nginx.conf",
    "change": "Increased worker_connections to 4096"
  }
}
```

---

## 4.2 Monaco (Monitoring as Code)

### What Monaco Does

Monaco is Dynatrace's official configuration-as-code tool that manages Dynatrace environment configuration via YAML files in version control.

### Project Structure

```
dynatrace-config/
├── manifest.yaml                # Environment definitions
├── projects/
│   ├── _global/                 # Shared across all environments
│   │   ├── alerting-profile/
│   │   │   ├── config.yaml
│   │   │   └── profile.json
│   │   ├── management-zone/
│   │   │   └── config.yaml
│   │   └── auto-tag/
│   │       └── config.yaml
│   ├── production/              # Production-specific
│   │   ├── dashboard/
│   │   │   ├── config.yaml
│   │   │   └── dashboard.json
│   │   ├── slo/
│   │   │   └── config.yaml
│   │   └── notification/
│   │       └── config.yaml
│   └── staging/
│       └── ...
└── delete.yaml                  # Configs to remove
```

### Manifest

```yaml
# manifest.yaml
manifestVersion: "1.0"

projects:
  - name: global
    path: projects/_global
  - name: production
    path: projects/production
  - name: staging
    path: projects/staging

environmentGroups:
  - name: production
    environments:
      - name: prod-us
        url:
          type: environment
          value: "https://abc123.live.dynatrace.com"
        auth:
          token:
            name: DT_PROD_US_TOKEN
  - name: staging
    environments:
      - name: stg-us
        url:
          type: environment
          value: "https://def456.live.dynatrace.com"
        auth:
          token:
            name: DT_STG_US_TOKEN
```

### Configuration Examples

```yaml
# projects/_global/auto-tag/config.yaml
configs:
  - id: tag-environment
    type:
      settings:
        schema: builtin:tags.auto-tagging
        scope: environment
    config:
      name: Environment Tag
      template: tag-environment.json

  - id: tag-team-owner
    type:
      settings:
        schema: builtin:tags.auto-tagging
        scope: environment
    config:
      name: Team Owner Tag
      template: tag-team-owner.json
```

```json
// tag-environment.json
{
  "name": "env",
  "rules": [
    {
      "type": "ME",
      "enabled": true,
      "valueFormat": "{Host:Environment}",
      "propagationTypes": ["SERVICE_TO_PROCESS_GROUP_LIKE", "PROCESS_GROUP_TO_HOST"],
      "conditions": [
        {
          "key": { "attribute": "HOST_TAGS" },
          "comparisonInfo": {
            "type": "TAG",
            "operator": "TAG_KEY_EQUALS",
            "value": { "context": "CONTEXTLESS", "key": "env" }
          }
        }
      ]
    }
  ]
}
```

### Monaco CLI

```bash
# Deploy configuration
monaco deploy manifest.yaml --environment prod-us

# Deploy specific project
monaco deploy manifest.yaml --project production --environment prod-us

# Dry run (preview changes)
monaco deploy manifest.yaml --environment prod-us --dry-run

# Download existing configuration
monaco download --environment prod-us \
  --url "https://abc123.live.dynatrace.com" \
  --token "$DT_TOKEN" \
  --output-folder downloaded-config/

# Delete configurations
monaco delete manifest.yaml --file delete.yaml
```

---

## 4.3 Terraform Provider

```hcl
terraform {
  required_providers {
    dynatrace = {
      source  = "dynatrace-oss/dynatrace"
      version = "~> 1.0"
    }
  }
}

provider "dynatrace" {
  dt_env_url   = var.dynatrace_env_url
  dt_api_token = var.dynatrace_api_token
}

# Management Zone
resource "dynatrace_management_zone_v2" "production" {
  name = "Production"
  rules {
    rule {
      type    = "ME"
      enabled = true
      entity_selector = "type(HOST),tag(\"env:production\")"
    }
    rule {
      type    = "ME"
      enabled = true
      entity_selector = "type(SERVICE),tag(\"env:production\")"
    }
  }
}

# SLO
resource "dynatrace_slo_v2" "api_availability" {
  name            = "API Service Availability"
  enabled         = true
  evaluation_type = "AGGREGATE"
  metric_name     = "func:slo.api_availability"
  
  metric_expression = "(100)*(builtin:service.errors.server.successCount:splitBy())/(builtin:service.requestCount.server:splitBy())"
  
  filter = "type(\"SERVICE\"),entityName(\"api-service\")"
  
  target    = 99.9
  warning   = 99.95
  timeframe = "-30d"
  
  error_budget_burn_rate {
    burn_rate_visualization_enabled = true
    fast_burn_threshold             = 10
  }
}

# Alerting Profile
resource "dynatrace_alerting" "production_alerts" {
  name = "Production Alerting"
  
  rules {
    rule {
      delay_in_minutes = 0
      severity_level   = "AVAILABILITY"
      tag_filter {
        include_mode = "INCLUDE_ALL"
        tag_filters {
          context = "CONTEXTLESS"
          key     = "env"
          value   = "production"
        }
      }
    }
    rule {
      delay_in_minutes = 5
      severity_level   = "ERROR"
      tag_filter {
        include_mode = "INCLUDE_ALL"
        tag_filters {
          context = "CONTEXTLESS"
          key     = "env"
          value   = "production"
        }
      }
    }
  }
}

# Notification — Slack
resource "dynatrace_slack_notification" "production_slack" {
  active  = true
  name    = "Production Slack Alerts"
  profile = dynatrace_alerting.production_alerts.id
  url     = var.slack_webhook_url
  channel = "#production-alerts"
  message = "{ProblemTitle} on {ImpactedEntity}\nSeverity: {ProblemSeverity}\nDetails: {ProblemURL}"
}

# Dashboard
resource "dynatrace_json_dashboard" "service_overview" {
  contents = file("${path.module}/dashboards/service-overview.json")
}
```

---

## 4.4 Workflows and Automations

### Dynatrace Workflows (AutomationEngine)

```yaml
# Workflow: Auto-remediation for high CPU
trigger:
  type: davis-problem
  config:
    categories:
      - RESOURCE_CONTENTION
    entityTags:
      - key: env
        value: production

tasks:
  - name: get_problem_details
    action: dynatrace.automations:run-javascript
    input:
      script: |
        const problem = execution.params.event;
        const entityId = problem.impactedEntities[0].entity.entityId;
        return { entityId, problemId: problem.problemId };

  - name: check_autoscaling
    action: dynatrace.automations:http-function
    input:
      url: "https://api.example.com/scaling/status"
      method: GET
      headers:
        Authorization: "Bearer {{secrets.API_TOKEN}}"
    conditions:
      - "{{ result('get_problem_details').entityId }}"

  - name: scale_up
    action: dynatrace.automations:http-function
    input:
      url: "https://api.example.com/scaling/up"
      method: POST
      body: |
        {
          "service": "{{ result('get_problem_details').entityId }}",
          "increment": 2
        }
    conditions:
      - "{{ result('check_autoscaling').json.canScale == true }}"

  - name: notify_slack
    action: dynatrace.slack:send-message
    input:
      channel: "#platform-alerts"
      message: |
        🔄 Auto-scaled service due to CPU contention
        Problem: {{ result('get_problem_details').problemId }}
        Action: Scaled up by 2 instances
```

---

## 4.5 OpenTelemetry Integration

```yaml
# OpenTelemetry Collector config for Dynatrace export
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 10s
    send_batch_size: 1000
  
  resource:
    attributes:
      - key: dt.security_context
        value: "production"
        action: upsert

exporters:
  otlphttp/dynatrace:
    endpoint: "https://{env-id}.live.dynatrace.com/api/v2/otlp"
    headers:
      Authorization: "Api-Token dt0c01.xxxxx.yyyyy"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlphttp/dynatrace]
    metrics:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlphttp/dynatrace]
    logs:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlphttp/dynatrace]
```

---

## 4.6 CI/CD Integration

### Deployment Events in Jenkins

```groovy
pipeline {
    agent any
    environment {
        DT_URL = credentials('dynatrace-url')
        DT_TOKEN = credentials('dynatrace-token')
    }
    stages {
        stage('Deploy') {
            steps {
                sh 'kubectl apply -f manifests/'
            }
            post {
                success {
                    script {
                        def payload = """{
                            "eventType": "CUSTOM_DEPLOYMENT",
                            "title": "Deployed ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                            "entitySelector": "type(SERVICE),entityName(\\"${env.SERVICE_NAME}\\")",
                            "properties": {
                                "dt.event.deployment.name": "${env.SERVICE_NAME}",
                                "dt.event.deployment.version": "${env.VERSION}",
                                "dt.event.deployment.ci_back_link": "${env.BUILD_URL}",
                                "dt.event.deployment.remediation_action_link": "${env.BUILD_URL}rollback"
                            }
                        }"""
                        
                        httpRequest(
                            url: "${DT_URL}/api/v2/events/ingest",
                            httpMode: 'POST',
                            customHeaders: [[name: 'Authorization', value: "Api-Token ${DT_TOKEN}"]],
                            requestBody: payload,
                            contentType: 'APPLICATION_JSON'
                        )
                    }
                }
            }
        }
    }
}
```

### Quality Gate with Site Reliability Guardian

```yaml
# GitHub Actions — Dynatrace quality gate
- name: Dynatrace Quality Gate
  uses: dynatrace/quality-gate-action@v1
  with:
    dt-url: ${{ secrets.DT_URL }}
    dt-token: ${{ secrets.DT_TOKEN }}
    guardian-id: "guardian-uuid"
    timeframe: "now-30m"
    variables: |
      service_name=api-service
      version=${{ github.sha }}
```

---

*Next: [Part 5 — Enterprise Patterns](05-enterprise-patterns.md)*
