# Part 6: Modules Deep Dive

---

## 6.1 File Management Modules

### ansible.builtin.file

```yaml
# Create directory
- name: Create application directory
  ansible.builtin.file:
    path: /opt/app
    state: directory
    owner: app
    group: app
    mode: '0755'

# Create symlink
- name: Link current release
  ansible.builtin.file:
    src: /opt/app/releases/v2.1.0
    dest: /opt/app/current
    state: link
    owner: app
    group: app

# Set permissions recursively
- name: Fix permissions on data directory
  ansible.builtin.file:
    path: /var/data/app
    state: directory
    owner: app
    group: app
    mode: '0750'
    recurse: true

# Remove file
- name: Remove old config
  ansible.builtin.file:
    path: /etc/app/old.conf
    state: absent
```

### ansible.builtin.copy

```yaml
- name: Copy file with permissions
  ansible.builtin.copy:
    src: files/app.conf
    dest: /etc/app/app.conf
    owner: root
    group: app
    mode: '0640'
    backup: true              # Create backup before overwriting

# Copy content directly
- name: Create motd
  ansible.builtin.copy:
    content: |
      ############################################
      # {{ ansible_hostname }} — {{ env }}
      # Managed by Ansible — do not edit manually
      ############################################
    dest: /etc/motd
    owner: root
    mode: '0644'
```

### ansible.builtin.template

```yaml
- name: Deploy nginx config
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
    validate: "nginx -t -c %s"    # Validate before replacing
    backup: true
  notify: Reload nginx
```

### ansible.builtin.lineinfile / blockinfile

```yaml
# Ensure a line exists
- name: Set timezone
  ansible.builtin.lineinfile:
    path: /etc/environment
    regexp: '^TZ='
    line: 'TZ=UTC'
    create: true

# Ensure a block exists
- name: Add custom SSH banner
  ansible.builtin.blockinfile:
    path: /etc/ssh/sshd_config
    marker: "# {mark} ANSIBLE MANAGED — SSH HARDENING"
    block: |
      PermitRootLogin no
      PasswordAuthentication no
      MaxAuthTries 3
      ClientAliveInterval 300
      ClientAliveCountMax 2
    validate: "sshd -t -f %s"
  notify: Restart sshd

# Remove a line
- name: Remove legacy config
  ansible.builtin.lineinfile:
    path: /etc/app/app.conf
    regexp: '^LEGACY_MODE='
    state: absent
```

### ansible.builtin.find / stat

```yaml
# Find files
- name: Find log files older than 30 days
  ansible.builtin.find:
    paths: /var/log/app
    patterns: "*.log"
    age: 30d
    recurse: true
  register: old_logs

- name: Remove old log files
  ansible.builtin.file:
    path: "{{ item.path }}"
    state: absent
  loop: "{{ old_logs.files }}"

# Check file existence
- name: Check if migration has run
  ansible.builtin.stat:
    path: /opt/app/.migration_complete
  register: migration_marker

- name: Run migration if needed
  ansible.builtin.command: /opt/app/bin/migrate.sh
  when: not migration_marker.stat.exists
```

---

## 6.2 Package Management

```yaml
# Generic (auto-detects package manager)
- name: Install packages
  ansible.builtin.package:
    name:
      - nginx
      - python3
      - redis
    state: present

# APT (Debian/Ubuntu)
- name: Install packages
  ansible.builtin.apt:
    name:
      - nginx
      - python3-pip
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Add APT repository
  ansible.builtin.apt_repository:
    repo: "deb https://apt.releases.hashicorp.com {{ ansible_distribution_release }} main"
    state: present
    filename: hashicorp

- name: Add APT key
  ansible.builtin.apt_key:
    url: https://apt.releases.hashicorp.com/gpg
    state: present

# YUM/DNF (RHEL/CentOS)
- name: Install packages
  ansible.builtin.dnf:
    name:
      - nginx
      - python3
    state: present

# pip
- name: Install Python packages
  ansible.builtin.pip:
    name:
      - boto3
      - requests
    virtualenv: /opt/app/venv
    virtualenv_python: python3
```

---

## 6.3 Service Management

```yaml
# Systemd service
- name: Ensure nginx is running and enabled
  ansible.builtin.systemd:
    name: nginx
    state: started
    enabled: true
    daemon_reload: true       # Run systemctl daemon-reload first

# Restart with conditional
- name: Restart application
  ansible.builtin.systemd:
    name: myapp
    state: restarted
  when: config_changed | default(false)

# Deploy systemd unit file
- name: Create systemd service
  ansible.builtin.template:
    src: myapp.service.j2
    dest: /etc/systemd/system/myapp.service
    owner: root
    mode: '0644'
  notify:
    - Reload systemd
    - Restart myapp

# Wait for service to be ready
- name: Wait for application port
  ansible.builtin.wait_for:
    port: 8080
    host: "{{ ansible_host }}"
    delay: 5
    timeout: 60
```

---

## 6.4 User and Group Management

```yaml
- name: Create application group
  ansible.builtin.group:
    name: appgroup
    gid: 1500
    state: present

- name: Create application user
  ansible.builtin.user:
    name: appuser
    uid: 1500
    group: appgroup
    groups: [adm, docker]
    shell: /bin/bash
    home: /home/appuser
    create_home: true
    system: false
    password: "{{ user_password | password_hash('sha512') }}"
    update_password: on_create    # Only set password on creation

- name: Add SSH authorized key
  ansible.posix.authorized_key:
    user: deploy
    key: "{{ lookup('file', 'files/deploy_key.pub') }}"
    state: present
    exclusive: true              # Remove all other keys
```

