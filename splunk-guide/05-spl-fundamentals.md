# Part 5: SPL Fundamentals

---

## 5.1 What Is SPL?

**Search Processing Language (SPL)** is Splunk's query language. It is a **pipeline-based** language where data flows from left to right through a series of commands separated by the pipe (`|`) operator.

```
search terms | command1 | command2 | command3
```

SPL is inspired by Unix pipes: each command receives the output of the previous command, transforms it, and passes it to the next.

### SPL Pipeline Model

```
Events Pipeline         Transforming Pipeline      Output Pipeline
(raw event retrieval)   (aggregation/stats)        (formatting/display)
     │                        │                          │
     ▼                        ▼                          ▼
  search, where,          stats, chart,             table, outputlookup,
  eval, rex,              timechart, top,           outputcsv, sendemail
  fields, dedup           rare, eventstats
```

---

## 5.2 Anatomy of a Search

```spl
index=web sourcetype=apache:access status=500 earliest=-24h latest=now
| rex field=uri "\/api\/(?P<api_endpoint>[^\/]+)"
| stats count by api_endpoint
| sort -count
| head 10
```

**Breakdown:**

| Part | Explanation |
|------|-------------|
| `index=web` | Search only the "web" index |
| `sourcetype=apache:access` | Filter to Apache access logs |
| `status=500` | Filter to HTTP 500 errors |
| `earliest=-24h latest=now` | Time range: last 24 hours |
| `\| rex ...` | Extract `api_endpoint` from the `uri` field |
| `\| stats count by api_endpoint` | Count events per API endpoint |
| `\| sort -count` | Sort descending by count |
| `\| head 10` | Take top 10 results |

---

## 5.3 The search Command

The `search` command is **implicit** at the beginning of every query. These two are equivalent:

```spl
search index=web status=500
index=web status=500
```

### Keywords and Boolean Operators

```spl
# Keyword search (AND is implicit between terms)
error timeout
# Equivalent to:
error AND timeout

# Explicit AND
error AND timeout AND host=web01

# OR
error OR warning OR critical

# NOT
error NOT debug
# or
error NOT sourcetype=debug_logs

# Combining with parentheses
(error OR warning) AND (host=web01 OR host=web02) NOT sourcetype=debug

# Quoted string (exact phrase)
"connection refused"
"login failed for user"

# Wildcards
status=50*          # Matches 500, 501, 502, etc.
host=web*           # Matches web01, web02, webserver, etc.
source=*/apache/*   # Matches any path containing /apache/
fail*               # Matches failure, failed, failing, etc.
```

### Field=Value Pairs

```spl
# Exact match
status=200
user="john.doe"

# Not equal
status!=200
action!="login"

# Greater than / less than
response_time>1000
bytes<100
status>=400
status<=599

# Wildcards in field values
host=web*
source=*access*
user=admin*
```

### Important: Search vs Where

| Feature | `search` | `where` |
|---------|----------|---------|
| Position | First command (or after pipe) | After pipe only |
| Boolean | AND, OR, NOT (keywords) | AND, OR, NOT (operators), &&, \|\|, ! |
| Wildcards | Supported (`*`) | Not supported (use `like()`) |
| Functions | Not supported | eval functions supported |
| Field existence | `field=*` | `isnotnull(field)` |
| Case sensitivity | Case-insensitive for values | Case-sensitive for string comparison |
| Performance | Leverages index (bloom/tsidx) | Post-retrieval filter only |

```spl
# Using search (leverages index for initial filtering)
index=web status=500 host=web*

# Using where (post-retrieval, supports functions)
index=web
| where status >= 500 AND status < 600 AND like(host, "web%")

# where with eval functions
index=web
| where cidrmatch("10.0.0.0/8", clientip) AND response_time > avg_response_time * 2
```

---

## 5.4 Time Range Specification

### In the Search Bar

```spl
# Relative time modifiers
earliest=-24h latest=now
earliest=-7d latest=-1d
earliest=-1h@h latest=now        # @h snaps to the hour boundary
earliest=-1d@d latest=@d         # Last full day (midnight to midnight)
earliest=-1mon@mon latest=@mon   # Last full month

# Absolute time
earliest="2024-05-01T00:00:00" latest="2024-05-10T23:59:59"
earliest=05/01/2024:00:00:00 latest=05/10/2024:23:59:59

# Epoch time
earliest=1714521600 latest=1715300400
```

### Relative Time Modifier Reference

