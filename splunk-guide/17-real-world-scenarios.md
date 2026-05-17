# Part 17: Real-World Scenarios and Interview-Ready Knowledge

---

## 17.1 Architecture Decision Scenarios

### Scenario 1: "We're ingesting 2TB/day and search performance is degrading"

**Diagnosis approach:** First, identify whether the bottleneck is on the indexing tier or the search tier. Check the Monitoring Console: are indexer CPUs saturated? Is the indexing queue consistently full (disk I/O bottleneck)? Are searches being skipped due to scheduler overload? Check the search job inspector on slow searches — are they scanning too many events (poor lispy), or is the transforming phase slow (expensive SPL)?

**Likely causes and fixes:**
1. **Too few indexers**: At 2TB/day with RF=3, you need 20-30 indexers minimum. Calculate: 2TB × 1.5 storage ratio × 3 RF = 9TB/day storage growth. With 12 indexers, each handles ~167GB/day ingestion and serves search — that's heavy.
2. **Dense searches**: Users running `index=* error` instead of scoped queries. Implement workload management to limit ad-hoc search impact. Enforce `index=` and `sourcetype=` in search macros.
3. **Data model acceleration lag**: If ES or ITSI data models can't keep up, searches fall back to raw data. Check acceleration status, ensure enough headroom.
4. **SmartStore cache thrashing**: If cold data searches constantly miss cache, add local cache capacity or implement summary indexing for common historical queries.

**Recommendation**: Add indexers to achieve <100GB/day per indexer, implement workload management, run a search optimization campaign targeting the top 20 most expensive searches, and implement summary indexing for recurring dashboard queries.

---

### Scenario 2: "We need to migrate from on-prem to Splunk Cloud with zero data loss"

**Approach**: A zero-data-loss migration requires a parallel-running architecture with validation.

**Phase 1 (Weeks 1-4)**: Assessment — inventory all data sources, apps, configurations, custom content. Run AppInspect on all apps. Identify blockers (custom scripted inputs, unsupported apps, Heavy Forwarder dependencies).

**Phase 2 (Weeks 5-8)**: Build Cloud environment — create indexes, configure SAML/SSO, install vetted apps, migrate knowledge objects (dashboards, saved searches, lookups, macros).

**Phase 3 (Weeks 9-12)**: Dual-ship — configure forwarders to send to both on-prem and Cloud simultaneously. This is the zero-data-loss mechanism: both environments receive the same data. Validate by comparing event counts hourly between environments.

**Phase 4 (Weeks 13-16)**: Validation and cutover — verify data completeness, search equivalence, dashboard functionality. Gradually shift users to Cloud. Once validated, remove on-prem from forwarder outputs.

**Historical data**: Decide what historical data is needed. Options: selective re-ingestion of critical data via replay tools, or accept that historical data stays on-prem with a read-only search head for archive access.

---

### Scenario 3: "Our SOC is drowning in alerts — how do we reduce alert fatigue?"

**Root cause analysis**: Alert fatigue almost always stems from a detection strategy based on discrete alerts rather than risk aggregation. With 500 correlation searches each generating 10+ alerts per day, analysts face 5,000+ daily alerts.

**Solution — Risk-Based Alerting (RBA):**

1. Convert existing correlation searches from generating notable events to generating risk events. Each search assigns a `risk_score` to a `risk_object` (user, host, IP).
2. Create a single "Risk Notable" correlation search that fires when an object's aggregate risk score exceeds a threshold (e.g., 100) from 3+ different sources.
3. This typically reduces alert volume by 80-95% while increasing fidelity.

**Additional measures:**
- Implement per-field throttling on remaining alert-based searches.
- Create an alert effectiveness dashboard tracking true positive rates per rule.
- Disable or tune rules with <10% true positive rate.
- Implement adaptive thresholds that account for time-of-day and day-of-week patterns.
- Deploy SOAR to automate enrichment and triage for the highest-volume remaining alerts.

---

### Scenario 4: "We want to monitor 50 microservices running on Kubernetes"

**Architecture**: Deploy the Splunk OpenTelemetry Collector as a DaemonSet (one per node) for logs and metrics, plus a Deployment for cluster-level objects.

