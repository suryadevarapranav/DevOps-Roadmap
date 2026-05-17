# Part 12: Splunk Cloud and Migration

---

## 12.1 Splunk Cloud Platform Overview

Splunk Cloud Platform is the SaaS version of Splunk Enterprise. Splunk manages the infrastructure (indexers, search heads, cluster management) while customers manage data onboarding, content creation, and user management.

### Shared Responsibility Model

| Area | Splunk Manages | Customer Manages |
|------|---------------|-----------------|
| **Infrastructure** | Servers, OS, storage, networking | — |
| **Splunk Software** | Upgrades, patches, maintenance | — |
| **Scaling** | Indexer scaling, SH scaling | Request scaling via support |
| **Backups** | Index data backup, config backup | — |
| **Security** | Platform security, encryption at rest/transit | User access, RBAC, data classification |
| **Data** | Storage, retention enforcement | Onboarding, sourcetypes, parsing |
| **Content** | — | Dashboards, alerts, searches, apps |
| **Apps** | ES/ITSI (if licensed) | Custom apps (via AppInspect) |
| **Forwarders** | — | Deployment, configuration, management |

---

## 12.2 Classic vs Victoria Experience

| Feature | Classic Experience | Victoria Experience |
|---------|-------------------|-------------------|
| **Architecture** | Traditional Splunk on cloud VMs | Kubernetes-native, containerized |
| **Scaling** | Manual (via support tickets) | More elastic, auto-scaling capabilities |
| **Maintenance** | Scheduled maintenance windows | Rolling updates, less downtime |
| **Self-Service** | Limited | More capabilities via ACS |
| **Feature Parity** | Older, more tested | Newer, evolving feature set |
| **Deployment Region** | AWS (primarily) | AWS, GCP |

---

## 12.3 Admin Config Service (ACS)

