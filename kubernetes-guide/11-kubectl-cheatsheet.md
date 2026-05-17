# Part 11: kubectl Cheatsheet

---

## 11.1 Context and Configuration

```bash
# View current context
kubectl config current-context

# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context production-cluster

# Set default namespace for current context
kubectl config set-context --current --namespace=production

# View full kubeconfig
kubectl config view

# Merge kubeconfig files
KUBECONFIG=~/.kube/config:~/.kube/config-prod kubectl config view --merge --flatten > ~/.kube/merged

# Rename a context
kubectl config rename-context old-name new-name

# Delete a context
kubectl config delete-context staging-cluster

# Use a specific kubeconfig for one command
kubectl --kubeconfig=/path/to/config get pods

# Quick context/namespace switching (with kubectx/kubens)
kubectx production-cluster
kubens production
```

---

## 11.2 Viewing Resources

### Get Resources

```bash
# Basic listing
kubectl get pods
kubectl get pods -n production
kubectl get pods --all-namespaces                # or -A
kubectl get pods -o wide                         # Show node, IP
kubectl get pods -o yaml                         # Full YAML
kubectl get pods -o json                         # Full JSON
kubectl get pods -o name                         # Just resource names

# Multiple resource types
kubectl get pods,svc,deployments -n production

# Custom columns
kubectl get pods -o custom-columns=\
NAME:.metadata.name,\
STATUS:.status.phase,\
NODE:.spec.nodeName,\
IP:.status.podIP

# JSONPath
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'

# Sort by field
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
kubectl get pods --sort-by='.metadata.creationTimestamp'
kubectl get events --sort-by='.lastTimestamp'

# Filter by label
kubectl get pods -l app=web
kubectl get pods -l 'app in (web, api)'
kubectl get pods -l 'app=web,environment=production'
kubectl get pods -l 'app!=test'

# Filter by field
kubectl get pods --field-selector=status.phase=Running
kubectl get pods --field-selector=spec.nodeName=worker-1
kubectl get events --field-selector=type=Warning

# Show labels
kubectl get pods --show-labels
kubectl get pods -L app,version           # Show specific labels as columns
```

### Describe Resources

```bash
# Detailed information (events, conditions, configuration)
kubectl describe pod my-app-pod -n production
kubectl describe node worker-1
kubectl describe service web -n production
kubectl describe deployment web -n production
kubectl describe pvc db-data -n production
kubectl describe ingress web-ingress -n production
```

### Resource Types Reference

```bash
# List all available resource types
kubectl api-resources

# List namespaced resources only
kubectl api-resources --namespaced=true

# List resources in a specific API group
kubectl api-resources --api-group=apps

# List resources with specific verbs
kubectl api-resources --verbs=list,get

# Explain a resource (built-in documentation)
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.resources
kubectl explain deployment.spec.strategy --recursive
```

---

## 11.3 Creating and Applying Resources

```bash
# Apply from file (declarative — preferred)
kubectl apply -f deployment.yaml
kubectl apply -f ./k8s/                           # All files in directory
kubectl apply -f https://example.com/manifest.yaml
kubectl apply -k ./overlays/production/           # Kustomize

# Preview changes before applying
kubectl diff -f deployment.yaml

# Create from file (imperative — errors if exists)
kubectl create -f deployment.yaml

# Create resources imperatively (quick one-offs)
kubectl create namespace staging
kubectl create deployment web --image=nginx:latest --replicas=3
kubectl create service clusterip web --tcp=80:8080
kubectl create configmap app-config --from-literal=KEY=value --from-file=config.yaml
kubectl create secret generic db-creds --from-literal=password=secret
kubectl create job test-job --image=busybox -- echo "hello"
kubectl create cronjob daily-job --image=busybox --schedule="0 2 * * *" -- echo "daily"

# Generate YAML without creating (--dry-run=client -o yaml)
kubectl create deployment web --image=nginx --dry-run=client -o yaml > deployment.yaml
kubectl create service clusterip web --tcp=80:8080 --dry-run=client -o yaml > service.yaml
kubectl run debug --image=busybox --dry-run=client -o yaml -- sleep 3600 > debug-pod.yaml

# Server-side dry run (validates against API server)
kubectl apply -f deployment.yaml --dry-run=server

# Replace (full object replacement)
kubectl replace -f deployment.yaml

# Force replace (delete and recreate)
kubectl replace --force -f deployment.yaml
```

