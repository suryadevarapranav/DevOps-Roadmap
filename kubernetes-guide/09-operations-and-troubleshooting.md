# Part 9: Operations and Troubleshooting

---

## 9.1 Cluster Lifecycle — Upgrades

### Kubernetes Release Cadence

- **Three minor releases per year** (e.g., 1.30, 1.31, 1.32).
- Each release supported for **~14 months** (12 months support + 2 months maintenance).
- **Skew policy**: kubelet can be up to 3 minor versions behind the API server (e.g., API server 1.31, kubelet 1.28). Control plane components must be within 1 minor version of each other.

### Upgrade Strategy

```
Upgrade Order:
  1. etcd (if self-managed)
  2. kube-apiserver
  3. kube-controller-manager, kube-scheduler, cloud-controller-manager
  4. kubelet (node by node)
  5. kube-proxy
  6. CNI plugin, CSI drivers (check compatibility matrices)

Always upgrade one minor version at a time: 1.29 → 1.30 → 1.31 (never skip)
```

### Managed Kubernetes Upgrades

| Provider | Control Plane | Nodes |
|----------|-------------|-------|
| **EKS** | `aws eks update-cluster-version` (in-place, ~15 min) | Update node group AMI + rolling restart |
| **GKE** | Auto-upgrade or `gcloud container clusters upgrade` | Surge upgrade (create new, drain old) |
| **AKS** | `az aks upgrade` | Node-by-node rolling upgrade |

### Pre-Upgrade Checklist

```bash
# 1. Check current version
kubectl version --short

# 2. Read release notes for EVERY version between current and target
#    Focus on: deprecations, API removals, behavior changes

# 3. Check for deprecated APIs in use
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis

# Or use pluto for static analysis
pluto detect-all-in-cluster

# 4. Verify PodDisruptionBudgets won't block node drains
kubectl get pdb --all-namespaces

# 5. Check etcd health
kubectl exec -n kube-system etcd-master -- etcdctl endpoint health

# 6. Take etcd backup
kubectl exec -n kube-system etcd-master -- etcdctl snapshot save /tmp/backup.db

# 7. Test upgrade on staging/dev cluster first — ALWAYS
```

### Node Drain and Cordon

```bash
# Cordon: Mark node as unschedulable (no new pods)
kubectl cordon node-1

# Drain: Evict all pods from node (respects PDBs)
kubectl drain node-1 \
  --ignore-daemonsets \           # DaemonSets can't be evicted
  --delete-emptydir-data \        # Pods with emptyDir will lose data
  --grace-period=60 \             # Give pods 60s to shut down
  --timeout=300s                  # Total drain timeout

# Uncordon: Make node schedulable again
kubectl uncordon node-1
```

### PodDisruptionBudget (PDB)

Ensures minimum availability during voluntary disruptions (drains, upgrades).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: production
spec:
  selector:
    matchLabels:
      app: web
  minAvailable: 2              # At least 2 pods must remain running
  # OR
  # maxUnavailable: 1          # At most 1 pod can be unavailable
  # OR
  # maxUnavailable: "25%"      # Percentage-based

  unhealthyPodEvictionPolicy: IfHealthy  # K8s 1.31+: only count healthy pods
```

**PDB gotchas**:
- `minAvailable` equal to `replicas` blocks all drains — node upgrades will hang.
- PDBs only protect against **voluntary** disruptions (drains, preemption). Node failure is involuntary.
- A PDB with `maxUnavailable: 0` will deadlock node drains.

---

## 9.2 etcd Operations

### etcd Health Checks

```bash
# Check cluster health
etcdctl endpoint health --cluster

# Check cluster status (leader, DB size, raft index)
etcdctl endpoint status --cluster -w table

# Check member list
etcdctl member list -w table

# Check for slow disk (alarms)
etcdctl alarm list
```

### etcd Backup and Restore

```bash
# Snapshot backup
etcdctl snapshot save /backup/etcd-$(date +%Y%m%d-%H%M%S).db

# Verify snapshot
etcdctl snapshot status /backup/etcd-20250315-143000.db -w table

