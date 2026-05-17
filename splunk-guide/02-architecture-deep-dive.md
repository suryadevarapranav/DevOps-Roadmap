# Part 2: Architecture Deep Dive

---

## 2.1 Core Components Overview

A Splunk deployment consists of several specialized component roles. In small environments, a single instance may run multiple roles. In enterprise deployments, each role runs on dedicated infrastructure.

### Component Role Summary

| Component | Role | Key Processes | Default Ports |
|-----------|------|--------------|---------------|
| **Search Head (SH)** | Serves the UI, runs searches, distributes search requests to indexers | splunkd, splunkweb | 8000 (web), 8089 (mgmt) |
| **Indexer (IDX)** | Receives, parses, indexes, and stores data; responds to search requests from SH | splunkd | 9997 (receiving), 8089 (mgmt) |
| **Universal Forwarder (UF)** | Lightweight agent that collects and forwards data to indexers | splunkd | 8089 (mgmt) |
| **Heavy Forwarder (HF)** | Full Splunk instance that can parse, filter, route data before forwarding | splunkd | 8089 (mgmt), 9997 (optional receiving) |
| **Deployment Server (DS)** | Centrally manages configurations and apps for forwarders | splunkd | 8089 (mgmt) |
| **Cluster Manager (CM)** | Manages indexer cluster operations (formerly called Master Node / Cluster Master) | splunkd | 8089 (mgmt) |
| **License Manager (LM)** | Tracks and enforces license usage across all instances | splunkd | 8089 (mgmt) |
| **Monitoring Console (MC)** | Provides health monitoring dashboards for the entire Splunk deployment | splunkd, splunkweb | 8000 (web), 8089 (mgmt) |
| **Deployer** | Distributes apps and configurations to search head cluster members | splunkd | 8089 (mgmt) |
| **SHC Members** | Search heads running in a cluster with replicated configurations | splunkd, splunkweb | 8000 (web), 8089 (mgmt), 8181 (replication) |

### Architecture Diagram (Textual)

```
                    ┌─────────────────────┐
                    │   Load Balancer      │
                    │  (HTTP/HTTPS:443)    │
                    └─────────┬───────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
        ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐
        │ Search     │  │ Search     │  │ Search     │
        │ Head 1     │  │ Head 2     │  │ Head 3     │
        │ (Captain)  │  │ (Member)   │  │ (Member)   │
        └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
              │               │               │
              └───────────────┼───────────────┘
                              │  Distributed Search (9997/8089)
              ┌───────────────┼───────────────┐
              │               │               │
        ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐
        │ Indexer 1  │  │ Indexer 2  │  │ Indexer 3  │
        │            │  │            │  │            │
        └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
              │               │               │
              └───────────────┼───────────────┘
                              │  Data Receiving (9997)
              ┌───────────────┼───────────────┐
              │               │               │
        ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐
        │ UF / HF   │  │ UF / HF   │  │ HEC       │
        │ (Servers)  │  │ (Network) │  │ (Apps)    │
        └───────────┘  └───────────┘  └───────────┘

  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │ Cluster      │  │ License      │  │ Deployment   │
  │ Manager      │  │ Manager      │  │ Server       │
  └──────────────┘  └──────────────┘  └──────────────┘
  ┌──────────────┐  ┌──────────────┐
  │ Deployer     │  │ Monitoring   │
  │ (for SHC)    │  │ Console      │
  └──────────────┘  └──────────────┘
```

---

## 2.2 The Indexing Pipeline — In Extreme Detail

When data enters Splunk, it passes through a multi-stage pipeline with dozens of processors. Understanding this pipeline is critical for troubleshooting data onboarding issues.

### Pipeline Phases

```
 Data Source → INPUT Phase → PARSING Phase → INDEXING Phase → Disk
              (splunkd)     (splunkd)        (splunkd)
```

### Phase 1: Input Phase

The input phase is responsible for acquiring raw data from sources.

**Processors in the Input Phase:**

1. **Monitor Processor** (`MonitorProcessor`): Reads files from the filesystem, tracks read position via `fishbucket` (a checkpoint database stored in `$SPLUNK_HOME/var/lib/splunk/fishbucket/`).
   - Uses CRC (Cyclic Redundancy Check) of the first 256 bytes to identify files (configurable via `crcSalt` in `inputs.conf`).
   - Tracks `seekAddress` (byte offset) for each file to resume reading after restart.