---

## 11.4 Editing and Patching

```bash
# Edit in-place (opens $EDITOR)
kubectl edit deployment web -n production

# Patch (strategic merge patch)
kubectl patch deployment web -n production -p '{"spec":{"replicas":5}}'

# Patch (JSON patch)
kubectl patch deployment web -n production --type='json' \
  -p='[{"op":"replace","path":"/spec/replicas","value":5}]'

# Patch (merge patch)
kubectl patch deployment web -n production --type='merge' \
  -p='{"spec":{"template":{"spec":{"containers":[{"name":"web","image":"myapp:2.0"}]}}}}'

# Set image directly
kubectl set image deployment/web web=myapp:2.0.0 -n production

# Set resources
kubectl set resources deployment/web -c web --requests=cpu=200m,memory=256Mi -n production

# Set environment variables
kubectl set env deployment/web DB_HOST=postgres.production.svc -n production

# Set service account
kubectl set serviceaccount deployment/web my-service-account -n production
```

---

## 11.5 Deleting Resources

```bash
# Delete by name
kubectl delete pod my-pod -n production
kubectl delete deployment web -n production
kubectl delete svc,deployment -l app=web -n production

# Delete from file
kubectl delete -f deployment.yaml

# Delete all pods in namespace
kubectl delete pods --all -n staging

# Delete with grace period
kubectl delete pod my-pod --grace-period=60
kubectl delete pod my-pod --grace-period=0 --force   # Immediate (last resort)

# Delete namespace (deletes everything in it)
kubectl delete namespace staging

# Delete stuck resources (remove finalizers)
kubectl patch <resource-type> <name> -p '{"metadata":{"finalizers":null}}' --type=merge
```

---

## 11.6 Scaling and Rollouts

```bash
# Scale deployment
kubectl scale deployment web --replicas=5 -n production

# Autoscale
kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=70 -n production

# Rollout commands
kubectl rollout status deployment/web -n production
kubectl rollout history deployment/web -n production
kubectl rollout history deployment/web --revision=3 -n production
kubectl rollout undo deployment/web -n production
kubectl rollout undo deployment/web --to-revision=3 -n production
kubectl rollout pause deployment/web -n production
kubectl rollout resume deployment/web -n production
kubectl rollout restart deployment/web -n production    # Rolling restart
```

---

## 11.7 Executing and Debugging

```bash
# Execute command in pod
kubectl exec my-pod -- ls /app
kubectl exec my-pod -c sidecar -- cat /etc/config

# Interactive shell
kubectl exec -it my-pod -- /bin/sh
kubectl exec -it my-pod -- /bin/bash
kubectl exec -it my-pod -c app -- /bin/sh

# Debug with ephemeral container (K8s 1.25+)
kubectl debug -it my-pod --image=nicolaka/netshoot --target=app
kubectl debug -it my-pod --image=busybox -- /bin/sh

# Debug by copying pod (with modified command)
kubectl debug my-pod -it --copy-to=debug-pod --container=app -- /bin/sh

# Debug a node
kubectl debug node/worker-1 -it --image=ubuntu

# Run a temporary pod
kubectl run debug --image=nicolaka/netshoot --rm -it --restart=Never -- /bin/bash
kubectl run curl --image=curlimages/curl --rm -it --restart=Never -- curl http://web.production.svc
kubectl run pg-client --image=postgres:16 --rm -it --restart=Never -- psql -h postgres -U admin
```

---

## 11.8 Logs

