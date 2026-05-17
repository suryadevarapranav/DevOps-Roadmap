# Part 2: Infrastructure Monitoring

## Table of Contents
- [Host Metrics and System Checks](#host-metrics-and-system-checks)
- [Container Monitoring](#container-monitoring)
- [Kubernetes Monitoring](#kubernetes-monitoring)
- [Live Containers and Processes](#live-containers-and-processes)
- [Network Performance Monitoring](#network-performance-monitoring)
- [Cloud Integrations](#cloud-integrations)
- [Custom Metrics](#custom-metrics)
- [Dashboards and Visualization](#dashboards-and-visualization)
- [Advanced Query Patterns](#advanced-query-patterns)

---

## Host Metrics and System Checks

### Core System Metrics

The Datadog Agent automatically collects system-level metrics from every host:

**CPU Metrics**:
```
system.cpu.user       # % CPU time in user space
system.cpu.system     # % CPU time in kernel space
system.cpu.idle       # % CPU time idle
system.cpu.iowait     # % CPU time waiting for I/O
system.cpu.stolen     # % CPU time stolen (VMs only)
system.cpu.guest      # % CPU time running guest VMs
```

**Memory Metrics**:
```
system.mem.total      # Total physical memory (bytes)
system.mem.used       # Used memory (bytes)
system.mem.usable     # Available memory (bytes)
system.mem.pct_usable # % of memory available
system.mem.cached     # Cache memory (bytes)
system.mem.buffered   # Buffer memory (bytes)
```

**Disk Metrics**:
```
system.disk.used      # Disk space used (bytes)
system.disk.free      # Disk space free (bytes)
system.disk.in_use    # % disk utilization
system.disk.read_time # Time spent reading
system.disk.write_time # Time spent writing
system.io.r_await     # Average read wait time (ms)
system.io.w_await     # Average write wait time (ms)
```

**Network Metrics**:
```
system.net.bytes_sent     # Bytes sent
system.net.bytes_rcvd     # Bytes received
system.net.packets_sent   # Packets sent
system.net.packets_rcvd   # Packets received
system.net.tcp.retrans_segs # TCP retransmissions
system.net.tcp.established  # Established TCP connections
```

### Query Examples: Host Metrics

**1. Aggregate CPU Usage Across All Production Hosts**:
```
avg:system.cpu.user{env:production} by {availability_zone}
```

**2. Top 10 Hosts by Memory Usage**:
```
top(avg:system.mem.pct_usable{*} by {host}, 10, 'min', 'asc')
```

**3. Disk Usage with Forecast**:
```
forecast(avg:system.disk.in_use{device:/dev/xvda1,env:prod}, 'linear', 4)
```
This forecasts disk usage 4 weeks ahead.

**4. Network Throughput (MB/s)**:
```
(avg:system.net.bytes_sent{host:web-01}.as_rate() + avg:system.net.bytes_rcvd{host:web-01}.as_rate()) / 1000000
```

**5. CPU Anomaly Detection**:
```
anomalies(avg:system.cpu.user{service:api}, 'basic', 2)
```
Detects when CPU usage is 2 standard deviations from normal.

**6. High I/O Wait Alert Condition**:
```
avg(last_5m):avg:system.cpu.iowait{*} by {host} > 30
```

**7. Memory Pressure (Used + Cache)**:
```
(avg:system.mem.used{*} + avg:system.mem.cached{*}) / avg:system.mem.total{*} * 100
```

**8. TCP Connection Saturation**:
```
avg:system.net.tcp.established{*} by {host} / 1024
```

### System Checks

System checks report discrete states (OK, WARNING, CRITICAL, UNKNOWN):

**Agent Checks**:
```
datadog.agent.up                 # Is agent running?
datadog.agent.check_status       # Check execution status
ntp.in_sync                      # NTP synchronization
disk.read_write                  # Disk read/write capability
```

**Service Checks via Integrations**:
```
postgres.can_connect             # Database connectivity
redis.can_connect
elasticsearch.cluster_health
http.can_connect                 # HTTP endpoint check
```

**Custom Service Check** (Python):
```python
# /etc/datadog-agent/checks.d/custom_check.py
from datadog_checks.base import AgentCheck

class CustomCheck(AgentCheck):
    def check(self, instance):
        # Business logic
        threshold = instance.get('threshold', 100)
        current_value = self.get_current_value()
        
        if current_value < threshold * 0.5:
            status = AgentCheck.OK
            message = f"Value {current_value} is healthy"
        elif current_value < threshold:
            status = AgentCheck.WARNING
            message = f"Value {current_value} approaching threshold"
        else:
            status = AgentCheck.CRITICAL
            message = f"Value {current_value} exceeded threshold"
        
        self.service_check(
            'custom.business_metric.check',
            status,
            message=message,
            tags=instance.get('tags', [])
        )
```

---

## Container Monitoring

### Docker Monitoring

**Agent Configuration for Docker**:
```yaml
# datadog.yaml
listeners:
  - name: docker

config_providers:
  - name: docker
    polling: true

docker_labels_as_tags:
  com.docker.compose.service: service
  com.docker.compose.project: project
  app: app
  tier: tier
```

**Docker Metrics**:
```
docker.cpu.usage              # CPU usage %
docker.cpu.throttled          # CPU throttling events
docker.mem.rss                # RSS memory usage
docker.mem.cache              # Cache memory
docker.mem.limit              # Memory limit
docker.mem.in_use             # % of limit used
docker.io.read_bytes          # Disk read bytes
docker.io.write_bytes         # Disk write bytes
docker.net.bytes_sent         # Network sent
docker.net.bytes_rcvd         # Network received
docker.container.count        # Container count
docker.container.running      # Running containers
docker.container.stopped      # Stopped containers
```

**Query Examples: Docker**:

**1. Container CPU Throttling**:
```
avg:docker.cpu.throttled{*} by {container_name}.as_count()
```

**2. Containers Approaching Memory Limit**:
```
avg:docker.mem.in_use{*} by {container_name} > 80
```

**3. Container Network I/O Rate**:
```
avg:docker.net.bytes_sent{service:api}.as_rate() by {container_id}
```

**4. Container Restart Count** (via Kubernetes):
```
max:kubernetes.containers.restarts{*} by {pod_name}
```

**5. Docker Disk Write Latency**:
```
avg:docker.io.write_time{*} / avg:docker.io.write_ops{*}
```

### Autodiscovery (Container Log Collection)

**Autodiscovery with Docker Labels**:
```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:latest
    labels:
      com.datadoghq.ad.logs: '[{"source": "nginx", "service": "web-server"}]'
      com.datadoghq.ad.check_names: '["nginx"]'
      com.datadoghq.ad.init_configs: '[{}]'
      com.datadoghq.ad.instances: '[{"nginx_status_url": "http://%%host%%:%%port%%/status"}]'
```

**Autodiscovery with Kubernetes Annotations**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    ad.datadoghq.com/web.logs: |
      [{
        "source": "java",
        "service": "payment-api",
        "log_processing_rules": [{
          "type": "multi_line",
          "name": "log_start_with_date",
          "pattern": "\\d{4}-\\d{2}-\\d{2}"
        }]
      }]
    ad.datadoghq.com/web.checks: |
      {
        "http_check": {
          "init_config": {},
          "instances": [{
            "url": "http://%%host%%:%%port%%/health",
            "timeout": 5
          }]
        }
      }
spec:
  containers:
  - name: web
    image: payment-api:2.0
    ports:
    - containerPort: 8080
```

---

## Kubernetes Monitoring

### Architecture: Node Agent + Cluster Agent

**Node Agent (DaemonSet)**:
- Runs on every node
- Collects node and pod metrics
- Collects logs from containers
- Forwards traces to backend
- Runs checks and integrations

**Cluster Agent (Deployment)**:
- Runs 2+ replicas
- Collects cluster-level metrics (kube-state-metrics)
- Handles cluster checks (API server, etcd)
- External Metrics Provider for HPA
- Admission Controller for APM/USM injection

### Kubernetes Core Metrics

**Node Metrics**:
```
kubernetes.cpu.usage.total       # Total CPU usage (cores)
kubernetes.memory.usage          # Memory usage (bytes)
kubernetes.network.rx_bytes      # Network received
kubernetes.network.tx_bytes      # Network transmitted
kubernetes.filesystem.usage      # Filesystem usage
kubernetes.io.write_bytes        # Disk writes
```

**Pod Metrics**:
```
kubernetes.cpu.requests          # CPU requests
kubernetes.cpu.limits            # CPU limits
kubernetes.memory.requests       # Memory requests
kubernetes.memory.limits         # Memory limits
kubernetes.containers.restarts   # Container restart count
kubernetes.pods.running          # Running pod count
```

**Cluster State Metrics**:
```
kubernetes_state.deployment.replicas_available
kubernetes_state.deployment.replicas_desired
kubernetes_state.deployment.replicas_updated
kubernetes_state.daemonset.scheduled
kubernetes_state.daemonset.ready
kubernetes_state.node.status      # Node condition (Ready/NotReady)
kubernetes_state.node.cpu_allocatable
kubernetes_state.node.memory_allocatable
kubernetes_state.persistentvolume.status
kubernetes_state.pod.status_phase # Pending/Running/Succeeded/Failed
```

**Query Examples: Kubernetes**:

**1. Pod CPU Usage vs Requests**:
```
avg:kubernetes.cpu.usage.total{*} by {pod_name} / avg:kubernetes.cpu.requests{*} by {pod_name} * 100
```

**2. Pods Nearing Memory Limit**:
```
(avg:kubernetes.memory.usage{*} by {pod_name} / avg:kubernetes.memory.limits{*} by {pod_name}) > 0.9
```

**3. Node Capacity Utilization**:
```
(sum:kubernetes.cpu.requests{*} by {node} / avg:kubernetes_state.node.cpu_allocatable{*} by {node}) * 100
```

**4. Deployment Replica Mismatch**:
```
avg:kubernetes_state.deployment.replicas_desired{*} by {deployment} - avg:kubernetes_state.deployment.replicas_available{*} by {deployment}
```

**5. High Container Restart Rate**:
```
avg:kubernetes.containers.restarts{*} by {pod_name}.as_count()
```

**6. Pod Scheduling Latency** (Pending to Running):
```
avg:kubernetes.pods.scheduled{*} by {namespace}
```

**7. PersistentVolume Issues**:
```
max:kubernetes_state.persistentvolume.status{phase:failed} by {persistentvolume}
```

**8. Cluster-wide Network Throughput**:
```
sum:kubernetes.network.tx_bytes{*}.as_rate() + sum:kubernetes.network.rx_bytes{*}.as_rate()
```

**9. Node Pressure Conditions**:
```
max:kubernetes_state.node.status{status:true} by {node,condition}
```
Monitors conditions like `MemoryPressure`, `DiskPressure`, `PIDPressure`.

**10. Namespace Resource Quota Utilization**:
```
(sum:kubernetes.resourcequota.requests.cpu.used{*} by {namespace} / sum:kubernetes.resourcequota.requests.cpu.limit{*} by {namespace}) * 100
```

### Cluster Agent External Metrics

**Enable HPA with Datadog Metrics**:

```yaml
# Cluster Agent configuration
apiVersion: datadoghq.com/v2alpha1
kind: DatadogAgent
metadata:
  name: datadog
spec:
  features:
    externalMetricsServer:
      enabled: true
      useDatadogMetrics: true
      port: 8443
```

**HPA using Custom Metric**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: External
    external:
      metric:
        name: datadogmetric@default:payment-api-queue-depth
      target:
        type: Value
        value: "100"
---
apiVersion: datadoghq.com/v1alpha1
kind: DatadogMetric
metadata:
  name: payment-api-queue-depth
spec:
  query: avg:custom.queue.depth{service:payment-api}
```

**HPA using APM Metric (Request Rate)**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa-by-requests
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-api
  minReplicas: 5
  maxReplicas: 50
  metrics:
  - type: External
    external:
      metric:
        name: datadogmetric@default:user-api-requests-per-second
      target:
        type: AverageValue
        averageValue: "1000"  # 1000 req/s per pod
---
apiVersion: datadoghq.com/v1alpha1
kind: DatadogMetric
metadata:
  name: user-api-requests-per-second
spec:
  query: sum:trace.http.request.hits{service:user-api}.as_rate()
```

### Kubernetes Event Collection

**Events Collected**:
- Pod creation/deletion
- Node addition/removal
- CrashLoopBackOff
- ImagePullBackOff
- OOMKilled
- FailedScheduling
- Deployment rollout

**Query Kubernetes Events in Logs**:
```
source:kubernetes event_type:warning
```

**Common Event Searches**:
```
# OOMKilled pods
source:kubernetes reason:OOMKilled

# Image pull failures
source:kubernetes reason:Failed message:*ErrImagePull*

# Scheduling failures
source:kubernetes reason:FailedScheduling

# Node issues
source:kubernetes involvedObject.kind:Node event_type:warning
```

---

## Live Containers and Processes

### Live Containers

**Agent Configuration**:
```yaml
# datadog.yaml
process_config:
  enabled: "true"
  container_collection: true
```

**Features**:
- Real-time container resource usage
- Container lifecycle (start time, exit code)
- Network connections between containers
- Process tree within containers
- Command-line arguments
- Environment variables (filtered)

**Use Cases**:

1. **Identify Resource-Hungry Containers**:
   - Sort by CPU or memory usage
   - Drill down to process level

2. **Troubleshoot Networking Issues**:
   - View active connections
   - Identify failed connections
   - Map service dependencies

3. **Security Investigations**:
   - Review running processes
   - Identify unexpected processes
   - Audit command-line arguments

**Live Container Filters**:
```
# Filter syntax
container_name:payment-api-* status:running

# By resource usage
@container.cpu.usage:[50 TO *]

# By image
@container.image.name:nginx*

# By network
@net.connections.count:[100 TO *]
```

### Live Processes

**Process Metrics**:
```
system.processes.cpu.pct       # % CPU used by process
system.processes.mem.rss       # RSS memory
system.processes.mem.vms       # Virtual memory
system.processes.threads       # Thread count
system.processes.voluntary_ctx_switches
system.processes.involuntary_ctx_switches
system.processes.open_file_descriptors
```

**Query Examples: Processes**:

**1. Top Processes by CPU**:
```
top(avg:system.processes.cpu.pct{*} by {host,process_name}, 20, 'mean', 'desc')
```

**2. Processes Approaching FD Limit**:
```
avg:system.processes.open_file_descriptors{*} by {host,process_name} > 500
```

**3. Java Heap Usage** (JVM processes):
```
avg:jvm.heap_memory{*} by {host,service} / avg:jvm.heap_memory_max{*} by {host,service} * 100
```

**4. Python Process Memory Leaks** (increasing RSS over time):
```
avg:system.processes.mem.rss{process_name:python*} by {host}.rollup(avg, 300)
```

---

## Network Performance Monitoring

Network Performance Monitoring (NPM) provides visibility into network traffic between services.

### Architecture

**Data Collection**:
- eBPF probes in Linux kernel (kernel 4.4+)
- Captures TCP/UDP flows at kernel level
- No application code changes required
- Minimal performance overhead (<1% CPU)

**Agent Configuration**:
```yaml
# datadog.yaml
network_config:
  enabled: true
  
system_probe_config:
  enabled: true
  sysprobe_socket: /opt/datadog-agent/run/sysprobe.sock
```

### NPM Metrics

**Flow Metrics**:
```
npm.bytes_sent                 # Bytes sent
npm.bytes_received             # Bytes received
npm.packets_sent               # Packets sent
npm.packets_received           # Packets received
npm.retransmits                # TCP retransmissions
npm.rtt                        # Round-trip time (ms)
npm.rtt_var                    # RTT variance
npm.connections                # Active connections
npm.tcp_established            # Established TCP connections
npm.tcp_closed                 # Closed connections
```

**DNS Metrics**:
```
npm.dns.response_time          # DNS query response time
npm.dns.failed_queries         # Failed DNS queries
npm.dns.timeouts               # DNS timeouts
```

**Query Examples: NPM**:

**1. Top Services by Network Traffic**:
```
top(sum:npm.bytes_sent{*} by {service}.as_rate(), 10, 'mean', 'desc')
```

**2. Service-to-Service Latency**:
```
avg:npm.rtt{source_service:frontend,dest_service:api} by {source_pod,dest_pod}
```

**3. TCP Retransmission Rate**:
```
sum:npm.retransmits{*}.as_rate() / sum:npm.packets_sent{*}.as_rate() * 100
```

**4. DNS Query Latency by Domain**:
```
avg:npm.dns.response_time{*} by {dns_query}
```

**5. Failed Connections**:
```
sum:npm.tcp_failed{*} by {source_service,dest_service}.as_count()
```

**6. Network Bandwidth per Availability Zone**:
```
(sum:npm.bytes_sent{*} by {availability_zone}.as_rate() + sum:npm.bytes_received{*} by {availability_zone}.as_rate()) / 1000000
```

**7. Inter-Service Communication Matrix**:
```
sum:npm.connections{*} by {source_service,dest_service}
```

**8. External API Call Latency**:
```
avg:npm.rtt{dest_domain:*.amazonaws.com} by {source_service}
```

### NPM Use Cases

**1. Microservice Dependency Mapping**:
- Automatic service map generation
- Identify dependencies without code instrumentation
- Detect unexpected connections

**2. Network Latency Investigation**:
- Pinpoint latency between specific pods
- Compare latency across availability zones
- Identify network congestion

**3. Cost Optimization**:
- Identify cross-AZ traffic (AWS charges for this)
- Detect inefficient routing
- Optimize service placement

**4. Security Analysis**:
- Detect unusual connection patterns
- Identify unauthorized access attempts
- Monitor traffic to external IPs

---

## Cloud Integrations

### AWS Integration

**Metrics Collected**:
- EC2: CPU, network, disk, status checks
- RDS: CPU, connections, IOPS, replica lag
- ELB/ALB: Request count, latency, target health
- Lambda: Invocations, duration, errors, throttles
- S3: Bucket size, object count, requests
- DynamoDB: Read/write capacity, throttled requests
- SQS: Messages visible, age of oldest message
- ECS/EKS: Task/pod metrics, cluster state
- CloudWatch: All CloudWatch metrics

**Query Examples: AWS**:

**1. EC2 CPU Utilization with Instance Type**:
```
avg:aws.ec2.cpuutilization{*} by {name,instance_type}
```

**2. RDS Replica Lag**:
```
max:aws.rds.replica_lag{*} by {dbinstanceidentifier}
```

**3. Lambda Cold Start Rate**:
```
sum:aws.lambda.concurrent_executions{*}.as_count() / sum:aws.lambda.invocations{*}.as_count()
```

**4. ALB 5xx Error Rate**:
```
sum:aws.applicationelb.httpcode_target_5xx_count{*} by {targetgroup}.as_rate()
```

**5. SQS Queue Depth**:
```
avg:aws.sqs.approximate_number_of_messages_visible{*} by {queuename}
```

**6. DynamoDB Throttled Requests**:
```
sum:aws.dynamodb.user_errors{*} by {tablename}.as_count()
```

**7. S3 Bucket Size Growth**:
```
avg:aws.s3.bucket_size_bytes{*} by {bucketname}.rollup(avg, 86400)
```

**8. ECS Task CPU Reservation**:
```
avg:aws.ecs.cpureservation{*} by {clustername}
```

**9. NAT Gateway Bytes Processed**:
```
sum:aws.natgateway.bytes_out_to_destination{*}.as_rate() by {natgatewayid}
```

**10. Lambda Memory Utilization**:
```
avg:aws.lambda.memory_utilization{*} by {functionname}
```

### Azure Integration

**Metrics Collected**:
- Virtual Machines: CPU, disk, network
- App Service: Requests, response time, errors
- SQL Database: DTU usage, connections, deadlocks
- Storage: Transactions, latency, availability
- AKS: Node and pod metrics
- Cosmos DB: Request units, latency
- Service Bus: Messages, dead letters

**Query Examples: Azure**:

**1. VM CPU Percentage**:
```
avg:azure.vm.percentage_cpu{*} by {name,resource_group}
```

**2. App Service Response Time**:
```
avg:azure.web_sites_slots.http_response_time{*} by {name}
```

**3. SQL Database DTU Percentage**:
```
max:azure.sql_servers_databases.dtu_consumption_percent{*} by {name}
```

**4. Cosmos DB Request Units**:
```
sum:azure.documentdb_database_accounts.total_requests{*} by {database_account}.as_rate()
```

**5. Service Bus Dead Letter Count**:
```
sum:azure.service_bus_namespaces.dead_lettered_messages{*} by {entity_name}
```

### GCP Integration

**Metrics Collected**:
- Compute Engine: CPU, disk, network
- GKE: Node and pod metrics
- Cloud SQL: CPU, memory, connections
- Load Balancing: Request count, latency
- Cloud Functions: Executions, duration
- Pub/Sub: Message count, age

**Query Examples: GCP**:

**1. GCE Instance CPU**:
```
avg:gcp.compute.instance.cpu.utilization{*} by {instance_name}
```

**2. Cloud SQL Connections**:
```
sum:gcp.cloudsql.database.network.connections{*} by {database_id}
```

**3. Load Balancer Request Rate**:
```
sum:gcp.loadbalancing.https.request_count{*} by {backend_target_name}.as_rate()
```

**4. Cloud Function Execution Time**:
```
avg:gcp.cloudfunctions.function.execution_times{*} by {function_name}
```

**5. Pub/Sub Oldest Unacked Message**:
```
max:gcp.pubsub.subscription.oldest_unacked_message_age{*} by {subscription_id}
```

---

## Custom Metrics

### DogStatsD (StatsD Protocol)

**Python Example**:
```python
from datadog import initialize, statsd
import time

options = {
    'statsd_host': '127.0.0.1',
    'statsd_port': 8125
}
initialize(**options)

# Counter (increment/decrement)
statsd.increment('api.requests', tags=['endpoint:/users', 'method:GET'])
statsd.decrement('cache.size')

# Gauge (point-in-time value)
statsd.gauge('queue.depth', 42, tags=['queue:payments'])

# Histogram (distribution)
statsd.histogram('api.response_time', 0.235, tags=['endpoint:/checkout'])

# Timing (specialized histogram for durations)
statsd.timing('database.query_time', 15.3)  # milliseconds

# Set (count unique values)
statsd.set('unique_users', user_id)

# With context manager for timing
with statsd.timed('api.payment_processing', tags=['payment_method:credit_card']):
    process_payment()

# Service check
statsd.service_check(
    check_name='payment_gateway.reachable',
    status=statsd.OK,
    tags=['gateway:stripe'],
    message='Payment gateway is operational'
)

# Event
statsd.event(
    title='Deployment',
    text='Deployed version 2.3.0',
    alert_type='info',
    tags=['service:payment-api', 'version:2.3.0']
)
```

**Node.js Example**:
```javascript
const StatsD = require('node-dogstatsd').StatsD;
const dogstatsd = new StatsD('localhost', 8125);

// Counter
dogstatsd.increment('api.requests', 1, ['endpoint:/users', 'method:GET']);

// Gauge
dogstatsd.gauge('queue.depth', 42, ['queue:payments']);

// Histogram
dogstatsd.histogram('api.response_time', 235, ['endpoint:/checkout']);

// Timing with function wrapper
dogstatsd.timing('database.query', (callback) => {
    database.query('SELECT * FROM users', callback);
}, ['query_type:select']);
```

**Go Example**:
```go
package main

import (
    "github.com/DataDog/datadog-go/statsd"
    "time"
)

func main() {
    client, err := statsd.New("127.0.0.1:8125")
    if err != nil {
        panic(err)
    }
    defer client.Close()
    
    // Add global tags
    client.Tags = append(client.Tags, "env:prod", "service:api")
    
    // Counter
    client.Incr("api.requests", []string{"endpoint:/users", "method:GET"}, 1)
    
    // Gauge
    client.Gauge("queue.depth", 42, []string{"queue:payments"}, 1)
    
    // Histogram
    client.Histogram("api.response_time", 0.235, []string{"endpoint:/checkout"}, 1)
    
    // Timing
    start := time.Now()
    processPayment()
    duration := time.Since(start)
    client.Timing("payment.processing_time", duration, []string{"method:credit_card"}, 1)
    
    // Distribution (more accurate than histogram for percentiles)
    client.Distribution("api.latency", 145.2, []string{"endpoint:/search"}, 1)
}
```

### API-Based Metrics

**Submit Metrics via API** (Python):
```python
from datadog_api_client import ApiClient, Configuration
from datadog_api_client.v2.api.metrics_api import MetricsApi
from datadog_api_client.v2.model.metric_intake_type import MetricIntakeType
from datadog_api_client.v2.model.metric_payload import MetricPayload
from datadog_api_client.v2.model.metric_point import MetricPoint
from datadog_api_client.v2.model.metric_series import MetricSeries
import time

configuration = Configuration()
configuration.api_key["apiKeyAuth"] = "<DD_API_KEY>"
configuration.api_key["appKeyAuth"] = "<DD_APP_KEY>"

with ApiClient(configuration) as api_client:
    api_instance = MetricsApi(api_client)
    
    # Submit multiple metrics in a single call
    body = MetricPayload(
        series=[
            # Gauge metric
            MetricSeries(
                metric="custom.business.active_users",
                type=MetricIntakeType.GAUGE,
                points=[
                    MetricPoint(
                        timestamp=int(time.time()),
                        value=15234,
                    ),
                ],
                tags=["env:prod", "product:premium"],
            ),
            # Count metric
            MetricSeries(
                metric="custom.business.transactions",
                type=MetricIntakeType.COUNT,
                points=[
                    MetricPoint(
                        timestamp=int(time.time()),
                        value=8763,
                    ),
                ],
                tags=["env:prod", "payment_method:credit_card"],
            ),
            # Rate metric
            MetricSeries(
                metric="custom.business.revenue",
                type=MetricIntakeType.GAUGE,
                points=[
                    MetricPoint(
                        timestamp=int(time.time()),
                        value=452300.75,
                    ),
                ],
                tags=["env:prod", "currency:usd"],
                unit="dollar",
            ),
        ],
    )
    
    response = api_instance.submit_metrics(body=body)
```

**Submit Distributions** (for accurate percentiles):
```python
from datadog_api_client.v1.api.metrics_api import MetricsApi
from datadog_api_client.v1.model.distribution_points_payload import DistributionPointsPayload
from datadog_api_client.v1.model.distribution_points_series import DistributionPointsSeries
from datadog_api_client.v1.model.distribution_point_item import DistributionPointItem

with ApiClient(configuration) as api_client:
    api_instance = MetricsApi(api_client)
    
    body = DistributionPointsPayload(
        series=[
            DistributionPointsSeries(
                metric="custom.api.request_latency",
                points=[
                    [
                        int(time.time()),
                        [23.4, 45.1, 67.8, 12.3, 89.2, 34.5]  # Multiple values
                    ],
                ],
                tags=["env:prod", "endpoint:/api/search"],
            ),
        ],
    )
    
    response = api_instance.submit_distribution_points(body=body)
```

---

## Dashboards and Visualization

### Dashboard Types

**1. Timeboard**: Fixed timeframe, synchronized across all graphs
**2. Screenboard**: Free-form layout, individual widget timeframes
**3. Notebook**: Collaborative investigation, mix of text and graphs

### Widget Types

**Graph Widgets**:
- Timeseries: Line, area, bar charts
- Query Value: Single number
- Top List: Ranked list
- Change: Comparison widget
- Heatmap: Color-coded intensity
- Distribution: Histogram

**Monitoring Widgets**:
- Alert Graph: Show monitor status
- Alert Value: Current alert state
- Check Status: Service check status
- SLO: SLO status and error budget

**Utility Widgets**:
- Free Text: Markdown documentation
- Image: Embed images
- Iframe: Embed external content
- Group: Organize related widgets

### Dashboard JSON Structure

**Timeseries Widget Example**:
```json
{
  "definition": {
    "title": "API Request Rate",
    "type": "timeseries",
    "requests": [
      {
        "q": "sum:trace.http.request.hits{service:payment-api}.as_rate()",
        "display_type": "line",
        "style": {
          "palette": "dog_classic",
          "line_type": "solid",
          "line_width": "normal"
        },
        "on_right_yaxis": false
      }
    ],
    "yaxis": {
      "scale": "linear",
      "label": "requests/second",
      "include_zero": true
    },
    "markers": [
      {
        "value": "y = 1000",
        "display_type": "error dashed",
        "label": "SLO threshold"
      }
    ]
  }
}
```

**Query Value Widget with Conditional Formatting**:
```json
{
  "definition": {
    "title": "Error Rate",
    "type": "query_value",
    "requests": [
      {
        "q": "sum:trace.http.request.errors{service:payment-api}.as_count() / sum:trace.http.request.hits{service:payment-api}.as_count() * 100",
        "aggregator": "avg",
        "conditional_formats": [
          {
            "comparator": ">",
            "value": 1,
            "palette": "white_on_red"
          },
          {
            "comparator": ">",
            "value": 0.5,
            "palette": "white_on_yellow"
          },
          {
            "comparator": "<=",
            "value": 0.5,
            "palette": "white_on_green"
          }
        ]
      }
    ],
    "autoscale": false,
    "precision": 2,
    "text_align": "center"
  }
}
```

**Top List Widget**:
```json
{
  "definition": {
    "title": "Top 10 Services by Error Count",
    "type": "toplist",
    "requests": [
      {
        "q": "top(sum:trace.http.request.errors{env:prod} by {service}.as_count(), 10, 'mean', 'desc')",
        "conditional_formats": [
          {
            "comparator": ">",
            "value": 100,
            "palette": "white_on_red"
          }
        ]
      }
    ]
  }
}
```

### Template Variables

**Enable Dynamic Dashboards**:

```json
{
  "template_variables": [
    {
      "name": "env",
      "default": "prod",
      "prefix": "env",
      "available_values": ["prod", "staging", "dev"]
    },
    {
      "name": "service",
      "default": "*",
      "prefix": "service"
    },
    {
      "name": "availability_zone",
      "default": "*",
      "prefix": "availability_zone"
    }
  ]
}
```

**Use in Queries**:
```
avg:system.cpu.user{env:$env,service:$service,availability_zone:$availability_zone}
```

### Full Dashboard Example (Kubernetes Monitoring)

```json
{
  "title": "Kubernetes Cluster Overview",
  "description": "Comprehensive cluster health and resource utilization",
  "layout_type": "ordered",
  "template_variables": [
    {
      "name": "cluster",
      "default": "*",
      "prefix": "cluster_name"
    },
    {
      "name": "namespace",
      "default": "*",
      "prefix": "kube_namespace"
    }
  ],
  "widgets": [
    {
      "definition": {
        "type": "note",
        "content": "# Cluster Overview\nReal-time Kubernetes cluster metrics",
        "background_color": "blue",
        "font_size": "18",
        "text_align": "center",
        "show_tick": false,
        "tick_pos": "50%",
        "tick_edge": "bottom"
      },
      "layout": {"x": 0, "y": 0, "width": 12, "height": 1}
    },
    {
      "definition": {
        "title": "Node Count",
        "type": "query_value",
        "requests": [{
          "q": "sum:kubernetes_state.node.status{cluster_name:$cluster,status:ready}"
        }],
        "precision": 0
      },
      "layout": {"x": 0, "y": 1, "width": 3, "height": 2}
    },
    {
      "definition": {
        "title": "Pod Count",
        "type": "query_value",
        "requests": [{
          "q": "sum:kubernetes.pods.running{cluster_name:$cluster,kube_namespace:$namespace}"
        }],
        "precision": 0
      },
      "layout": {"x": 3, "y": 1, "width": 3, "height": 2}
    },
    {
      "definition": {
        "title": "Cluster CPU Usage",
        "type": "timeseries",
        "requests": [
          {
            "q": "avg:kubernetes.cpu.usage.total{cluster_name:$cluster} by {node}",
            "display_type": "area"
          }
        ]
      },
      "layout": {"x": 0, "y": 3, "width": 6, "height": 3}
    },
    {
      "definition": {
        "title": "Cluster Memory Usage",
        "type": "timeseries",
        "requests": [
          {
            "q": "avg:kubernetes.memory.usage{cluster_name:$cluster} by {node}",
            "display_type": "area"
          }
        ]
      },
      "layout": {"x": 6, "y": 3, "width": 6, "height": 3}
    },
    {
      "definition": {
        "title": "Pod CPU vs Requests",
        "type": "timeseries",
        "requests": [
          {
            "q": "avg:kubernetes.cpu.usage.total{cluster_name:$cluster,kube_namespace:$namespace} by {pod_name}",
            "display_type": "line",
            "style": {"palette": "dog_classic"}
          },
          {
            "q": "avg:kubernetes.cpu.requests{cluster_name:$cluster,kube_namespace:$namespace} by {pod_name}",
            "display_type": "line",
            "style": {"palette": "warm", "line_type": "dashed"}
          }
        ]
      },
      "layout": {"x": 0, "y": 6, "width": 6, "height": 3}
    },
    {
      "definition": {
        "title": "Pods by Phase",
        "type": "timeseries",
        "requests": [{
          "q": "sum:kubernetes_state.pod.status_phase{cluster_name:$cluster} by {phase}",
          "display_type": "area"
        }]
      },
      "layout": {"x": 6, "y": 6, "width": 6, "height": 3}
    },
    {
      "definition": {
        "title": "Top Namespaces by CPU",
        "type": "toplist",
        "requests": [{
          "q": "top(avg:kubernetes.cpu.usage.total{cluster_name:$cluster} by {kube_namespace}, 10, 'mean', 'desc')"
        }]
      },
      "layout": {"x": 0, "y": 9, "width": 6, "height": 3}
    },
    {
      "definition": {
        "title": "Container Restarts",
        "type": "timeseries",
        "requests": [{
          "q": "sum:kubernetes.containers.restarts{cluster_name:$cluster,kube_namespace:$namespace} by {pod_name}.as_count()",
          "display_type": "bars"
        }]
      },
      "layout": {"x": 6, "y": 9, "width": 6, "height": 3}
    }
  ]
}
```

---

## Advanced Query Patterns

### Functions and Arithmetic

**1. Moving Average (Smoothing)**:
```
avg:system.cpu.user{*}.rollup(avg, 300)
```
5-minute moving average.

**2. Week-over-Week Comparison**:
```
avg:custom.api.requests{*}.as_count() - week_before(avg:custom.api.requests{*}.as_count())
```

**3. Percentage Change**:
```
(avg:custom.revenue{*} - week_before(avg:custom.revenue{*})) / week_before(avg:custom.revenue{*}) * 100
```

**4. Rate of Change**:
```
derivative(avg:system.disk.used{*})
```

**5. Cumulative Sum**:
```
cumsum(sum:custom.transactions{*}.as_count())
```

**6. Absolute Value**:
```
abs(avg:custom.balance{*})
```

**7. Logarithmic Scale**:
```
log10(avg:custom.api.requests{*})
```

**8. Fill Missing Data**:
```
avg:custom.metric{*}.fill(null)  # Options: null, zero, linear, last
```

**9. Exclude Outliers**:
```
robust_trend(avg:system.cpu.user{*})
```

**10. Exponentially Weighted Moving Average**:
```
ewma_5(avg:system.cpu.user{*})  # 5-span EWMA
```

### Aggregation Patterns

**11. Weighted Average**:
```
sum:custom.weighted_value{*} / sum:custom.weight{*}
```

**12. Percentile Aggregation** (requires distribution metric):
```
p95:custom.api.latency{*} by {service}
```

**13. Multi-Metric Arithmetic**:
```
(sum:trace.http.request.errors{*} / sum:trace.http.request.hits{*}) * 100
```

**14. Conditional Aggregation**:
```
sum:custom.revenue{status:completed} / (sum:custom.revenue{*})
```

**15. Time-Shifted Comparison**:
```
avg:system.load.1{*} / hour_before(avg:system.load.1{*})
```

### Boolean and Threshold Queries

**16. Boolean (1 if condition met, 0 otherwise)**:
```
(avg:system.cpu.user{*} > 80).fill(null)
```

**17. Count Hosts Exceeding Threshold**:
```
count_nonzero(avg:system.cpu.user{*} by {host} > 80)
```

**18. Uptime SLI** (percentage of time below threshold):
```
(count_not_null(avg:api.latency{*} <= 200) / count_not_null(avg:api.latency{*})) * 100
```

### Forecasting and Anomaly Detection

**19. Linear Forecast (2 weeks ahead)**:
```
forecast(avg:system.disk.in_use{*}, 'linear', 2)
```

**20. Anomaly Detection (Basic Algorithm)**:
```
anomalies(avg:system.cpu.user{*}, 'basic', 2)
```
Returns 1 when anomalous, 0 otherwise.

**21. Anomaly Detection (Agile Algorithm)**:
```
anomalies(avg:custom.api.requests{*}, 'agile', 3)
```
Better for metrics with level shifts.

**22. Anomaly Detection (Robust Algorithm)**:
```
anomalies(avg:custom.revenue{*}, 'robust', 2, direction='below')
```
Less sensitive to anomalies, directional.

**23. Outlier Detection (Across Hosts)**:
```
outliers(avg:system.cpu.user{*} by {host}, 'dbscan', 2)
```

### Advanced Aggregations

**24. Per-Second Rate**:
```
avg:docker.cpu.usage{*}.as_rate()
```

**25. Per-Second Count**:
```
sum:trace.http.request.hits{*}.as_count().as_rate()
```

**26. Auto-Rollup (Aggregation Window)**:
```
avg:system.cpu.user{*}.rollup(max, 60)
```
Max value per 60-second window.

**27. Exclude Values**:
```
exclude_null(avg:custom.metric{*})
```

**28. Cutoff (Min/Max Clamping)**:
```
min(avg:custom.value{*}, 100)  # Cap at 100
max(avg:custom.value{*}, 0)    # Floor at 0
```

**29. Time Aggregation**:
```
avg:system.cpu.user{*}.rollup(avg, 3600)  # Hourly average
```

**30. Multi-Level Grouping**:
```
avg:kubernetes.memory.usage{*} by {cluster_name,kube_namespace,pod_name}
```

---

## Summary

This infrastructure monitoring section covered:

1. **Host Metrics**: System-level CPU, memory, disk, network metrics
2. **Container Monitoring**: Docker metrics, autodiscovery, container lifecycle
3. **Kubernetes Monitoring**: Node agents, Cluster Agent, HPA with custom metrics
4. **Live Containers/Processes**: Real-time resource usage and process inspection
5. **NPM**: Network flow analysis, service-to-service communication, DNS monitoring
6. **Cloud Integrations**: AWS, Azure, GCP metric collection
7. **Custom Metrics**: DogStatsD, API submissions, distribution metrics
8. **Dashboards**: Widget types, template variables, JSON structures
9. **Advanced Queries**: 30+ query patterns for complex analysis

**Next**: [Part 3: APM and Distributed Tracing](03-apm-and-tracing.md) - Deep dive into application performance monitoring, tracing, profiling, and error tracking.
