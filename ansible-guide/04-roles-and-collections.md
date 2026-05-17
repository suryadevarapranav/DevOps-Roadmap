# Part 4: Roles and Collections

---

## 4.1 Roles

A role is a reusable, self-contained package of Ansible content — tasks, handlers, templates, files, variables, and metadata.

### Role Directory Structure

```
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml         # Default variables (lowest precedence — easily overridden)
    ├── vars/
    │   └── main.yml         # Role variables (high precedence — hard to override)
    ├── tasks/
    │   ├── main.yml         # Entry point for tasks
    │   ├── install.yml      # Included from main.yml
    │   ├── configure.yml
    │   └── service.yml
    ├── handlers/
    │   └── main.yml         # Handlers
    ├── templates/
    │   ├── nginx.conf.j2
    │   └── vhost.conf.j2
    ├── files/
    │   ├── mime.types
    │   └── dhparam.pem
    ├── meta/
    │   └── main.yml         # Role metadata (dependencies, Galaxy info)
    ├── library/             # Custom modules for this role
    ├── module_utils/        # Custom module utilities
    ├── lookup_plugins/      # Custom lookup plugins
    └── README.md
```

### Role Example

```yaml
# roles/nginx/defaults/main.yml
---
nginx_worker_processes: auto
nginx_worker_connections: 1024
nginx_keepalive_timeout: 65
nginx_server_tokens: "off"
nginx_ssl_protocols: "TLSv1.2 TLSv1.3"
nginx_ssl_ciphers: "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256"
nginx_vhosts: []
nginx_upstreams: []
nginx_extra_configs: []
```

```yaml
# roles/nginx/tasks/main.yml
---
- name: Include OS-specific variables
  ansible.builtin.include_vars: "{{ ansible_os_family }}.yml"

- name: Include install tasks
  ansible.builtin.include_tasks: install.yml

- name: Include configure tasks
  ansible.builtin.include_tasks: configure.yml

- name: Include service tasks
  ansible.builtin.include_tasks: service.yml
```

```yaml
# roles/nginx/tasks/install.yml
---
- name: Install nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Ensure nginx directories exist
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: root
    group: root
    mode: '0755'
  loop:
    - /etc/nginx/conf.d
    - /etc/nginx/ssl
    - /var/log/nginx
```

```yaml
# roles/nginx/tasks/configure.yml
---
- name: Deploy nginx.conf
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
    validate: "nginx -t -c %s"
  notify: Reload nginx

- name: Deploy virtual host configs
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: "/etc/nginx/conf.d/{{ item.name }}.conf"
    owner: root
    group: root
    mode: '0644'
  loop: "{{ nginx_vhosts }}"
  notify: Reload nginx

- name: Remove unmanaged vhost configs
  ansible.builtin.find:
    paths: /etc/nginx/conf.d
    patterns: "*.conf"
  register: existing_configs

- name: Delete configs not in nginx_vhosts
  ansible.builtin.file:
    path: "{{ item.path }}"
    state: absent
  loop: "{{ existing_configs.files }}"
  when: item.path | basename | regex_replace('.conf$', '') not in (nginx_vhosts | map(attribute='name') | list)
  notify: Reload nginx
```

```yaml
# roles/nginx/handlers/main.yml
---
- name: Reload nginx
  ansible.builtin.systemd:
    name: nginx
    state: reloaded

- name: Restart nginx
  ansible.builtin.systemd:
    name: nginx
    state: restarted
```

```yaml
# roles/nginx/meta/main.yml
---
galaxy_info:
  author: Platform Team
  description: Install and configure nginx
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: Ubuntu
      versions: [jammy, noble]
    - name: EL
      versions: [8, 9]
  galaxy_tags:
    - web
    - nginx
    - proxy

dependencies:
  - role: common
  - role: ssl_certificates
    vars:
      ssl_domains: "{{ nginx_vhosts | selectattr('ssl', 'defined') | map(attribute='domains') | flatten }}"
```

### Using Roles in Playbooks

```yaml
# Method 1: roles section (classic)
- hosts: webservers
  roles:
    - common
    - nginx
    - role: app
      vars:
        app_port: 8080
      when: deploy_app | default(true)
      tags: [app]

# Method 2: include_role (dynamic — evaluated at runtime)
- hosts: webservers
  tasks:
    - name: Include nginx role
      ansible.builtin.include_role:
        name: nginx
      vars:
        nginx_worker_connections: 4096

    - name: Conditionally include monitoring
      ansible.builtin.include_role:
        name: monitoring
      when: monitoring_enabled | default(false)

# Method 3: import_role (static — evaluated at parse time)
- hosts: webservers
  tasks:
    - name: Import nginx role
      ansible.builtin.import_role:
        name: nginx
        tasks_from: configure      # Only run configure.yml
```