2. **Network Input Processor**: Handles TCP (port 9997 from forwarders, or custom ports), UDP (syslog), and SSL/TLS connections.

3. **Scripted Input Processor**: Executes scripts on a schedule and captures stdout.

4. **HTTP Event Collector (HEC) Processor**: Receives events via HTTP/HTTPS POST on port 8088.

5. **Windows Input Processors**: WinEventLog, WMI, PerfMon, Active Directory, Registry.

**What happens in the input phase:**
- Raw data is read into memory as byte streams.
- Basic metadata is assigned: `source`, `host`, `sourcetype` (if configured in `inputs.conf`).
- Data is placed in the **parsing queue** (`parsingQueue`).

### Phase 2: Parsing Phase

The parsing phase breaks raw data into individual events and annotates them. This is the most complex phase.

**Processors in order of execution:**

1. **UTF-8 Encoder** (`Utf8Processor`):
   - Converts data to UTF-8 encoding.
   - Handles character set detection and conversion.
   - Configurable via `CHARSET` in `props.conf`.

2. **Line Breaker** (`LineBreakingProcessor`):
   - Splits the raw byte stream into individual lines.
   - Controlled by `LINE_BREAKER` regex in `props.conf` (default: `([\r\n]+)`).
   - `SHOULD_LINEMERGE` determines if lines should be merged into multi-line events (default: `true`).
   - `BREAK_ONLY_BEFORE_DATE` (default: `true`) — only break before lines that start with a timestamp.
   - `BREAK_ONLY_BEFORE` — regex; only break before lines matching this pattern.
   - `MUST_BREAK_AFTER` — regex; always break after lines matching this pattern.
   - `MAX_EVENTS_PER_BLOCK` — limits events per block for memory management.

3. **Line Merger** (`LineMergeProcessor`):
   - Combines multiple lines into single events when `SHOULD_LINEMERGE = true`.
   - Uses `BREAK_ONLY_BEFORE_DATE`, `BREAK_ONLY_BEFORE`, `MUST_BREAK_AFTER` to determine merge boundaries.
   - `MAX_EVENTS` (default: 256) — maximum lines to merge into one event.
   - `TRUNCATE` (default: 10000 bytes) — maximum event size.

4. **Header Processor**:
   - Processes structured data headers (e.g., CSV headers).

5. **Timestamp Processor** (`TimestampProcessor`):
   - Extracts the `_time` field from each event.
   - Controlled by `props.conf` settings:
     - `TIME_FORMAT` — strptime format string (e.g., `%Y-%m-%d %H:%M:%S`).
     - `TIME_PREFIX` — regex to find the string before the timestamp.
     - `MAX_TIMESTAMP_LOOKAHEAD` — how many characters to scan for a timestamp (default: 128).
     - `TZ` — timezone assignment if not present in the event.
     - `DATETIME_CONFIG` — path to datetime.xml or `NONE` to disable.
   - If no timestamp is found, the event gets the `_time` of the previous event, or the current system time.

6. **Regex Replacement Processor** (`RegexReplacementProcessor`):
   - Applies `SEDCMD` transformations from `props.conf`.
   - Used for data masking (e.g., masking credit card numbers or SSNs at parse time).
   - Example: `SEDCMD-mask_ssn = s/\d{3}-\d{2}-\d{4}/XXX-XX-XXXX/g`

7. **Annotation Processor** (`AnnotationProcessor`):
   - Adds metadata fields: `index`, `source`, `host`, `sourcetype`, `_time`.
   - Applies transforms from `transforms.conf` (via `TRANSFORMS-*` in `props.conf`).
   - Handles index-time field extraction (`WRITE_META = true`).
   - Routes events to specific indexes based on `transforms.conf` rules.

8. **Typing Processor** (`TypingProcessor`):
   - Assigns event types based on `eventtypes.conf`.
   - Evaluates `eventtype` definitions (saved search strings that categorize events).

**After parsing**, events are placed in the **indexing queue** (`indexQueue`).

### Phase 3: Indexing Phase

The indexing phase writes events to disk in the index data structures.

**Processors:**

