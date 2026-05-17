# Part 9: Enterprise Patterns and AWX/AAP

---

## 9.1 Ansible Automation Platform (AAP)

Red Hat's enterprise product built on AWX. Provides a web UI, REST API, RBAC, credential management, workflow orchestration, and audit logging.

### Architecture (AAP 2.x)

```
┌──────────────────────────────────────────────────────────────┐
│                    Automation Controller                       │
│            (formerly Ansible Tower / AWX)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────────┐   │
│  │   Web UI     │  │  REST API   │  │  RBAC / Auth       │   │
│  └─────────────┘  └─────────────┘  └────────────────────┘   │
│                         │                                     │
│  ┌──────────────────────┴───────────────────────────────┐    │
│  │            Automation Mesh                            │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐           │    │
│  │  │  Hop Node │  │Exec Node │  │Exec Node │           │    │
│  │  │(receptor) │  │(receptor)│  │(receptor)│           │    │
│  │  └──────────┘  └──────────┘  └──────────┘           │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │         Execution Environments (EE)                   │    │
│  │   Container images with Ansible + collections +       │    │
│  │   Python dependencies — reproducible, portable        │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌──────────────┐  ┌────────────────────┐                    │
│  │   Event-      │  │  Automation Hub    │                    │
│  │   Driven      │  │  (private Galaxy)  │                    │
│  │   Ansible     │  │                    │                    │
│  └──────────────┘  └────────────────────┘                    │
└──────────────────────────────────────────────────────────────┘
```

### Key AAP Concepts

| Concept | Description |
|---------|-------------|
| **Organization** | Top-level tenant (maps to team/department) |
| **Project** | Git repository containing playbooks |
| **Inventory** | Hosts and groups (static, dynamic, or smart) |
| **Credential** | Stored secrets (SSH keys, cloud credentials, vault passwords) |
| **Job Template** | Playbook + inventory + credential + settings = one-click execution |
| **Workflow Template** | Chain multiple job templates with conditional logic |
| **Survey** | Form that prompts users for input before running a job template |
| **Notification** | Alerts to Slack, email, webhook on job success/failure |
| **Execution Environment** | Container image with ansible, collections, and dependencies |
| **Automation Mesh** | Network of receptor nodes for distributed execution |

---

## 9.2 Execution Environments

Execution Environments (EEs) are container images that bundle everything needed to run Ansible: `ansible-core`, collections, Python libraries, and system packages.

```yaml
# execution-environment.yml
---
version: 3

images:
  base_image:
    name: quay.io/ansible/ansible-runner:latest

dependencies:
  galaxy: requirements.yml
  python:
    - boto3>=1.34.0
    - azure-identity>=1.15.0
    - kubernetes>=28.0.0
    - psycopg2-binary>=2.9.0
  system:
    - gcc [compile]
    - python3-devel [compile]

additional_build_files:
  - src: ansible.cfg
    dest: configs

additional_build_steps:
  prepend_final:
    - COPY _build/configs/ansible.cfg /etc/ansible/ansible.cfg
```

```bash
# Build execution environment
pip install ansible-builder
ansible-builder build --tag my-org/ansible-ee:latest

# Push to registry
docker push my-org/ansible-ee:latest
```

---

## 9.3 Workflow Templates

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│ Provision │────►│  Configure   │────►│   Deploy     │
│ Infra     │     │  Servers     │     │   App        │
└──────────┘     └──────┬───────┘     └──────┬───────┘
                        │                     │
                   On Failure            On Success
                        │                     │
                        ▼                     ▼
               ┌────────────────┐    ┌────────────────┐
               │  Rollback      │    │  Run Tests     │
               │                │    │                │
               └────────────────┘    └───────┬────────┘
                                             │
                                        On Success
                                             │
                                             ▼
                                    ┌────────────────┐
                                    │  Notify Team   │
                                    └────────────────┘
```

Workflows allow:
- **Conditional branching**: success/failure/always paths
- **Convergence**: wait for multiple branches to complete
- **Surveys**: prompt for input before the workflow starts
- **Inventory overrides**: different inventories per step
- **Approval nodes**: require human approval before proceeding

---

## 9.4 Event-Driven Ansible (EDA)

EDA watches for events and triggers automation in response. Think: "When monitoring alert fires, automatically run remediation playbook."

```yaml
# rulebook.yml
---
- name: Automatic remediation
  hosts: all
  sources:
    - ansible.eda.webhook:
        host: 0.0.0.0
        port: 5000

    - ansible.eda.alertmanager:
        host: 0.0.0.0
        port: 9000

  rules:
    - name: Restart service on high CPU alert
      condition: event.alert.labels.alertname == "HighCPU"
      action:
        run_job_template:
          name: Restart Service
          organization: Default
          job_args:
            extra_vars:
              target_host: "{{ event.alert.labels.instance }}"
              service_name: "{{ event.alert.labels.service }}"

    - name: Scale up on high traffic
      condition: event.alert.labels.alertname == "HighTraffic" and event.alert.status == "firing"
      action:
        run_playbook:
          name: scale-up.yml
          extra_vars:
            target_group: webservers
            additional_instances: 2

    - name: Disk cleanup on low space
      condition: event.alert.labels.alertname == "DiskSpaceLow"
      action:
        run_playbook:
          name: disk-cleanup.yml
```

---

## 9.5 Enterprise Project Structure

```
ansible-automation/
├── ansible.cfg
├── requirements.yml              # Collection dependencies
├── execution-environment.yml     # EE build definition
├── inventory/
│   ├── production/
│   │   ├── hosts.yml
│   │   ├── aws_ec2.yml          # Dynamic inventory
│   │   ├── group_vars/
│   │   │   ├── all/
│   │   │   │   ├── vars.yml
│   │   │   │   └── vault.yml
│   │   │   ├── webservers.yml
│   │   │   └── databases.yml
│   │   └── host_vars/
│   ├── staging/
│   └── development/
├── playbooks/
│   ├── site.yml                  # Master playbook
│   ├── web.yml
│   ├── database.yml
│   ├── monitoring.yml
│   └── security-hardening.yml
├── roles/
│   ├── common/
│   ├── nginx/
│   ├── postgresql/
│   ├── monitoring/
│   └── security/
├── collections/
│   └── requirements.yml
├── files/
├── templates/
├── filter_plugins/               # Custom Jinja2 filters
├── module_utils/                 # Shared module code
├── library/                      # Custom modules
├── callback_plugins/             # Custom callbacks
└── tests/
    ├── molecule/
    └── integration/
```

---

## 9.6 Best Practices Summary

| Practice | Why |
|----------|-----|
| Always use FQCNs | Avoid ambiguity as collections grow |
| Pin collection versions | Reproducible builds |
| Use Execution Environments | Consistent execution across dev/CI/AAP |
| Encrypt secrets with Vault | Never plaintext secrets in Git |
| Use roles for reusability | DRY principle |
| Test with Molecule | Catch issues before production |
| Use `--check --diff` before apply | Review changes safely |
| Use serial + max_fail_percentage | Safe rolling deployments |
| Use tags for selective execution | Faster iteration cycles |
| Log everything via callback plugins | Audit trail |
| Name every task descriptively | Readable output and debugging |
| Prefer `package` over `apt`/`yum` | Portability across distros |
| Avoid `command`/`shell` when a module exists | Idempotency and safety |
| Use `changed_when`/`failed_when` | Accurate reporting |

---

*Next: [Part 10 — Troubleshooting and Performance](10-troubleshooting-and-performance.md)*
