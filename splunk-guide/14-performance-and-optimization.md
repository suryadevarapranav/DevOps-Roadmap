# Part 14: Performance and Optimization

---

## 14.1 How Splunk Executes a Search

```
SPL Query
    │
    ▼
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Lispy   │───▶│ Raw Data │───▶│  Filter  │───▶│  Report  │───▶│  Output  │
│  Phase   │    │  Phase   │    │  Phase   │    │  Phase   │    │  Phase   │
│          │    │          │    │          │    │          │    │          │
│ Bloom +  │    │ Decompress│   │ search,  │    │ stats,   │    │ table,   │
│ tsidx    │    │ journal.gz│   │ where,   │    │ chart,   │    │ output,  │
│ lookup   │    │ read     │    │ regex,   │    │ timechart│    │ format   │
│          │    │ events   │    │ eval     │    │          │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
  Fastest          Slowest        Medium          Medium          Fast
  (index only)     (disk I/O)     (CPU)           (CPU+Memory)
```

### The Critical Insight

**The lispy phase determines everything.** If your search produces a good lispy expression, Splunk can skip entire buckets (via Bloom filters) and jump directly to matching events (via tsidx). If your search produces a poor lispy, Splunk must scan every event — which is orders of magnitude slower.

---

## 14.2 Search Job Inspector — Reading the Metrics

Access: **Job** menu → **Inspect Job** after running a search.

### Key Metrics Explained

| Metric | What It Measures | Healthy | Unhealthy |
|--------|-----------------|---------|-----------|
| `command.search.index` | Time checking Bloom/tsidx | < 10% of total | > 50% of total |
| `command.search.rawdata` | Time decompressing journal.gz | Proportional to results | Very high relative to result count |
| `command.search.filter` | Time applying search predicates | Low | High (poor filter order) |
| `command.search.kv` | Time extracting fields | Low with `| fields` | High without field limiting |
| `command.search.typer` | Time applying event types/tags | Low | High (too many eventtypes) |
| `command.search.lookups` | Time running automatic lookups | Low | High (large/slow lookups) |
| `scanCount` | Events scanned | Close to `resultCount` | >> `resultCount` (wasted I/O) |
| `resultCount` | Events returned | Expected value | — |

**The ratio `resultCount / scanCount` is your search efficiency.** If you return 100 events but scanned 10 million, your search is 0.001% efficient.

---

## 14.3 Optimization Techniques with Before/After

### 1. Always Specify index and sourcetype

```spl
# BAD — scans ALL indexes
error timeout

# GOOD — scans only the web index, apache sourcetype
index=web sourcetype=apache:access error timeout

# Impact: 50-1000x improvement depending on deployment size
```

### 2. Narrow Time Range

```spl
# BAD — default "All time"
index=web status=500

# GOOD — specific time range
index=web status=500 earliest=-1h latest=now

# Impact: Linear improvement proportional to time reduction
```

### 3. Avoid Leading Wildcards

```spl
# BAD — can't use tsidx prefix matching
index=web *error*

# GOOD — leading term without wildcard
index=web error

# ACCEPTABLE — trailing wildcard (uses prefix matching)
index=web fail*

# Impact: 10-100x for leading wildcards vs specific terms
```

### 4. Use tstats for Indexed Fields

```spl
# BAD — reads raw events just to count by host
index=web | stats count by host

# GOOD — reads only tsidx metadata
| tstats count where index=web by host

# Impact: 10-100x faster, especially on large datasets
```

### 5. Use fields Command Early

```spl
# BAD — extracts all fields from every event
index=web status=500
| stats count by host, uri

# GOOD — limit field extraction to only what's needed
index=web status=500
| fields host, uri, status
| stats count by host, uri

# Impact: 2-5x improvement on high-cardinality sourcetypes
```

### 6. Filter Before Aggregating

```spl
# BAD — aggregate everything then filter
index=web
| stats count by host, status
| where status >= 500

# GOOD — filter first, then aggregate
index=web status>=500
| stats count by host

# Impact: Proportional to the filter selectivity
```

### 7. Replace join with stats

```spl
# BAD — expensive join
index=web status=500
| join clientip [search index=auth | dedup clientip | fields clientip, user]

# GOOD — use stats to combine
(index=web status=500) OR (index=auth)
| stats values(user) AS user, count(eval(index="web" AND status>=500)) AS errors by clientip
| where errors > 0

# Impact: 5-50x depending on dataset size
```

### 8. Replace transaction with stats

```spl
# BAD — expensive transaction
index=web
| transaction session_id maxspan=30m

# GOOD — stats-based alternative
index=web
| stats min(_time) AS start, max(_time) AS end, count AS events, values(uri) AS pages by session_id
| eval duration = end - start

# Impact: 5-20x faster, lower memory usage
```

### 9. Use Summary Indexing for Recurring Expensive Searches

```spl
# BAD — runs this 500GB search every time the dashboard loads
index=web earliest=-30d
| stats count, avg(response_time) AS avg_rt by host, uri

# GOOD — pre-compute daily and query the summary
# Scheduled search (runs once daily):
index=web earliest=-1d@d latest=@d
| stats count, avg(response_time) AS avg_rt by host, uri
| collect index=summary marker="report_name=daily_web_perf"

# Dashboard query (reads small summary):
index=summary report_name="daily_web_perf" earliest=-30d
| stats sum(count) AS count, avg(avg_rt) AS avg_rt by host, uri

# Impact: 100-1000x depending on original search scope
```

### 10. Use Base Searches in Dashboards

