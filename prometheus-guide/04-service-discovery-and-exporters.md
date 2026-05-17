# Part 4: Service Discovery and Exporters

## Table of Contents
1. [Service Discovery Mechanisms](#service-discovery-mechanisms)
2. [Relabeling Deep Dive](#relabeling-deep-dive)
3. [Essential Exporters](#essential-exporters)
4. [Writing Custom Exporters](#writing-custom-exporters)
5. [Push Gateway](#push-gateway)
6. [Best Practices](#best-practices)

---

## Service Discovery Mechanisms

Service discovery eliminates manual target configuration by automatically discovering targets from various sources.

### Static Configuration

Simplest form - manually specify targets.

```yaml
scrape_configs:
  - job_name: 'static-nodes'
    static_configs:
      - targets:
          - 'node1.example.com:9100'
          - 'node2.example.com:9100'
          - 'node3.example.com:9100'
        labels:
          datacenter: 'dc1'
          environment: 'production'
      
      - targets:
          - 'node4.example.com:9100'
          - 'node5.example.com:9100'
        labels:
          datacenter: 'dc2'
          environment: 'production'
```

**Use Cases:**
- Small static infrastructure
- Development environments
- Long-lived stable services

**Limitations:**
- Manual updates required
- Doesn't scale
- No automatic discovery

### File-Based Service Discovery

Read targets from JSON or YAML files. Prometheus watches for file changes.

```yaml
scrape_configs:
  - job_name: 'file-sd'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/*.json'
          - '/etc/prometheus/targets/*.yml'
        refresh_interval: 5m  # How often to check for changes
```

**Target File Format (JSON):**
```json
[
  {
    "targets": ["host1:9100", "host2:9100"],
    "labels": {
      "job": "node",
      "environment": "production",
      "datacenter": "us-east-1"
    }
  },
  {
    "targets": ["db1:9187", "db2:9187"],
    "labels": {
      "job": "postgres",
      "environment": "production"
    }
  }
]
```

**Target File Format (YAML):**
```yaml
- targets:
    - host1:9100
    - host2:9100
  labels:
    job: node
    environment: production
    datacenter: us-east-1

- targets:
    - db1:9187
    - db2:9187
  labels:
    job: postgres
    environment: production
```

**Use Cases:**
- Custom integration with CMDB
- Generated from automation scripts
- Bridge to unsupported service discovery

**Example: Generate from Ansible:**
```python
#!/usr/bin/env python3
import json
import yaml

# Read Ansible inventory
with open('/etc/ansible/inventory.yml') as f:
    inventory = yaml.safe_load(f)

targets = []
for host in inventory['all']['hosts']:
    targets.append({
        'targets': [f"{host}:9100"],
        'labels': {
            'environment': inventory['all']['hosts'][host].get('env', 'unknown'),
            'datacenter': inventory['all']['hosts'][host].get('dc', 'unknown')
        }
    })

# Write Prometheus targets
with open('/etc/prometheus/targets/ansible.json', 'w') as f:
    json.dump(targets, f, indent=2)
```

### DNS Service Discovery

Discover targets via DNS A, AAAA, or SRV records.

**A/AAAA Records:**
```yaml
scrape_configs:
  - job_name: 'dns-a-record'
    dns_sd_configs:
      - names:
          - 'node.example.com'
        type: A
        port: 9100
        refresh_interval: 30s
```

**SRV Records:**
```yaml
scrape_configs:
  - job_name: 'dns-srv-record'
    dns_sd_configs:
      - names:
          - '_prometheus._tcp.example.com'
        type: SRV
        refresh_interval: 30s
```

**DNS SRV Record Example:**
```
# Zone file
_prometheus._tcp.example.com. 3600 IN SRV 0 0 9100 node1.example.com.
_prometheus._tcp.example.com. 3600 IN SRV 0 0 9100 node2.example.com.
_prometheus._tcp.example.com. 3600 IN SRV 0 0 9100 node3.example.com.
```

**Use Cases:**
- Service mesh environments
- Consul DNS interface
- Kubernetes DNS (headless services)

### Kubernetes Service Discovery

Most comprehensive SD for Kubernetes environments.

**Discovery Types:**
- `kubernetes_sd_configs` with `role: node` - Kubernetes nodes
- `kubernetes_sd_configs` with `role: pod` - Pods
- `kubernetes_sd_configs` with `role: service` - Services
- `kubernetes_sd_configs` with `role: endpoints` - Service endpoints
- `kubernetes_sd_configs` with `role: endpointslice` - EndpointSlices (K8s 1.21+)
- `kubernetes_sd_configs` with `role: ingress` - Ingresses

**Node Discovery:**
```yaml
scrape_configs:
  - job_name: 'kubernetes-nodes'
    kubernetes_sd_configs:
      - role: node
        api_server: https://kubernetes.default.svc
        tls_config:
          ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    
    # Scrape kubelet metrics
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    
    relabel_configs:
      # Use internal IP
      - source_labels: [__meta_kubernetes_node_address_InternalIP]
        target_label: __address__
        replacement: ${1}:10250
      
      # Add node name
      - source_labels: [__meta_kubernetes_node_name]
        target_label: node
      
      # Add node labels as metrics labels
      - source_labels: [__meta_kubernetes_node_label_kubernetes_io_hostname]
        target_label: hostname
```

**Pod Discovery:**
```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    
    relabel_configs:
      # Only scrape pods with prometheus.io/scrape annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      
      # Use custom port if specified
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: ${1}
      
      # Use custom path if specified
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      
      # Add namespace
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      
      # Add pod name
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      
      # Add container name
      - source_labels: [__meta_kubernetes_pod_container_name]
        target_label: container
      
      # Add pod labels
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
```

**Service Discovery:**
```yaml
scrape_configs:
  - job_name: 'kubernetes-services'
    kubernetes_sd_configs:
      - role: service
    
    relabel_configs:
      # Only scrape services with prometheus.io/scrape annotation
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      
      # Use annotated port
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: ${1}
      
      # Add service metadata
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      
      - source_labels: [__meta_kubernetes_service_name]
        target_label: service
```

**Available Kubernetes Meta Labels:**

Node role:
- `__meta_kubernetes_node_name`
- `__meta_kubernetes_node_label_<labelname>`
- `__meta_kubernetes_node_annotation_<annotationname>`
- `__meta_kubernetes_node_address_<addresstype>`

Pod role:
- `__meta_kubernetes_namespace`
- `__meta_kubernetes_pod_name`
- `__meta_kubernetes_pod_ip`
- `__meta_kubernetes_pod_label_<labelname>`
- `__meta_kubernetes_pod_annotation_<annotationname>`
- `__meta_kubernetes_pod_container_name`
- `__meta_kubernetes_pod_container_port_name`
- `__meta_kubernetes_pod_container_port_number`
- `__meta_kubernetes_pod_ready` (true/false/unknown)
- `__meta_kubernetes_pod_phase` (Pending/Running/Succeeded/Failed/Unknown)
- `__meta_kubernetes_pod_node_name`
- `__meta_kubernetes_pod_host_ip`
- `__meta_kubernetes_pod_uid`

### EC2 Service Discovery

Discover targets from AWS EC2 instances.

```yaml
scrape_configs:
  - job_name: 'ec2-nodes'
    ec2_sd_configs:
      - region: us-east-1
        access_key: AWS_ACCESS_KEY
        secret_key: AWS_SECRET_KEY
        # Or use IAM role (preferred)
        # role_arn: arn:aws:iam::123456789012:role/prometheus
        
        port: 9100
        refresh_interval: 60s
        
        # Filter instances
        filters:
          - name: tag:Monitoring
            values: ['enabled']
          - name: instance-state-name
            values: ['running']
    
    relabel_configs:
      # Use private IP
      - source_labels: [__meta_ec2_private_ip]
        target_label: __address__
        replacement: ${1}:9100
      
      # Add instance ID
      - source_labels: [__meta_ec2_instance_id]
        target_label: instance_id
      
      # Add availability zone
      - source_labels: [__meta_ec2_availability_zone]
        target_label: availability_zone
      
      # Add instance type
      - source_labels: [__meta_ec2_instance_type]
        target_label: instance_type
      
      # Map EC2 tags to labels
      - source_labels: [__meta_ec2_tag_Name]
        target_label: name
      
      - source_labels: [__meta_ec2_tag_Environment]
        target_label: environment
      
      - source_labels: [__meta_ec2_tag_Team]
        target_label: team
```

**Available EC2 Meta Labels:**
- `__meta_ec2_instance_id`
- `__meta_ec2_instance_state`
- `__meta_ec2_instance_type`
- `__meta_ec2_availability_zone`
- `__meta_ec2_private_ip`
- `__meta_ec2_public_ip`
- `__meta_ec2_tag_<tagkey>`
- `__meta_ec2_vpc_id`
- `__meta_ec2_subnet_id`

### Consul Service Discovery

Discover targets from HashiCorp Consul.

```yaml
scrape_configs:
  - job_name: 'consul-services'
    consul_sd_configs:
      - server: 'consul.example.com:8500'
        datacenter: 'dc1'
        services: []  # Empty = all services
        tags:
          - prometheus  # Only services with 'prometheus' tag
        refresh_interval: 30s
        
        # Authentication
        token: 'consul-token'
    
    relabel_configs:
      # Use service address and port
      - source_labels: [__meta_consul_address, __meta_consul_service_port]
        target_label: __address__
        replacement: ${1}:${2}
      
      # Add service name
      - source_labels: [__meta_consul_service]
        target_label: service
      
      # Add node name
      - source_labels: [__meta_consul_node]
        target_label: node
      
      # Add datacenter
      - source_labels: [__meta_consul_dc]
        target_label: datacenter
      
      # Add service tags
      - source_labels: [__meta_consul_tags]
        target_label: tags
```

**Available Consul Meta Labels:**
- `__meta_consul_address`
- `__meta_consul_node`
- `__meta_consul_datacenter`
- `__meta_consul_service`
- `__meta_consul_service_address`
- `__meta_consul_service_port`
- `__meta_consul_service_id`
- `__meta_consul_tags`
- `__meta_consul_tag_<tagname>`
- `__meta_consul_service_metadata_<key>`

### Azure Service Discovery

```yaml
scrape_configs:
  - job_name: 'azure-vms'
    azure_sd_configs:
      - subscription_id: 'your-subscription-id'
        tenant_id: 'your-tenant-id'
        client_id: 'your-client-id'
        client_secret: 'your-client-secret'
        
        port: 9100
        refresh_interval: 5m
        
        # Filter by resource group
        resource_group: 'production-rg'
    
    relabel_configs:
      - source_labels: [__meta_azure_machine_private_ip]
        target_label: __address__
        replacement: ${1}:9100
      
      - source_labels: [__meta_azure_machine_name]
        target_label: instance
      
      - source_labels: [__meta_azure_machine_location]
        target_label: region
      
      - source_labels: [__meta_azure_machine_tag_environment]
        target_label: environment
```

### GCE Service Discovery

```yaml
scrape_configs:
  - job_name: 'gce-instances'
    gce_sd_configs:
      - project: 'my-project'
        zone: 'us-central1-a'
        port: 9100
        refresh_interval: 60s
        
        # Filter by labels
        filter: '(labels.monitoring = "enabled")'
    
    relabel_configs:
      - source_labels: [__meta_gce_private_ip]
        target_label: __address__
        replacement: ${1}:9100
      
      - source_labels: [__meta_gce_instance_name]
        target_label: instance
      
      - source_labels: [__meta_gce_zone]
        target_label: zone
      
      - source_labels: [__meta_gce_project]
        target_label: project
      
      - source_labels: [__meta_gce_label_environment]
        target_label: environment
```

---

## Relabeling Deep Dive

Relabeling is Prometheus's Swiss Army knife for manipulating labels.

### Relabeling Stages

**1. Target Relabeling (`relabel_configs`):**
- Applied during service discovery
- Before scrape happens
- Modifies `__address__`, `__metrics_path__`, etc.
- Can drop targets

**2. Metric Relabeling (`metric_relabel_configs`):**
- Applied after scrape
- After metrics are collected
- Modifies metric labels
- Can drop metrics or time series

### Relabeling Actions

#### 1. replace (default)

Replace target label value with source label value(s).

```yaml
relabel_configs:
  # Copy source label to target label
  - source_labels: [__meta_kubernetes_pod_name]
    target_label: pod
  
  # Concatenate multiple labels
  - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_pod_name]
    separator: '/'
    target_label: pod_full_name
  
  # Extract with regex
  - source_labels: [__meta_ec2_tag_Name]
    regex: '([^-]+)-.*'
    target_label: environment
    replacement: ${1}
  
  # Static value
  - target_label: cluster
    replacement: 'production'
```

**Parameters:**
- `source_labels` - Input labels
- `separator` - Join source labels (default: `;`)
- `regex` - Match pattern (default: `(.*)`)
- `target_label` - Output label
- `replacement` - Output value (default: `$1`)

#### 2. keep

Keep only targets matching regex.

```yaml
relabel_configs:
  # Only scrape pods with annotation
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: 'true'
  
  # Only scrape production environment
  - source_labels: [__meta_ec2_tag_Environment]
    action: keep
    regex: 'production'
  
  # Only scrape specific instance types
  - source_labels: [__meta_ec2_instance_type]
    action: keep
    regex: '(t3\.large|t3\.xlarge|m5\..*)'
```

**Effect:** If regex doesn't match, target is dropped.

#### 3. drop

Drop targets matching regex (opposite of keep).

```yaml
relabel_configs:
  # Don't scrape test pods
  - source_labels: [__meta_kubernetes_namespace]
    action: drop
    regex: '.*-test'
  
  # Skip terminated instances
  - source_labels: [__meta_ec2_instance_state]
    action: drop
    regex: '(terminated|stopped)'
  
  # Exclude specific services
  - source_labels: [__meta_kubernetes_service_name]
    action: drop
    regex: '(kube-dns|kubernetes-dashboard)'
```

#### 4. labelmap

Map label names using regex.

```yaml
relabel_configs:
  # Map Kubernetes pod labels to metric labels
  - action: labelmap
    regex: __meta_kubernetes_pod_label_(.+)
  
  # Map EC2 tags to labels with prefix
  - action: labelmap
    regex: __meta_ec2_tag_(.+)
    replacement: ec2_${1}
  
  # Map Consul tags
  - action: labelmap
    regex: __meta_consul_tag_(.+)
```

**Example:**
```
Before:
  __meta_kubernetes_pod_label_app = "frontend"
  __meta_kubernetes_pod_label_version = "v1.2.3"

After:
  app = "frontend"
  version = "v1.2.3"
```

#### 5. labeldrop

Remove labels matching regex.

```yaml
metric_relabel_configs:
  # Drop high-cardinality labels
  - action: labeldrop
    regex: 'user_id'
  
  # Drop temporary labels
  - action: labeldrop
    regex: '__tmp_.*'
  
  # Drop all EC2 metadata labels
  - action: labeldrop
    regex: '__meta_ec2_.*'
```

#### 6. labelkeep

Keep only labels matching regex (drop all others).

```yaml
metric_relabel_configs:
  # Keep only specific labels
  - action: labelkeep
    regex: '(job|instance|__name__|status|method)'
```

**Use Case:** Reduce cardinality by removing unnecessary labels.

#### 7. hashmod

Hash source labels and store modulo result.

```yaml
relabel_configs:
  # Distribute scrapes across multiple Prometheus servers
  - source_labels: [__address__]
    modulus: 3
    target_label: __tmp_hash
    action: hashmod
  
  # This Prometheus instance scrapes hash bucket 0
  - source_labels: [__tmp_hash]
    regex: '0'
    action: keep
```

**Use Case:** Horizontal sharding of scrape targets.

### Common Relabeling Patterns

#### Pattern 1: Kubernetes Pod Scraping

```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    
    relabel_configs:
      # Only pods with prometheus.io/scrape=true annotation
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      
      # Custom scrape port
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port, __meta_kubernetes_pod_ip]
        action: replace
        regex: (\d+);(.+)
        replacement: ${2}:${1}
        target_label: __address__
      
      # Custom metrics path
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      
      # Use HTTPS if specified
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scheme]
        action: replace
        target_label: __scheme__
        regex: (https?)
      
      # Add namespace
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      
      # Add pod name
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      
      # Add pod labels as metric labels
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
      
      # Add node name
      - source_labels: [__meta_kubernetes_pod_node_name]
        target_label: node
```

**Example Pod Annotations:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    prometheus.io/path: "/metrics"
    prometheus.io/scheme: "http"
```

#### Pattern 2: Extract Environment from Instance Name

```yaml
relabel_configs:
  # Extract: prod-api-01.example.com -> environment=prod, service=api
  - source_labels: [__address__]
    regex: '([^-]+)-([^-]+)-\d+\..*:\d+'
    replacement: ${1}
    target_label: environment
  
  - source_labels: [__address__]
    regex: '([^-]+)-([^-]+)-\d+\..*:\d+'
    replacement: ${2}
    target_label: service
```

#### Pattern 3: Cloud Provider Tag Mapping

```yaml
relabel_configs:
  # Map EC2 tags to consistent labels
  - source_labels: [__meta_ec2_tag_Name]
    target_label: instance_name
  
  - source_labels: [__meta_ec2_tag_Environment]
    target_label: environment
  
  - source_labels: [__meta_ec2_tag_Team]
    target_label: team
  
  - source_labels: [__meta_ec2_availability_zone]
    target_label: availability_zone
  
  # Drop meta labels after extraction
  - action: labeldrop
    regex: '__meta_ec2_.*'
```

#### Pattern 4: Sharding Across Prometheus Instances

```yaml
# Prometheus instance 1 config
relabel_configs:
  - source_labels: [__address__]
    modulus: 3
    target_label: __tmp_hash
    action: hashmod
  
  - source_labels: [__tmp_hash]
    regex: '0'
    action: keep

# Prometheus instance 2 config
relabel_configs:
  - source_labels: [__address__]
    modulus: 3
    target_label: __tmp_hash
    action: hashmod
  
  - source_labels: [__tmp_hash]
    regex: '1'
    action: keep

# Prometheus instance 3 config
relabel_configs:
  - source_labels: [__address__]
    modulus: 3
    target_label: __tmp_hash
    action: hashmod
  
  - source_labels: [__tmp_hash]
    regex: '2'
    action: keep
```

#### Pattern 5: Metric Relabeling for Cardinality Reduction

```yaml
metric_relabel_configs:
  # Drop high-cardinality user-specific metrics
  - source_labels: [__name__]
    regex: 'user_.*'
    action: drop
  
  # Remove user_id label
  - action: labeldrop
    regex: 'user_id'
  
  # Aggregate HTTP status codes (200-299 -> 2xx)
  - source_labels: [status]
    regex: '(2|3|4|5)\d\d'
    replacement: '${1}xx'
    target_label: status_class
  
  # Drop original status, keep status_class
  - action: labeldrop
    regex: 'status'
```

---

## Essential Exporters

### node_exporter

Exposes hardware and OS metrics for Unix-like systems.

**Installation:**
```bash
# Download
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvfz node_exporter-1.7.0.linux-amd64.tar.gz
cd node_exporter-1.7.0.linux-amd64

# Run
./node_exporter
```

**Systemd Service:**
```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
Type=simple
User=prometheus
ExecStart=/usr/local/bin/node_exporter \
  --collector.filesystem.mount-points-exclude="^/(dev|proc|sys|var/lib/docker/.+)($|/)" \
  --collector.netclass.ignored-devices="^(veth.*|docker.*)$" \
  --collector.diskstats.ignored-devices="^(ram|loop|fd|(h|s|v|xv)d[a-z]|nvme\\d+n\\d+p)\\d+$"

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
```

**Key Metrics:**
```
# CPU
node_cpu_seconds_total{cpu,mode}

# Memory
node_memory_MemTotal_bytes
node_memory_MemAvailable_bytes
node_memory_Buffers_bytes
node_memory_Cached_bytes

# Disk
node_filesystem_size_bytes{device,mountpoint}
node_filesystem_avail_bytes{device,mountpoint}
node_disk_io_time_seconds_total{device}
node_disk_read_bytes_total{device}
node_disk_written_bytes_total{device}

# Network
node_network_receive_bytes_total{device}
node_network_transmit_bytes_total{device}
node_network_receive_errs_total{device}
node_network_transmit_errs_total{device}

# Load average
node_load1
node_load5
node_load15
```

**Prometheus Configuration:**
```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

### blackbox_exporter

Probes endpoints over HTTP, HTTPS, DNS, TCP, ICMP.

**Configuration:**
```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: []  # Defaults to 2xx
      method: GET
      headers:
        Accept: "text/html"
      follow_redirects: true
      preferred_ip_protocol: "ip4"
  
  http_post_2xx:
    prober: http
    http:
      method: POST
      headers:
        Content-Type: "application/json"
      body: '{"test": "data"}'
  
  tcp_connect:
    prober: tcp
    timeout: 5s
  
  dns_example:
    prober: dns
    dns:
      query_name: "example.com"
      query_type: "A"
  
  icmp:
    prober: icmp
    timeout: 5s
    icmp:
      preferred_ip_protocol: "ip4"
```

**Prometheus Configuration:**
```yaml
scrape_configs:
  - job_name: 'blackbox-http'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://example.com
          - https://api.example.com/health
    relabel_configs:
      # Use target as URL parameter
      - source_labels: [__address__]
        target_label: __param_target
      
      # Set blackbox exporter address
      - target_label: __address__
        replacement: blackbox-exporter:9115
      
      # Save original target as label
      - source_labels: [__param_target]
        target_label: instance
  
  - job_name: 'blackbox-tcp'
    metrics_path: /probe
    params:
      module: [tcp_connect]
    static_configs:
      - targets:
          - database:5432
          - redis:6379
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - target_label: __address__
        replacement: blackbox-exporter:9115
      - source_labels: [__param_target]
        target_label: instance
```

**Key Metrics:**
```
probe_success{instance,job}  # 1 if probe succeeded
probe_duration_seconds       # Probe duration
probe_http_status_code       # HTTP status code
probe_http_ssl_earliest_cert_expiry  # Certificate expiration (unix timestamp)
probe_dns_lookup_time_seconds
probe_http_duration_seconds{phase}  # Duration by phase (resolve, connect, tls, processing, transfer)
```

**Example Alerts:**
```yaml
- alert: EndpointDown
  expr: probe_success == 0
  for: 5m
  annotations:
    summary: "Endpoint {{ $labels.instance }} is down"

- alert: SSLCertExpiringSoon
  expr: probe_http_ssl_earliest_cert_expiry - time() < 86400 * 30
  annotations:
    summary: "SSL certificate for {{ $labels.instance }} expires in {{ $value | humanizeDuration }}"
```

### mysqld_exporter

Collects MySQL/MariaDB metrics.

**Setup:**
```sql
-- Create exporter user
CREATE USER 'exporter'@'localhost' IDENTIFIED BY 'password' WITH MAX_USER_CONNECTIONS 3;
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'localhost';
FLUSH PRIVILEGES;
```

**Configuration:**
```ini
# ~/.my.cnf
[client]
user=exporter
password=password
host=localhost
port=3306
```

**Run:**
```bash
export DATA_SOURCE_NAME='exporter:password@(localhost:3306)/'
./mysqld_exporter
```

**Key Metrics:**
```
mysql_up  # 1 if MySQL is up
mysql_global_status_queries
mysql_global_status_slow_queries
mysql_global_status_connections
mysql_global_status_threads_connected
mysql_global_status_threads_running
mysql_global_status_innodb_buffer_pool_pages_total
mysql_global_status_innodb_buffer_pool_pages_free
mysql_global_variables_innodb_buffer_pool_size
```

### postgres_exporter

Collects PostgreSQL metrics.

**Setup:**
```sql
-- Create exporter user
CREATE USER postgres_exporter WITH PASSWORD 'password';
GRANT pg_monitor TO postgres_exporter;
```

**Run:**
```bash
export DATA_SOURCE_NAME="postgresql://postgres_exporter:password@localhost:5432/postgres?sslmode=disable"
./postgres_exporter
```

**Key Metrics:**
```
pg_up  # 1 if PostgreSQL is up
pg_stat_database_numbackends
pg_stat_database_tup_fetched
pg_stat_database_tup_inserted
pg_stat_database_tup_updated
pg_stat_database_tup_deleted
pg_stat_database_conflicts
pg_stat_replication_lag
pg_settings_max_connections
```

### redis_exporter

Collects Redis metrics.

**Run:**
```bash
./redis_exporter redis://redis-host:6379
# Or with password
./redis_exporter redis://:password@redis-host:6379
```

**Key Metrics:**
```
redis_up
redis_connected_clients
redis_blocked_clients
redis_used_memory_bytes
redis_mem_fragmentation_ratio
redis_commands_processed_total
redis_keyspace_hits_total
redis_keyspace_misses_total
redis_evicted_keys_total
redis_expired_keys_total
```

### kube-state-metrics

Exposes Kubernetes object state (not resource metrics).

**Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kube-state-metrics
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kube-state-metrics
  template:
    metadata:
      labels:
        app: kube-state-metrics
    spec:
      serviceAccountName: kube-state-metrics
      containers:
        - name: kube-state-metrics
          image: registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.10.0
          ports:
            - containerPort: 8080
              name: http-metrics
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 256Mi
```

**Key Metrics:**
```
kube_deployment_status_replicas
kube_deployment_status_replicas_available
kube_pod_status_phase{phase}
kube_pod_container_status_restarts_total
kube_pod_container_resource_requests
kube_pod_container_resource_limits
kube_node_status_condition{condition}
kube_service_info
```

### cAdvisor

Container resource metrics (CPU, memory, network, disk).

**Run (standalone):**
```bash
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  gcr.io/cadvisor/cadvisor:latest
```

**Key Metrics:**
```
container_cpu_usage_seconds_total
container_memory_working_set_bytes
container_network_receive_bytes_total
container_network_transmit_bytes_total
container_fs_usage_bytes
container_fs_limit_bytes
```

**Note:** In Kubernetes, cAdvisor is built into kubelet (no separate deployment needed).

---

## Writing Custom Exporters

### Exporter Design Principles

1. **One exporter per application** - Don't create mega-exporters
2. **Expose on /metrics endpoint** - Standard convention
3. **Use official client libraries** - Consistent format
4. **Make it stateless** - Calculate metrics on-demand
5. **Keep scrape fast** - <1 second ideal, <10 seconds maximum
6. **Handle errors gracefully** - Partial metrics better than none

### Python Exporter Example

```python
#!/usr/bin/env python3
from prometheus_client import start_http_server, Gauge, Counter, Histogram
import time
import random
import requests

# Define metrics
REQUEST_COUNT = Counter(
    'myapp_requests_total',
    'Total requests processed',
    ['method', 'endpoint']
)

REQUEST_DURATION = Histogram(
    'myapp_request_duration_seconds',
    'Request duration',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

ACTIVE_USERS = Gauge(
    'myapp_active_users',
    'Number of active users'
)

QUEUE_DEPTH = Gauge(
    'myapp_queue_depth',
    'Current queue depth',
    ['queue_name']
)

def collect_metrics():
    """Collect metrics from application API"""
    try:
        response = requests.get('http://localhost:8080/api/stats', timeout=5)
        data = response.json()
        
        # Update gauges
        ACTIVE_USERS.set(data['active_users'])
        QUEUE_DEPTH.labels(queue_name='default').set(data['queue_depth'])
        
        # Counters and histograms updated by application code
        
    except Exception as e:
        print(f"Error collecting metrics: {e}")

if __name__ == '__main__':
    # Start HTTP server for /metrics endpoint
    start_http_server(9090)
    print("Exporter started on :9090")
    
    # Collect metrics every 15 seconds
    while True:
        collect_metrics()
        time.sleep(15)
```

### Go Exporter Example

```go
package main

import (
    "net/http"
    "time"
    
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    requestsTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "myapp_requests_total",
            Help: "Total requests processed",
        },
        []string{"method", "endpoint", "status"},
    )
    
    requestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "myapp_request_duration_seconds",
            Help:    "Request duration",
            Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1.0, 5.0},
        },
        []string{"method", "endpoint"},
    )
    
    activeUsers = promauto.NewGauge(
        prometheus.GaugeOpts{
            Name: "myapp_active_users",
            Help: "Number of active users",
        },
    )
)

// Custom collector for complex metrics
type AppCollector struct{}

func (c *AppCollector) Describe(ch chan<- *prometheus.Desc) {
    // Describe metrics
}

func (c *AppCollector) Collect(ch chan<- prometheus.Metric) {
    // Collect metrics from application
    // This is called on every scrape
    
    // Example: Query database for stats
    stats := getApplicationStats()
    
    ch <- prometheus.MustNewConstMetric(
        prometheus.NewDesc(
            "myapp_database_connections",
            "Number of database connections",
            []string{"state"}, nil,
        ),
        prometheus.GaugeValue,
        float64(stats.DBConnections),
        "active",
    )
}

func getApplicationStats() ApplicationStats {
    // Query application for metrics
    return ApplicationStats{DBConnections: 10}
}

type ApplicationStats struct {
    DBConnections int
}

func main() {
    // Register custom collector
    prometheus.MustRegister(&AppCollector{})
    
    // Expose /metrics endpoint
    http.Handle("/metrics", promhttp.Handler())
    
    // Start HTTP server
    http.ListenAndServe(":9090", nil)
}
```

### Exporter Best Practices

**1. Use Appropriate Metric Types:**
```python
# GOOD
requests_total = Counter('requests_total', 'Total requests')  # Counter for counts
active_connections = Gauge('active_connections', 'Active connections')  # Gauge for current state

# BAD
requests = Gauge('requests', 'Requests')  # Should be counter
```

**2. Include Help Text:**
```python
# GOOD
metric = Counter('http_requests_total', 'Total HTTP requests processed by status code')

# BAD
metric = Counter('requests', '')  # No description
```

**3. Use Meaningful Label Names:**
```python
# GOOD
requests_total = Counter('requests_total', 'Requests', ['method', 'endpoint', 'status'])

# BAD
requests_total = Counter('requests_total', 'Requests', ['m', 'e', 's'])  # Cryptic labels
```

**4. Limit Cardinality:**
```python
# GOOD - Bounded label values
status_codes = ['200', '400', '404', '500', '503']

# BAD - Unbounded label values
user_requests = Counter('requests', 'Requests', ['user_id'])  # Millions of users!
```

**5. Handle Scrape Timeout:**
```python
import signal
import sys

def timeout_handler(signum, frame):
    print("Scrape timeout!")
    sys.exit(1)

# Set 10-second timeout
signal.signal(signal.SIGALRM, timeout_handler)
signal.alarm(10)
```

---

## Push Gateway

Push Gateway allows ephemeral jobs to push metrics to Prometheus.

### When to Use Push Gateway

**Appropriate Use Cases:**
- Batch jobs / cron jobs
- Short-lived processes
- Serverless functions (with caveats)
- CI/CD pipeline metrics

**Avoid Using Push Gateway For:**
- Long-running services (use pull model)
- High-frequency updates (use pull model)
- Real-time metrics (use pull model)

### Running Push Gateway

```bash
# Docker
docker run -d -p 9091:9091 prom/pushgateway

# Binary
./pushgateway
```

### Pushing Metrics

**Shell Script:**
```bash
#!/bin/bash
# Backup script that pushes metrics

echo "Starting backup..."
start_time=$(date +%s)

# Run backup
if backup_command; then
    status="success"
else
    status="failure"
fi

end_time=$(date +%s)
duration=$((end_time - start_time))

# Push metrics to Push Gateway
cat <<EOF | curl --data-binary @- http://pushgateway:9091/metrics/job/backup/instance/$(hostname)
# TYPE backup_duration_seconds gauge
backup_duration_seconds $duration
# TYPE backup_last_success_timestamp gauge
backup_last_success_timestamp $end_time
# TYPE backup_status gauge
backup_status{status="$status"} 1
EOF
```

**Python:**
```python
from prometheus_client import CollectorRegistry, Gauge, push_to_gateway
import time

# Create registry for this job
registry = CollectorRegistry()

# Define metrics
duration = Gauge('backup_duration_seconds', 'Backup duration', registry=registry)
last_success = Gauge('backup_last_success_timestamp', 'Last success', registry=registry)

# Run backup
start = time.time()
run_backup()
duration.set(time.time() - start)
last_success.set(time.time())

# Push to Push Gateway
push_to_gateway('pushgateway:9091', job='backup', registry=registry)
```

**Go:**
```go
package main

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/push"
    "time"
)

func main() {
    // Create metrics
    duration := prometheus.NewGauge(prometheus.GaugeOpts{
        Name: "backup_duration_seconds",
        Help: "Backup duration",
    })
    
    lastSuccess := prometheus.NewGauge(prometheus.GaugeOpts{
        Name: "backup_last_success_timestamp",
        Help: "Last successful backup",
    })
    
    // Run backup
    start := time.Now()
    runBackup()
    duration.Set(time.Since(start).Seconds())
    lastSuccess.Set(float64(time.Now().Unix()))
    
    // Push to Push Gateway
    push.New("http://pushgateway:9091", "backup").
        Collector(duration).
        Collector(lastSuccess).
        Grouping("instance", "backup-server-1").
        Push()
}

func runBackup() {
    // Backup logic
    time.Sleep(5 * time.Second)
}
```

### Prometheus Configuration for Push Gateway

```yaml
scrape_configs:
  - job_name: 'pushgateway'
    honor_labels: true  # IMPORTANT: Preserve pushed labels
    static_configs:
      - targets: ['pushgateway:9091']
```

**Why `honor_labels: true`?**
- Without it, Prometheus overwrites `job` and `instance` labels
- Pushed metrics lose their identity
- Always use `honor_labels: true` for Push Gateway

### Push Gateway Best Practices

**1. Use Unique Job Names:**
```bash
# GOOD - Specific job identifier
curl -X POST http://pushgateway:9091/metrics/job/backup-mysql/instance/db-01

# BAD - Generic name
curl -X POST http://pushgateway:9091/metrics/job/job
```

**2. Include Timestamp:**
```bash
# Include last success timestamp for staleness detection
cat <<EOF | curl --data-binary @- http://pushgateway:9091/metrics/job/backup
backup_last_success_timestamp $(date +%s)
EOF
```

**3. Delete Metrics After Job Completion:**
```bash
# Delete metrics for job
curl -X DELETE http://pushgateway:9091/metrics/job/backup/instance/db-01
```

**4. Monitor Push Gateway Itself:**
```yaml
- alert: PushGatewayDown
  expr: up{job="pushgateway"} == 0
  for: 5m

- alert: StaleMetricsInPushGateway
  expr: time() - push_time_seconds{job="backup"} > 86400
  annotations:
    summary: "Backup job hasn't pushed metrics in 24 hours"
```

---

## Best Practices

### Service Discovery Best Practices

1. **Use native SD when available** - Better than file_sd
2. **Filter early with relabeling** - Reduce scrape load
3. **Standardize labels** - Consistent naming across SD types
4. **Use `honor_labels: false`** - Except for Push Gateway
5. **Monitor SD performance** - Track target churn

### Relabeling Best Practices

1. **Comment your relabeling rules** - Complex regex is hard to read
2. **Test relabeling** - Use `/targets` UI to verify
3. **Order matters** - Rules applied sequentially
4. **Use `__tmp_` prefix** - For temporary labels
5. **Drop meta labels** - After extraction to reduce storage

### Exporter Best Practices

1. **One exporter per service type** - Don't create monoliths
2. **Fast scrapes** - <1 second ideal, <10 seconds max
3. **Graceful degradation** - Partial metrics better than crash
4. **Proper error handling** - Log errors, don't fail scrape
5. **Document metrics** - Help text and labels

### General Best Practices

1. **Consistent label naming** - `environment` not `env`/`environ`
2. **Avoid high cardinality** - No user IDs, request IDs, timestamps as labels
3. **Use recording rules** - Pre-aggregate expensive queries
4. **Monitor your monitoring** - Meta-monitoring is critical
5. **Document your setup** - Service discovery, relabeling, exporters

---

**Next:** [Part 5: Operations and Scaling](05-operations-and-scaling.md)
