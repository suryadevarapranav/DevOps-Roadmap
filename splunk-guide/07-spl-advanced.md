# Part 7: SPL Advanced

---

## 7.1 tstats — The Performance Command

`tstats` is the fastest search command in Splunk. It queries **indexed fields and tsidx data** directly — skipping the rawdata journal entirely.

### Why tstats Is Fast

| What it skips | Why that matters |
|---------------|-----------------|
| Raw data decompression | No journal.gz reads = massive I/O savings |
| Search-time field extraction | Only uses indexed metadata and accelerated data models |
| Event rendering | Returns statistics directly from tsidx |

### tstats on Indexed Metadata

Every event has these fields indexed by default: `index`, `source`, `sourcetype`, `host`, `_time`, `splunk_server`.

```spl
# Count events by index (extremely fast — no raw data read)
| tstats count where index=* by index

# Count by sourcetype over time
| tstats count where index=web by sourcetype _time span=1h
| timechart span=1h sum(count) by sourcetype

# Count by host for a specific sourcetype
| tstats count where index=web sourcetype=apache:access by host
| sort -count

# Earliest and latest event per index
| tstats earliest(_time) AS earliest, latest(_time) AS latest where index=* by index
| eval earliest = strftime(earliest, "%Y-%m-%d %H:%M:%S")
| eval latest = strftime(latest, "%Y-%m-%d %H:%M:%S")

# Events per day per sourcetype
| tstats count where index=* by sourcetype _time span=1d
| timechart span=1d sum(count) by sourcetype
```

### tstats on Accelerated Data Models

When a data model is accelerated, its fields are written to tsidx files. `tstats` can query these directly.

```spl
# Count authentication events by action (from Authentication data model)
| tstats count from datamodel=Authentication where Authentication.action=failure by Authentication.user Authentication.src
| rename Authentication.* AS *
| sort -count

# Network traffic by destination (from Network_Traffic data model)
| tstats sum(All_Traffic.bytes_in) AS bytes_in, sum(All_Traffic.bytes_out) AS bytes_out
    from datamodel=Network_Traffic where All_Traffic.action=allowed
    by All_Traffic.dest
| rename All_Traffic.* AS *
| eval total_mb = round((bytes_in + bytes_out) / 1024 / 1024, 2)
| sort -total_mb | head 20

# Web requests by HTTP method over time
| tstats count from datamodel=Web where Web.http_method=*
    by Web.http_method _time span=1h
| rename Web.http_method AS method
| timechart span=1h sum(count) by method

# Intrusion detection events by severity
| tstats count from datamodel=Intrusion_Detection
    by IDS_Attacks.severity IDS_Attacks.signature
| rename IDS_Attacks.* AS *
| sort -count

# DNS queries — top queried domains
| tstats count from datamodel=Network_Resolution where DNS.query=*
    by DNS.query
| rename DNS.query AS domain
| sort -count | head 50
```

### tstats with summariesonly

```spl
# summariesonly=true — ONLY use accelerated data (fastest, but may miss recent unaccelerated data)
| tstats summariesonly=true count from datamodel=Authentication by Authentication.action

# summariesonly=false (default) — use acceleration + raw data for gaps
| tstats summariesonly=false count from datamodel=Authentication by Authentication.action
```

### tstats with where clause (prefix filtering)

```spl
# tstats where clause supports basic comparisons
| tstats count from datamodel=Authentication
    where Authentication.action=failure AND Authentication.app=sshd
    by Authentication.user Authentication.src _time span=1h
| rename Authentication.* AS *
```

---

## 7.2 Data Models

### Exploring Data Models

```spl
# List all data models
| datamodel

# Show structure of a specific data model
| datamodel Authentication
| table object_name field_name type

# Search using a data model (not as fast as tstats)
| datamodel Authentication Authentication search
| stats count by Authentication.action, Authentication.user

# Pivot on a data model
| pivot Authentication Authentication count(Authentication) AS count SPLITROW Authentication.user
```

### Data Model Acceleration

When you accelerate a data model, Splunk runs background searches to build tsidx summaries.

**Configuration in datamodels.conf:**

```ini
[Authentication]
acceleration = true
acceleration.earliest_time = -3mon
acceleration.cron_schedule = */5 * * * *
acceleration.backfill_time = -7d
acceleration.max_time = 3600
```

**Monitor acceleration status:**

```spl
# Check data model acceleration status
| rest /services/datamodel/acceleration
| table title, acceleration.is_done, acceleration.last_error, acceleration.earliest_time

# Check acceleration coverage
| tstats count from datamodel=Authentication by _time span=1d
| timechart span=1d sum(count)
```

---

## 7.3 transaction Command

`transaction` groups events into transactions based on shared field values and time constraints.