ACS is the REST API for managing Splunk Cloud configurations that would normally require SSH access (which customers don't have in Cloud).

### Common ACS Operations

```bash
# List indexes
curl -X GET "https://<stack>.splunkcloud.com:8089/services/admin/indexes" \
  -H "Authorization: Bearer <token>"

# Create an index
curl -X POST "https://<stack>.splunkcloud.com:8089/services/admin/indexes" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my_new_index",
    "maxTotalDataSizeMB": 500000,
    "frozenTimePeriodInSecs": 7776000
  }'

# Manage HEC tokens
curl -X POST "https://<stack>.splunkcloud.com:8089/services/data/inputs/http" \
  -H "Authorization: Bearer <token>" \
  -d "name=my_hec_token&index=my_index&sourcetype=my_sourcetype"

# Install a private app
curl -X POST "https://<stack>.splunkcloud.com:8089/services/apps/local" \
  -H "Authorization: Bearer <token>" \
  -F "appfile=@my_app.tar.gz"
```

### What ACS Can and Can't Do

| Can Do | Cannot Do |
|--------|-----------|
| Create/modify indexes | Modify server.conf directly |
| Manage HEC tokens | Access filesystem |
| Install vetted apps | Run arbitrary scripts |
| Configure outputs | Modify authentication.conf directly |
| Manage saved searches | Deploy custom binaries |
| Configure SAML/SSO | Modify web.conf extensively |

---

## 12.4 Data Ingestion to Splunk Cloud

### Pattern 1: Universal Forwarders Direct to Cloud

```
On-Prem UFs → (TCP:9997 over TLS) → Splunk Cloud Indexers
```

```ini
# outputs.conf on forwarders
[tcpout]
defaultGroup = splunkcloud

[tcpout:splunkcloud]
server = inputs1.<stack>.splunkcloud.com:9997,inputs2.<stack>.splunkcloud.com:9997
sslCertPath = $SPLUNK_HOME/etc/auth/splunkcloud/cert.pem
sslRootCAPath = $SPLUNK_HOME/etc/auth/splunkcloud/cacert.pem
sslPassword = <encrypted_password>
sslVerifyServerCert = true
```

### Pattern 2: HEC for Applications and Cloud Services

```
Applications → HTTPS POST → https://<stack>.splunkcloud.com:8088/services/collector
```

### Pattern 3: Cloud-to-Cloud via Inputs Data Manager (IDM)

```
AWS CloudWatch ─┐
Azure Event Hub ─┤──→ Splunk Cloud IDM → Indexers
GCP Pub/Sub ────┘
```

IDM (Inputs Data Manager) is a managed service within Splunk Cloud for collecting data from cloud providers without needing on-prem infrastructure.

---

## 12.5 Migration from On-Premises to Splunk Cloud

### Phase 1: Assessment

**Data inventory:**
```spl
# Inventory of all indexes, sizes, sourcetypes
| rest /services/data/indexes
| table title, currentDBSizeMB, totalEventCount, maxTotalDataSizeMB, frozenTimePeriodInSecs
| sort -currentDBSizeMB

# Sourcetype inventory with volume
| tstats count as events, sum(bytes) as bytes where index=* by index, sourcetype
| eval gb = round(bytes/1024/1024/1024, 2)
| sort -gb
```

**App audit:**
```spl
| rest /services/apps/local
| table title, version, label, visible, disabled, eai:acl.sharing
| sort title
```

**Configuration audit:**
```bash
# Export all custom configurations
splunk btool props list --debug | grep -v "system/default" > custom_props.txt
splunk btool transforms list --debug | grep -v "system/default" > custom_transforms.txt
splunk btool savedsearches list --debug | grep -v "system/default" > custom_searches.txt
```

### Phase 2: Configuration Migration

**What changes for Cloud:**

| On-Prem Config | Cloud Equivalent |
|---------------|-----------------|
| `indexes.conf` (local) | ACS API or support ticket |
| `server.conf` (clustering) | Managed by Splunk |
| `inputs.conf` (file monitor) | Same (on forwarders) |
| `outputs.conf` (forwarders) | Update to point to Cloud |
| `authentication.conf` | SAML via ACS or UI |
| `authorize.conf` | Same (via UI or ACS) |
| Custom apps | Must pass AppInspect |
| Heavy Forwarder configs | Keep HFs on-prem as aggregators |

### Phase 3: App Vetting (AppInspect)

All apps installed on Splunk Cloud must pass AppInspect validation:

```bash
# Run AppInspect locally
splunk-appinspect inspect my_app.tar.gz --mode precert

# Common failures:
# - Writing to filesystem outside of $SPLUNK_HOME/var/
# - Using commands not allowed in Cloud (e.g., collect without proper permissions)
# - Custom Python scripts that import banned modules
# - Custom REST handlers with security issues
```

### Phase 4: Historical Data Migration

**Option A: Selective re-ingestion** (recommended for most cases)
- Replay critical historical data through forwarders or HEC.
- Only migrate data that's actively searched.

**Option B: Restore from backup**
- Work with Splunk support to restore frozen buckets.
- Limited to specific retention windows.

**Option C: Parallel running**
- Run both on-prem and Cloud simultaneously.
- Forwarders dual-ship to both environments.
- Gradually shift search workload to Cloud.

### Phase 5: Forwarder Cutover

```ini
# Phase 1: Dual-ship (send to both)
[tcpout]
defaultGroup = onprem_indexers, cloud_indexers

[tcpout:onprem_indexers]
server = idx1.internal:9997, idx2.internal:9997

[tcpout:cloud_indexers]
server = inputs1.<stack>.splunkcloud.com:9997
sslCertPath = ...

# Phase 2: Cloud primary, on-prem secondary
[tcpout]
defaultGroup = cloud_indexers

# Phase 3: Cloud only (remove on-prem)
[tcpout]
defaultGroup = cloud_indexers
```

### Phase 6: Validation

```spl
# Compare event counts between on-prem and Cloud
# On-prem:
| tstats count where index=web by sourcetype _time span=1h

# Cloud (same query):
| tstats count where index=web by sourcetype _time span=1h

# Compare and ensure counts match within tolerance
```

---

## 12.6 Migration Checklist

```
Pre-Migration:
□ Complete data source inventory (all indexes, sourcetypes, volumes)
□ Complete app inventory (all apps, versions, custom vs Splunkbase)
□ Complete configuration audit (all custom .conf files)
□ Identify apps needing AppInspect remediation
□ Determine historical data migration strategy
□ Plan network connectivity (VPN, PrivateLink, IP allowlisting)
□ Determine authentication migration (SAML/SSO configuration)
□ Size the Cloud deployment (ingestion GB/day, retention periods)
□ Budget approval (Cloud licensing)

Migration Execution:
□ Create Cloud indexes matching on-prem
□ Configure SAML/SSO authentication
□ Migrate roles and permissions
□ Install and configure apps (pass AppInspect)
□ Migrate knowledge objects (dashboards, saved searches, lookups)
□ Configure forwarder outputs for Cloud
□ Migrate HEC endpoints to Cloud
□ Validate data parsing and field extraction
□ Validate dashboards and saved searches
□ Migrate scheduled searches and alerts
□ Configure monitoring and health checks

Post-Migration:
□ Validate data completeness (event counts, latency)
□ Validate search performance
□ User acceptance testing
□ Decommission on-prem Splunk (after parallel run period)
□ Update documentation and runbooks
□ Close migration project
```

---

## 12.7 Hybrid Deployment Patterns

### Federated Search (Cloud + On-Prem)

```
Splunk Cloud (Search Head) ──federated search──→ On-Prem Indexers
          │
          └──→ Cloud Indexers (local search)
```

Federated search allows Cloud search heads to query on-prem data without ingesting it into Cloud. Useful for:
- Data that can't leave premises (regulatory)
- Very high-volume, low-value data not worth Cloud licensing
- Transition period during migration

---

## 12.8 Splunk Cloud Limitations

| Limitation | Workaround |
|-----------|-----------|
| No SSH access | Use ACS API, Splunk Web UI |
| No custom scripted inputs on Cloud | Run scripts on HFs, forward results |
| No Heavy Forwarders in Cloud | Keep HFs on-prem or use IDM |
| App must pass AppInspect | Remediate apps before install |
| Limited admin commands | Use ACS API |
| Can't modify system-level configs directly | Submit support tickets for edge cases |
| Maintenance windows (Classic) | Plan around scheduled windows |

---

*Next: [Part 13 — Administration and Operations](13-administration-and-operations.md)*
