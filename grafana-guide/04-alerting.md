# Part 4: Alerting

---

## 4.1 Grafana Unified Alerting (9.0+)

### Alert Rule Structure

```
Alert Rule:
  ├── Queries (A, B, C...) — fetch data from data sources
  ├── Expressions — reduce, threshold, math operations
  ├── Condition — which expression determines firing
  ├── For duration — how long condition must be true
  ├── Labels — routing/grouping metadata
  └── Annotations — summary, description, runbook_url, dashboard_url
```

### Alert Rule Example (Prometheus)

```yaml
# Via provisioning: /etc/grafana/provisioning/alerting/rules.yml
apiVersion: 1
groups:
  - orgId: 1
    name: critical-alerts
    folder: Production
    interval: 1m
    rules:
      - uid: high-error-rate
        title: High Error Rate
        condition: C
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Error rate above 5% for {{ $labels.service }}"
          description: "Service {{ $labels.service }} in {{ $labels.namespace }} has error rate {{ $values.A | humanizePercentage }}"
          runbook_url: "https://runbooks.example.com/high-error-rate"
        data:
          - refId: A
            relativeTimeRange:
              from: 600
              to: 0
            datasourceUid: prometheus-uid
            model:
              expr: |
                sum(rate(http_requests_total{status=~"5.."}[5m])) by (service, namespace)
                / sum(rate(http_requests_total[5m])) by (service, namespace)
          - refId: C
            relativeTimeRange:
              from: 600
              to: 0
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [0.05]

      - uid: pod-crash-looping
        title: Pod CrashLoopBackOff
        condition: B
        for: 5m
        labels:
          severity: warning
        data:
          - refId: A
            datasourceUid: prometheus-uid
            model:
              expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
          - refId: B
            datasourceUid: __expr__
            model:
              type: threshold
              expression: A
              conditions:
                - evaluator:
                    type: gt
                    params: [0]
```

---

## 4.2 Contact Points

```yaml
# /etc/grafana/provisioning/alerting/contactpoints.yml
apiVersion: 1
contactPoints:
  - orgId: 1
    name: platform-team
    receivers:
      - uid: slack-critical
        type: slack
        settings:
          recipient: '#alerts-critical'
          token: $SLACK_BOT_TOKEN
          title: |
            {{ template "slack.title" . }}
          text: |
            {{ template "slack.text" . }}
        disableResolveMessage: false

      - uid: pagerduty
        type: pagerduty
        settings:
          integrationKey: $PD_INTEGRATION_KEY
          severity: '{{ if eq .CommonLabels.severity "critical" }}critical{{ else }}warning{{ end }}'
          class: '{{ .CommonLabels.alertname }}'
          group: '{{ .CommonLabels.namespace }}'

      - uid: email-team
        type: email
        settings:
          addresses: platform-team@example.com
          singleEmail: true
```

---

## 4.3 Notification Policies

```yaml
# /etc/grafana/provisioning/alerting/policies.yml
apiVersion: 1
policies:
  - orgId: 1
    receiver: default-email
    group_by: [alertname, namespace]
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
    routes:
      - receiver: platform-team
        matchers:
          - severity = critical
        group_wait: 10s
        repeat_interval: 1h
        continue: false
        mute_time_intervals:
          - maintenance-window

      - receiver: platform-team
        matchers:
          - severity = warning
        group_wait: 1m
        repeat_interval: 4h

      - receiver: dev-team
        matchers:
          - team = developers
        group_by: [alertname, service]
```

---

## 4.4 Silences and Mute Timings

```yaml
# Mute timing (recurring schedule)
apiVersion: 1
muteTimes:
  - orgId: 1
    name: maintenance-window
    time_intervals:
      - times:
          - start_time: '02:00'
            end_time: '04:00'
        weekdays: ['saturday', 'sunday']
        location: UTC
```

### Alert State Lifecycle

```
Normal → Pending (condition met, waiting "for" duration) → Firing → Resolved
           │                                                  │
           └── If condition clears before "for" ──► Normal    │
                                                              │
                                              Notification sent
                                              (and resolve notification when fixed)
```

---

*Next: [Part 5 — Administration and Enterprise](05-administration.md)*