1. **Index Processor** (`IndexProcessor`):
   - Compresses the raw event data and writes it to the **rawdata journal** (`journal.gz`).
   - Builds the **time-series index** (`tsidx` files) — inverted indexes that map search terms to event locations.
   - Updates the **Bloom filter** for each bucket — a probabilistic data structure for fast negative lookups.
   - Manages **bucket lifecycle** (hot → warm → cold → frozen).

### Pipeline Queues and Monitoring

Each phase boundary has a queue. Queue health is critical for diagnosing ingestion bottlenecks.

| Queue | Between | Default Size | Monitor Via |
|-------|---------|-------------|-------------|
| `parsingQueue` | Input → Parsing | 500 events | `index=_internal source=*metrics.log group=queue name=parsingQueue` |
| `typingQueue` | Parsing → Typing | 500 events | Same as above, `name=typingQueue` |
| `indexQueue` | Typing → Indexing | 500 events | Same as above, `name=indexQueue` |

**Critical SPL for queue monitoring:**

```spl
index=_internal source=*metrics.log group=queue
| eval fill_perc = round(current_size / max_size * 100, 2)
| timechart span=1m avg(fill_perc) by name
```

If the `indexQueue` is consistently above 90%, the indexer is bottlenecked on disk I/O. If the `parsingQueue` is full, the parsing phase is bottlenecked (often due to complex SEDCMD or transforms).

---

## 2.3 Index Structure — Buckets, tsidx, and rawdata

### What Is an Index?

An index in Splunk is a **directory structure** on the filesystem that stores events. Each index contains **buckets** at various lifecycle stages.

Default index location: `$SPLUNK_HOME/var/lib/splunk/<index_name>/`

### Bucket Types and Lifecycle

```
HOT → WARM → COLD → FROZEN → (deleted or archived)
```

| Bucket State | Description | Writable? | Searchable? | Location |
|-------------|-------------|-----------|-------------|----------|
| **Hot** | Currently receiving new data | Yes | Yes | `homePath` (fast storage) |
| **Warm** | Rolled from hot; no new data | No | Yes | `homePath` (fast storage) |
| **Cold** | Rolled from warm; older data | No | Yes | `coldPath` (can be slower storage) |
| **Frozen** | Rolled from cold; archived or deleted | No | No (unless thawed) | `frozenTimePeriodInSecs` triggers this |
| **Thawed** | Restored frozen bucket | No | Yes | `thawedPath` |

### Bucket Naming Convention

```
db_<newest_epoch>_<oldest_epoch>_<id>
```

Example: `db_1715300400_1715214000_42` — bucket #42 containing events from epoch 1715214000 to 1715300400.

Hot buckets are prefixed with `hot_v1_` instead of `db_`.

### Inside a Bucket

Each bucket is a directory containing:

```
db_1715300400_1715214000_42/
├── rawdata/
│   ├── journal.gz          # Compressed raw event data
│   └── slicesv2.dat        # Slice metadata for journal
├── Hosts.data              # Bloom filter for host field
├── Sources.data            # Bloom filter for source field
├── SourceTypes.data        # Bloom filter for sourcetype field
├── Strings.data            # Bloom filter for indexed terms
├── 1715300400-1715214000-42.tsidx  # Time-series index file
└── bucket_info.csv         # Bucket metadata
```

### rawdata Journal (journal.gz)

- The **journal.gz** file stores the original raw event data in compressed form.
- Events are stored sequentially, allowing efficient decompression.
- When a search retrieves events, Splunk reads from the journal.gz using byte offsets stored in the tsidx file.
- Compression ratio is typically **10:1 to 15:1** (100 GB of raw data → ~7-10 GB on disk).

### tsidx Files (Time-Series Index)

The tsidx file is an **inverted index** — the core data structure that makes Splunk search fast.

**How it works:**