**Telemetry strategy:**
- **Logs**: OTel Collector reads container stdout/stderr from `/var/log/containers/`, enriches with Kubernetes metadata (pod, namespace, deployment, labels), forwards to Splunk via HEC.
- **Metrics**: OTel Collector scrapes Prometheus endpoints from each service + kube-state-metrics + cadvisor. Sends to Splunk Observability Cloud (Infrastructure Monitoring).
- **Traces**: Instrument services with OpenTelemetry SDKs (auto-instrumentation where possible). Traces go to Splunk APM for distributed tracing, service maps, and RED metrics.

**Splunk configuration:**
- Create indexes per namespace or per service tier (e.g., `k8s_prod_frontend`, `k8s_prod_backend`).
- Use CIM-compliant sourcetypes.
- Deploy ITSI with service modeling: each microservice is an ITSI service with KPIs for latency, error rate, and throughput.

---

### Scenario 5: "Our Splunk license costs are growing 40% YoY — how do we control costs?"

**Immediate wins (Week 1-2):**
1. **License usage audit**: Identify top 10 indexes by volume. Often 2-3 sources account for 60%+ of ingestion.
2. **Ingest Actions**: Filter verbose/debug logs before they count against license. Route health checks and heartbeats to null queue.
3. **Sourcetype audit**: Find mis-configured sourcetypes with excessive line merging or duplication.

**Medium-term (Month 1-2):**
4. **Metrics Store**: Convert numeric time-series data from event indexes to the metrics store — 90%+ storage reduction for that data.
5. **SmartStore**: Move warm/cold storage to S3 to reduce expensive local storage.
6. **Summary Indexing**: Pre-aggregate data for common queries; allows shorter retention on raw data.

**Strategic (Quarter 1-2):**
7. **Federated Search**: For low-value, high-volume data, store in S3/data lake and query via federated search.
8. **Infrastructure licensing**: If data volume is high but CPU usage is moderate, investigate switching from volume-based to infrastructure-based licensing.
9. **Workload pricing (Cloud)**: Decouple ingest from search costs; ingest more but search selectively.
10. **Governance**: Establish a data onboarding approval process with cost attribution per team.

---

### Scenario 6: "We need to build a multi-region DR architecture"

**Architecture**: Multi-site indexer cluster with site-aware replication.

```ini
site_replication_factor = origin:2,site1:1,site2:1,total:3
site_search_factor = origin:1,site1:1,site2:1,total:2
```

**Components per site:**
- 3+ indexers (peers)
- 3+ search heads (SHC members spanning both sites, or separate SHCs per site)
- Forwarders pointing to local indexers (site-affinity)

**Failure modes:**
- Single indexer failure: Cluster Manager triggers bucket fixup; RF maintained.
- Entire site failure: Other site has SF=1 copies; all data remains searchable. RPO=0 (data is replicated before acknowledgment). RTO depends on search head failover (minutes with load balancer).

**Cluster Manager HA**: Deploy a standby CM with manual failover. Automated CM failover is not natively supported; use monitoring + runbook for fast manual promotion.

---

## 17.2 Troubleshooting Walkthroughs

### Walkthrough 1: "Indexer cluster shows red — peer is down"

```bash
# Step 1: Check cluster status
splunk show cluster-status --verbose
# Look for: peers with status "Down" or "Detained"

# Step 2: Check the down peer
splunk status  # On the affected indexer
# If splunkd is not running, check splunkd.log for errors
tail -100 $SPLUNK_HOME/var/log/splunk/splunkd.log

# Step 3: Common causes
# - Disk full: df -h $SPLUNK_DB
# - OOM kill: dmesg | grep -i "oom\|killed"
# - Certificate expiry: check SSL cert dates
# - Network partition: ping cluster manager from peer

# Step 4: If peer restarted, watch bucket fixup
splunk show cluster-status --verbose
# Monitor until all fixup tasks complete
```

### Walkthrough 2: "Forwarders showing high queue utilization"