```spl
# Group web requests into user sessions
index=web
| transaction clientip maxspan=30m maxpause=5m
| table clientip, duration, eventcount, _time

# Transaction with start/end events
index=application
| transaction session_id startswith="Session started" endswith="Session ended" maxspan=1h
| eval duration_min = round(duration / 60, 2)
| stats avg(duration_min) AS avg_session_min, count AS sessions

# Multi-event transaction with constraints
index=auth
| transaction user maxspan=10m maxevents=100
| where eventcount > 5
| eval actions = mvjoin(action, " → ")
| table user, _time, duration, eventcount, actions
```

### When to Use transaction vs stats

| Use transaction when... | Use stats when... |
|------------------------|-------------------|
| You need the raw events within the group | You only need aggregated numbers |
| You need `duration` (time between first/last event) | You can calculate duration with `range(_time)` |
| You need `eventcount` | You can use `count` |
| You need `startswith`/`endswith` logic | Simple group-by is sufficient |
| You're working with small result sets | You're working at scale |

**stats-based alternative to transaction:**

```spl
# Instead of:
index=web | transaction session_id maxspan=30m

# Use:
index=web
| stats min(_time) AS start, max(_time) AS end, count AS eventcount, values(uri) AS pages by session_id
| eval duration = end - start
```

---

## 7.4 streamstats — Advanced Patterns

```spl
# Detect time gaps between events (per host)
index=web
| sort 0 host, _time
| streamstats current=false window=1 last(_time) AS prev_time by host
| eval gap_seconds = _time - prev_time
| where gap_seconds > 300
| table _time, host, gap_seconds

# Running percentage of total
index=web
| stats count by status
| sort status
| streamstats sum(count) AS running_total
| eventstats sum(count) AS grand_total
| eval running_pct = round(running_total / grand_total * 100, 2)

# Reset counter on condition change
index=web host=web01
| sort _time
| streamstats count AS consecutive_errors by host reset_on_change=true
| where status >= 500 AND consecutive_errors >= 5
| table _time, host, status, consecutive_errors

# Sliding window anomaly detection
index=web
| timechart span=5m avg(response_time) AS avg_rt
| streamstats window=12 avg(avg_rt) AS baseline_rt, stdev(avg_rt) AS sd_rt
| eval upper_bound = baseline_rt + 2 * sd_rt
| eval lower_bound = baseline_rt - 2 * sd_rt
| eval is_anomaly = if(avg_rt > upper_bound OR avg_rt < lower_bound, 1, 0)

# First-seen detection
index=auth action=login
| sort _time
| streamstats dc(user) AS seen_count earliest(_time) AS first_seen by src
| where seen_count = 1
| eval first_seen_human = strftime(first_seen, "%Y-%m-%d %H:%M:%S")
| table _time, src, user, first_seen_human
```

---

## 7.5 map Command — Dynamic Subsearches

The `map` command runs a search for each result of the preceding search.

```spl
# For each host with errors, get the last 5 events
index=web status>=500
| stats count by host
| sort -count | head 5
| map maxsearches=5 search="search index=web host=\"$host$\" | head 5 | table _time, host, uri, status"

# Dynamic investigation: for each suspicious IP, check authentication
index=ids signature="*SQL Injection*"
| stats count by src_ip
| where count > 10
| map maxsearches=20 search="search index=auth src=$src_ip$ | stats count by action, user | eval src=$src_ip$"
```

**Caution**: `map` is expensive — it runs N sequential searches. Use sparingly and set `maxsearches` to limit.

---

## 7.6 foreach Command

Iterate over fields dynamically.

```spl
# Apply calculation to multiple fields
index=perfmon
| stats avg(CPU) AS CPU, avg(Memory) AS Memory, avg(Disk) AS Disk by host
| foreach CPU Memory Disk [eval <<FIELD>>_status = case(<<FIELD>> > 90, "critical", <<FIELD>> > 70, "warning", true(), "ok")]

# Sum multiple fields
index=web
| chart count over host by status
| foreach 2* 3* 4* 5* [eval error_total = if(isnum(error_total), error_total, 0) + if(isnum('<<FIELD>>'), '<<FIELD>>', 0)]

# Rename fields in bulk
| foreach *_bytes [eval <<MATCHSTR>>_mb = '<<FIELD>>' / 1024 / 1024]
```

---

## 7.7 Macros

Macros are reusable SPL snippets defined in `macros.conf`.

### Definition

```ini
# macros.conf
[get_error_rate(2)]
args = index_name, span_time
definition = search index=$index_name$ | timechart span=$span_time$ count(eval(status>=500)) AS errors, count AS total | eval error_rate = round(errors/total*100, 2)
iseval = 0
validation = isnum($span_time$) = 0
errormsg = span_time must be a valid time span (e.g., 1h, 5m)

[is_business_hours]
definition = (date_wday!="saturday" AND date_wday!="sunday") AND (date_hour>=8 AND date_hour<17)

[cidrmatch_internal(1)]
args = ip_field
definition = cidrmatch("10.0.0.0/8", $ip_field$) OR cidrmatch("172.16.0.0/12", $ip_field$) OR cidrmatch("192.168.0.0/16", $ip_field$)
```