```spl
# BAD — each panel runs its own full search (5 panels = 5 full scans)

# GOOD — one base search, multiple post-process searches
# Base: index=web | stats count, avg(response_time) AS avg_rt by host, status
# Panel 1 post-process: | where status >= 500
# Panel 2 post-process: | stats sum(count) AS total
# Panel 3 post-process: | stats avg(avg_rt) AS overall_avg

# Impact: N panels = 1 search instead of N searches
```

---

## 14.4 Index-Time Optimization

### Indexed Fields

Creating indexed fields writes additional terms to the tsidx, making searches on those fields as fast as searching for keywords.

```ini
# props.conf
[my_sourcetype]
INDEXED_EXTRACTION = json

# Or selectively:
TRANSFORMS-index_status = index_status_field

# transforms.conf
[index_status_field]
REGEX = status=(?P<status>\d+)
FORMAT = status::$1
WRITE_META = true
```

**Trade-offs:**

| Benefit | Cost |
|---------|------|
| Extremely fast search on indexed field | Increases index size (5-15% per field) |
| Works with tstats | Must re-index data if extraction changes |
| Eliminates search-time extraction cost | Must decide at ingest time what to index |

**When to create indexed fields:**
- Fields searched extremely frequently across large time ranges
- High-cardinality fields used in Bloom filter lookups
- Fields used in data model accelerations

### Bucket Tuning

```ini
# indexes.conf
[my_index]
maxDataSize = auto_high_volume    # Larger hot buckets for high-volume indexes (10GB vs default 750MB)
maxHotBuckets = 10                # More concurrent hot buckets for parallel ingestion
```

---

## 14.5 SmartStore Tuning

```ini
# server.conf
[cachemanager]
max_cache_size = 500000          # MB — local cache size
eviction_policy = lru            # Least Recently Used
eviction_padding = 5120          # MB — buffer before eviction kicks in
max_concurrent_downloads = 8     # Parallel downloads from S3
max_concurrent_uploads = 8       # Parallel uploads to S3

# indexes.conf (per index)
[my_index]
hotlist_recency_secs = 86400           # Keep last 24h in local cache
hotlist_bloom_filter_recency_hours = 720  # Keep Bloom filters for 30 days locally
```

---

## 14.6 Forwarder Optimization

```ini
# outputs.conf
[tcpout]
defaultGroup = indexers
forceTimebasedAutoLB = true      # Switch indexers based on time, not data volume
autoLBFrequency = 30             # Seconds between auto-LB switches

[tcpout:indexers]
server = idx1:9997, idx2:9997, idx3:9997
useACK = true                    # Wait for indexer acknowledgment (ensures no data loss)
maxQueueSize = 500KB             # Per-forwarder queue size (increase for bursty sources)

# server.conf (on forwarder)
[general]
parallelIngestionPipelines = 2   # Process multiple pipelines concurrently (default: 1)
```

---

## 14.7 Indexer Optimization

```ini
# server.conf
[general]
parallelIngestionPipelines = 2   # 2 is recommended for high-volume indexers

# indexes.conf
[default]
maxHotBuckets = 10               # Increase for high-volume indexes
maxDataSize = auto_high_volume   # 10GB hot buckets instead of 750MB
```

---

## 14.8 Search Head Optimization

```ini
# limits.conf
[search]
max_searches_per_cpu = 1         # Concurrent searches per CPU core
base_max_searches = 6            # Baseline concurrent searches
max_rt_search_multiplier = 1     # Real-time searches allowed
max_mem_usage_mb = 4096          # Per-search memory limit

[scheduler]
max_searches_perc = 50           # Max % of search capacity for scheduled searches
auto_summary_perc = 50           # Max % of scheduler capacity for summary indexing
priority_runtime_factor = 10     # Higher = more priority to fast searches
priority_skipped_factor = 1      # Higher = more priority to previously skipped searches

# savedsearches.conf (per search)
[My Expensive Report]
schedule_priority = higher       # default, higher, highest
dispatch.ttl = 3600              # Keep results for 1 hour
```

---

## 14.9 Workload Management

Workload Management (Splunk 8.1+) allows you to allocate compute resources to different types of searches.

```ini
# workload_pools.conf
[pool:high_priority]
cpu_weight = 50
mem_weight = 50
category = search

[pool:standard]
cpu_weight = 30
mem_weight = 30
category = search

[pool:low_priority]
cpu_weight = 10
mem_weight = 10
category = search

[pool:ingest]
cpu_weight = 10
mem_weight = 10
category = ingest

# workload_rules.conf
[rule:soc_searches]
predicate = role=soc_analyst
workload_pool = high_priority

[rule:scheduled_reports]
predicate = search_type=scheduled AND NOT app=SplunkEnterpriseSecuritySuite
workload_pool = standard

[rule:adhoc_searches]
predicate = search_type=adhoc
workload_pool = low_priority
```

---

## 14.10 Common Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| `index=* error` | Scans every index | Specify `index=web` |
| `* \| stats count` | Full scan of default index | Add search terms |
| `\| join` for enrichment | Expensive, limited to 50K rows | Use lookups or eventstats |
| `\| transaction` for counts | High memory, slow | Use stats with min/max _time |
| Leading wildcards `*error*` | Cannot use tsidx | Use `error` or `error*` |
| No `\| fields` command | Extracts all fields | Add `\| fields` early |
| `earliest=-30d` on dashboard load | Massive search on every page view | Use summary indexing |
| Real-time searches on dashboards | Continuous resource consumption | Use `earliest=-5m` with auto-refresh |
| Unscoped subsearch | Subsearch scans everything | Add index/sourcetype/time to subsearch |
| Dashboard with 20+ panels, each with own search | 20 concurrent searches per page load | Use base + post-process pattern |

---

*Next: [Part 15 — Integration Patterns](15-integration-patterns.md)*
