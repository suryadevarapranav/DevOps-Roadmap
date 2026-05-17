# Part 4: Data Ingestion and Onboarding

---

## 4.1 Forwarder Types — Comparison

| Feature | Universal Forwarder (UF) | Heavy Forwarder (HF) | Full Splunk Instance |
|---------|-------------------------|----------------------|---------------------|
| **Footprint** | ~50 MB install, 256 MB RAM | Full install, 2–8 GB RAM | Full install, 4–16+ GB RAM |
| **Has Web UI** | No | Optional (can disable) | Yes |
| **Can parse/transform** | Minimal (line breaking only) | Full parsing pipeline | Full parsing pipeline |
| **Can index locally** | No | Yes (but typically doesn't) | Yes |
| **Can route data** | Limited (outputs.conf only) | Full (props/transforms routing) | Full |
| **Can run searches** | No | No (unless configured) | Yes |
| **Syslog receiver** | No (UDP only with workarounds) | Yes (TCP/UDP/TLS) | Yes |
| **Scripted inputs** | Basic | Full | Full |
| **License consumption** | Forwarded data is licensed at indexer | Can be licensed locally | Licensed |
| **Use case** | Agent on every server | Intermediate aggregator, syslog collector | Full deployment component |

### When to Use Each

**Universal Forwarder (UF)** — 95% of use cases:
- Install on every server (Linux, Windows, Mac, AIX, Solaris).
- Collects files, WinEventLog, perfmon, scripted inputs.
- Forwards raw data to indexers for parsing.

**Heavy Forwarder (HF)**:
- Syslog aggregation (network devices, firewalls can't run UFs).
- Data routing — send different sourcetypes to different index clusters.
- Data masking/filtering before forwarding (PCI compliance).
- Protocol conversion (syslog → Splunk forwarding protocol).
- Intermediate forwarder in DMZ or isolated network segments.

---

## 4.2 inputs.conf — Deep Dive

### File/Directory Monitoring

```ini
# Monitor a single file
[monitor:///var/log/syslog]
disabled = false
index = os_linux
sourcetype = syslog
host_segment = 3

# Monitor a directory (recursive)
[monitor:///var/log/apache2/]
disabled = false
index = web
sourcetype = apache:access
whitelist = access\.log$
blacklist = \.gz$

# Monitor with CRC salt for identical files
[monitor:///opt/app/logs/]
disabled = false
index = application
sourcetype = app:myapp
crcSalt = <SOURCE>
ignoreOlderThan = 7d
followTail = 0
```

**Key settings:**

| Setting | Description | Default |
|---------|-------------|---------|
| `disabled` | Enable/disable the input | false |
| `index` | Target index | default |
| `sourcetype` | Assigned sourcetype | auto-detected |
| `source` | Override source name | file path |
| `host` | Override host name | local hostname |
| `host_segment` | Use Nth segment of path as host | — |
| `host_regex` | Regex to extract host from path | — |
| `whitelist` | Only monitor files matching regex | — |
| `blacklist` | Skip files matching regex | — |
| `crcSalt` | Salt the CRC to distinguish identical files. Use `<SOURCE>` for file path. | — |
| `ignoreOlderThan` | Skip files not modified within this period | — |
| `followTail` | Start reading from end of file (0=beginning, 1=tail) | 0 |
| `recursive` | Monitor subdirectories | true |
| `time_before_close` | Seconds to wait before closing a file handle | 3 |

### Network Inputs (TCP/UDP)

```ini
# TCP input (for syslog or custom apps)
[tcp://514]
disabled = false
index = network
sourcetype = syslog
connection_host = dns

# UDP input (for syslog)
[udp://514]
disabled = false
index = network
sourcetype = syslog
connection_host = dns
no_appending_timestamp = true

# SSL/TLS TCP input
[tcp-ssl://1514]
disabled = false
index = network
sourcetype = syslog

[SSL]
serverCert = /opt/splunk/etc/auth/server.pem
sslPassword = <encrypted_password>
requireClientCert = false
```

### Windows Inputs

```ini
# Windows Event Log
[WinEventLog://Security]
disabled = false
index = wineventlog
sourcetype = WinEventLog:Security
evt_resolve_ad_obj = 1
checkpointInterval = 5
current_only = 0

[WinEventLog://System]
disabled = false
index = wineventlog
sourcetype = WinEventLog:System

[WinEventLog://Application]
disabled = false
index = wineventlog
sourcetype = WinEventLog:Application

# Windows Performance Monitoring
[perfmon://CPU]
disabled = false
object = Processor
counters = % Processor Time; % User Time; % Privileged Time
instances = _Total
interval = 30
index = perfmon
sourcetype = PerfmonMk2:CPU

[perfmon://Memory]
disabled = false
object = Memory
counters = Available MBytes; Committed Bytes; Pages/sec
interval = 30
index = perfmon
sourcetype = PerfmonMk2:Memory

[perfmon://LogicalDisk]
disabled = false
object = LogicalDisk
counters = % Free Space; Free Megabytes; Disk Read Bytes/sec; Disk Write Bytes/sec
instances = *
interval = 30
index = perfmon
sourcetype = PerfmonMk2:LogicalDisk
```

### Scripted Inputs

```ini
# Run a script every 60 seconds
[script:///opt/splunk/etc/apps/myapp/bin/collect_metrics.sh]
disabled = false
index = custom_metrics
sourcetype = custom:metrics
interval = 60
source = collect_metrics

# Run a script on a cron schedule
[script:///opt/splunk/etc/apps/myapp/bin/daily_report.py]
disabled = false
index = reports
sourcetype = custom:report
interval = 0 6 * * *
source = daily_report
```

---

## 4.3 HTTP Event Collector (HEC) — Deep Dive

### Architecture

```
Application → HTTP POST → ┌────────────────┐ → Indexing Pipeline
                           │ HEC Endpoint   │
                           │ (port 8088)    │
                           │                │
                           │ Token-based    │
                           │ authentication │
                           └────────────────┘
```

### Enabling HEC

```ini
# inputs.conf (on indexers or intermediate HEC receivers)
[http]
disabled = false
port = 8088
enableSSL = 1
dedicatedIoThreads = 2
maxThreads = 0
maxSockets = 0
```

### HEC Token Management

Tokens are created via Splunk Web (Settings → Data Inputs → HTTP Event Collector) or REST API:

```bash
# Create a HEC token via REST API
curl -k -u admin:password https://localhost:8089/servicesNS/admin/splunk_httpinput/data/inputs/http \
  -d name=my_app_token \
  -d index=application \
  -d sourcetype=app:myapp \
  -d useACK=false
```

### Sending Events to HEC

**Single event (JSON):**

```bash
curl -k https://splunk-hec.example.com:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -d '{"event": "User login successful", "sourcetype": "app:auth", "index": "application", "host": "web01", "time": 1715300400}'
```

**Batch events:**

```bash
curl -k https://splunk-hec.example.com:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -d '{"event": "event 1", "sourcetype": "app:myapp"}
{"event": "event 2", "sourcetype": "app:myapp"}
{"event": "event 3", "sourcetype": "app:myapp"}'
```

**Raw endpoint (for non-JSON data):**

```bash
curl -k "https://splunk-hec.example.com:8088/services/collector/raw?sourcetype=syslog&index=network" \
  -H "Authorization: Splunk <token>" \
  -d 'May 10 10:30:15 web01 sshd[12345]: Accepted publickey for admin from 10.0.1.5 port 22'
```

**Structured JSON event with fields:**

```bash
curl -k https://splunk-hec.example.com:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -d '{
    "time": 1715300400,
    "host": "web01",
    "source": "myapp",
    "sourcetype": "app:myapp",
    "index": "application",
    "event": {
      "action": "login",
      "user": "jdoe",
      "status": "success",
      "duration_ms": 142,
      "ip": "10.0.1.5"
    }
  }'
```

### HEC with Indexer Acknowledgment

Ensures events are committed to disk before acknowledging receipt.

```ini
# inputs.conf
[http]
useACK = true
```

**Client workflow:**
1. POST event → receive `ackId` in response.
2. Poll `/services/collector/ack` with `ackId`.
3. When `acks[ackId] = true`, the event is indexed.

```bash
# Send event
curl -k https://splunk-hec.example.com:8088/services/collector/event \
  -H "Authorization: Splunk <token>" \
  -H "X-Splunk-Request-Channel: <uuid>" \
  -d '{"event": "important event"}'
# Response: {"text":"Success","code":0,"ackId":42}

# Check acknowledgment
curl -k https://splunk-hec.example.com:8088/services/collector/ack \
  -H "Authorization: Splunk <token>" \
  -H "X-Splunk-Request-Channel: <uuid>" \
  -d '{"acks": [42]}'
# Response: {"acks":{"42":true}}
```

### HEC Load Balancing

```
                    ┌──────────────┐
Applications  ───▶ │ Load Balancer│ ───▶ Indexer 1 (HEC :8088)
                    │ (L7, sticky  │ ───▶ Indexer 2 (HEC :8088)
                    │  by channel) │ ───▶ Indexer 3 (HEC :8088)
                    └──────────────┘
```

- Use **layer 7 load balancing** for HEC.
- Enable **sticky sessions** by `X-Splunk-Request-Channel` header when using indexer acknowledgment.
- Health check endpoint: `GET /services/collector/health` (returns 200 if HEC is healthy).

---

## 4.4 props.conf — Deep Dive

`props.conf` controls how Splunk parses and extracts data at search time and index time.

### Sourcetype Definition Example

```ini
[apache:access]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)
TIME_FORMAT = %d/%b/%Y:%H:%M:%S %z
TIME_PREFIX = \[
MAX_TIMESTAMP_LOOKAHEAD = 40
TRUNCATE = 100000
CHARSET = UTF-8
category = Web
description = Apache HTTP Server access logs

# Field extractions at search time
EXTRACT-apache = ^(?P<clientip>[^ ]+)\s+(?P<ident>[^ ]+)\s+(?P<user>[^ ]+)\s+\[(?P<timestamp>[^\]]+)\]\s+"(?P<method>\w+)\s+(?P<uri>[^ ]+)\s+HTTP/(?P<http_version>[^"]+)"\s+(?P<status>\d+)\s+(?P<bytes>\d+)

# Use transforms for complex extractions
TRANSFORMS-set_index = route_apache_by_status
REPORT-extract_ua = extract_user_agent

# Index-time field extraction (use sparingly)
INDEXED_EXTRACTION = json

# Automatic lookups
LOOKUP-geo = geo_ip_lookup clientip AS clientip OUTPUT city country lat lon

# Event types
FIELDALIAS-src = clientip AS src

# Search-time sedcmd (data masking at search time)
SEDCMD-mask_email = s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}/[EMAIL_REDACTED]/g
```

### Critical props.conf Settings Reference

| Setting | Purpose | Example |
|---------|---------|---------|
| `TIME_FORMAT` | strptime format for timestamp | `%Y-%m-%dT%H:%M:%S.%3N%z` |
| `TIME_PREFIX` | Regex before timestamp | `timestamp=` |
| `MAX_TIMESTAMP_LOOKAHEAD` | Characters to scan for timestamp | 150 |
| `TZ` | Timezone if not in event | `America/New_York` |
| `LINE_BREAKER` | Regex to split raw data into lines | `([\r\n]+)` |
| `SHOULD_LINEMERGE` | Merge multiple lines into events | `true` or `false` |
| `BREAK_ONLY_BEFORE` | Only break before matching lines | `^\d{4}-\d{2}-\d{2}` |
| `MUST_BREAK_AFTER` | Always break after matching lines | `\}$` |
| `BREAK_ONLY_BEFORE_DATE` | Only break before date-like strings | `true` |
| `TRUNCATE` | Max event size in bytes | `10000` |
| `MAX_EVENTS` | Max lines to merge | `256` |
| `CHARSET` | Character encoding | `UTF-8` |
| `INDEXED_EXTRACTION` | Index-time structured extraction | `json`, `csv`, `tsv` |
| `KV_MODE` | Search-time KV extraction mode | `auto`, `json`, `xml`, `none` |
| `SEDCMD-<name>` | sed-style substitution | `s/password=[^&]*/password=XXXXX/g` |
| `TRANSFORMS-<name>` | Reference transforms.conf stanza | `route_by_sourcetype` |
| `REPORT-<name>` | Search-time field extraction | `extract_fields` |
| `EXTRACT-<name>` | Inline regex field extraction | `^(?P<field1>\w+)` |
| `FIELDALIAS-<name>` | Create field alias | `src_ip AS src` |
| `EVAL-<name>` | Calculated field | `duration_sec=duration_ms/1000` |
| `LOOKUP-<name>` | Automatic lookup | `lookup_table field1 OUTPUT field2` |

---

## 4.5 transforms.conf — Deep Dive

### Routing Events to Different Indexes

```ini
# transforms.conf
[route_by_severity]
REGEX = severity=(ERROR|CRITICAL)
DEST_KEY = _MetaData:Index
FORMAT = high_priority_index

[route_by_severity_low]
REGEX = severity=(INFO|DEBUG)
DEST_KEY = _MetaData:Index
FORMAT = low_priority_index

# props.conf
[myapp:logs]
TRANSFORMS-routing = route_by_severity, route_by_severity_low
```

### Field Extraction with transforms.conf

```ini
# transforms.conf
[extract_user_agent]
REGEX = "(?:GET|POST|PUT|DELETE)\s[^\s]+\sHTTP/[\d.]+" \d+ \d+ "[^"]*" "(?P<useragent>[^"]+)"
FORMAT = useragent::$1

[extract_json_fields]
REGEX = "user":"(?P<username>[^"]+)".*"action":"(?P<action>[^"]+)"
FORMAT = username::$1 action::$2

# Index-time field creation (use sparingly — increases storage)
[set_indexed_field_severity]
REGEX = severity=(?P<severity>\w+)
FORMAT = severity::$1
WRITE_META = true
```

### Data Masking at Ingest Time

```ini
# transforms.conf
[mask_credit_card]
REGEX = (\d{4})[- ]?(\d{4})[- ]?(\d{4})[- ]?(\d{4})
FORMAT = XXXX-XXXX-XXXX-$4
DEST_KEY = _raw

[mask_ssn]
REGEX = (\d{3})-(\d{2})-(\d{4})
FORMAT = XXX-XX-$3
DEST_KEY = _raw

# props.conf
[pci:transactions]
TRANSFORMS-mask = mask_credit_card, mask_ssn
```

### Null Queue (Dropping Events)

```ini
# transforms.conf
[drop_debug_events]
REGEX = severity=DEBUG
DEST_KEY = queue
FORMAT = nullQueue

# props.conf
[myapp:logs]
TRANSFORMS-drop = drop_debug_events
```

---

## 4.6 outputs.conf — Deep Dive

### Basic Load-Balanced Forwarding

```ini
[tcpout]
defaultGroup = primary_indexers
forceTimebasedAutoLB = true

[tcpout:primary_indexers]
server = idx1.example.com:9997, idx2.example.com:9997, idx3.example.com:9997
autoLBFrequency = 30
autoLBVolume = 1048576
useACK = true
```

### SSL/TLS Forwarding

```ini
[tcpout]
defaultGroup = secure_indexers

[tcpout:secure_indexers]
server = idx1.example.com:9997, idx2.example.com:9997
clientCert = /opt/splunkforwarder/etc/auth/client.pem
sslPassword = <encrypted>
sslVerifyServerCert = true
sslCommonNameToCheck = idx*.example.com
sslRootCAPath = /opt/splunkforwarder/etc/auth/ca.pem
```

### Indexer Discovery (Dynamic Server List)

Instead of hardcoding indexer IPs, forwarders can discover indexers via the Cluster Manager:

```ini
# outputs.conf on forwarder
[indexer_discovery:cluster1]
pass4SymmKey = <cluster_secret>
manager_uri = https://cm.example.com:8089

[tcpout:primary_indexers]
indexerDiscovery = cluster1
autoLBFrequency = 30
forceTimebasedAutoLB = true
useACK = true

[tcpout]
defaultGroup = primary_indexers
```

### Multi-Destination Routing

```ini
# Send to two different destinations
[tcpout]
defaultGroup = primary_indexers

[tcpout:primary_indexers]
server = idx1:9997, idx2:9997

[tcpout:secondary_cloud]
server = cloud-hec.example.com:9997

# Route specific data to secondary
# (done via props/transforms on HF, not UF)
```

---

## 4.7 Common Information Model (CIM)

The CIM is a set of standardized **data models** that define common field names and event categories. It's the foundation for Splunk ES, ITSI, and cross-sourcetype correlation.

### Why CIM Matters

Without CIM, each technology add-on (TA) produces fields with different names:
- Palo Alto: `src_ip`, `dst_ip`
- Cisco ASA: `source_address`, `destination_address`
- Windows: `Source Network Address`, `Destination Address`

CIM normalizes these to a common schema:
- All become `src` and `dest` in the **Network Traffic** data model.

### Key CIM Data Models

| Data Model | Purpose | Key Fields |
|-----------|---------|-----------|
| **Authentication** | Login/logout events | `action`, `app`, `src`, `dest`, `user`, `authentication_method` |
| **Change** | Configuration/system changes | `action`, `object`, `object_category`, `user`, `result`, `command` |
| **Malware** | Antivirus/anti-malware events | `action`, `file_name`, `file_hash`, `signature`, `dest`, `user` |
| **Intrusion_Detection** | IDS/IPS events | `action`, `category`, `severity`, `signature`, `src`, `dest`, `transport` |
| **Network_Traffic** | Firewall, flow, proxy events | `action`, `src`, `src_port`, `dest`, `dest_port`, `transport`, `bytes_in`, `bytes_out` |
| **Network_Resolution** | DNS events | `query`, `query_type`, `answer`, `reply_code`, `src`, `dest` |
| **Web** | HTTP/proxy events | `url`, `http_method`, `status`, `src`, `dest`, `http_user_agent`, `bytes` |
| **Email** | Email events | `sender`, `recipient`, `subject`, `action`, `file_name`, `src` |
| **Alerts** | Alert/notable events | `severity`, `app`, `signature`, `src`, `dest`, `type` |
| **Vulnerabilities** | Vulnerability scan results | `severity`, `signature`, `dest`, `cvss`, `cve`, `vendor_product` |
| **Endpoint** | Endpoint detection events | `action`, `process`, `process_id`, `parent_process`, `user`, `dest` |

### Making Data CIM-Compliant

1. **Field aliases** in `props.conf`:
```ini
[pan:traffic]
FIELDALIAS-src = src_ip AS src
FIELDALIAS-dest = dst_ip AS dest
FIELDALIAS-action = action AS action
FIELDALIAS-transport = proto AS transport
```

2. **Tags and event types** in `eventtypes.conf` and `tags.conf`:
```ini
# eventtypes.conf
[pan_traffic_allowed]
search = sourcetype=pan:traffic action=allowed

# tags.conf
[eventtype=pan_traffic_allowed]
network = enabled
communicate = enabled
allowed = enabled
```

3. **Validate CIM compliance:**
```spl
| datamodel Network_Traffic All_Traffic search
| head 10
| table src, dest, src_port, dest_port, transport, action, bytes_in, bytes_out
```

---

## 4.8 Cloud Data Collection Patterns

### AWS

```ini
# inputs.conf — Splunk Add-on for AWS

# S3 input (via SQS notification)
[aws_s3://cloudtrail]
aws_account = my_aws_account
aws_region = us-east-1
bucket_name = my-cloudtrail-bucket
sqs_queue = https://sqs.us-east-1.amazonaws.com/123456789/splunk-cloudtrail
sourcetype = aws:cloudtrail
index = aws
interval = 30

# CloudWatch Logs
[aws_cloudwatch_logs://vpc_flow_logs]
aws_account = my_aws_account
aws_region = us-east-1
log_groups = /aws/vpc/flowlogs
sourcetype = aws:cloudwatchlogs:vpcflow
index = aws
interval = 600

# AWS Config
[aws_config://config_changes]
aws_account = my_aws_account
aws_region = us-east-1
sourcetype = aws:config:notification
index = aws
```

### Azure

```ini
# inputs.conf — Splunk Add-on for Azure

[azure_event_hub://activity_logs]
azure_app_account = my_azure_account
event_hub_namespace = my-event-hub-ns
event_hub_name = insights-operational-logs
consumer_group = $Default
sourcetype = azure:monitor:aad
index = azure
```

### GCP

```ini
# inputs.conf — Splunk Add-on for GCP

[google_cloud_pubsub://audit_logs]
google_credentials_name = my_gcp_creds
google_project_id = my-project-123
google_subscriptions = splunk-audit-sub
sourcetype = google:gcp:pubsub:message
index = gcp
```

---

## 4.9 Ingest Actions

Ingest Actions (Splunk 8.2+) allow you to filter, mask, and route data **before** it is indexed, reducing license consumption.

### Types of Ingest Actions

| Action | Purpose | License Impact |
|--------|---------|---------------|
| **Filter** | Drop events matching criteria | Dropped events don't count |
| **Mask** | Replace sensitive data patterns | No license impact |
| **Route** | Send to different indexes or destinations | Can route to null (drop) or cheaper tiers |

### Configuration (via Splunk Web or ingest-actions.conf)

```ini
# ingest-actions.conf
[rulesets]
0 = my_ruleset

[my_ruleset]
0.predicate = sourcetype::syslog AND host::debug-*
0.action = drop

1.predicate = sourcetype::app:payment
1.action = mask
1.regex = \b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b
1.replacement = XXXX-XXXX-XXXX-XXXX

2.predicate = sourcetype::app:debug
2.action = route
2.dest = nullQueue
```

---

## 4.10 Data Onboarding Methodology

### Step-by-Step Process

1. **Discovery**: Identify all data sources, volume estimates, format, and sensitivity.
2. **Classification**: Categorize by priority (security, compliance, operational, business).
3. **Source Analysis**: Obtain sample data; analyze format, timestamps, multi-line patterns.
4. **Sourcetype Assignment**: Map to existing TAs or create custom sourcetypes.
5. **Index Design**: Create appropriate indexes based on retention, access, and volume.
6. **Configuration Development**: Build props.conf, transforms.conf, inputs.conf.
7. **CIM Mapping**: Map fields to CIM data models; add field aliases, tags, event types.
8. **Testing**: Validate in dev/staging environment; check parsing, timestamps, field extraction.
9. **Validation Queries**:

```spl
# Check event count and distribution
index=new_index sourcetype=new_sourcetype
| timechart span=1h count

# Verify timestamp extraction
index=new_index sourcetype=new_sourcetype
| eval time_diff = abs(_time - _indextime)
| where time_diff > 300
| stats count as late_events

# Check for parsing errors
index=_internal source=*splunkd.log log_level=WARN component=DateParser
| stats count by data_source

# Validate field extraction
index=new_index sourcetype=new_sourcetype
| fieldsummary
| table field count distinct_count is_exact
```

10. **Production Deployment**: Roll out via deployment server; monitor ingestion health.
11. **Documentation**: Record sourcetype details, index assignments, CIM mappings, owners.

---

*Next: [Part 5 — SPL Fundamentals](05-spl-fundamentals.md)*
