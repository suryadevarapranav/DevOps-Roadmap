# Part 5: Advanced Playbook Patterns

---

## 5.1 Blocks and Error Handling

```yaml
# Block with rescue and always (try/catch/finally)
- name: Deploy application with rollback
  block:
    - name: Stop application
      ansible.builtin.systemd:
        name: myapp
        state: stopped

    - name: Deploy new version
      ansible.builtin.unarchive:
        src: "https://releases.example.com/myapp-{{ app_version }}.tar.gz"
        dest: /opt/app/
        remote_src: true

    - name: Run database migration
      ansible.builtin.command: /opt/app/bin/migrate.sh
      register: migration_result

    - name: Start application
      ansible.builtin.systemd:
        name: myapp
        state: started

  rescue:
    - name: Rollback — restore previous version
      ansible.builtin.command: /opt/app/bin/rollback.sh

    - name: Start application (previous version)
      ansible.builtin.systemd:
        name: myapp
        state: started

    - name: Alert on deployment failure
      community.general.slack:
        token: "{{ slack_token }}"
        channel: '#deploys'
        msg: "FAILED: Deploy {{ app_version }} to {{ inventory_hostname }}"

  always:
    - name: Ensure application is running
      ansible.builtin.systemd:
        name: myapp
        state: started

    - name: Verify health check
      ansible.builtin.uri:
        url: http://localhost:8080/health
      register: health
      retries: 10
      delay: 3
      until: health.status == 200
```

### Error Handling Directives

```yaml
# Ignore errors
- name: Remove optional package
  ansible.builtin.apt:
    name: unused-package
    state: absent
  ignore_errors: true

# Ignore unreachable hosts
- name: Check optional service
  ansible.builtin.command: curl http://optional-service:8080/status
  ignore_unreachable: true

# Custom failure condition
- name: Run health check
  ansible.builtin.command: /opt/app/bin/health-check.sh
  register: health
  failed_when:
    - health.rc != 0
    - "'DEGRADED' not in health.stdout"  # Allow degraded state

# Custom changed condition
- name: Check database status
  ansible.builtin.command: pg_isready -h localhost
  register: pg_status
  changed_when: false                    # Never mark as changed

# Force handler execution even on failure
- name: Deploy config
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
  notify: Restart app

- name: Force handlers
  ansible.builtin.meta: flush_handlers

# Fail with custom message
- name: Validate configuration
  ansible.builtin.fail:
    msg: "Database host is required but not defined"
  when: database_host is not defined

# Assert conditions
- name: Validate prerequisites
  ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 4096
      - ansible_distribution == "Ubuntu"
      - ansible_distribution_major_version | int >= 22
    fail_msg: "Server does not meet minimum requirements"
    success_msg: "All prerequisites met"
```

---

## 5.2 Delegation and Serial Execution

### Delegation

```yaml
# Run task on a different host
- name: Remove server from load balancer
  community.general.haproxy:
    state: disabled
    host: "{{ inventory_hostname }}"
    backend: web_backend
  delegate_to: "{{ groups['loadbalancers'][0] }}"

# Run locally
- name: Add DNS record
  amazon.aws.route53:
    state: present
    zone: example.com
    record: "{{ inventory_hostname }}.example.com"
    type: A
    value: "{{ ansible_host }}"
  delegate_to: localhost

# Run once (with delegation)
- name: Create database
  community.postgresql.postgresql_db:
    name: "{{ db_name }}"
    state: present
  delegate_to: "{{ groups['databases'][0] }}"
  run_once: true
```

### Serial Execution (Rolling Updates)