```spl
# Step 1: Identify which forwarders have high queues
index=_internal source=*metrics.log group=queue name=tcpout_*
| eval fill_pct = round(current_size/max_size*100, 2)
| where fill_pct > 80
| stats latest(fill_pct) AS queue_pct by host
| sort -queue_pct

# Step 2: Check if indexers are reachable
index=_internal host=<forwarder_host> source=*splunkd.log component=TcpOutputProc
| head 50

# Step 3: Common causes:
# - Indexer down or overloaded
# - Network bandwidth saturated
# - SSL certificate issues (check for handshake errors)
# - Indexer acknowledgment timeouts (useACK=true with slow indexers)

# Step 4: Fix
# - If network: increase autoLBFrequency, add indexers
# - If indexer: check indexer health, restart if needed
# - If persistent: increase maxQueueSize on forwarder
```

### Walkthrough 3: "Dashboard loading times over 30 seconds"

```spl
# Step 1: Identify the slow searches in the dashboard
index=_audit action=search info=completed savedsearch_name="*dashboard_name*"
| table _time, user, savedsearch_name, total_run_time, scan_count, event_count
| sort -total_run_time

# Step 2: Open the slowest search in Job Inspector
# Look at: command.search.rawdata (too much data read?)
#          command.search.kv (expensive field extraction?)
#          scanCount vs resultCount (poor filter efficiency?)

# Step 3: Common fixes:
# - Add index=, sourcetype= to searches missing them
# - Narrow time range
# - Use base search + post-process pattern
# - Replace raw event searches with tstats where possible
# - Add | fields early to reduce field extraction
# - Use summary indexing for expensive historical queries
# - Replace join with lookup or eventstats
```

---

## 17.3 Architect Interview Questions

### Q: "Explain how a Splunk search executes across a distributed environment"

**Answer**: When a user submits a search on a search head, the SPL is parsed and split into two parts: the streaming/filtering portion and the reporting/aggregation portion. The search head sends the streaming portion (along with the knowledge bundle containing field extractions, lookups, and transforms) to all search peer indexers. Each indexer first checks Bloom filters to skip irrelevant buckets, then reads the tsidx (inverted index) to find matching events, decompresses only those events from the rawdata journal, applies search-time field extraction and filters, and performs partial aggregation (the "map" phase). Partial results are sent back to the search head, which merges them and performs the final aggregation (the "reduce" phase) — for example, combining partial stats counts from each indexer into a final result. The results are stored in the dispatch directory and rendered to the user.

### Q: "How does SmartStore work and what are the trade-offs?"

**Answer**: SmartStore decouples compute from storage by using remote object storage (S3, Azure Blob, GCS) for warm and cold bucket storage. Hot buckets remain on local fast storage (SSD/NVMe). When a hot bucket rolls to warm, it's uploaded to the remote store and a copy is kept in a local cache managed by the Cache Manager. When a search needs data not in the local cache, the indexer downloads the required buckets from remote storage on demand. The Cache Manager uses an LRU eviction policy to manage the local cache within configured size limits.

**Trade-offs**: SmartStore dramatically reduces local storage requirements and cost (paying S3 rates instead of SSD rates). However, searches against non-cached data experience higher latency (5-50x slower for cache misses). It also introduces a dependency on network connectivity to the remote store and requires careful cache sizing to maintain acceptable performance for common search patterns.

### Q: "How would you optimize a slow-running Splunk search?"

**Answer**: I follow a systematic approach. First, I open the Search Job Inspector to identify which phase is consuming the most time. If `command.search.rawdata` is high, the search is reading too many events — I'd add more specific terms, narrow the time range, or use `tstats` instead. If `command.search.kv` is high, search-time field extraction is expensive — I'd add `| fields` early to limit which fields are extracted. If `scanCount` is vastly higher than `resultCount`, the search lacks selectivity — I'd add indexed fields (index, sourcetype, host) or specific keywords that Bloom filters and tsidx can leverage. I'd also check for anti-patterns: leading wildcards, unnecessary joins, transactions that could be replaced with stats, and subsearches that scan too broadly. For recurring dashboard searches, I'd implement summary indexing or report acceleration.

### Q: "Explain Risk-Based Alerting in Splunk ES"

**Answer**: Risk-Based Alerting inverts the traditional SIEM detection model. Instead of each correlation search directly creating an alert (which causes alert fatigue), each search assigns a risk score to an entity (user, host, IP) and writes it to the risk index. Scores accumulate over time. A single "Risk Notable" correlation search monitors aggregate risk scores and creates an alert only when an entity crosses a threshold from multiple distinct detection sources. For example, a single failed login assigns 10 risk points, but combined with port scanning (+30), unusual data transfer (+40), and off-hours access (+20), the entity hits 100 points from 4 different sources — triggering one high-fidelity alert instead of four low-fidelity ones. This typically reduces alert volume by 80-95% while catching multi-stage attacks that individual detections would miss.

