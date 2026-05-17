# Part 6: SPL Intermediate

---

## 6.1 Transforming Commands

Transforming commands aggregate events into statistical tables. They are the boundary between the events pipeline and the reporting pipeline.

### stats — The Workhorse

```spl
# Basic stats with by clause
index=web | stats count by status

# Multiple aggregations
index=web
| stats count,
        avg(response_time) AS avg_rt,
        median(response_time) AS median_rt,
        perc95(response_time) AS p95_rt,
        max(response_time) AS max_rt,
        sum(bytes) AS total_bytes,
        dc(clientip) AS unique_clients
    by host

# Stats with sparkline (inline mini-chart for dashboards)
index=web
| stats sparkline(count, 1h) AS trend, count by host
| sort -count

# Split-by with multiple fields
index=web
| stats count by host, status, method
| sort host, -count

# Stats with eval expression inside
index=web
| stats count(eval(status>=500)) AS errors, count(eval(status<400)) AS success, count AS total by host
| eval error_rate = round(errors/total*100, 2)
| sort -error_rate
```

### chart — Two-Dimensional Tables

```spl
# chart count over status by host
index=web
| chart count over status by host

# chart with span (for numeric fields)
index=web
| chart count over response_time span=100 by status

# chart with aggregation function
index=web
| chart avg(response_time) over host by method

# Limit the number of series
index=web
| chart count over host by status limit=5 useother=true usenull=false
```

### timechart — Time-Series Aggregation

```spl
# Basic timechart
index=web | timechart count

# Timechart with span
index=web | timechart span=5m count

# Timechart by field
index=web | timechart span=1h count by status

# Timechart with multiple aggregations
index=web
| timechart span=15m avg(response_time) AS avg_rt, max(response_time) AS max_rt, count

# Timechart with per-second rate
index=web
| timechart span=1m per_second(count) AS events_per_second

# Timechart limiting series
index=web
| timechart span=1h count by host limit=10 useother=true

# Timechart with fixed range (ensures all time buckets show even with no data)
index=web
| timechart span=1h count fixedrange=true
```

### top and rare

```spl
# Top 10 most common values
index=web | top limit=10 uri

# Top with multiple fields
index=web | top limit=20 clientip, uri

# Top showing percentages
index=web | top limit=10 status showperc=true showcount=true

# Top by another field
index=web | top limit=5 uri by host

# Rare — least common values
index=auth | rare limit=20 user

# Rare with count filter
index=web | rare uri | where count < 5
```

---

## 6.2 eval Command — Deep Dive

The `eval` command creates or modifies fields using expressions and functions.

### Mathematical Functions

```spl
# abs — absolute value
| eval abs_diff = abs(expected - actual)

# ceil / floor — round up / down
| eval rounded_up = ceil(response_time / 1000)
| eval rounded_down = floor(response_time / 1000)

# round — round to N decimal places
| eval rounded = round(response_time / 1000, 2)

# pow — power
| eval squared = pow(value, 2)
| eval cubed = pow(value, 3)

# sqrt — square root
| eval rms = sqrt(pow(x, 2) + pow(y, 2))

# log / ln — logarithm
| eval log10_val = log(value, 10)
| eval natural_log = ln(value)

# exp — e raised to power
| eval exp_val = exp(rate)

# pi — constant
| eval circumference = 2 * pi() * radius

# Practical: calculate percentages
| eval error_pct = round(errors / total * 100, 2)

# Practical: convert bytes
| eval size_mb = round(bytes / 1024 / 1024, 2)
| eval size_gb = round(bytes / 1024 / 1024 / 1024, 3)
```

### String Functions

```spl
# len — string length
| eval name_length = len(username)

# lower / upper — case conversion
| eval status_lower = lower(status)
| eval host_upper = upper(host)

# trim / ltrim / rtrim — remove whitespace or characters
| eval cleaned = trim(raw_value)
| eval no_quotes = trim(value, "\"")

# substr — substring
| eval first_3 = substr(error_code, 1, 3)
| eval domain = substr(email, indexOf(email, "@") + 1)

# replace — regex replacement
| eval cleaned_phone = replace(phone, "[^0-9]", "")
| eval masked_email = replace(email, "(.{2}).*(@.*)", "\1***\2")

# split — split string into multivalue field
| eval path_parts = split(uri, "/")
| eval tags = split(tag_string, ",")

# urldecode / urlencode
| eval decoded_url = urldecode(encoded_url)
| eval encoded_param = urlencode(search_query)

# printf — formatted output
| eval formatted = printf("%s had %d errors (%.2f%%)", host, error_count, error_pct)

# Practical: extract domain from email
| eval domain = replace(email, "^.*@", "")

# Practical: pad a number with leading zeros
| eval padded_id = printf("%05d", id)
```

