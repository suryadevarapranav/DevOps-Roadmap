# Prometheus Knowledge Base - Complete Guide

## Overview

This comprehensive guide covers Prometheus monitoring from foundational concepts to advanced production operations. Written for principal staff architects and senior engineers who need deep technical understanding of metrics collection, querying, alerting, and scaling.

## Target Audience

- Principal/Staff Engineers architecting observability platforms
- SREs managing large-scale Prometheus deployments
- Platform engineers implementing monitoring infrastructure
- DevOps leaders designing cloud-native observability

## Prerequisites

- Strong understanding of time-series data concepts
- Experience with distributed systems
- Familiarity with Kubernetes and cloud infrastructure
- Basic knowledge of HTTP and service discovery mechanisms

## Guide Structure

### Part 1: History and Fundamentals
**File:** `01-history-and-fundamentals.md`

- Prometheus origins at SoundCloud (2012-2015)
- CNCF graduation journey and ecosystem evolution
- Core architecture principles: pull-based model rationale
- Time-Series Database (TSDB) internals overview
- Metric types deep dive: counter, gauge, histogram, summary
- Data model: metrics, labels, samples, cardinality
- Service discovery fundamentals
- Instrumentation library ecosystem
- Comparative analysis: Prometheus vs InfluxDB, Datadog, VictoriaMetrics, Mimir
- Deployment topology patterns

**Key Takeaways:**
- Why pull beats push for reliability
- When to use each metric type
- Label cardinality implications
- Architecture decision trade-offs

### Part 2: PromQL Mastery
**File:** `02-promql.md`

- Query language fundamentals: instant vs range vectors
- Metric selectors: exact match, regex, negative matching
- Aggregation operators with production examples
- Binary operators and vector arithmetic
- Vector matching: one-to-one, many-to-one, many-to-many
- 50+ production-ready query patterns organized by use case:
  - Rate calculations and derivatives
  - Percentile computations with histograms
  - Prediction and trending functions
  - Label manipulation and time-based operations
  - Subquery patterns for complex analysis
- Performance optimization techniques
- Common anti-patterns and pitfalls

**Key Takeaways:**
- Rate vs irate: when to use each
- Histogram quantile calculation mechanics
- Vector matching for complex JOINs
- Query performance optimization

### Part 3: Alerting and Recording Rules
**File:** `03-alerting-and-recording-rules.md`

- Recording rules: pre-aggregation strategy
- Naming conventions following best practices
- Aggregation patterns for multi-level rollups
- Alerting rules: structure and lifecycle
- Alert evaluation and "for" duration tuning
- Alertmanager architecture and routing
- Grouping, inhibition, and silence mechanisms
- Multi-channel notification: email, Slack, PagerDuty, OpsGenie, webhook
- Alert fatigue reduction strategies
- SLO-based alerting: error budgets and burn rates
- Multi-burn-rate alerting for balanced precision/recall
- Complete production examples with runbooks

**Key Takeaways:**
- Recording rules reduce query load
- For-duration prevents alert flapping
- Routing trees enable team-based escalation
- SLO alerting aligns with user experience

### Part 4: Service Discovery and Exporters
**File:** `04-service-discovery-and-exporters.md`

- Service discovery mechanisms: kubernetes_sd, ec2_sd, consul_sd, file_sd, dns_sd
- Relabeling deep dive: __meta label extraction
- Relabeling actions: replace, keep, drop, labelmap, labeldrop, labelkeep
- Multi-stage relabeling pipelines
- Essential exporters:
  - node_exporter: system metrics
  - blackbox_exporter: probing and connectivity
  - mysqld_exporter, postgres_exporter: database metrics
  - redis_exporter: cache metrics
  - kube-state-metrics: Kubernetes object state
  - cAdvisor: container resource metrics
- Writing custom exporters: client library patterns
- Push Gateway: use cases and anti-patterns
- Exporter best practices and common pitfalls

**Key Takeaways:**
- Service discovery eliminates manual config
- Relabeling is the Swiss Army knife
- Choose the right exporter for each integration
- Push Gateway for batch jobs only

### Part 5: Operations and Scaling
**File:** `05-operations-and-scaling.md`

- TSDB internals: blocks, WAL, compaction lifecycle
- Storage retention and disk management
- Memory architecture: head block, mmap'd blocks
- Capacity planning: cardinality estimation formulas
- Memory and disk sizing calculations
- Federation patterns: hierarchical and cross-service
- Remote write/read protocols
- Long-term storage solutions:
  - Thanos: architecture, components, deployment
  - Cortex/Mimir: multi-tenancy and horizontal scaling
  - VictoriaMetrics: performance characteristics
