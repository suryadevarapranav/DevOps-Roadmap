# Part 10: Troubleshooting and Performance

---

## 10.1 Debugging

### Verbosity Levels

```bash
ansible-playbook site.yml -v        # Show task results
ansible-playbook site.yml -vv       # Show task input parameters
ansible-playbook site.yml -vvv      # Show SSH connection details
ansible-playbook site.yml -vvvv     # Show connection plugin debug (full SSH)
```

### Debug Module

```yaml
- name: Print variable value
  ansible.builtin.debug:
    var: my_variable

- name: Print formatted message
  ansible.builtin.debug:
    msg: "Host {{ inventory_hostname }} has IP {{ ansible_host }} and {{ ansible_memtotal_mb }}MB RAM"

- name: Print variable type
  ansible.builtin.debug:
    msg: "{{ my_variable | type_debug }}"

- name: Conditional debug
  ansible.builtin.debug:
    msg: "WARNING: Disk usage at {{ disk_pct }}%"
  when: disk_pct | int > 80
```

### Debugging Strategies

```yaml
# Pause for inspection
- name: Pause for manual inspection
  ansible.builtin.pause:
    prompt: "Check the server state, press Enter to continue"

# Dump all variables
- name: Show all facts
  ansible.builtin.debug:
    var: ansible_facts

- name: Show all hostvars for current host
  ansible.builtin.debug:
    var: hostvars[inventory_hostname]

# Step-by-step execution
# ansible-playbook site.yml --step
# (prompts before each task: y/n/c)

# Start at a specific task
# ansible-playbook site.yml --start-at-task="Deploy configuration"
```

---

## 10.2 Callback Plugins for Profiling

```ini
# ansible.cfg
[defaults]
callbacks_enabled = timer, profile_tasks, profile_roles
stdout_callback = yaml
```

| Callback | Purpose |
|----------|---------|
| `timer` | Total playbook execution time |
| `profile_tasks` | Per-task execution time (find slow tasks) |
| `profile_roles` | Per-role execution time |
| `yaml` | Human-readable YAML output instead of JSON |
| `json` | Machine-parseable JSON output |
| `log_plays` | Log playbook output to files |
| `mail` | Send email on play completion |
| `slack` | Send notifications to Slack |

### profile_tasks Output Example

```
Wednesday 15 March 2025  14:30:00 +0000 (0:00:01.234)       0:02:15.678 ******
===============================================================================
Install packages ------------------------------------------ 45.23s
Deploy application config --------------------------------- 12.67s
Run database migration ------------------------------------- 8.45s
Restart application ---------------------------------------- 3.21s
Gather facts ----------------------------------------------- 2.89s
Verify health check ---------------------------------------- 1.56s
```

---

## 10.3 Performance Optimization

### SSH Pipelining

The single most impactful performance setting. Eliminates the overhead of creating a temporary file on the remote host for each task.

```ini
# ansible.cfg
[ssh_connection]
pipelining = True
```

**Requires**: `requiretty` must NOT be set in `/etc/sudoers` on managed nodes. If you see `sudo: sorry, you must have a tty to run sudo`, add `Defaults !requiretty` to sudoers.

### Forks (Parallelism)

```ini
# ansible.cfg
[defaults]
forks = 50          # Default is 5 — way too low for any real environment
```

### SSH Connection Reuse

```ini
# ansible.cfg
[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o PreferredAuthentications=publickey
```

### Fact Caching

```ini
# ansible.cfg — JSON file cache
[defaults]
gathering = smart                              # Only gather if cache expired
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400                   # 24 hours

# Or Redis cache (shared across control nodes)
fact_caching = redis
fact_caching_connection = redis://redis.example.com:6379/0
fact_caching_timeout = 86400
```

### Disable Fact Gathering When Not Needed

```yaml
- hosts: webservers
  gather_facts: false          # Skip setup module — saves 2-5 seconds per host
  tasks:
    - name: Quick config push
      ansible.builtin.copy:
        src: app.conf
        dest: /etc/app/app.conf
```

### Free Strategy

```yaml
- hosts: webservers
  strategy: free              # Each host runs independently, no waiting
  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name: nginx
```

### Batch Module Calls

```yaml
# SLOW: Loop calls module once per item
- name: Install packages (slow)
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - python3
    - redis

# FAST: Single module call with list
- name: Install packages (fast)
  ansible.builtin.apt:
    name:
      - nginx
      - python3
      - redis
    state: present
```

### Mitogen Strategy Plugin

Mitogen replaces Ansible's SSH-and-temp-file execution with a persistent Python process on managed nodes. Can provide 2-7x speedup.

```bash
pip install mitogen

# ansible.cfg
[defaults]
strategy_plugins = /path/to/mitogen/ansible_mitogen/plugins/strategy
strategy = mitogen_linear
```

### Async for Long Tasks

```yaml
# Run on all hosts simultaneously, don't wait
- name: Update all packages (takes 5+ minutes)
  ansible.builtin.apt:
    upgrade: dist
  async: 600
  poll: 0
  register: apt_update

# Do other work...

# Then collect results
- name: Wait for updates
  ansible.builtin.async_status:
    jid: "{{ apt_update.ansible_job_id }}"
  register: result
  until: result.finished
  retries: 60
  delay: 10
```

---

## 10.4 Performance Tuning Summary

| Technique | Impact | Effort |
|-----------|--------|--------|
| SSH pipelining | 30-50% faster | Config change |
| Increase forks | Linear speedup with host count | Config change |
| SSH ControlPersist | 20-30% faster | Config change |
| Fact caching | 2-5s per host per run | Config change |
| Disable gather_facts | 2-5s per host | Per-play change |
| Free strategy | Faster overall, no sync points | Per-play change |
| Batch module calls (lists) | 5-10x per task | Code change |
| Mitogen | 2-7x overall | Plugin install |
| Async tasks | Parallel long operations | Code change |

---

## 10.5 Common Errors and Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `Permission denied (publickey)` | SSH key not accepted | Verify key, check `ansible_user`, `ansible_ssh_private_key_file` |
| `No such file or directory: python` | Python not found on managed node | Set `ansible_python_interpreter: /usr/bin/python3` |
| `Timeout waiting for privilege escalation` | sudo password required | Use `--ask-become-pass` or configure NOPASSWD sudo |
| `MODULE FAILURE` with no output | Module crashed | Run with `-vvv`, check Python version on remote |
| `The field 'args' has an invalid value` | YAML syntax error | Check quoting, especially with `{{ }}` at start of line |
| `Vault password required` | Encrypted content without vault pass | Add `--vault-password-file` or `--ask-vault-pass` |
| `Could not match supplied host pattern` | Host not in inventory | Check inventory, spelling, group membership |
| `Unexpected templating type error` | Undefined variable | Add `| default('')` or check `when: var is defined` |
| `msg: 'Aborting, target uses selinux'` | SELinux module missing | Install `libselinux-python3` on managed node |
| Handler not running | Notify name mismatch, or task didn't report changed | Verify handler name matches exactly, check `changed_when` |

---

*This completes the Ansible Knowledge Base.*

*Return to [Index](00-index.md)*