### Conditional Functions

```spl
# if — ternary conditional
| eval status_category = if(status >= 500, "Server Error", if(status >= 400, "Client Error", "Success"))

# case — multiple conditions (like switch/case)
| eval severity = case(
    status >= 500, "critical",
    status >= 400, "warning",
    status >= 300, "info",
    status >= 200, "ok",
    true(), "unknown"
  )

# coalesce — first non-null value
| eval user_display = coalesce(display_name, username, email, "unknown")

# nullif — return null if values match
| eval result = nullif(value, "N/A")

# validate — return message for first FALSE condition
| eval validation = validate(
    isnotnull(username), "Username is required",
    len(username) >= 3, "Username must be at least 3 characters",
    match(email, ".+@.+\..+"), "Invalid email format"
  )

# match — regex match (returns boolean)
| eval is_internal = if(match(src_ip, "^(10\.|172\.(1[6-9]|2\d|3[01])\.|192\.168\.)"), "yes", "no")

# Practical: categorize HTTP response times
| eval performance = case(
    response_time < 100, "excellent",
    response_time < 500, "good",
    response_time < 1000, "acceptable",
    response_time < 5000, "slow",
    true(), "critical"
  )

# Practical: business hours check
| eval is_business_hours = if(
    tonumber(strftime(_time, "%H")) >= 8 AND tonumber(strftime(_time, "%H")) < 17
    AND NOT match(strftime(_time, "%a"), "^(Sat|Sun)$"),
    "yes", "no"
  )
```

### Date/Time Functions

```spl
# now() — current epoch time
| eval seconds_ago = now() - _time
| eval minutes_ago = round((now() - _time) / 60, 1)

# strftime — format epoch time as string
| eval human_time = strftime(_time, "%Y-%m-%d %H:%M:%S")
| eval date_only = strftime(_time, "%Y-%m-%d")
| eval hour_of_day = strftime(_time, "%H")
| eval day_of_week = strftime(_time, "%A")

# strptime — parse string to epoch time
| eval epoch = strptime(date_string, "%Y-%m-%dT%H:%M:%S")

# relative_time — offset epoch time
| eval one_hour_ago = relative_time(now(), "-1h")
| eval start_of_day = relative_time(now(), "@d")
| eval last_monday = relative_time(now(), "@w1")

# Practical: calculate event age
| eval event_age_hours = round((now() - _time) / 3600, 1)

# Practical: determine if event is recent
| eval is_recent = if((now() - _time) < 3600, "yes", "no")

# Practical: extract time components
| eval hour = tonumber(strftime(_time, "%H"))
| eval day = strftime(_time, "%A")
| eval month = strftime(_time, "%B")

# Practical: calculate duration between two timestamps
| eval start_epoch = strptime(start_time, "%Y-%m-%d %H:%M:%S")
| eval end_epoch = strptime(end_time, "%Y-%m-%d %H:%M:%S")
| eval duration_seconds = end_epoch - start_epoch
| eval duration_human = tostring(duration_seconds, "duration")
```

### Conversion Functions

```spl
# tonumber — convert to number
| eval port = tonumber(port_string)
| eval hex_value = tonumber("FF", 16)

# tostring — convert to string
| eval status_str = tostring(status)
| eval duration_display = tostring(seconds, "duration")    # "01:23:45"
| eval hex_str = tostring(255, "hex")                       # "0xFF"
| eval comma_num = tostring(1234567, "commas")              # "1,234,567"
```

### Multivalue Functions

```spl
# mvappend — combine values into multivalue
| eval all_ips = mvappend(src_ip, dest_ip)

# mvcount — count values in multivalue field
| eval ip_count = mvcount(ip_list)

# mvdedup — remove duplicates from multivalue
| eval unique_users = mvdedup(user_list)

# mvfilter — filter multivalue by condition
| eval error_codes = mvfilter(match(codes, "^E\d+"))

# mvfind — find index of matching value
| eval position = mvfind(roles, "admin")

# mvindex — get value by index
| eval first_ip = mvindex(ip_list, 0)
| eval last_ip = mvindex(ip_list, -1)
| eval first_three = mvindex(ip_list, 0, 2)

# mvjoin — join multivalue into string
| eval ip_string = mvjoin(ip_list, ", ")

# mvsort — sort multivalue field
| eval sorted_users = mvsort(user_list)

# mvzip — zip two multivalue fields together
| eval combined = mvzip(names, scores, "=")
# If names=["Alice","Bob"] and scores=["95","87"], combined=["Alice=95","Bob=87"]

# split — string to multivalue
| eval parts = split(csv_field, ",")

# Practical: check if user has admin role
| eval is_admin = if(mvfind(roles, "admin") >= 0, "yes", "no")

# Practical: count comma-separated items
| eval item_count = mvcount(split(items, ","))
```