### Q: "How do you handle multi-tenancy in Splunk?"

**Answer**: Multi-tenancy requires isolation at three layers. First, **data isolation** via dedicated indexes per tenant — each team's data goes to tenant-specific indexes (e.g., `teamA_web`, `teamB_web`). Second, **access isolation** via RBAC — custom roles restrict `srchIndexesAllowed` to only the tenant's indexes, and `srchFilter` provides an additional search-time filter to prevent data leakage. Third, **content isolation** via apps — each tenant gets a dedicated app with scoped knowledge objects (dashboards, saved searches, macros) where `metadata/default.meta` controls sharing permissions. For shared infrastructure, I'd use a centralized operations team for administration while teams self-serve within their app and index boundaries.

---

## 17.4 SPL Cheat Sheet — By Task

### Counting and Aggregating

```spl
| stats count by field                          # Count per group
| stats dc(user) AS unique_users                # Distinct count
| stats sum(bytes) AS total by host             # Sum per group
| stats avg(rt) AS avg, perc95(rt) AS p95       # Average and percentile
| timechart span=1h count by status             # Time series by field
| top limit=10 uri                              # Most common values
| rare limit=10 user                            # Least common values
```

### Filtering

```spl
index=web status>=500                           # Field comparison
index=web host=web* status!=200                 # Wildcard, not equal
| where cidrmatch("10.0.0.0/8", src)           # CIDR match
| where like(uri, "/api/%")                     # Pattern match (in where)
| where isnotnull(error_code)                   # Field exists
| regex _raw="pattern"                          # Regex filter
| dedup host                                    # Remove duplicates
| head 100                                      # Limit results
```

### Field Manipulation

```spl
| eval new_field = old_field * 2                # Create/modify field
| eval gb = round(bytes/1024/1024/1024, 2)     # Calculate
| eval category = if(status>=500,"err","ok")   # Conditional
| eval category = case(s>=500,"err",s>=400,"warn",1=1,"ok")  # Multi-case
| rex "user=(?P<username>\w+)"                  # Extract with regex
| rename old_name AS new_name                   # Rename
| fields host, status, uri                      # Keep only these fields
| fields - _raw, linecount                      # Remove these fields
| table _time, host, status                     # Display as table
```

### Enrichment

```spl
| lookup my_lookup field1 OUTPUT field2         # Lookup enrichment
| inputlookup my_file.csv                       # Read lookup as results
| outputlookup my_file.csv                      # Write results to lookup
| lookup geo_ip ip AS src OUTPUT country, city  # Geo enrichment
```

### Time

```spl
earliest=-24h latest=now                        # Relative time
earliest=-1d@d latest=@d                        # Last full day
| eval hour = strftime(_time, "%H")             # Extract hour
| eval age_min = round((now()-_time)/60, 1)    # Minutes since event
| timechart span=5m count                       # 5-minute buckets
| bin _time span=1h                             # Bin events by hour
```

### Advanced Patterns

```spl
| tstats count where index=web by host          # Fast indexed query
| eventstats avg(rt) AS avg_rt by host          # Add stats to each event
| streamstats window=5 avg(count) AS ma         # Moving average
| transaction user maxspan=30m                   # Group into transactions
| map search="search index=auth src=$ip$"       # Dynamic subsearch
| foreach *_bytes [eval <<MATCHSTR>>_mb = '<<FIELD>>'/1024/1024]  # Iterate fields
| collect index=summary marker="name=my_rpt"    # Write to summary index
```

---

## 17.5 .conf File Quick Reference

