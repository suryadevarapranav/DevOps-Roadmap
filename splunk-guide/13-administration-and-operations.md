# Part 13: Administration and Operations

---

## 13.1 User and Role Management

### Built-in Roles

| Role | Capabilities | Use Case |
|------|-------------|----------|
| `admin` | Full access, all capabilities | System administrators |
| `sc_admin` | Splunk Cloud admin (Cloud only) | Cloud administrators |
| `power` | Schedule searches, create alerts, share objects | Power users, analysts |
| `user` | Run searches, create personal dashboards | Regular users |
| `can_delete` | Delete events via `| delete` command | Data management |
| `splunk-system-role` | Internal system role | System processes |

### Custom Role Configuration

```ini
# authorize.conf
[role_soc_analyst]
importRoles = user
srchIndexesAllowed = main;web;auth;network;ids;wineventlog;notable
srchIndexesDefault = main;web;auth
srchFilter = (index=web OR index=auth OR index=network OR index=ids)
srchMaxTime = 3600
srchDiskQuota = 5000
srchJobsQuota = 10
cumulativeSrchJobsQuota = 50
rtSrchJobsQuota = 3
cumulativeRTSrchJobsQuota = 10
srchTimeWin = -90d

[role_soc_manager]
importRoles = soc_analyst;power
srchIndexesAllowed = main;web;auth;network;ids;wineventlog;notable;risk;_audit
srchMaxTime = 7200
srchDiskQuota = 10000
srchJobsQuota = 20

[role_data_admin]
importRoles = power
srchIndexesAllowed = *
srchMaxTime = 0
```

### Key Capabilities

| Capability | Description |
|-----------|-------------|
| `admin_all_objects` | Access all objects regardless of sharing |
| `edit_search_head_clustering` | Manage SHC settings |
| `edit_indexer_cluster` | Manage indexer cluster |
| `schedule_search` | Schedule saved searches |
| `accelerate_datamodel` | Accelerate data models |
| `list_inputs` | View data inputs |
| `edit_monitor` | Create/modify file monitor inputs |
| `output_file` | Write search results to files |
| `rest_apps_management` | Install/manage apps |
| `delete_by_keyword` | Use the `| delete` command |
| `rtsearch` | Run real-time searches |
| `accelerate_search` | Use report acceleration |
| `change_own_password` | Change own password |
| `edit_roles` | Edit roles and capabilities |

---

## 13.2 Authentication

### SAML Configuration (SSO)

```ini
# authentication.conf
[authentication]
authType = SAML
authSettings = okta_saml

[okta_saml]
idpSSOUrl = https://company.okta.com/app/splunk/exk123/sso/saml
idpCertPath = /opt/splunk/etc/auth/idp_cert.pem
idpSLOUrl = https://company.okta.com/app/splunk/exk123/slo/saml
entityId = splunk-enterprise
signedAuthnRequest = true
attributeAlias.role = Role
attributeAlias.realName = displayName
attributeAlias.mail = email
defaultRoleIfMissing = user
signatureAlgorithm = RSA-SHA256
```

### LDAP Configuration

```ini
# authentication.conf
[authentication]
authType = LDAP
authSettings = company_ldap

[company_ldap]
host = ldap.example.com
port = 636
SSLEnabled = 1
bindDN = CN=splunk-service,OU=Service Accounts,DC=example,DC=com
bindDNpassword = <encrypted>
userBaseDN = OU=Users,DC=example,DC=com
userBaseFilter = (objectClass=user)
userNameAttribute = sAMAccountName
realNameAttribute = displayName
emailAttribute = mail
groupBaseDN = OU=Groups,DC=example,DC=com
groupBaseFilter = (objectClass=group)
groupNameAttribute = cn
groupMemberAttribute = member
nestedGroups = true
```

---

## 13.3 License Management

### License Types

| Type | Description |
|------|-------------|
| **Enterprise** | Full-featured, volume-based (GB/day) |
| **Enterprise Trial** | 60-day trial, 500 MB/day |
| **Free** | 500 MB/day, no auth, no alerting, no distributed search |
| **Dev/Test** | Discounted, non-production use only |
| **Infrastructure** | Based on vCPU cores instead of data volume |