1. Every event is **tokenized** into terms. Splunk breaks text on the following characters:
   ```
   Space, tab, =, <, >, (, ), [, ], {, }, |, !, ;, ,, ', ", \, /, ?, @, #, $, %, ^, &, *, +, ~, `
   ```
   Example: `2024-05-10 10:30:15 INFO server=web01 status=200 duration=42ms`
   Tokens: `2024`, `05`, `10`, `10`, `30`, `15`, `INFO`, `server`, `web01`, `status`, `200`, `duration`, `42ms`

2. Each unique token gets an entry in the tsidx pointing to the **byte offsets** in journal.gz where events containing that token exist.

3. When you search for `status=200`, Splunk:
   - Looks up `status` and `200` in the tsidx.
   - Finds the intersection of byte offsets (events containing both tokens).
   - Reads only those events from journal.gz.
   - Applies search-time filters to verify the match.

**This is why Splunk searches for specific terms are fast** — it doesn't scan every event; it uses the inverted index to jump directly to matching events.

### Bloom Filters

Each bucket has Bloom filter files (`.data` files) — probabilistic data structures that answer: "Does this bucket **possibly** contain events matching this term?"

- A Bloom filter can tell you with 100% certainty that a term is **NOT** in the bucket.
- A Bloom filter can tell you with high probability (but not 100%) that a term **IS** in the bucket.
- False positive rate is configurable (default ~1%).

**How Splunk uses Bloom filters:**

When a search runs, before opening any tsidx file, Splunk checks the Bloom filter. If the Bloom filter says "no," that entire bucket is skipped. This dramatically reduces I/O for searches with specific terms.

### Bucket Rolling Policies

Buckets roll (transition between states) based on several conditions:

**Hot → Warm rolling triggers:**

| Condition | Setting | Default |
|-----------|---------|---------|
| Bucket size | `maxDataSize` in `indexes.conf` | `auto` (750MB for 64-bit) |
| Number of hot buckets | `maxHotBuckets` in `indexes.conf` | 3 |
| Idle time | `maxHotIdleSecs` in `indexes.conf` | 86400 (24 hours) |
| Splunk restart | Always rolls hot to warm on restart | — |

**Warm → Cold rolling triggers:**

| Condition | Setting | Default |
|-----------|---------|---------|
| Max warm buckets | `maxWarmDBCount` in `indexes.conf` | 300 |
| Home path size limit | `homePath.maxDataSizeMB` | — |

**Cold → Frozen rolling triggers:**

| Condition | Setting | Default |
|-----------|---------|---------|
| Time-based retention | `frozenTimePeriodInSecs` | 188697600 (6 years) |
| Size-based retention | `maxTotalDataSizeMB` | 500000 |
| Cold path size limit | `coldPath.maxDataSizeMB` | — |
| Volume-based retention | `maxVolumeDataSizeMB` (in volumes) | — |

**When a bucket is frozen:**
- By default, it is **deleted** (permanently removed).
- You can set `coldToFrozenDir` to **archive** the bucket (rawdata is preserved, tsidx is stripped).
- You can set `coldToFrozenScript` for custom archive logic.

---

## 2.4 Search Architecture — How a Search Executes

Understanding the search architecture is critical for both optimization and troubleshooting.

### Distributed Search Model

Splunk uses a **map-reduce** model for distributed search:

```
Search Head                    Indexers
┌─────────────┐     ┌──────────────────────────┐
│ User submits │     │  Indexer 1               │
│ search       │────▶│  - Scans local buckets   │
│              │     │  - Filters events        │
│              │     │  - Applies transforming   │
│              │     │    commands (partial)     │
│              │     │  - Returns partial results│
│              │     └──────────┬───────────────┘
│              │                │
│              │     ┌──────────────────────────┐
│              │────▶│  Indexer 2               │
│              │     │  (same as above)         │
│              │     └──────────┬───────────────┘
│              │                │
│ Merges all   │◀───────────────┘
│ partial      │
│ results      │
│              │
│ Applies final│
│ transforming │
│ commands     │
│              │
│ Returns to   │
│ user         │
└─────────────┘
```

### Search Phases (Detailed)

When a user runs a search, it goes through these phases:

**Phase 1: Parse**
- SPL is parsed into a search tree (abstract syntax tree).
- Syntax validation, macro expansion, lookup definitions are resolved.
- The search is split into a **search pipeline** with multiple stages.

**Phase 2: Lispy (Bloom/tsidx Filtering)**
- Before reading any raw data, Splunk converts search terms into a "lispy" expression — a boolean expression used to check Bloom filters and tsidx files.
- Example: search for `error AND host=web01` becomes `(error) AND (host::web01)` in lispy notation.
- This phase determines which buckets to open and which events to read.
- **This is the single most important optimization point.** If your search produces a good lispy expression, only relevant buckets and events are read.

**Phase 3: Rawdata Retrieval**
- For buckets that pass the lispy filter, Splunk reads event data from journal.gz using byte offsets from tsidx.
- This is disk I/O intensive; fewer events read = faster search.

**Phase 4: Event Processing**
- Search-time field extraction is applied (props.conf/transforms.conf).
- `where`, `search`, `regex` filters are applied.
- `eval`, `rex`, `rename` field transformations are applied.

**Phase 5: Transforming (Reporting)**
- Aggregating commands like `stats`, `chart`, `timechart`, `top`, `rare` are applied.
- In distributed search, partial aggregation happens on indexers, final aggregation on the search head.
- This is the reduce phase of map-reduce.

**Phase 6: Output**
- Results are formatted and returned to the user.
- Results are cached in the dispatch directory (`$SPLUNK_HOME/var/run/splunk/dispatch/`).

### Knowledge Bundle Replication

When a search runs in a distributed environment, the search head must ensure that indexers have the correct knowledge objects (field extractions, lookups, transforms, etc.) to process events correctly.

The **knowledge bundle** is a tarball of all apps and configurations from the search head that is replicated to indexers.

```
Search Head → bundles → Indexers
$SPLUNK_HOME/var/run/searchpeers/
```

**Bundle replication settings** (in `distsearch.conf`):

```ini
[replicationSettings]
replicationPolicy = classic        # or mounted_bundles
concerningReplicatedFileSize = 500 # MB, warns if bundle exceeds
```

**Mounted bundles** — for very large bundles (e.g., with large lookup files), you can use shared storage (NFS) instead of replicating the bundle to each indexer.

---

## 2.5 Clustering

### Indexer Clustering

Indexer clustering provides **data replication** (high availability) and **search affinity** (search efficiency).

**Key Concepts:**

| Concept | Description |
|---------|-------------|
| **Replication Factor (RF)** | Number of copies of raw data maintained across the cluster. Default: 3. |
| **Search Factor (SF)** | Number of searchable (tsidx-complete) copies. Default: 2. Must be ≤ RF. |
| **Cluster Manager (CM)** | Orchestrates the cluster; manages bucket fixup, peer membership. |
| **Peer Node** | An indexer that participates in the cluster. |
| **Primary Bucket** | The bucket copy that is searched first. Only one primary per bucket. |

**Replication Factor and Search Factor — What They Really Mean:**

- RF=3 means 3 copies of every bucket's rawdata exist across the cluster.
- SF=2 means 2 of those copies are fully searchable (have complete tsidx files).
- The third copy has rawdata only (can be made searchable if another copy is lost).

**Example with RF=3, SF=2, 4 peers:**

```
Bucket X:
  Peer 1: [Primary, Searchable] — rawdata + tsidx
  Peer 2: [Searchable]          — rawdata + tsidx
  Peer 3: [Non-searchable]      — rawdata only
  Peer 4: (no copy)