| File | Purpose | Key Settings |
|------|---------|-------------|
| `inputs.conf` | Data inputs | `[monitor://]`, `[tcp://]`, `[udp://]`, `[http]`, `[WinEventLog://]` |
| `outputs.conf` | Forwarding | `[tcpout]`, `server=`, `autoLBFrequency`, `useACK` |
| `props.conf` | Parsing and extraction | `TIME_FORMAT`, `LINE_BREAKER`, `SHOULD_LINEMERGE`, `TRANSFORMS-`, `EXTRACT-`, `LOOKUP-` |
| `transforms.conf` | Transforms and routing | `REGEX`, `FORMAT`, `DEST_KEY`, `WRITE_META`, `LOOKUP-` |
| `indexes.conf` | Index definitions | `homePath`, `coldPath`, `maxTotalDataSizeMB`, `frozenTimePeriodInSecs` |
| `server.conf` | Server settings | `[clustering]`, `[sslConfig]`, `[general]`, `site=` |
| `authorize.conf` | Roles and capabilities | `[role_*]`, `srchIndexesAllowed`, `srchFilter`, `importRoles` |
| `authentication.conf` | Auth settings | `authType`, `[SAML]`, `[LDAP]` |
| `savedsearches.conf` | Saved searches/alerts | `search=`, `cron_schedule`, `alert_type`, `action.*` |
| `macros.conf` | Search macros | `definition=`, `args=`, `iseval=` |
| `limits.conf` | System limits | `max_searches_per_cpu`, `maxout`, `maxtime` |
| `web.conf` | Web UI settings | `enableSplunkWebSSL`, `serverCert`, `privKeyPath` |
| `distsearch.conf` | Distributed search | `[distributedSearch]`, `servers=` |
| `serverclass.conf` | Deployment server | `[serverClass:*]`, `whitelist.*`, `blacklist.*` |
| `collections.conf` | KV Store collections | `[collection_name]`, `field.*` |
| `datamodels.conf` | Data model acceleration | `acceleration=`, `acceleration.earliest_time=` |

---

## 17.6 CLI Commands Quick Reference

```bash
# Service management
splunk start / stop / restart / status

# Cluster commands
splunk show cluster-status --verbose
splunk show cluster-bundle-status
splunk list cluster-peers
splunk apply cluster-bundle
splunk enable maintenance-mode / disable maintenance-mode

# SHC commands
splunk show shcluster-status --verbose
splunk list shcluster-members
splunk bootstrap shcluster-captain -servers_list "..."
splunk apply shcluster-bundle -target https://deployer:8089

# Configuration
splunk btool <conf> list --debug
splunk btool check

# License
splunk list licenser-pools
splunk list licenser-stacks

# User management
splunk list user
splunk add user <name> -role <role> -password <pass>
splunk edit user <name> -role <new_role>

# Index management
splunk list index
splunk clean eventdata -index <name>

# KV Store
splunk backup kvstore
splunk restore kvstore -archiveName <name>
```

---

## 17.7 Acronym Glossary

| Acronym | Full Name |
|---------|-----------|
| **SPL** | Search Processing Language |
| **SH** | Search Head |
| **SHC** | Search Head Cluster |
| **IDX** | Indexer |
| **UF** | Universal Forwarder |
| **HF** | Heavy Forwarder |
| **DS** | Deployment Server |
| **CM** | Cluster Manager (formerly Master Node) |
| **LM** | License Manager |
| **MC** | Monitoring Console |
| **HEC** | HTTP Event Collector |
| **ES** | Enterprise Security |
| **ITSI** | IT Service Intelligence |
| **SOAR** | Security Orchestration, Automation, and Response |
| **CIM** | Common Information Model |
| **TA** | Technology Add-on |
| **RF** | Replication Factor |
| **SF** | Search Factor |
| **RBA** | Risk-Based Alerting |
| **KPI** | Key Performance Indicator |
| **IOC** | Indicator of Compromise |
| **tsidx** | Time-Series Index |
| **MTTD** | Mean Time to Detect |
| **MTTR** | Mean Time to Respond |
| **ACS** | Admin Config Service |
| **IDM** | Inputs Data Manager |
| **OTel** | OpenTelemetry |
| **APM** | Application Performance Monitoring |
| **RUM** | Real User Monitoring |
| **XDR** | Extended Detection and Response |
| **RBAC** | Role-Based Access Control |
| **SmartStore** | Remote storage architecture for indexers |
| **BOTSv**** | Boss of the SOC (CTF dataset) |
| **LLP** | Log-Linear Prediction (algorithm) |

---

*End of Splunk Knowledge Base. Return to [Index](00-index.md).*