### Cryptographic Functions

```spl
# Hash functions
| eval md5_hash = md5(password)
| eval sha256_hash = sha256(raw_event)

# Practical: anonymize user IDs for analysis
| eval anon_user = sha256(user . "secret_salt")
```

---

## 6.3 Subsearches

A subsearch is a search enclosed in square brackets `[...]` that runs first and feeds its results into the outer search.

```spl
# Find all events from hosts that had 500 errors
index=web
  [search index=web status=500 earliest=-1h
   | dedup host
   | fields host]

# The subsearch runs first, returns a list like:
# (host="web01" OR host="web02" OR host="web03")
# Then the outer search filters events matching those hosts
```

### Subsearch Limitations

| Setting | Default | Override In |
|---------|---------|------------|
| `maxout` | 50000 results | `limits.conf [subsearch]` |
| `maxtime` | 60 seconds | `limits.conf [subsearch]` |
| `ttl` | 300 seconds | `limits.conf [subsearch]` |

### Subsearch Examples

```spl
# Top error-producing users — find their successful logins too
index=auth action=login
  [search index=auth action=login status=failed earliest=-24h
   | stats count by user
   | where count > 10
   | fields user]
| stats count(eval(status="success")) AS successes, count(eval(status="failed")) AS failures by user

# Use subsearch to set a variable
index=web
| eval threshold =
    [search index=web earliest=-7d
     | stats avg(response_time) AS avg_rt
     | eval threshold = avg_rt * 2
     | fields threshold
     | format]
| where response_time > threshold

# Subsearch for NOT IN pattern
index=web NOT
  [search index=web status=200 earliest=-1h
   | dedup clientip
   | fields clientip]
| stats count by clientip
```

### Subsearch Performance Tips

- Subsearches run **before** the outer search and have a **60-second timeout** by default.
- Results are formatted into a boolean OR expression and **injected** into the outer search.
- Keep subsearch results small (< 50,000 values).
- Use `| fields <fieldname>` at the end of subsearches to minimize data transfer.
- Consider using `| format` to control how results are injected.
- **Alternative**: Use `join` or `eventstats` instead of subsearches when possible.

---

## 6.4 Lookups

Lookups enrich events with external data (CSV files, KV store collections, or external scripts).

### CSV Lookup

**1. Create the lookup file** (`$SPLUNK_HOME/etc/apps/myapp/lookups/users.csv`):

```csv
username,full_name,department,title
jdoe,John Doe,Engineering,Senior Developer
asmith,Alice Smith,Security,SOC Analyst
bjones,Bob Jones,IT Operations,Sysadmin
```

**2. Define the lookup in transforms.conf:**

```ini
[user_lookup]
filename = users.csv
case_sensitive_match = false
```

**3. Use the lookup:**

```spl
# Manual lookup
index=auth
| lookup user_lookup username AS user OUTPUT full_name, department, title
| table _time, user, full_name, department, action

# inputlookup — read entire lookup as results
| inputlookup users.csv

# inputlookup with filter
| inputlookup users.csv where department="Engineering"

# outputlookup — write search results to a lookup
index=auth action=login earliest=-24h
| stats count by user
| outputlookup user_login_counts.csv
```

### KV Store Lookup

```ini
# collections.conf
[kv_assets]
field.ip = string
field.hostname = string
field.os = string
field.criticality = string
field.owner = string
field.location = string

# transforms.conf
[asset_lookup]
external_type = kvstore
collection = kv_assets
fields_list = ip, hostname, os, criticality, owner, location
```

```spl
# Use KV store lookup
index=network
| lookup asset_lookup ip AS dest_ip OUTPUT hostname, os, criticality, owner
| where criticality="high"
| table _time, dest_ip, hostname, owner, action

# Write to KV store
| inputlookup asset_data.csv
| outputlookup kv_assets

# Update specific records
| makeresults
| eval ip="10.0.1.50", hostname="new-server", os="Linux", criticality="medium", owner="teamA", location="DC1"
| outputlookup kv_assets append=true key_field=ip
```