### License Monitoring

```spl
# Daily license usage
index=_internal source=*license_usage.log type=Usage
| eval gb = b/1024/1024/1024
| timechart span=1d sum(gb) AS daily_gb
| eval daily_gb = round(daily_gb, 2)

# License usage by index
index=_internal source=*license_usage.log type=Usage
| stats sum(b) AS bytes by idx
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb | head 20

# License usage by sourcetype
index=_internal source=*license_usage.log type=Usage
| stats sum(b) AS bytes by st
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb | head 20

# License usage by host (top consumers)
index=_internal source=*license_usage.log type=Usage
| stats sum(b) AS bytes by h
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb | head 20

# License violation check
index=_internal source=*license_usage.log type=RolloverSummary
| eval gb = b/1024/1024/1024
| eval status = if(gb > stacksz/1024/1024/1024, "VIOLATION", "OK")
| table _time, gb, status
```

### License Violation Rules

- Splunk operates on a **rolling 30-day window**.
- A **warning** occurs when daily usage exceeds the licensed amount.
- A **violation** occurs when you have **5 or more warnings** in a 30-day rolling window.
- On violation: search functionality is **not disabled** (this changed in v6.x+), but a persistent warning banner appears and support may be contacted.

---

## 13.4 Index Management

### Creating Indexes

```ini
# indexes.conf
[web]
homePath = $SPLUNK_DB/web/db
coldPath = $SPLUNK_DB/web/colddb
thawedPath = $SPLUNK_DB/web/thaweddb
maxTotalDataSizeMB = 500000
frozenTimePeriodInSecs = 7776000
maxDataSize = auto
maxHotBuckets = 10
maxWarmDBCount = 300
maxMemoryMB = 5
enableOnlineBucketRepair = true

[auth]
homePath = $SPLUNK_DB/auth/db
coldPath = $SPLUNK_DB/auth/colddb
thawedPath = $SPLUNK_DB/auth/thaweddb
maxTotalDataSizeMB = 200000
frozenTimePeriodInSecs = 31536000

# Volume-based retention
[volume:hot_warm]
path = /opt/splunk/var/lib/splunk
maxVolumeDataSizeMB = 2000000

[volume:cold]
path = /data/splunk/cold
maxVolumeDataSizeMB = 10000000
```

### Retention Policy Reference

| Regulation | Minimum Retention |
|-----------|-------------------|
| PCI-DSS | 1 year (3 months online) |
| HIPAA | 6 years |
| SOX | 7 years |
| GDPR | Varies (minimize) |
| FISMA | 3 years |
| General ops logs | 90 days |
| Security logs | 1 year |

---

## 13.5 Troubleshooting Methodology

### Queue Blocking Diagnosis

```spl
# Check all queue fill levels
index=_internal source=*metrics.log group=queue
| eval fill_perc = round(current_size / max_size * 100, 2)
| timechart span=1m max(fill_perc) by name

# If indexQueue is full → disk I/O bottleneck
# If parsingQueue is full → complex parsing rules
# If typingQueue is full → too many event types or transforms
# If tcpin_queue is full → network or receiving bottleneck
```

### Missing Data Diagnosis

```spl
# Step 1: Is data arriving at indexer?
index=_internal source=*metrics.log group=tcpin_connections
| stats latest(connectionType) latest(version) by hostname
| sort hostname

# Step 2: Is data being indexed?
index=_internal source=*metrics.log group=per_index_thruput
| timechart span=5m sum(kb) by series

# Step 3: Check for parsing errors
index=_internal source=*splunkd.log component=DateParser log_level=WARN
| stats count by data_source, log_level

# Step 4: Check for timestamp extraction issues
index=my_index sourcetype=my_sourcetype
| eval lag = _indextime - _time
| where lag > 86400 OR lag < -86400
| stats count, avg(lag) by sourcetype
```

### Search Performance Diagnosis

```spl
# Find slow searches
index=_audit action=search info=completed
| where total_run_time > 300
| table _time, user, savedsearch_name, total_run_time, event_count, scan_count
| sort -total_run_time

# Search concurrency
index=_internal source=*metrics.log group=search_concurrency
| timechart span=5m max(active_hist_searches) AS historical, max(active_rt_searches) AS realtime

# Skipped searches (scheduler overload)
index=_internal source=*scheduler.log status=skipped
| stats count by savedsearch_name, reason
| sort -count
```