# Restore from snapshot (disaster recovery)
# 1. Stop all API servers
# 2. Stop etcd on all nodes
# 3. Restore on each node (different data-dir)
etcdctl snapshot restore /backup/etcd-20250315-143000.db \
  --name etcd-0 \
  --initial-cluster etcd-0=https://10.0.1.10:2380,etcd-1=https://10.0.1.11:2380,etcd-2=https://10.0.1.12:2380 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-advertise-peer-urls https://10.0.1.10:2380 \
  --data-dir /var/lib/etcd-restore

# 4. Update etcd config to use new data-dir
# 5. Start etcd on all nodes
# 6. Start API servers
# 7. Verify cluster state
```

### etcd Performance Tuning

| Parameter | Default | Recommendation | Impact |
|-----------|---------|---------------|--------|
| `heartbeat-interval` | 100ms | 100-500ms (match network latency) | Leader election stability |
| `election-timeout` | 1000ms | 5x heartbeat (500-2500ms) | Leader election speed |
| `snapshot-count` | 100000 | 10000 (reduce WAL size) | Disk usage vs recovery time |
| `quota-backend-bytes` | 2GB | 8GB max | Database size limit |
| Disk | Any | **NVMe SSD** (< 10ms p99 fsync) | Most critical tuning |
| `auto-compaction-mode` | periodic | revision | History cleanup method |
| `auto-compaction-retention` | 0 (off) | "1000" or "1h" | Prevent unbounded growth |

### etcd Defragmentation

```bash
# Check current DB size vs in-use
etcdctl endpoint status -w table
# Look for DB SIZE vs IN USE columns

# Defragment (run on each member, one at a time)
etcdctl defrag --endpoints=https://10.0.1.10:2379

# Clear alarms after resolving space issues
etcdctl alarm disarm
```

---

## 9.3 Disaster Recovery

### DR Strategies

| Strategy | RPO | RTO | Complexity |
|----------|-----|-----|-----------|
| **etcd snapshots** | Minutes (backup frequency) | 30-60 min | Low |
| **Velero backup/restore** | Minutes | 30-60 min | Medium |
| **GitOps rebuild** | Zero (Git is source of truth) | 15-30 min | Medium-High |
| **Multi-cluster active-active** | Zero | Seconds (DNS failover) | High |
| **Cluster API + GitOps** | Zero | 10-20 min (new cluster) | High |

### Velero Backup

```bash
# Install Velero with AWS provider
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.9.0 \
  --bucket my-velero-backups \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --secret-file ./credentials-velero

# Create backup
velero backup create production-backup \
  --include-namespaces production \
  --include-resources deployments,services,configmaps,secrets,pvc \
  --snapshot-volumes

# Schedule daily backups
velero schedule create daily-production \
  --schedule="0 2 * * *" \
  --include-namespaces production \
  --ttl 720h

# Restore
velero restore create --from-backup production-backup \
  --namespace-mappings production:production-restored
```

### GitOps-Based DR

If all cluster state is in Git (Flux/ArgoCD), recovery is:

```
1. Provision new cluster (Terraform/Cluster API)
2. Install Flux/ArgoCD
3. Point to Git repository
4. GitOps reconciles all resources automatically
5. Restore persistent data from volume snapshots/backups
```

This approach requires **discipline**: nothing manual, everything in Git.

---

## 9.4 Certificate Management

### Cluster PKI

Kubernetes uses TLS certificates extensively:

| Certificate | Default Validity | Used By |
|------------|-----------------|---------|
| CA (cluster root) | 10 years | Signs all other certificates |
| API server | 1 year | API server TLS |
| API server → kubelet | 1 year | API server client cert for kubelet |
| kubelet client | 1 year | kubelet authentication to API server |
| Front proxy | 1 year | API aggregation layer |
| etcd server/peer | 1 year | etcd TLS |
| ServiceAccount signing | 10 years | JWT token signing |

### Certificate Renewal (kubeadm)

```bash
# Check certificate expiration
kubeadm certs check-expiration

# Renew all certificates
kubeadm certs renew all

# Restart control plane components after renewal
# (static pods in /etc/kubernetes/manifests/ auto-restart when certs change)
```

### cert-manager (Application TLS)

```yaml
# ClusterIssuer (Let's Encrypt)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          ingress:
            class: nginx
      - dns01:
          route53:
            region: us-east-1

---
# Certificate request
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app-tls
  namespace: production
