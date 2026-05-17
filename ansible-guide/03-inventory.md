# Part 3: Inventory and Host Management

---

## 3.1 Inventory Basics

An inventory defines the managed nodes Ansible operates on, organized into groups.

### INI Format

```ini
# inventory/hosts.ini

# Ungrouped hosts
bastion.example.com

# Group definition
[webservers]
web01.example.com ansible_host=10.0.1.10
web02.example.com ansible_host=10.0.1.11
web03.example.com ansible_host=10.0.1.12

[databases]
db01.example.com ansible_host=10.0.2.10 ansible_user=dbadmin
db02.example.com ansible_host=10.0.2.11 ansible_user=dbadmin

[cache]
redis01.example.com
redis02.example.com

# Group of groups (children)
[backend:children]
webservers
databases
cache

# Group variables
[webservers:vars]
http_port=8080
max_connections=1000

[databases:vars]
postgresql_version=16
data_dir=/var/lib/postgresql/data

# Ranges
[k8s_workers]
worker[01:10].example.com           # worker01 through worker10
worker[a:f].example.com             # workera through workerf
```

### YAML Format (Preferred)

```yaml
# inventory/hosts.yml
all:
  hosts:
    bastion.example.com:
  children:
    webservers:
      hosts:
        web01.example.com:
          ansible_host: 10.0.1.10
          server_id: 1
        web02.example.com:
          ansible_host: 10.0.1.11
          server_id: 2
        web03.example.com:
          ansible_host: 10.0.1.12
          server_id: 3
      vars:
        http_port: 8080
        max_connections: 1000

    databases:
      hosts:
        db01.example.com:
          ansible_host: 10.0.2.10
          role: primary
        db02.example.com:
          ansible_host: 10.0.2.11
          role: replica
      vars:
        postgresql_version: 16
        data_dir: /var/lib/postgresql/data

    cache:
      hosts:
        redis01.example.com:
        redis02.example.com:

    backend:
      children:
        webservers:
        databases:
        cache:

    production:
      children:
        backend:
      vars:
        env: production
        monitoring_enabled: true
```

---

## 3.2 Host and Group Variables (File-Based)

Best practice: use separate files for variables instead of inline inventory.

```
inventory/
├── hosts.yml
├── group_vars/
│   ├── all.yml              # Variables for all hosts
│   ├── all/
│   │   ├── vars.yml         # Can also be a directory
│   │   └── vault.yml        # Encrypted secrets
│   ├── webservers.yml       # Variables for webservers group
│   ├── databases.yml
│   └── production.yml
├── host_vars/
│   ├── web01.example.com.yml
│   ├── db01.example.com.yml
│   └── db01.example.com/
│       ├── vars.yml
│       └── vault.yml
```

```yaml
# inventory/group_vars/all.yml
---
ntp_servers:
  - 0.pool.ntp.org
  - 1.pool.ntp.org
dns_servers:
  - 10.0.0.2
  - 10.0.0.3
domain: example.com
monitoring_enabled: true
log_level: info

# inventory/group_vars/webservers.yml
---
nginx_worker_processes: auto
nginx_worker_connections: 4096
app_user: www-data
app_group: www-data
deploy_path: /opt/app
health_check_path: /healthz

# inventory/group_vars/databases.yml
---
postgresql_max_connections: 200
postgresql_shared_buffers: "{{ (ansible_memtotal_mb * 0.25) | int }}MB"
postgresql_effective_cache_size: "{{ (ansible_memtotal_mb * 0.75) | int }}MB"
backup_enabled: true
backup_schedule: "0 2 * * *"
backup_retention_days: 30

# inventory/host_vars/db01.example.com.yml
---
postgresql_role: primary
replication_targets:
  - db02.example.com
```

---

## 3.3 Dynamic Inventory

Dynamic inventory scripts or plugins query external sources (cloud APIs, CMDBs, etc.) to build inventory at runtime.

### AWS EC2 Plugin