### Usage

```spl
# Use macro with backtick syntax
`get_error_rate(web, 1h)`

# Inline macro
index=web `is_business_hours`
| stats count by host

# Parameterized macro
index=web
| where `cidrmatch_internal(clientip)`
| stats count by clientip
```

---

## 7.8 Summary Indexing

Pre-compute expensive searches and store results in a summary index.

### Configuration

```ini
# savedsearches.conf
[daily_web_summary]
search = index=web | stats count, sum(bytes) AS total_bytes, avg(response_time) AS avg_rt, dc(clientip) AS unique_visitors by host, status | collect index=summary marker="report_name=daily_web_summary"
cron_schedule = 5 0 * * *
dispatch.earliest_time = -1d@d
dispatch.latest_time = @d
enableSched = 1
action.summary_index = 1
action.summary_index._name = summary
```

### Using the collect Command

```spl
# Write current results to summary index
index=web earliest=-1h latest=now
| stats count, avg(response_time) AS avg_rt by host
| eval report_name="hourly_web_stats"
| collect index=summary

# Search the summary index
index=summary source="daily_web_summary" report_name="daily_web_summary"
| timechart span=1d sum(count) by host
```

### Summary Indexing Commands

```spl
# sistats — summary indexing version of stats
index=web
| sistats count by host, status

# sitimechart — summary indexing version of timechart
index=web
| sitimechart span=1h count by host

# sichart — summary indexing version of chart
index=web
| sichart count over host by status
```

---

## 7.9 Report Acceleration vs Summary Indexing vs Data Model Acceleration

| Feature | Report Acceleration | Summary Indexing | Data Model Acceleration |
|---------|-------------------|-----------------|------------------------|
| **How it works** | Auto-summarizes saved search results | Manually write stats to summary index | Accelerate entire data model with tsidx |
| **Storage** | In dispatch directory | In a summary index | In tsidx files per data model |
| **Freshness** | Auto-updated on schedule | Updated when scheduled search runs | Updated on cron schedule |
| **Queryable via** | Same saved search (auto-detected) | `index=summary` searches | `tstats` command |
| **Setup complexity** | Low (checkbox in UI) | Medium (must write collect search) | Low (checkbox in UI) |
| **Flexibility** | Limited to exact saved search | Full SPL flexibility | Limited to data model fields |
| **Best for** | Speeding up specific reports | Pre-computing custom aggregations | CIM-based searches, ES/ITSI |

---

## 7.10 Search Optimization — The Search Job Inspector

Access via **Job → Inspect Job** in the Splunk UI, or programmatically.

### Key Metrics

| Metric | What It Means | Optimization If High |
|--------|---------------|---------------------|
| `command.search.index` | Time reading tsidx/Bloom filters | Improve search specificity |
| `command.search.rawdata` | Time decompressing raw events | Reduce events scanned |
| `command.search.filter` | Time evaluating filters | Move filters earlier in pipeline |
| `command.search.kv` | Time doing field extraction | Use `| fields` to limit extraction |
| `command.search.typer` | Time applying event types | Reduce eventtype count |
| `command.search.lookups` | Time running lookups | Optimize lookup size/type |
| `scanCount` | Total events scanned | Narrow time range, add index/sourcetype |
| `resultCount` | Events returned | Expected vs actual indicates filter efficiency |

### Before/After Optimization Examples

```spl
# BAD: Full scan, no index/sourcetype specified
* error timeout
# scanCount: 50,000,000 | runtime: 180s

# GOOD: Specific index, sourcetype, and time
index=web sourcetype=apache:access error timeout earliest=-1h
# scanCount: 500,000 | runtime: 3s

# BAD: Wildcard-leading search
index=web sourcetype=apache:access *error*
# Cannot use tsidx prefix matching

# GOOD: Non-wildcard leading term
index=web sourcetype=apache:access error
# Uses tsidx prefix matching

# BAD: Using join for enrichment
index=web status=500
| join clientip [search index=auth | dedup clientip | fields clientip, user]

# GOOD: Using lookup instead
index=web status=500
| lookup user_by_ip clientip OUTPUT user

# BAD: stats on all events then filtering
index=web
| stats count by host, uri, status
| where status >= 500

# GOOD: Filter first, then aggregate
index=web status>=500
| stats count by host, uri, status

# BAD: Transaction for simple duration calculation
index=web
| transaction session_id
| eval duration_min = duration / 60

# GOOD: Stats-based approach
index=web
| stats min(_time) AS start, max(_time) AS end, count by session_id
| eval duration_min = round((end - start) / 60, 2)

# BAD: Using stats when tstats would work
index=web
| stats count by sourcetype, host

# GOOD: tstats on indexed metadata
| tstats count where index=web by sourcetype, host
```

