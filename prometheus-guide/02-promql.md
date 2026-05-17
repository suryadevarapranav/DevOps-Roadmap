# Part 2: PromQL Mastery

## Table of Contents
1. [Query Language Fundamentals](#query-language-fundamentals)
2. [Selectors and Matchers](#selectors-and-matchers)
3. [Aggregation Operators](#aggregation-operators)
4. [Binary Operators](#binary-operators)
5. [Vector Matching](#vector-matching)
6. [Functions Reference](#functions-reference)
7. [Subqueries](#subqueries)
8. [Performance Optimization](#performance-optimization)
9. [50+ Production Query Patterns](#production-query-patterns)

---

## Query Language Fundamentals

PromQL (Prometheus Query Language) is a functional language designed for querying time-series data.

### Data Types

**1. Instant Vector**
- Set of time series at a single timestamp
- Each series has one sample
- Result of most queries

```promql
# Returns current value of all matching time series
http_requests_total{job="api"}

# Result:
# http_requests_total{instance="10.0.1.5:8080", job="api", method="GET"} 12450
# http_requests_total{instance="10.0.1.6:8080", job="api", method="GET"} 15320
```

**2. Range Vector**
- Set of time series with samples over a time range
- Used for rate/increase calculations
- Requires time duration in brackets

```promql
# Returns last 5 minutes of samples for all matching time series
http_requests_total{job="api"}[5m]

# Result:
# http_requests_total{instance="10.0.1.5:8080", job="api"} @1640995200.000 12450
#                                                            @1640995215.000 12468
#                                                            @1640995230.000 12489
#                                                            ... (all samples in 5m window)
```

**3. Scalar**
- Simple numeric floating point value
- No time series information

```promql
# Scalar value
42

# Convert instant vector to scalar (must have exactly 1 element)
scalar(up{job="api"})
```

**4. String**
- Simple string value (rarely used)
- Currently only in label matching

```promql
# String literal in label matching
{job="api"}
```

### Time Durations

PromQL uses duration literals for time ranges:

```
ms - milliseconds
s  - seconds
m  - minutes
h  - hours
d  - days
w  - weeks
y  - years
```

**Examples:**
```promql
http_requests_total[5m]    # 5 minutes
http_requests_total[1h]    # 1 hour
http_requests_total[30s]   # 30 seconds
http_requests_total[7d]    # 7 days
http_requests_total[2w]    # 2 weeks
http_requests_total[1y]    # 1 year (365 days)
```

**Important:** Range duration must be at least 2x your scrape interval for reliable rate calculations.

### Query Evaluation

**Instant Query:**
- Evaluated at a single point in time
- Returns instant vector
- API: `/api/v1/query?query=up&time=<timestamp>`

**Range Query:**
- Evaluated at multiple points over a time range
- Returns range of instant vectors
- API: `/api/v1/query_range?query=up&start=<start>&end=<end>&step=<step>`

**Staleness:**
- Prometheus marks series as stale if no scrape for 5 minutes
- Stale series excluded from instant queries
- Allows detecting disappeared targets

---

## Selectors and Matchers

### Instant Vector Selectors

**Basic Selector:**
```promql
# Select all time series with this metric name
http_requests_total

# Select with specific label value
http_requests_total{job="api"}

# Multiple labels (AND condition)
http_requests_total{job="api", method="GET"}
```

### Label Matchers

**1. Equality Matcher (=)**
```promql
# Exact match
http_requests_total{method="GET"}
```

**2. Negative Equality Matcher (!=)**
```promql
# All except GET
http_requests_total{method!="GET"}

# Exclude specific job
up{job!="node-exporter"}
```

**3. Regex Matcher (=~)**
```promql
# Match regex pattern
http_requests_total{method=~"GET|POST"}

# Match any 2xx status
http_requests_total{status=~"2.."}

# Match endpoints starting with /api/
http_requests_total{endpoint=~"/api/.*"}

# Case-insensitive matching
http_requests_total{environment=~"(?i)prod|production"}
```

**4. Negative Regex Matcher (!~)**
```promql
# Exclude pattern
http_requests_total{method!~"OPTIONS|HEAD"}

# Exclude test environments
up{environment!~".*test.*"}
```

### Special Matchers

**Match All Values:**
```promql
# All time series regardless of labels
{__name__=~".+"}

# Equivalent (but less efficient)
{__name__!=""}
```

**Match Metric Name with Regex:**
```promql
# All http metrics
{__name__=~"http_.*"}

# All counter metrics (assuming _total suffix)
{__name__=~".*_total"}
```

**Empty Label Matcher:**
```promql
# Series without specific label
http_requests_total{job=""}

# More explicit: series missing label entirely
http_requests_total unless on(status) http_requests_total
```

### Range Vector Selectors

**Basic Range:**
```promql
# Last 5 minutes
http_requests_total[5m]

# Last hour
http_requests_total[1h]
```

**Offset Modifier:**
```promql
# 5 minutes of data from 1 hour ago
http_requests_total[5m] offset 1h

# Compare current rate to 1 day ago
rate(http_requests_total[5m]) - rate(http_requests_total[5m] offset 1d)

# Last week's data at same time
http_requests_total[5m] offset 7d
```

**@ Modifier (Prometheus 2.25+):**
```promql
# Query at specific timestamp
http_requests_total @ 1640995200

# Combine with range and offset
http_requests_total[5m] @ 1640995200

# Start and end timestamps
http_requests_total @ start()
http_requests_total @ end()
```

---

## Aggregation Operators

Aggregation operators combine multiple time series into fewer series.

### sum - Total Across Dimensions

```promql
# Total requests across all instances
sum(http_requests_total)

# Total per method
sum by (method) (http_requests_total)

# Equivalent alternative syntax
sum(http_requests_total) by (method)

# Total excluding certain dimensions
sum without (instance) (http_requests_total)
```

**Use Cases:**
- Total traffic across cluster
- Combined error counts
- Aggregate resource usage

**Example:**
```promql
# Total RPS across all API servers
sum(rate(http_requests_total[5m]))

# Total RPS per endpoint
sum by (endpoint) (rate(http_requests_total[5m]))
```

### avg - Average Across Dimensions

```promql
# Average CPU usage across all nodes
avg(node_cpu_usage_percent)

# Average per datacenter
avg by (datacenter) (node_cpu_usage_percent)
```

**Use Cases:**
- Average latency across replicas
- Mean resource utilization
- Typical response size

**Example:**
```promql
# Average request duration
avg(rate(http_request_duration_seconds_sum[5m]))
/
avg(rate(http_request_duration_seconds_count[5m]))
```

### min / max - Extremes

```promql
# Minimum available memory
min(node_memory_available_bytes)

# Maximum CPU per zone
max by (zone) (node_cpu_usage_percent)

# Highest error rate instance
max by (instance) (rate(http_errors_total[5m]))
```

**Use Cases:**
- Identify resource constraints
- Find outliers
- Capacity planning

### count - Number of Series

```promql
# Number of running instances
count(up{job="api"})

# Number of endpoints per method
count by (method) (http_requests_total)

# Count series with high error rate
count(rate(http_errors_total[5m]) > 1)
```

**Use Cases:**
- Track service replica count
- Count alerts in specific state
- Cardinality analysis

**Example:**
```promql
# How many instances are down?
count(up == 0)

# Per-job instance count
count by (job) (up)
```

### topk / bottomk - Top/Bottom N

```promql
# Top 5 endpoints by request rate
topk(5, sum by (endpoint) (rate(http_requests_total[5m])))

# Bottom 3 nodes by available memory
bottomk(3, node_memory_available_bytes)

# Top 10 error-producing services
topk(10, sum by (service) (rate(http_errors_total[5m])))
```

**Use Cases:**
- Identify hot endpoints
- Find resource-constrained nodes
- Debug high-cardinality issues

**Important:** topk/bottomk preserve original label sets (unlike other aggregations).

### quantile - Percentile Across Series

```promql
# Median (50th percentile) latency across instances
quantile(0.5, http_request_duration_seconds)

# 95th percentile memory usage
quantile(0.95, node_memory_usage_bytes)

# Per-region 99th percentile
quantile by (region) (0.99, http_request_duration_seconds)
```

**Use Cases:**
- Cross-instance percentiles
- SLO calculations
- Outlier detection

**Important:** This is quantile *across series*, not quantile of distribution (use `histogram_quantile` for that).

### stddev / stdvar - Statistical Variance

```promql
# Standard deviation of CPU usage
stddev(node_cpu_usage_percent)

# Variance per datacenter
stdvar by (datacenter) (node_cpu_usage_percent)
```

**Use Cases:**
- Detect imbalanced load distribution
- Identify unstable metrics
- Capacity planning

### count_values - Histogram of Values

```promql
# Count how many instances have each value
count_values("version", service_version_info)

# Result:
# {version="v1.0.0"} 5
# {version="v1.1.0"} 12
# {version="v2.0.0"} 3
```

**Use Cases:**
- Version distribution
- Enum value counts
- Categorical data analysis

### group - Remove Metric Value, Keep Labels

```promql
# Create single time series per label combination with value 1
group by (job, instance) (up)
```

**Use Cases:**
- Deduplicate time series
- Count unique label combinations
- Join queries on labels only

---

## Binary Operators

### Arithmetic Operators

**Operators:** `+`, `-`, `*`, `/`, `%`, `^`

**Scalar Operations:**
```promql
# Convert bytes to megabytes
node_memory_available_bytes / 1024 / 1024

# Percentage calculation
(node_memory_total_bytes - node_memory_available_bytes) 
/ node_memory_total_bytes * 100

# Multiply by constant
http_request_duration_seconds * 1000  # Convert to milliseconds
```

**Vector Operations:**
```promql
# Difference between total and available
node_memory_total_bytes - node_memory_available_bytes

# Rate of change difference
rate(http_requests_total[5m]) - rate(http_requests_total[5m] offset 1d)

# Ratio calculation
rate(http_errors_total[5m]) / rate(http_requests_total[5m])
```

### Comparison Operators

**Operators:** `==`, `!=`, `>`, `<`, `>=`, `<=`

**Filter Mode (default):**
```promql
# Keep only series with value > 0.8
node_cpu_usage_ratio > 0.8

# Keep series where requests != 0
http_requests_total != 0

# Memory usage above 10GB
node_memory_usage_bytes > 10 * 1024 * 1024 * 1024
```

**Bool Mode (returns 0 or 1):**
```promql
# Returns 1 if > 0.8, else 0
node_cpu_usage_ratio > bool 0.8

# Use in arithmetic
(node_cpu_usage_ratio > bool 0.8) * 100  # 100 if high, 0 otherwise
```

**Use Cases:**
```promql
# Count instances with high CPU
count(node_cpu_usage_ratio > 0.8)

# Alert when error rate exceeds threshold
rate(http_errors_total[5m]) / rate(http_requests_total[5m]) > 0.01
```

### Logical Operators

**Operators:** `and`, `or`, `unless`

**AND - Intersection:**
```promql
# Instances that are up AND have high CPU
up == 1 and node_cpu_usage_ratio > 0.8

# Result: only series present in BOTH sides with matching labels
```

**OR - Union:**
```promql
# Combine two metric sets
http_errors_total{status="500"} or http_errors_total{status="503"}

# Fallback to 0 if metric doesn't exist
rate(http_requests_total[5m]) or vector(0)
```

**UNLESS - Exclusion:**
```promql
# All instances except ones with high CPU
up unless node_cpu_usage_ratio > 0.8

# Exclude specific labels
http_requests_total unless http_requests_total{method="OPTIONS"}
```

---

## Vector Matching

Vector matching controls how binary operators combine time series with different label sets.

### One-to-One Matching

**Default Behavior:**
- Labels must match exactly on both sides
- Only series with identical labels combine

```promql
# Requires exact label match (method, endpoint, etc.)
rate(http_requests_total[5m]) / rate(http_requests_total[5m] offset 1d)

# Result: only series with matching labels on both sides
```

### Many-to-One Matching: `on()` and `ignoring()`

**on() - Match on Specific Labels:**
```promql
# Match only on 'instance' label, ignore others
rate(http_requests_total[5m])
and on(instance) node_cpu_usage_ratio > 0.8

# Error rate only for instances with high memory
rate(http_errors_total[5m])
and on(instance) (node_memory_usage_ratio > 0.9)
```

**ignoring() - Ignore Specific Labels:**
```promql
# Ignore 'status' label when matching
sum by (method, endpoint) (rate(http_requests_total[5m]))
/
sum by (method, endpoint) (rate(http_request_duration_seconds_count[5m]))

# Explicit ignore
rate(http_requests_total[5m])
/ ignoring(status) rate(http_request_duration_seconds_count[5m])
```

### Many-to-One and One-to-Many: `group_left()` and `group_right()`

Used when one side has higher cardinality than the other.

**group_left() - Left Side Has More Labels:**
```promql
# Join instance metadata to metrics
rate(http_requests_total[5m])
* on(instance) group_left(version, datacenter)
instance_metadata

# Explanation:
# - http_requests_total has: instance, method, endpoint
# - instance_metadata has: instance, version, datacenter
# - Result has: instance, method, endpoint, version, datacenter
```

**group_right() - Right Side Has More Labels:**
```promql
# Join in opposite direction
instance_metadata
* on(instance) group_right(method, endpoint)
rate(http_requests_total[5m])

# Same result as group_left example
```

**Practical Example: Join Node Info to Metrics:**
```promql
# Get CPU usage with node metadata (hostname, role, etc.)
node_cpu_usage_ratio
* on(instance) group_left(hostname, role, team)
node_info

# Before:
# node_cpu_usage_ratio{instance="10.0.1.5:9100"} 0.75

# After:
# node_cpu_usage_ratio{instance="10.0.1.5:9100", hostname="web-01", role="frontend", team="platform"} 0.75
```

**Multiple Label Join:**
```promql
# Join on multiple labels
sum by (namespace, pod) (rate(container_cpu_usage_seconds_total[5m]))
* on(namespace, pod) group_left(workload_type, team)
kube_pod_labels{label_app_kubernetes_io_component!=""}
```

---

## Functions Reference

### Rate Functions

#### rate() - Per-Second Average Rate

```promql
# Average requests per second over 5 minutes
rate(http_requests_total[5m])

# Handles counter resets automatically
# Suitable for alerting (smooths spikes)
```

**Calculation:**
```
rate = (last_value - first_value) / (last_timestamp - first_timestamp)
```

**Use When:**
- Alerting (smoothed rate)
- Long-term trends
- SLO calculations

**Time Range Rule:** Use 4x scrape interval minimum (e.g., 15s scrape = 1m range minimum).

#### irate() - Instantaneous Rate

```promql
# Instantaneous rate (last 2 samples only)
irate(http_requests_total[5m])

# More responsive to spikes
# Better for graphing real-time data
```

**Calculation:**
```
irate = (last_value - second_to_last_value) / (last_timestamp - second_to_last_timestamp)
```

**Use When:**
- Real-time dashboards
- Detecting sudden spikes
- Short-term analysis

**Caveat:** More susceptible to noise and missing scrapes.

#### increase() - Total Increase Over Range

```promql
# Total requests in last 5 minutes
increase(http_requests_total[5m])

# Equivalent to rate() * range_seconds
# increase(foo[5m]) == rate(foo[5m]) * 300
```

**Use When:**
- Count total events in time window
- SLO budget calculations
- Reporting (not alerting)

**Comparison:**
```promql
# Requests per second
rate(http_requests_total[5m])

# Total requests in 5 minutes
increase(http_requests_total[5m])

# Total requests in 1 hour
increase(http_requests_total[1h])
```

### Aggregation Over Time

#### avg_over_time()

```promql
# Average CPU over 1 hour
avg_over_time(node_cpu_usage_ratio[1h])

# Smooths out spikes
```

#### max_over_time() / min_over_time()

```promql
# Peak memory usage in last day
max_over_time(node_memory_usage_bytes[1d])

# Lowest disk space in last week
min_over_time(node_filesystem_avail_bytes[7d])
```

#### sum_over_time() / count_over_time()

```promql
# Total samples in range
count_over_time(up[1h])

# Sum of all values
sum_over_time(http_request_duration_seconds[5m])
```

#### quantile_over_time()

```promql
# 95th percentile over 1 hour
quantile_over_time(0.95, http_request_duration_seconds[1h])

# Median over 6 hours
quantile_over_time(0.5, node_load1[6h])
```

**Use Cases:**
- Percentile latency over time window
- Detect sustained high values
- Capacity planning

### Delta and Derivative

#### delta() - Difference Between First and Last

```promql
# Change in CPU seconds over 1 hour
delta(node_cpu_seconds_total[1h])

# For gauges only (not counters - use increase() instead)
delta(node_memory_usage_bytes[5m])
```

**Use When:**
- Gauges (not counters)
- Measuring change in level
- Temperature deltas, etc.

#### idelta() - Difference Between Last Two Samples

```promql
# Instantaneous change
idelta(node_memory_usage_bytes[5m])
```

#### deriv() - Per-Second Derivative

```promql
# Rate of change per second
deriv(node_memory_usage_bytes[5m])

# Linear regression over time range
# Returns slope (rate of change)
```

**Use Cases:**
- Trend detection
- Predict when resource will exhaust
- Detect gradual increases

### Prediction Functions

#### predict_linear() - Linear Extrapolation

```promql
# Predict disk usage in 4 hours based on last 1 hour trend
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600)

# Predict when disk will fill (when value < 0)
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600) < 0
```

**Use Cases:**
- Capacity planning alerts
- Predict resource exhaustion
- Proactive scaling decisions

**Example Alert:**
```promql
# Alert if disk will fill within 4 hours
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600) < 0
```

### Histogram Functions

#### histogram_quantile() - Calculate Quantiles

```promql
# 95th percentile request duration
histogram_quantile(
  0.95,
  rate(http_request_duration_seconds_bucket[5m])
)

# Must use rate/irate/increase on histogram buckets
# Buckets must have 'le' (less than or equal) label
```

**Per-Endpoint 99th Percentile:**
```promql
histogram_quantile(
  0.99,
  sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m]))
)
```

**Multiple Quantiles:**
```promql
# P50, P90, P99 dashboard
histogram_quantile(0.5, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.9, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

**Caveat:** Accuracy depends on bucket boundaries. Values between buckets are interpolated.

### Counter Utility Functions

#### resets() - Count Counter Resets

```promql
# Number of times counter reset in last hour
resets(http_requests_total[1h])

# Useful for detecting process restarts
```

#### changes() - Count Value Changes

```promql
# Number of times value changed in last hour
changes(process_version_info[1h])

# Detect flapping
changes(up[10m]) > 5
```

### Label Manipulation

#### label_replace() - Add/Modify Labels

```promql
# Extract part of label into new label
label_replace(
  http_requests_total,
  "environment",           # New label name
  "$1",                    # Replacement (regex group)
  "instance",              # Source label
  "([^:]+):.*"            # Regex pattern
)

# Before: {instance="prod-api-01.example.com:8080"}
# After:  {instance="prod-api-01.example.com:8080", environment="prod-api-01.example.com"}
```

**Extract Datacenter from Instance:**
```promql
label_replace(
  up,
  "datacenter",
  "$1",
  "instance",
  "([^-]+)-.*"
)

# instance="dc1-web-01:9100" -> datacenter="dc1"
```

**Extract Port:**
```promql
label_replace(
  up,
  "port",
  "$1",
  "instance",
  ".*:(.*)"
)

# instance="10.0.1.5:8080" -> port="8080"
```

#### label_join() - Concatenate Labels

```promql
# Join multiple labels with separator
label_join(
  http_requests_total,
  "full_endpoint",        # New label
  "-",                    # Separator
  "method",               # Source labels...
  "endpoint"
)

# method="GET", endpoint="/api/users"
# -> full_endpoint="GET-/api/users"
```

### Sorting Functions

#### sort() / sort_desc()

```promql
# Ascending order
sort(sum by (endpoint) (rate(http_requests_total[5m])))

# Descending order
sort_desc(sum by (endpoint) (rate(http_requests_total[5m])))
```

**Use Cases:**
- Dashboard ordering
- Top-N lists
- Debugging

### Absence Detection

#### absent() - Detect Missing Metrics

```promql
# Returns 1 if metric doesn't exist, empty otherwise
absent(up{job="critical-service"})

# Alert when critical service has no metrics
absent(up{job="api"}) == 1
```

**Use Cases:**
- Alert on missing metrics
- Detect service disappearance
- Monitor exporter health

**Multiple Labels:**
```promql
# Alert if specific instance missing
absent(up{job="api", instance="critical-instance:8080"})
```

#### absent_over_time() - Missing in Time Range

```promql
# Returns 1 if no samples in time range
absent_over_time(up{job="api"}[5m])

# Detect scrape failures
absent_over_time(http_requests_total[10m])
```

### Time Functions

#### time() - Current Unix Timestamp

```promql
# Current timestamp in seconds
time()

# Calculate age of metric
time() - timestamp(metric)

# Hour of day (0-23)
hour(time())

# Day of week (0-6, 0=Sunday)
day_of_week(time())
```

**Use Cases:**
- Time-based filtering
- Business hours logic
- Age calculations

**Example: Business Hours Only:**
```promql
# Alert only during business hours (9 AM - 5 PM)
error_rate > 0.01
and
hour() >= 9
and
hour() < 17
and
day_of_week() > 0
and
day_of_week() < 6
```

#### timestamp() - Sample Timestamp

```promql
# Get timestamp of last scrape
timestamp(up)

# How long since last metric update
time() - timestamp(up)
```

### Vector Construction

#### vector() - Create Scalar from Number

```promql
# Create vector with value
vector(1)

# Useful for default values
rate(http_requests_total[5m]) or vector(0)
```

#### scalar() - Extract Scalar from Vector

```promql
# Convert single-element vector to scalar
scalar(up{job="api"})

# Use in calculations
vector(1) * scalar(up{job="api"})
```

**Caveat:** Returns NaN if input has 0 or >1 elements.

### Utility Functions

#### clamp() / clamp_max() / clamp_min()

```promql
# Limit to range [0, 1]
clamp(cpu_usage_ratio, 0, 1)

# Cap maximum
clamp_max(error_rate, 0.5)

# Floor minimum
clamp_min(request_rate, 0)
```

#### round()

```promql
# Round to nearest integer
round(node_memory_usage_bytes / 1024 / 1024)

# Round to 2 decimal places
round(error_rate * 100, 0.01)
```

#### abs()

```promql
# Absolute value
abs(delta(temperature[5m]))

# Magnitude of change regardless of direction
```

#### ln() / log2() / log10() / exp()

```promql
# Natural logarithm
ln(request_count)

# Exponential
exp(log_value)

# Log base 2
log2(value)
```

#### sqrt()

```promql
# Square root
sqrt(variance)

# Standard deviation from variance
sqrt(stdvar(metric))
```

---

## Subqueries

Subqueries allow executing range queries within queries.

**Syntax:**
```promql
<instant_query>[<range>:<resolution>]
```

**Example:**
```promql
# Maximum rate over the last hour, evaluated every minute
max_over_time(
  rate(http_requests_total[5m])[1h:1m]
)
```

**Parameters:**
- `[1h:1m]` - evaluate over 1 hour with 1-minute resolution
- Inner query `rate(http_requests_total[5m])` executed at each step

**Use Cases:**

**1. Detect Spikes in Rate:**
```promql
# Max rate in last hour vs current rate
max_over_time(rate(http_requests_total[5m])[1h:1m])
/
rate(http_requests_total[5m])
```

**2. Rolling Maximum:**
```promql
# Highest value in sliding window
max_over_time(node_cpu_usage_ratio[5m:30s])
```

**3. Complex Percentiles:**
```promql
# 95th percentile of 5-minute averages over last day
quantile_over_time(
  0.95,
  avg_over_time(http_request_duration_seconds[5m])[1d:5m]
)
```

**4. Detect Anomalies:**
```promql
# Current value vs max in last week
node_memory_usage_bytes
>
max_over_time(node_memory_usage_bytes[5m:1m] offset 7d) * 1.5
```

**Performance Note:** Subqueries are expensive. Use sparingly and with appropriate resolution.

---

## Performance Optimization

### Query Performance Best Practices

**1. Limit Time Range**
```promql
# BAD - queries months of data
rate(http_requests_total[30d])

# GOOD - appropriate range for rate
rate(http_requests_total[5m])
```

**2. Use Recording Rules for Expensive Queries**
```yaml
# Pre-compute expensive aggregations
groups:
  - name: api_metrics
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

**3. Avoid High-Cardinality Aggregations**
```promql
# BAD - aggregates millions of series
sum(rate(http_requests_total[5m]))

# GOOD - pre-aggregated with recording rule
sum(job:http_requests:rate5m)
```

**4. Use Appropriate Functions**
```promql
# BAD - rate() on gauge
rate(node_memory_usage_bytes[5m])

# GOOD - deriv() for gauge rate of change
deriv(node_memory_usage_bytes[5m])

# BAD - increase() for alerting (can miss spikes)
increase(errors_total[5m]) > 100

# GOOD - rate() for alerting (smoothed)
rate(errors_total[5m]) > 0.1
```

**5. Leverage Label Filtering Early**
```promql
# BAD - filters after aggregation
sum by (method) (rate(http_requests_total[5m])) {method="GET"}

# GOOD - filters before aggregation
sum by (method) (rate(http_requests_total{method="GET"}[5m]))
```

**6. Limit Regex Complexity**
```promql
# BAD - complex regex
{__name__=~".*request.*|.*query.*|.*process.*"}

# GOOD - specific selection
{__name__=~"http_requests_total|mysql_queries_total"}
```

### Query Debugging

**Check Cardinality:**
```promql
# Count matching series
count({__name__="http_requests_total"})

# Cardinality per label
count by (endpoint) ({__name__="http_requests_total"})
```

**Identify Heavy Queries:**
```promql
# Prometheus query duration
topk(10, prometheus_engine_query_duration_seconds)

# Query samples processed
topk(10, prometheus_engine_query_samples_total)
```

**Check for Missing Data:**
```promql
# Verify scrape success
up{job="api"}

# Check for gaps
absent_over_time(http_requests_total[10m])
```

---

## Production Query Patterns

### 1. Error Rate Calculation

```promql
# Overall error rate
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# Per-endpoint error rate
sum by (endpoint) (rate(http_requests_total{status=~"5.."}[5m]))
/
sum by (endpoint) (rate(http_requests_total[5m]))

# Error percentage
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
* 100
```

### 2. Latency Percentiles

```promql
# P50 latency
histogram_quantile(
  0.5,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# P95 latency per endpoint
histogram_quantile(
  0.95,
  sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m]))
)

# P99 latency with 10ms buckets
histogram_quantile(
  0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
) * 1000
```

### 3. Request Rate (RPS)

```promql
# Total requests per second
sum(rate(http_requests_total[5m]))

# RPS per endpoint
sum by (endpoint) (rate(http_requests_total[5m]))

# RPS per method and status
sum by (method, status) (rate(http_requests_total[5m]))

# Peak RPS in last hour
max_over_time(
  sum(rate(http_requests_total[5m]))[1h:1m]
)
```

### 4. Saturation (Resource Utilization)

**CPU:**
```promql
# Overall CPU usage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Per-core CPU
100 - (rate(node_cpu_seconds_total{mode="idle"}[5m]) * 100)

# CPU saturation (run queue)
node_load1 / count by (instance) (node_cpu_seconds_total{mode="idle"})
```

**Memory:**
```promql
# Memory utilization percentage
(node_memory_total_bytes - node_memory_available_bytes)
/
node_memory_total_bytes * 100

# Available memory in GB
node_memory_available_bytes / 1024 / 1024 / 1024

# Memory pressure (swap usage)
rate(node_vmstat_pgpgin[5m]) + rate(node_vmstat_pgpgout[5m])
```

**Disk:**
```promql
# Disk usage percentage
(node_filesystem_size_bytes - node_filesystem_avail_bytes)
/
node_filesystem_size_bytes * 100

# Disk I/O utilization
rate(node_disk_io_time_seconds_total[5m])

# Disk space remaining in GB
node_filesystem_avail_bytes{mountpoint="/"} / 1024 / 1024 / 1024
```

**Network:**
```promql
# Network throughput (MB/s)
rate(node_network_receive_bytes_total[5m]) / 1024 / 1024

# Network errors
rate(node_network_receive_errs_total[5m]) + rate(node_network_transmit_errs_total[5m])

# Network saturation (drops)
rate(node_network_receive_drop_total[5m]) + rate(node_network_transmit_drop_total[5m])
```

### 5. Availability (Uptime)

```promql
# Service up/down (1 = up, 0 = down)
up{job="api"}

# Availability percentage over 1 hour
avg_over_time(up{job="api"}[1h]) * 100

# Count of down instances
count(up == 0)

# SLO: 99.9% uptime
avg_over_time(up{job="api"}[30d]) >= 0.999
```

### 6. Apdex Score

Application Performance Index - measures user satisfaction based on response time.

```promql
# Apdex = (satisfied + tolerable/2) / total
# Satisfied: < 100ms, Tolerable: 100-500ms, Frustrated: > 500ms

(
  sum(rate(http_request_duration_seconds_bucket{le="0.1"}[5m]))
  +
  sum(rate(http_request_duration_seconds_bucket{le="0.5"}[5m])) / 2
)
/
sum(rate(http_request_duration_seconds_count[5m]))
```

### 7. Traffic Distribution

```promql
# Percentage of traffic per endpoint
sum by (endpoint) (rate(http_requests_total[5m]))
/
sum(rate(http_requests_total[5m]))
* 100

# Top 10 endpoints by traffic
topk(10, sum by (endpoint) (rate(http_requests_total[5m])))

# Geographic distribution
sum by (region) (rate(http_requests_total[5m]))
```

### 8. Cache Hit Ratio

```promql
# Cache hit rate
sum(rate(cache_hits_total[5m]))
/
sum(rate(cache_requests_total[5m]))

# Cache miss rate
sum(rate(cache_misses_total[5m]))
/
sum(rate(cache_requests_total[5m]))

# Cache effectiveness percentage
sum(rate(cache_hits_total[5m]))
/
sum(rate(cache_requests_total[5m]))
* 100
```

### 9. Queue Depth and Processing

```promql
# Current queue size
queue_depth

# Average queue depth over time
avg_over_time(queue_depth[5m])

# Queue processing rate
rate(queue_messages_processed_total[5m])

# Queue backup (growing queue)
deriv(queue_depth[5m]) > 0

# Time to drain queue (current depth / processing rate)
queue_depth / rate(queue_messages_processed_total[5m])
```

### 10. Database Query Performance

```promql
# Average query duration
rate(mysql_global_status_queries_duration_seconds_sum[5m])
/
rate(mysql_global_status_queries_duration_seconds_count[5m])

# Slow query rate
rate(mysql_global_status_slow_queries[5m])

# Query rate by type
sum by (type) (rate(mysql_queries_total[5m]))

# Connection pool utilization
mysql_global_status_threads_connected / mysql_global_variables_max_connections
```

### 11. Kubernetes Container Metrics

```promql
# Container CPU usage
sum by (pod) (rate(container_cpu_usage_seconds_total[5m])) * 100

# Container memory usage
sum by (pod) (container_memory_working_set_bytes) / 1024 / 1024

# Container restart rate
rate(kube_pod_container_status_restarts_total[15m])

# Pods not ready
count(kube_pod_status_phase{phase!="Running"})

# Container throttling
rate(container_cpu_cfs_throttled_seconds_total[5m])
```

### 12. Application-Level RED Metrics

**Rate, Errors, Duration - the golden signals for request-driven services.**

```promql
# Rate: Requests per second
sum(rate(http_requests_total[5m]))

# Errors: Error percentage
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
* 100

# Duration: P95 latency
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

### 13. SLO Burn Rate

Multi-window multi-burn-rate alerting for SLO violations.

```promql
# Error budget: 99.9% availability = 0.1% error budget
# Fast burn (1 hour window, 14.4x burn rate)
(
  sum(rate(http_requests_total{status=~"5.."}[1h]))
  /
  sum(rate(http_requests_total[1h]))
) > (14.4 * 0.001)

# Slow burn (6 hour window, 6x burn rate)
(
  sum(rate(http_requests_total{status=~"5.."}[6h]))
  /
  sum(rate(http_requests_total[6h]))
) > (6 * 0.001)
```

### 14. Comparison Queries

**Week-over-Week:**
```promql
# Current vs last week
rate(http_requests_total[5m])
/
rate(http_requests_total[5m] offset 7d)
```

**Day-over-Day:**
```promql
# Traffic change percentage
(
  sum(rate(http_requests_total[5m]))
  -
  sum(rate(http_requests_total[5m] offset 1d))
)
/
sum(rate(http_requests_total[5m] offset 1d))
* 100
```

### 15. Alerting Queries

**Sustained High Error Rate:**
```promql
# Error rate > 1% for 5 minutes
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
> 0.01
```

**Latency SLO Violation:**
```promql
# P95 latency > 500ms
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
) > 0.5
```

**Instance Down:**
```promql
# Service unavailable
up{job="critical-service"} == 0
```

**Resource Exhaustion:**
```promql
# Disk will fill in 4 hours
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4 * 3600) < 0

# Memory usage > 90%
(node_memory_total_bytes - node_memory_available_bytes)
/
node_memory_total_bytes > 0.9
```

**Anomaly Detection:**
```promql
# Request rate spike (3x stddev above mean)
sum(rate(http_requests_total[5m]))
>
avg_over_time(sum(rate(http_requests_total[5m]))[1h:1m])
+ 3 * stddev_over_time(sum(rate(http_requests_total[5m]))[1h:1m])
```

---

**Next:** [Part 3: Alerting and Recording Rules](03-alerting-and-recording-rules.md)