---

## 6.5 Command Execution

```yaml
# command (no shell processing — safer)
- name: Check application version
  ansible.builtin.command:
    cmd: /opt/app/bin/version
  register: version
  changed_when: false

# shell (uses /bin/sh — supports pipes, redirects)
- name: Get disk usage
  ansible.builtin.shell:
    cmd: df -h / | tail -1 | awk '{print $5}'
  register: disk_usage
  changed_when: false

# script (copy and run a local script on remote)
- name: Run custom setup script
  ansible.builtin.script:
    cmd: scripts/setup.sh
    creates: /opt/app/.setup_complete    # Skip if file exists

# raw (no Python required — for bootstrap)
- name: Install Python on minimal image
  ansible.builtin.raw: apt-get install -y python3
  when: ansible_python_interpreter is not defined

# expect (interactive commands)
- name: Initialize application
  ansible.builtin.expect:
    command: /opt/app/bin/init
    responses:
      "Enter admin email:": "admin@example.com"
      "Enter password:": "{{ admin_password }}"
      "Confirm:": "yes"
```

---

## 6.6 Network and HTTP

```yaml
# HTTP request
- name: Call API endpoint
  ansible.builtin.uri:
    url: "https://api.example.com/v1/deploy"
    method: POST
    headers:
      Authorization: "Bearer {{ api_token }}"
      Content-Type: application/json
    body_format: json
    body:
      version: "{{ app_version }}"
      environment: "{{ env }}"
    status_code: [200, 201]
    timeout: 30
  register: api_response

# Wait for port
- name: Wait for application to start
  ansible.builtin.wait_for:
    host: "{{ ansible_host }}"
    port: 8080
    state: started
    delay: 5
    timeout: 120

# Wait for URL
- name: Wait for health endpoint
  ansible.builtin.uri:
    url: "http://localhost:8080/health"
    status_code: 200
  retries: 30
  delay: 5
  register: result
  until: result.status == 200

# Firewall (UFW)
- name: Allow SSH
  community.general.ufw:
    rule: allow
    port: "22"
    proto: tcp

- name: Allow application ports
  community.general.ufw:
    rule: allow
    port: "{{ item }}"
    proto: tcp
  loop:
    - "80"
    - "443"
    - "8080"
```

---

## 6.7 Docker Modules

```yaml
# Manage Docker containers
- name: Run Redis container
  community.docker.docker_container:
    name: redis
    image: redis:7-alpine
    state: started
    restart_policy: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    memory: 512m
    cpus: 0.5

# Build Docker image
- name: Build application image
  community.docker.docker_image:
    name: myapp
    tag: "{{ app_version }}"
    source: build
    build:
      path: /opt/app
      dockerfile: Dockerfile
      pull: true
    push: true
    repository: registry.example.com/myapp

# Docker Compose
- name: Deploy stack with docker compose
  community.docker.docker_compose_v2:
    project_src: /opt/app
    state: present
    pull: always
```

---

## 6.8 Kubernetes Modules

```yaml
# Apply manifest
- name: Deploy application to Kubernetes
  kubernetes.core.k8s:
    state: present
    definition:
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
        namespace: production
      spec:
        replicas: 3
        selector:
          matchLabels:
            app: web
        template:
          metadata:
            labels:
              app: web
          spec:
            containers:
              - name: web
                image: "myapp:{{ app_version }}"
                ports:
                  - containerPort: 8080

# Apply from file
- name: Apply Kubernetes manifests
  kubernetes.core.k8s:
    state: present
    src: /opt/k8s/deployment.yml

# Helm chart
- name: Deploy Helm chart
  kubernetes.core.helm:
    name: my-release
    chart_ref: bitnami/postgresql
    release_namespace: databases
    create_namespace: true
    values:
      auth:
        postgresPassword: "{{ db_password }}"

# Wait for rollout
- name: Wait for deployment to complete
  kubernetes.core.k8s_info:
    api_version: apps/v1
    kind: Deployment
    name: web
    namespace: production
  register: deploy_info
  until:
    - deploy_info.resources[0].status.readyReplicas is defined
    - deploy_info.resources[0].status.readyReplicas == deploy_info.resources[0].spec.replicas
  retries: 30
  delay: 10
```

---

## 6.9 Windows Modules

```yaml
# Install Windows feature
- name: Install IIS
  ansible.windows.win_feature:
    name: Web-Server
    state: present
    include_management_tools: true

# Windows service
- name: Ensure service is running
  ansible.windows.win_service:
    name: W3SVC
    state: started
    start_mode: auto

# Copy file on Windows
- name: Deploy application config
  ansible.windows.win_copy:
    src: files/web.config
    dest: C:\inetpub\wwwroot\web.config

# PowerShell execution
- name: Run PowerShell script
  ansible.windows.win_powershell:
    script: |
      $services = Get-Service | Where-Object { $_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic' }
      foreach ($svc in $services) {
        Start-Service $svc.Name
      }
      $services | Select-Object Name, Status | ConvertTo-Json
  register: ps_result

# Windows registry
- name: Set registry value
  ansible.windows.win_regedit:
    path: HKLM:\SOFTWARE\MyApp
    name: Version
    data: "{{ app_version }}"
    type: string

# Windows scheduled task
- name: Create scheduled task
  community.windows.win_scheduled_task:
    name: DailyBackup
    actions:
      - path: C:\Scripts\backup.ps1
    triggers:
      - type: daily
        start_boundary: '2025-01-01T02:00:00'
    username: SYSTEM
    state: present
```

---

*Next: [Part 7 — Ansible for Cloud and Containers](07-cloud-and-containers.md)*
