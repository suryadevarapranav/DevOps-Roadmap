# Part 1: History and Fundamentals

## Table of Contents
- [Company History and Evolution](#company-history-and-evolution)
- [Core Architecture](#core-architecture)
- [Agent Architecture and Deployment](#agent-architecture-and-deployment)
- [Integrations Framework](#integrations-framework)
- [Tagging Strategy](#tagging-strategy)
- [Pricing Models](#pricing-models)
- [Data Residency and Compliance](#data-residency-and-compliance)

---

## Company History and Evolution

### Founding and Early Years (2010-2014)

Datadog was founded in 2010 by Olivier Pomel (CEO) and Alexis Lê-Quôc (CTO), both former engineers at Wireless Generation. The founding vision addressed a critical gap in cloud-native infrastructure monitoring:

**Problem Statement**: Traditional monitoring tools (Nagios, Zabbix, SCOM) were designed for static, on-premise infrastructure. Cloud environments introduced:
- Ephemeral infrastructure (containers, auto-scaling groups)
- Dynamic IP addressing and service discovery
- Distributed architectures requiring correlation across layers
- Need for developer-friendly observability, not just ops tools

**Initial Product** (2011): SaaS-based infrastructure monitoring with:
- Lightweight agent for metric collection
- Tag-based filtering (revolutionary at the time)
- Real-time dashboards
- AWS integration as first-class citizen

**Key Innovation**: Tag-based monitoring rather than hostname-based. This allowed tracking resources that come and go (e.g., auto-scaling EC2 instances) by logical attributes (service, environment) rather than static identifiers.

### Growth and Platform Expansion (2015-2018)

**2015: APM Launch**
- Distributed tracing for microservices
- Auto-instrumentation libraries (initially Java, Python)
- Service map visualization
- Request-level performance analysis

**2016: Log Management**
- Unified platform for metrics, traces, and logs
- Logging without Limits architecture (ingest everything, index selectively)
- Log-based metrics and alerting

**2017: Synthetics and RUM**
- Proactive monitoring with synthetic tests
- Real User Monitoring for frontend performance
- End-to-end user journey tracking

**2018: Network Performance Monitoring**
- Kernel-level network flow collection
- Service-to-service communication mapping
- DNS monitoring

### Public Company and Acquisitions (2019-Present)

**September 2019: IPO**
- Listed on NASDAQ (ticker: DDOG)
- Initial valuation: $10.9 billion
- 7,600+ customers at IPO

**Strategic Acquisitions**:

1. **Madumbo (2019)**: Synthetic monitoring technology
2. **Undefined Labs (2020)**: Intelligent test insights for CI/CD
3. **Sqreen (2021)**: Application Security Management (ASM)
   - Runtime application self-protection (RASP)
   - Vulnerability management in production
4. **Hdiv Security (2022)**: Security IAST capabilities
5. **Ozcode (2023)**: Production debugging capabilities
6. **CoScreen (2021)**: Developer collaboration tools

**Current Scale (2026)**:
- 30,000+ customers
- $4+ billion annual recurring revenue
- 7,000+ employees
- 15+ product modules
- Multi-region global infrastructure

### Product Evolution Timeline

```
2010  ├─ Infrastructure Monitoring (Core)
2012  ├─ Integrations Marketplace
2014  ├─ Dashboards and Alerts
2015  ├─ APM (Distributed Tracing)
2016  ├─ Log Management
2017  ├─ Synthetics, RUM
2018  ├─ Network Performance Monitoring
2019  ├─ Continuous Profiler, Security Monitoring (CSPM)
2020  ├─ Incident Management, CI Visibility
2021  ├─ Application Security (ASM), Cloud Workload Security (CWS)
2022  ├─ Database Monitoring, Cloud SIEM
2023  ├─ Service Catalog, Workflows
2024  ├─ LLM Observability, Data Streams Monitoring
2025+ ├─ AI-Powered Anomaly Detection, Predictive Analytics
```

---

## Core Architecture

### High-Level System Design

Datadog's architecture consists of three primary components:

```
┌─────────────────────────────────────────────────────────────┐
│                     Your Infrastructure                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Host 1  │  │  Host 2  │  │  Host 3  │  │  K8s Pod │   │
│  │          │  │          │  │          │  │          │   │
│  │  Agent   │  │  Agent   │  │  Agent   │  │  Agent   │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │             │             │          │
└───────┼─────────────┼─────────────┼─────────────┼──────────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                             │ HTTPS (compressed, batched)
                             ▼
        ┌────────────────────────────────────────────┐
        │        Datadog Intake API                  │
        │   (https://api.datadoghq.com)              │
        │                                            │
        │   Endpoints:                               │
        │   - /api/v1/series (metrics)               │
        │   - /api/v2/logs (logs)                    │
        │   - /api/v0.2/traces (APM)                 │
        │   - /api/v1/check_run (service checks)     │
        └────────────┬───────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────────────────────┐
        │      Data Processing Pipeline              │
        │                                            │
        │  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
        │  │ Metric   │  │   Log    │  │  Trace   │ │
        │  │ Intake   │  │ Pipeline │  │ Indexer  │ │
        │  └──────────┘  └──────────┘  └──────────┘ │
        │                                            │
        │  - Tag enrichment                          │
        │  - Aggregation                             │
        │  - Compression                             │
        │  - Storage tier routing                    │
        └────────────┬───────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────────────────────┐
        │         Storage Layer                      │
        │                                            │
        │  - Time-series DB (metrics)                │
        │  - Elasticsearch-based (logs/traces)       │
        │  - Object storage (archives)               │
        │  - Real-time aggregation engine            │
        └────────────┬───────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────────────────────────┐
        │      Query and Visualization               │
        │                                            │
        │  - Web UI (app.datadoghq.com)              │
        │  - API                                     │
        │  - Dashboards                              │
        │  - Alerting Engine                         │
        │  - Notebooks                               │
        └────────────────────────────────────────────┘
```

### Data Flow Details

#### 1. Metric Data Flow
```
Agent Check → DogStatsD → Agent Aggregator → Batch → Intake API
  (10s)         (UDP)        (20s window)     (100 pts)  (HTTPS)
                                                ↓
                                          Tag Resolution
                                                ↓
                                     Time-Series Storage
                                                ↓
                                      Query API / Dashboards
```

**Key Characteristics**:
- Metrics aggregated at agent level (20-second windows)
- Batched sends to reduce API calls
- 15-month retention for full-resolution metrics
- 13-month extended retention with downsampling (1-hour rollup)
- Tag cardinality limits enforced

#### 2. Log Data Flow
```
Log Source → Agent/Forwarder → Pipeline Processor → Index Router
  (file/        (tailing/         (parse, enrich,    (apply
   stdout)       streaming)        transform)         filters)
                                                         ↓
                                            ┌────────────┴─────────────┐
                                            ↓                          ↓
                                      Indexed Logs              Archive (S3/GCS/Azure)
                                   (searchable 3-15 days)      (long-term storage)
                                            ↓
                                      Log Analytics
                                            ↓
                                    Log-based Metrics
```

**Key Characteristics**:
- Logs parsed and enriched in pipeline before indexing
- Exclusion filters reduce indexed volume (cost savings)
- All logs can be archived regardless of indexing
- Rehydration available from archives
- Log-based metrics extracted during pipeline processing

#### 3. Trace Data Flow
```
App (instrumented) → Trace Agent → Sampling Decision → Trace Intake
     (span gen)       (local      (priority sampling)    (HTTPS)
                      aggregation)                           ↓
                                                    Trace Indexing
                                                             ↓
                                    ┌────────────────────────┴──────────┐
                                    ↓                                   ↓
                            Indexed Traces                    Ingested Traces
                          (retained 15 days)                  (metrics only)
                                    ↓                                   ↓
                              Trace Search                        APM Metrics
                              Error Tracking                      Service Catalog
```

**Key Characteristics**:
- Head-based sampling at agent (configurable rates)
- Priority sampling ensures error/slow traces retained
- 100% of traces generate APM metrics
- Indexed traces retained 15 days (searchable)
- Ingested traces power service map and metrics

### Multi-Region Architecture

Datadog operates multiple independent regions:

| Region | Domain | Location | Data Residency |
|--------|--------|----------|----------------|
| US1 | app.datadoghq.com | AWS us-east-1 | United States |
| US3 | us3.datadoghq.com | AWS us-west-2 | United States |
| US5 | us5.datadoghq.com | AWS us-east-1 (GovCloud) | US Government |
| EU1 | app.datadoghq.eu | AWS eu-central-1 | European Union |
| AP1 | ap1.datadoghq.com | AWS ap-northeast-1 | Japan |

**Critical**: Regions are completely independent. Cannot move data between regions.

---

## Agent Architecture and Deployment

### Agent Components

The Datadog Agent is a lightweight daemon consisting of multiple processes:

```
datadog-agent (main process)
├── Core Agent
│   ├── Check runner (Python/Go checks)
│   ├── Aggregator (metrics buffering)
│   ├── Forwarder (API communication)
│   └── Metadata collector
├── Trace Agent (APM)
│   ├── Span receiver (port 8126)
│   ├── Sampling engine
│   └── Trace forwarder
├── Process Agent
│   ├── Process collection
│   ├── Container metadata
│   └── Process-level metrics
├── System Probe (optional)
│   ├── Network Performance Monitoring
│   ├── eBPF probes (Linux kernel)
│   └── Universal Service Monitoring
└── Security Agent (optional)
    ├── Cloud Workload Security
    ├── Runtime security rules
    └── File integrity monitoring
```

### Agent Installation Methods

#### Method 1: Host-Based Installation (Traditional)

**Linux (Ubuntu/Debian)**:
```bash
DD_API_KEY=<your_api_key> \
DD_SITE="datadoghq.com" \
bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script_agent7.sh)"
```

**Configuration**: `/etc/datadog-agent/datadog.yaml`
```yaml
api_key: <your_api_key>
site: datadoghq.com

# Hostname resolution
hostname: web-server-01
hostname_fqdn: true  # Use FQDN instead of short hostname

# Tags (applied to all metrics/logs/traces from this agent)
tags:
  - env:production
  - service:web-api
  - team:platform
  - region:us-east-1
  - instance_type:c5.2xlarge

# Log collection (disabled by default)
logs_enabled: true
logs_config:
  use_compression: true
  compression_level: 6
  batch_wait: 5  # seconds

# APM configuration
apm_config:
  enabled: true
  apm_non_local_traffic: false  # Set true if receiving from containers
  max_traces_per_second: 10
  analyzed_spans:
    web-api|express.request: 1.0  # 100% of web requests

# Process monitoring
process_config:
  enabled: "true"  # quotes required
  container_collection: true

# Network Performance Monitoring
network_config:
  enabled: true

# DogStatsD (custom metrics)
dogstatsd_port: 8125
dogstatsd_non_local_traffic: false
dogstatsd_socket: /var/run/datadog/dsd.socket  # Unix socket option
dogstatsd_stats_enable: true
dogstatsd_metrics_stats_enable: true

# Performance tuning
forwarder_timeout: 20  # seconds
forwarder_retry_queue_payloads_max_size: 15728640  # 15 MB
aggregator_buffer_size: 100
```

**Service Management**:
```bash
# Start agent
sudo systemctl start datadog-agent

# Status check
sudo datadog-agent status

# Check specific component
sudo datadog-agent status | grep -A 10 "APM Agent"

# Flare (send diagnostic info to support)
sudo datadog-agent flare <case_id>

# Configuration validation
sudo datadog-agent configcheck
```

#### Method 2: Container Deployment (Docker)

**Docker Run**:
```bash
docker run -d \
  --name datadog-agent \
  --cgroupns host \
  --pid host \
  -e DD_API_KEY=<your_api_key> \
  -e DD_SITE="datadoghq.com" \
  -e DD_LOGS_ENABLED=true \
  -e DD_APM_ENABLED=true \
  -e DD_APM_NON_LOCAL_TRAFFIC=true \
  -e DD_PROCESS_AGENT_ENABLED=true \
  -e DD_SYSTEM_PROBE_ENABLED=true \
  -e DD_TAGS="env:prod service:api" \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /proc/:/host/proc/:ro \
  -v /sys/fs/cgroup/:/host/sys/fs/cgroup:ro \
  -v /var/lib/docker/containers:/var/lib/docker/containers:ro \
  -v /etc/passwd:/etc/passwd:ro \
  -v /sys/kernel/debug:/sys/kernel/debug \
  --security-opt apparmor:unconfined \
  --cap-add SYS_ADMIN \
  --cap-add SYS_RESOURCE \
  --cap-add SYS_PTRACE \
  --cap-add NET_ADMIN \
  --cap-add NET_BROADCAST \
  --cap-add NET_RAW \
  --cap-add IPC_LOCK \
  --cap-add CHOWN \
  -p 8126:8126/tcp \
  -p 8125:8125/udp \
  gcr.io/datadoghq/agent:7
```

**Docker Compose**:
```yaml
version: '3.8'
services:
  datadog:
    image: gcr.io/datadoghq/agent:7
    container_name: datadog-agent
    hostname: docker-host-01
    environment:
      - DD_API_KEY=${DD_API_KEY}
      - DD_SITE=datadoghq.com
      - DD_LOGS_ENABLED=true
      - DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL=true
      - DD_LOGS_CONFIG_DOCKER_CONTAINER_USE_FILE=true
      - DD_APM_ENABLED=true
      - DD_APM_NON_LOCAL_TRAFFIC=true
      - DD_PROCESS_AGENT_ENABLED=true
      - DD_CONTAINER_EXCLUDE="name:datadog-agent"
      - DD_TAGS=env:prod service:api
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /proc/:/host/proc/:ro
      - /sys/fs/cgroup/:/host/sys/fs/cgroup:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
    ports:
      - "8126:8126"  # APM
      - "8125:8125/udp"  # DogStatsD
    cap_add:
      - SYS_ADMIN
      - SYS_RESOURCE
      - SYS_PTRACE
      - NET_ADMIN
      - IPC_LOCK
```

#### Method 3: Kubernetes DaemonSet

**Minimal DaemonSet** (without Cluster Agent):
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: datadog-agent
  namespace: datadog
spec:
  selector:
    matchLabels:
      app: datadog-agent
  template:
    metadata:
      labels:
        app: datadog-agent
      name: datadog-agent
    spec:
      serviceAccountName: datadog-agent
      containers:
      - name: agent
        image: gcr.io/datadoghq/agent:7
        env:
        - name: DD_API_KEY
          valueFrom:
            secretKeyRef:
              name: datadog-secret
              key: api-key
        - name: DD_SITE
          value: "datadoghq.com"
        - name: DD_KUBERNETES_KUBELET_HOST
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: DD_LOGS_ENABLED
          value: "true"
        - name: DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL
          value: "true"
        - name: DD_APM_ENABLED
          value: "true"
        - name: DD_APM_NON_LOCAL_TRAFFIC
          value: "true"
        - name: DD_PROCESS_AGENT_ENABLED
          value: "true"
        - name: DD_SYSTEM_PROBE_ENABLED
          value: "true"
        - name: DD_TAGS
          value: "env:prod cluster:main"
        resources:
          requests:
            memory: "256Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        volumeMounts:
        - name: dockersocket
          mountPath: /var/run/docker.sock
          readOnly: true
        - name: procdir
          mountPath: /host/proc
          readOnly: true
        - name: cgroups
          mountPath: /host/sys/fs/cgroup
          readOnly: true
        - name: debugfs
          mountPath: /sys/kernel/debug
        - name: pointerdir
          mountPath: /opt/datadog-agent/run
        livenessProbe:
          httpGet:
            path: /health
            port: 5555
          initialDelaySeconds: 15
          periodSeconds: 15
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 3
      volumes:
      - name: dockersocket
        hostPath:
          path: /var/run/docker.sock
      - name: procdir
        hostPath:
          path: /proc
      - name: cgroups
        hostPath:
          path: /sys/fs/cgroup
      - name: debugfs
        hostPath:
          path: /sys/kernel/debug
      - name: pointerdir
        hostPath:
          path: /opt/datadog-agent/run
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: datadog-agent
  namespace: datadog
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: datadog-agent
rules:
- apiGroups: [""]
  resources:
  - nodes
  - namespaces
  - endpoints
  - services
  - pods
  - events
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources:
  - nodes/metrics
  - nodes/spec
  - nodes/proxy
  - nodes/stats
  verbs: ["get"]
- nonResourceURLs:
  - "/metrics"
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: datadog-agent
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: datadog-agent
subjects:
- kind: ServiceAccount
  name: datadog-agent
  namespace: datadog
```

#### Method 4: Kubernetes Operator

**Operator Installation**:
```bash
helm repo add datadog https://helm.datadoghq.com
helm repo update

kubectl create namespace datadog

kubectl create secret generic datadog-secret \
  --from-literal api-key=<your_api_key> \
  -n datadog

helm install datadog-operator datadog/datadog-operator \
  -n datadog
```

**DatadogAgent Custom Resource**:
```yaml
apiVersion: datadoghq.com/v2alpha1
kind: DatadogAgent
metadata:
  name: datadog
  namespace: datadog
spec:
  global:
    site: datadoghq.com
    credentials:
      apiSecret:
        secretName: datadog-secret
        keyName: api-key
    tags:
      - "env:production"
      - "cluster:eks-main"
    clusterName: eks-main
    kubelet:
      tlsVerify: false
  
  features:
    logCollection:
      enabled: true
      containerCollectAll: true
    apm:
      enabled: true
      hostPortConfig:
        enabled: true
        port: 8126
    npm:
      enabled: true
    usm:
      enabled: true
    cspm:
      enabled: true
    cws:
      enabled: true
    orchestratorExplorer:
      enabled: true
    kubeStateMetricsCore:
      enabled: true
    prometheusScrape:
      enabled: true
      enableServiceEndpoints: true
  
  override:
    nodeAgent:
      containers:
        agent:
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 1000m
              memory: 1Gi
        trace-agent:
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
        process-agent:
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
      tolerations:
        - operator: Exists  # Deploy to all nodes including masters
    
    clusterAgent:
      replicas: 2
      containers:
        cluster-agent:
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

#### Method 5: Helm Chart (Full Featured)

**values.yaml**:
```yaml
datadog:
  apiKey: <your_api_key>
  appKey: <your_app_key>  # For external metrics and monitors
  site: datadoghq.com
  
  clusterName: eks-production
  
  tags:
    - "env:production"
    - "team:platform"
    - "cost_center:engineering"
  
  logs:
    enabled: true
    containerCollectAll: true
    containerCollectUsingFiles: true
  
  apm:
    portEnabled: true
    port: 8126
    socketPath: /var/run/datadog/apm.socket
    socketEnabled: true
  
  processAgent:
    enabled: true
    processCollection: true
  
  systemProbe:
    enabled: true
    debugPort: 0
    enableConntrack: true
    bpfDebug: false
    apparmor: unconfined
    seccomp: localhost/system-probe
  
  networkMonitoring:
    enabled: true
  
  securityAgent:
    runtime:
      enabled: true
    compliance:
      enabled: true
  
  orchestratorExplorer:
    enabled: true
  
  prometheusScrape:
    enabled: true
    serviceEndpoints: true
  
  kubelet:
    tlsVerify: false

clusterAgent:
  enabled: true
  replicas: 2
  
  metricsProvider:
    enabled: true
    useDatadogMetrics: true
  
  env:
    - name: DD_CLUSTER_CHECKS_ENABLED
      value: "true"
    - name: DD_EXTRA_CONFIG_PROVIDERS
      value: "kube_endpoints kube_services"
    - name: DD_EXTRA_LISTENERS
      value: "kube_endpoints kube_services"
  
  resources:
    requests:
      cpu: 200m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

agents:
  image:
    tag: 7.53.0
  
  useHostNetwork: true
  
  containers:
    agent:
      resources:
        requests:
          cpu: 200m
          memory: 256Mi
        limits:
          cpu: 1000m
          memory: 1Gi
    
    traceAgent:
      resources:
        requests:
          cpu: 100m
          memory: 200Mi
        limits:
          cpu: 500m
          memory: 512Mi
    
    processAgent:
      resources:
        requests:
          cpu: 100m
          memory: 200Mi
        limits:
          cpu: 500m
          memory: 512Mi
    
    systemProbe:
      resources:
        requests:
          cpu: 100m
          memory: 200Mi
        limits:
          cpu: 500m
          memory: 512Mi
  
  tolerations:
    - effect: NoSchedule
      key: node-role.kubernetes.io/master
    - effect: NoSchedule
      key: node-role.kubernetes.io/control-plane

kube-state-metrics:
  enabled: true
```

**Installation**:
```bash
helm install datadog-agent datadog/datadog \
  -f values.yaml \
  -n datadog \
  --create-namespace
```

---

## Integrations Framework

Datadog provides 600+ pre-built integrations. Understanding the integration architecture enables custom integration development.

### Integration Types

#### 1. Agent-Based Integrations

**Check Types**:
- **Python Checks**: Legacy, full-featured (e.g., Postgres, MySQL)
- **Go Checks**: Newer, performance-optimized (e.g., Kubernetes State)
- **JMX Checks**: Java applications (Kafka, Cassandra, Tomcat)

**Example: Custom Python Check**:

File: `/etc/datadog-agent/checks.d/custom_api_check.py`
```python
from datadog_checks.base import AgentCheck

class CustomAPICheck(AgentCheck):
    def check(self, instance):
        url = instance.get('url')
        service_name = instance.get('service', 'api')
        tags = instance.get('tags', [])
        
        try:
            response = self.http.get(url, timeout=10)
            response.raise_for_status()
            
            # Metric: API response time
            self.gauge(
                'custom.api.response_time',
                response.elapsed.total_seconds(),
                tags=tags + [f'service:{service_name}']
            )
            
            # Metric: API status
            self.gauge(
                'custom.api.status',
                1 if response.status_code == 200 else 0,
                tags=tags + [f'service:{service_name}', f'status:{response.status_code}']
            )
            
            # Service check
            self.service_check(
                'custom.api.can_connect',
                AgentCheck.OK,
                message=f'Successfully connected to {url}',
                tags=tags + [f'service:{service_name}']
            )
            
            # Event (optional)
            if response.status_code != 200:
                self.event({
                    'timestamp': int(self.time()),
                    'event_type': 'api_error',
                    'msg_title': f'API Error: {service_name}',
                    'msg_text': f'Status code {response.status_code} from {url}',
                    'alert_type': 'error',
                    'tags': tags + [f'service:{service_name}']
                })
        
        except Exception as e:
            self.service_check(
                'custom.api.can_connect',
                AgentCheck.CRITICAL,
                message=str(e),
                tags=tags + [f'service:{service_name}']
            )
```

Configuration: `/etc/datadog-agent/conf.d/custom_api_check.yaml`
```yaml
init_config:

instances:
  - url: https://api.example.com/health
    service: user-api
    tags:
      - env:production
      - team:backend
    min_collection_interval: 60  # Run every 60 seconds
  
  - url: https://api.example.com/v2/health
    service: user-api-v2
    tags:
      - env:production
      - team:backend
      - version:2.0
    min_collection_interval: 30
```

#### 2. Cloud Integrations

**AWS Integration** (IAM Role-based):

Terraform:
```hcl
resource "aws_iam_role" "datadog_integration" {
  name = "DatadogAWSIntegrationRole"
  
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::464622532012:root"  # Datadog AWS account
      }
      Condition = {
        StringEquals = {
          "sts:ExternalId" = var.datadog_external_id
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "datadog_core" {
  role       = aws_iam_role.datadog_integration.name
  policy_arn = "arn:aws:iam::aws:policy/SecurityAudit"
}

resource "aws_iam_role_policy" "datadog_custom" {
  name = "DatadogCustomPolicy"
  role = aws_iam_role.datadog_integration.id
  
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "cloudwatch:Get*",
          "cloudwatch:List*",
          "ec2:Describe*",
          "elasticloadbalancing:Describe*",
          "rds:Describe*",
          "rds:List*",
          "s3:GetBucketTagging",
          "s3:ListAllMyBuckets",
          "lambda:List*",
          "lambda:GetPolicy",
          "logs:DescribeLogGroups",
          "logs:DescribeLogStreams",
          "logs:FilterLogEvents",
          "tag:GetResources"
        ]
        Effect   = "Allow"
        Resource = "*"
      }
    ]
  })
}
```

#### 3. API-Based Integrations

Custom metrics via API:
```python
from datadog_api_client import ApiClient, Configuration
from datadog_api_client.v2.api.metrics_api import MetricsApi
from datadog_api_client.v2.model.metric_intake_type import MetricIntakeType
from datadog_api_client.v2.model.metric_payload import MetricPayload
from datadog_api_client.v2.model.metric_point import MetricPoint
from datadog_api_client.v2.model.metric_series import MetricSeries
import time

configuration = Configuration()
configuration.api_key["apiKeyAuth"] = "<your_api_key>"
configuration.api_key["appKeyAuth"] = "<your_app_key>"

with ApiClient(configuration) as api_client:
    api_instance = MetricsApi(api_client)
    
    body = MetricPayload(
        series=[
            MetricSeries(
                metric="custom.business.revenue",
                type=MetricIntakeType.GAUGE,
                points=[
                    MetricPoint(
                        timestamp=int(time.time()),
                        value=125000.50,
                    ),
                ],
                tags=["env:prod", "product:premium", "region:us-east"],
            ),
        ],
    )
    
    response = api_instance.submit_metrics(body=body)
    print(response)
```

---

## Tagging Strategy

Tags are the foundation of Datadog's data model. Proper tagging enables:
- Filtering and grouping metrics/logs/traces
- Cost attribution
- Alert routing
- Access control (RBAC)
- Correlation across telemetry types

### Unified Service Tagging

**The Three Required Tags**:
```yaml
env: production      # Environment (prod, staging, dev)
service: payment-api # Service name (consistent across metrics/logs/traces)
version: 2.3.1       # Deployment version
```

**Why These Three?**:
1. **env**: Isolate data by environment, prevent cross-contamination
2. **service**: Group all telemetry for a logical service
3. **version**: Enable deployment tracking and version comparison

**Implementation in Kubernetes**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  labels:
    tags.datadoghq.com/env: "production"
    tags.datadoghq.com/service: "payment-api"
    tags.datadoghq.com/version: "2.3.1"
spec:
  template:
    metadata:
      labels:
        tags.datadoghq.com/env: "production"
        tags.datadoghq.com/service: "payment-api"
        tags.datadoghq.com/version: "2.3.1"
    spec:
      containers:
      - name: payment-api
        image: payment-api:2.3.1
        env:
        - name: DD_ENV
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/env']
        - name: DD_SERVICE
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/service']
        - name: DD_VERSION
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['tags.datadoghq.com/version']
        - name: DD_AGENT_HOST
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
```

### Recommended Tag Taxonomy

**Infrastructure Tags**:
```
availability_zone:us-east-1a
region:us-east-1
instance_type:c5.2xlarge
cloud_provider:aws
cluster:eks-main
host:ip-10-0-1-45
```

**Organization Tags**:
```
team:platform
cost_center:engineering
owner:platform-team@company.com
business_unit:payments
```

**Application Tags**:
```
app:mobile-backend
component:api-gateway
layer:backend
language:java
runtime:jvm-11
```

**Operational Tags**:
```
datacenter:us-east
role:web-server
criticality:tier1
backup:enabled
```

### Cardinality Management

**Problem**: High-cardinality tags create unique metric combinations, exponentially increasing costs.

**High-Cardinality Tags to Avoid**:
- User IDs: `user_id:12345`
- Session IDs: `session:abc-def-ghi`
- Timestamps: `timestamp:1640000000`
- UUIDs: `request_id:550e8400-e29b-41d4-a716-446655440000`
- IP addresses: `client_ip:192.168.1.1`

**Solution**: Use high-cardinality values in logs/traces (searchable), not metrics.

**Example**: Track API latency by endpoint (low cardinality) not by request ID (high cardinality):
```
# Good: Low cardinality
custom.api.latency{endpoint:/api/users,method:GET,status:200}

# Bad: High cardinality (creates millions of unique metrics)
custom.api.latency{request_id:550e8400-...,endpoint:/api/users/12345}
```

---

## Pricing Models

### Infrastructure Monitoring Pricing

**Charged by Host Count**:
- **Host**: Any VM, container host, or physical server running the Agent
- **Container**: 10 containers = 1 host equivalent
- **Serverless Functions**: Per million invocations

**Tiers** (2026 pricing):
- **Pro**: $15/host/month (billed annually)
- **Enterprise**: $23/host/month (billed annually)

**Included in Infrastructure**:
- 500 metrics per host
- Agent checks and integrations
- Dashboards and alerts
- 15-month metric retention

### APM Pricing

**Dual Pricing Model**:
1. **Ingested Spans**: All spans sent to Datadog ($1.70 per million spans)
2. **Indexed Spans**: Spans retained for search ($1.70 per million spans)

**What Generates Costs**:
- Every traced request creates spans (typically 5-20 spans per request)
- Ingestion costs apply to 100% of spans
- Indexing costs apply to retained spans (configurable via retention filters)

**Example Cost Calculation**:
```
Service: payment-api
Requests per second: 1,000
Spans per request: 10
Monthly spans: 1,000 * 10 * 60 * 60 * 24 * 30 = 25.92 billion spans

Ingestion cost: 25,920 million * $1.70 = $44,064/month
Indexed cost (10% retention): 2,592 million * $1.70 = $4,406/month
Total: $48,470/month
```

**Cost Optimization**:
```yaml
# datadog.yaml
apm_config:
  # Sample 10% of normal traces
  max_traces_per_second: 10
  
  # Always keep errors and slow requests
  errors_per_second: 100
  
  # Analyzed spans (retained for 15 days)
  analyzed_spans:
    "payment-api|http.request": 0.1  # 10% retention
    "payment-api|database.query": 0.01  # 1% retention
```

### Log Management Pricing

**Dual Pricing Model**:
1. **Ingestion**: All logs sent to Datadog ($0.10 per GB)
2. **Indexing**: Logs retained for search ($1.60 per million log events)

**Example Cost Calculation**:
```
Logs per second: 10,000
Average log size: 500 bytes
Monthly ingestion: 10,000 * 500 * 60 * 60 * 24 * 30 = 12.96 TB

Ingestion cost: 12,960 GB * $0.10 = $1,296/month
Indexed (20% of logs): 10,000 * 0.2 * 60 * 60 * 24 * 30 = 5.18 billion events
Indexed cost: 5,184 million * $1.60 = $8,294/month
Total: $9,590/month
```

**Cost Optimization via Exclusion Filters**:
```yaml
# Exclude debug logs (still archived, not indexed)
- name: "Exclude debug logs"
  query: "status:debug"
  is_enabled: true
  sample_rate: 0.0  # Index 0%

# Sample info logs
- name: "Sample info logs"
  query: "status:info"
  is_enabled: true
  sample_rate: 0.1  # Index 10%

# Keep all errors
- name: "Keep all errors"
  query: "status:error"
  is_enabled: false  # Don't exclude
```

### Custom Metrics Pricing

**Base Allowance**: 100 custom metrics per host (included)

**Overage**: $0.05 per custom metric per month

**What Counts as a Custom Metric**:
```
metric_name{tag1:value1,tag2:value2,tag3:value3}
```
Each unique combination of metric name + tag values = 1 custom metric.

**Example**:
```
custom.api.requests{env:prod,service:api,region:us-east-1}
custom.api.requests{env:prod,service:api,region:us-west-2}
custom.api.requests{env:staging,service:api,region:us-east-1}

= 3 custom metrics
```

### Total Cost Example (Mid-Size Company)

**Infrastructure**:
- 100 hosts (Pro tier): 100 * $15 = $1,500/month

**APM**:
- 500M spans ingested: 500 * $1.70 = $850/month
- 50M spans indexed: 50 * $1.70 = $85/month

**Logs**:
- 1 TB ingestion: 1,000 * $0.10 = $100/month
- 100M events indexed: 100 * $1.60 = $160/month

**Custom Metrics**:
- 5,000 custom metrics (base 10,000 included for 100 hosts): $0

**Synthetics**:
- 100 API tests: 100 * $5 = $500/month

**Total**: ~$3,195/month

---

## Data Residency and Compliance

### Regulatory Requirements

**GDPR Compliance** (European Union):
- Must use EU1 region (app.datadoghq.eu)
- Data stored in AWS eu-central-1 (Frankfurt)
- Data Processing Agreement (DPA) required
- Right to deletion (data retention controls)

**HIPAA Compliance** (Healthcare):
- Business Associate Agreement (BAA) available
- Encryption in transit (TLS 1.2+)
- Encryption at rest
- Access controls and audit logging

**SOC 2 Type II**: Datadog certified annually

**ISO 27001**: Information security management

**FedRAMP**: US5 region (GovCloud)

### Data Retention Policies

**Metrics**:
- Full resolution: 15 months
- 1-hour rollup: Additional 13 months (28 months total)

**Traces**:
- Indexed spans: 15 days (configurable 3-30 days)
- APM metrics: 15 months

**Logs**:
- Index retention: 3, 7, 15, 30, 45, or 90 days
- Archives: Unlimited (your S3/GCS/Azure storage)

**Custom Metrics**:
- 15 months standard

### Sensitive Data Handling

**Agent-Side Scrubbing**:
```yaml
# datadog.yaml
logs_config:
  processing_rules:
    - type: mask_sequences
      name: mask_credit_cards
      replace_placeholder: "[CREDIT_CARD_REDACTED]"
      pattern: \b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b
    
    - type: mask_sequences
      name: mask_ssn
      replace_placeholder: "[SSN_REDACTED]"
      pattern: \b\d{3}-\d{2}-\d{4}\b
    
    - type: mask_sequences
      name: mask_email
      replace_placeholder: "[EMAIL_REDACTED]"
      pattern: \b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b
```

**Pipeline-Based Scrubbing** (logs):
Create sensitive data scanner rules in Datadog UI:
- Credit cards (PCI DSS)
- Social Security Numbers
- API keys and tokens
- Passwords
- Email addresses
- Phone numbers

---

## Summary

This fundamental section established:

1. **Historical Context**: Datadog's evolution from infrastructure monitoring to full observability platform
2. **Architectural Understanding**: Agent, intake, processing, storage, and query layers
3. **Deployment Expertise**: Multiple agent installation methods for diverse environments
4. **Integration Patterns**: Agent checks, cloud integrations, API-based custom metrics
5. **Tagging Discipline**: Unified service tagging and cardinality management
6. **Cost Modeling**: Pricing for infrastructure, APM, logs, and custom metrics
7. **Compliance**: Data residency, retention, and sensitive data handling

**Next**: [Part 2: Infrastructure Monitoring](02-infrastructure-monitoring.md) - Deep dive into host metrics, containers, Kubernetes, NPM, and dashboard design.
