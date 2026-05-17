# Part 1: History and Fundamentals

---

## 1.1 History

### Origins

Ansible was created by **Michael DeHaan** in 2012. DeHaan had previously built Cobbler (a Linux provisioning tool) and worked on Func (Fedora Unified Network Controller) at Red Hat. He was frustrated by the complexity of existing configuration management tools — Puppet required an agent and a Ruby DSL, Chef required Ruby programming knowledge, and both demanded complex PKI infrastructure. DeHaan's vision was radical simplicity: **agentless, SSH-based, YAML-driven**.

The name "Ansible" comes from Ursula K. Le Guin's science fiction novel *Rocannon's World* (1966), where an "ansible" is a device that enables instantaneous communication across any distance. The metaphor is apt: Ansible communicates with remote machines instantly, without intermediaries.

### Timeline

| Year | Event |
|------|-------|
| **2012** | Michael DeHaan releases Ansible 0.0.1 on GitHub. Agentless, SSH-only. |
| **2013** | Ansible, Inc. founded. AnsibleWorks launched (later AWX). Rapid community growth. |
| **2014** | Ansible Galaxy launched (role sharing). Ansible Tower (commercial AWX) released. |
| **2015** | **Red Hat acquires Ansible, Inc.** for ~$150M. Ansible 2.0 released (major rewrite, improved variable precedence, blocks). |
| **2016** | Ansible 2.2 — Windows support via WinRM matures. Network automation modules added. |
| **2017** | Ansible 2.4 — Ansible Vault improvements, `include_role` and `import_role` distinction. |
| **2018** | Ansible 2.5 — Collections concept introduced. `ansible-config` CLI. Fully qualified collection names (FQCNs). |
| **2019** | Ansible 2.8-2.9 — Last monolithic releases. AWX open-sourced. |
| **2020** | **Major split**: `ansible-base` 2.10 (core engine) vs. `ansible` (community collections package). Introduces Ansible Collections as the primary distribution model. |
| **2021** | `ansible-core` 2.11+ (renamed from ansible-base). Ansible Automation Platform 2.0 (execution environments, containerized architecture). |
| **2022** | ansible-core 2.13. Execution Environments become standard. Event-Driven Ansible (EDA) announced. |
| **2023** | ansible-core 2.15. Ansible Lightspeed (AI-assisted playbook generation) with IBM watsonx Code Assistant. |
| **2024** | ansible-core 2.16-2.17. Ansible Automation Platform 2.4+. EDA GA. Lightspeed GA. |
| **2025** | ansible-core 2.18. Focus on cloud-native integration, GitOps patterns, and AI-assisted automation. |

### The Collections Split (2020)

Before 2.10, Ansible was a single massive package with 3,000+ modules. This became unmaintainable. The split:

| Package | What It Contains |
|---------|-----------------|
| `ansible-core` | Engine, core modules (file, copy, template, command, etc.), plugin system, CLI tools |
| `ansible` (meta-package) | `ansible-core` + curated community collections |
| Individual collections | E.g., `amazon.aws`, `azure.azcollection`, `community.general` — independently versioned |

### Ansible vs. Competitors

| Feature | Ansible | Puppet | Chef | SaltStack |
|---------|---------|--------|------|-----------|
| Architecture | Agentless (SSH/WinRM) | Agent + Master | Agent + Server | Agent + Master (or agentless) |
| Language | YAML (declarative) | Puppet DSL (declarative) | Ruby DSL (imperative) | YAML + Jinja2 |
| Learning Curve | Low | Medium | High | Medium |
| State Management | Stateless (no drift DB) | Stateful (PuppetDB) | Stateful (Chef Server) | Stateful (returners) |
| Idempotency | Module-dependent | Built-in (resource model) | Built-in (resource model) | Module-dependent |
| Windows | WinRM / SSH | Native agent | Native agent | Agent |
| Best For | Multi-purpose automation, ad-hoc ops | Long-running config enforcement | Developer-heavy orgs | Large-scale, event-driven |

---

## 1.2 Architecture

### Agentless Model

```
┌────────────────┐         SSH / WinRM          ┌────────────────┐
│  Control Node  │ ─────────────────────────────►│  Managed Node  │
│                │         (push model)          │  (no agent)    │
│  - ansible     │                               │                │
│  - ansible-core│  1. Connect via SSH/WinRM     │  - Python 3    │
│  - python 3    │  2. Copy module to /tmp       │  - (that's it) │
│  - collections │  3. Execute module            │                │
│  - inventory   │  4. Return JSON result        │                │
│  - playbooks   │  5. Clean up                  │                │
└────────────────┘                               └────────────────┘
```

**Why agentless matters**:
- No agent to install, update, or secure on every managed node.
- No persistent daemon consuming resources.
- No PKI infrastructure to manage.
- No listening port on managed nodes (attack surface reduction).
- Works with any machine you can SSH into.

### How Ansible Executes a Task