---

## 7.11 Advanced Detection Patterns

```spl
# 1. Impossible travel detection
index=auth action=login status=success
| sort user, _time
| streamstats current=false window=1 last(_time) AS prev_time, last(src_lat) AS prev_lat, last(src_lon) AS prev_lon by user
| eval time_diff_hours = (_time - prev_time) / 3600
| eval distance_km = 6371 * acos(cos(prev_lat*pi()/180) * cos(src_lat*pi()/180) * cos((src_lon - prev_lon)*pi()/180) + sin(prev_lat*pi()/180) * sin(src_lat*pi()/180))
| eval speed_kmh = distance_km / time_diff_hours
| where speed_kmh > 800 AND time_diff_hours < 4
| table _time, user, src, prev_lat, prev_lon, src_lat, src_lon, distance_km, time_diff_hours, speed_kmh

# 2. Statistical anomaly (z-score based)
index=web
| timechart span=1h count AS hourly_count
| eventstats avg(hourly_count) AS mean, stdev(hourly_count) AS sd
| eval zscore = round((hourly_count - mean) / sd, 2)
| where abs(zscore) > 3
| table _time, hourly_count, mean, sd, zscore

# 3. Data exfiltration detection
index=proxy
| stats sum(bytes_out) AS total_out by src_ip, dest_domain
| where total_out > 1073741824
| eval total_gb = round(total_out / 1024/1024/1024, 2)
| sort -total_gb

# 4. Lateral movement detection
index=wineventlog EventCode=4624 Logon_Type=3
| stats dc(dest) AS unique_dests, values(dest) AS targets by src, user
| where unique_dests > 5
| eval target_list = mvjoin(targets, ", ")
| table user, src, unique_dests, target_list

# 5. Credential stuffing detection
index=auth action=login
| stats count(eval(status="failed")) AS failures, count(eval(status="success")) AS successes, dc(user) AS unique_users by src
| where failures > 100 AND unique_users > 20 AND successes < 5
| eval success_rate = round(successes/(failures+successes)*100, 2)
| table src, failures, successes, unique_users, success_rate

# 6. Beaconing detection (periodic callbacks)
index=proxy
| stats count by src_ip, dest_domain
| where count > 100
| map maxsearches=10 search="search index=proxy src_ip=$src_ip$ dest_domain=$dest_domain$ | sort _time | streamstats current=false window=1 last(_time) AS prev_time | eval interval = _time - prev_time | stats stdev(interval) AS sd_interval, avg(interval) AS avg_interval, count | eval coefficient_of_variation = round(sd_interval / avg_interval, 3) | eval src_ip=\"$src_ip$\", dest_domain=\"$dest_domain$\""
| where coefficient_of_variation < 0.1

# 7. Privilege escalation detection
index=wineventlog (EventCode=4672 OR EventCode=4728 OR EventCode=4732)
| eval escalation_type = case(
    EventCode=4672, "special_privileges_assigned",
    EventCode=4728, "user_added_to_global_group",
    EventCode=4732, "user_added_to_local_group"
  )
| stats count by user, escalation_type, dest
| where count > 3

# 8. DNS tunneling detection
index=network sourcetype=dns
| stats avg(eval(len(query))) AS avg_query_len, max(eval(len(query))) AS max_query_len, dc(query) AS unique_queries, count by src, domain
| where avg_query_len > 50 AND unique_queries > 100
| sort -avg_query_len

# 9. Rolling baseline comparison
index=web
| timechart span=1h count
| streamstats window=168 avg(count) AS baseline_avg, stdev(count) AS baseline_sd
| eval upper = baseline_avg + 3*baseline_sd
| eval lower = baseline_avg - 3*baseline_sd
| eval anomaly = if(count > upper OR count < lower, 1, 0)
| where anomaly=1

# 10. Correlated multi-stage attack detection
index=ids OR index=auth OR index=web
| eval attack_stage = case(
    index="ids" AND severity="high", "reconnaissance",
    index="auth" AND action="login" AND status="failed", "brute_force",
    index="auth" AND action="login" AND status="success", "access_gained",
    index="web" AND (uri="*admin*" OR uri="*config*"), "privilege_access"
  )
| where isnotnull(attack_stage)
| stats values(attack_stage) AS stages, count by src
| where mvcount(stages) >= 3
| eval attack_chain = mvjoin(stages, " → ")
| table src, attack_chain, count
```

---

*Next: [Part 8 — Dashboards and Visualizations](08-dashboards-and-visualizations.md)*
