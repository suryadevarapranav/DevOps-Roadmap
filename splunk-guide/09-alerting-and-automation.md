# Part 9: Alerting and Automation

---

## 9.1 Saved Searches and Scheduling

### savedsearches.conf Configuration

```ini
[High Error Rate Alert]
search = index=web status>=500 | stats count AS errors, count(eval(status<500)) AS ok | eval rate=round(errors/(errors+ok)*100,2) | where rate > 5
dispatch.earliest_time = -15m
dispatch.latest_time = now
cron_schedule = */5 * * * *
enableSched = 1
is_scheduled = 1
schedule_priority = highest
schedule_window = 5
alert.track = 1
alert.severity = 4
alert_type = number of events
alert_comparator = greater than
alert_threshold = 0
alert.suppress = 1
alert.suppress.period = 1h
alert.suppress.fields = host
actions = email, webhook
action.email.to = oncall@example.com
action.email.subject = High Error Rate Detected
action.email.format = html
action.email.inline = true
```

### Cron Schedule Reference

```
┌───────── minute (0-59)
│ ┌───────── hour (0-23)
│ │ ┌───────── day of month (1-31)
│ │ │ ┌───────── month (1-12)
│ │ │ │ ┌───────── day of week (0-6, 0=Sunday)
│ │ │ │ │
* * * * *
```

| Schedule | Cron Expression |
|----------|----------------|
| Every 5 minutes | `*/5 * * * *` |
| Every hour | `0 * * * *` |
| Every day at 6 AM | `0 6 * * *` |
| Every Monday at 9 AM | `0 9 * * 1` |
| First day of month at midnight | `0 0 1 * *` |
| Every 15 minutes during business hours | `*/15 8-17 * * 1-5` |

---

## 9.2 Alert Types

### Per-Result Alert

Triggers **once for each result** returned by the search. Use for high-fidelity, low-volume events.

```ini
[Critical Security Event]
search = index=ids severity=critical | table _time, src, dest, signature, severity
alert_type = always
alert.track = 1
actions = email
action.email.to = soc@example.com
action.email.sendresults = true
```

### Number of Results Alert

Triggers when the result count crosses a threshold.

```ini
[Too Many Failed Logins]
search = index=auth action=login status=failed | stats count by src
alert_type = number of events
alert_comparator = greater than
alert_threshold = 50
```

### Custom Condition Alert

Triggers when a custom SPL condition evaluates to true.

```ini
[Disk Space Warning]
search = index=os sourcetype=df | stats latest(UsePct) AS disk_pct by host, mount | where disk_pct > 85
alert_type = custom
alert_condition = search disk_pct > 85
```

---

## 9.3 Alert Actions

### Email

```ini
action.email = 1
action.email.to = oncall@example.com
action.email.cc = manager@example.com
action.email.from = splunk-alerts@example.com
action.email.subject = Alert: $name$ triggered
action.email.message.alert = The alert "$name$" triggered at $trigger_time$. Results: $results_link$
action.email.format = html
action.email.inline = true
action.email.sendresults = true
action.email.include.results_link = true
action.email.sendpdf = false
action.email.maxresults = 100
```

### Webhook

```ini
action.webhook = 1
action.webhook.param.url = https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXX
```

**Payload sent by Splunk (JSON):**

```json
{
  "result": {
    "_time": "2024-05-10T10:30:15",
    "host": "web01",
    "count": "150",
    ...
  },
  "sid": "scheduler__admin__search__RMD...",
  "results_link": "https://splunk:8000/app/search/...",
  "search_name": "High Error Rate Alert",
  "app": "search",
  "owner": "admin"
}
```

### Log Event

Writes an event to a Splunk index:

```ini
action.logevent = 1
action.logevent.param.index = alerts
action.logevent.param.source = alert:high_error_rate
action.logevent.param.sourcetype = alert_log
action.logevent.param.event = Alert triggered: $name$ at $trigger_time$
```

---

## 9.4 Alert Throttling and Suppression

### Time-Based Suppression

```ini
# Suppress the entire alert for 1 hour after it fires
alert.suppress = 1
alert.suppress.period = 1h
```

### Per-Field Suppression

```ini
# Suppress per host — each host can trigger once per hour
alert.suppress = 1
alert.suppress.period = 1h
alert.suppress.fields = host

# Suppress per host + sourcetype combination
alert.suppress.fields = host, sourcetype
```

### Rolling Window Throttling in SPL

```spl
# Only alert if condition persists for 3 consecutive checks
index=web
| timechart span=5m count(eval(status>=500)) AS errors
| streamstats window=3 avg(errors) AS avg_errors
| where avg_errors > 100
```

---

## 9.5 Common Alerting Patterns

### Threshold-Based Alert

```spl
# Alert when CPU exceeds 95% for any host
index=os sourcetype=cpu
| stats latest(pctUsed) AS cpu_pct by host
| where cpu_pct > 95
```

### Anomaly Detection Alert

```spl
# Alert when current count deviates 3+ standard deviations from baseline
index=web
| timechart span=5m count
| eventstats avg(count) AS baseline_avg, stdev(count) AS baseline_sd
| eval upper_bound = baseline_avg + 3 * baseline_sd
| where count > upper_bound
| eval deviation = round((count - baseline_avg) / baseline_sd, 2)
```

### Dead-Man Alert (Absence of Data)

```spl
# Alert when a host hasn't reported in 15 minutes
| tstats latest(_time) AS last_seen where index=os by host
| eval minutes_ago = round((now() - last_seen) / 60, 1)
| where minutes_ago > 15
| table host, last_seen, minutes_ago
```