### Automatic Lookups

Configure in `props.conf` to automatically enrich events at search time:

```ini
# props.conf
[apache:access]
LOOKUP-user_info = user_lookup username AS user OUTPUT full_name, department
LOOKUP-geo = geo_ip_lookup ip AS clientip OUTPUT city, country, lat, lon
```

---

## 6.5 join Command

### Types of Joins

```spl
# Inner join (default) — only matching events
index=web
| join clientip [search index=auth action=login | dedup clientip | fields clientip, user]
| table _time, clientip, user, uri, status

# Left outer join — all events from left, matching from right
index=web
| join type=left clientip [search index=auth | dedup clientip | fields clientip, user]

# Outer join — all events from both sides
index=web
| join type=outer clientip [search index=auth | fields clientip, user]
```

### When NOT to Use Join

**Join is expensive and limited.** It:
- Defaults to 50,000 rows from the subsearch.
- Is a memory-intensive operation.
- Doesn't scale well with distributed search.

**Better alternatives:**

```spl
# INSTEAD OF join for enrichment, use lookup:
index=web
| lookup user_lookup clientip AS clientip OUTPUT username

# INSTEAD OF join for combining stats, use stats:
index=web OR index=auth
| stats count(eval(index="web")) AS web_events,
        count(eval(index="auth")) AS auth_events
    by host

# INSTEAD OF join for adding aggregate context, use eventstats:
index=web
| eventstats avg(response_time) AS global_avg by host
| where response_time > global_avg * 2

# INSTEAD OF join for correlation, use transaction:
index=web OR index=auth
| transaction clientip maxspan=30m
```

---

## 6.6 append, appendpipe, appendcols

### append — Add Results from Another Search

```spl
# Compare two time periods
index=web status>=500 earliest=-1h latest=now
| stats count AS current_errors
| append [search index=web status>=500 earliest=-2h latest=-1h | stats count AS previous_errors]

# Combine results from different searches
index=web | stats count AS web_count by host
| append [search index=auth | stats count AS auth_count by host]
```

### appendpipe — Pipe Results into a Subsearch and Append Back

```spl
# Add a total row
index=web
| stats count by host
| appendpipe [stats sum(count) AS count | eval host="TOTAL"]
| sort -count

# Add average row for comparison
index=web
| stats avg(response_time) AS avg_rt by host
| appendpipe [stats avg(avg_rt) AS avg_rt | eval host="AVERAGE"]
```

### appendcols — Add Columns from Another Search

```spl
# Compare current vs previous period side-by-side
index=web status>=500 earliest=-1h
| stats count AS current_errors by host
| appendcols [search index=web status>=500 earliest=-2h latest=-1h | stats count AS previous_errors by host]
| eval change = current_errors - previous_errors
| eval change_pct = round(change / previous_errors * 100, 2)
```

---

## 6.7 eventstats vs stats

The critical difference: `stats` **replaces** all events with the aggregated result. `eventstats` **adds** the aggregated fields to each event while preserving all original events.

```spl
# stats — returns one row per host (events are gone)
index=web
| stats avg(response_time) AS avg_rt by host
# Result: host=web01, avg_rt=245; host=web02, avg_rt=312

# eventstats — adds avg_rt to every event (events preserved)
index=web
| eventstats avg(response_time) AS avg_rt by host
| where response_time > avg_rt * 3
| table _time, host, uri, response_time, avg_rt
# Each event now has its host's avg_rt; filter events above 3x average
```

### Practical eventstats Patterns

```spl
# Find outliers — events above 2 standard deviations
index=web
| eventstats avg(response_time) AS mean, stdev(response_time) AS sd by host
| eval is_outlier = if(response_time > mean + 2*sd, "yes", "no")
| where is_outlier="yes"
| table _time, host, uri, response_time, mean, sd

# Calculate percentage of total
index=web
| stats count by status
| eventstats sum(count) AS total
| eval percentage = round(count/total*100, 2)
| table status, count, percentage

# Add running context: how does this host compare to all hosts?
index=web
| stats count by host
| eventstats avg(count) AS avg_count, stdev(count) AS sd_count
| eval z_score = round((count - avg_count) / sd_count, 2)
| sort -z_score
```

---

## 6.8 streamstats — Running Calculations

`streamstats` computes statistics over a **window** of events as they stream through the pipeline. Unlike `eventstats` (which has full knowledge of all events), `streamstats` operates on events seen so far.

