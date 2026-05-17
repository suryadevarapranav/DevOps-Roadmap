# Part 16: Enterprise Patterns and Governance

---

## 16.1 Multi-Tenancy Patterns

### Index-Based Isolation

Each team/tenant gets dedicated indexes with RBAC controlling access.

```ini
# indexes.conf
[teamA_web]
homePath = $SPLUNK_DB/teamA_web/db
coldPath = $SPLUNK_DB/teamA_web/colddb
thawedPath = $SPLUNK_DB/teamA_web/thaweddb

[teamB_web]
homePath = $SPLUNK_DB/teamB_web/db
coldPath = $SPLUNK_DB/teamB_web/colddb
thawedPath = $SPLUNK_DB/teamB_web/thaweddb

# authorize.conf
[role_teamA]
importRoles = user
srchIndexesAllowed = teamA_web;teamA_app;teamA_infra
srchIndexesDefault = teamA_web
srchFilter = index=teamA_*

[role_teamB]
importRoles = user
srchIndexesAllowed = teamB_web;teamB_app;teamB_infra
srchIndexesDefault = teamB_web
srchFilter = index=teamB_*
```

### App-Based Isolation

Each team gets a dedicated app with scoped knowledge objects.

```
$SPLUNK_HOME/etc/apps/
├── teamA_app/
│   ├── default/
│   │   ├── savedsearches.conf
│   │   └── data/ui/views/  (dashboards)
│   └── metadata/
│       └── default.meta     (sharing=app, read=role_teamA)
├── teamB_app/
│   └── ...
└── shared_content/
    └── ...                  (shared lookups, macros)
```

---

## 16.2 Data Governance

### Data Classification

| Tier | Description | Examples | Splunk Treatment |
|------|-------------|----------|-----------------|
| **Tier 1 — Critical** | Security, compliance, audit | Auth logs, firewall, IDS | Long retention, full indexing, ES integration |
| **Tier 2 — Important** | Operational monitoring | Web access, app logs, infrastructure | Medium retention, standard indexing |
| **Tier 3 — Useful** | Debugging, development | Debug logs, trace logs | Short retention, possible filtering |
| **Tier 4 — Low Value** | Verbose/noisy | Heartbeats, health checks, verbose debug | Filter or route to null queue, or don't ingest |

### Data Masking at Ingest

```ini
# props.conf — mask sensitive data before indexing
[pci:transactions]
SEDCMD-mask_cc = s/\b(\d{4})\d{8}(\d{4})\b/\1XXXXXXXX\2/g
SEDCMD-mask_ssn = s/\b\d{3}-\d{2}-\d{4}\b/XXX-XX-XXXX/g
SEDCMD-mask_password = s/password=[^\s&]*/password=XXXXX/g

# transforms.conf — more complex masking with routing
[mask_email]
REGEX = ([A-Za-z0-9._%+-]+)@([A-Za-z0-9.-]+\.[A-Z|a-z]{2,})
FORMAT = [REDACTED]@$2
DEST_KEY = _raw
```

### Data Quality Monitoring

```spl
# Monitor for missing data sources (dead-man check)
| tstats latest(_time) AS last_event where index=* by index, sourcetype, host
| eval hours_since = round((now() - last_event) / 3600, 1)
| where hours_since > 2
| sort -hours_since

# Monitor for parsing errors
index=_internal source=*splunkd.log log_level=WARN
  (component=LineBreakingProcessor OR component=DateParser OR component=AggregatorMiningProcessor)
| stats count by component, data_source
| where count > 100

# Monitor timestamp extraction accuracy
index=* earliest=-1h
| eval lag = abs(_indextime - _time)
| where lag > 86400
| stats count by index, sourcetype
| sort -count

# Monitor license usage trends
index=_internal source=*license_usage.log type=Usage
| timechart span=1d sum(b) AS bytes by idx
| eval gb = round(bytes/1024/1024/1024, 2)
```

---

## 16.3 Naming Conventions

### Index Naming

```
Pattern: <org>_<environment>_<datatype>
Examples:
  acme_prod_firewall
  acme_prod_webaccess
  acme_dev_application
  acme_prod_wineventlog
  acme_prod_notable      (ES notable events)
  acme_summary           (summary index)
```

### Sourcetype Naming

```
Pattern: <vendor>:<product>:<type>
Examples:
  pan:traffic             (Palo Alto Networks firewall traffic)
  cisco:asa               (Cisco ASA)
  aws:cloudtrail          (AWS CloudTrail)
  linux:syslog            (Linux syslog)
  iis:access              (Microsoft IIS access logs)
  custom:myapp:api        (Custom application API logs)
```

### Saved Search / Alert Naming

```
Pattern: <Type> - <Domain> - <Description>
Examples:
  Alert - Security - Brute Force Detected
  Alert - Network - Large Outbound Transfer
  Report - Operations - Daily Error Summary
  Report - Compliance - PCI Access Review
  Lookup - Assets - CMDB Asset Refresh
```

---

## 16.4 Change Management

### Configuration as Code

```
Git Repository Structure:
├── apps/
│   ├── org_base_config/
│   │   └── local/
│   │       ├── inputs.conf
│   │       └── outputs.conf
│   ├── org_web_monitoring/
│   │   └── default/
│   │       ├── savedsearches.conf
│   │       ├── macros.conf
│   │       └── data/ui/views/
│   │           └── web_dashboard.xml
│   └── org_security_detections/
│       └── default/
│           ├── savedsearches.conf
│           └── transforms.conf
├── deployment-apps/        (for deployment server)
├── manager-apps/           (for cluster manager)
├── shcluster-apps/         (for SHC deployer)
└── README.md
```