```yaml
# Deploy 2 servers at a time
- hosts: webservers
  serial: 2
  tasks:
    - name: Deploy application
      ansible.builtin.include_role:
        name: deploy

# Percentage-based
- hosts: webservers
  serial: "25%"

# Graduated rollout (canary → batch → all)
- hosts: webservers
  serial:
    - 1          # First: 1 server (canary)
    - 5          # Then: 5 at a time
    - "25%"      # Then: 25% at a time
  max_fail_percentage: 10     # Abort if >10% fail
  tasks:
    - name: Remove from LB
      community.general.haproxy:
        state: disabled
        host: "{{ inventory_hostname }}"
      delegate_to: "{{ groups['loadbalancers'][0] }}"

    - name: Deploy
      ansible.builtin.include_role:
        name: deploy

    - name: Health check
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8080/health"
      retries: 10
      delay: 5
      register: health
      until: health.status == 200

    - name: Add back to LB
      community.general.haproxy:
        state: enabled
        host: "{{ inventory_hostname }}"
      delegate_to: "{{ groups['loadbalancers'][0] }}"
```

### Execution Strategies

```yaml
# Linear (default): Execute task on all hosts before moving to next task
- hosts: webservers
  strategy: linear

# Free: Each host runs as fast as it can (no synchronization between hosts)
- hosts: webservers
  strategy: free

# Host pinned: Similar to free, but workers stay pinned to a host until completion
- hosts: webservers
  strategy: host_pinned
```

---

## 5.3 Asynchronous Tasks

```yaml
# Launch long-running task asynchronously
- name: Run large database backup
  ansible.builtin.command: /opt/backup/full-backup.sh
  async: 3600        # Maximum runtime: 1 hour
  poll: 0            # Don't wait (fire and forget)
  register: backup_job

- name: Do other work while backup runs
  ansible.builtin.debug:
    msg: "Backup running in background..."

- name: Wait for backup to complete
  ansible.builtin.async_status:
    jid: "{{ backup_job.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 120
  delay: 30
```

---

## 5.4 Ansible Vault

```bash
# Create encrypted file
ansible-vault create secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# Encrypt existing file
ansible-vault encrypt group_vars/production/vault.yml

# Decrypt file
ansible-vault decrypt group_vars/production/vault.yml

# View encrypted file
ansible-vault view group_vars/production/vault.yml

# Re-key (change password)
ansible-vault rekey secrets.yml

# Encrypt a string (for inline use)
ansible-vault encrypt_string 'supersecretpassword' --name 'db_password'
# Output:
# db_password: !vault |
#   $ANSIBLE_VAULT;1.1;AES256
#   62313365396662343061393464336163...

# Run playbook with vault
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass
ansible-playbook site.yml --vault-id prod@~/.vault_pass_prod
```

### Vault Best Practices

```yaml
# group_vars/production/vars.yml (plaintext — references vault variables)
db_host: postgres.production.internal
db_port: 5432
db_name: myapp
db_username: "{{ vault_db_username }}"
db_password: "{{ vault_db_password }}"
api_key: "{{ vault_api_key }}"

# group_vars/production/vault.yml (encrypted)
vault_db_username: admin
vault_db_password: supersecretpassword
vault_api_key: sk-1234567890abcdef
```

Convention: prefix vault variables with `vault_` and reference them from plaintext files. This makes it easy to grep for secrets and know which values are sensitive.

### Multiple Vault IDs

```bash
# Different passwords for different environments
ansible-playbook site.yml \
  --vault-id dev@~/.vault_pass_dev \
  --vault-id prod@~/.vault_pass_prod

# Encrypt with specific vault ID
ansible-vault encrypt --vault-id prod@~/.vault_pass_prod secrets.yml
```

---

## 5.5 Tags

```yaml
- hosts: webservers
  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present
      tags: [packages, install]

    - name: Deploy configuration
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app/app.conf
      tags: [config]
      notify: Restart app

    - name: Deploy application code
      ansible.builtin.unarchive:
        src: "app-{{ version }}.tar.gz"
        dest: /opt/app/
      tags: [deploy, code]

    - name: Run database migration
      ansible.builtin.command: /opt/app/bin/migrate.sh
      tags: [deploy, migrate]
      run_once: true

  handlers:
    - name: Restart app
      ansible.builtin.systemd:
        name: myapp
        state: restarted
      tags: [config, deploy]       # Handler tags control when handler can run
```

