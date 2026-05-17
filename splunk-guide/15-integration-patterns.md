# Part 15: Integration Patterns

---

## 15.1 Splunk REST API

### Authentication

```bash
# Session-based authentication
curl -k -u admin:password https://localhost:8089/services/auth/login \
  -d username=admin -d password=changeme
# Returns: <sessionKey>...</sessionKey>

# Use session key in subsequent requests
curl -k -H "Authorization: Splunk <sessionKey>" \
  https://localhost:8089/services/search/jobs

# Bearer token (Splunk Cloud / API tokens)
curl -k -H "Authorization: Bearer <api_token>" \
  https://<stack>.splunkcloud.com:8089/services/search/jobs
```

### Running a Search via REST API

```bash
# Step 1: Create a search job
curl -k -u admin:password https://localhost:8089/services/search/jobs \
  -d search="search index=web status>=500 | stats count by host" \
  -d earliest_time="-24h" \
  -d latest_time="now" \
  -d output_mode=json
# Returns: {"sid": "1715300400.12345"}

# Step 2: Check job status
curl -k -u admin:password \
  "https://localhost:8089/services/search/jobs/1715300400.12345?output_mode=json"
# Look for: "dispatchState": "DONE"

# Step 3: Get results
curl -k -u admin:password \
  "https://localhost:8089/services/search/jobs/1715300400.12345/results?output_mode=json&count=0"

# One-shot search (blocks until complete)
curl -k -u admin:password \
  "https://localhost:8089/services/search/jobs/oneshot" \
  -d search="search index=web | stats count" \
  -d earliest_time="-1h" \
  -d output_mode=json

# Export search (streaming results)
curl -k -u admin:password \
  "https://localhost:8089/services/search/jobs/export" \
  -d search="search index=web | head 1000" \
  -d earliest_time="-1h" \
  -d output_mode=json
```

### KV Store REST API

```bash
# List collections
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/config?output_mode=json"

# Read records
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/data/my_collection?output_mode=json"

# Insert a record
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/data/my_collection" \
  -H "Content-Type: application/json" \
  -d '{"ip": "10.0.1.50", "hostname": "web01", "criticality": "high"}'

# Update a record
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/data/my_collection/<_key>" \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"ip": "10.0.1.50", "hostname": "web01-updated", "criticality": "critical"}'

# Delete a record
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/data/my_collection/<_key>" \
  -X DELETE

# Query with filter
curl -k -u admin:password \
  "https://localhost:8089/servicesNS/nobody/myapp/storage/collections/data/my_collection?query=%7B%22criticality%22%3A%22high%22%7D&output_mode=json"
```

---

## 15.2 Splunk Python SDK

### Installation

```bash
pip install splunk-sdk
```

### Connection and Search

```python
import splunklib.client as client
import splunklib.results as results
import time

# Connect
service = client.connect(
    host="localhost",
    port=8089,
    username="admin",
    password="changeme",
    autologin=True
)

# One-shot search (blocking)
oneshotsearch_results = service.jobs.oneshot(
    "search index=web status>=500 | stats count by host",
    earliest_time="-24h",
    latest_time="now",
    output_mode="json"
)
reader = results.JSONResultsReader(oneshotsearch_results)
for result in reader:
    if isinstance(result, dict):
        print(f"Host: {result['host']}, Count: {result['count']}")

# Normal search (non-blocking)
job = service.jobs.create(
    "search index=web | stats count by status",
    earliest_time="-1h",
    latest_time="now"
)

# Wait for job to complete
while not job.is_done():
    time.sleep(1)
    job.refresh()

print(f"Results: {job['resultCount']}, Scan count: {job['scanCount']}")

# Read results
result_stream = job.results(output_mode="json", count=0)
reader = results.JSONResultsReader(result_stream)
for result in reader:
    if isinstance(result, dict):
        print(result)

job.cancel()
```

### KV Store Operations

