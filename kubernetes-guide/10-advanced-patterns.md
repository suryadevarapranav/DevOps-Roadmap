# Part 10: Advanced Patterns

---

## 10.1 Custom Resources and Operators

### Custom Resource Definitions (CRDs)

CRDs extend the Kubernetes API with your own resource types. Once a CRD is registered, you can create, read, update, and delete instances of it using kubectl, the API, or any Kubernetes client library — exactly like built-in resources.

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.io
spec:
  group: mycompany.io
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [engine, version, storage]
              properties:
                engine:
                  type: string
                  enum: [postgres, mysql, redis]
                version:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 7
                  default: 1
                storage:
                  type: string
                  pattern: "^[0-9]+(Gi|Ti)$"
                backup:
                  type: object
                  properties:
                    enabled:
                      type: boolean
                      default: true
                    schedule:
                      type: string
                      default: "0 2 * * *"
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: [Creating, Running, Updating, Failed, Deleting]
                readyReplicas:
                  type: integer
                endpoint:
                  type: string
                lastBackup:
                  type: string
                  format: date-time
      subresources:
        status: {}                    # Enable /status subresource
        scale:                        # Enable kubectl scale
          specReplicasPath: .spec.replicas
          statusReplicasPath: .status.readyReplicas
      additionalPrinterColumns:
        - name: Engine
          type: string
          jsonPath: .spec.engine
        - name: Version
          type: string
          jsonPath: .spec.version
        - name: Replicas
          type: integer
          jsonPath: .spec.replicas
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames: [db]
    categories: [all]               # Show in kubectl get all
```

```yaml
# Create an instance
apiVersion: mycompany.io/v1
kind: Database
metadata:
  name: orders-db
  namespace: production
spec:
  engine: postgres
  version: "16"
  replicas: 3
  storage: 100Gi
  backup:
    enabled: true
    schedule: "0 */6 * * *"
```

```bash
# Interact like any K8s resource
kubectl get databases -n production
kubectl get db orders-db -n production -o yaml
kubectl scale db orders-db --replicas=5 -n production
kubectl delete db orders-db -n production
```

### The Operator Pattern

An Operator is a controller that watches CRDs and reconciles the actual state to match the desired state. It encodes operational knowledge (how to deploy, scale, backup, failover) into software.

```
                    Operator Pattern
                    
User creates/updates CR ──► API Server ──► etcd
                                  │
                            Watch/Notify
                                  │
                                  ▼
                            ┌──────────┐
                            │ Operator │
                            │Controller│
                            └────┬─────┘
                                 │
                    Reconcile: compare desired vs actual
                                 │
                    ┌─────────────┼─────────────┐
                    │             │             │
              Create/Update   Create/Update   Execute
              StatefulSet     Service         Backup Job
              (pods)          (networking)    (operations)
```

### Operator Frameworks

| Framework | Language | Best For |
|-----------|---------|----------|
| **Operator SDK (Go)** | Go | Production operators, performance, full K8s API |
| **Operator SDK (Ansible)** | Ansible | Teams with Ansible expertise, simpler use cases |
| **Operator SDK (Helm)** | Helm charts | Wrapping existing Helm charts as operators |
| **Kubebuilder** | Go | Foundation for Operator SDK, more low-level control |
| **Metacontroller** | Any (webhooks) | Simple operators via HTTP webhooks in any language |
| **KUDO** | Declarative | Complex multi-step operational workflows |
| **kopf** | Python | Python teams, rapid prototyping |

### Production Operators (Examples)

| Operator | Manages | Maturity |
|----------|---------|----------|
| **CloudNativePG** | PostgreSQL clusters (HA, backup, failover) | Production-ready |
| **Strimzi** | Apache Kafka (brokers, topics, users) | CNCF Sandbox |
| **Prometheus Operator** | Prometheus, Alertmanager, ServiceMonitors | De facto standard |
| **cert-manager** | TLS certificates (Let's Encrypt, Vault, etc.) | CNCF Graduated |
| **Rook** | Ceph storage (block, file, object) | CNCF Graduated |
| **Crossplane** | Cloud resources (RDS, S3, etc.) as K8s CRDs | CNCF Incubating |
| **Argo Workflows** | DAG-based workflow execution | CNCF Graduated |
| **Zalando Postgres Operator** | PostgreSQL (patroni-based HA) | Production-ready |
| **Redis Operator (Spotahome)** | Redis Sentinel / Cluster | Production-ready |

### Operator Maturity Model

| Level | Capability | Example |
|-------|-----------|---------|
| **I — Basic Install** | Automated install, single config | Helm-based operator |
| **II — Seamless Upgrades** | Rolling upgrades, version migration | Patch/minor version upgrades |
| **III — Full Lifecycle** | Backup, restore, failure recovery | Automated failover, point-in-time restore |
| **IV — Deep Insights** | Metrics, alerts, log analysis | Integrated monitoring, SLO tracking |
| **V — Auto Pilot** | Auto-scaling, auto-tuning, auto-healing | Self-driving database |

---

## 10.2 Helm

### What Helm Is

Helm is the package manager for Kubernetes. A **chart** is a package of templated Kubernetes manifests. A **release** is an installed instance of a chart.

```
Chart (package)
├── Chart.yaml          # Metadata (name, version, dependencies)
├── values.yaml         # Default configuration values
├── templates/          # Go-templated Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl    # Template helper functions
│   └── NOTES.txt       # Post-install instructions
├── charts/             # Subcharts (dependencies)
└── crds/               # CRDs installed before templates
```

### Helm Commands

```bash
# Repository management
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo postgres