### CI/CD Pipeline for Splunk

```
Developer → Git Push → CI Pipeline → Validation → Deploy
                           │
                    ┌──────┼──────────────────┐
                    ▼      ▼                  ▼
              AppInspect  btool check    SPL syntax check
              (cloud)     (config valid)  (search validation)
                    │      │                  │
                    └──────┼──────────────────┘
                           ▼
                    Deploy to staging → Test → Deploy to production
                    (deployment server / deployer / cluster manager)
```

---

## 16.5 Capacity Planning and Growth

### Forecasting Data Growth

```spl
# License usage trend with linear projection
index=_internal source=*license_usage.log type=Usage
| timechart span=1d sum(b) AS bytes
| eval gb = bytes/1024/1024/1024
| predict gb as predicted_gb algorithm=LLP future_timespan=90
| eval predicted_gb = round(predicted_gb, 0)
```

### Scaling Decision Matrix

| Signal | Action |
|--------|--------|
| Indexer CPU > 80% sustained | Add indexers or increase core count |
| Indexer I/O wait > 20% | Upgrade to faster storage (NVMe) |
| Search queue consistently full | Add search heads |
| License usage > 80% of entitlement | Negotiate license increase or optimize ingestion |
| Scheduled search skip ratio > 10% | Add search heads or optimize schedules |
| SmartStore cache hit ratio < 70% | Increase local cache size |
| Forwarder queue fill > 80% | Add indexers or increase network bandwidth |

---

## 16.6 Cost Optimization Strategies

| Strategy | Savings | Effort | Risk |
|----------|---------|--------|------|
| **Ingest Actions (filter/route/mask)** | 10-30% license reduction | Low | Low |
| **Summary Indexing** | Dashboard performance + reduced ad-hoc load | Medium | Low |
| **SmartStore** | 50-70% storage cost reduction | Medium | Medium |
| **Data tiering (hot/warm/cold)** | 30-50% storage cost | Low | Low |
| **Federated Search** | Avoid indexing low-value data | Medium | Medium |
| **Metrics Store** | 90%+ savings vs event indexing for metrics | Medium | Low |
| **Source-side filtering** | Variable | High (forwarder-by-forwarder) | Medium |

---

## 16.7 Operational Maturity Model

| Level | Name | Characteristics |
|-------|------|----------------|
| **1** | **Collection** | Basic log collection, ad-hoc searching, no standards |
| **2** | **Monitoring** | Dashboards, basic alerts, some sourcetype standards |
| **3** | **Analytics** | Data models, CIM compliance, correlation searches, ES deployment |
| **4** | **Automation** | SOAR playbooks, automated response, risk-based alerting, ITSI |
| **5** | **Intelligence** | Predictive analytics, ML-driven detection, business analytics, full observability |

### Moving Up the Maturity Ladder

**Level 1 → 2:**
- Establish naming conventions and index strategy.
- Build operational dashboards for top 5 use cases.
- Set up basic alerting for critical systems.

**Level 2 → 3:**
- Deploy CIM add-ons, map data to data models.
- Accelerate data models for key security and IT domains.
- Deploy Splunk ES, build initial correlation searches.
- Establish data onboarding process and governance.

**Level 3 → 4:**
- Deploy Splunk SOAR, build playbooks for top 10 alert types.
- Implement Risk-Based Alerting to reduce alert fatigue.
- Deploy ITSI for service-level monitoring.
- Automate common SOC and IT Ops responses.

**Level 4 → 5:**
- Implement ML Toolkit for anomaly detection.
- Build predictive models for capacity planning and failure prediction.
- Extend Splunk to business analytics use cases.
- Full observability stack: Splunk + APM + RUM + Synthetics.

---

## 16.8 Center of Excellence (CoE) Model

### Roles

| Role | Responsibility |
|------|---------------|
| **CoE Lead** | Strategy, roadmap, stakeholder management |
| **Splunk Architect** | Architecture design, capacity planning, standards |
| **Content Developer** | Dashboards, alerts, searches, apps |
| **Data Onboarding Engineer** | Source onboarding, parsing, CIM mapping |
| **Operations Engineer** | Infrastructure management, upgrades, monitoring |
| **Security Content Developer** | ES detections, SOAR playbooks, threat intel |

### Governance Board

- Meets monthly to review: new data onboarding requests, capacity projections, cost, incidents, strategic initiatives.
- Approves: new indexes, new apps, architecture changes, license expansions.

---

## 16.9 Compliance and Audit

### Splunk Audit Logging

```spl
# Who searched what?
index=_audit action=search info=completed
| table _time, user, search, total_run_time, event_count
| sort -_time

# Configuration changes
index=_audit action=edit_*
| table _time, user, action, object, reason
| sort -_time

# Login/logout activity
index=_audit action=login OR action=logout
| table _time, user, action, info, src
| sort -_time

# Knowledge object changes
index=_audit action=save* OR action=delete*
| table _time, user, action, object_type, object
| sort -_time
```

### Access Review Query

```spl
# Which roles access which indexes
| rest /services/authorization/roles
| mvexpand srchIndexesAllowed
| table title, srchIndexesAllowed, imported_roles, capabilities
| rename title AS role
```

---

*Next: [Part 17 — Real-World Scenarios](17-real-world-scenarios.md)*