```bash
# Run only tagged tasks
ansible-playbook site.yml --tags "config"
ansible-playbook site.yml --tags "deploy,migrate"

# Skip tagged tasks
ansible-playbook site.yml --skip-tags "migrate"

# List available tags
ansible-playbook site.yml --list-tags

# Special tags
ansible-playbook site.yml --tags "all"          # Run everything (default)
ansible-playbook site.yml --tags "tagged"        # Only tasks with tags
ansible-playbook site.yml --tags "untagged"      # Only tasks without tags
```

---

## 5.6 Lookups and Filters

### Lookups

```yaml
# File contents
db_password: "{{ lookup('file', '/path/to/password.txt') }}"

# Environment variable
home_dir: "{{ lookup('env', 'HOME') }}"

# Password generation
generated_password: "{{ lookup('password', '/dev/null length=32 chars=ascii_letters,digits') }}"

# Pipe (command output)
git_hash: "{{ lookup('pipe', 'git rev-parse HEAD') }}"

# Template
rendered: "{{ lookup('template', 'my_template.j2') }}"

# URL
remote_config: "{{ lookup('url', 'https://config.example.com/app.json') }}"

# AWS SSM Parameter Store
db_password: "{{ lookup('amazon.aws.ssm_parameter', '/production/db/password') }}"

# AWS Secrets Manager
api_key: "{{ lookup('amazon.aws.secretsmanager_secret', 'production/api-key') }}"

# Azure Key Vault
secret_value: "{{ lookup('azure.azcollection.azure_keyvault_secret', 'my-secret', vault_url='https://myvault.vault.azure.net') }}"

# HashiCorp Vault
db_creds: "{{ lookup('community.hashi_vault.hashi_vault', 'secret/data/production/db') }}"

# First found (try multiple files)
config_template: "{{ lookup('first_found', params) }}"
vars:
  params:
    files:
      - "{{ ansible_distribution }}.conf.j2"
      - "{{ ansible_os_family }}.conf.j2"
      - default.conf.j2
    paths:
      - templates/
```

---

## 5.7 Includes and Imports

```yaml
# Import tasks (static — at parse time)
- name: Import common setup
  ansible.builtin.import_tasks: common-setup.yml

# Include tasks (dynamic — at runtime)
- name: Include OS-specific tasks
  ansible.builtin.include_tasks: "{{ ansible_os_family }}.yml"

# Include with loop
- name: Configure each virtual host
  ansible.builtin.include_tasks: configure-vhost.yml
  loop: "{{ virtual_hosts }}"
  loop_control:
    loop_var: vhost

# Import playbook
- name: Run base configuration
  ansible.builtin.import_playbook: base.yml

# Include playbook (dynamic)
# Note: include_playbook does not exist. Use import_playbook.
```

---

## 5.8 Complete Production Playbook Pattern

```yaml
# site.yml — master playbook
---
- name: Apply common configuration
  ansible.builtin.import_playbook: common.yml

- name: Configure web tier
  ansible.builtin.import_playbook: web.yml

- name: Configure database tier
  ansible.builtin.import_playbook: database.yml

- name: Configure monitoring
  ansible.builtin.import_playbook: monitoring.yml
```

```yaml
# web.yml — web tier playbook
---
- name: Configure web servers
  hosts: webservers
  become: true
  serial:
    - 1
    - "25%"
  max_fail_percentage: 10

  pre_tasks:
    - name: Remove from load balancer
      community.general.haproxy:
        state: disabled
        host: "{{ inventory_hostname }}"
      delegate_to: "{{ groups['loadbalancers'][0] }}"
      tags: [deploy]

  roles:
    - role: common
      tags: [common]
    - role: nginx
      tags: [nginx, web]
    - role: application
      tags: [app, deploy]
      vars:
        app_version: "{{ deploy_version | default('latest') }}"

  post_tasks:
    - name: Health check
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:{{ http_port }}/health"
        status_code: 200
      retries: 10
      delay: 5
      register: health
      until: health.status == 200
      tags: [deploy, health]

    - name: Add back to load balancer
      community.general.haproxy:
        state: enabled
        host: "{{ inventory_hostname }}"
      delegate_to: "{{ groups['loadbalancers'][0] }}"
      tags: [deploy]
```

---

*Next: [Part 6 — Modules Deep Dive](06-modules.md)*