# Install
helm install my-postgres bitnami/postgresql \
  --namespace databases --create-namespace \
  --values custom-values.yaml \
  --set auth.postgresPassword=secret \
  --version 15.5.0

# Upgrade
helm upgrade my-postgres bitnami/postgresql \
  --namespace databases \
  --values custom-values.yaml \
  --set image.tag=16.2 \
  --atomic                     # Rollback on failure
  
# Rollback
helm rollback my-postgres 1 --namespace databases

# Inspect before install
helm template my-postgres bitnami/postgresql --values custom-values.yaml
helm diff upgrade my-postgres bitnami/postgresql --values custom-values.yaml  # requires helm-diff plugin

# Status and history
helm list --namespace databases
helm status my-postgres --namespace databases
helm history my-postgres --namespace databases

# Uninstall
helm uninstall my-postgres --namespace databases
```

### Chart Templating

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
          {{- if .Values.resources }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- end }}
          {{- if .Values.probes.liveness.enabled }}
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: http
          {{- end }}
```

### Helm Best Practices

1. **Pin chart versions** in CI/CD — never use `latest` or unversioned installs.
2. **Use `helm diff`** before every upgrade to see what changes.
3. **Use `--atomic`** on upgrades — auto-rollback if any resource fails to become healthy.
4. **Store values files in Git** — treat them as configuration-as-code.
5. **Use subcharts** for shared components, not copy-paste.
6. **Avoid `helm install` directly** — use GitOps (Flux HelmRelease or ArgoCD Application) to manage Helm releases declaratively.

---

## 10.3 GitOps

### What GitOps Is

GitOps uses Git as the single source of truth for declarative infrastructure and applications. A GitOps operator in the cluster continuously reconciles the actual cluster state with the desired state in Git.

```
Developer ──push──► Git Repository
                         │
                    ┌────┴────┐
                    │ GitOps  │
                    │ Operator│  (Flux or ArgoCD)
                    │ (pull)  │
                    └────┬────┘
                         │
                    Reconcile
                         │
                    Kubernetes Cluster
```

### Flux CD

```yaml
# GitRepository source
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: my-app
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/myorg/my-app-k8s
  ref:
    branch: main
  secretRef:
    name: github-credentials

---
# Kustomization (reconciles manifests from Git)
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: my-app
  namespace: flux-system
spec:
  interval: 5m
  sourceRef:
    kind: GitRepository
    name: my-app
  path: ./clusters/production
  prune: true                     # Delete resources removed from Git
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: web
      namespace: production
  timeout: 3m
  retryInterval: 1m

---
# HelmRelease (manages Helm charts via GitOps)
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: my-postgres
  namespace: databases
spec:
  interval: 5m
  chart:
    spec:
      chart: postgresql
      version: "15.5.x"            # SemVer range
      sourceRef:
        kind: HelmRepository
        name: bitnami
        namespace: flux-system
  values:
    auth:
      postgresPassword: ${DB_PASSWORD}
    primary:
      resources:
        requests:
          cpu: 500m
          memory: 512Mi
  valuesFrom:
    - kind: Secret
      name: db-helm-values
      valuesKey: values.yaml
```

### ArgoCD