```spl
# Running count (row number)
index=web status>=500
| sort _time
| streamstats count AS row_number

# Cumulative sum
index=web
| timechart span=1h count
| streamstats sum(count) AS cumulative_count

# Moving average (5-event window)
index=web
| timechart span=1h avg(response_time) AS avg_rt
| streamstats window=5 avg(avg_rt) AS moving_avg

# Running distinct count
index=auth action=login
| sort _time
| streamstats dc(user) AS unique_users_so_far

# Rate of change
index=web
| timechart span=5m count
| streamstats window=2 current=true first(count) AS prev_count
| eval change = count - prev_count
| eval change_pct = round(change / prev_count * 100, 2)

# Detect consecutive failures (reset on success)
index=auth action=login
| sort _time
| streamstats count(eval(status="failed")) AS consecutive_failures by user reset_after="(status=\"success\")"
| where consecutive_failures >= 5
```

---

## 6.9 fillnull and filldown

```spl
# fillnull — replace null values with a specified value
index=web
| stats count by host, status
| fillnull value=0

# fillnull for specific fields
| fillnull value="unknown" field=user field=department

# filldown — fill null values with the previous row's value
index=web
| sort _time
| filldown host, user
```

---

## 6.10 addtotals and addinfo

```spl
# addtotals — add row and column totals
index=web
| chart count over host by status
| addtotals col=true label="Total" row=true fieldname="Row Total"

# addinfo — add search metadata fields
index=web
| addinfo
| eval search_duration = info_search_time
| eval time_range = info_max_time - info_min_time
```

---

## 6.11 rangemap

```spl
# Categorize numeric values into ranges
index=web
| stats avg(response_time) AS avg_rt by host
| rangemap field=avg_rt low=0-200 elevated=201-500 default=severe
| table host, avg_rt, range
```

---

## 6.12 Comprehensive Intermediate Examples

```spl
# 1. Error rate per endpoint with trend
index=web
| timechart span=1h count(eval(status>=500)) AS errors, count AS total by uri
| eval error_rate = round(errors/total*100, 2)

# 2. Top users by data volume with department context
index=proxy
| stats sum(bytes) AS total_bytes by user
| eval total_gb = round(total_bytes/1024/1024/1024, 2)
| lookup user_lookup username AS user OUTPUT department, title
| sort -total_gb
| head 20

# 3. Detect brute force patterns
index=auth action=login status=failed
| stats count AS failures, dc(src) AS unique_sources, values(src) AS source_ips by user
| where failures > 20 AND unique_sources > 3
| eval risk = case(failures > 100, "critical", failures > 50, "high", true(), "medium")

# 4. Service availability calculation
index=web sourcetype=health_check
| timechart span=1h count(eval(status=200)) AS up, count(eval(status!=200)) AS down
| eval availability = round(up/(up+down)*100, 3)
| where availability < 99.9

# 5. Week-over-week comparison
index=web
| timechart span=1d count
| eval day = strftime(_time, "%A")
| eval week = strftime(_time, "%Y-W%U")
| chart values(count) over day by week

# 6. Session duration analysis
index=web
| stats min(_time) AS session_start, max(_time) AS session_end, count AS page_views by session_id
| eval duration_min = round((session_end - session_start) / 60, 1)
| stats avg(duration_min) AS avg_session_min, median(duration_min) AS median_session_min, perc90(duration_min) AS p90_session_min

# 7. Data ingestion monitoring
index=_internal source=*metrics.log group=per_index_thruput
| timechart span=1h sum(kb) AS kb_ingested by series
| eval mb_ingested = round(kb_ingested/1024, 2)

# 8. Failed login followed by successful login (potential compromise)
index=auth action=login
| sort user, _time
| streamstats count(eval(status="failed")) AS prior_failures by user reset_after="(status=\"success\")"
| where status="success" AND prior_failures >= 5
| table _time, user, src, prior_failures

# 9. Percentile breakdown
index=web
| stats count AS requests,
        perc50(response_time) AS p50,
        perc75(response_time) AS p75,
        perc90(response_time) AS p90,
        perc95(response_time) AS p95,
        perc99(response_time) AS p99
    by uri
| sort -p95

# 10. Multi-source correlation without join
(index=web status>=500) OR (index=application level=ERROR)
| eval event_source = case(index="web", "web_error", index="application", "app_error")
| timechart span=5m count by event_source
```

---

*Next: [Part 7 — SPL Advanced](07-spl-advanced.md)*
