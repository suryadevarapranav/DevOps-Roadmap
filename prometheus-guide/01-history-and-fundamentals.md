# Part 1: History and Fundamentals

## Table of Contents
1. [Origins and Evolution](#origins-and-evolution)
2. [Core Architecture](#core-architecture)
3. [Metric Types Deep Dive](#metric-types-deep-dive)
4. [Data Model](#data-model)
5. [Instrumentation Libraries](#instrumentation-libraries)
6. [Prometheus vs Alternatives](#prometheus-vs-alternatives)
7. [Deployment Models](#deployment-models)

---

## Origins and Evolution

### SoundCloud Era (2012-2015)

Prometheus was born at SoundCloud in 2012 to solve specific observability challenges that existing solutions couldn't address adequately.

**The Problem Space:**
- SoundCloud was transitioning from monolithic to microservices architecture
- Existing monitoring tools (Nagios, Graphite, StatsD) were inadequate for:
  - Dynamic service discovery in containerized environments
  - Multi-dimensional data model (tags/labels)
  - Reliable alerting at scale
  - Cost-effective storage for high-cardinality metrics

**Key Design Decisions:**
1. **Pull-based model** - Prometheus scrapes metrics from targets (vs push in StatsD)
2. **Multi-dimensional data** - Labels enable slicing/dicing without metric explosion
3. **Local storage** - Each Prometheus server is autonomous (no distributed storage dependency)
4. **Built-in service discovery** - Automatic target discovery for dynamic environments
5. **Powerful query language** - PromQL enables complex real-time analytics

**Initial Team:**
- Matt T. Proud - Original creator
- Julius Volz - Co-creator, PromQL designer
- Inspired by Google's Borgmon (internal monitoring system)

### Open Source Release (2015)

January 2015: Prometheus released as open source under Apache 2.0 license
- Immediate traction in container/Kubernetes ecosystem
- Filled gap for cloud-native monitoring
- Community-driven exporter ecosystem emerged

### CNCF Journey (2016-2018)

**May 2016:** Prometheus joined Cloud Native Computing Foundation (CNCF)
- Second CNCF project after Kubernetes
- Signal of strategic importance for cloud-native monitoring

**August 2018:** Graduated from CNCF
- Criteria met: production adoption, healthy governance, committed maintainers
- Graduation validated Prometheus as industry-standard monitoring

### Version 2.0 and TSDB Rewrite (2017)

**November 2017:** Prometheus 2.0 released with completely rewritten storage engine

**Old Storage (Prometheus 1.x):**
- One file per time series
- Performance degraded with high cardinality
- Compaction was slow and resource-intensive
- Retention management was complex

**New TSDB (Prometheus 2.x):**
- Custom time-series database optimized for Prometheus workload
- 2-hour blocks with efficient compaction
- Up to 40% less storage space
- 3x faster query performance
- Significantly better handling of high cardinality

**Impact:**
- Enabled Prometheus to scale to millions of time series
- Reduced memory footprint
- Made Prometheus viable for large enterprises

### Ecosystem Evolution (2018-Present)

**Long-term Storage Solutions:**
- **Thanos** (2018) - Unlimited retention, global query view
- **Cortex** (2018) - Multi-tenant horizontally scalable Prometheus
- **Mimir** (2022) - Grafana Labs' Cortex successor with better performance

**Kubernetes Integration:**
- Prometheus Operator (2017) - Kubernetes-native deployment
- kube-prometheus stack (2018) - Complete monitoring stack for Kubernetes

**Remote Write Protocol:**
- Standardized protocol for sending metrics to external systems
- Enabled integration with commercial vendors
- Foundation for federation patterns

**Current State (2026):**
- De facto standard for cloud-native monitoring
- Deployed by majority of Fortune 500 companies
- Active community with 2000+ contributors
- 100+ official exporters
- Adopted by major cloud providers (AWS, GCP, Azure)

---

## Core Architecture

### Pull-Based Model

Prometheus uses a **pull model** where the server scrapes metrics from HTTP endpoints on targets, rather than targets pushing metrics.

**Pull Model Flow:**
```
┌─────────────────────┐
│  Prometheus Server  │
└──────────┬──────────┘
           │ HTTP GET /metrics every 15s (configurable)
           ↓
┌──────────────────────┐
│   Target Service     │
│  ┌───────────────┐   │
│  │ /metrics      │   │  Exposes metrics in text format
│  │ endpoint      │   │  
│  └───────────────┘   │
└──────────────────────┘
```

**Advantages of Pull:**

1. **Centralized Control**
   - Scrape intervals configured centrally
   - Easy to identify targets that are down (failed scrapes)
   - No need to configure targets with Prometheus server addresses

2. **Target Health Detection**
   - Prometheus knows immediately when a target is unreachable
   - `up{job="service"}` metric automatically tracks target availability
   - Failed scrapes don't cause data loss (just gaps in data)

3. **Network Simplicity**
   - Targets don't need to know about Prometheus
   - Firewall rules simpler (only Prometheus needs outbound access)
   - Multiple Prometheus instances can scrape same targets

4. **Development Workflow**
   - Can run Prometheus locally and point at any target
   - Easy to test metrics endpoints with curl
   - No need to reconfigure services to switch monitoring systems

**Disadvantages:**
- Requires network connectivity from Prometheus to targets
- All targets must expose HTTP endpoints
- Short-lived jobs need special handling (Push Gateway)
- Targets behind NAT/firewalls need workarounds

### Architecture Components

```
┌────────────────────────────────────────────────────────────────────┐
│                        Prometheus Server                           │
│                                                                    │
│  ┌──────────────┐      ┌──────────────┐      ┌─────────────────┐ │
│  │   Retrieval  │─────→│     TSDB     │←────→│  HTTP Server    │ │
│  │  (Scraping)  │      │  (Storage)   │      │  (Queries/API)  │ │
│  └──────┬───────┘      └──────┬───────┘      └────────┬────────┘ │
│         │                     │                       │          │
│         │              ┌──────▼───────┐               │          │
│         │              │    Rules     │               │          │
│         │              │   Engine     │               │          │
│         │              └──────┬───────┘               │          │
│         │                     │                       │          │
│  ┌──────▼─────────────────────▼───────────────────────▼────────┐ │
│  │              Service Discovery / Targets                    │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
         │                      │                          │
         ↓                      ↓                          ↓
┌─────────────────┐    ┌───────────────┐        ┌──────────────────┐
│ Service         │    │ Alertmanager  │        │  Visualization   │
│ Discovery       │    │               │        │  (Grafana)       │
│ (K8s, EC2, etc) │    └───────────────┘        └──────────────────┘
└─────────────────┘
         │
         ↓
┌─────────────────┐
│ Targets:        │
│ - Services      │
│ - Exporters     │
│ - Push Gateway  │
└─────────────────┘
```

**Component Details:**

### 1. Retrieval (Scrape Engine)

**Responsibilities:**
- Fetch metrics from configured targets via HTTP
- Apply relabeling rules
- Validate metric format
- Track scrape success/failure

**Scrape Lifecycle:**
```
1. Service Discovery provides target list
2. Apply relabeling (determine final targets and labels)
3. HTTP GET to target's /metrics endpoint
4. Parse metrics in Prometheus text format
5. Apply metric relabeling (modify label sets)
6. Store samples in TSDB
7. Record scrape metadata (duration, sample count, errors)
```

**Automatic Metrics:**
- `up{job="x", instance="y"}` - 1 if scrape succeeded, 0 if failed
- `scrape_duration_seconds` - Time taken to scrape target
- `scrape_samples_scraped` - Number of samples target exposed
- `scrape_samples_post_metric_relabeling` - Samples after relabeling
- `scrape_series_added` - New time series in this scrape

**Configuration Example:**
```yaml
scrape_configs:
  - job_name: 'my-service'
    scrape_interval: 30s      # Override global interval
    scrape_timeout: 10s       # Must be <= scrape_interval
    metrics_path: '/metrics'  # Default endpoint
    scheme: https             # Use TLS
    
    tls_config:
      ca_file: /etc/prometheus/ca.crt
      cert_file: /etc/prometheus/client.crt
      key_file: /etc/prometheus/client.key
    
    static_configs:
      - targets: ['service1:8080', 'service2:8080']
        labels:
          environment: production
          team: platform
```

### 2. TSDB (Time-Series Database)

Prometheus 2.x uses a custom TSDB optimized for time-series workloads.

**Storage Structure:**
```
data/
├── 01HVWXYZ123456789ABCDEF/   # 2-hour block
│   ├── chunks/
│   │   └── 000001             # Compressed time series data
│   ├── index                  # Inverted index for label queries
│   └── meta.json              # Block metadata
├── 01HVXY123456789ABCDEFGH/   # Another 2-hour block
│   ├── chunks/
│   ├── index
│   └── meta.json
├── wal/                       # Write-Ahead Log
│   ├── 00000000
│   └── 00000001
└── chunks_head/               # Memory-mapped head chunks
    └── 000001
```

**Key Concepts:**

**Write-Ahead Log (WAL):**
- All incoming samples written to WAL first
- Provides crash recovery
- Segmented files (128MB default)
- Replayed on startup to restore head block

**Head Block:**
- Most recent 2-3 hours of data
- Kept in memory for fast access
- Periodically persisted to disk as 2-hour blocks
- Uses memory-mapped chunks for overflow

**Blocks:**
- Immutable 2-hour chunks of data
- Contains: compressed samples + inverted index + metadata
- Compacted into larger blocks over time (2h → 4h → 8h → 16h)
- Enables efficient queries across time ranges

**Compaction:**
```
Initial: [2h][2h][2h][2h]
Level 1: [4h----][4h----]
Level 2: [8h-------------]
```
- Reduces storage space (better compression)
- Reduces number of blocks to query
- Removes deleted samples
- Happens automatically in background

**Retention:**
- Time-based: `--storage.tsdb.retention.time=15d`
- Size-based: `--storage.tsdb.retention.size=100GB`
- Oldest blocks deleted when limits exceeded

### 3. HTTP Server

Provides multiple endpoints:

**Query API:**
- `/api/v1/query` - Instant query at single point in time
- `/api/v1/query_range` - Range query over time period
- `/api/v1/series` - List time series matching selectors
- `/api/v1/labels` - List all label names
- `/api/v1/label/<name>/values` - List values for specific label

**Management API:**
- `/api/v1/targets` - Show scrape target status
- `/api/v1/rules` - Show recording/alerting rules
- `/api/v1/alerts` - Show active alerts
- `/api/v1/status/config` - Show current configuration

**Administrative:**
- `/-/healthy` - Health check endpoint
- `/-/ready` - Readiness check (for K8s)
- `/-/reload` - Trigger configuration reload (requires flag)
- `/metrics` - Prometheus's own metrics

**Web UI:**
- `/graph` - Query interface with graph visualization
- `/alerts` - Active alerts view
- `/targets` - Scrape targets status
- `/config` - Current configuration display

### 4. Rules Engine

Evaluates two types of rules at regular intervals:

**Recording Rules:**
- Pre-compute expensive queries
- Store results as new time series
- Evaluated at global `evaluation_interval` (default: 1m)

**Alerting Rules:**
- Evaluate boolean expressions
- Send alerts to Alertmanager when firing
- Track alert state: inactive → pending → firing

**Evaluation Cycle:**
```
Every evaluation_interval (e.g., 60s):
  For each rule group:
    Execute queries at current timestamp
    For recording rules: store new samples
    For alerting rules: evaluate conditions and send to Alertmanager
```

### 5. Service Discovery

Automatically discovers targets to scrape.

**Supported Mechanisms:**
- `kubernetes_sd_config` - Kubernetes API
- `ec2_sd_config` - AWS EC2 instances
- `azure_sd_config` - Azure VMs
- `gce_sd_config` - Google Compute Engine
- `consul_sd_config` - Consul services
- `dns_sd_config` - DNS SRV records
- `file_sd_config` - JSON/YAML files (for custom integrations)

**Benefits:**
- No manual target configuration
- Targets added/removed automatically
- Metadata extracted as labels
- Enables dynamic cloud environments

### Scrape Cycle

Understanding the scrape cycle is critical for troubleshooting:

```
T=0s:   Prometheus queries service discovery
T=0s:   Service discovery returns targets with __meta_* labels
T=0s:   Relabeling applied to determine final targets
T=0s:   HTTP GET to target1:8080/metrics
T=0.2s: Parse response, extract metrics
T=0.2s: Apply metric relabeling
T=0.2s: Store samples in TSDB
T=0.2s: HTTP GET to target2:8080/metrics
...
T=30s:  Wait until next scrape interval
T=30s:  Repeat cycle
```

**Scrape Parallelism:**
- Prometheus scrapes targets in parallel (configurable concurrency)
- Default: scrape one target per CPU core simultaneously
- Large deployments may need tuning

**Scrape Jitter:**
- Prometheus adds small random jitter to scrape times
- Prevents thundering herd when scraping many targets
- Spreads load over scrape interval

---

## Metric Types Deep Dive

Prometheus defines four metric types. Understanding when to use each is crucial for effective instrumentation.

### 1. Counter

**Definition:** A monotonically increasing value that only goes up (or resets to zero).

**Characteristics:**
- Value only increases or resets to 0
- Resets when process restarts
- Never decreases under normal operation
- Stored as float64 in Prometheus

**Use Cases:**
- Request counts
- Error counts
- Tasks completed
- Bytes sent/received
- Cache hits/misses

**Implementation Pattern:**
```python
from prometheus_client import Counter

http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

# Increment by 1
http_requests_total.labels(method='GET', endpoint='/api/users', status='200').inc()

# Increment by N
bytes_sent_total.inc(1024)
```

**Querying Counters:**

Counters must be used with `rate()`, `irate()`, or `increase()` to be meaningful:

```promql
# Requests per second averaged over 5 minutes
rate(http_requests_total[5m])

# Total requests in last hour
increase(http_requests_total[1h])

# Instantaneous rate (last 2 data points)
irate(http_requests_total[5m])
```

**Why Rate is Necessary:**
- Raw counter values are meaningless (cumulative since process start)
- Counters reset on process restart (rate() handles this automatically)
- Rates normalize across different uptime durations

**Counter Naming Convention:**
- MUST end with `_total` suffix
- Examples: `http_requests_total`, `errors_total`, `bytes_processed_total`

**Common Mistakes:**
1. Using gauge when you need counter (e.g., incrementing/decrementing)
2. Forgetting `_total` suffix
3. Querying raw counter without rate()
4. Using counter for values that can decrease

### 2. Gauge

**Definition:** A value that can arbitrarily go up or down.

**Characteristics:**
- Represents current state at scrape time
- Can increase or decrease
- No special handling needed for querying
- Reflects instantaneous measurement

**Use Cases:**
- Temperature
- Memory usage
- Queue size
- Number of in-progress requests
- CPU utilization percentage
- Disk space available

**Implementation Pattern:**
```python
from prometheus_client import Gauge

memory_usage_bytes = Gauge(
    'memory_usage_bytes',
    'Memory usage in bytes',
    ['type']
)

# Set to specific value
memory_usage_bytes.labels(type='heap').set(1024 * 1024 * 512)

# Increment
active_connections.inc()  # Increment by 1
active_connections.inc(5) # Increment by 5

# Decrement
active_connections.dec()  # Decrement by 1
active_connections.dec(3) # Decrement by 3

# Track function execution time and in-progress calls
@memory_usage_bytes.track_inprogress()
def process_request():
    pass
```

**Querying Gauges:**

Gauges can be used directly or with aggregation:

```promql
# Current memory usage
memory_usage_bytes{type="heap"}

# Average over time (smoothing)
avg_over_time(memory_usage_bytes[5m])

# Maximum memory in last hour
max_over_time(memory_usage_bytes[1h])

# Derivative (rate of change)
deriv(memory_usage_bytes[5m])
```

**Gauge vs Counter Decision:**

Use **Counter** when:
- Value only increases (counts events)
- Resets are acceptable/expected
- You care about rate of change

Use **Gauge** when:
- Value represents current state
- Can increase or decrease freely
- You care about absolute value at a point in time

**Examples:**

| Metric | Type | Reasoning |
|--------|------|-----------|
| HTTP requests | Counter | Only increases, track rate |
| Active connections | Gauge | Goes up and down |
| Queue depth | Gauge | Current state matters |
| Bytes sent | Counter | Only increases, track rate |
| Temperature | Gauge | Can fluctuate |
| Error count | Counter | Only increases, track rate |

### 3. Histogram

**Definition:** Samples observations and counts them in configurable buckets, also provides sum.

**Characteristics:**
- Creates multiple time series: `_bucket`, `_sum`, `_count`
- Buckets are cumulative (le="10" includes all values ≤ 10)
- Configured with predefined bucket boundaries
- Cannot calculate exact percentiles, only approximations

**Use Cases:**
- Request duration
- Response size
- Query latency
- Any measurement where distribution matters

**Implementation Pattern:**
```python
from prometheus_client import Histogram

request_duration_seconds = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration in seconds',
    ['method', 'endpoint'],
    buckets=[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
)

# Observe a value
request_duration_seconds.labels(method='GET', endpoint='/api/users').observe(0.234)

# Time a function
@request_duration_seconds.labels(method='POST', endpoint='/api/orders').time()
def create_order():
    # ... processing ...
    pass

# Manual timing
with request_duration_seconds.labels(method='DELETE', endpoint='/api/items').time():
    # ... processing ...
    pass
```

**Generated Time Series:**

For the above histogram, Prometheus creates these metrics:

```
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.005"} 45
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.01"} 123
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.025"} 456
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.05"} 789
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.1"} 1234
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.25"} 2345
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="0.5"} 3456
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="1.0"} 4567
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="2.5"} 5678
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="5.0"} 6789
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="10.0"} 7890
http_request_duration_seconds_bucket{method="GET", endpoint="/api/users", le="+Inf"} 8000
http_request_duration_seconds_sum{method="GET", endpoint="/api/users"} 4500.5
http_request_duration_seconds_count{method="GET", endpoint="/api/users"} 8000
```

**Bucket Selection Strategy:**

Choose buckets based on expected value distribution:

```python
# API latency (milliseconds converted to seconds)
buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]

# Database query duration (sub-second to seconds)
buckets=[0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0]

# Background job duration (seconds to minutes)
buckets=[1, 5, 10, 30, 60, 120, 300, 600, 1800, 3600]

# Response size (bytes to megabytes)
buckets=[100, 1000, 10000, 100000, 1000000, 10000000]
```

**Querying Histograms:**

Calculate quantiles using `histogram_quantile()`:

```promql
# 95th percentile request duration
histogram_quantile(
  0.95,
  rate(http_request_duration_seconds_bucket[5m])
)

# 50th, 90th, 99th percentiles
histogram_quantile(0.50, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.90, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Average request duration
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])

# Request rate
rate(http_request_duration_seconds_count[5m])
```

**Aggregation:**

Histograms can be aggregated across dimensions:

```promql
# 95th percentile across all endpoints
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# 95th percentile per endpoint
histogram_quantile(
  0.95,
  sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m]))
)
```

**Cardinality Consideration:**

Each histogram creates `len(buckets) + 2` time series per label combination:
- N bucket series (`_bucket{le="..."}`)
- 1 sum series (`_sum`)
- 1 count series (`_count`)

Example: 10 buckets + 3 label combinations = (10+2) × 3 = 36 time series

### 4. Summary

**Definition:** Similar to histogram but calculates quantiles on the client side.

**Characteristics:**
- Creates `_sum`, `_count`, and quantile time series (e.g., `{quantile="0.95"}`)
- Quantiles calculated in application (not Prometheus)
- Cannot aggregate quantiles across dimensions
- Lower query-time cost but less flexible

**Use Cases:**
- When you know exact quantiles needed upfront
- When aggregation across dimensions isn't required
- When query-time performance is critical

**Implementation Pattern:**
```python
from prometheus_client import Summary

request_duration_seconds = Summary(
    'http_request_duration_seconds',
    'HTTP request duration in seconds',
    ['method', 'endpoint']
)

# Observe a value
request_duration_seconds.labels(method='GET', endpoint='/api/users').observe(0.234)
```

**Generated Time Series:**
```
http_request_duration_seconds{method="GET", endpoint="/api/users", quantile="0.5"} 0.12
http_request_duration_seconds{method="GET", endpoint="/api/users", quantile="0.9"} 0.45
http_request_duration_seconds{method="GET", endpoint="/api/users", quantile="0.99"} 1.23
http_request_duration_seconds_sum{method="GET", endpoint="/api/users"} 4500.5
http_request_duration_seconds_count{method="GET", endpoint="/api/users"} 8000
```

**Querying Summaries:**

Summaries are queried directly (no `histogram_quantile` needed):

```promql
# 95th percentile (pre-calculated)
http_request_duration_seconds{quantile="0.95"}

# Average request duration
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])
```

### Histogram vs Summary

| Feature | Histogram | Summary |
|---------|-----------|---------|
| Quantile calculation | Server-side (query time) | Client-side (observation time) |
| Aggregation | Can aggregate across labels | Cannot aggregate quantiles |
| Bucket configuration | Define upfront | N/A (quantiles defined) |
| Accuracy | Approximate (bucket-based) | Exact (within time window) |
| Query cost | Higher (histogram_quantile) | Lower (direct read) |
| Flexibility | High (any quantile at query time) | Low (only configured quantiles) |
| Memory usage | Fixed (per bucket) | Variable (sliding window) |
| Cardinality | Higher (more buckets) | Lower (fewer quantiles) |

**Recommendation:**
- **Use Histogram** in most cases (more flexible, aggregatable)
- **Use Summary** only when:
  - You absolutely need exact quantiles
  - Aggregation across dimensions isn't needed
  - Query performance is critical

---

## Data Model

Prometheus's data model is the foundation of its power and performance.

### Time Series

**Definition:** A time series is uniquely identified by a metric name and a set of label key-value pairs.

**Structure:**
```
<metric_name>{<label_name>=<label_value>, ...}
```

**Examples:**
```
http_requests_total{method="GET", endpoint="/api/users", status="200"}
http_requests_total{method="POST", endpoint="/api/users", status="201"}
http_requests_total{method="GET", endpoint="/api/orders", status="200"}
node_cpu_seconds_total{cpu="0", mode="idle"}
node_cpu_seconds_total{cpu="0", mode="system"}
```

Each unique combination of metric name + labels creates a separate time series.

### Metric Names

**Rules:**
- Must match regex: `[a-zA-Z_:][a-zA-Z0-9_:]*`
- Colons (`:`) reserved for recording rules
- Should be descriptive and follow naming conventions

**Naming Conventions:**

**Format:** `<namespace>_<name>_<unit>_<suffix>`

```
# Counter
http_requests_total
http_request_duration_seconds_total
process_cpu_seconds_total

# Gauge
node_memory_available_bytes
go_goroutines
http_requests_in_flight

# Histogram/Summary
http_request_duration_seconds  # No suffix
```

**Units:**
- `seconds` - time
- `bytes` - size
- `total` - counter suffix
- `ratio` - 0-1 value (e.g., 0.95 = 95%)
- `percent` - 0-100 value (avoid if possible, use ratio)

**Namespaces:**
- Application name: `myapp_http_requests_total`
- Exporter name: `node_cpu_seconds_total`, `mysql_up`
- Subsystem: `http_requests_total`, `database_queries_total`

### Labels

Labels are the key to Prometheus's multi-dimensional data model.

**Characteristics:**
- Key-value pairs associated with time series
- Used for filtering and aggregation
- Changing any label value creates new time series
- Label names must match: `[a-zA-Z_][a-zA-Z0-9_]*`

**Label Naming Conventions:**

**Good Labels (Low Cardinality):**
```
method="GET"              # HTTP method (fixed set: GET, POST, PUT, DELETE)
status="200"              # HTTP status (finite set: 200, 404, 500, etc.)
environment="production"  # Environment (dev, staging, production)
region="us-east-1"        # Cloud region (limited set)
datacenter="dc1"          # Datacenter name
version="v1.2.3"          # Application version
team="platform"           # Owning team
```

**Bad Labels (High Cardinality):**
```
user_id="12345"          # Unique per user - millions of values
request_id="abc-123"     # Unique per request - unbounded
email="user@example.com" # Unique per user
timestamp="1234567890"   # Unique per sample
path="/api/users/123"    # With IDs - unbounded
```

**Cardinality Rules:**
- Label values should be from a bounded set
- Total time series = product of all label cardinalities
- Example: `method (4) × status (10) × endpoint (50) = 2,000 time series`

**Reserved Labels:**
- `job` - Scrape job name (configured in Prometheus)
- `instance` - Scrape target instance (host:port)
- Labels starting with `__` are internal (removed after relabeling)

### Samples

**Definition:** A sample is a single data point consisting of:
- Float64 value
- Millisecond-precision timestamp

**Format:**
```
<metric_name>{<labels>} <value> <timestamp>
```

**Example:**
```
http_requests_total{method="GET", endpoint="/api/users", status="200"} 12345 1640995200000
```

**Staleness:**
- If a time series isn't scraped for 5 minutes, it's considered stale
- Stale series excluded from queries
- Allows detecting disappeared targets

### Cardinality

**Definition:** Cardinality is the number of unique time series.

**Formula:**
```
Cardinality = Product of all label value cardinalities

Example:
  metric: http_requests_total
  labels:
    - method: 4 values (GET, POST, PUT, DELETE)
    - endpoint: 20 values
    - status: 10 values (200, 201, 400, 401, 403, 404, 500, 502, 503, 504)
  
  Cardinality = 4 × 20 × 10 = 800 time series
```

**Why Cardinality Matters:**

1. **Memory Usage:**
   - Each time series uses ~3KB of memory
   - 1 million time series = ~3GB memory
   - High cardinality can cause OOM (Out of Memory)

2. **Query Performance:**
   - More time series = slower queries
   - Aggregations must process all matching series

3. **Storage:**
   - More time series = more disk space
   - Compression less effective with sparse data

**Cardinality Best Practices:**

1. **Avoid high-cardinality labels:**
   ```
   # BAD - user_id has millions of values
   http_requests_total{user_id="12345"}
   
   # GOOD - aggregate to user tier
   http_requests_total{user_tier="premium"}
   ```

2. **Parameterize endpoints:**
   ```
   # BAD - unique path per user
   http_requests_total{path="/api/users/12345"}
   
   # GOOD - parameterized path
   http_requests_total{endpoint="/api/users/:id"}
   ```

3. **Limit label values:**
   ```
   # BAD - error message as label
   errors_total{message="Failed to connect to database: timeout after 30s"}
   
   # GOOD - error type only
   errors_total{type="database_timeout"}
   ```

4. **Drop unused labels:**
   ```yaml
   # Use metric_relabel_configs to drop labels
   metric_relabel_configs:
     - source_labels: [user_id]
       action: labeldrop
       regex: user_id
   ```

**Monitoring Cardinality:**

```promql
# Total time series in Prometheus
sum(prometheus_tsdb_head_series)

# Time series per job
count by (job) ({__name__=~".+"})

# Top metrics by cardinality
topk(10, count by (__name__) ({__name__=~".+"}))

# Cardinality per metric
count by (__name__) ({__name__=~".+"})
```

---

## Instrumentation Libraries

Official Prometheus client libraries for direct instrumentation:

### Supported Languages

| Language | Library | Repository |
|----------|---------|------------|
| Go | `prometheus/client_golang` | https://github.com/prometheus/client_golang |
| Java | `prometheus/client_java` | https://github.com/prometheus/client_java |
| Python | `prometheus/client_python` | https://github.com/prometheus/client_python |
| Ruby | `prometheus/client_ruby` | https://github.com/prometheus/client_ruby |
| Rust | `tikv/rust-prometheus` | https://github.com/tikv/rust-prometheus |

**Third-party libraries:** Node.js, PHP, C++, Scala, Elixir, and many more

### Python Example

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time
import random

# Define metrics
request_count = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

request_duration = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

active_requests = Gauge(
    'http_requests_in_flight',
    'In-flight HTTP requests'
)

# Instrument application
def handle_request(method, endpoint):
    active_requests.inc()
    start_time = time.time()
    
    try:
        # Simulate processing
        time.sleep(random.uniform(0.01, 0.5))
        status = random.choice([200, 200, 200, 404, 500])
        
        # Record metrics
        request_count.labels(method=method, endpoint=endpoint, status=status).inc()
        return status
    finally:
        duration = time.time() - start_time
        request_duration.labels(method=method, endpoint=endpoint).observe(duration)
        active_requests.dec()

# Start metrics endpoint
start_http_server(8000)  # Exposes /metrics on port 8000

# Application loop
while True:
    handle_request('GET', '/api/users')
    handle_request('POST', '/api/orders')
```

### Go Example

```go
package main

import (
    "math/rand"
    "net/http"
    "time"
    
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    requestCount = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total HTTP requests",
        },
        []string{"method", "endpoint", "status"},
    )
    
    requestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration",
            Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1.0, 5.0},
        },
        []string{"method", "endpoint"},
    )
    
    activeRequests = promauto.NewGauge(
        prometheus.GaugeOpts{
            Name: "http_requests_in_flight",
            Help: "In-flight HTTP requests",
        },
    )
)

func handleRequest(method, endpoint string) {
    activeRequests.Inc()
    defer activeRequests.Dec()
    
    timer := prometheus.NewTimer(requestDuration.WithLabelValues(method, endpoint))
    defer timer.ObserveDuration()
    
    // Simulate processing
    time.Sleep(time.Duration(rand.Intn(500)) * time.Millisecond)
    
    status := []string{"200", "200", "200", "404", "500"}[rand.Intn(5)]
    requestCount.WithLabelValues(method, endpoint, status).Inc()
}

func main() {
    // Expose /metrics endpoint
    http.Handle("/metrics", promhttp.Handler())
    go http.ListenAndServe(":8000", nil)
    
    // Application loop
    for {
        handleRequest("GET", "/api/users")
        handleRequest("POST", "/api/orders")
        time.Sleep(100 * time.Millisecond)
    }
}
```

---

## Prometheus vs Alternatives

### Prometheus vs InfluxDB

| Feature | Prometheus | InfluxDB |
|---------|-----------|----------|
| Data model | Multi-dimensional (labels) | Tags + fields |
| Collection | Pull | Push or pull |
| Query language | PromQL | InfluxQL or Flux |
| Clustering | No (use federation) | InfluxDB Enterprise |
| Alerting | Built-in | External (Kapacitor) |
| Storage | Local TSDB | InfluxDB engine |
| Use case | Metrics + alerting | General time-series data |

**Choose Prometheus when:**
- Kubernetes/cloud-native monitoring
- Service discovery is critical
- Built-in alerting needed
- Pull model preferred

**Choose InfluxDB when:**
- IoT data ingestion
- Custom dashboards primary use case
- Push model required
- Non-metrics time-series data

### Prometheus vs Datadog

| Feature | Prometheus | Datadog |
|---------|-----------|---------|
| Deployment | Self-hosted | SaaS |
| Cost | Free (infrastructure cost) | Per-host pricing |
| Data retention | Limited (or use Thanos) | Unlimited (paid tiers) |
| Setup | Manual configuration | Agent-based |
| Customization | Full control | Limited |
| Integrations | Exporter-based | 600+ integrations |

**Choose Prometheus when:**
- Full control required
- Cost-sensitive (high volume)
- On-premise or hybrid cloud
- Custom metrics architecture

**Choose Datadog when:**
- Want managed solution
- Need APM + logs + metrics
- Prefer minimal setup
- Budget for per-host pricing

### Prometheus vs VictoriaMetrics

| Feature | Prometheus | VictoriaMetrics |
|---------|-----------|----------------|
| Compatibility | Native | Prometheus-compatible |
| Storage | TSDB | Custom compressed storage |
| Performance | Baseline | 10x better compression |
| Memory usage | Higher | Lower (up to 7x less) |
| Query speed | Baseline | Faster (multi-core) |
| Clustering | No | Built-in |
| Downsampling | No | Yes |

**Choose Prometheus when:**
- Standard deployments
- Ecosystem compatibility critical
- Proven stability required

**Choose VictoriaMetrics when:**
- High cardinality workloads
- Cost optimization critical
- Long-term retention needed
- Single-node limits reached

### Prometheus vs Mimir/Cortex

| Feature | Prometheus | Mimir |
|---------|-----------|-------|
| Architecture | Single-node | Distributed |
| Scalability | Vertical | Horizontal |
| Multi-tenancy | No | Yes |
| Global view | Federation | Native |
| Complexity | Low | High |
| Operational overhead | Low | Medium-High |

**Choose Prometheus when:**
- Single cluster monitoring
- Simple operations preferred
- Federation sufficient

**Choose Mimir when:**
- Multi-cluster/multi-tenant
- Massive scale (millions of series per node limit)
- Unlimited retention needed
- Team structure requires isolation

---

## Deployment Models

### 1. Single Prometheus Server

**Architecture:**
```
┌────────────────────┐
│  Prometheus Server │
│                    │
│  - Scraping        │
│  - Storage (15d)   │
│  - Alerting        │
│  - Query API       │
└──────────┬─────────┘
           │ scrapes
           ↓
  [Target Services]
```

**Characteristics:**
- Simplest deployment
- Single point of failure
- Limited by single node resources
- Suitable for small-medium deployments

**Capacity:**
- Up to 1-2 million active time series
- Up to 200-300K samples/second ingestion
- 15-30 days retention (configurable)

**Use Cases:**
- Single Kubernetes cluster
- Small infrastructure (<100 hosts)
- Development/staging environments

### 2. Prometheus with Remote Storage

**Architecture:**
```
┌────────────────────┐
│  Prometheus Server │
│                    │
│  - Scraping        │
│  - Local (2h)      │──remote_write──┐
│  - Alerting        │                │
└────────────────────┘                ↓
                              ┌──────────────────┐
                              │  Remote Storage  │
                              │  (Thanos/Mimir)  │
                              │                  │
                              │  - Long-term     │
                              │  - Unlimited     │
                              └──────────────────┘
```

**Characteristics:**
- Local Prometheus for real-time queries
- Remote storage for long-term retention
- Prometheus remains autonomous
- Best of both worlds

**Use Cases:**
- Need >30 days retention
- Compliance requirements
- Cost-effective long-term storage

### 3. Federated Prometheus

**Architecture:**
```
        ┌──────────────────────┐
        │  Global Prometheus   │
        │  (Aggregated View)   │
        └───────────┬──────────┘
                    │ /federate
        ┌───────────┼───────────┐
        │           │           │
┌───────▼────┐ ┌───▼──────┐ ┌──▼───────┐
│ Prometheus │ │Prometheus│ │Prometheus│
│ Cluster A  │ │Cluster B │ │Cluster C │
└────────────┘ └──────────┘ └──────────┘
```

**Characteristics:**
- Hierarchical scraping
- Global Prometheus scrapes `/federate` endpoint
- Aggregated metrics only (recording rules)
- Reduced cardinality at top level

**Federation Configuration:**
```yaml
# Global Prometheus config
scrape_configs:
  - job_name: 'federate-cluster-a'
    scrape_interval: 30s
    honor_labels: true
    metrics_path: '/federate'
    params:
      'match[]':
        - '{job="kubernetes-nodes"}'
        - '{__name__=~"job:.*"}'  # Recording rules only
    static_configs:
      - targets:
        - 'prometheus-cluster-a:9090'
        - 'prometheus-cluster-b:9090'
        - 'prometheus-cluster-c:9090'
```

**Use Cases:**
- Multi-cluster Kubernetes
- Geographic distribution
- Organizational boundaries

### 4. Highly Available Pair

**Architecture:**
```
┌─────────────────┐     ┌─────────────────┐
│  Prometheus A   │     │  Prometheus B   │
│  (Active)       │     │  (Active)       │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     │ both scrape same targets
                     ↓
            [Target Services]
                     │
                     ↓
           ┌─────────────────┐
           │  Alertmanager   │
           │  (Dedupe)       │
           └─────────────────┘
```

**Characteristics:**
- Two identical Prometheus servers
- Both scrape same targets
- Alertmanager deduplicates alerts
- No shared state

**Configuration:**
```yaml
# prometheus-a.yml and prometheus-b.yml (identical)
global:
  external_labels:
    replica: a  # or 'b' for second instance
    cluster: production

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']
```

**Alertmanager Deduplication:**
```yaml
# alertmanager.yml
route:
  group_by: ['alertname', 'cluster']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 12h
  receiver: 'default'

# Alerts from both Prometheus instances are deduplicated by labels
```

**Use Cases:**
- Production environments
- Eliminate single point of failure
- No downtime during upgrades

### 5. Prometheus Operator (Kubernetes)

**Architecture:**
```
┌─────────────────────────────────────┐
│       Kubernetes Cluster            │
│                                     │
│  ┌────────────────────────────┐    │
│  │  Prometheus Operator       │    │
│  │  (CRD Controller)          │    │
│  └───────────┬────────────────┘    │
│              │ watches CRDs        │
│              ↓                      │
│  ┌──────────────────────────────┐  │
│  │  Prometheus CRDs:            │  │
│  │  - Prometheus                │  │
│  │  - ServiceMonitor            │  │
│  │  - PodMonitor                │  │
│  │  - PrometheusRule            │  │
│  │  - Alertmanager              │  │
│  └──────────────────────────────┘  │
│              │                      │
│              ↓ generates            │
│  ┌──────────────────────────────┐  │
│  │  Prometheus StatefulSets     │  │
│  │  ConfigMaps                  │  │
│  │  Secrets                     │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
```

**ServiceMonitor Example:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  labels:
    team: platform
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics
      interval: 30s
      path: /metrics
```

**Prometheus CRD Example:**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: production
spec:
  replicas: 2
  retention: 7d
  resources:
    requests:
      memory: 4Gi
      cpu: 2
  serviceMonitorSelector:
    matchLabels:
      team: platform
  ruleSelector:
    matchLabels:
      team: platform
  alerting:
    alertmanagers:
      - name: alertmanager
        namespace: monitoring
        port: web
```

**Use Cases:**
- Kubernetes-native deployments
- GitOps workflows
- Dynamic service discovery
- Simplified operations

---

**Next:** [Part 2: PromQL Mastery](02-promql.md)
