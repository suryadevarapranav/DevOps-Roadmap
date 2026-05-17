# Part 3: APM and Distributed Tracing

## Table of Contents
- [APM Architecture](#apm-architecture)
- [Instrumentation](#instrumentation)
- [Trace Search and Analytics](#trace-search-and-analytics)
- [Service Catalog and Map](#service-catalog-and-map)
- [Continuous Profiler](#continuous-profiler)
- [Error Tracking](#error-tracking)
- [Deployment Tracking](#deployment-tracking)
- [Runtime Metrics](#runtime-metrics)
- [Span-Based Metrics](#span-based-metrics)
- [Sampling and Retention](#sampling-and-retention)

---

## APM Architecture

### Data Flow

```
Application (Instrumented)
    ↓
Tracing Library
    ↓ (generates spans for each operation)
Span Buffer (in-process)
    ↓ (batches spans)
Trace Agent (localhost:8126)
    ↓ (sampling decisions, aggregation)
Datadog Backend
    ↓
┌───────────────────┬───────────────────┐
│  Indexed Traces   │  Ingested Traces  │
│  (searchable)     │  (metrics only)   │
└───────────────────┴───────────────────┘
```

### Core Concepts

**Trace**: Complete request journey across services
**Span**: Single operation within a trace (e.g., HTTP request, DB query)
**Service**: Logical grouping of processes (e.g., "payment-api")
**Resource**: Specific endpoint or operation (e.g., "POST /v1/checkout")

**Span Structure**:
```json
{
  "trace_id": "1234567890",
  "span_id": "9876543210",
  "parent_id": "1111111111",
  "service": "payment-api",
  "name": "http.request",
  "resource": "POST /v1/checkout",
  "start": 1640000000000000000,
  "duration": 125000000,  // nanoseconds (125ms)
  "error": 0,
  "meta": {
    "http.method": "POST",
    "http.url": "/v1/checkout",
    "http.status_code": "200",
    "env": "production",
    "version": "2.3.1"
  },
  "metrics": {
    "http.response_size": 1024
  }
}
```

### Agent Configuration

**datadog.yaml**:
```yaml
apm_config:
  enabled: true
  
  # Receiver configuration
  receiver_port: 8126
  receiver_socket: /var/run/datadog/apm.socket
  apm_non_local_traffic: true  # Accept traces from containers
  
  # Sampling
  max_traces_per_second: 10  # Per agent instance
  errors_per_second: 100     # Always keep errors
  
  # Analyzed spans (retained for 15 days)
  analyzed_spans:
    "payment-api|http.request": 1.0       # 100% retention
    "user-api|http.request": 0.1          # 10% retention
    "database|postgres.query": 0.01       # 1% retention
  
  # Resource filtering
  ignore_resources:
    - "GET /health"
    - "GET /ping"
    - "GET /metrics"
  
  # Obfuscation (sensitive data removal)
  obfuscation:
    elasticsearch:
      enabled: true
      keep_values:
        - "user_id"
        - "email"
    mongodb:
      enabled: true
      keep_values:
        - "uid"
    http:
      remove_query_string: true
      remove_paths_with_digits: false
    redis:
      enabled: true
    memcached:
      enabled: true
  
  # Replace rules (regex-based obfuscation)
  replace_tags:
    - name: "http.url"
      pattern: "token=([^&]+)"
      repl: "token=***"
    - name: "email"
      pattern: "([a-zA-Z0-9._%+-]+)@([a-zA-Z0-9.-]+\\.[a-zA-Z]{2,})"
      repl: "***@$2"
  
  # Filtering by tags
  filter_tags:
    require:
      - "env"
    reject:
      - "http.useragent"
```

---

## Instrumentation

### Automatic Instrumentation

Datadog provides auto-instrumentation for major languages. No code changes required for common frameworks.

#### Java (Datadog Java Agent)

**Installation**:
```bash
# Download tracer
wget -O dd-java-agent.jar https://dtdg.co/latest-java-tracer

# Run application with tracer
java -javaagent:/path/to/dd-java-agent.jar \
  -Ddd.service=payment-api \
  -Ddd.env=production \
  -Ddd.version=2.3.1 \
  -Ddd.agent.host=localhost \
  -Ddd.agent.port=8126 \
  -Ddd.logs.injection=true \
  -Ddd.profiling.enabled=true \
  -Ddd.trace.sample.rate=1.0 \
  -jar app.jar
```

**Supported Frameworks**:
- Spring Boot, Spring Web MVC, Spring WebFlux
- Servlet API (Tomcat, Jetty, Undertow)
- JAX-RS (Jersey, RESTEasy)
- JDBC, Hibernate, JPA
- Apache HTTP Client, OkHttp
- Kafka, RabbitMQ, AWS SDK
- Redis (Jedis, Lettuce)
- MongoDB, Cassandra, Elasticsearch

**Kubernetes Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
spec:
  template:
    metadata:
      labels:
        tags.datadoghq.com/env: "production"
        tags.datadoghq.com/service: "payment-api"
        tags.datadoghq.com/version: "2.3.1"
    spec:
      containers:
      - name: app
        image: payment-api:2.3.1
        env:
        - name: JAVA_TOOL_OPTIONS
          value: "-javaagent:/datadog/dd-java-agent.jar"
        - name: DD_ENV
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/env']
        - name: DD_SERVICE
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/service']
        - name: DD_VERSION
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/version']
        - name: DD_AGENT_HOST
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: DD_LOGS_INJECTION
          value: "true"
        - name: DD_PROFILING_ENABLED
          value: "true"
        volumeMounts:
        - name: datadog-tracer
          mountPath: /datadog
      initContainers:
      - name: datadog-tracer-init
        image: gcr.io/datadoghq/dd-lib-java-init:latest
        command:
        - sh
        - -c
        - "cp /datadog-init/dd-java-agent.jar /datadog/"
        volumeMounts:
        - name: datadog-tracer
          mountPath: /datadog
      volumes:
      - name: datadog-tracer
        emptyDir: {}
```

#### Python (ddtrace)

**Installation**:
```bash
pip install ddtrace
```

**Run with Automatic Instrumentation**:
```bash
DD_SERVICE=payment-api \
DD_ENV=production \
DD_VERSION=2.3.1 \
DD_AGENT_HOST=localhost \
DD_LOGS_INJECTION=true \
DD_PROFILING_ENABLED=true \
ddtrace-run python app.py
```

**Supported Frameworks**:
- Django, Flask, FastAPI
- Celery, RQ
- SQLAlchemy, psycopg2, pymongo
- Redis, boto3 (AWS SDK)
- requests, aiohttp
- Kafka (kafka-python)

**Manual Import** (more control):
```python
from ddtrace import patch_all, tracer

# Patch all supported libraries
patch_all()

# Configure tracer
tracer.configure(
    hostname='localhost',
    port=8126,
)

# Flask example
from flask import Flask
app = Flask(__name__)

@app.route('/checkout')
def checkout():
    # Automatically traced
    return process_checkout()
```

#### Node.js (dd-trace-js)

**Installation**:
```bash
npm install --save dd-trace
```

**Initialization** (must be first import):
```javascript
// tracer.js
const tracer = require('dd-trace').init({
  service: 'payment-api',
  env: process.env.DD_ENV || 'production',
  version: process.env.DD_VERSION || '2.3.1',
  hostname: process.env.DD_AGENT_HOST || 'localhost',
  port: 8126,
  logInjection: true,
  profiling: true,
  runtimeMetrics: true,
  analytics: true
});

module.exports = tracer;

// app.js
require('./tracer');  // MUST be first
const express = require('express');
const app = express();

app.get('/checkout', (req, res) => {
  // Automatically traced
  res.json({ status: 'ok' });
});
```

**Supported Frameworks**:
- Express, Fastify, Koa, Hapi
- HTTP, HTTPS, HTTP2
- MongoDB, MySQL, PostgreSQL, Redis
- AWS SDK, Elasticsearch
- Kafka, RabbitMQ

#### Go (dd-trace-go)

**Installation**:
```bash
go get gopkg.in/DataDog/dd-trace-go.v1/ddtrace/tracer
```

**Manual Instrumentation** (required for Go):
```go
package main

import (
    "net/http"
    "gopkg.in/DataDog/dd-trace-go.v1/ddtrace/tracer"
    httptrace "gopkg.in/DataDog/dd-trace-go.v1/contrib/net/http"
)

func main() {
    // Start tracer
    tracer.Start(
        tracer.WithService("payment-api"),
        tracer.WithEnv("production"),
        tracer.WithServiceVersion("2.3.1"),
        tracer.WithAgentAddr("localhost:8126"),
        tracer.WithRuntimeMetrics(),
        tracer.WithProfilerCodeHotspots(true),
        tracer.WithProfilerEndpoints(true),
    )
    defer tracer.Stop()
    
    // Wrap HTTP handler
    mux := httptrace.NewServeMux()
    mux.HandleFunc("/checkout", checkoutHandler)
    
    http.ListenAndServe(":8080", mux)
}

func checkoutHandler(w http.ResponseWriter, r *http.Request) {
    // Create custom span
    span, ctx := tracer.StartSpanFromContext(r.Context(), "process.checkout")
    defer span.Finish()
    
    // Add span tags
    span.SetTag("user.id", "12345")
    span.SetTag("amount", 99.99)
    
    // Business logic
    err := processPayment(ctx)
    if err != nil {
        span.SetTag("error", err)
        http.Error(w, err.Error(), 500)
        return
    }
    
    w.Write([]byte("Success"))
}

func processPayment(ctx context.Context) error {
    span, _ := tracer.StartSpanFromContext(ctx, "payment.process")
    defer span.Finish()
    
    // Payment logic
    return nil
}
```

**Supported Libraries**:
- net/http, gorilla/mux, gin-gonic/gin, echo
- database/sql, GORM, MongoDB, Redis
- gRPC, AWS SDK, Elasticsearch
- Kafka (Sarama)

#### .NET (Datadog .NET Tracer)

**Installation** (Windows):
```powershell
# Download and run installer
https://github.com/DataDog/dd-trace-dotnet/releases

# Set environment variables
$env:CORECLR_ENABLE_PROFILING=1
$env:CORECLR_PROFILER="{846F5F1C-F9AE-4B07-969E-05C26BC060D8}"
$env:DD_SERVICE="payment-api"
$env:DD_ENV="production"
$env:DD_VERSION="2.3.1"
```

**Installation** (Linux):
```bash
# Download tracer
wget https://github.com/DataDog/dd-trace-dotnet/releases/download/v2.35.0/datadog-dotnet-apm-2.35.0.tar.gz
tar -xzf datadog-dotnet-apm-2.35.0.tar.gz -C /opt/datadog

# Set environment variables
export CORECLR_ENABLE_PROFILING=1
export CORECLR_PROFILER={846F5F1C-F9AE-4B07-969E-05C26BC060D8}
export CORECLR_PROFILER_PATH=/opt/datadog/Datadog.Trace.ClrProfiler.Native.so
export DD_DOTNET_TRACER_HOME=/opt/datadog
export DD_SERVICE=payment-api
export DD_ENV=production
export DD_VERSION=2.3.1
```

**Supported Frameworks**:
- ASP.NET Core, ASP.NET MVC, Web API
- ADO.NET, Entity Framework, Dapper
- HttpClient, RestSharp
- MongoDB, Redis, Elasticsearch
- Kafka, RabbitMQ

### Manual Instrumentation

**When to Use Manual Instrumentation**:
1. Unsupported frameworks
2. Custom business operations
3. Background jobs
4. Internal service calls
5. Database queries not auto-traced

**Python Custom Spans**:
```python
from ddtrace import tracer

@tracer.wrap(service='payment-api', resource='process_payment')
def process_payment(user_id, amount):
    # Create child span
    with tracer.trace('payment.validate', service='payment-api') as span:
        span.set_tag('user.id', user_id)
        span.set_tag('amount', amount)
        span.set_metric('payment.amount', amount)
        
        # Business logic
        if amount > 10000:
            span.set_tag('high_value', True)
        
        validate_payment(user_id, amount)
    
    # Another child span
    with tracer.trace('payment.charge', service='payment-api') as span:
        span.set_tag('payment.gateway', 'stripe')
        charge_card(user_id, amount)
    
    return True

# Async/await support
async def async_operation():
    with tracer.trace('async.operation'):
        await some_async_call()
```

**Java Custom Spans**:
```java
import datadog.trace.api.Trace;
import datadog.trace.api.DDTags;
import io.opentracing.Span;
import io.opentracing.util.GlobalTracer;

public class PaymentService {
    
    @Trace(operationName = "payment.process", resourceName = "processPayment")
    public boolean processPayment(String userId, double amount) {
        Span span = GlobalTracer.get().activeSpan();
        if (span != null) {
            span.setTag("user.id", userId);
            span.setTag("amount", amount);
            span.setTag(DDTags.SERVICE_NAME, "payment-api");
        }
        
        // Create manual child span
        Span childSpan = GlobalTracer.get()
            .buildSpan("payment.validate")
            .asChildOf(span)
            .start();
        
        try {
            validatePayment(userId, amount);
        } catch (Exception e) {
            childSpan.setTag(DDTags.ERROR, true);
            childSpan.setTag(DDTags.ERROR_MSG, e.getMessage());
            throw e;
        } finally {
            childSpan.finish();
        }
        
        return true;
    }
}
```

**Node.js Custom Spans**:
```javascript
const tracer = require('./tracer');

async function processPayment(userId, amount) {
  const span = tracer.scope().active();
  
  // Create child span
  const childSpan = tracer.startSpan('payment.validate', {
    childOf: span,
    tags: {
      'user.id': userId,
      'amount': amount,
      'service.name': 'payment-api'
    }
  });
  
  try {
    await validatePayment(userId, amount);
    childSpan.setTag('validation.status', 'success');
  } catch (err) {
    childSpan.setTag('error', true);
    childSpan.setTag('error.message', err.message);
    childSpan.setTag('error.stack', err.stack);
    throw err;
  } finally {
    childSpan.finish();
  }
  
  return true;
}

// Wrap entire async function
const processPaymentTraced = tracer.wrap(
  'payment.process',
  { service: 'payment-api', resource: 'processPayment' },
  processPayment
);
```

---

## Trace Search and Analytics

### Query Syntax

**Basic Search**:
```
service:payment-api status:error
```

**Resource Filtering**:
```
resource_name:"POST /v1/checkout"
```

**Duration Filtering**:
```
duration:>2s                    # Slower than 2 seconds
duration:[100ms TO 500ms]       # Between 100ms and 500ms
```

**Tag Filtering**:
```
@http.status_code:500
@user.id:12345
@db.statement:*SELECT*
```

**Combination**:
```
service:payment-api resource_name:POST\ /v1/checkout @http.status_code:>=500 duration:>1s
```

### Query Examples: Trace Search

**1. All Errors in Production**:
```
env:production status:error
```

**2. Slow Database Queries**:
```
service:postgres span_type:sql duration:>500ms
```

**3. Failed Authentication Attempts**:
```
service:auth-api resource_name:"POST /login" @http.status_code:401
```

**4. High-Value Transactions**:
```
service:payment-api @transaction.amount:>10000
```

**5. Traces with Specific User**:
```
@user.id:12345
```

**6. Redis Cache Misses**:
```
service:redis @redis.cache_hit:false
```

**7. Traces Hitting Multiple Databases**:
```
service:api-gateway @db.instance:* @db.instance:postgres @db.instance:mongodb
```

**8. External API Failures**:
```
@http.url:*api.stripe.com* status:error
```

**9. Traces with Retries**:
```
@retry.count:>=3
```

**10. Long-Running Background Jobs**:
```
service:worker span_type:job duration:>1m
```

### Analytics Queries

**Aggregate by Service**:
```
@duration by service
```

**Error Rate by Endpoint**:
```
count(@status:error) by resource_name
```

**Average Latency by Version**:
```
avg(@duration) by version
```

**P95 Latency by Region**:
```
p95(@duration) by @aws.region
```

**Request Count by Status Code**:
```
count(*) by @http.status_code
```

### Advanced Analytics Examples

**11. Error Rate Over Time**:
```
count(@status:error) / count(*) * 100
```
Visualize as timeseries.

**12. Top 10 Slowest Endpoints**:
```
avg(@duration) by resource_name
```
Sort descending, limit 10.

**13. Database Query Performance**:
```
avg(@duration) by @db.statement
```
Filter: `span_type:sql`

**14. Service Throughput**:
```
count(*) by service
```
Aggregate: per minute.

**15. User Journey Analysis**:
```
count(*) by @user.id, resource_name
```
Filter: `@user.id:*`

**16. Deployment Impact**:
```
avg(@duration) by version
```
Compare before/after deployment.

**17. Geographic Performance**:
```
p95(@duration) by @user.country
```

**18. Cache Hit Rate**:
```
count(@redis.cache_hit:true) / count(@redis.cache_hit:*)
```

**19. Payment Method Performance**:
```
avg(@duration) by @payment.method
```

**20. Error Types Distribution**:
```
count(*) by @error.type
```
Filter: `status:error`

---

## Service Catalog and Map

### Service Catalog

**Automatic Discovery**: Services auto-populate when sending traces.

**Service Metadata** (via tags):
```yaml
# Kubernetes labels
tags.datadoghq.com/env: "production"
tags.datadoghq.com/service: "payment-api"
tags.datadoghq.com/version: "2.3.1"
```

**Service Definition** (YAML):
```yaml
# service.datadog.yaml (in repository root)
schema-version: v2.2
dd-service: payment-api

team: payments-team
contacts:
  - type: email
    contact: payments-team@company.com
  - type: slack
    contact: https://company.slack.com/archives/payments

links:
  - name: Runbook
    type: runbook
    url: https://wiki.company.com/payment-api-runbook
  - name: Source Code
    type: repo
    url: https://github.com/company/payment-api
  - name: Dashboard
    type: dashboard
    url: https://app.datadoghq.com/dashboard/abc-123
  - name: Architecture Diagram
    type: doc
    url: https://wiki.company.com/payment-architecture

tags:
  - "cost-center:payments"
  - "criticality:tier1"
  - "compliance:pci-dss"

integrations:
  pagerduty:
    service-url: https://company.pagerduty.com/service-directory/PABCDEF
  opsgenie:
    service-url: https://company.app.opsgenie.com/service/123456

external-resources:
  - name: Payment Gateway
    type: api
    url: https://api.stripe.com

languages:
  - java
  
type: web-service

lifecycle: production

description: |
  Handles all payment processing including credit cards, ACH, and wire transfers.
  Integrates with Stripe, PayPal, and internal fraud detection systems.
```

### Service Map

**Features**:
- Automatic dependency mapping
- Request flow visualization
- Error propagation tracking
- Latency heatmap overlay

**Service Map Filters**:
```
# Filter by environment
env:production

# Filter by service
service:payment-api OR service:user-api

# Show only errors
status:error

# Timeframe
past_15m, past_1h, past_4h, past_1d, past_1w
```

**Dependency Analysis**:
- Upstream services (services calling this service)
- Downstream services (services this service calls)
- Circular dependencies detection
- Orphaned services identification

---

## Continuous Profiler

### Overview

Continuous Profiler collects production profiling data to identify performance bottlenecks:
- CPU usage by method
- Memory allocation
- Heap analysis
- Lock contention
- I/O operations

**Overhead**: <1% CPU, <1% memory

### Configuration

**Java**:
```bash
java -javaagent:dd-java-agent.jar \
  -Ddd.profiling.enabled=true \
  -Ddd.profiling.allocation.enabled=true \
  -Ddd.profiling.heap.enabled=true \
  -jar app.jar
```

**Python**:
```bash
DD_PROFILING_ENABLED=true ddtrace-run python app.py
```

**Node.js**:
```javascript
const tracer = require('dd-trace').init({
  profiling: true
});
```

**Go**:
```go
import "gopkg.in/DataDog/dd-trace-go.v1/profiler"

func main() {
    err := profiler.Start(
        profiler.WithService("payment-api"),
        profiler.WithEnv("production"),
        profiler.WithVersion("2.3.1"),
        profiler.WithProfileTypes(
            profiler.CPUProfile,
            profiler.HeapProfile,
            profiler.BlockProfile,
            profiler.MutexProfile,
            profiler.GoroutineProfile,
        ),
    )
    if err != nil {
        log.Fatal(err)
    }
    defer profiler.Stop()
    
    // Application code
}
```

### Profiling Use Cases

**1. CPU Hotspots**:
- Identify methods consuming most CPU
- Optimize expensive computations
- Find inefficient algorithms

**2. Memory Leaks**:
- Track allocation patterns
- Identify objects not garbage collected
- Find excessive object creation

**3. Lock Contention**:
- Identify synchronized blocks causing delays
- Optimize concurrent access
- Reduce thread blocking

**4. I/O Bottlenecks**:
- Find blocking I/O operations
- Identify disk/network delays
- Optimize file handling

### Profile Types

**CPU Profile**: Wall-clock time per method
**Allocation Profile**: Memory allocated per method
**Heap Profile**: Live objects in memory
**Lock Profile**: Time spent waiting for locks
**Exception Profile**: Exception frequency

### Query Examples: Profiler

**1. Top Methods by CPU**:
Filter by service, sort by CPU time.

**2. Memory Allocations by Endpoint**:
Group by resource name, view allocation profile.

**3. Lock Contention in Database Layer**:
Filter by span name containing "database", view lock profile.

**4. Heap Growth Over Time**:
Compare heap profiles before/after deployment.

**5. Garbage Collection Pressure**:
Analyze heap allocation rate vs GC frequency.

---

## Error Tracking

### Features

- Automatic error aggregation
- Stack trace fingerprinting
- Error grouping by similarity
- Trends and frequency tracking
- Source code linking

### Error Attributes

```
@error.type          # Exception class (e.g., NullPointerException)
@error.message       # Error message
@error.stack         # Full stack trace
@error.source_file   # File where error occurred
@error.line_number   # Line number
```

### Query Examples: Error Tracking

**1. Most Frequent Errors**:
```
status:error
```
Group by `@error.type`.

**2. New Errors (Last 24h)**:
```
status:error @error.first_seen:>now-1d
```

**3. Errors by Service**:
```
status:error
```
Facet by `service`.

**4. Database Errors**:
```
status:error service:postgres
```

**5. Timeout Errors**:
```
status:error @error.type:TimeoutException
```

**6. Errors Affecting Specific User**:
```
status:error @user.id:12345
```

**7. Payment Failures**:
```
service:payment-api status:error @error.type:PaymentDeclinedException
```

**8. Errors with High Impact** (affecting many users):
```
status:error
```
Sort by unique `@user.id` count.

**9. Regression Detection** (errors introduced in new version):
```
status:error version:2.3.1 @error.first_seen:>now-7d
```

**10. Critical Path Errors**:
```
status:error resource_name:"POST /v1/checkout"
```

---

## Deployment Tracking

### Implementation

**Tag Spans with Version**:
```yaml
env:
  - name: DD_VERSION
    value: "2.3.1"
```

**Send Deployment Event via API**:
```python
from datadog_api_client import ApiClient, Configuration
from datadog_api_client.v1.api.events_api import EventsApi
from datadog_api_client.v1.model.event_create_request import EventCreateRequest

configuration = Configuration()
with ApiClient(configuration) as api_client:
    api_instance = EventsApi(api_client)
    
    body = EventCreateRequest(
        title="Deployment: payment-api v2.3.1",
        text="Deployed payment-api version 2.3.1 to production",
        tags=["service:payment-api", "env:production", "version:2.3.1"],
        alert_type="info",
    )
    
    api_instance.create_event(body=body)
```

**Using Datadog CLI**:
```bash
datadog-ci deployment create \
  --service payment-api \
  --env production \
  --version 2.3.1
```

### Deployment Analysis

**Compare Versions**:
- Latency before/after deployment
- Error rate change
- Throughput impact
- Resource usage delta

**Query Examples: Deployment Tracking**:

**1. Latency by Version**:
```
avg(@duration) by version
```

**2. Error Rate by Version**:
```
count(@status:error) by version / count(*) by version
```

**3. Throughput by Version**:
```
count(*) by version
```

**4. Deployment Correlation** (overlay events on graphs):
Dashboard marker showing deployment time.

**5. Rollback Decision** (compare v2.3.0 vs v2.3.1):
```
service:payment-api version:2.3.1
```
vs
```
service:payment-api version:2.3.0
```

---

## Runtime Metrics

### JVM Metrics (Java)

**Heap Memory**:
```
jvm.heap_memory              # Used heap
jvm.heap_memory_max          # Max heap
jvm.heap_memory_committed    # Committed heap
```

**Non-Heap Memory**:
```
jvm.non_heap_memory          # Metaspace, code cache
```

**Garbage Collection**:
```
jvm.gc.cms.count             # CMS GC count
jvm.gc.parnew.time           # ParNew GC time
jvm.gc.g1_young.count        # G1 Young GC count
jvm.gc.g1_old.time           # G1 Old GC time
```

**Threads**:
```
jvm.thread_count             # Active threads
jvm.daemon_thread_count      # Daemon threads
jvm.peak_thread_count        # Peak threads
```

**Query Examples: JVM**:

**1. Heap Utilization**:
```
avg:jvm.heap_memory{*} / avg:jvm.heap_memory_max{*} * 100
```

**2. GC Pressure**:
```
sum:jvm.gc.g1_young.time{*}.as_rate()
```

**3. Thread Pool Exhaustion**:
```
max:jvm.thread_count{*} by {service}
```

### Python Runtime Metrics

**Memory**:
```
runtime.python.mem.rss       # RSS memory
runtime.python.gc.gen0       # Gen 0 collections
```

**Threads**:
```
runtime.python.thread.count  # Active threads
```

### Node.js Runtime Metrics

**Event Loop**:
```
runtime.node.event_loop.delay  # Event loop lag
```

**Memory**:
```
runtime.node.heap.size.used    # Heap used
runtime.node.heap.size.total   # Total heap
```

**Garbage Collection**:
```
runtime.node.gc.pause          # GC pause time
```

### Go Runtime Metrics

**Goroutines**:
```
runtime.go.num_goroutine       # Active goroutines
```

**Memory**:
```
runtime.go.mem.heap_alloc      # Heap allocated
runtime.go.mem.gc_sys          # GC metadata
```

**GC**:
```
runtime.go.gc.pause_ns         # GC pause (ns)
runtime.go.gc.num_gc           # GC runs
```

---

## Span-Based Metrics

### Create Metrics from Spans

**Use Case**: Create metrics for alerting without indexing all spans.

**Configuration**:
```yaml
# datadog.yaml
apm_config:
  analyzed_rate_by_service:
    payment-api|http.request: 0.1  # Index 10%
  
  # But generate metrics from 100% of spans
  computed_stats_enabled: true
```

**Default APM Metrics** (generated from 100% of spans):
```
trace.http.request.hits          # Request count
trace.http.request.errors        # Error count
trace.http.request.duration      # Request duration
trace.http.request.duration.by.service
trace.http.request.duration.by.resource
```

**Custom Span-Based Metrics**:

Create in Datadog UI: APM > Setup > Span-based Metrics

**Example: Payment Amount Metric**:
```
Metric Name: custom.payment.amount
Span Tag: @payment.amount
Aggregation: Distribution
Filter: service:payment-api resource_name:"POST /v1/checkout"
Group By: @payment.method, @user.country
```

**Example: Cache Hit Rate Metric**:
```
Metric Name: custom.cache.hit_rate
Span Tag: @cache.hit
Aggregation: Count
Filter: service:cache-layer
Group By: @cache.type
```

### Query Span-Based Metrics

**1. Request Rate**:
```
sum:trace.http.request.hits{service:payment-api}.as_rate()
```

**2. Error Rate**:
```
sum:trace.http.request.errors{*}.as_rate() / sum:trace.http.request.hits{*}.as_rate()
```

**3. P95 Latency**:
```
p95:trace.http.request.duration{service:payment-api}
```

**4. P99 Latency by Endpoint**:
```
p99:trace.http.request.duration{*} by {resource_name}
```

**5. Custom Payment Amount**:
```
avg:custom.payment.amount{*} by {payment_method}
```

---

## Sampling and Retention

### Sampling Strategies

**Head-Based Sampling** (at Agent):
```yaml
# datadog.yaml
apm_config:
  max_traces_per_second: 10  # Sample rate per agent
```

**Priority Sampling** (automatic):
- Keep 100% of errors
- Keep 100% of traces flagged as important
- Distributed sampling decisions (consistent across services)

**Analyzed Spans** (retention filters):
```yaml
apm_config:
  analyzed_spans:
    "payment-api|http.request": 1.0       # Keep 100%
    "user-api|http.request": 0.1          # Keep 10%
    "database|postgres.query": 0.01       # Keep 1%
    "cache|redis.command": 0.001          # Keep 0.1%
```

### Retention Filters (UI-Based)

**Create Filter in UI**: APM > Setup > Retention Filters

**Example Filters**:

1. **Keep All Errors**:
   - Name: "All Errors"
   - Query: `status:error`
   - Retention: 100%

2. **Keep Slow Requests**:
   - Name: "Slow Requests"
   - Query: `duration:>2s`
   - Retention: 100%

3. **Sample Normal Requests**:
   - Name: "Normal Requests"
   - Query: `service:api status:ok duration:<500ms`
   - Retention: 10%

4. **Keep High-Value Transactions**:
   - Name: "High Value"
   - Query: `service:payment-api @transaction.amount:>10000`
   - Retention: 100%

5. **Keep Specific Endpoints**:
   - Name: "Checkout Endpoint"
   - Query: `resource_name:"POST /v1/checkout"`
   - Retention: 50%

### Cost Optimization

**Strategy**:
1. Ingest 100% of spans (generate complete APM metrics)
2. Index selectively (only what you need to search)
3. Use span-based metrics for alerts (don't need indexed spans)
4. Use retention filters for critical traces

**Cost Calculation**:
```
Monthly Spans: 10 billion
Ingestion Cost: 10,000 million * $1.70 = $17,000

Indexed Spans (5% retention): 500 million
Indexing Cost: 500 million * $1.70 = $850

Total APM Cost: $17,850/month
```

**Optimization Example**:
```yaml
# Reduce indexing, maintain visibility
apm_config:
  # 1% general sampling
  max_traces_per_second: 10
  
  # 100% error retention
  errors_per_second: 1000
  
  # Selective analyzed spans
  analyzed_spans:
    "payment-api|http.request": 0.05      # 5%
    "frontend|web.request": 0.01          # 1%
    "database|postgres.query": 0.001      # 0.1%

# Result: 95% cost reduction, maintain full metrics + error visibility
```

---

## Summary

This APM and tracing section covered:

1. **APM Architecture**: Trace flow from application to backend, sampling, indexing
2. **Instrumentation**: Auto-instrumentation for Java, Python, Node.js, Go, .NET
3. **Trace Search**: Query syntax, 20+ search examples
4. **Service Catalog**: Service metadata, definitions, dependency mapping
5. **Continuous Profiler**: CPU, memory, lock, I/O profiling for production
6. **Error Tracking**: Automatic aggregation, fingerprinting, impact analysis
7. **Deployment Tracking**: Version tagging, deployment events, impact analysis
8. **Runtime Metrics**: JVM, Python, Node.js, Go runtime visibility
9. **Span-Based Metrics**: Generate metrics from 100% of spans for alerting
10. **Sampling Strategies**: Cost optimization through selective retention

**Next**: [Part 4: Log Management](04-log-management.md) - Deep dive into log collection, pipelines, indexing, analytics, and 60+ query examples.