### Forwarder Troubleshooting

```spl
# Forwarders not reporting
| tstats latest(_time) AS last_seen where index=_internal by host
| eval hours_ago = round((now() - last_seen) / 3600, 1)
| where hours_ago > 1
| sort -hours_ago

# Forwarder connection errors
index=_internal source=*splunkd.log component=TcpOutputProc
  (log_level=ERROR OR log_level=WARN)
| stats count by host, message
| sort -count
```

---

## 13.6 btool — Configuration Debugging

```bash
# Show effective configuration for a specific stanza
splunk btool props list apache:access --debug
# Output shows which file each setting comes from

# Check for configuration errors
splunk btool check

# Show all inputs
splunk btool inputs list --debug

# Show merged server.conf
splunk btool server list --debug

# Show a specific setting
splunk btool limits list [search] --debug | grep max_searches_per_cpu
```

---

## 13.7 SSL/TLS Configuration

### Web UI (HTTPS)

```ini
# web.conf
[settings]
enableSplunkWebSSL = true
privKeyPath = /opt/splunk/etc/auth/certs/server.key
serverCert = /opt/splunk/etc/auth/certs/server.pem
sslVersions = tls1.2
cipherSuite = TLSv1.2:!eNULL:!aNULL
```

### Inter-Forwarder Communication

```ini
# server.conf (on indexers)
[sslConfig]
sslRootCAPath = /opt/splunk/etc/auth/certs/ca.pem
serverCert = /opt/splunk/etc/auth/certs/server.pem
sslPassword = <encrypted>
requireClientCert = true
sslVersions = tls1.2

# inputs.conf (on indexers)
[splunktcp-ssl://9997]
disabled = false

[SSL]
serverCert = /opt/splunk/etc/auth/certs/server.pem
sslPassword = <encrypted>
requireClientCert = true
sslVersions = tls1.2
```

---

## 13.8 Health Check Commands

```bash
# Cluster status
splunk show cluster-status --verbose
splunk show cluster-bundle-status
splunk list cluster-peers

# Search head cluster status
splunk show shcluster-status --verbose
splunk list shcluster-members

# License status
splunk list licenser-pools
splunk list licenser-stacks

# General health
splunk status
splunk show splunkd-port
splunk display listen
```

---

## 13.9 Backup and Disaster Recovery

### What to Back Up

| Component | What | How Often |
|-----------|------|-----------|
| `$SPLUNK_HOME/etc/` | All configurations | Daily |
| KV Store | KV store collections | Daily |
| Lookup files | CSV lookups | Daily |
| Index data (hot/warm) | For DR, rely on clustering | Continuous (via RF) |
| Scheduled search configs | `savedsearches.conf` | Daily (with etc/) |

### KV Store Backup

```bash
# Backup KV store
splunk backup kvstore -archiveName kv_backup_$(date +%Y%m%d)

# Restore KV store
splunk restore kvstore -archiveName kv_backup_20240510
```

---

## 13.10 Upgrade Planning

### Pre-Upgrade Checklist

```
□ Review release notes for breaking changes
□ Check app compatibility matrix
□ Back up $SPLUNK_HOME/etc/
□ Back up KV store
□ Test upgrade in non-production environment
□ Plan maintenance window
□ Communicate to users
□ Document rollback procedure
```

### Cluster Upgrade Order

```
1. Cluster Manager (first — coordinates the upgrade)
2. Search Heads / SHC members (rolling upgrade)
3. Indexer Peers (rolling upgrade — CM manages this)
4. Universal Forwarders (via deployment server)
5. Heavy Forwarders
6. Monitoring Console (last)
```

### Rolling Upgrade for Indexer Cluster

```bash
# On Cluster Manager — enable maintenance mode
splunk enable maintenance-mode

# Upgrade each peer one at a time
# On each peer:
splunk stop
# (install new version)
splunk start

# After all peers upgraded, disable maintenance mode
splunk disable maintenance-mode
```

---

*Next: [Part 14 — Performance and Optimization](14-performance-and-optimization.md)*