### Rate-of-Change Alert

```spl
# Alert when error rate increases by 200% compared to previous hour
index=web status>=500
| timechart span=1h count AS errors
| streamstats window=2 current=true first(errors) AS current, last(errors) AS previous
| where previous > 0 AND current > previous * 3
| eval increase_pct = round((current - previous) / previous * 100, 0)
```

### Correlation Alert

```spl
# Alert when failed login is followed by successful login from different IP
index=auth action=login
| sort user, _time
| streamstats window=2 current=true values(status) AS statuses, values(src) AS sources by user
| where mvcount(statuses) >= 2 AND mvindex(statuses, 0) = "failed" AND mvindex(statuses, 1) = "success"
| where mvcount(mvdedup(sources)) > 1
```

---

## 9.6 Splunk SOAR (Security Orchestration, Automation, and Response)

### Architecture

```
Splunk ES → Notable Events → SOAR → Playbooks → External Systems
                                        │
                                        ├── Firewall (block IP)
                                        ├── EDR (isolate host)
                                        ├── ITSM (create ticket)
                                        ├── Email (notify team)
                                        └── Enrichment (VirusTotal, WHOIS)
```

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Container** | A case/incident in SOAR (maps to a notable event or ticket) |
| **Artifact** | An IOC or data point within a container (IP, hash, URL, etc.) |
| **Playbook** | Automated workflow — sequence of actions, decisions, and prompts |
| **App/Connector** | Integration with an external system (350+ available) |
| **Action** | A specific operation in an app (e.g., "block IP" in firewall app) |
| **Asset** | Configuration for connecting to an external system (credentials, endpoint) |
| **Custom Function** | Reusable Python code for data transformation within playbooks |

### Playbook Example — Phishing Response

```
1. Trigger: ES notable event "Suspicious Email Detected"
2. Enrich:
   - Extract sender domain → WHOIS lookup
   - Extract URLs → VirusTotal scan
   - Extract attachments → Sandbox detonation
3. Decision:
   - IF any indicator is malicious → proceed to containment
   - IF all indicators are clean → close as false positive
4. Contain:
   - Block sender domain in email gateway
   - Block malicious URLs in proxy
   - Quarantine email from all mailboxes
5. Notify:
   - Create ServiceNow incident
   - Notify SOC Slack channel
6. Document:
   - Update SOAR container with findings
   - Close ES notable event
```

### Adaptive Response Framework

Connects Splunk ES to SOAR via adaptive response actions:

```ini
# In ES correlation search, add adaptive response action
action.notable = 1
action.notable.param.severity = high
action.notable.param.rule_title = Brute Force Attack Detected
action.risk = 1
action.risk.param.risk_object_type = system
action.risk.param.risk_object_field = dest
action.risk.param.risk_score = 80
```

---

## 9.7 Integration with External Systems

### PagerDuty

```ini
action.pagerduty = 1
action.pagerduty.param.integration_url = https://events.pagerduty.com/integration/<key>/enqueue
action.pagerduty.param.severity = critical
```

### Slack (via Webhook)

```spl
# Custom webhook payload for Slack
action.webhook = 1
action.webhook.param.url = https://hooks.slack.com/services/T.../B.../xxx
```

### ServiceNow

```ini
action.snow_event = 1
action.snow_event.param.account = ServiceNow_Production
action.snow_event.param.severity = 1
action.snow_event.param.node = $result.host$
action.snow_event.param.description = Alert: $name$ - $result.message$
```

### Jira

```ini
action.jira_service_desk = 1
action.jira_service_desk.param.project_key = OPS
action.jira_service_desk.param.issue_type = Bug
action.jira_service_desk.param.summary = Splunk Alert: $name$
action.jira_service_desk.param.priority = High
```

---

## 9.8 Alert Fatigue — Causes and Solutions

### Common Causes

| Cause | Symptom |
|-------|---------|
| Thresholds too low | Hundreds of alerts per day that are "normal" |
| No suppression | Same issue triggers repeatedly within minutes |
| No correlation | Related alerts fire independently instead of as one incident |
| Static thresholds | Thresholds don't account for time-of-day or day-of-week patterns |
| No tuning process | Alerts created and never reviewed/adjusted |

### Solutions

1. **Implement Risk-Based Alerting (RBA)**: Assign risk scores instead of creating individual alerts. Alert only when aggregate risk crosses a threshold.

2. **Use adaptive thresholds**: Base thresholds on statistical models rather than static numbers.

```spl
# Dynamic threshold based on 7-day baseline
index=web status>=500
| timechart span=1h count AS current_errors
| appendcols [
    search index=web status>=500 earliest=-7d latest=-1d
    | timechart span=1h count AS baseline
    | stats avg(baseline) AS avg_baseline, stdev(baseline) AS sd_baseline
]
| where current_errors > avg_baseline + 3 * sd_baseline
```

3. **Aggregate related alerts**: Group alerts by host/service before notifying.

4. **Implement feedback loops**: Track which alerts lead to action vs. those that are dismissed.

```spl
# Alert effectiveness monitoring
index=_audit action=notable_update
| stats count by status, rule_name
| eval effectiveness = if(status="closed_true_positive", "actionable", "noise")
| stats count by rule_name, effectiveness
| eval action_rate = round(count/sum(count)*100, 1)
```

---

*Next: [Part 10 — Security and SIEM](10-security-and-siem.md)*