```yaml
# Application
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/my-app-k8s
    targetRevision: main
    path: overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true                # Auto-fix manual changes (drift)
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
      - PrunePropagationPolicy=foreground
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### Flux vs ArgoCD

| Feature | Flux | ArgoCD |
|---------|------|--------|
| Architecture | CLI + controllers (no UI by default) | Server + UI (rich web dashboard) |
| Multi-tenancy | Namespace-scoped, strong isolation | AppProject-based isolation |
| Helm Support | HelmRelease CRD (native) | Helm charts as Application sources |
| Kustomize | Native Kustomization CRD | Supported as source type |
| Drift Detection | Reconcile loop (prune: true) | Self-heal + drift UI indicators |
| Notifications | Flux Notification Controller | ArgoCD Notifications |
| RBAC | Kubernetes RBAC | Built-in RBAC + SSO integration |
| Best For | Platform teams, multi-cluster, automation-heavy | Teams wanting a visual dashboard, simpler setup |

### GitOps Repository Structure

```
# Monorepo approach
infrastructure/
├── base/
│   ├── monitoring/
│   ├── cert-manager/
│   └── ingress-nginx/
├── clusters/
│   ├── production/
│   │   ├── kustomization.yaml
│   │   ├── flux-system/
│   │   └── apps.yaml
│   ├── staging/
│   └── dev/
apps/
├── base/
│   ├── web/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   └── api/
├── overlays/
│   ├── production/
│   │   ├── kustomization.yaml       # patches for prod (replicas, resources, etc.)
│   │   └── ingress-patch.yaml
│   ├── staging/
│   └── dev/
```

---

## 10.4 Multi-Cluster Patterns

### Why Multi-Cluster?

| Reason | Pattern |
|--------|---------|
| **High availability / DR** | Active-passive or active-active across regions |
| **Latency** | Clusters close to users (edge, multi-region) |
| **Compliance** | Data sovereignty (EU data stays in EU) |
| **Blast radius** | Limit impact of cluster-level failures |
| **Team isolation** | Separate clusters for separate teams/environments |
| **Scale limits** | Single cluster has practical limits (~5,000 nodes, ~150,000 pods) |

### Multi-Cluster Tools

| Tool | Purpose | Approach |
|------|---------|----------|
| **Cluster API** | Declarative cluster lifecycle management | CRDs for clusters, machines, node pools |
| **Submariner** | Cross-cluster networking and service discovery | VxLAN tunnels between clusters |
| **Cilium Cluster Mesh** | Cross-cluster networking via eBPF | Direct pod-to-pod across clusters |
| **Liqo** | Seamless multi-cluster resource sharing | Virtual kubelet, transparent offloading |
| **Karmada** | Multi-cluster workload scheduling | Federated control plane |
| **Admiralty** | Multi-cluster scheduling via virtual kubelet | Source/target cluster model |
| **Skupper** | Application-layer multi-cluster connectivity | Layer 7 virtual application network |

### Cluster API

```yaml
# Cluster definition
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: production-us-east
  namespace: clusters
spec:
  clusterNetwork:
    pods:
      cidrBlocks: ["10.244.0.0/16"]
    services:
      cidrBlocks: ["10.96.0.0/12"]
  controlPlaneRef:
    apiVersion: controlplane.cluster.x-k8s.io/v1beta2
    kind: AWSManagedControlPlane
    name: production-us-east-control-plane
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v2
    kind: AWSManagedCluster
    name: production-us-east

---
# Machine pool (node group)
apiVersion: cluster.x-k8s.io/v1beta1
kind: MachinePool
metadata:
  name: production-us-east-workers
  namespace: clusters
spec:
  clusterName: production-us-east
  replicas: 5
  template:
    spec:
      clusterName: production-us-east
      bootstrap:
        configRef:
          apiVersion: bootstrap.cluster.x-k8s.io/v1beta2
          kind: EKSConfig
          name: production-us-east-workers
      infrastructureRef:
        apiVersion: infrastructure.cluster.x-k8s.io/v2
        kind: AWSManagedMachinePool
        name: production-us-east-workers
```

---

## 10.5 Autoscaling

### Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 20
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 50                  # Scale up by 50% at a time
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # Wait 5 min before scaling down
      policies:
        - type: Pods
          value: 1                   # Remove 1 pod at a time
          periodSeconds: 60
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second    # Custom metric from Prometheus
        target:
          type: AverageValue
          averageValue: 1000
    - type: Object
      object:
        metric:
          name: requests_per_second
        describedObject:
          apiVersion: networking.k8s.io/v1
          kind: Ingress
          name: web-ingress
        target:
          type: Value
          value: 5000
```