- Prometheus Operator on Kubernetes
- High availability: pairs, sharding, state replication
- Performance tuning: scrape intervals, sample limits
- Troubleshooting:
  - Cardinality explosion detection and mitigation
  - Slow query diagnosis
  - OOM (Out of Memory) root cause analysis
  - Scrape reliability issues

**Key Takeaways:**
- Cardinality is the primary cost driver
- 2-hour blocks balance performance and storage
- Remote write enables multi-cluster federation
- Thanos provides unlimited retention

### Part 6: Advanced Patterns and Production Readiness
**Topics covered across files:**

- Multi-cluster monitoring federation
- GitOps workflows for Prometheus config
- Security: authentication, authorization, TLS
- Backup and disaster recovery
- Upgrade strategies and version migration
- Cost optimization techniques
- Observability for Prometheus itself (meta-monitoring)
- Integration with tracing and logging
- Custom metrics pipelines
- Regulatory compliance and data retention

## Navigation Guide

### For Quick Reference
1. Start with `00-index.md` (this file)
2. Jump to specific sections using file + search

### For Learning Path
1. Read sequentially: 01 → 02 → 03 → 04 → 05
2. Practice PromQL queries in Part 2 on live Prometheus
3. Implement recording rules from Part 3
4. Deploy exporters from Part 4
5. Plan scaling strategy from Part 5

### For Specific Problems
- **Query performance slow?** → Part 2 (PromQL optimization) + Part 5 (cardinality)
- **Too many alerts?** → Part 3 (alert fatigue, SLO alerting)
- **Running out of disk?** → Part 5 (retention, compaction, long-term storage)
- **Need Kubernetes integration?** → Part 4 (kubernetes_sd, Operator)
- **Scaling beyond single instance?** → Part 5 (federation, Thanos, Mimir)

## Production Readiness Checklist

### Before Production Deployment
- [ ] Understand cardinality implications of label design
- [ ] Configure appropriate retention policies
- [ ] Set up Alertmanager with proper routing
- [ ] Implement recording rules for expensive queries
- [ ] Enable remote write for long-term storage
- [ ] Configure high availability pairs
- [ ] Set resource limits (memory, disk)
- [ ] Implement meta-monitoring (Prometheus monitoring Prometheus)
- [ ] Document runbooks for all critical alerts
- [ ] Test disaster recovery procedures

### Ongoing Operations
- [ ] Monitor cardinality trends weekly
- [ ] Review and tune alert thresholds monthly
- [ ] Audit recording rules for unused metrics
- [ ] Test Alertmanager routing changes in staging
- [ ] Validate backup restoration quarterly
- [ ] Review capacity projections monthly
- [ ] Update exporters for security patches
- [ ] Optimize slow queries (>10s)
- [ ] Remove stale service discovery configs
- [ ] Conduct chaos engineering drills

## Additional Resources

### Official Documentation
- Prometheus Docs: https://prometheus.io/docs/
- PromQL Basics: https://prometheus.io/docs/prometheus/latest/querying/basics/
- Best Practices: https://prometheus.io/docs/practices/

### Community
- CNCF Slack: #prometheus channel
- Prometheus Users Mailing List
- GitHub: https://github.com/prometheus/prometheus

### Tools
- PromLens: Query builder and visualizer
- promtool: CLI for validation and testing
- prom-top: Real-time query monitoring
- mimirtool: Mimir/Cortex management CLI

### Training
- PromCon talks: https://promcon.io/
- Robust Perception blog (Julius Volz)
- Grafana Labs training courses

## Document Conventions

### Code Blocks
```yaml
# YAML configuration examples use this format
# Comments explain non-obvious settings
```

```promql
# PromQL queries use this format
# Multi-line queries are broken for readability
rate(http_requests_total[5m])
```

### Notation
- **Bold** - Important concepts, key terms
- *Italic* - Emphasis, variable names
- `code` - Inline code, metric names, labels
- CAPITALIZED - Acronyms (TSDB, WAL, SLO)

### Warnings and Tips
**WARNING:** Critical information to avoid data loss or outages

**TIP:** Optimization or best practice recommendations

**NOTE:** Additional context or clarification

## Version Information

- **Guide Version:** 1.0
- **Prometheus Version Coverage:** 2.40+ (current LTS and stable releases)
- **Last Updated:** 2026-05-13
- **Compatibility:** Prometheus 2.x architecture (post-TSDB rewrite)

## Feedback and Contributions

This is a living document. For corrections, additions, or clarifications:
1. Identify specific file and section
2. Provide context for the improvement
3. Include references or sources when applicable

## License and Usage

This guide is intended for internal architectural reference and training. Examples are provided for educational purposes and should be adapted to your specific production requirements.

---

**Next:** Begin with [Part 1: History and Fundamentals](01-history-and-fundamentals.md) for foundation concepts, or jump directly to a specific topic using the navigation guide above.