```bash
# View logs
kubectl logs my-pod
kubectl logs my-pod -c sidecar               # Specific container
kubectl logs my-pod --all-containers          # All containers

# Previous instance (after crash)
kubectl logs my-pod --previous

# Follow (stream)
kubectl logs -f my-pod

# Tail
kubectl logs my-pod --tail=100

# Time-based
kubectl logs my-pod --since=1h
kubectl logs my-pod --since-time="2025-03-15T14:00:00Z"

# All pods with a label
kubectl logs -l app=web --all-containers -n production

# With timestamps
kubectl logs my-pod --timestamps

# Dump logs to file
kubectl logs my-pod > pod-logs.txt
```

---

## 11.9 Port Forwarding and Proxying

```bash
# Forward local port to pod port
kubectl port-forward my-pod 8080:8080 -n production
kubectl port-forward my-pod 8080:8080 --address=0.0.0.0    # Listen on all interfaces

# Forward to a service
kubectl port-forward svc/web 8080:80 -n production

# Forward to a deployment (picks a pod)
kubectl port-forward deployment/web 8080:8080 -n production

# API server proxy
kubectl proxy                                    # http://localhost:8001
kubectl proxy --port=8080 --address=0.0.0.0      # Custom port and address
```

---

## 11.10 Copying Files

```bash
# Copy file from pod to local
kubectl cp production/my-pod:/var/log/app.log ./app.log
kubectl cp production/my-pod:/var/log/app.log ./app.log -c sidecar

# Copy file from local to pod
kubectl cp ./config.yaml production/my-pod:/etc/app/config.yaml

# Copy directory
kubectl cp production/my-pod:/var/log ./logs/
```

---

## 11.11 Labels and Annotations

```bash
# Add label
kubectl label pod my-pod team=platform
kubectl label namespace production env=prod

# Update label (overwrite)
kubectl label pod my-pod team=infrastructure --overwrite

# Remove label
kubectl label pod my-pod team-

# Add annotation
kubectl annotate deployment web description="Main web frontend"

# Remove annotation
kubectl annotate deployment web description-

# Label all pods matching a selector
kubectl label pods -l app=web tier=frontend
```

---

## 11.12 Node Operations

```bash
# List nodes
kubectl get nodes -o wide

# Node details
kubectl describe node worker-1

# Resource usage
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=cpu

# Cordon (unschedulable)
kubectl cordon worker-1

# Uncordon
kubectl uncordon worker-1

# Drain (evict all pods)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# Taint
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule

# Remove taint
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-
```

---

## 11.13 RBAC Inspection

```bash
# Check permissions
kubectl auth can-i create deployments -n production
kubectl auth can-i '*' '*'                                    # Am I cluster-admin?
kubectl auth can-i create pods --as=jane@example.com -n production
kubectl auth can-i list secrets --as=system:serviceaccount:production:my-app

# List all permissions
kubectl auth can-i --list -n production
kubectl auth can-i --list --as=jane@example.com

# View roles
kubectl get roles -n production
kubectl get clusterroles
kubectl describe role pod-reader -n production
kubectl describe clusterrole admin

# View bindings
kubectl get rolebindings -n production
kubectl get clusterrolebindings

# Who can do what? (requires rakkess plugin)
kubectl access-matrix -n production
```

---

## 11.14 Secrets and ConfigMaps

```bash
# Create secret
kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password=secret \
  -n production

# Create from file
kubectl create secret generic tls-cert \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem

# Create TLS secret
kubectl create secret tls app-tls --cert=./tls.crt --key=./tls.key

# View secret (base64 encoded)
kubectl get secret db-creds -n production -o yaml

# Decode secret value
kubectl get secret db-creds -n production -o jsonpath='{.data.password}' | base64 -d

# Create ConfigMap
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=DB_HOST=postgres.production.svc

kubectl create configmap nginx-config --from-file=nginx.conf

# View ConfigMap
kubectl get configmap app-config -n production -o yaml
```

---

## 11.15 Resource Usage and Capacity