| Modifier | Meaning | Example |
|----------|---------|---------|
| `s` | Seconds | `-30s` |
| `m` | Minutes | `-15m` |
| `h` | Hours | `-24h` |
| `d` | Days | `-7d` |
| `w` | Weeks | `-2w` |
| `mon` | Months | `-3mon` |
| `y` | Years | `-1y` |
| `@` | Snap-to (round down) | `-1d@d` (snap to start of day) |
| `w0`–`w6` | Day of week (0=Sunday) | `@w1` (snap to Monday) |

### Snap-To Examples

```spl
# Snap to beginning of current hour
earliest=-1h@h latest=@h

# Snap to beginning of current day
earliest=-1d@d latest=@d

# Snap to beginning of current week (Monday)
earliest=@w1

# Last complete month
earliest=-1mon@mon latest=@mon
```

---

## 5.5 Field Commands

### fields — Include or Exclude Fields

```spl
# Include only specific fields (improves performance)
index=web sourcetype=apache:access
| fields clientip, status, uri, response_time

# Exclude fields
index=web sourcetype=apache:access
| fields - _raw, _time, linecount, splunk_server
```

**Performance tip**: Using `| fields` early in a search to limit extracted fields reduces the amount of work Splunk does during search-time field extraction.

### rename — Rename Fields

```spl
index=web sourcetype=apache:access
| rename clientip AS "Client IP", response_time AS "Response Time (ms)", uri AS "Request URI"

# Wildcards in rename
| rename dc_* AS datacenter_*
| rename *_ip AS *_address
```

### table — Display Specific Columns

```spl
index=web sourcetype=apache:access status>=400
| table _time, clientip, method, uri, status, response_time
```

### dedup — Remove Duplicate Events

```spl
# Keep first event per unique clientip
index=web sourcetype=apache:access status=500
| dedup clientip

# Dedup on multiple fields
index=web sourcetype=apache:access
| dedup clientip, uri

# Keep the most recent N events per group
index=web sourcetype=apache:access
| dedup 3 clientip sortby -_time

# Consecutive dedup only
index=web sourcetype=apache:access
| dedup clientip consecutive=true
```

---

## 5.6 Field Extraction

### Automatic Extraction

Splunk automatically extracts fields from key=value pairs. If your data looks like:

```
2024-05-10 10:30:15 level=ERROR user=jdoe action=login status=failed duration=42ms
```

Splunk auto-extracts: `level=ERROR`, `user=jdoe`, `action=login`, `status=failed`, `duration=42ms`.

### rex Command — Inline Regex Extraction

The `rex` command uses named capture groups `(?P<fieldname>pattern)` to extract fields.

**Basic extraction:**

```spl
# Extract IP and port from "Connected to 10.0.1.5:8080"
index=application
| rex "Connected to (?P<server_ip>\d+\.\d+\.\d+\.\d+):(?P<server_port>\d+)"
| table _time, server_ip, server_port
```

**Multiple captures from a single rex:**

```spl
# Parse Apache combined log format
index=web sourcetype=apache:access
| rex "^(?P<clientip>\S+)\s+\S+\s+(?P<user>\S+)\s+\[(?P<timestamp>[^\]]+)\]\s+\"(?P<method>\w+)\s+(?P<uri>\S+)\s+\S+\"\s+(?P<status>\d+)\s+(?P<bytes>\d+)\s+\"(?P<referrer>[^\"]*)\"\s+\"(?P<useragent>[^\"]*)\""
| table clientip, method, uri, status, bytes, useragent
```

**Extract from a specific field:**

```spl
# Extract domain from URL field
index=proxy
| rex field=url "https?://(?P<domain>[^/:]+)"
| stats count by domain | sort -count
```

**Multiple rex commands in sequence:**

```spl
index=application sourcetype=app:logs
| rex "user=(?P<username>\w+)"
| rex "action=(?P<action>\w+)"
| rex "duration=(?P<duration_ms>\d+)ms"
| eval duration_ms = tonumber(duration_ms)
| stats avg(duration_ms) as avg_duration by username, action
```

**rex in sed mode (modify _raw or field values):**

```spl
# Replace SSN patterns with masked version
index=pci_data
| rex mode=sed "s/\d{3}-\d{2}-\d{4}/XXX-XX-XXXX/g"

# Remove a pattern
| rex mode=sed field=message "s/password=[^\s&]*/password=XXXXX/g"
```

### Common rex Patterns

