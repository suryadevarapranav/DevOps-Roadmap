# Part 2: Core Concepts and Language

---

## 2.1 Playbooks

A playbook is a YAML file containing one or more **plays**. Each play maps a set of hosts to a list of tasks.

```yaml
---
# A playbook with two plays
- name: Configure web servers
  hosts: webservers
  become: true
  gather_facts: true
  vars:
    http_port: 8080
    app_version: "2.1.0"

  pre_tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

  roles:
    - common
    - nginx
    - role: app
      vars:
        app_port: "{{ http_port }}"

  tasks:
    - name: Ensure application config is deployed
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app/app.conf
        owner: app
        group: app
        mode: '0640'
      notify: Restart application

  post_tasks:
    - name: Verify application is responding
      ansible.builtin.uri:
        url: "http://localhost:{{ http_port }}/health"
        status_code: 200
      register: health_check
      retries: 5
      delay: 3
      until: health_check.status == 200

  handlers:
    - name: Restart application
      ansible.builtin.systemd:
        name: myapp
        state: restarted
        daemon_reload: true

- name: Configure database servers
  hosts: databases
  become: true
  roles:
    - postgresql
```

### Play Execution Order

```
1. pre_tasks
2. handlers triggered by pre_tasks
3. roles
4. tasks
5. handlers triggered by roles and tasks
6. post_tasks
7. handlers triggered by post_tasks
```

---

## 2.2 Tasks

A task calls exactly one module with specified parameters. Every task should have a `name` for readability.

```yaml
tasks:
  # Basic task
  - name: Install nginx
    ansible.builtin.apt:
      name: nginx
      state: present

  # Task with register (capture output)
  - name: Check if config exists
    ansible.builtin.stat:
      path: /etc/app/app.conf
    register: config_file

  # Task with conditional
  - name: Create config if missing
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    when: not config_file.stat.exists

  # Task with loop
  - name: Create application users
    ansible.builtin.user:
      name: "{{ item.name }}"
      groups: "{{ item.groups }}"
      shell: /bin/bash
    loop:
      - { name: "deploy", groups: "www-data" }
      - { name: "monitor", groups: "adm" }

  # Task with changed_when/failed_when
  - name: Run database migration
    ansible.builtin.command:
      cmd: /opt/app/bin/migrate.sh
    register: migrate_result
    changed_when: "'Applied' in migrate_result.stdout"
    failed_when: "'ERROR' in migrate_result.stderr"

  # Task with notification
  - name: Deploy nginx configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      validate: "nginx -t -c %s"
    notify:
      - Reload nginx
      - Clear cache
```

### Task Return Values

Every module returns a JSON dictionary. Common keys:

| Key | Description |
|-----|-------------|
| `changed` | Boolean — did the task change anything? |
| `failed` | Boolean — did the task fail? |
| `msg` | Human-readable message |
| `rc` | Return code (command/shell modules) |
| `stdout` | Standard output (command/shell) |
| `stderr` | Standard error (command/shell) |
| `results` | List of results when using loops |

---

## 2.3 Handlers