```

If Peer 1 goes down:
- Peer 2 becomes primary (still searchable).
- Cluster Manager triggers **bucket fixup** to create a new copy on Peer 4 to restore RF=3.

**Multisite Clustering:**

For disaster recovery across data centers:

```ini
# server.conf on Cluster Manager
[clustering]
mode = manager
multisite = true
available_sites = site1,site2
site_replication_factor = origin:2,total:3
site_search_factor = origin:1,total:2

# server.conf on Peer (site1)
[clustering]
mode = peer
site = site1
```

This ensures:
- `origin:2` — 2 copies in the site where data was originally ingested.
- `total:3` — 3 copies total across all sites.
- Data survives the loss of an entire site.

### Search Head Clustering (SHC)

Search head clustering provides high availability for the search tier.

**Key Concepts:**

| Concept | Description |
|---------|-------------|
| **Captain** | Elected leader that coordinates job scheduling, artifact replication, and cluster operations |
| **Members** | SHC nodes; any member can serve user requests |
| **Deployer** | Distributes apps/configs to SHC members (external to the cluster) |
| **Replication Factor** | Number of copies of search artifacts (default: 3) |
| **Dynamic Captain** | Captain is elected via a Raft-based consensus algorithm |

**What gets replicated across SHC members:**
- Saved searches, dashboards, reports
- Knowledge objects (field extractions, lookups, tags, event types)
- User preferences and settings
- Search job artifacts (results, dispatch directory)

**What does NOT get replicated:**
- Apps pushed by the Deployer (these are deployed directly)
- Local configuration files in `system/local`

---

## 2.6 SmartStore Architecture

SmartStore (introduced in Splunk 7.2) decouples compute and storage by using remote object storage (primarily AWS S3, Azure Blob, or GCP GCS) for warm and cold bucket storage while maintaining a local cache for performance.

### Architecture

```
                    ┌──────────────┐
                    │ Search Head  │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴─────┐ ┌───┴─────┐ ┌───┴─────┐
        │ Indexer 1  │ │ Indexer 2│ │ Indexer 3│
        │ ┌────────┐ │ │         │ │         │
        │ │Local   │ │ │  Local  │ │  Local  │
        │ │Cache   │ │ │  Cache  │ │  Cache  │
        │ └───┬────┘ │ └────┬────┘ └────┬────┘
        └─────┼──────┘      │           │
              │              │           │
              └──────────────┼───────────┘
                             │
                    ┌────────┴────────┐
                    │ Remote Store    │
                    │ (S3/Blob/GCS)   │
                    │                 │
                    │ Warm + Cold     │
                    │ Buckets         │
                    └─────────────────┘