```yaml
# inventory/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
  - eu-west-1

filters:
  tag:Environment:
    - production
    - staging
  instance-state-name: running

keyed_groups:
  - key: tags.Environment
    prefix: env
    separator: "_"
  - key: tags.Role
    prefix: role
    separator: "_"
  - key: placement.availability_zone
    prefix: az
  - key: instance_type
    prefix: instance_type

groups:
  webservers: "'web' in tags.Role"
  databases: "'db' in tags.Role"

hostnames:
  - tag:Name
  - private-ip-address

compose:
  ansible_host: private_ip_address
  ansible_user: "'ubuntu' if tags.OS == 'ubuntu' else 'ec2-user'"
  instance_id: instance_id
  region: placement.region
```

```bash
# Test dynamic inventory
ansible-inventory -i inventory/aws_ec2.yml --list
ansible-inventory -i inventory/aws_ec2.yml --graph
```

### Azure Plugin

```yaml
# inventory/azure_rm.yml
plugin: azure.azcollection.azure_rm
auth_source: auto
include_vm_resource_groups:
  - production-rg
  - staging-rg
plain_host_names: true

keyed_groups:
  - key: tags.environment | default('untagged')
    prefix: env
  - key: tags.role | default('unmanaged')
    prefix: role
  - key: location
    prefix: region

hostnames:
  - name
  - private_ipv4_addresses

compose:
  ansible_host: private_ipv4_addresses[0]
```

### Kubernetes Plugin

```yaml
# inventory/k8s.yml
plugin: kubernetes.core.k8s
connections:
  - kubeconfig: ~/.kube/config
    namespaces:
      - production
      - staging

compose:
  ansible_host: "status.podIP"
```

### Multiple Inventory Sources

```bash
# Use a directory — Ansible merges all sources
ansible-playbook -i inventory/ site.yml

# inventory/
# ├── hosts.yml          (static)
# ├── aws_ec2.yml        (dynamic AWS)
# └── azure_rm.yml       (dynamic Azure)
```

---

## 3.4 Inventory Patterns

```bash
# Target all hosts
ansible all -m ping

# Target a specific group
ansible webservers -m ping

# Target multiple groups (union)
ansible 'webservers:databases' -m ping

# Target intersection
ansible 'webservers:&production' -m ping

# Target exclusion
ansible 'all:!databases' -m ping

# Regex pattern
ansible '~web[0-9]+\.example\.com' -m ping

# Target specific host
ansible web01.example.com -m ping

# Limit (override playbook hosts)
ansible-playbook site.yml --limit webservers
ansible-playbook site.yml --limit 'web01.example.com,web02.example.com'
ansible-playbook site.yml --limit @retry_file.txt     # From retry file

# First host in group
ansible-playbook deploy.yml --limit "webservers[0]"
```

---

## 3.5 Connection Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ansible_host` | inventory hostname | IP or hostname to connect to |
| `ansible_port` | 22 | SSH port |
| `ansible_user` | current user | Remote user |
| `ansible_password` | — | SSH password (use keys instead) |
| `ansible_ssh_private_key_file` | — | SSH private key path |
| `ansible_connection` | `ssh` | Connection type: `ssh`, `local`, `winrm`, `docker`, `kubectl` |
| `ansible_become` | false | Privilege escalation |
| `ansible_become_method` | `sudo` | `sudo`, `su`, `pbrun`, `pfexec`, `doas`, `dzdo`, `ksu`, `runas` |
| `ansible_become_user` | `root` | User to become |
| `ansible_python_interpreter` | auto-detect | Path to Python on managed node |
| `ansible_shell_type` | `sh` | Shell type: `sh`, `csh`, `fish`, `powershell` |

```yaml
# Windows host
windows_server:
  ansible_host: 10.0.3.10
  ansible_connection: winrm
  ansible_winrm_transport: kerberos
  ansible_winrm_server_cert_validation: ignore
  ansible_user: admin@EXAMPLE.COM
  ansible_password: "{{ vault_windows_password }}"

# Jump host / bastion
webserver_behind_bastion:
  ansible_host: 10.0.1.10
  ansible_ssh_common_args: '-o ProxyJump=bastion.example.com'

# Docker container
app_container:
  ansible_connection: docker
  ansible_host: my-container-name

# Localhost
localhost:
  ansible_connection: local
  ansible_python_interpreter: "{{ ansible_playbook_python }}"
```

---

*Next: [Part 4 — Roles and Collections](04-roles-and-collections.md)*