Handlers are tasks that run **only when notified** by another task, and only **once** at the end of the play (regardless of how many times they're notified).

```yaml
tasks:
  - name: Deploy nginx.conf
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Reload nginx

  - name: Deploy site config
    ansible.builtin.template:
      src: site.conf.j2
      dest: /etc/nginx/conf.d/site.conf
    notify: Reload nginx          # Notified twice, runs once

handlers:
  - name: Reload nginx
    ansible.builtin.systemd:
      name: nginx
      state: reloaded

  - name: Restart nginx
    ansible.builtin.systemd:
      name: nginx
      state: restarted

  # Handler chain — one handler notifies another
  - name: Rebuild cache
    ansible.builtin.command: /opt/app/rebuild-cache.sh
    notify: Clear CDN
    
  - name: Clear CDN
    ansible.builtin.uri:
      url: https://cdn.example.com/purge
      method: POST
```

```yaml
# Flush handlers mid-play (force handlers to run immediately)
tasks:
  - name: Deploy config
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify: Restart application

  - name: Force handler execution now
    ansible.builtin.meta: flush_handlers

  - name: Verify application is healthy
    ansible.builtin.uri:
      url: http://localhost:8080/health
```

---

## 2.4 Variables

### Variable Precedence (Lowest to Highest)

```
 1. command line values (e.g., -u user)                         ← Lowest
 2. role defaults (roles/x/defaults/main.yml)
 3. inventory file or script group vars
 4. inventory group_vars/all
 5. playbook group_vars/all
 6. inventory group_vars/*
 7. playbook group_vars/*
 8. inventory file or script host vars
 9. inventory host_vars/*
10. playbook host_vars/*
11. host facts / cached set_facts
12. play vars
13. play vars_prompt
14. play vars_files
15. role vars (roles/x/vars/main.yml)
16. block vars (only for tasks in block)
17. task vars (only for the task)
18. include_vars
19. set_facts / registered vars
20. role (and include_role) params
21. include params
22. extra vars (-e "key=value")                                 ← Highest (always wins)
```

### Defining Variables

```yaml
# In playbook
vars:
  http_port: 8080
  app_env: production
  packages:
    - nginx
    - python3
    - redis

# From files
vars_files:
  - vars/common.yml
  - "vars/{{ ansible_os_family }}.yml"

# From prompts
vars_prompt:
  - name: deploy_password
    prompt: "Enter deployment password"
    private: true

# In inventory (group_vars/webservers.yml)
http_port: 8080
max_connections: 1000

# In inventory (host_vars/web01.yml)
ansible_host: 10.0.1.10
server_id: 1

# Set during execution
- name: Set fact
  ansible.builtin.set_fact:
    discovered_port: "{{ result.stdout | trim }}"
    cacheable: true       # Persist across plays if fact caching enabled

# Register output
- name: Get current version
  ansible.builtin.command: /opt/app/bin/version
  register: current_version
  changed_when: false
# Use as: current_version.stdout
```

### Variable Types

```yaml
# String
name: "my-application"

# Number
port: 8080
ratio: 0.75

# Boolean
enabled: true
debug: false

# List
packages:
  - nginx
  - python3
  - redis

# Dictionary
database:
  host: postgres.example.com
  port: 5432
  name: mydb
  credentials:
    username: admin
    password: "{{ vault_db_password }}"

# Accessing nested variables
"{{ database.host }}"
"{{ database['host'] }}"
"{{ packages[0] }}"
```

---

## 2.5 Facts

Facts are system information automatically gathered from managed nodes at the start of each play (unless `gather_facts: false`).

```bash
# View all facts
ansible webservers -m setup

# Filter facts
ansible webservers -m setup -a "filter=ansible_distribution*"
ansible webservers -m setup -a "filter=ansible_memtotal_mb"
```

### Commonly Used Facts

| Fact | Example Value | Use Case |
|------|-------------|----------|
| `ansible_distribution` | `Ubuntu` | OS-specific tasks |
| `ansible_distribution_version` | `22.04` | Version-specific logic |
| `ansible_os_family` | `Debian` | Package manager selection |
| `ansible_architecture` | `x86_64` | Architecture-specific binaries |
| `ansible_hostname` | `web01` | Hostname-based configuration |
| `ansible_fqdn` | `web01.example.com` | DNS configuration |
| `ansible_default_ipv4.address` | `10.0.1.10` | Network configuration |
| `ansible_memtotal_mb` | `8192` | Memory-based tuning |
| `ansible_processor_vcpus` | `4` | CPU-based tuning |
| `ansible_mounts` | `[{mount: "/", size_total: ...}]` | Disk checks |
| `ansible_env` | `{HOME: "/root", ...}` | Environment variables |

```yaml
# Using facts in tasks
- name: Install packages (Debian)
  ansible.builtin.apt:
    name: "{{ packages }}"
    state: present
  when: ansible_os_family == "Debian"

- name: Install packages (RedHat)
  ansible.builtin.yum:
    name: "{{ packages }}"
    state: present
  when: ansible_os_family == "RedHat"

- name: Configure worker processes based on CPU count
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  vars:
    worker_processes: "{{ ansible_processor_vcpus }}"
```

### Custom Facts

```bash
# Place executable or JSON files in /etc/ansible/facts.d/ on managed nodes
# They become available as ansible_local.*
```

```json
// /etc/ansible/facts.d/application.fact (JSON)
{
  "version": "2.1.0",
  "environment": "production",
  "features": ["api", "worker", "scheduler"]
}
```

```yaml
# Access as:
"{{ ansible_local.application.version }}"
"{{ ansible_local.application.features }}"
```

---

## 2.6 Jinja2 Templating

Ansible uses Jinja2 for all variable interpolation and template files.

### Expressions

```yaml
# Variable substitution
"{{ variable_name }}"
"{{ database.host }}"
"{{ packages[0] }}"

# Math
"{{ (ansible_memtotal_mb * 0.75) | int }}"
"{{ 1024 * 1024 }}"

# String concatenation
"{{ prefix }}-{{ suffix }}"
"{{ ansible_hostname }}.{{ domain }}"

# Ternary operator
"{{ 'production' if env == 'prod' else 'development' }}"
```

### Filters

```yaml
# String filters
"{{ name | upper }}"                          # MYAPP
"{{ name | lower }}"                          # myapp
"{{ name | capitalize }}"                     # Myapp
"{{ name | replace('-', '_') }}"              # my_app
"{{ name | regex_replace('^app-', '') }}"     # removes 'app-' prefix
"{{ path | basename }}"                       # file.txt from /path/to/file.txt
"{{ path | dirname }}"                        # /path/to from /path/to/file.txt
"{{ url | urlsplit('hostname') }}"            # Extract hostname

# Number filters
"{{ value | int }}"
"{{ value | float }}"
"{{ bytes | human_readable }}"                # 1.5 GB
"{{ seconds | to_datetime }}"

# List filters
"{{ list | length }}"
"{{ list | first }}"
"{{ list | last }}"
"{{ list | sort }}"
"{{ list | unique }}"
"{{ list | flatten }}"
"{{ list | join(', ') }}"
"{{ list | map(attribute='name') | list }}"
"{{ list | selectattr('enabled', 'equalto', true) | list }}"
"{{ list | rejectattr('deprecated') | list }}"
"{{ list1 | union(list2) }}"
"{{ list1 | intersect(list2) }}"
"{{ list1 | difference(list2) }}"

# Dictionary filters
"{{ dict | dict2items }}"                     # Convert dict to list of {key, value}
"{{ items | items2dict }}"                    # Convert list back to dict
"{{ dict | combine(other_dict) }}"            # Merge dictionaries
"{{ dict | combine(other_dict, recursive=True) }}"

# Default values
"{{ optional_var | default('fallback') }}"
"{{ optional_var | default(omit) }}"          # Omit the parameter entirely

# Type conversion
"{{ value | to_json }}"
"{{ value | to_yaml }}"
"{{ value | to_nice_json(indent=2) }}"
"{{ value | from_json }}"
"{{ value | from_yaml }}"
"{{ value | bool }}"
"{{ value | string }}"

# Hashing and encoding
"{{ password | password_hash('sha512') }}"
"{{ content | b64encode }}"
"{{ encoded | b64decode }}"
"{{ file_content | hash('sha256') }}"

# Path manipulation
"{{ path | expanduser }}"
"{{ paths | path_join }}"                     # ansible 2.10+
"{{ filename | splitext }}"

# IP address filters
"{{ '192.168.1.0/24' | ipaddr('network') }}" # 192.168.1.0
"{{ '192.168.1.5/24' | ipaddr('prefix') }}"  # 24
"{{ ip_list | ipaddr('private') }}"           # Filter private IPs
```

### Control Structures in Templates

```jinja2
{# templates/nginx.conf.j2 #}

worker_processes {{ ansible_processor_vcpus }};

http {
    {% for upstream in upstreams %}
    upstream {{ upstream.name }} {
        {% for server in upstream.servers %}
        server {{ server.host }}:{{ server.port }}{% if server.weight is defined %} weight={{ server.weight }}{% endif %};
        {% endfor %}
    }
    {% endfor %}

    {% for vhost in virtual_hosts %}
    server {
        listen {{ vhost.port | default(80) }};
        server_name {{ vhost.domains | join(' ') }};

        {% if vhost.ssl | default(false) %}
        ssl_certificate /etc/ssl/certs/{{ vhost.name }}.crt;
        ssl_certificate_key /etc/ssl/private/{{ vhost.name }}.key;
        {% endif %}

        {% for location in vhost.locations %}
        location {{ location.path }} {
            proxy_pass http://{{ location.upstream }};
            {% if location.headers is defined %}
            {% for header, value in location.headers.items() %}
            proxy_set_header {{ header }} {{ value }};
            {% endfor %}
            {% endif %}
        }
        {% endfor %}
    }
    {% endfor %}
}
```

---

## 2.7 Conditionals

```yaml
# Simple when
- name: Install on Debian only
  ansible.builtin.apt:
    name: nginx
  when: ansible_os_family == "Debian"

# Multiple conditions (AND)
- name: Configure production web servers
  ansible.builtin.template:
    src: prod.conf.j2
    dest: /etc/app/app.conf
  when:
    - env == "production"
    - "'webservers' in group_names"

# OR condition
- name: Install on Debian or RedHat
  ansible.builtin.package:
    name: nginx
  when: ansible_os_family == "Debian" or ansible_os_family == "RedHat"

# Boolean checks
- name: Enable debug logging
  ansible.builtin.lineinfile:
    path: /etc/app/app.conf
    regexp: '^LOG_LEVEL='
    line: 'LOG_LEVEL=DEBUG'
  when: debug_mode | bool

# Checking variable existence
- name: Set custom DNS only if defined
  ansible.builtin.template:
    src: resolv.conf.j2
    dest: /etc/resolv.conf
  when: custom_dns is defined

# Checking registered variables
- name: Check if service is running
  ansible.builtin.command: systemctl is-active myapp
  register: service_status
  failed_when: false
  changed_when: false

- name: Start service if not running
  ansible.builtin.systemd:
    name: myapp
    state: started
  when: service_status.rc != 0

# Checking list membership
- name: Configure only primary database
  ansible.builtin.template:
    src: primary.conf.j2
    dest: /etc/postgresql/postgresql.conf
  when: inventory_hostname == groups['databases'][0]

# String matching
- name: Apply kernel tuning on large instances
  ansible.builtin.sysctl:
    name: vm.swappiness
    value: "10"
  when: ansible_memtotal_mb >= 16384
```

---

## 2.8 Loops

```yaml
# Simple list loop
- name: Install packages
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - python3
    - redis-server

# Better: pass list directly to module (more efficient)
- name: Install packages
  ansible.builtin.apt:
    name:
      - nginx
      - python3
      - redis-server
    state: present

# Loop over dictionaries
- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    shell: "{{ item.shell | default('/bin/bash') }}"
  loop:
    - { name: deploy, groups: www-data }
    - { name: monitor, groups: adm }
    - { name: backup, groups: "backup,adm" }

# Loop with index
- name: Create numbered config files
  ansible.builtin.template:
    src: worker.conf.j2
    dest: "/etc/workers/worker-{{ idx }}.conf"
  loop: "{{ worker_configs }}"
  loop_control:
    index_var: idx
    label: "{{ item.name }}"     # Cleaner output (show name, not full dict)
    pause: 1                      # Pause 1 second between iterations

# Loop over dict
- name: Set sysctl parameters
  ansible.posix.sysctl:
    name: "{{ item.key }}"
    value: "{{ item.value }}"
  loop: "{{ sysctl_params | dict2items }}"
  vars:
    sysctl_params:
      net.core.somaxconn: "65535"
      vm.swappiness: "10"
      fs.file-max: "2097152"

# Nested loops (with subelements)
- name: Add SSH keys for each user
  ansible.posix.authorized_key:
    user: "{{ item.0.name }}"
    key: "{{ item.1 }}"
  loop: "{{ users | subelements('ssh_keys') }}"

# Loop with conditional
- name: Start only enabled services
  ansible.builtin.systemd:
    name: "{{ item.name }}"
    state: started
    enabled: true
  loop: "{{ services }}"
  when: item.enabled | default(true)

# Loop until (retry)
- name: Wait for application to start
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200
  register: result
  until: result.status == 200
  retries: 30
  delay: 5
```

---

*Next: [Part 3 — Inventory and Host Management](03-inventory.md)*
