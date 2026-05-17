# Part 5: Administration and Enterprise

---

## 5.1 Authentication

```ini
# grafana.ini
[auth]
disable_login_form = false
oauth_auto_login = false

[auth.ldap]
enabled = true
config_file = /etc/grafana/ldap.toml

[auth.generic_oauth]
enabled = true
name = Azure AD
client_id = <client-id>
client_secret = <secret>
scopes = openid email profile
auth_url = https://login.microsoftonline.com/<tenant>/oauth2/v2.0/authorize
token_url = https://login.microsoftonline.com/<tenant>/oauth2/v2.0/token
api_url = https://graph.microsoft.com/oidc/userinfo
role_attribute_path = contains(groups[*], 'grafana-admins') && 'Admin' || contains(groups[*], 'grafana-editors') && 'Editor' || 'Viewer'
allow_assign_grafana_admin = true

[auth.saml]
enabled = true
certificate_path = /etc/grafana/saml/cert.pem
private_key_path = /etc/grafana/saml/key.pem
idp_metadata_url = https://idp.example.com/metadata
assertion_attribute_email = email
assertion_attribute_login = login
assertion_attribute_groups = groups
role_values_admin = admin-group
role_values_editor = editor-group
```

---

## 5.2 RBAC and Permissions

| Role | Dashboards | Data Sources | Alerts | Users/Orgs |
|------|-----------|-------------|--------|-----------|
| **Viewer** | View | Query | View | — |
| **Editor** | Create/Edit | Query | Create/Edit | — |
| **Admin** | All + Delete | All | All | Manage users |
| **Server Admin** | All | All | All | All (all orgs) |

### Folder-Based Permissions

```
Folder: Production
  ├── Role: Viewer → Viewer team
  ├── Role: Editor → Platform team
  └── Role: Admin → SRE team

Folder: Development
  ├── Role: Editor → All developers
  └── Role: Admin → Platform team
```

---

## 5.3 Grafana Cloud

| Feature | Self-Hosted OSS | Grafana Cloud Free | Grafana Cloud Pro |
|---------|---------------|-------------------|------------------|
| Grafana | Yes | Yes | Yes |
| Prometheus (Mimir) | Self-hosted | 10K series | Unlimited |
| Loki | Self-hosted | 50GB/mo | Unlimited |
| Tempo | Self-hosted | 50GB/mo | Unlimited |
| Alerting | Yes | Yes | Yes |
| SLOs | No | No | Yes |
| ML-powered alerts | No | No | Yes |
| SSO/SAML | Yes (config) | No | Yes |
| Support | Community | Community | 24/7 |

---

## 5.4 Grafana Alloy (Telemetry Collector)

Grafana Alloy replaced Grafana Agent as the recommended telemetry collector. It's built on OpenTelemetry Collector and supports Prometheus, Loki, and Tempo protocols.

```hcl
// alloy config (River language)
prometheus.scrape "default" {
  targets    = prometheus.exporter.unix.default.targets
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.remote_write "mimir" {
  endpoint {
    url = "https://prometheus.grafana.net/api/prom/push"
    basic_auth {
      username = env("GRAFANA_CLOUD_USER")
      password = env("GRAFANA_CLOUD_API_KEY")
    }
  }
}

loki.source.journal "default" {
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "https://logs.grafana.net/loki/api/v1/push"
    basic_auth {
      username = env("GRAFANA_CLOUD_USER")
      password = env("GRAFANA_CLOUD_API_KEY")
    }
  }
}
```

---

## 5.5 Performance Tuning

| Setting | Default | Recommendation | Impact |
|---------|---------|---------------|--------|
| `min_refresh_interval` | 5s | 30s for production | Reduces query load |
| Database | SQLite | PostgreSQL | Better concurrency |
| `concurrent_render_limit` | 30 | Match CPU cores | Panel rendering parallelism |
| Query caching | Disabled | Enable for hot dashboards | Reduces data source load |
| `max_open_connections` | 0 (unlimited) | 100 | Database connection limits |
| CDN | Disabled | Enable for static assets | Frontend performance |

```ini
# grafana.ini performance settings
[database]
type = postgres
host = postgres:5432
name = grafana
user = grafana
password = $GF_DATABASE_PASSWORD
max_open_conn = 100
max_idle_conn = 50

[dashboards]
min_refresh_interval = 30s

[rendering]
concurrent_render_request_limit = 30

[caching]
enabled = true
backend = redis
```

---

*This completes the Grafana Knowledge Base.*

*Return to [Index](00-index.md)*