spec:
  secretName: app-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  commonName: app.example.com
  dnsNames:
    - app.example.com
    - api.example.com
  duration: 2160h      # 90 days
  renewBefore: 360h    # Renew 15 days before expiry
```

---

## 9.5 Resource Management

### LimitRange (Default Limits per Namespace)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
    - type: Container
      default:               # Default limits (if not specified)
        cpu: 500m
        memory: 256Mi
      defaultRequest:        # Default requests (if not specified)
        cpu: 100m
        memory: 128Mi
      max:                   # Maximum allowed
        cpu: 4
        memory: 8Gi
      min:                   # Minimum allowed
        cpu: 50m
        memory: 64Mi
    - type: Pod
      max:
        cpu: 8
        memory: 16Gi
    - type: PersistentVolumeClaim
      max:
        storage: 500Gi
      min:
        storage: 1Gi
```

### ResourceQuota (Namespace-Level Caps)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    # Compute
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.cpu: "40"
    limits.memory: 80Gi

    # Object counts
    pods: "100"
    services: "20"
    secrets: "50"
    configmaps: "50"
    persistentvolumeclaims: "30"
    services.loadbalancers: "5"
    services.nodeports: "0"          # Disallow NodePort services

    # Storage
    requests.storage: 500Gi
    fast-ssd.storageclass.storage.k8s.io/requests.storage: 200Gi
```

```bash
# Check quota usage
kubectl describe resourcequota production-quota -n production
```

---

## 9.6 Troubleshooting Framework

### The Diagnostic Ladder

```
1. Is the cluster healthy?
   └── kubectl get nodes
   └── kubectl get componentstatuses (deprecated, use healthz endpoints)
   └── kubectl get --raw /healthz

2. Is the workload running?
   └── kubectl get pods -n <ns>
   └── Look at STATUS, RESTARTS, AGE

3. Why isn't it running?
   └── kubectl describe pod <pod>
   └── Check Events section
   └── kubectl logs <pod> [-c container] [--previous]

4. Is it reachable?
   └── kubectl exec debug-pod -- curl http://<service>:<port>
   └── kubectl get endpoints <service>
   └── kubectl get svc <service>

5. What's happening inside?
   └── kubectl exec -it <pod> -- /bin/sh
   └── kubectl debug <pod> --image=nicolaka/netshoot
   └── kubectl port-forward <pod> 8080:8080
```

### Pod Status Troubleshooting

| Status | Meaning | Common Causes | Resolution |
|--------|---------|--------------|------------|
| **Pending** | Not scheduled | Insufficient resources, node selector mismatch, unbound PVC, taints | Check `kubectl describe pod` Events |
| **ContainerCreating** | Image pulling or volume mounting | Large image, imagePullSecrets missing, PVC not bound, CSI driver issue | Check events, describe PVC |
| **ImagePullBackOff** | Cannot pull image | Wrong image name/tag, private registry without credentials, rate limiting | Verify image exists, check imagePullSecrets |
| **CrashLoopBackOff** | Container repeatedly crashes | App error, missing config/secret, permission denied, OOMKilled | `kubectl logs --previous`, check exit code |
| **Error** | Container exited with error | Application failure | `kubectl logs`, check exit code |
| **OOMKilled** | Out of memory | Memory limit too low, memory leak | Increase limit or fix leak, check `kubectl describe pod` |
| **Evicted** | Node under pressure | Disk/memory pressure on node, no resource requests set | Set requests, check node conditions |
| **Terminating** (stuck) | Pod won't delete | Finalizer blocking, PDB preventing eviction, stuck volume unmount | Check finalizers, force delete as last resort |
| **Unknown** | Node unreachable | Node crashed, network partition | Check node status, kubelet logs |

### Exit Codes

| Code | Signal | Meaning |
|------|--------|---------|
| 0 | — | Success (normal exit) |
| 1 | — | General application error |
| 2 | — | Shell built-in misuse |
| 126 | — | Command not executable |
| 127 | — | Command not found |
| 128+N | Signal N | Killed by signal N |
| 137 | SIGKILL (9) | OOMKilled or `kubectl delete --force` |
| 139 | SIGSEGV (11) | Segmentation fault |
| 143 | SIGTERM (15) | Graceful termination (normal shutdown) |

### Service/Network Troubleshooting

```bash
# 1. Check if pod is running and ready
kubectl get pods -l app=web -n production -o wide

