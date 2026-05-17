# Part 8: Testing and CI/CD

---

## 8.1 Linting and Static Analysis

### ansible-lint

```bash
pip install ansible-lint

# Run linter
ansible-lint playbooks/ roles/

# Fix automatically
ansible-lint --fix playbooks/

# With specific profile (min, basic, moderate, safety, shared, production)
ansible-lint -p production playbooks/
```

```yaml
# .ansible-lint
profile: production
exclude_paths:
  - .cache/
  - .github/
  - molecule/
skip_list:
  - yaml[line-length]
  - name[casing]
warn_list:
  - experimental
enable_list:
  - fqcn
  - no-changed-when
```

### yamllint

```yaml
# .yamllint.yml
extends: default
rules:
  line-length:
    max: 120
    level: warning
  truthy:
    allowed-values: ['true', 'false', 'yes', 'no']
  comments:
    min-spaces-from-content: 1
  indentation:
    spaces: 2
    indent-sequences: consistent
```

---

## 8.2 Molecule (Role Testing)

Molecule provides a framework for testing Ansible roles in isolated environments.

```bash
pip install molecule molecule-docker molecule-vagrant

# Create new role with Molecule
molecule init role my_namespace.my_role --driver-name docker

# Run full test sequence
molecule test

# Step-by-step
molecule create      # Create instances
molecule converge    # Run playbook
molecule verify      # Run verification tests
molecule destroy     # Tear down
molecule login       # SSH into test instance
```

### Molecule Configuration

```yaml
# molecule/default/molecule.yml
---
dependency:
  name: galaxy
  options:
    requirements-file: requirements.yml

driver:
  name: docker

platforms:
  - name: ubuntu-22
    image: geerlingguy/docker-ubuntu2204-ansible
    pre_build_image: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    cgroupns_mode: host
    privileged: true
    command: /usr/sbin/init

  - name: rhel-9
    image: geerlingguy/docker-rockylinux9-ansible
    pre_build_image: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    cgroupns_mode: host
    privileged: true
    command: /usr/sbin/init

provisioner:
  name: ansible
  playbooks:
    converge: converge.yml
    verify: verify.yml
  inventory:
    group_vars:
      all:
        http_port: 8080
        app_env: test

verifier:
  name: ansible
```

```yaml
# molecule/default/converge.yml
---
- name: Converge
  hosts: all
  become: true
  roles:
    - role: my_namespace.my_role
      vars:
        http_port: 8080
```

```yaml
# molecule/default/verify.yml
---
- name: Verify
  hosts: all
  become: true
  tasks:
    - name: Check nginx is installed
      ansible.builtin.package:
        name: nginx
        state: present
      check_mode: true
      register: pkg
      failed_when: pkg.changed

    - name: Check nginx is running
      ansible.builtin.systemd:
        name: nginx
        state: started
      check_mode: true
      register: svc
      failed_when: svc.changed

    - name: Check nginx responds on configured port
      ansible.builtin.uri:
        url: "http://localhost:{{ http_port }}"
        status_code: [200, 301, 302]

    - name: Check config file permissions
      ansible.builtin.stat:
        path: /etc/nginx/nginx.conf
      register: config
      failed_when:
        - config.stat.mode != '0644'
        - config.stat.pw_name != 'root'
```

---

## 8.3 Check Mode and Diff Mode

```bash
# Check mode (dry run — show what would change)
ansible-playbook site.yml --check

# Diff mode (show file changes)
ansible-playbook site.yml --diff

# Both together (most useful for review)
ansible-playbook site.yml --check --diff

# Limit to specific tags
ansible-playbook site.yml --check --diff --tags config
```

```yaml
# Force a task to always run even in check mode
- name: Gather required information
  ansible.builtin.command: /opt/app/bin/version
  register: current_version
  check_mode: false              # Always runs
  changed_when: false

# Skip a task in check mode
- name: Destructive database operation
  ansible.builtin.command: /opt/app/bin/migrate.sh
  when: not ansible_check_mode
```

---

## 8.4 CI/CD Pipeline Integration

### GitHub Actions

```yaml
# .github/workflows/ansible.yml
name: Ansible CI
on:
  push:
    branches: [main]
    paths: ['ansible/**']
  pull_request:
    branches: [main]
    paths: ['ansible/**']

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install ansible-core ansible-lint yamllint
      - run: yamllint ansible/
      - run: ansible-lint ansible/

  molecule:
    needs: lint
    runs-on: ubuntu-latest
    strategy:
      matrix:
        role:
          - common
          - nginx
          - postgresql
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install molecule molecule-docker ansible-core
      - run: cd ansible/roles/${{ matrix.role }} && molecule test

  deploy-staging:
    needs: molecule
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install ansible-core boto3
      - run: ansible-galaxy install -r requirements.yml
      - run: |
          ansible-playbook -i inventory/staging site.yml \
            --vault-password-file <(echo "${{ secrets.VAULT_PASSWORD }}")
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### Jenkins Pipeline

```groovy
pipeline {
    agent { label 'ansible' }

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'])
        string(name: 'LIMIT', defaultValue: 'all')
        string(name: 'TAGS', defaultValue: 'all')
    }

    stages {
        stage('Lint') {
            steps {
                sh 'ansible-lint playbooks/'
            }
        }

        stage('Dry Run') {
            steps {
                withCredentials([file(credentialsId: 'ansible-vault', variable: 'VAULT_FILE')]) {
                    sh """
                        ansible-playbook -i inventory/${params.ENVIRONMENT} site.yml \
                            --check --diff \
                            --vault-password-file ${VAULT_FILE} \
                            --limit '${params.LIMIT}' \
                            --tags '${params.TAGS}'
                    """
                }
            }
        }

        stage('Approval') {
            when { expression { params.ENVIRONMENT == 'production' } }
            steps {
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([file(credentialsId: 'ansible-vault', variable: 'VAULT_FILE')]) {
                    sh """
                        ansible-playbook -i inventory/${params.ENVIRONMENT} site.yml \
                            --vault-password-file ${VAULT_FILE} \
                            --limit '${params.LIMIT}' \
                            --tags '${params.TAGS}'
                    """
                }
            }
        }
    }
}
```

---

*Next: [Part 9 — Enterprise Patterns and AWX/AAP](09-enterprise-patterns.md)*