```bash
# Node resource usage (requires metrics-server)
kubectl top nodes

# Pod resource usage
kubectl top pods -n production
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory
kubectl top pods -n production --containers     # Per-container breakdown

# Resource quotas
kubectl describe resourcequota -n production

# Limit ranges
kubectl describe limitrange -n production

# PVC usage
kubectl get pvc -n production
kubectl describe pvc db-data -n production
```

---

## 11.16 Events and Debugging

```bash
# Namespace events (sorted by time)
kubectl get events -n production --sort-by='.lastTimestamp'

# Warning events only
kubectl get events -n production --field-selector=type=Warning

# Watch events in real-time
kubectl get events -n production --watch

# All events cluster-wide
kubectl get events -A --sort-by='.lastTimestamp'

# Component status (control plane)
kubectl get componentstatuses      # Deprecated in newer K8s
kubectl get --raw /healthz         # API server health
kubectl get --raw /readyz          # API server readiness
kubectl get --raw /livez           # API server liveness
```

---

## 11.17 Cluster Management

```bash
# Cluster info
kubectl cluster-info
kubectl cluster-info dump                        # Full debug dump
kubectl cluster-info dump --output-directory=./dump/

# API server
kubectl get --raw /api/v1                       # Core API resources
kubectl get --raw /apis                          # All API groups
kubectl get --raw /version                       # K8s version

# Resource API discovery
kubectl api-resources                            # All resource types
kubectl api-resources --namespaced=true          # Namespaced only
kubectl api-resources --verbs=list,get           # Listable resources
kubectl api-versions                             # All API versions

# Namespace management
kubectl get namespaces
kubectl create namespace staging
kubectl delete namespace staging
```

---

## 11.18 Advanced Querying

```bash
# Count pods per namespace
kubectl get pods -A --no-headers | awk '{print $1}' | sort | uniq -c | sort -rn

# Find pods not in Running state
kubectl get pods -A --field-selector=status.phase!=Running

# Find pods with high restart counts
kubectl get pods -A -o json | jq -r '.items[] | select(.status.containerStatuses[]?.restartCount > 5) | "\(.metadata.namespace)/\(.metadata.name): \(.status.containerStatuses[0].restartCount) restarts"'

# List all images in use
kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' | sort -u

# Find pods without resource limits
kubectl get pods -A -o json | jq -r '.items[] | select(.spec.containers[].resources.limits == null) | "\(.metadata.namespace)/\(.metadata.name)"'

# Find pods on a specific node
kubectl get pods -A --field-selector=spec.nodeName=worker-1

# Get all endpoints for a service
kubectl get endpoints web -n production -o json | jq '.subsets[].addresses[].ip'

# List all PVCs and their status
kubectl get pvc -A -o custom-columns=\
NAMESPACE:.metadata.namespace,\
NAME:.metadata.name,\
STATUS:.status.phase,\
VOLUME:.spec.volumeName,\
CAPACITY:.status.capacity.storage,\
STORAGECLASS:.spec.storageClassName

# Find unbound PVCs
kubectl get pvc -A --field-selector=status.phase!=Bound
```

---

## 11.19 Useful kubectl Plugins (via krew)

```bash
# Install krew (plugin manager)
# https://krew.sigs.k8s.io/docs/user-guide/setup/install/

# Essential plugins
kubectl krew install ctx              # Fast context switching
kubectl krew install ns               # Fast namespace switching
kubectl krew install neat             # Clean YAML output (remove managed fields)
kubectl krew install tree             # Show resource ownership hierarchy
kubectl krew install images           # List container images
kubectl krew install access-matrix    # RBAC access matrix (rakkess)
kubectl krew install who-can          # Show who can perform an action
kubectl krew install resource-capacity # Node resource allocation
kubectl krew install ktop             # Top-like TUI for K8s
kubectl krew install stern            # Multi-pod log tailing
kubectl krew install sniff            # Packet capture on pods
kubectl krew install view-secret      # Decode and view secrets
kubectl krew install diff             # Diff live vs local resources
kubectl krew install node-shell       # Shell into a node
kubectl krew install cost             # OpenCost integration

# Usage examples
kubectl ctx production                # Switch context
kubectl ns production                 # Switch namespace
kubectl get pod my-pod -o yaml | kubectl neat  # Clean YAML
kubectl tree deployment web           # Show owned ReplicaSets, Pods
kubectl who-can create pods -n production
kubectl resource-capacity --sort cpu.util --util
kubectl stern -n production -l app=web     # Tail logs from all web pods
kubectl view-secret db-creds -n production # Show decoded secret
```