# 2. Check service and endpoints
kubectl get svc web -n production
kubectl get endpoints web -n production
# If endpoints are empty: selector doesn't match pod labels, or pod isn't Ready

# 3. DNS resolution
kubectl exec debug-pod -- nslookup web.production.svc.cluster.local
kubectl exec debug-pod -- nslookup kubernetes.default.svc.cluster.local

# 4. Direct pod connectivity
kubectl exec debug-pod -- curl -v http://<pod-ip>:8080/health

# 5. Service connectivity
kubectl exec debug-pod -- curl -v http://web.production.svc:80/health

# 6. Check NetworkPolicies
kubectl get networkpolicy -n production
# NetworkPolicies are additive — if any policy selects a pod, traffic not
# explicitly allowed by any policy is denied

# 7. Port-forward for local testing
kubectl port-forward svc/web 8080:80 -n production
```

### Debugging with Ephemeral Containers (K8s 1.25+)

```bash
# Attach a debug container to a running pod (no restart needed)
kubectl debug -it my-app-pod --image=nicolaka/netshoot --target=app

# Debug a CrashLoopBackOff pod (copy with modified command)
kubectl debug my-app-pod -it --copy-to=debug-pod --container=app -- /bin/sh

# Debug a node (creates a privileged pod on the node)
kubectl debug node/worker-1 -it --image=ubuntu
```

### Log Analysis

```bash
# Current logs
kubectl logs my-app-pod -n production

# Previous instance logs (after a crash)
kubectl logs my-app-pod -n production --previous

# Specific container in multi-container pod
kubectl logs my-app-pod -c sidecar -n production

# Follow logs in real-time
kubectl logs -f my-app-pod -n production

# Logs from all pods matching a label
kubectl logs -l app=web -n production --all-containers

# Last 100 lines
kubectl logs my-app-pod --tail=100

# Logs since a specific time
kubectl logs my-app-pod --since=1h
kubectl logs my-app-pod --since-time="2025-03-15T14:00:00Z"
```

### Common Troubleshooting Scenarios

#### Scenario 1: Pod Stuck in Pending

```bash
kubectl describe pod stuck-pod -n production
# Look at Events:
#   "0/10 nodes are available: 5 Insufficient cpu, 5 Insufficient memory"
#   → Cluster needs more capacity or pod requests are too high

#   "0/10 nodes are available: 10 node(s) didn't match Pod's node affinity/selector"
#   → Check nodeSelector/affinity, label your nodes

#   "persistentvolumeclaim "data" not found" or "waiting for a volume to be created"
#   → Check PVC exists, StorageClass is correct, CSI driver is running
```

#### Scenario 2: CrashLoopBackOff

```bash
# Check why it's crashing
kubectl logs crashing-pod --previous -n production

# Check exit code
kubectl get pod crashing-pod -n production -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'
# {"exitCode":137,"reason":"OOMKilled"} → Increase memory limit
# {"exitCode":1,"reason":"Error"} → Application error, check logs

# Check if config/secret is missing
kubectl describe pod crashing-pod -n production | grep -A5 "Environment"
kubectl get secret db-credentials -n production
kubectl get configmap app-config -n production
```

#### Scenario 3: Service Returns 503

```bash
# Check endpoints
kubectl get endpoints my-service -n production
# Empty? → Pod selector doesn't match, or readiness probe failing

# Check pod readiness
kubectl get pods -l app=my-service -n production
# READY column: 0/1 means readiness probe failing

# Check readiness probe
kubectl describe pod my-service-pod -n production | grep -A10 "Readiness"

# Test the health endpoint directly
kubectl exec my-service-pod -- curl -v localhost:8080/ready
```

#### Scenario 4: Slow Performance

```bash
# Check resource usage vs limits
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory
kubectl top nodes

# Check for CPU throttling
kubectl exec -it my-app-pod -- cat /sys/fs/cgroup/cpu/cpu.stat
# Look for nr_throttled and throttled_time

# Check if node is under pressure
kubectl describe node worker-1 | grep -A5 Conditions
# DiskPressure, MemoryPressure, PIDPressure → Node is stressed

