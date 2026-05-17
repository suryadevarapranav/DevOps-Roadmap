# Part 3: Workloads and Scheduling

---

## 3.1 Pod — The Fundamental Unit

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  containers:
    - name: app
      image: myapp:1.0.0
      ports:
        - containerPort: 8080
      env:
        - name: DB_HOST
          value: "postgres.default.svc.cluster.local"
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
      resources:
        requests:
          cpu: 100m         # 0.1 CPU core
          memory: 128Mi
        limits:
          cpu: 500m         # 0.5 CPU core
          memory: 512Mi
      livenessProbe:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 15
        periodSeconds: 10
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
      startupProbe:
        httpGet:
          path: /health
          port: 8080
        failureThreshold: 30
        periodSeconds: 10
      volumeMounts:
        - name: data
          mountPath: /app/data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-app-data
  restartPolicy: Always    # Always | OnFailure | Never
  terminationGracePeriodSeconds: 30
```

### Probe Types

| Probe | Purpose | If Fails |
|-------|---------|----------|
| **Startup** | Is the app still starting up? | Keeps checking; prevents liveness from killing a slow starter |
| **Liveness** | Is the app alive? | Container is killed and restarted |
| **Readiness** | Is the app ready to receive traffic? | Pod removed from Service endpoints (no traffic) |

### Resource Requests vs Limits

| Setting | Purpose | What Happens If Exceeded |
|---------|---------|------------------------|
| **Request** | Minimum guaranteed resources; used by scheduler | — (guaranteed) |
| **Limit** | Maximum allowed | CPU: throttled. Memory: OOMKilled |

### QoS Classes

| Class | Condition | Eviction Priority |
|-------|-----------|------------------|
| **Guaranteed** | All containers have equal requests and limits | Last to be evicted |
| **Burstable** | At least one container has request or limit set | Medium |
| **BestEffort** | No requests or limits set | First to be evicted |

---

## 3.2 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # 1 extra pod during update
      maxUnavailable: 0     # Zero downtime
  revisionHistoryLimit: 10
  template:
    metadata:
      labels:
        app: web
        version: v2
    spec:
      containers:
        - name: web
          image: myapp:2.0.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 1000m
              memory: 512Mi
```

### Rolling Update Mechanics

```
Initial state:  [v1] [v1] [v1]   (3 replicas of v1)

Step 1:         [v1] [v1] [v1] [v2]   (maxSurge=1: create 1 new pod)
Step 2:         [v1] [v1] [v2] [v2]   (maxUnavailable=0: remove old after new is ready)
Step 3:         [v1] [v2] [v2] [v2]
Step 4:         [v2] [v2] [v2]         (complete)
```

### Rollback

```bash
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web                  # Rollback to previous
kubectl rollout undo deployment/web --to-revision=3  # Rollback to specific revision
kubectl rollout pause deployment/web                 # Pause rollout
kubectl rollout resume deployment/web                # Resume rollout
```

---

## 3.3 StatefulSet

For stateful workloads requiring stable identities and persistent storage.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres          # Headless service for DNS
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:          # Each pod gets its own PVC
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3
        resources:
          requests:
            storage: 100Gi
```

### StatefulSet Guarantees

| Feature | Behavior |
|---------|----------|
| **Stable hostname** | `postgres-0`, `postgres-1`, `postgres-2` |
| **Stable DNS** | `postgres-0.postgres.default.svc.cluster.local` |
| **Ordered deployment** | Created 0 → 1 → 2; deleted 2 → 1 → 0 |
| **Stable storage** | Each pod gets its own PVC, retained on pod deletion |

---

## 3.4 DaemonSet

Runs exactly one pod per node (or selected nodes).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      tolerations:
        - effect: NoSchedule
          operator: Exists       # Run on ALL nodes including tainted
      containers:
        - name: fluentd
          image: fluentd:v1.16
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

**Use cases**: Log collectors, monitoring agents, network plugins, storage daemons.

---

## 3.5 Job and CronJob

```yaml
# One-time job
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  backoffLimit: 3
  activeDeadlineSeconds: 600
  template:
    spec:
      containers:
        - name: migrate
          image: myapp:1.0.0
          command: ["npm", "run", "migrate"]
      restartPolicy: Never

---
# Scheduled job
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-backup
spec:
  schedule: "0 2 * * *"          # 2 AM daily
  concurrencyPolicy: Forbid      # Don't run if previous still running
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup-tool:latest
          restartPolicy: OnFailure
```

---

## 3.6 Scheduling

### Node Selectors

```yaml
spec:
  nodeSelector:
    disktype: ssd
    topology.kubernetes.io/zone: us-east-1a
```

### Node Affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ["us-east-1a", "us-east-1b"]
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          preference:
            matchExpressions:
              - key: node-type
                operator: In
                values: ["high-memory"]
```

### Pod Anti-Affinity (spread replicas across nodes)

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values: ["web"]
          topologyKey: kubernetes.io/hostname
```

### Taints and Tolerations

```bash
# Taint a node (repels pods that don't tolerate it)
kubectl taint nodes node1 dedicated=gpu:NoSchedule

# Only pods with this toleration can be scheduled on node1
```

```yaml
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
```

### Topology Spread Constraints

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: web
```

---

*Next: [Part 4 — Networking](04-networking.md)*
