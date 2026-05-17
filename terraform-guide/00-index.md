# Terraform Knowledge Base — Index

> A comprehensive reference for infrastructure as code with Terraform, from fundamentals through advanced enterprise patterns.

---

## Table of Contents

1. [History and Fundamentals](01-history-and-fundamentals.md) — Origins, HashiCorp, HCL, IaC philosophy, Terraform vs alternatives, OpenTofu fork, BSL controversy
2. [Architecture and Internals](02-architecture-and-internals.md) — Core workflow, providers, state, plan/apply cycle, dependency graph, provider protocol, plugin architecture
3. [HCL Language Deep Dive](03-hcl-language.md) — Resources, data sources, variables, outputs, locals, expressions, functions, type system, dynamic blocks, meta-arguments
4. [State Management](04-state-management.md) — State file anatomy, remote backends (S3, Azure, GCS), state locking, import, move, taint, workspaces, state security
5. [Modules](05-modules.md) — Module structure, inputs/outputs, composition patterns, versioning, registry, best practices, testing
6. [Provider Deep Dives](06-providers.md) — AWS, Azure, GCP, Kubernetes provider — key resources, patterns, authentication
7. [Advanced Patterns](07-advanced-patterns.md) — for_each vs count, dynamic blocks, provider aliases, moved blocks, custom conditions, provisioners, data-driven infrastructure
8. [Testing and Validation](08-testing.md) — terraform validate, plan analysis, Terratest, terraform test (native), policy as code (Sentinel, OPA), CI/CD integration
9. [Enterprise Patterns](09-enterprise-patterns.md) — Terraform Cloud/Enterprise, workspaces strategy, team workflows, drift detection, cost estimation, private registries
10. [Operations and Troubleshooting](10-operations.md) — Debugging, state surgery, provider issues, performance, upgrade strategies, security best practices