```spl
# IPv4 address
| rex "(?P<ip_address>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})"

# Email address
| rex "(?P<email>[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})"

# MAC address
| rex "(?P<mac_address>[0-9A-Fa-f]{2}(?:[:-][0-9A-Fa-f]{2}){5})"

# Windows SID
| rex "(?P<sid>S-\d-\d+-(?:\d+-){1,14}\d+)"

# JSON field extraction
| rex "\"username\"\s*:\s*\"(?P<username>[^\"]+)\""

# Key=value with quotes
| rex "user=\"(?P<username>[^\"]+)\""

# URL path component
| rex field=uri "/api/v\d+/(?P<resource>[^/\?]+)"
```

---

## 5.7 Sorting and Limiting

### sort

```spl
# Sort ascending (default)
... | sort response_time

# Sort descending
... | sort -response_time

# Sort by multiple fields
... | sort -count, +name

# Sort with limit
... | sort 100 -count

# Sort with numeric vs lexicographic
... | sort num(port)           # Numeric sort
... | sort str(hostname)       # String sort
... | sort ip(src_ip)          # IP address sort
```

### head and tail

```spl
# First 10 events
... | head 10

# Last 10 events
... | tail 10

# First N events matching a condition
... | head (status=500) 5
```

---

## 5.8 Basic Statistics

### stats Command Fundamentals

```spl
# Count all events
index=web | stats count

# Count by field value
index=web | stats count by status

# Count by multiple fields
index=web | stats count by status, method

# Multiple aggregations
index=web
| stats count, avg(response_time) as avg_resp, max(response_time) as max_resp, min(response_time) as min_resp by uri

# Distinct count
index=web | stats dc(clientip) as unique_visitors

# Collect values
index=web | stats values(status) as status_codes by clientip

# List values (preserves duplicates)
index=web | stats list(status) as all_status_codes by clientip
```

### Common Statistical Functions

| Function | Description | Example |
|----------|-------------|---------|
| `count` | Number of events | `stats count by host` |
| `count(field)` | Count where field has a value | `stats count(error_code) by host` |
| `dc(field)` | Distinct count of field values | `stats dc(user) as unique_users` |
| `sum(field)` | Sum of numeric field | `stats sum(bytes) as total_bytes` |
| `avg(field)` | Average | `stats avg(response_time)` |
| `min(field)` | Minimum value | `stats min(response_time)` |
| `max(field)` | Maximum value | `stats max(response_time)` |
| `range(field)` | max - min | `stats range(response_time)` |
| `stdev(field)` | Standard deviation | `stats stdev(response_time)` |
| `var(field)` | Variance | `stats var(response_time)` |
| `median(field)` | Median (50th percentile) | `stats median(response_time)` |
| `mode(field)` | Most common value | `stats mode(status)` |
| `perc<N>(field)` | Nth percentile | `stats perc95(response_time) as p95` |
| `earliest(field)` | Earliest value by _time | `stats earliest(status)` |
| `latest(field)` | Latest value by _time | `stats latest(status)` |
| `first(field)` | First value encountered | `stats first(status)` |
| `last(field)` | Last value encountered | `stats last(status)` |
| `values(field)` | Distinct values (multivalue) | `stats values(user) by host` |
| `list(field)` | All values (with duplicates) | `stats list(action) by user` |

---

## 5.9 Comprehensive SPL Examples — Fundamentals

### Basic Keyword Searches

```spl
# 1. Simple keyword search
error

# 2. Multiple keywords (implicit AND)
error connection timeout

# 3. Exact phrase
"connection refused"

# 4. OR between keywords
error OR warning OR critical

# 5. NOT keyword
error NOT debug
```

### Index and Sourcetype Filtering

```spl
# 6. Search a specific index
index=web

# 7. Search multiple indexes
index=web OR index=application

# 8. Search a specific sourcetype
index=web sourcetype=apache:access

# 9. Search multiple sourcetypes
index=network (sourcetype=cisco:asa OR sourcetype=pan:traffic)

# 10. Search with source
index=os source="/var/log/secure"
```

### Field Filtering

```spl
# 11. Single field filter
index=web status=200

# 12. Multiple field filters
index=web status=200 method=GET host=web01

# 13. Not equal
index=web status!=200

# 14. Numeric comparison
index=web response_time>5000

# 15. Wildcard field value
index=web host=web* status=5*

# 16. Field exists
index=web error_code=*

# 17. Field does not exist
index=web NOT error_code=*
```

### Time-Bounded Searches

```spl
# 18. Last 1 hour
index=web earliest=-1h latest=now

# 19. Last 24 hours
index=web earliest=-24h

# 20. Specific date range
index=web earliest="2024-05-01T00:00:00" latest="2024-05-02T00:00:00"

# 21. Last full day (snapped)
index=web earliest=-1d@d latest=@d

# 22. Business hours yesterday
index=web earliest=-1d@d+8h latest=-1d@d+17h
```