```

### How SmartStore Works

1. **Hot buckets** are always on local storage (SSD/NVMe recommended).
2. When a hot bucket rolls to **warm**, it is **uploaded to remote storage** and a copy is kept in the **local cache**.
3. The **Cache Manager** on each indexer manages local cache eviction based on:
   - Cache size limits (`maxCacheSizeMB`)
   - Age of last access
   - LRU (Least Recently Used) policy
4. When a search needs data from a bucket not in local cache:
   - The indexer **downloads** the bucket from remote storage to local cache.
   - The search proceeds against the local copy.
   - The bucket remains in cache for future searches (until evicted).

### SmartStore Configuration

```ini
# indexes.conf
[volume:remote_store]
storageType = remote
path = s3://my-splunk-bucket/indexes
remote.s3.access_key = <access_key>
remote.s3.secret_key = <secret_key>
remote.s3.endpoint = https://s3.us-east-1.amazonaws.com

[my_index]
remotePath = volume:remote_store/$_index_name
hotlist_recency_secs = 86400
hotlist_bloom_filter_recency_hours = 360

# server.conf
[cachemanager]
max_cache_size = 500000    # MB
eviction_policy = lru
```

### SmartStore Trade-offs

| Advantage | Disadvantage |
|-----------|-------------|
| Dramatically reduces local storage requirements | Search latency increases for non-cached data |
| Elastic storage scaling via cloud object storage | Dependent on network bandwidth to remote storage |
| Lower infrastructure cost | Cold cache searches can be 5-50x slower |
| Simplifies capacity planning for storage | Requires robust network connectivity |

---

## 2.7 The .conf File System

Splunk's entire behavior is controlled by `.conf` files. Understanding configuration precedence is essential for troubleshooting.

### Configuration Directory Hierarchy

```
$SPLUNK_HOME/etc/
├── system/
│   ├── default/          # Splunk's factory defaults (NEVER edit)
│   └── local/            # System-level overrides
├── apps/
│   └── <app_name>/
│       ├── default/      # App's default configuration
│       └── local/        # App-level overrides
├── deployment-apps/      # Managed by deployment server
├── manager-apps/         # Managed by cluster manager
├── shcluster/
│   └── apps/            # Managed by deployer (SHC)
└── users/
    └── <username>/
        └── <app_name>/
            └── local/   # User-level overrides
```

### Configuration Precedence (Highest to Lowest)

For non-global settings (those that are app/user context-aware):

```
1. users/<username>/<app>/local/   (HIGHEST — user overrides)
2. apps/<app>/local/               (app-level overrides)
3. apps/<app>/default/             (app defaults)
4. system/local/                   (system overrides)
5. system/default/                 (LOWEST — factory defaults)
```

For global settings (settings that are not app-scoped, like `inputs.conf`, `outputs.conf`):

```
1. system/local/                   (HIGHEST)
2. apps/<app>/local/
3. apps/<app>/default/
4. system/default/                 (LOWEST)
```

### Using btool for Debugging Configuration

`btool` is the definitive tool for understanding merged configuration state:

```bash
# Show the effective value of all props.conf settings
$SPLUNK_HOME/bin/splunk btool props list --debug