### Vertical Pod Autoscaler (VPA)

Automatically adjusts resource requests and limits based on actual usage.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: Auto              # Off | Initial | Recreate | Auto
  resourcePolicy:
    containerPolicies:
      - containerName: web
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 4
          memory: 8Gi
        controlledResources: [cpu, memory]
        controlledValues: RequestsAndLimits
```

**VPA modes**:
- **Off**: Only provides recommendations (no action).
- **Initial**: Sets resources only at pod creation.
- **Auto/Recreate**: Evicts and recreates pods with updated resources.

**VPA + HPA conflict**: Do not use VPA and HPA on the same metric (e.g., both on CPU). Use HPA for CPU scaling and VPA for memory right-sizing, or use the Multidimensional Pod Autoscaler.

### Cluster Autoscaler

Adds/removes nodes based on pending pods and underutilized nodes.

```yaml
# Cluster Autoscaler deployment (EKS example)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        - name: cluster-autoscaler
          image: registry.k8s.io/autoscaling/cluster-autoscaler:v1.30.0
          command:
            - ./cluster-autoscaler
            - --v=4
            - --stderrthreshold=info
            - --cloud-provider=aws
            - --skip-nodes-with-local-storage=false
            - --expander=least-waste         # least-waste | random | most-pods | priority
            - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/production
            - --scale-down-delay-after-add=10m
            - --scale-down-unneeded-time=10m
            - --scale-down-utilization-threshold=0.5
            - --max-graceful-termination-sec=600
```

### Karpenter (Node Autoscaler — Next Generation)

Karpenter is a node provisioner that replaces Cluster Autoscaler with a more flexible, faster approach. Instead of scaling predefined node groups, Karpenter provisions the right instance type based on pending pod requirements.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: [amd64, arm64]
        - key: karpenter.sh/capacity-type
          operator: In
          values: [on-demand, spot]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: [c, m, r]              # Compute, general, memory
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]                  # 6th gen+
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  limits:
    cpu: 1000                            # Max 1000 vCPUs total
    memory: 2000Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m

---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiSelectorTerms:
    - alias: al2023@latest
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: production
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: production
  instanceProfile: KarpenterNodeInstanceProfile
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 100Gi
        volumeType: gp3
        encrypted: true
```

### Karpenter vs Cluster Autoscaler

| Feature | Cluster Autoscaler | Karpenter |
|---------|-------------------|-----------|
| Scaling Speed | Minutes (ASG-based) | Seconds (direct EC2 API) |
| Instance Selection | Predefined node groups | Dynamic (right-size per pod) |
| Spot Handling | Via ASG mixed instances | Native, fleet-aware |
| Consolidation | Limited (scale-down only) | Aggressive (replace, consolidate) |
| Multi-arch | Manual node group per arch | Automatic (amd64/arm64) |
| Provider Support | AWS, GCP, Azure, etc. | AWS (GA), Azure (preview) |

---

## 10.6 Service Mesh

### What a Service Mesh Solves

| Concern | Without Mesh | With Mesh |
|---------|-------------|-----------|
| Encryption (mTLS) | Application code or manual cert management | Automatic, transparent |
| Observability | Instrument every service | Automatic metrics, traces |
| Traffic Control | Application-level routing | Declarative traffic policies |
| Resilience | Library-based retries, circuit breaking | Sidecar-based, language-agnostic |
| Access Control | Network policies (L3/L4) | L7 authorization policies |

### Istio