### Basic Stats Calculations

```spl
# 23. Count events per host
index=web | stats count by host

# 24. Count events per status code
index=web | stats count by status | sort -count

# 25. Average response time per URI
index=web | stats avg(response_time) as avg_ms by uri | sort -avg_ms

# 26. Unique users per hour
index=auth | timechart span=1h dc(user) as unique_users

# 27. Total bytes transferred per host
index=web | stats sum(bytes) as total_bytes by host | eval total_mb = round(total_bytes/1024/1024, 2) | sort -total_mb

# 28. Min, max, avg in one query
index=web
| stats count, min(response_time) as min_ms, avg(response_time) as avg_ms, max(response_time) as max_ms, perc95(response_time) as p95_ms by host
```

### Using rex for Extraction

```spl
# 29. Extract error code from message
index=application "error code"
| rex "error code[=: ]+(?P<error_code>\d+)"
| stats count by error_code | sort -count

# 30. Extract username from log line
index=auth "login"
| rex "user[= ]+(?P<username>\w+)"
| stats count by username

# 31. Extract key-value pairs from URL query string
index=web
| rex field=uri "\?(?P<query_string>.*)"
| rex field=query_string "id=(?P<request_id>[^&]+)"
| table _time, uri, request_id

# 32. Extract JSON field from unstructured log
index=application
| rex "\"error_message\"\s*:\s*\"(?P<error_msg>[^\"]+)\""
| stats count by error_msg | sort -count
```

### Deduplication

```spl
# 33. Unique hosts with errors in last hour
index=web status>=500 earliest=-1h
| dedup host
| table host, _time, status

# 34. Latest event per user
index=auth action=login
| dedup user sortby -_time
| table _time, user, src, action, status
```

### Field Manipulation

```spl
# 35. Rename and format fields
index=web
| rename clientip AS "Source IP", status AS "HTTP Status", response_time AS "Response (ms)"
| table _time, "Source IP", "HTTP Status", "Response (ms)"

# 36. Include only needed fields (performance)
index=web
| fields _time, clientip, status, uri, response_time
| where response_time > 1000
| table _time, clientip, status, uri, response_time

# 37. Remove unwanted fields
index=web
| fields - _raw, linecount, splunk_server, splunk_server_group
```

### Combining Operators

```spl
# 38. Complex boolean search
index=web (status>=400 AND status<600) AND (method=POST OR method=PUT) NOT uri="/health"
| stats count by status, method, uri
| sort -count

# 39. Search across multiple data sources
(index=web sourcetype=apache:access status=500) OR (index=application sourcetype=app:error level=CRITICAL)
| eval source_type = if(index="web", "Web Server", "Application")
| stats count by source_type, host

# 40. Subsearch to find related events
index=web status=500
| stats count by clientip
| where count > 10
| fields clientip
| map search="search index=auth src=$clientip$ | table _time, user, src, action"
```

### Practical Operational Examples

```spl
# 41. Top 10 error-producing hosts
index=web status>=500
| top 10 host

# 42. Events over time (timechart)
index=web
| timechart span=5m count by status

# 43. Rare events (useful for anomaly detection)
index=auth
| rare user limit=20

# 44. Transaction — group related events
index=web
| transaction clientip maxspan=30m
| where duration > 60
| table clientip, duration, eventcount

# 45. Check for data gaps
index=web
| timechart span=1m count
| where count=0

# 46. Compare current hour to previous hour
index=web status>=500
| stats count as current_count
| appendcols [search index=web status>=500 earliest=-2h latest=-1h | stats count as previous_count]
| eval change_pct = round((current_count - previous_count) / previous_count * 100, 2)

# 47. Find events with specific patterns
index=application "Exception" OR "Error" OR "FATAL"
| rex "(?P<exception_class>[A-Z][a-zA-Z]+Exception)"
| stats count by exception_class
| sort -count

# 48. Lookup enrichment
index=web
| lookup geo_ip_lookup ip AS clientip OUTPUT city, country
| stats count by country | sort -count

# 49. Multi-line search with comments
index=web sourcetype=apache:access
    status>=400
    earliest=-24h
| stats count AS error_count by host, status
| where error_count > 100
| sort -error_count

# 50. Export results
index=web status>=500 earliest=-24h
| stats count by host, status, uri
| sort -count
| outputcsv splunk_errors_report.csv
```

---

*Next: [Part 6 — SPL Intermediate](06-spl-intermediate.md)*