```python
import splunklib.client as client

service = client.connect(host="localhost", port=8089, username="admin", password="changeme")

# Get the KV store collection
collection = service.kvstore["my_collection"]

# Insert
collection.data.insert({"ip": "10.0.1.100", "hostname": "db01", "criticality": "critical"})

# Query
records = collection.data.query()
for record in records:
    print(record)

# Query with filter
records = collection.data.query(query='{"criticality": "critical"}')

# Update by _key
collection.data.update("abc123", {"ip": "10.0.1.100", "hostname": "db01-renamed"})

# Delete by _key
collection.data.delete_by_id("abc123")
```

---

## 15.3 Kafka Integration

### Splunk Connect for Kafka (Sink Connector)

```json
{
  "name": "splunk-sink-connector",
  "config": {
    "connector.class": "com.splunk.kafka.connect.SplunkSinkConnector",
    "tasks.max": "3",
    "topics": "app-logs,web-logs,auth-logs",
    "splunk.hec.uri": "https://splunk-hec.example.com:8088",
    "splunk.hec.token": "<hec_token>",
    "splunk.hec.ack.enabled": "true",
    "splunk.hec.ssl.validate.certs": "true",
    "splunk.indexes": "application,web,auth",
    "splunk.sourcetypes": "kafka:app,kafka:web,kafka:auth",
    "splunk.hec.json.event.enrichment": "kafka_topic,kafka_partition,kafka_offset",
    "value.converter": "org.apache.kafka.connect.storage.StringConverter",
    "key.converter": "org.apache.kafka.connect.storage.StringConverter"
  }
}
```

### Kafka as Buffer Architecture

```
Data Sources → Kafka Cluster → Splunk Connect for Kafka → Splunk HEC → Indexers
                    │
                    └── Other consumers (Elasticsearch, S3, etc.)
```

**Benefits:**
- **Buffering**: Kafka absorbs bursts; Splunk ingests at a steady rate.
- **Fan-out**: Same data goes to Splunk and other systems without duplicating at source.
- **Replay**: If Splunk is down, Kafka retains data for replay.

---

## 15.4 AWS Integration Patterns

### CloudTrail → S3 → Splunk

```
CloudTrail → S3 Bucket → SQS Notification → Splunk (SQS-based S3 input)
```

```ini
# inputs.conf (Splunk Add-on for AWS)
[aws_s3://cloudtrail]
aws_account = production_aws
aws_region = us-east-1
bucket_name = my-cloudtrail-bucket
sqs_queue = https://sqs.us-east-1.amazonaws.com/123456789/splunk-ct-notifications
sourcetype = aws:cloudtrail
index = aws_cloudtrail
interval = 30
```

### CloudWatch → Kinesis Firehose → Splunk HEC

```
CloudWatch Logs → Subscription Filter → Kinesis Firehose → Splunk HEC
```

This is the recommended pattern for high-volume CloudWatch logs because Kinesis Firehose handles batching, compression, and retry logic.

### VPC Flow Logs → Splunk

```
VPC Flow Logs → CloudWatch Logs → Kinesis Firehose → Splunk HEC
       or
VPC Flow Logs → S3 → SQS → Splunk S3 input
```

---

## 15.5 Azure Integration Patterns

### Azure Event Hub → Splunk

```
Azure Diagnostic Logs → Event Hub → Splunk Add-on for Azure → Indexers
```

```ini
# inputs.conf (Splunk Add-on for Azure)
[azure_event_hub://diagnostic_logs]
azure_app_account = splunk_azure_app
event_hub_namespace = my-event-hub-ns
event_hub_name = diagnostic-logs
consumer_group = splunk
sourcetype = azure:diagnostics
index = azure
max_batch_size = 100
```

---

## 15.6 Container and Kubernetes Integration

### Splunk Connect for Kubernetes (Helm)

```yaml
# values.yaml for Splunk Connect for Kubernetes
global:
  splunk:
    hec:
      host: splunk-hec.example.com
      port: 8088
      token: <hec_token>
      protocol: https
      insecureSSL: false

splunk-kubernetes-logging:
  enabled: true
  containers:
    logFormatType: json
    path: /var/log/containers/*.log
  journalLogPath: /var/log/journal

splunk-kubernetes-objects:
  enabled: true
  objects:
    core:
      v1:
        - name: pods
        - name: namespaces
        - name: nodes
        - name: events
          mode: watch

splunk-kubernetes-metrics:
  enabled: true
```