```yaml
# Traffic splitting (canary)
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: web
  namespace: production
spec:
  hosts: ["web"]
  http:
    - route:
        - destination:
            host: web
            subset: v1
          weight: 90
        - destination:
            host: web
            subset: v2
          weight: 10
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,reset,connect-failure
      timeout: 10s

---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web
  namespace: production
spec:
  host: web
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    outlierDetection:                  # Circuit breaking
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

```yaml
# Authorization policy (L7)
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: api-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: api
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/web"]
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/*"]
    - from:
        - source:
            namespaces: ["monitoring"]
      to:
        - operation:
            methods: ["GET"]
            paths: ["/metrics", "/healthz"]
```

### Linkerd

Lighter weight than Istio. Rust-based micro-proxy instead of Envoy.

```bash
# Install
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Inject sidecar into a namespace
kubectl annotate namespace production linkerd.io/inject=enabled

# Traffic split
apiVersion: split.smi-spec.io/v1alpha4
kind: TrafficSplit
metadata:
  name: web
  namespace: production
spec:
  service: web
  backends:
    - service: web-v1
      weight: 900m    # 90%
    - service: web-v2
      weight: 100m    # 10%
```

### Service Mesh Comparison

| Feature | Istio | Linkerd | Cilium Service Mesh |
|---------|-------|---------|-------------------|
| Proxy | Envoy (C++) | linkerd2-proxy (Rust) | eBPF (no sidecar) |
| Resource Overhead | High (~100MB per sidecar) | Low (~20MB per proxy) | Minimal (kernel) |
| Feature Richness | Very high | Moderate | Growing |
| Complexity | High | Low-Medium | Medium |
| mTLS | Yes (automatic) | Yes (automatic) | Yes (automatic) |
| L7 Policies | Yes (rich) | Yes (basic) | Yes (via CiliumNetworkPolicy) |
| Multi-cluster | Yes | Yes (multi-cluster) | Yes (Cluster Mesh) |
| Best For | Full-featured mesh, Envoy ecosystem | Simplicity, resource-constrained | eBPF-native, existing Cilium users |

---

## 10.7 Progressive Delivery

### Canary Deployments with Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: web
  namespace: production
spec:
  replicas: 10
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
          image: myapp:2.0.0
          ports:
            - containerPort: 8080
  strategy:
    canary:
      canaryService: web-canary
      stableService: web-stable
      trafficRouting:
        istio:
          virtualServices:
            - name: web
              routes: [primary]
        # OR nginx:
        #   stableIngress: web-stable
        #   annotationPrefix: nginx.ingress.kubernetes.io
      steps:
        - setWeight: 5
        - pause: {duration: 5m}
        - analysis:
            templates:
              - templateName: success-rate
            args:
              - name: service-name
                value: web-canary
        - setWeight: 20
        - pause: {duration: 10m}
        - analysis:
            templates:
              - templateName: success-rate
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100
      analysis:
        successfulRunHistoryLimit: 3
        unsuccessfulRunHistoryLimit: 3

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: production
spec:
  args:
    - name: service-name
  metrics:
    - name: success-rate
      interval: 1m
      count: 5
      successCondition: result[0] > 0.95
      failureLimit: 3
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc:9090
          query: |
            sum(rate(http_requests_total{service="{{args.service-name}}",status=~"2.."}[5m]))
            /
            sum(rate(http_requests_total{service="{{args.service-name}}"}[5m]))
```

### Blue-Green Deployments

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: web
spec:
  strategy:
    blueGreen:
      activeService: web-active
      previewService: web-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 600
      prePromotionAnalysis:
        templates:
          - templateName: smoke-test
      postPromotionAnalysis:
        templates:
          - templateName: success-rate
```

---

## 10.8 Cost Optimization Patterns

### Right-Sizing

```bash
# Find over-provisioned pods (requests >> actual usage)
# Use VPA in recommendation mode
kubectl get vpa -n production -o yaml | grep -A20 recommendation

# Or query Prometheus
# CPU over-provisioning ratio
sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace)
/ sum(rate(container_cpu_usage_seconds_total[24h])) by (namespace)
```

### Spot/Preemptible Instances

```yaml
# Karpenter: prefer spot, fall back to on-demand
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-workers
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: [spot, on-demand]      # Spot preferred, on-demand fallback
        - key: kubernetes.io/arch
          operator: In
          values: [amd64]
```

```yaml
# Topology spread across capacity types
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: karpenter.sh/capacity-type
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: web
```

### Namespace Cost Allocation

```yaml
# Label namespaces for cost tracking
apiVersion: v1
kind: Namespace
metadata:
  name: team-orders
  labels:
    team: orders
    cost-center: CC-1234
    environment: production
```

### Cost Optimization Checklist

- [ ] Right-size pods: VPA recommendations → adjust requests/limits
- [ ] Use spot/preemptible for stateless workloads (typically 60-90% savings)
- [ ] Scale down dev/staging clusters at night and weekends
- [ ] Use Karpenter or Cluster Autoscaler for node-level scaling
- [ ] Set HPA on all production workloads
- [ ] Delete unused PVCs, snapshots, and load balancers
- [ ] Use ARM instances where possible (typically 20% cheaper)
- [ ] Use committed use discounts / savings plans for baseline capacity
- [ ] Monitor with Kubecost/OpenCost and set budgets
- [ ] Review and delete orphaned resources monthly

---

*Next: [Part 11 — kubectl Cheatsheet](11-kubectl-cheatsheet.md)*