# Show effective settings for a specific sourcetype
$SPLUNK_HOME/bin/splunk btool props list syslog --debug

# Show where a specific setting comes from
$SPLUNK_HOME/bin/splunk btool inputs list monitor:///var/log/syslog --debug

# Check for configuration errors
$SPLUNK_HOME/bin/splunk btool check
```

The `--debug` flag shows which file each setting originates from, making it easy to trace unexpected behavior.

---

## 2.8 Internal Indexes

Splunk maintains several internal indexes for self-monitoring:

| Index | Purpose | Key Data |
|-------|---------|----------|
| `_internal` | Splunk's own operational logs | splunkd.log, metrics.log, scheduler.log, search.log |
| `_audit` | Audit trail of user/system actions | Login/logout, search activity, config changes, capability usage |
| `_introspection` | Resource usage metrics | CPU, memory, disk, queue utilization, per-process stats |
| `_telemetry` | Anonymous usage telemetry (Splunk Inc.) | Feature usage, license info (can be disabled) |
| `_metrics` | Internal metrics (Splunk 8.0+) | High-resolution performance metrics in metrics store format |
| `_configtracker` | Configuration change tracking | Tracks which .conf files changed and when |

### Essential Internal Index Queries

```spl
# Check indexing throughput
index=_internal source=*metrics.log group=per_index_thruput
| timechart span=5m sum(kb) by series

# Check forwarder connectivity
index=_internal source=*metrics.log group=tcpin_connections
| stats latest(connectionType) latest(version) latest(os) latest(arch) by hostname

# Check search performance
index=_audit action=search info=completed
| stats avg(total_run_time) max(total_run_time) count by user savedsearch_name

# Check license usage
index=_internal source=*license_usage.log type=Usage
| timechart span=1d sum(b) AS bytes_used
| eval GB_used = round(bytes_used/1024/1024/1024, 2)

# Monitor queue health
index=_internal source=*metrics.log group=queue
| eval fill_perc = round(current_size / max_size * 100, 2)
| timechart span=1m max(fill_perc) by name
```

---

## 2.9 Deployment Server

The deployment server centrally manages configurations for forwarders (and optionally other Splunk instances).

### Architecture

```
Deployment Server (DS)
├── deployment-apps/
│   ├── app_linux_inputs/        # App for Linux forwarders
│   │   └── local/
│   │       └── inputs.conf
│   ├── app_windows_inputs/      # App for Windows forwarders
│   │   └── local/
│   │       └── inputs.conf
│   ├── app_outputs/             # Common outputs.conf
│   │   └── local/
│   │       └── outputs.conf
│   └── app_base_config/         # Base forwarder settings
│       └── local/
│           └── server.conf
└── serverclass.conf             # Defines which apps go to which clients
```

### serverclass.conf Example

```ini
[global]
restartSplunkd = true

[serverClass:Linux_Servers]
whitelist.0 = linux-*
whitelist.1 = ubuntu-*
blacklist.0 = linux-test-*

[serverClass:Linux_Servers:app:app_linux_inputs]
restartSplunkd = true
stateOnClient = enabled

[serverClass:Linux_Servers:app:app_outputs]
restartSplunkd = true
stateOnClient = enabled

[serverClass:Windows_Servers]
whitelist.0 = win-*
machineTypesFilter = windows-x64

[serverClass:Windows_Servers:app:app_windows_inputs]
restartSplunkd = true
stateOnClient = enabled
```

### Deployment Server Mechanics

- Clients (forwarders) **phone home** to the DS at a regular interval (default: 30 seconds, configurable via `phoneHomeIntervalInSecs` in `deploymentclient.conf`).
- On phone home, the DS evaluates `serverclass.conf` to determine which apps should be deployed to the client.
- If an app has changed, the DS sends the updated app to the client.
- The client can be configured to restart after receiving new apps (`restartSplunkd = true`).

---

*Next: [Part 3 — Deployment Topologies](03-deployment-topologies.md)*