```bash
# Deploy with Helm
helm install splunk-connect -f values.yaml \
  splunk/splunk-connect-for-kubernetes
```

### OpenTelemetry Collector for Kubernetes

```yaml
# OTel Collector DaemonSet
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: otel-collector
spec:
  template:
    spec:
      containers:
        - name: otel-collector
          image: quay.io/signalfx/splunk-otel-collector:latest
          env:
            - name: SPLUNK_HEC_TOKEN
              valueFrom:
                secretKeyRef:
                  name: splunk-secrets
                  key: hec-token
            - name: SPLUNK_HEC_URL
              value: "https://splunk-hec.example.com:8088/services/collector"
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: dockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
```

---

## 15.7 Database Integration (DB Connect)

```ini
# db_connections.conf
[my_postgres]
connection_type = postgresql
host = db.example.com
port = 5432
database = production
username = splunk_reader
password = <encrypted>
readonly = true

# db_inputs.conf
[my_db_input]
connection = my_postgres
query = SELECT id, timestamp, user_id, action, status FROM audit_log WHERE timestamp > ?
mode = rising
index_time_mode = dbColumn
index_time_field = timestamp
interval = 300
sourcetype = db:audit
index = database
```

---

## 15.8 Federated Search

Federated search allows Splunk to query external data stores without ingesting the data.

### Splunk-to-Splunk Federated Search

```ini
# federated.conf (on search head)
[provider:onprem_cluster]
type = splunk
serviceAccount = federated_search_svc
password = <encrypted>
hostPort = cm.onprem.example.com:8089

# Search syntax
| federated search=onprem_cluster "index=legacy_logs error" earliest=-24h latest=now
```

### S3-based Federated Search

```ini
# federated.conf
[provider:s3_archive]
type = s3
vix.command.arg.2 = s3://my-archive-bucket/splunk-data/
vix.env.JAVA_HOME = /opt/java
```

---

## 15.9 Architecture Patterns

### Centralized Logging Architecture

```
┌──────────────────────────────────────────────────────┐
│                    Data Sources                       │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│ │Servers│ │Network│ │Cloud │ │Apps  │ │Containers│   │
│ │ (UF) │ │(Syslog)│ │(API)│ │(HEC) │ │ (OTel) │    │
│ └──┬───┘ └──┬────┘ └──┬───┘ └──┬───┘ └──┬──────┘    │
└────┼────────┼─────────┼────────┼────────┼────────────┘
     │        │         │        │        │
     ▼        ▼         ▼        ▼        ▼
┌──────────────────────────────────────────────────────┐
│              Aggregation Tier                         │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐        │
│  │Heavy      │  │Kafka      │  │HEC Load   │        │
│  │Forwarders │  │Cluster    │  │Balancer   │        │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘        │
└────────┼──────────────┼──────────────┼───────────────┘
         │              │              │
         └──────────────┼──────────────┘
                        ▼
┌──────────────────────────────────────────────────────┐
│              Splunk Indexer Cluster                   │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐           │
│  │IDX 1│ │IDX 2│ │IDX 3│ │IDX 4│ │IDX 5│           │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘           │
└──────────────────────┬───────────────────────────────┘
                       ▼
┌──────────────────────────────────────────────────────┐
│          Search Head Cluster                         │
│  ┌────┐ ┌────┐ ┌────┐                               │
│  │SH 1│ │SH 2│ │SH 3│ ← Load Balancer ← Users     │
│  └────┘ └────┘ └────┘                               │
└──────────────────────────────────────────────────────┘
```

### Hub-and-Spoke Pattern

For organizations with multiple regions or business units:

```
Region A: UFs → HF (regional) → ─┐
Region B: UFs → HF (regional) → ─┤──→ Central Splunk Cluster
Region C: UFs → HF (regional) → ─┘
```

Each region has its own Heavy Forwarder for local aggregation, parsing, and routing. Central cluster handles indexing and search.

---

*Next: [Part 16 — Enterprise Patterns and Governance](16-enterprise-patterns-and-governance.md)*