```
1. Read playbook (YAML)
2. Parse inventory (which hosts?)
3. Gather facts (setup module)     ← can be disabled with gather_facts: false
4. For each task:
   a. Template the module + arguments using Jinja2
   b. Generate a self-contained Python script
   c. Transfer script to managed node (/tmp/.ansible-*)
   d. Execute script on managed node
   e. Capture JSON output (changed, failed, msg, etc.)
   f. Delete script from managed node
5. Report results
```

### Control Node Requirements

| Requirement | Details |
|------------|---------|
| OS | Linux, macOS, WSL2 (not native Windows) |
| Python | 3.10+ (for ansible-core 2.16+) |
| SSH client | OpenSSH recommended |
| Installation | `pip install ansible` or `pip install ansible-core` |

### Managed Node Requirements

| Requirement | Details |
|------------|---------|
| SSH | OpenSSH server (Linux/macOS) or WinRM (Windows) |
| Python | 3.6+ on the managed node (for most modules) |
| Exceptions | `raw` and `script` modules work without Python |

---

## 1.3 Core Components

```
                      Ansible Architecture
                      
  Playbook ──► Play ──► Task ──► Module
     │           │                  │
     │           ├── hosts          ├── file
     │           ├── vars           ├── copy
     │           ├── roles          ├── template
     │           └── handlers       ├── service
     │                              ├── package
     ├── Inventory                  ├── user
     │   ├── Static (INI/YAML)     ├── command
     │   └── Dynamic (plugin)      ├── uri
     │                              └── ... (thousands)
     ├── Variables
     │   ├── host_vars/
     │   ├── group_vars/
     │   ├── role defaults
     │   └── extra vars (-e)
     │
     └── Vault (encrypted secrets)
```

### Key Terminology

| Term | Definition |
|------|-----------|
| **Control Node** | Machine where Ansible is installed and playbooks are executed from |
| **Managed Node** | Remote machine managed by Ansible (also called "host") |
| **Inventory** | List of managed nodes, organized into groups |
| **Playbook** | YAML file containing one or more plays |
| **Play** | Maps a group of hosts to a set of tasks |
| **Task** | Single unit of work (calls one module) |
| **Module** | Unit of code that Ansible executes (e.g., `ansible.builtin.copy`) |
| **Role** | Reusable package of tasks, handlers, templates, files, and vars |
| **Collection** | Packaging format for distributing roles, modules, and plugins |
| **Handler** | Task triggered only when notified by another task (e.g., restart service) |
| **Fact** | System information gathered from managed nodes (OS, IP, memory, etc.) |
| **Vault** | Encryption mechanism for sensitive data in playbooks and vars |
| **Galaxy** | Public hub for sharing roles and collections |
| **AWX** | Open-source web UI and REST API for Ansible (upstream of Ansible Tower/AAP) |
| **AAP** | Ansible Automation Platform — Red Hat's enterprise product |

---

## 1.4 Installation

```bash
# Recommended: virtual environment
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate

# Install full package (core + community collections)
pip install ansible

# Or just the core engine
pip install ansible-core

# Verify
ansible --version
ansible-community --version    # Only with full ansible package

# Install specific collections
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install azure.azcollection
ansible-galaxy collection install community.general
```

### Configuration Hierarchy

Ansible looks for configuration in this order (first found wins):

```
1. ANSIBLE_CONFIG environment variable (path to a config file)
2. ./ansible.cfg (current directory)
3. ~/.ansible.cfg (home directory)
4. /etc/ansible/ansible.cfg (system-wide)
```

```ini
# ansible.cfg (minimal production config)
[defaults]
inventory = ./inventory
roles_path = ./roles
collections_path = ./collections
remote_user = deploy
private_key_file = ~/.ssh/ansible_ed25519
host_key_checking = False
retry_files_enabled = False
stdout_callback = yaml
callbacks_enabled = timer, profile_tasks
forks = 50
timeout = 30
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o PreferredAuthentications=publickey
```

---

## 1.5 First Steps — Ad-Hoc Commands

```bash
# Ping all hosts (test connectivity)
ansible all -m ping

# Ping a specific group
ansible webservers -m ping

# Run a command
ansible all -m command -a "uptime"
ansible all -m shell -a "df -h | grep /dev/sda"

# Copy a file
ansible webservers -m copy -a "src=./app.conf dest=/etc/app/app.conf owner=root mode=0644"

# Install a package
ansible webservers -m apt -a "name=nginx state=present" --become

# Restart a service
ansible webservers -m service -a "name=nginx state=restarted" --become

# Gather facts
ansible webservers -m setup
ansible webservers -m setup -a "filter=ansible_distribution*"

# Ad-hoc with specific inventory
ansible -i inventory/production all -m ping

# Limit to specific hosts
ansible all -m ping --limit "web01,web02"

# Check mode (dry run)
ansible webservers -m apt -a "name=nginx state=present" --become --check
```

---

*Next: [Part 2 — Core Concepts and Language](02-core-concepts.md)*