---

## 11.20 Shell Productivity

### Aliases

```bash
# Essential aliases
alias k='kubectl'
alias kx='kubectl config use-context'
alias kn='kubectl config set-context --current --namespace'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kgs='kubectl get svc'
alias kgd='kubectl get deployments'
alias kgi='kubectl get ingress'
alias kgn='kubectl get nodes'
alias kdp='kubectl describe pod'
alias kds='kubectl describe svc'
alias kdd='kubectl describe deployment'
alias kl='kubectl logs'
alias klf='kubectl logs -f'
alias ke='kubectl exec -it'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kpf='kubectl port-forward'
alias kt='kubectl top'
alias ktp='kubectl top pods'
alias ktn='kubectl top nodes'
alias kge='kubectl get events --sort-by=.lastTimestamp'
alias krr='kubectl rollout restart'
alias krs='kubectl rollout status'
```

### Bash/Zsh Completion

```bash
# Bash
source <(kubectl completion bash)
echo 'source <(kubectl completion bash)' >> ~/.bashrc
complete -o default -F __start_kubectl k    # Enable completion for alias 'k'

# Zsh
source <(kubectl completion zsh)
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
```

### Fzf Integration

```bash
# Interactive pod selection for logs
function klogs() {
  local pod=$(kubectl get pods -n ${1:-default} --no-headers | fzf --height=20 | awk '{print $1}')
  [ -n "$pod" ] && kubectl logs -f "$pod" -n ${1:-default}
}

# Interactive pod selection for exec
function kexec() {
  local pod=$(kubectl get pods -n ${1:-default} --no-headers | fzf --height=20 | awk '{print $1}')
  [ -n "$pod" ] && kubectl exec -it "$pod" -n ${1:-default} -- /bin/sh
}
```

---

## 11.21 Quick Reference Tables

### Resource Short Names

| Short | Full Resource |
|-------|--------------|
| `po` | pods |
| `svc` | services |
| `deploy` | deployments |
| `ds` | daemonsets |
| `sts` | statefulsets |
| `rs` | replicasets |
| `cm` | configmaps |
| `sa` | serviceaccounts |
| `ns` | namespaces |
| `no` | nodes |
| `pv` | persistentvolumes |
| `pvc` | persistentvolumeclaims |
| `sc` | storageclasses |
| `ing` | ingresses |
| `netpol` | networkpolicies |
| `ep` | endpoints |
| `hpa` | horizontalpodautoscalers |
| `pdb` | poddisruptionbudgets |
| `cj` | cronjobs |
| `ev` | events |

### Common Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Application error |
| 126 | Command not executable |
| 127 | Command not found |
| 137 | SIGKILL (OOMKilled) |
| 143 | SIGTERM (graceful shutdown) |

### Resource Units

| Unit | Meaning | Example |
|------|---------|---------|
| `m` | Millicores (CPU) | `100m` = 0.1 CPU |
| `Ki` | Kibibytes (1024 bytes) | `256Ki` |
| `Mi` | Mebibytes (1024² bytes) | `512Mi` |
| `Gi` | Gibibytes (1024³ bytes) | `100Gi` |
| `Ti` | Tebibytes (1024⁴ bytes) | `1Ti` |
| `n` | Nanoseconds | Used in metrics |

---

*This completes the Kubernetes Knowledge Base.*

*Return to [Index](00-index.md)*
