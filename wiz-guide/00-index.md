# Wiz Cloud Security Platform - Knowledge Base Index

## Overview
This knowledge base provides comprehensive technical documentation for Wiz, the cloud-native application protection platform (CNAPP) that has revolutionized cloud security since its founding in 2020.

## Target Audience
Principal staff architects, security architects, cloud security engineers, and senior technical leaders responsible for enterprise cloud security strategy and implementation.

## Guide Structure

### Part 1: History and Fundamentals
**File:** `01-history-and-fundamentals.md`

- Company origins and founding team background
- Market disruption and growth trajectory
- Core architectural principles and design philosophy
- Competitive landscape analysis
- CNAPP category definition and positioning
- Deployment model and infrastructure

### Part 2: Core Capabilities
**File:** `02-core-capabilities.md`

- Cloud Security Posture Management (CSPM)
- Agentless Vulnerability Management
- Cloud Infrastructure Entitlement Management (CIEM)
- Data Security Posture Management (DSPM)
- Container and Kubernetes Security
- Infrastructure as Code (IaC) Scanning
- Wiz Security Graph and Attack Path Analysis
- Runtime Sensor capabilities

### Part 3: Operations and Integration
**File:** `03-operations-and-integration.md`

- Security Graph issue management
- Project and subscription architecture
- Role-Based Access Control (RBAC)
- Policy and rules engine
- Automation and orchestration
- CLI and Terraform provider usage
- CI/CD pipeline integration
- API reference and examples
- Compliance framework mapping
- Reporting and dashboard configuration
- Wiz Defend runtime protection

## Key Concepts

### Wiz Security Graph
The foundational technology that enables cross-cloud asset relationships, toxic combination detection, and attack path visualization across your entire cloud estate.

### Agentless Scanning
Wiz's differentiating approach that provides deep visibility without deploying agents, using read-only API access and disk scanning via cloud-native capabilities.

### Toxic Combinations
Security findings that, when combined, create exploitable attack paths - a key innovation in risk prioritization.

## Document Conventions

- **Code blocks:** Inline examples use `monospace`
- **API endpoints:** Full REST API paths provided
- **CLI commands:** Prefixed with `$` for shell commands
- **JSON/YAML:** Formatted examples for configuration
- **Architecture diagrams:** ASCII art for text-based diagrams

## Prerequisites for Implementation

- Cloud provider access (AWS, Azure, GCP, or multi-cloud)
- Read-only API credentials for target cloud accounts
- Network connectivity to Wiz SaaS platform
- Understanding of cloud IAM and security concepts
- Familiarity with Kubernetes and container technologies (for container security)

## Version Information

This guide reflects Wiz platform capabilities as of Q2 2025. The platform receives continuous updates, so consult official Wiz documentation for the latest features.

## Related Resources

- Wiz Official Documentation: https://docs.wiz.io
- Wiz API Reference: https://docs.wiz.io/wiz-docs/api
- Wiz Community: https://community.wiz.io
- Wiz Terraform Provider: https://registry.terraform.io/providers/AxtonGrams/wiz/latest

## Navigation

- **Next:** [Part 1 - History and Fundamentals](01-history-and-fundamentals.md)
- [Part 2 - Core Capabilities](02-core-capabilities.md)
- [Part 3 - Operations and Integration](03-operations-and-integration.md)