# Check for noisy neighbors
kubectl top pods -n production --sort-by=cpu | head -10
```

#### Scenario 5: Failed Deployment Rollout

```bash
# Check rollout status
kubectl rollout status deployment/web -n production
# "Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination..."

# Check why new pods aren't becoming ready
kubectl get pods -l app=web -n production
kubectl describe pod web-new-replicaset-pod -n production

# Check for PDB blocking the rollout
kubectl get pdb -n production

# If stuck, rollback
kubectl rollout undo deployment/web -n production

# Check rollout history
kubectl rollout history deployment/web -n production
```

---

## 9.7 Maintenance Operations

### Scaling

```bash
# Manual scaling
kubectl scale deployment web --replicas=5 -n production

# Autoscaling (HPA)
kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=70 -n production
```

### Rolling Restart (Force Re-Pull, Config Refresh)

```bash
# Trigger rolling restart without changing the spec
kubectl rollout restart deployment/web -n production
```

### Label and Annotation Management

```bash
# Add labels
kubectl label pods my-pod team=platform
kubectl label namespace production environment=prod

# Remove labels
kubectl label pods my-pod team-

# Annotations
kubectl annotate deployment web description="Main web frontend"
```

### Resource Patching

```bash
# Strategic merge patch (merge with existing)
kubectl patch deployment web -n production -p '{"spec":{"replicas":5}}'

# JSON patch (precise operations)
kubectl patch deployment web -n production --type='json' \
  -p='[{"op":"replace","path":"/spec/replicas","value":5}]'

# Patch from file
kubectl patch deployment web -n production --patch-file patch.yaml
```

---

## 9.8 Cluster Inspection Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes -o wide
kubectl api-resources                    # List all available resource types
kubectl api-versions                     # List all API versions

# Resource usage
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=memory

# Check what's consuming quota
kubectl describe resourcequota -n production

# View all resources in a namespace
kubectl get all -n production            # Note: 'all' doesn't include everything
kubectl api-resources --verbs=list --namespaced -o name | \
  xargs -I {} kubectl get {} -n production --show-labels 2>/dev/null

# Check RBAC
kubectl auth can-i --list --namespace production
kubectl auth can-i create deployments --as jane@example.com -n production

# View raw resource YAML
kubectl get deployment web -n production -o yaml

# Diff before applying
kubectl diff -f deployment.yaml
```

---

## 9.9 Operational Best Practices

### Change Management

1. **Never `kubectl edit` in production** — always apply from Git-controlled manifests.
2. **Use `kubectl diff`** before `kubectl apply` to preview changes.
3. **Deploy via CI/CD pipeline**, not from developer laptops.
4. **Blue-green or canary** for high-risk changes.
5. **Always have a rollback plan** — `kubectl rollout undo` or revert the Git commit.

### Capacity Planning

```
Rule of thumb:
  Total cluster capacity = Peak demand × 1.3 (30% headroom)
  Per-namespace quota = Allocated share × 1.2 (20% burst room)
  Per-pod requests = P95 actual usage × 1.2 (20% buffer)
  Per-pod limits = Requests × 2 (allow burst)
```

### On-Call Runbooks

Every alert should link to a runbook that includes:
1. **What's happening** — human-readable description.
2. **Impact** — what users are affected and how.
3. **Diagnostic steps** — specific commands to run.
4. **Remediation steps** — how to fix it.
5. **Escalation path** — who to page if you can't fix it.

### Health Check Architecture

```yaml
# Production-grade health endpoints
livenessProbe:
  httpGet:
    path: /healthz        # Is the process alive? (deadlock detection)
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3
  timeoutSeconds: 5

readinessProbe:
  httpGet:
    path: /readyz         # Can this pod serve traffic? (dependencies up?)
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 3
  timeoutSeconds: 3

startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 30    # 30 × 10s = 5 min startup budget
  periodSeconds: 10
```

**Critical probe rules**:
- Liveness should **never** check external dependencies (or it will cascade-restart everything when the DB goes down).
- Readiness **should** check critical dependencies (to stop sending traffic until recovered).
- Startup probes give slow-starting apps time without liveness killing them prematurely.

---

*Next: [Part 10 — Advanced Patterns](10-advanced-patterns.md)*
