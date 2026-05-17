# Ansible Knowledge Base — Index

> A comprehensive reference for infrastructure automation with Ansible, from fundamentals through advanced enterprise patterns.

---

## Table of Contents

1. [History and Fundamentals](01-history-and-fundamentals.md) — Origins, architecture, agentless model, control node vs managed nodes, inventory, SSH/WinRM
2. [Core Concepts and Language](02-core-concepts.md) — Playbooks, plays, tasks, modules, handlers, variables, facts, Jinja2 templating, conditionals, loops
3. [Inventory and Host Management](03-inventory.md) — Static/dynamic inventory, groups, host_vars/group_vars, patterns, plugins, cloud inventory
4. [Roles and Collections](04-roles-and-collections.md) — Role structure, Galaxy, collections, namespacing, dependency management, Ansible Content Navigator
5. [Advanced Playbook Patterns](05-advanced-playbooks.md) — Blocks, error handling, delegation, serial/forks, strategies, async, vault, includes vs imports, tags
6. [Modules Deep Dive](06-modules.md) — Core modules (file, copy, template, service, package, user, command, shell, uri, git, docker, k8s), cloud modules, Windows modules
7. [Ansible for Cloud and Containers](07-cloud-and-containers.md) — AWS, Azure, GCP modules, Terraform integration, Docker, Kubernetes, EKS/AKS provisioning
8. [Testing and CI/CD](08-testing-and-cicd.md) — Molecule, ansible-lint, yamllint, check mode, diff mode, CI/CD pipelines, AWX/AAP
9. [Enterprise Patterns and AWX/AAP](09-enterprise-patterns.md) — Ansible Automation Platform, AWX, execution environments, RBAC, surveys, workflows, mesh architecture
10. [Troubleshooting and Performance](10-troubleshooting-and-performance.md) — Debugging, verbosity, callback plugins, profiling, SSH pipelining, mitogen, fact caching, large-scale optimization
