# Part 5: Azure Kubernetes Service (AKS)

## Table of Contents
1. [AKS Architecture](#aks-architecture)
2. [Creating and Configuring AKS](#creating-aks)
3. [Networking in AKS](#networking-in-aks)
4. [Identity and Security](#identity-and-security)
5. [Storage in AKS](#storage-in-aks)
6. [Monitoring and Observability](#monitoring-and-observability)
7. [Upgrades and Maintenance](#upgrades-and-maintenance)
8. [Production Best Practices](#production-best-practices)

---

## AKS Architecture

### Control Plane vs Data Plane

```
┌─────────────────────────────────────────────────────────────┐
│              Azure-Managed Control Plane (FREE)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ API Server   │  │   etcd       │  │  Scheduler   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐                       │
│  │ Controller   │  │  Cloud       │                       │
│  │  Manager     │  │  Controller  │                       │
│  └──────────────┘  └──────────────┘                       │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ Managed by Azure
                            ▼
┌─────────────────────────────────────────────────────────────┐
│        Customer-Managed Data Plane (Node Pools)             │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐ │
│  │          System Node Pool (required)                 │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │ │
│  │  │  Node 1  │  │  Node 2  │  │  Node 3  │          │ │
│  │  │ kubelet  │  │ kubelet  │  │ kubelet  │          │ │
│  │  │ kube-prox│  │ kube-prox│  │ kube-prox│          │ │
│  │  └──────────┘  └──────────┘  └──────────┘          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐ │
│  │          User Node Pool (workloads)                  │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │ │
│  │  │  Node 4  │  │  Node 5  │  │  Node N  │          │ │
│  │  └──────────┘  └──────────┘  └──────────┘          │ │
│  └──────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**What Azure Manages:**
- API server availability
- etcd backups and management
- Control plane upgrades
- SLA (99.95% with availability zones)

**What You Manage:**
- Node pools (VMs)
- Workload deployment
- Node upgrades
- Scaling
- Monitoring

### Node Pools

| Pool Type | Purpose | Taints | Use Case |
|-----------|---------|--------|----------|
| **System** | Kubernetes system pods | `CriticalAddonsOnly=true:NoSchedule` | CoreDNS, metrics-server |
| **User** | Application workloads | None (by default) | Your applications |

---

## Creating AKS

### Basic AKS Cluster

```bash
# Create resource group
RESOURCE_GROUP="rg-aks-prod-eastus2-001"
LOCATION="eastus2"
CLUSTER_NAME="aks-webapp-prod-eus2-001"

az group create --name $RESOURCE_GROUP --location $LOCATION

# Create AKS cluster (default networking)
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --location $LOCATION \
  --node-count 3 \
  --node-vm-size Standard_D4s_v5 \
  --zones 1 2 3 \
  --network-plugin azure \
  --enable-managed-identity \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 10 \
  --max-pods 110 \
  --kubernetes-version 1.29.2 \
  --tier standard \
  --generate-ssh-keys

# Get credentials
az aks get-credentials \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME

# Verify connection
kubectl get nodes
kubectl get pods --all-namespaces
```

### Production-Grade AKS Cluster

```bash
# Variables
RESOURCE_GROUP="rg-aks-prod-eastus2-001"
LOCATION="eastus2"
CLUSTER_NAME="aks-webapp-prod-eus2-001"
VNET_NAME="vnet-aks-prod-eastus2-001"
SUBNET_NAME="snet-aks-nodes"
ACR_NAME="acrwebappprodus2001"
LOG_WORKSPACE="log-aks-prod-eus2-001"

# Create virtual network
az network vnet create \
  --resource-group $RESOURCE_GROUP \
  --name $VNET_NAME \
  --address-prefixes 10.100.0.0/16 \
  --subnet-name $SUBNET_NAME \
  --subnet-prefixes 10.100.0.0/20  # 4096 IPs for nodes

# Get subnet ID
SUBNET_ID=$(az network vnet subnet show \
  --resource-group $RESOURCE_GROUP \
  --vnet-name $VNET_NAME \
  --name $SUBNET_NAME \
  --query id -o tsv)

# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name $LOG_WORKSPACE \
  --location $LOCATION

LOG_WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group $RESOURCE_GROUP \
  --workspace-name $LOG_WORKSPACE \
  --query id -o tsv)

# Create Azure Container Registry
az acr create \
  --resource-group $RESOURCE_GROUP \
  --name $ACR_NAME \
  --sku Premium \
  --location $LOCATION

# Create AKS cluster (production configuration)
az aks create \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --location $LOCATION \
  --node-count 3 \
  --node-vm-size Standard_D4s_v5 \
  --zones 1 2 3 \
  --vnet-subnet-id $SUBNET_ID \
  --network-plugin azure \
  --network-plugin-mode overlay \
  --network-dataplane cilium \
  --pod-cidr 192.168.0.0/16 \
  --service-cidr 10.200.0.0/16 \
  --dns-service-ip 10.200.0.10 \
  --enable-managed-identity \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 10 \
  --max-pods 250 \
  --node-osdisk-type Ephemeral \
  --node-osdisk-size 128 \
  --kubernetes-version 1.29.2 \
  --tier standard \
  --enable-addons monitoring \
  --workspace-resource-id $LOG_WORKSPACE_ID \
  --enable-azure-rbac \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --attach-acr $ACR_NAME \
  --generate-ssh-keys

# Add user node pool
az aks nodepool add \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name userpool01 \
  --node-count 3 \
  --node-vm-size Standard_D8s_v5 \
  --zones 1 2 3 \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 20 \
  --max-pods 250 \
  --mode User \
  --labels workload=general \
  --tags "Environment=Production" "CostCenter=Engineering"

# Add spot node pool (cost optimization)
az aks nodepool add \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name spotpool01 \
  --node-count 2 \
  --node-vm-size Standard_D8s_v5 \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --enable-cluster-autoscaler \
  --min-count 0 \
  --max-count 10 \
  --mode User \
  --labels workload=batch spot=true \
  --node-taints kubernetes.azure.com/scalesetpriority=spot:NoSchedule
```

### Node Pool Management

```bash
# List node pools
az aks nodepool list \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --output table

# Scale node pool manually
az aks nodepool scale \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name userpool01 \
  --node-count 5

# Update autoscaler settings
az aks nodepool update \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name userpool01 \
  --enable-cluster-autoscaler \
  --min-count 5 \
  --max-count 30

# Delete node pool
az aks nodepool delete \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name spotpool01
```

---

## Networking in AKS

### Network Plugin Comparison

| Plugin | IP Assignment | Complexity | Performance | Use Case |
|--------|---------------|------------|-------------|----------|
| **kubenet** | NAT (pod IPs not routable) | Low | Good | Simple, small clusters |
| **Azure CNI** | Each pod gets VNet IP | Medium | Better | Enterprise, integration |
| **Azure CNI Overlay** | Overlay network, conserves IPs | Medium | Better | IP conservation |
| **Azure CNI Cilium** | eBPF-based, best performance | Medium | Best | Production (recommended) |

### Azure CNI vs Azure CNI Overlay vs Cilium

**Azure CNI (Traditional):**
```
Node: Standard_D4s_v5 (max 8 NICs, 110 pods)
└── Requires: 110 VNet IPs per node
    10 nodes = 1,100 IPs needed
    
Subnet sizing: /24 (256 IPs) = 2 nodes only!
Recommended: /20 (4096 IPs) = ~37 nodes
```

**Azure CNI Overlay (Recommended for new clusters):**
```
Node: Gets VNet IP
Pods: Get IPs from overlay network (192.168.0.0/16)
└── Requires: 1 VNet IP per node only
    10 nodes = 10 IPs (+ overhead)
    
Subnet sizing: /24 (256 IPs) = ~250 nodes
```

**Azure CNI Powered by Cilium (Best performance):**
```
Same as CNI Overlay, but with:
├── eBPF for networking (faster than iptables)
├── Network policies (Cilium instead of Calico)
├── Service mesh capabilities
└── Enhanced observability (Hubble)
```

### Network Policies

**Install Calico (if not using Cilium):**
```bash
# Install Calico
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
```

**Example Network Policy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-from-frontend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: production
      podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: production
      podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to:  # Allow DNS
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
```

### Ingress Controllers

**NGINX Ingress Controller:**
```bash
# Add Helm repo
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install NGINX ingress
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=3 \
  --set controller.nodeSelector."kubernetes\.io/os"=linux \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz \
  --set controller.service.externalTrafficPolicy=Local

# Get external IP
kubectl get svc -n ingress-nginx
```

**Example Ingress:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - www.contoso.com
    secretName: contoso-tls
  rules:
  - host: www.contoso.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp-service
            port:
              number: 80
```

**Application Gateway Ingress Controller (AGIC):**
```bash
# Enable AGIC addon
az aks enable-addons \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --addons ingress-appgw \
  --appgw-name "appgw-aks-prod-001" \
  --appgw-subnet-id $APPGW_SUBNET_ID
```

---

## Identity and Security

### Azure AD Integration

**Enable Azure AD RBAC:**
```bash
# Already enabled with --enable-azure-rbac during creation

# Grant Kubernetes RBAC roles
az role assignment create \
  --assignee "jane.doe@contoso.com" \
  --role "Azure Kubernetes Service RBAC Cluster Admin" \
  --scope $(az aks show -g $RESOURCE_GROUP -n $CLUSTER_NAME --query id -o tsv)

# More granular roles:
# - Azure Kubernetes Service RBAC Admin
# - Azure Kubernetes Service RBAC Writer
# - Azure Kubernetes Service RBAC Reader
```

**Kubernetes RBAC (traditional):**
```yaml
# ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]

---
# ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-pods-global
subjects:
- kind: User
  name: "jane.doe@contoso.com"
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Workload Identity (Recommended)

Replaces legacy pod identity (aad-pod-identity).

**Enable Workload Identity:**
```bash
# Already enabled with --enable-workload-identity during creation

# Create managed identity
az identity create \
  --resource-group $RESOURCE_GROUP \
  --name "id-aks-workload-prod"

IDENTITY_CLIENT_ID=$(az identity show \
  --resource-group $RESOURCE_GROUP \
  --name "id-aks-workload-prod" \
  --query clientId -o tsv)

# Get OIDC issuer URL
OIDC_ISSUER=$(az aks show \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --query oidcIssuerProfile.issuerUrl -o tsv)

# Create federated credential
az identity federated-credential create \
  --resource-group $RESOURCE_GROUP \
  --identity-name "id-aks-workload-prod" \
  --name "aks-federated-credential" \
  --issuer $OIDC_ISSUER \
  --subject "system:serviceaccount:production:webapp-sa"

# Grant permissions (e.g., Key Vault)
az role assignment create \
  --assignee $IDENTITY_CLIENT_ID \
  --role "Key Vault Secrets User" \
  --scope $(az keyvault show --name "kv-webapp-prod" --query id -o tsv)
```

**Use in Kubernetes:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: webapp-sa
  namespace: production
  annotations:
    azure.workload.identity/client-id: "<IDENTITY_CLIENT_ID>"
    azure.workload.identity/tenant-id: "<TENANT_ID>"

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: webapp-sa
      containers:
      - name: webapp
        image: acrwebappprodus2001.azurecr.io/webapp:v1.0
        env:
        - name: AZURE_CLIENT_ID
          value: "<IDENTITY_CLIENT_ID>"
```

### Key Vault Provider for Secrets Store CSI Driver

**Install CSI Driver:**
```bash
# Enable addon
az aks enable-addons \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --addons azure-keyvault-secrets-provider

# Verify installation
kubectl get pods -n kube-system -l app=secrets-store-csi-driver
kubectl get pods -n kube-system -l app=secrets-store-provider-azure
```

**Use Key Vault Secrets:**
```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kv-secrets
  namespace: production
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "false"
    clientID: "<WORKLOAD_IDENTITY_CLIENT_ID>"
    keyvaultName: "kv-webapp-prod"
    cloudName: ""
    objects: |
      array:
        - |
          objectName: DatabasePassword
          objectType: secret
          objectVersion: ""
        - |
          objectName: ApiKey
          objectType: secret
    tenantId: "<TENANT_ID>"
  secretObjects:  # Sync to Kubernetes secrets
  - secretName: app-secrets
    type: Opaque
    data:
    - objectName: DatabasePassword
      key: db-password
    - objectName: ApiKey
      key: api-key

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: webapp-sa
      containers:
      - name: webapp
        image: acrwebappprodus2001.azurecr.io/webapp:v1.0
        volumeMounts:
        - name: secrets-store
          mountPath: "/mnt/secrets-store"
          readOnly: true
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: db-password
      volumes:
      - name: secrets-store
        csi:
          driver: secrets-store.csi.k8s.io
          readOnly: true
          volumeAttributes:
            secretProviderClass: azure-kv-secrets
```

### Azure Policy for AKS

```bash
# Enable Azure Policy addon
az aks enable-addons \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --addons azure-policy

# Assign built-in initiative (pod security)
az policy assignment create \
  --name "aks-pod-security" \
  --display-name "AKS Pod Security Standards" \
  --policy-set-definition "a8640138-9b0a-4a28-b8cb-1666c838647d" \
  --scope $(az aks show -g $RESOURCE_GROUP -n $CLUSTER_NAME --query id -o tsv)
```

---

## Storage in AKS

### Storage Classes

**Default Storage Classes:**
```bash
# List storage classes
kubectl get storageclass

# NAME                    PROVISIONER
# azurefile               file.csi.azure.com
# azurefile-csi           file.csi.azure.com
# azurefile-csi-premium   file.csi.azure.com
# default (Standard)      disk.csi.azure.com
# managed                 disk.csi.azure.com
# managed-csi             disk.csi.azure.com
# managed-csi-premium     disk.csi.azure.com
```

**Custom Storage Class (Premium SSD):**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: managed-premium-retain
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_LRS
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### Persistent Volume Claims

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: webapp-data
  namespace: production
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: managed-csi-premium
  resources:
    requests:
      storage: 100Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: acrwebappprodus2001.azurecr.io/webapp:v1.0
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: webapp-data
```

### Azure Files (ReadWriteMany)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-files
  namespace: production
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: azurefile-csi-premium
  resources:
    requests:
      storage: 100Gi
```

---

## Monitoring and Observability

### Container Insights

**Query Logs (KQL):**
```kql
// Pod CPU usage
Perf
| where ObjectName == "K8SContainer"
| where CounterName == "cpuUsageNanoCores"
| summarize AvgCPU = avg(CounterValue) by bin(TimeGenerated, 5m), Computer, ContainerName
| render timechart

// Pod memory usage
Perf
| where ObjectName == "K8SContainer"
| where CounterName == "memoryRssBytes"
| summarize AvgMemory = avg(CounterValue) / 1024 / 1024 by bin(TimeGenerated, 5m), Computer, ContainerName
| render timechart

// Pod restarts
KubePodInventory
| where ClusterName == "aks-webapp-prod-eus2-001"
| where PodStatus == "Running"
| extend Restarts = toint(PodRestartCount)
| where Restarts > 5
| project TimeGenerated, Namespace, Name, Restarts, PodStatus
| order by Restarts desc

// Failed pods
KubePodInventory
| where PodStatus in ("Failed", "Pending", "Unknown")
| summarize Count = count() by Namespace, Name, PodStatus
| order by Count desc

// Node conditions
KubeNodeInventory
| where Status contains "True"
| where Condition in ("MemoryPressure", "DiskPressure", "PIDPressure")
| project TimeGenerated, Computer, Condition, Status
```

### Prometheus and Grafana

**Install Prometheus Stack:**
```bash
# Add Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set grafana.adminPassword="SecurePassword123!"

# Access Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
# Open http://localhost:3000 (admin/SecurePassword123!)
```

### Azure Monitor Alerts

```bash
# Create alert rule (high CPU)
az monitor metrics alert create \
  --resource-group $RESOURCE_GROUP \
  --name "aks-high-cpu" \
  --scopes $(az aks show -g $RESOURCE_GROUP -n $CLUSTER_NAME --query id -o tsv) \
  --condition "avg node_cpu_usage_percentage > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action $(az monitor action-group show -g $RESOURCE_GROUP -n "ag-aks-alerts" --query id -o tsv)
```

---

## Upgrades and Maintenance

### Cluster Upgrades

```bash
# Check available versions
az aks get-upgrades \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --output table

# Upgrade control plane only
az aks upgrade \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --kubernetes-version 1.29.4 \
  --control-plane-only

# Upgrade node pool
az aks nodepool upgrade \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name userpool01 \
  --kubernetes-version 1.29.4

# Upgrade entire cluster
az aks upgrade \
  --resource-group $RESOURCE_GROUP \
  --name $CLUSTER_NAME \
  --kubernetes-version 1.29.4
```

### Node Image Upgrades

```bash
# Check for node image updates
az aks nodepool get-upgrades \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --nodepool-name userpool01

# Upgrade node image
az aks nodepool upgrade \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --name userpool01 \
  --node-image-only
```

### GitOps with Flux

**Install Flux:**
```bash
# Enable GitOps addon
az k8s-extension create \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --cluster-type managedClusters \
  --extension-type microsoft.flux \
  --name flux

# Create GitOps configuration
az k8s-configuration flux create \
  --resource-group $RESOURCE_GROUP \
  --cluster-name $CLUSTER_NAME \
  --cluster-type managedClusters \
  --name cluster-config \
  --namespace flux-system \
  --scope cluster \
  --url https://github.com/contoso/k8s-manifests \
  --branch main \
  --kustomization name=infrastructure path=./infrastructure prune=true \
  --kustomization name=apps path=./apps prune=true depends_on=["infrastructure"]
```

---

## Production Best Practices

### Resource Requests and Limits

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: acrwebappprodus2001.azurecr.io/webapp:v1.0
        resources:
          requests:
            cpu: "500m"      # 0.5 CPU
            memory: "512Mi"
          limits:
            cpu: "2000m"     # 2 CPUs
            memory: "2Gi"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
```

### Pod Disruption Budgets

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: webapp
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 3
  maxReplicas: 50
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
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
```

### Anti-Affinity for High Availability

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - webapp
            topologyKey: "kubernetes.io/hostname"
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - webapp
              topologyKey: "topology.kubernetes.io/zone"
      containers:
      - name: webapp
        image: acrwebappprodus2001.azurecr.io/webapp:v1.0
```

---

## AKS Best Practices Checklist

| Category | Best Practice |
|----------|---------------|
| **Networking** | Use Azure CNI Overlay with Cilium |
| **Identity** | Use Workload Identity, not service principal |
| **Secrets** | Use Key Vault CSI driver, never hardcode |
| **Security** | Enable Azure Policy, network policies |
| **Scaling** | Use cluster autoscaler + HPA |
| **Availability** | 3 nodes minimum, spread across AZs |
| **Monitoring** | Enable Container Insights, use Prometheus |
| **Upgrades** | Auto-upgrade enabled, test in non-prod first |
| **Cost** | Use spot node pools for non-critical workloads |
| **GitOps** | Use Flux for declarative deployments |

---

**Next:** [Part 6 - Monitoring and Operations](06-monitoring-and-operations.md)