### include vs import

| Feature | `include_*` (Dynamic) | `import_*` (Static) |
|---------|----------------------|---------------------|
| When evaluated | Runtime | Parse time |
| Conditionals | Applied to include itself | Applied to every task inside |
| Loops | Supported | Not supported |
| Tags | Cannot tag individual tasks inside | Tags propagate to all tasks |
| Handlers | Can notify handlers inside includes | Can reference imported handlers |
| Best for | Conditional inclusion, loops | Static structure, tag-based selection |

---

## 4.2 Collections

Collections are the standard packaging format for Ansible content (modules, roles, plugins). They replace the old monolithic module distribution.

### Collection Structure

```
namespace/
└── collection_name/
    ├── galaxy.yml          # Collection metadata
    ├── plugins/
    │   ├── modules/        # Custom modules
    │   ├── inventory/      # Inventory plugins
    │   ├── callback/       # Callback plugins
    │   ├── lookup/         # Lookup plugins
    │   ├── filter/         # Filter plugins
    │   └── connection/     # Connection plugins
    ├── roles/
    │   ├── webserver/
    │   └── database/
    ├── playbooks/
    ├── docs/
    └── tests/
```

### Installing Collections

```bash
# From Galaxy
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install azure.azcollection
ansible-galaxy collection install community.general

# Specific version
ansible-galaxy collection install amazon.aws:==7.0.0

# From requirements file
ansible-galaxy collection install -r requirements.yml

# From tarball
ansible-galaxy collection install ./my_namespace-my_collection-1.0.0.tar.gz

# From Git
ansible-galaxy collection install git+https://github.com/org/repo.git,main
```

```yaml
# requirements.yml
---
collections:
  - name: amazon.aws
    version: ">=7.0.0,<8.0.0"
  - name: azure.azcollection
    version: "2.3.0"
  - name: community.general
    version: ">=8.0.0"
  - name: kubernetes.core
    version: ">=3.0.0"
  - name: ansible.posix
  - name: ansible.windows

roles:
  - name: geerlingguy.docker
    version: "6.1.0"
  - name: geerlingguy.postgresql
```

### Using Fully Qualified Collection Names (FQCNs)

```yaml
# Always use FQCNs in production playbooks
- name: Install package
  ansible.builtin.apt:                    # Not just 'apt'
    name: nginx
    state: present

- name: Create S3 bucket
  amazon.aws.s3_bucket:                   # Not just 's3_bucket'
    name: my-bucket
    state: present

- name: Create Azure resource group
  azure.azcollection.azure_rm_resourcegroup:
    name: my-rg
    location: eastus
```

### Key Collections

| Collection | Contents |
|-----------|----------|
| `ansible.builtin` | Core modules (file, copy, template, service, command, etc.) |
| `ansible.posix` | POSIX modules (sysctl, authorized_key, mount, etc.) |
| `ansible.windows` | Windows modules (win_copy, win_service, etc.) |
| `amazon.aws` | AWS modules (ec2, s3, iam, rds, lambda, etc.) |
| `azure.azcollection` | Azure modules (azure_rm_*) |
| `google.cloud` | GCP modules |
| `community.general` | Broad community modules (haproxy, keycloak, etc.) |
| `community.docker` | Docker modules |
| `community.postgresql` | PostgreSQL modules |
| `community.mysql` | MySQL modules |
| `kubernetes.core` | Kubernetes modules (k8s, helm, kubectl) |
| `community.crypto` | Cryptography modules (openssl, x509) |

---

## 4.3 Ansible Galaxy

```bash
# Search for roles
ansible-galaxy role search nginx

# Install a role
ansible-galaxy role install geerlingguy.nginx
ansible-galaxy role install geerlingguy.nginx,4.1.0

# List installed roles
ansible-galaxy role list

# Initialize a new role skeleton
ansible-galaxy role init my_custom_role

# Initialize a new collection skeleton
ansible-galaxy collection init my_namespace.my_collection

# Build a collection for distribution
ansible-galaxy collection build

# Publish to Galaxy
ansible-galaxy collection publish ./my_namespace-my_collection-1.0.0.tar.gz
```

---

*Next: [Part 5 — Advanced Playbook Patterns](05-advanced-playbooks.md)*
