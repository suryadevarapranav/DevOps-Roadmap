# Part 2: Monitoring and Observability

## Table of Contents

1. [Full-Stack Monitoring Overview](#full-stack-monitoring-overview)
2. [Infrastructure Monitoring](#infrastructure-monitoring)
3. [Process and Service Monitoring](#process-and-service-monitoring)
4. [Application Performance Monitoring](#application-performance-monitoring)
5. [Real User Monitoring (RUM)](#real-user-monitoring-rum)
6. [Synthetic Monitoring](#synthetic-monitoring)
7. [Service Flow Analysis](#service-flow-analysis)
8. [Database Monitoring](#database-monitoring)
9. [Cloud-Native Monitoring](#cloud-native-monitoring)
10. [Network Monitoring](#network-monitoring)
11. [Log Monitoring and Analytics](#log-monitoring-and-analytics)
12. [Custom Metrics and Events](#custom-metrics-and-events)
13. [OpenTelemetry Integration](#opentelemetry-integration)

---

## Full-Stack Monitoring Overview

### Monitoring Layers

Dynatrace provides observability across the entire technology stack:

```
┌─────────────────────────────────────────────┐
│        Business Transactions                 │ ← BizEvents
├─────────────────────────────────────────────┤
│        User Experience                       │ ← RUM, Synthetic
├─────────────────────────────────────────────┤
│        Application Layer                     │ ← APM, Services
├─────────────────────────────────────────────┤
│        Runtime/Middleware                    │ ← Process Groups
├─────────────────────────────────────────────┤
│        Infrastructure                        │ ← Hosts, Cloud
├─────────────────────────────────────────────┤
│        Network                               │ ← Network Zones
└─────────────────────────────────────────────┘
```

### Monitoring Coverage

**Supported Technologies (350+):**

**Application Frameworks:**
- Java: Spring, Spring Boot, Jakarta EE, Micronaut, Quarkus
- .NET: ASP.NET, .NET Core, WCF, Entity Framework
- Node.js: Express, Nest.js, Fastify, Koa
- Python: Django, Flask, FastAPI, Tornado
- PHP: Laravel, Symfony, WordPress, Drupal
- Go: Gin, Echo, Chi (eBPF-based)
- Ruby: Rails, Sinatra

**Web Servers:**
- Apache HTTP Server, Nginx, IIS, Tomcat, Jetty, WildFly

**Databases:**
- Relational: PostgreSQL, MySQL, Oracle, SQL Server, DB2
- NoSQL: MongoDB, Cassandra, Redis, Elasticsearch, DynamoDB
- In-Memory: Redis, Memcached, Hazelcast

**Message Queues:**
- Apache Kafka, RabbitMQ, IBM MQ, ActiveMQ, AWS SQS, Azure Service Bus

**Cloud Platforms:**
- AWS (60+ services), Azure (50+ services), GCP (40+ services)

**Container Orchestrators:**
- Kubernetes, OpenShift, Docker Swarm, Nomad, ECS, AKS, GKE

---

## Infrastructure Monitoring

### Host Monitoring

OneAgent automatically monitors hosts at the operating system level.

**Metrics Collected:**

**CPU:**
- `dt.host.cpu.usage` - Overall CPU utilization (%)
- `dt.host.cpu.user` - User space CPU time
- `dt.host.cpu.system` - Kernel space CPU time
- `dt.host.cpu.iowait` - CPU waiting for I/O
- `dt.host.cpu.steal` - CPU steal time (virtualization)

**Memory:**
- `dt.host.memory.used` - Used memory (bytes)
- `dt.host.memory.available` - Available memory (bytes)
- `dt.host.memory.page_faults` - Page faults per second
- `dt.host.memory.swap.used` - Swap utilization

**Disk:**
- `dt.host.disk.read_time` - Disk read time
- `dt.host.disk.write_time` - Disk write time
- `dt.host.disk.iops_read` - Read IOPS
- `dt.host.disk.iops_write` - Write IOPS
- `dt.host.disk.used` - Disk space used
- `dt.host.disk.available` - Disk space available

**Network:**
- `dt.host.net.bytes_rx` - Bytes received
- `dt.host.net.bytes_tx` - Bytes transmitted
- `dt.host.net.packets_rx` - Packets received
- `dt.host.net.packets_tx` - Packets transmitted
- `dt.host.net.errors` - Network errors

### Host Configuration

**Settings API Configuration:**

```json
{
  "schemaId": "builtin:host.monitoring",
  "scope": "HOST-1234567890ABCDEF",
  "value": {
    "enabled": true,
    "autoUpdate": true,
    "monitoringMode": "FULL_STACK",
    "hostMetadata": {
      "hostGroup": "Production-Web",
      "environment": "Production",
      "tags": [
        {
          "key": "Application",
          "value": "eCommerce"
        },
        {
          "key": "CostCenter",
          "value": "CC-1234"
        }
      ]
    }
  }
}
```

**Host Groups:**

Logical grouping of hosts for management:

```bash
# Set host group during installation
sudo /bin/sh Dynatrace-OneAgent-Linux.sh --set-host-group=Production-Web

# Or via API
curl -X PUT "https://{env-id}.live.dynatrace.com/api/v2/entities/HOST-123/properties" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "properties": {
      "HOST_GROUP": "Production-Web"
    }
  }'
```

### Disk Monitoring

**Anomaly Detection Configuration:**

```json
{
  "schemaId": "builtin:anomaly-detection.infrastructure-disks",
  "scope": "environment",
  "value": {
    "diskLowSpaceDetection": {
      "enabled": true,
      "customThresholds": {
        "enabled": true,
        "freeSpacePercentage": 10
      }
    },
    "diskSlowWritesAndReadsDetection": {
      "enabled": true,
      "customThresholds": {
        "enabled": true,
        "writeAndReadTime": 200
      }
    }
  }
}
```

### Network Interface Monitoring

**Network Zone Configuration:**

Network zones group hosts by network topology:

```json
{
  "schemaId": "builtin:network-zones",
  "scope": "environment",
  "value": {
    "name": "Corporate-Network",
    "description": "Internal corporate network",
    "alternativeZones": [
      "DMZ",
      "External"
    ],
    "numOfConfiguredActiveGates": 2,
    "numOfConfiguredOneAgents": 250
  }
}
```

---

## Process and Service Monitoring

### Process Group Monitoring

OneAgent automatically groups processes into logical Process Groups:

**Process Group Detection:**

```
Apache HTTP Server Process Group
├─ Instance 1: PID 1234 on host-web-01
├─ Instance 2: PID 5678 on host-web-01
├─ Instance 3: PID 2345 on host-web-02
└─ Instance 4: PID 6789 on host-web-02
```

**Grouping Rules:**

Automatic grouping based on:
1. Executable name
2. Command-line arguments
3. Working directory
4. Environment variables
5. Metadata (Kubernetes labels, cloud tags)

**Custom Process Group Detection:**

```json
{
  "schemaId": "builtin:process-group.detection-rule",
  "scope": "environment",
  "value": {
    "name": "eCommerce-Backend",
    "enabled": true,
    "processDefinition": {
      "processNamePattern": "java.*ecommerce.*",
      "condition": {
        "operator": "AND",
        "conditions": [
          {
            "attribute": "PROCESS_COMMAND_LINE",
            "operator": "CONTAINS",
            "value": "spring.profiles.active=production"
          },
          {
            "attribute": "PROCESS_ENV_VAR",
            "operator": "EQUALS",
            "key": "APP_NAME",
            "value": "eCommerce"
          }
        ]
      }
    },
    "hostMetadata": {
      "hostGroup": "Production-Backend"
    }
  }
}
```

### Service Detection

Dynatrace automatically detects services from instrumented processes.

**Service Detection Patterns:**

**Web Services:**
- HTTP endpoints (REST APIs)
- SOAP services
- GraphQL endpoints
- gRPC services

**Background Services:**
- Message queue consumers
- Scheduled jobs
- Background workers

**Service Naming:**

Default naming convention:
```
{Technology} {Endpoint/Class}

Examples:
- Java: "com.example.PaymentService"
- .NET: "PaymentService.ProcessPayment"
- Node.js: "express (/api/payment)"
```

**Custom Service Naming Rules:**

```json
{
  "schemaId": "builtin:service.naming-rules",
  "scope": "environment",
  "value": {
    "name": "Payment Service Naming",
    "enabled": true,
    "format": "{ProcessGroup:Environment}:{Service:WebServiceName}",
    "conditions": [
      {
        "attribute": "PROCESS_GROUP_NAME",
        "operator": "EQUALS",
        "value": "PaymentService"
      }
    ]
  }
}
```

### Deep Process Monitoring

**Configuration:**

```json
{
  "schemaId": "builtin:process-monitoring",
  "scope": "PROCESS_GROUP-1234567890",
  "value": {
    "enabled": true,
    "deepMonitoring": {
      "enabled": true,
      "captureRequestData": true,
      "captureResponseData": true,
      "maxRequestDataLength": 4096,
      "maxResponseDataLength": 4096
    },
    "methodLevelVisibility": {
      "enabled": true,
      "includePatterns": [
        "com.example.service.*",
        "com.example.controller.*"
      ],
      "excludePatterns": [
        "com.example.util.*"
      ]
    }
  }
}
```

---

## Application Performance Monitoring

### Service Metrics

**Request Metrics:**

- `dt.service.request.count` - Request count
- `dt.service.response_time` - Response time (ms)
- `dt.service.failure_rate` - Failure rate (%)
- `dt.service.throughput` - Throughput (req/s)

**Backend Metrics:**

- `dt.service.database.request.count` - Database calls
- `dt.service.database.response_time` - Database response time
- `dt.service.external.request.count` - External API calls
- `dt.service.external.response_time` - External API response time

**Resource Metrics:**

- `dt.service.cpu.usage` - CPU consumption
- `dt.service.memory.used` - Memory usage
- `dt.service.threads.active` - Active threads

### Transaction Tracing

**PurePath Configuration:**

```json
{
  "schemaId": "builtin:service.purepath-capture",
  "scope": "SERVICE-ABC123",
  "value": {
    "enabled": true,
    "captureSettings": {
      "captureRate": 100,
      "captureSlowRequests": true,
      "slowRequestThreshold": 3000,
      "captureErrorRequests": true,
      "captureSqlStatements": true,
      "captureMethodArguments": true
    },
    "storageDuration": 10
  }
}
```

**SQL Statement Capture:**

```json
{
  "schemaId": "builtin:service.database-monitoring",
  "scope": "SERVICE-ABC123",
  "value": {
    "captureSqlStatements": true,
    "captureSqlBoundValues": true,
    "maxStatementLength": 2048,
    "excludePatterns": [
      "SELECT 1",
      "SHOW TABLES"
    ]
  }
}
```

### Request Attributes

Capture custom request attributes for enhanced analysis:

```json
{
  "schemaId": "builtin:request-attributes",
  "scope": "environment",
  "value": {
    "name": "User ID",
    "enabled": true,
    "dataType": "STRING",
    "normalization": "ORIGINAL",
    "aggregation": "LAST",
    "confidential": false,
    "skipPersonalDataMasking": false,
    "sources": [
      {
        "sourceType": "REQUEST_HEADER",
        "parameterName": "X-User-ID",
        "enabled": true
      },
      {
        "sourceType": "REQUEST_PARAMETER",
        "parameterName": "userId",
        "enabled": true
      },
      {
        "sourceType": "JAVA_METHOD",
        "className": "com.example.security.SecurityContext",
        "methodName": "getUserId",
        "enabled": true
      }
    ]
  }
}
```

**Query Request Attributes with DQL:**

```dql
fetch logs
| filter request.attribute.userId == "user123"
| fields timestamp, content, request.attribute.userId
```

### Error Detection

**Custom Error Rules:**

```json
{
  "schemaId": "builtin:service.error-rules",
  "scope": "SERVICE-ABC123",
  "value": {
    "name": "Business Exception Detection",
    "enabled": true,
    "conditions": [
      {
        "attribute": "EXCEPTION_CLASS",
        "operator": "EQUALS",
        "value": "com.example.BusinessException"
      }
    ],
    "impact": "APPLICATION",
    "httpStatusCodes": [400, 422]
  }
}
```

### Failure Rate Anomaly Detection

```json
{
  "schemaId": "builtin:anomaly-detection.services",
  "scope": "environment",
  "value": {
    "failureRateIncrease": {
      "enabled": true,
      "detectionMode": "AUTO",
      "customThresholds": {
        "enabled": true,
        "failureRateIncreasePercent": 50,
        "minimumFailedRequestCount": 10
      }
    },
    "responseTimeIncrease": {
      "enabled": true,
      "detectionMode": "AUTO",
      "customThresholds": {
        "enabled": true,
        "responseTimeIncreasePercent": 100,
        "responseTimeIncreaseMillis": 100,
        "slowestResponseTimeMillis": 1000
      }
    }
  }
}
```

---

## Real User Monitoring (RUM)

### Application Configuration

**Create Web Application:**

```json
{
  "schemaId": "builtin:rum.web.application",
  "scope": "environment",
  "value": {
    "name": "eCommerce Frontend",
    "enabled": true,
    "applicationType": "AUTO_INJECTED",
    "costControlUserSessionPercentage": 100,
    "loadActionKeyPerformanceMetric": "VISUALLY_COMPLETE",
    "xhrActionKeyPerformanceMetric": "RESPONSE_END",
    "sessionReplayConfig": {
      "enabled": true,
      "costControlPercentage": 100,
      "cssResourceCapturingExclusionRules": []
    },
    "realUserMonitoringSettings": {
      "enabled": true,
      "javascriptErrors": true,
      "ajaxMonitoring": true,
      "javascriptFrameworkSupport": {
        "angular": true,
        "react": true,
        "vue": true
      }
    }
  }
}
```

**JavaScript Injection:**

OneAgent automatically injects RUM JavaScript:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Example Page</title>
  <!-- Dynatrace RUM Script Auto-Injected Here -->
  <script type="text/javascript" src="/ruxitagentjs_..."></script>
</head>
<body>
  <!-- Your content -->
</body>
</html>
```

**Manual Injection (SPA/CDN):**

```html
<script type="text/javascript">
(function(){
  var dtrum = window.dtrum;
  if (dtrum) {
    dtrum.enableSessionReplay(true);
    dtrum.identifyUser("user123");
  }
})();
</script>
```

### User Actions

**Action Types:**

1. **Load Actions:** Initial page loads
2. **XHR Actions:** AJAX/Fetch requests
3. **Custom Actions:** Manually defined interactions

**Custom Action Definition:**

```javascript
// JavaScript API for custom actions
if (window.dtrum) {
  // Enter custom action
  var actionId = window.dtrum.enterAction('Checkout Process', 'checkout', 1000);
  
  // Perform checkout logic
  try {
    await processCheckout();
    
    // Report custom metric
    window.dtrum.reportValue(actionId, 'cart.items', cartItems.length);
    window.dtrum.reportValue(actionId, 'cart.total', cartTotal);
    
    // Leave action (success)
    window.dtrum.leaveAction(actionId);
  } catch (error) {
    // Report error
    window.dtrum.reportError(error, actionId);
    window.dtrum.leaveAction(actionId, true);
  }
}
```

### Session Properties

Capture business context:

```javascript
// Set session properties
if (window.dtrum) {
  // User identification
  window.dtrum.identifyUser('user123');
  
  // Custom properties
  window.dtrum.addUserProperty('membershipTier', 'Gold');
  window.dtrum.addUserProperty('region', 'US-East');
  window.dtrum.addUserProperty('experiments', 'checkout-v2,payment-options');
}
```

**Configuration via API:**

```json
{
  "schemaId": "builtin:rum.web.session-properties",
  "scope": "APPLICATION-1234567890",
  "value": {
    "name": "Membership Tier",
    "key": "membershipTier",
    "type": "STRING",
    "origin": "JAVASCRIPT_API",
    "aggregation": "LAST",
    "displayName": "Membership Tier",
    "longStringLength": 200
  }
}
```

### Apdex Configuration

Define application satisfaction thresholds:

```json
{
  "schemaId": "builtin:rum.web.apdex",
  "scope": "APPLICATION-1234567890",
  "value": {
    "tolerable": 3000,
    "frustrating": 12000,
    "considerJavaScriptErrors": true,
    "considerHttpErrors": true
  }
}
```

**Apdex Formula:**

```
Apdex Score = (Satisfied + (Tolerating * 0.5)) / Total
```

### Session Replay

**Configuration:**

```json
{
  "schemaId": "builtin:rum.web.session-replay",
  "scope": "APPLICATION-1234567890",
  "value": {
    "enabled": true,
    "costControlPercentage": 50,
    "enableCSSResourceCapturing": true,
    "contentMaskingSettings": {
      "recordingDataPrivacy": "MASK_USER_INPUT",
      "maskAllUserInputs": true,
      "maskOnlyTextInputs": false
    },
    "excludeUrlPatterns": [
      "/admin/*",
      "/internal/*"
    ]
  }
}
```

**Privacy Controls:**

- `MASK`: Mask all sensitive data
- `MASK_USER_INPUT`: Mask form inputs
- `ALLOW`: Record without masking (use cautiously)

---

## Synthetic Monitoring

### Browser Monitors

**Create Browser Monitor:**

```json
{
  "schemaId": "builtin:synthetic.browser.monitor",
  "scope": "environment",
  "value": {
    "name": "Checkout Flow - Production",
    "enabled": true,
    "frequency": 15,
    "locations": [
      "GEOLOCATION-1234567890",
      "GEOLOCATION-ABCDEF1234"
    ],
    "script": {
      "type": "clickpath",
      "events": [
        {
          "type": "navigate",
          "url": "https://www.example.com"
        },
        {
          "type": "click",
          "locators": [
            {
              "type": "css",
              "value": "button.add-to-cart"
            }
          ],
          "wait": {
            "waitFor": "network_idle"
          }
        },
        {
          "type": "click",
          "locators": [
            {
              "type": "css",
              "value": "a.checkout-link"
            }
          ]
        },
        {
          "type": "javascript",
          "code": "return document.querySelector('.total-price').innerText;"
        }
      ]
    },
    "anomalyDetection": {
      "enabled": true,
      "loadingTimeThresholds": {
        "enabled": true,
        "thresholdMilliseconds": 3000
      }
    }
  }
}
```

**Recorder Script (Export Format):**

```javascript
// Dynatrace Synthetic Script
api.clickPath()
  .navigate("https://www.example.com")
  .click("button.login")
  .type("#username", "testuser")
  .type("#password", "testpass")
  .click("button[type=submit]")
  .waitForElement(".dashboard", 5000)
  .screenshot("dashboard-loaded");
```

### HTTP Monitors

**Create HTTP Monitor:**

```json
{
  "schemaId": "builtin:synthetic.http.monitor",
  "scope": "environment",
  "value": {
    "name": "API Health Check",
    "enabled": true,
    "frequency": 5,
    "locations": [
      "GEOLOCATION-1234567890"
    ],
    "requests": [
      {
        "description": "GET /health",
        "url": "https://api.example.com/health",
        "method": "GET",
        "validation": {
          "rules": [
            {
              "type": "httpStatusCode",
              "passIfFound": true,
              "value": "200"
            },
            {
              "type": "jsonPath",
              "passIfFound": true,
              "jsonPath": "$.status",
              "value": "healthy"
            }
          ]
        }
      },
      {
        "description": "POST /api/orders",
        "url": "https://api.example.com/api/orders",
        "method": "POST",
        "requestHeaders": [
          {
            "name": "Content-Type",
            "value": "application/json"
          },
          {
            "name": "Authorization",
            "value": "Bearer ${API_TOKEN}"
          }
        ],
        "requestBody": "{\"item\":\"test\",\"quantity\":1}",
        "validation": {
          "rules": [
            {
              "type": "httpStatusCode",
              "passIfFound": true,
              "value": "201"
            },
            {
              "type": "responseTime",
              "value": "1000"
            }
          ]
        }
      }
    ]
  }
}
```

### Multi-Step Monitors

**Complex API Flow:**

```json
{
  "schemaId": "builtin:synthetic.http.monitor",
  "scope": "environment",
  "value": {
    "name": "User Registration Flow",
    "requests": [
      {
        "description": "1. Request registration token",
        "url": "https://api.example.com/auth/register/init",
        "method": "POST",
        "extractionRules": [
          {
            "type": "json",
            "jsonPath": "$.token",
            "variableName": "REG_TOKEN"
          }
        ]
      },
      {
        "description": "2. Submit registration",
        "url": "https://api.example.com/auth/register",
        "method": "POST",
        "requestHeaders": [
          {
            "name": "X-Registration-Token",
            "value": "${REG_TOKEN}"
          }
        ],
        "requestBody": "{\"email\":\"test@example.com\",\"password\":\"Test123!\"}",
        "extractionRules": [
          {
            "type": "json",
            "jsonPath": "$.userId",
            "variableName": "USER_ID"
          }
        ]
      },
      {
        "description": "3. Verify user created",
        "url": "https://api.example.com/users/${USER_ID}",
        "method": "GET",
        "validation": {
          "rules": [
            {
              "type": "jsonPath",
              "passIfFound": true,
              "jsonPath": "$.email",
              "value": "test@example.com"
            }
          ]
        }
      }
    ]
  }
}
```

### Private Synthetic Locations

Deploy synthetic monitoring from internal networks:

```bash
# Install Synthetic-enabled ActiveGate
sudo /bin/sh Dynatrace-ActiveGate-Linux.sh --enable-synthetic=true
```

**Configuration:**

```json
{
  "schemaId": "builtin:synthetic.location.private",
  "scope": "environment",
  "value": {
    "name": "Corporate Network - US East",
    "locationId": "PRIVATE_US_EAST",
    "locationDetails": {
      "city": "New York",
      "country": "US",
      "region": "US-East"
    },
    "activeGates": [
      "ACTIVEGATE-1234567890"
    ]
  }
}
```

---

## Service Flow Analysis

### Service Dependencies

Dynatrace automatically maps service dependencies:

```dql
// Query service calls
fetch dt.service.calls
| filter dt.entity.service == "SERVICE-ABC123"
| fields timestamp, 
         dt.entity.service, 
         dt.entity.service.called, 
         request.count,
         response_time.avg
| summarize calls = sum(request.count), 
            avgTime = avg(response_time.avg), 
            by: {dt.entity.service.called}
```

### Distributed Traces

**Query PurePaths:**

```dql
// Find slow distributed traces
fetch dt.distributed_traces
| filter duration > 5000
| filter service.name == "PaymentService"
| fields trace_id, 
         duration,
         span_count,
         error_count,
         root_span_name
| sort duration desc
| limit 100
```

### Backtrace Analysis

Identify callers of a service:

```dql
// Who calls PaymentService?
fetch dt.service.calls
| filter dt.entity.service.called == "SERVICE-PAYMENT123"
| summarize calls = sum(request.count), 
            errors = sum(failure.count),
            avgTime = avg(response_time.avg),
            by: {dt.entity.service}
| fieldsAdd errorRate = errors / calls * 100
| sort calls desc
```

---

## Database Monitoring

### Database Detection

OneAgent automatically monitors database calls from instrumented applications.

**Supported Databases:**

**Relational:**
- PostgreSQL
- MySQL/MariaDB
- Oracle Database
- Microsoft SQL Server
- IBM Db2
- SAP HANA

**NoSQL:**
- MongoDB
- Cassandra
- Redis
- Elasticsearch
- DynamoDB
- Couchbase

### Database Metrics

```dql
// Database response time analysis
fetch dt.service.database.response_time
| filter dt.entity.service == "SERVICE-ABC123"
| summarize avg(value), max(value), count(),
            by: {database.name, database.statement}
| sort avg desc
| limit 50
```

**Statement-Level Monitoring:**

```dql
// Slow SQL statements
fetch dt.service.database.calls
| filter response_time > 1000
| fields timestamp,
         database.name,
         database.statement,
         response_time,
         rows_returned
| sort response_time desc
```

### Database Anomaly Detection

```json
{
  "schemaId": "builtin:anomaly-detection.databases",
  "scope": "environment",
  "value": {
    "databaseConnectionFailures": {
      "enabled": true,
      "detectionMode": "AUTO",
      "customThresholds": {
        "enabled": true,
        "failureRateIncreasePercent": 50,
        "minimumFailedRequestCount": 5
      }
    },
    "slowDatabaseQueries": {
      "enabled": true,
      "detectionMode": "AUTO"
    }
  }
}
```

---

## Cloud-Native Monitoring

### Kubernetes Monitoring

**Operator Installation:**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dynatrace
---
apiVersion: dynatrace.com/v1beta1
kind: DynaKube
metadata:
  name: dynakube
  namespace: dynatrace
spec:
  apiUrl: https://{env-id}.live.dynatrace.com/api
  tokens: oneagent
  oneAgent:
    cloudNativeFullStack:
      enabled: true
      tolerations:
        - effect: NoSchedule
          key: node-role.kubernetes.io/master
          operator: Exists
  activeGate:
    capabilities:
      - routing
      - kubernetes-monitoring
    resources:
      requests:
        cpu: 500m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 1Gi
```

**Kubernetes Metrics:**

```dql
// Pod CPU usage by namespace
fetch dt.kubernetes.pod.cpu.usage
| summarize avg(value), max(value),
            by: {dt.entity.cloud_application_namespace, 
                 dt.entity.cloud_application_workload}
| sort avg desc
```

```dql
// Pod restarts in last 24 hours
fetch dt.kubernetes.pod.restarts
| filter timestamp >= now() - 24h
| summarize restarts = sum(value),
            by: {k8s.namespace.name, k8s.pod.name}
| filter restarts > 0
| sort restarts desc
```

### AWS Monitoring

**Integration Setup:**

```json
{
  "schemaId": "builtin:cloud.aws.credentials",
  "scope": "environment",
  "value": {
    "label": "AWS Production Account",
    "partitionType": "AWS_DEFAULT",
    "authenticationData": {
      "type": "ROLE",
      "accountId": "123456789012",
      "externalId": "dt-aws-integration",
      "iamRole": "Dynatrace-Monitoring-Role"
    },
    "taggedOnly": false,
    "monitoredServices": [
      "EC2",
      "Lambda",
      "RDS",
      "DynamoDB",
      "ECS",
      "EKS",
      "ELB",
      "S3",
      "CloudWatch"
    ]
  }
}
```

**IAM Role Policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "elasticloadbalancing:Describe*",
        "rds:Describe*",
        "rds:ListTagsForResource",
        "lambda:List*",
        "lambda:Get*",
        "dynamodb:List*",
        "dynamodb:Describe*",
        "ecs:List*",
        "ecs:Describe*",
        "eks:List*",
        "eks:Describe*",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:ListMetrics",
        "s3:ListAllMyBuckets",
        "s3:GetBucketLocation",
        "tag:GetResources"
      ],
      "Resource": "*"
    }
  ]
}
```

**AWS Lambda Monitoring:**

```dql
// Lambda function errors
fetch dt.cloud.lambda.errors
| filter timestamp >= now() - 1h
| summarize errors = sum(value),
            by: {aws.lambda.function.name, aws.region}
| filter errors > 0
| sort errors desc
```

### Azure Monitoring

**Integration:**

```json
{
  "schemaId": "builtin:cloud.azure.credentials",
  "scope": "environment",
  "value": {
    "label": "Azure Production Subscription",
    "appId": "12345678-1234-1234-1234-123456789012",
    "directoryId": "87654321-4321-4321-4321-210987654321",
    "key": "${AZURE_CLIENT_SECRET}",
    "monitorOnlyTaggedEntities": false,
    "monitoredServices": [
      "VirtualMachines",
      "AppServices",
      "SqlDatabases",
      "CosmosDB",
      "AKS",
      "Functions",
      "LoadBalancers",
      "Storage"
    ]
  }
}
```

### GCP Monitoring

**Service Account Setup:**

```json
{
  "schemaId": "builtin:cloud.gcp.credentials",
  "scope": "environment",
  "value": {
    "label": "GCP Production Project",
    "projectId": "my-project-id",
    "serviceAccountKey": "${GCP_SERVICE_ACCOUNT_JSON}",
    "monitoredServices": [
      "ComputeEngine",
      "CloudFunctions",
      "CloudSQL",
      "GKE",
      "CloudRun",
      "LoadBalancing",
      "CloudStorage"
    ]
  }
}
```

---

## Network Monitoring

### Network Traffic Analysis

OneAgent monitors network connections:

```dql
// Network connection analysis
fetch dt.host.network.connections
| filter timestamp >= now() - 1h
| summarize bytes_sent = sum(bytes_tx),
            bytes_received = sum(bytes_rx),
            connections = count(),
            by: {dt.entity.host, destination.ip, destination.port}
| sort bytes_sent desc
| limit 100
```

### Network Performance

```dql
// Network latency analysis
fetch dt.network.performance
| filter timestamp >= now() - 6h
| fields timestamp,
         source.host,
         destination.host,
         latency,
         packet_loss_rate
| filter latency > 100 or packet_loss_rate > 0.01
| sort latency desc
```

---

## Log Monitoring and Analytics

### Log Ingestion

**OneAgent Log Collection:**

```json
{
  "schemaId": "builtin:logmonitoring.oneagent-log-source",
  "scope": "HOST-1234567890",
  "value": {
    "enabled": true,
    "sources": [
      {
        "sourceType": "LOG_PATH_PATTERN",
        "logPathPattern": "/var/log/app/*.log",
        "logFormat": "JSON"
      },
      {
        "sourceType": "LOG_PATH_PATTERN",
        "logPathPattern": "/var/log/nginx/access.log",
        "logFormat": "NGINX"
      },
      {
        "sourceType": "CONTAINER_LOGS",
        "containerNamePattern": "*",
        "includeSystemContainers": false
      }
    ]
  }
}
```

### Log Processing

**Log Processing Rules:**

```json
{
  "schemaId": "builtin:logmonitoring.log-processing-rule",
  "scope": "environment",
  "value": {
    "name": "Parse JSON Application Logs",
    "enabled": true,
    "matcher": "matchesValue(content, \"*{*}*\")",
    "processor": {
      "type": "PARSE_JSON",
      "jsonPath": "$"
    }
  }
}
```

**Custom Attribute Extraction:**

```json
{
  "schemaId": "builtin:logmonitoring.log-custom-attribute",
  "scope": "environment",
  "value": {
    "name": "Extract User ID",
    "key": "user.id",
    "enabled": true,
    "extractionRule": {
      "type": "REGEX",
      "pattern": "user_id=(\\w+)",
      "matchGroup": 1
    }
  }
}
```

### Log Queries

```dql
// Error logs with stack traces
fetch logs
| filter status == "ERROR"
| filter timestamp >= now() - 1h
| parse content, "LD 'Exception:' SPACE exception:WORD"
| summarize count(),
            by: {exception, dt.entity.service}
| sort count desc
```

```dql
// Application logs by severity
fetch logs
| filter dt.entity.service == "SERVICE-ABC123"
| filter timestamp >= now() - 24h
| summarize count(),
            by: {bin(timestamp, 1h), loglevel}
| sort timestamp desc
```

---

## Custom Metrics and Events

### Metric Ingestion API

**POST Metrics:**

```bash
curl -X POST "https://{env-id}.live.dynatrace.com/api/v2/metrics/ingest" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: text/plain" \
  -d 'custom.checkout.cart_value,environment=production,region=us-east gauge,125.50
custom.checkout.items_count,environment=production,region=us-east count,delta=5
custom.checkout.processing_time,environment=production,region=us-east gauge,234.5'
```

**Metric Format:**

```
metric.key,dimension1=value1,dimension2=value2 metric_type,value timestamp
```

### Custom Events API

```bash
curl -X POST "https://{env-id}.live.dynatrace.com/api/v2/events/ingest" \
  -H "Authorization: Api-Token {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "eventType": "CUSTOM_DEPLOYMENT",
    "title": "Application Deployment",
    "entitySelector": "type(SERVICE),entityName(\"PaymentService\")",
    "properties": {
      "version": "2.5.0",
      "deployer": "jenkins",
      "environment": "production"
    }
  }'
```

---

## OpenTelemetry Integration

### OTLP Ingestion

**Configuration:**

```yaml
# OpenTelemetry Collector Config
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

exporters:
  otlphttp:
    endpoint: "https://{env-id}.live.dynatrace.com/api/v2/otlp"
    headers:
      Authorization: "Api-Token ${DT_API_TOKEN}"

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [otlphttp]
    metrics:
      receivers: [otlp]
      exporters: [otlphttp]
    logs:
      receivers: [otlp]
      exporters: [otlphttp]
```

**Application Instrumentation:**

```python
# Python OpenTelemetry to Dynatrace
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

provider = TracerProvider()
processor = BatchSpanProcessor(
    OTLPSpanExporter(
        endpoint="https://{env-id}.live.dynatrace.com/api/v2/otlp/v1/traces",
        headers={"Authorization": f"Api-Token {api_token}"}
    )
)
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)
```

---

## Summary

This chapter covered comprehensive monitoring capabilities:

**Key Takeaways:**

1. **Full-Stack Coverage:** Infrastructure to application to user experience
2. **Auto-Instrumentation:** OneAgent eliminates manual configuration
3. **RUM:** Complete user journey visibility with session replay
4. **Synthetic:** Proactive monitoring from global locations
5. **Cloud-Native:** Deep Kubernetes, AWS, Azure, GCP integration
6. **Logs:** Centralized log analytics with intelligent parsing
7. **OpenTelemetry:** Standards-based ingestion for flexibility

**Next Steps:**

Part 3 will provide an extensive DQL deep-dive with 50+ production-ready queries for analyzing all the data collected by these monitoring capabilities.
