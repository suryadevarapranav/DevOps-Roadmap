# Part 2: Compute Services

## Table of Contents
1. [Amazon EC2 - Elastic Compute Cloud](#amazon-ec2---elastic-compute-cloud)
2. [AWS Lambda](#aws-lambda)
3. [Container Services](#container-services)
4. [Additional Compute Services](#additional-compute-services)
5. [Compute Strategy and Selection](#compute-strategy-and-selection)

---

## Amazon EC2 - Elastic Compute Cloud

### Overview

Amazon EC2, launched August 2006, revolutionized infrastructure by providing resizable compute capacity in the cloud. It remains the foundational compute service, offering unprecedented flexibility and scale.

**Key Characteristics**:
- Virtual machines (instances) with customizable configurations
- Wide variety of instance types optimized for different workloads
- Multiple pricing models (On-Demand, Reserved, Spot, Savings Plans)
- Integration with VPC for network isolation
- Persistent storage via Amazon EBS

### Instance Families

EC2 instances are organized into families based on their primary use case. Each family represents a balance of CPU, memory, storage, and networking capacity.

**Instance Naming Convention**: `{family}{generation}{capabilities}.{size}`

Example: `m5a.2xlarge`
- `m` = family (general purpose)
- `5` = generation
- `a` = AMD processor
- `2xlarge` = size

**Capability Modifiers**:
- `a` = AMD processors
- `g` = AWS Graviton (ARM) processors
- `n` = Enhanced networking
- `d` = Instance store volumes (NVMe SSD)
- `e` = Extra storage or RAM
- `z` = High frequency

### Complete Instance Family Matrix

| Family | Category | Use Case | vCPU:RAM Ratio | Network Performance | Storage |
|--------|----------|----------|----------------|---------------------|---------|
| **T3/T3a/T4g** | General Purpose | Burstable, web servers, dev/test | 1:2 (2 GB/vCPU) | Up to 5 Gbps | EBS-only |
| **M5/M5a/M6i/M6g/M7g** | General Purpose | Balanced, application servers | 1:4 (4 GB/vCPU) | Up to 100 Gbps | EBS or instance store |
| **C5/C5a/C6i/C6g/C7g** | Compute Optimized | CPU-intensive, HPC, gaming | 1:2 (2 GB/vCPU) | Up to 100 Gbps | EBS or instance store |
| **R5/R5a/R6i/R6g/R7g** | Memory Optimized | In-memory databases, caches | 1:8 (8 GB/vCPU) | Up to 100 Gbps | EBS or instance store |
| **X1/X1e/X2gd/X2idn** | Memory Optimized | Large-scale in-memory, SAP HANA | 1:16 to 1:32 | Up to 100 Gbps | EBS or instance store |
| **Z1d** | Memory Optimized | High compute frequency + memory | 1:8 (8 GB/vCPU) | Up to 25 Gbps | NVMe instance store |
| **I3/I3en/I4i** | Storage Optimized | NoSQL databases, DWH, Kafka | Varies | Up to 100 Gbps | NVMe instance store |
| **D2/D3/D3en** | Storage Optimized | MapReduce, HDFS, data warehousing | Varies | Up to 100 Gbps | HDD instance store |
| **H1** | Storage Optimized | Throughput-intensive, distributed FS | 1:4 (4 GB/vCPU) | Up to 25 Gbps | HDD instance store |
| **P3/P4/P5** | Accelerated | ML training, HPC | Varies | Up to 3200 Gbps | NVMe instance store |
| **G4/G5/G5g** | Accelerated | ML inference, graphics, streaming | Varies | Up to 100 Gbps | NVMe instance store |
| **Inf1/Inf2** | Accelerated | ML inference (AWS Inferentia chips) | 1:4 (4 GB/vCPU) | Up to 100 Gbps | EBS-only |
| **Trn1/Trn1n** | Accelerated | ML training (AWS Trainium chips) | 1:8 (8 GB/vCPU) | Up to 1600 Gbps | EBS-only |
| **VT1** | Accelerated | Video transcoding | 1:4 (4 GB/vCPU) | Up to 25 Gbps | EBS-only |
| **F1** | Accelerated | FPGAs for custom hardware acceleration | 1:8 (8 GB/vCPU) | Up to 25 Gbps | NVMe instance store |
| **Mac1/Mac2** | Special | macOS workloads, iOS development | Dedicated host | Up to 25 Gbps | EBS-only |

### Deep Dive: Instance Family Selection

#### T-Family: Burstable Performance

**Concept**: T-instances provide a baseline level of CPU performance with the ability to burst above the baseline.

**CPU Credits**:
- Accumulate when instance uses < baseline
- Consume when instance uses > baseline
- `T3 Unlimited` mode: Allow bursting indefinitely (pay for extra CPU)

**Example: t3.medium**:
- Baseline: 20% of vCPU
- Burst: Up to 100% of vCPU
- Credits earned: 24 per hour
- Credits consumed at 100%: 60 per hour

```bash
# Monitor CPU credits
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUCreditBalance \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time 2025-05-01T00:00:00Z \
  --end-time 2025-05-13T23:59:59Z \
  --period 3600 \
  --statistics Average
```

**Use Cases**:
- Development and test servers (variable load)
- Web servers with moderate traffic
- Microservices with intermittent activity
- Small databases with periodic load spikes

**GOTCHA**: If CPU credits are depleted, instance performance drops to baseline (20% for t3.medium = unusable). Monitor CPU credits or enable Unlimited mode.

**BEST PRACTICE**: Use T3/T4g for non-production, use M/C/R families for production unless you've validated CPU credit sufficiency.

#### M-Family: General Purpose

**Characteristics**:
- Balanced CPU, memory, network
- 1:4 vCPU:RAM ratio
- Suitable for most application servers

**Generations** (as of May 2025):
- **M5/M5a/M5n**: 5th gen, solid baseline
- **M6i/M6a/M6g**: 6th gen, improved network and storage
- **M7g**: 7th gen Graviton3, best price/performance

**Example Sizing**:
- m5.large: 2 vCPU, 8 GB RAM, up to 10 Gbps
- m5.xlarge: 4 vCPU, 16 GB RAM, up to 10 Gbps
- m5.2xlarge: 8 vCPU, 32 GB RAM, up to 10 Gbps
- m5.4xlarge: 16 vCPU, 64 GB RAM, up to 10 Gbps
- m5.8xlarge: 32 vCPU, 128 GB RAM, 10 Gbps
- m5.16xlarge: 64 vCPU, 256 GB RAM, 20 Gbps
- m5.24xlarge: 96 vCPU, 384 GB RAM, 25 Gbps

**Use Cases**:
- Application servers (Java, .NET, Node.js, Python)
- Enterprise applications (SAP, SharePoint)
- Web servers with moderate to high traffic
- Backend servers for mobile/web applications

#### C-Family: Compute Optimized

**Characteristics**:
- High CPU-to-memory ratio (1:2)
- Latest generation processors with highest clock speed
- Ideal for compute-bound applications

**When to Choose C over M**:
- Application is CPU-bound (not memory-bound)
- Need highest single-threaded performance
- Cost optimization: Pay for CPU, not unused RAM

**Use Cases**:
- Batch processing
- Media transcoding
- High-performance web servers
- Scientific modeling
- Dedicated gaming servers
- Ad serving engines
- CPU-intensive machine learning inference

**Example: c7g.xlarge (Graviton3)**:
- 4 vCPU, 8 GB RAM
- $0.1152/hour (vs m7g.xlarge $0.1632/hour)
- 25% lower cost for same CPU, half the RAM

#### R-Family: Memory Optimized

**Characteristics**:
- High memory-to-CPU ratio (1:8 or higher)
- Ideal for memory-intensive applications
- Support for large memory footprints (up to 24 TB with x2idn.32xlarge)

**Use Cases**:
- In-memory databases (Redis, Memcached)
- In-memory analytics (Apache Spark)
- Real-time big data analytics
- High-performance databases (PostgreSQL, MySQL with large caches)
- Distributed caches

**Example: r6g.xlarge (Graviton2)**:
- 4 vCPU, 32 GB RAM
- 1:8 ratio (vs m6g.xlarge with 1:4)
- $0.2016/hour

**X-Family: Extreme Memory**:
- x2gd.xlarge: 4 vCPU, 64 GB RAM (1:16 ratio)
- x2idn.32xlarge: 128 vCPU, 4,096 GB (4 TB) RAM
- Use case: SAP HANA, large in-memory databases

#### Storage-Optimized Families

**I-Family (NVMe SSD)**:
- i3en.xlarge: 4 vCPU, 32 GB RAM, 1 x 2.5 TB NVMe SSD
- Ultra-low latency, high IOPS (3.3 million IOPS for i4i.32xlarge)
- Use cases: NoSQL databases (Cassandra, MongoDB), real-time analytics

**D-Family (HDD)**:
- d3en.xlarge: 4 vCPU, 16 GB RAM, 2 x 14 TB HDD
- High throughput (up to 6.2 GB/s read)
- Use cases: MapReduce, Hadoop, data lakes, log processing

**COST ALERT**: Instance store is ephemeral (data lost on stop/termination). Use for temporary data only. For persistent storage, use EBS.

### AWS Graviton Processors

**History**:
- **Graviton (A1)**: First generation ARM (2018), moderate adoption
- **Graviton2 (M6g, C6g, R6g)**: 7x performance over Graviton (2020), game-changer
- **Graviton3 (M7g, C7g, R7g)**: 25% better performance than Graviton2 (2021/2022)
- **Graviton4 (2025)**: 30% better performance than Graviton3, DDR5 memory

**Price/Performance Advantage**:
- 20-40% better price/performance than comparable x86 instances
- Lower cost per vCPU and per GB RAM

**Example Comparison (us-east-1, May 2025)**:
| Instance | Architecture | vCPU | RAM | Price/hour | Price/GB RAM |
|----------|-------------|------|-----|------------|--------------|
| m5.xlarge | Intel x86 | 4 | 16 GB | $0.192 | $0.012 |
| m5a.xlarge | AMD x86 | 4 | 16 GB | $0.172 | $0.0107 |
| m6g.xlarge | Graviton2 ARM | 4 | 16 GB | $0.154 | $0.0096 |
| m7g.xlarge | Graviton3 ARM | 4 | 16 GB | $0.1632 | $0.0102 |

**Graviton Benefits**:
- Lower cost (20-40% savings)
- Better performance for many workloads (especially memory-intensive)
- Better energy efficiency (sustainability)
- First-party chip (AWS controls roadmap)

**Migration Considerations**:
- Requires ARM-compatible binaries (recompile or use multi-arch containers)
- Most major languages supported (Python, Java, Node.js, Go, .NET, Ruby, PHP)
- Docker Hub increasingly provides ARM images
- Some legacy software may not have ARM versions

**Migration Path**:
```bash
# Check if your application supports ARM
docker pull --platform linux/arm64 your-image:tag

# For compiled languages, cross-compile or build on Graviton
# Example: Go
GOOS=linux GOARCH=arm64 go build -o app-arm64 main.go

# Test on Graviton instance
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \  # Graviton-compatible AMI
  --instance-type m6g.xlarge \
  --key-name mykey
```

**BEST PRACTICE**: Start Graviton adoption with:
1. New applications (no migration required)
2. Containerized applications (multi-arch images)
3. Open-source applications (usually ARM support)
4. Non-production environments first (validate compatibility)

### AWS Nitro System

**Definition**: AWS Nitro System is the underlying platform for modern EC2 instances, offloading hypervisor functions to dedicated hardware.

**Architecture**:
```
Traditional Virtualization:
┌─────────────────────────────┐
│      Host Operating System   │
│  ┌─────────────────────┐    │
│  │   Hypervisor        │    │  ← Uses host CPU/RAM
│  │  ┌──────┐  ┌──────┐ │    │
│  │  │ VM 1 │  │ VM 2 │ │    │
│  │  └──────┘  └──────┘ │    │
│  └─────────────────────┘    │
└─────────────────────────────┘
Host resources shared with hypervisor

AWS Nitro:
┌─────────────────────────────┐
│  ┌──────┐  ┌──────┐         │
│  │ VM 1 │  │ VM 2 │         │  ← Full instance resources
│  └──────┘  └──────┘         │
└─────────────────────────────┘
        │           │
┌───────▼───────────▼────────┐
│    Nitro Hypervisor        │  ← Dedicated hardware
│ (Security Chip + Cards)    │
└────────────────────────────┘
```

**Nitro Components**:
1. **Nitro Cards**: Hardware acceleration for VPC, EBS, instance storage
2. **Nitro Security Chip**: Hardware root of trust, secure boot
3. **Nitro Hypervisor**: Lightweight hypervisor (no access to instance memory/storage)

**Benefits**:
- Nearly bare-metal performance (virtualization overhead <1%)
- Enhanced security (AWS employees cannot access instance memory)
- Faster innovation (new instance types every 6-12 months)
- Support for new features (EBS Multi-Attach, Elastic Network Adapter)

**Nitro-based Instances**: All instances from 5th generation onwards
- M5, C5, R5, T3, and newer
- All Graviton instances
- Bare Metal instances (`.metal` suffix)

**Bare Metal Instances**:
- No hypervisor, direct access to hardware
- Use cases: Oracle Database licenses, legacy applications, custom hypervisors
- Example: `m5.metal` (96 vCPU, 384 GB RAM, bare metal)

### Placement Groups

**Purpose**: Control instance placement for performance or fault-tolerance requirements.

#### 1. Cluster Placement Group

**Characteristics**:
- Instances packed close together within single AZ
- 10 Gbps flow limit between instances in same group
- Low latency, high throughput (single-digit microsecond)

**Use Cases**:
- High-performance computing (HPC)
- Tightly-coupled applications
- Big data workloads requiring high inter-node communication

**Limitations**:
- Single AZ only (no fault tolerance)
- Limited to specific instance types (enhanced networking)
- Capacity error if AWS cannot fulfill placement

```bash
# Create cluster placement group
aws ec2 create-placement-group \
  --group-name hpc-cluster \
  --strategy cluster

# Launch instances into cluster
aws ec2 run-instances \
  --image-id ami-0123456789 \
  --instance-type c5n.18xlarge \
  --count 10 \
  --placement "GroupName=hpc-cluster"
```

**BEST PRACTICE**: Launch all instances at once to reduce capacity issues.

#### 2. Partition Placement Group

**Characteristics**:
- Divides instances into logical partitions
- Each partition has its own rack (separate power, network)
- Up to 7 partitions per AZ
- Can span multiple AZs

**Use Cases**:
- Distributed and replicated workloads (Hadoop, Cassandra, Kafka)
- Large distributed and replicated workloads needing rack-level isolation

```
AZ-A                      AZ-B
┌─────────┬─────────┐    ┌─────────┬─────────┐
│Partition│Partition│    │Partition│Partition│
│    1    │    2    │    │    3    │    4    │
│         │         │    │         │         │
│ Rack-A  │ Rack-B  │    │ Rack-C  │ Rack-D  │
│ ┌─┐ ┌─┐ │ ┌─┐ ┌─┐ │    │ ┌─┐ ┌─┐ │ ┌─┐ ┌─┐ │
│ │i│ │i│ │ │i│ │i│ │    │ │i│ │i│ │ │i│ │i│ │
│ └─┘ └─┘ │ └─┘ └─┘ │    │ └─┘ └─┘ │ └─┘ └─┘ │
└─────────┴─────────┘    └─────────┴─────────┘
```

```bash
# Create partition placement group
aws ec2 create-placement-group \
  --group-name distributed-cluster \
  --strategy partition \
  --partition-count 4

# Launch with specific partition
aws ec2 run-instances \
  --image-id ami-0123456789 \
  --instance-type m5.xlarge \
  --placement "GroupName=distributed-cluster,PartitionNumber=1"
```

#### 3. Spread Placement Group

**Characteristics**:
- Each instance on separate hardware (rack)
- Maximum 7 instances per AZ per group
- Can span multiple AZs

**Use Cases**:
- Small number of critical instances that should be isolated
- Applications requiring maximum fault tolerance

```bash
# Create spread placement group
aws ec2 create-placement-group \
  --group-name critical-app \
  --strategy spread

# Launch instances
aws ec2 run-instances \
  --image-id ami-0123456789 \
  --instance-type m5.large \
  --count 3 \
  --placement "GroupName=critical-app"
```

**Placement Group Comparison**:
| Type | Max Instances | AZ Support | Use Case |
|------|---------------|------------|----------|
| Cluster | No limit | Single AZ | HPC, low latency |
| Partition | 100s (7 per partition) | Multi-AZ | Distributed databases |
| Spread | 7 per AZ | Multi-AZ | Critical isolated instances |

### Amazon Machine Images (AMIs)

**Definition**: A template containing software configuration (OS, application server, applications) used to launch EC2 instances.

**AMI Types**:
1. **Amazon-provided AMIs**: Amazon Linux, Ubuntu, Windows Server, etc.
2. **AWS Marketplace AMIs**: Third-party software (pre-configured)
3. **Community AMIs**: Shared by AWS community
4. **Custom AMIs**: Your own images

**AMI Components**:
- Root volume template (snapshot)
- Launch permissions (public, private, specific accounts)
- Block device mapping (EBS volumes to attach)

**Creating Custom AMI**:
```bash
# Create AMI from running instance
aws ec2 create-image \
  --instance-id i-1234567890abcdef0 \
  --name "my-app-v1.2.3" \
  --description "Production app server with all dependencies" \
  --no-reboot  # Optional: take snapshot without rebooting

# Copy AMI to another region (DR strategy)
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id ami-0123456789abcdef0 \
  --name "my-app-v1.2.3-dr" \
  --region us-west-2

# Share AMI with another account
aws ec2 modify-image-attribute \
  --image-id ami-0123456789abcdef0 \
  --launch-permission "Add=[{UserId=123456789012}]"

# Make AMI public (be cautious)
aws ec2 modify-image-attribute \
  --image-id ami-0123456789abcdef0 \
  --launch-permission "Add=[{Group=all}]"
```

**AMI Encryption**:
```bash
# Create encrypted AMI (copies and encrypts)
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id ami-0123456789abcdef0 \
  --name "my-app-encrypted" \
  --encrypted \
  --kms-key-id arn:aws:kms:us-east-1:123456789012:key/abcd1234-a123-456a-a12b-a123b4cd56ef \
  --region us-east-1
```

**BEST PRACTICE**: AMI Strategy for Enterprises
1. **Golden AMI Pipeline**: Automated AMI creation with all security patches
2. **Immutable Infrastructure**: Deploy new AMI instead of patching running instances
3. **AMI Testing**: Automated testing before promoting to production
4. **AMI Lifecycle**: Deregister old AMIs, delete associated snapshots
5. **Encryption**: Always encrypt AMIs containing sensitive data
6. **Documentation**: Tag AMIs with version, date, purpose

**Example: Golden AMI Pipeline**:
```yaml
# Packer template for Golden AMI
{
  "builders": [{
    "type": "amazon-ebs",
    "region": "us-east-1",
    "source_ami_filter": {
      "filters": {
        "name": "amzn2-ami-hvm-*-x86_64-gp2"
      },
      "owners": ["amazon"],
      "most_recent": true
    },
    "instance_type": "t3.medium",
    "ssh_username": "ec2-user",
    "ami_name": "golden-ami-{{timestamp}}"
  }],
  "provisioners": [
    {
      "type": "shell",
      "inline": [
        "sudo yum update -y",
        "sudo yum install -y amazon-cloudwatch-agent",
        "sudo yum install -y amazon-ssm-agent",
        # Install security agents, monitoring, etc.
      ]
    }
  ]
}
```

### User Data and cloud-init

**User Data**: Script executed at instance launch (once, on first boot)

**Use Cases**:
- Install packages
- Configure services
- Download application code from S3
- Register instance with configuration management (Ansible, Chef, Puppet)

**Example User Data (Bash)**:
```bash
#!/bin/bash
# Update system
yum update -y

# Install dependencies
yum install -y docker
systemctl start docker
systemctl enable docker

# Pull and run application
docker pull myregistry/myapp:latest
docker run -d -p 80:80 myregistry/myapp:latest

# Configure CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
rpm -U ./amazon-cloudwatch-agent.rpm

# Fetch config from Parameter Store
aws ssm get-parameter \
  --name "/myapp/cloudwatch-config" \
  --query "Parameter.Value" \
  --output text > /opt/aws/amazon-cloudwatch-agent/etc/config.json

# Start CloudWatch agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json
```

**User Data (cloud-init format)**:
```yaml
#cloud-config
package_update: true
package_upgrade: true

packages:
  - docker
  - amazon-cloudwatch-agent

runcmd:
  - systemctl start docker
  - systemctl enable docker
  - docker pull myregistry/myapp:latest
  - docker run -d -p 80:80 myregistry/myapp:latest

write_files:
  - path: /etc/myapp/config.json
    content: |
      {
        "environment": "production",
        "log_level": "info"
      }
```

**Launch Instance with User Data**:
```bash
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.medium \
  --key-name mykey \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --iam-instance-profile Name=my-app-role \
  --user-data file://userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-app-server}]'
```

**GOTCHA**: User Data runs as root, but only on first boot. For subsequent boots, use user data with `cloud-init-per` or external configuration management.

### Instance Store vs EBS

**Instance Store** (Ephemeral Storage):
- Physically attached to host
- Very high IOPS (millions) and throughput
- **Data lost** on stop, terminate, or hardware failure
- No additional cost (included in instance pricing)
- NVMe SSD (i3, i4i, c5d, m5d) or HDD (d2, d3)

**EBS** (Elastic Block Store):
- Network-attached storage (persist independently of instance)
- Data persists across stop/start
- Snapshots to S3 for backup
- Can be attached/detached, moved between instances
- Additional cost beyond instance pricing

**When to Use Instance Store**:
- Temporary data (caches, buffers, scratch data)
- Data replicated across multiple instances (Cassandra, HDFS)
- High IOPS requirements (beyond EBS limits)

**When to Use EBS**:
- Any data that needs to persist
- Databases (if not using managed service)
- Application data
- Operating system

**BEST PRACTICE**: Use instance store for performance, EBS for durability. Many architectures use both:
- OS and application on EBS
- Cache/temporary data on instance store

**Example: i3en.xlarge**:
- 1 x 2.5 TB NVMe SSD instance store
- Up to 60,000 IOPS, 2,000 MB/s throughput
- $0.452/hour (includes instance store)
- Use case: Cassandra node with OS/app on EBS, data on instance store

### Enhanced Networking

**Definition**: Enhanced networking provides higher bandwidth, higher packet per second (PPS) performance, and lower inter-instance latencies.

**Technologies**:
1. **Elastic Network Adapter (ENA)**: Up to 100 Gbps (most instances)
2. **Intel 82599 Virtual Function (VF)**: Up to 10 Gbps (older instances)

**ENA Features**:
- Up to 100 Gbps bandwidth (c5n.18xlarge, p4d.24xlarge)
- Up to 19 million PPS
- Lower latency
- No additional cost

**Enable Enhanced Networking**:
```bash
# Check if enabled (enaSupport should be true)
aws ec2 describe-instances --instance-ids i-1234567890abcdef0 \
  --query "Reservations[].Instances[].EnaSupport"

# Enable on instance (requires stop)
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --ena-support
```

**Network Performance Tiers**:
- Low: Up to 1 Gbps (t3.small, t3.medium)
- Moderate: Up to 2.5 Gbps (t3.large, t3.xlarge)
- Up to 5 Gbps: m5.large, c5.large
- Up to 10 Gbps: m5.xlarge, c5.xlarge, r5.xlarge
- 10 Gbps: m5.2xlarge, c5.2xlarge
- 25 Gbps: m5.8xlarge, c5.9xlarge
- 50 Gbps: m5.16xlarge
- 100 Gbps: c5n.18xlarge, p4d.24xlarge

**BEST PRACTICE**: For network-intensive workloads, choose instances with 10+ Gbps networking.

### Spot Instances and Interruption Handling

**Spot Instance Strategies**:

1. **Spot Fleets**: Request mix of instance types across multiple AZs
2. **EC2 Fleet**: Mix of On-Demand + Spot
3. **Auto Scaling Groups**: Integrated Spot support

**Spot Interruption Handling**:
```python
# Python script to handle Spot interruption
import requests
import time
import subprocess

METADATA_URL = "http://169.254.169.254/latest/meta-data/spot/instance-action"

def check_spot_interruption():
    try:
        response = requests.get(METADATA_URL, timeout=1)
        if response.status_code == 200:
            action = response.json()
            print(f"Spot interruption detected: {action}")
            graceful_shutdown()
            return True
    except requests.exceptions.RequestException:
        # No interruption notice
        pass
    return False

def graceful_shutdown():
    print("Initiating graceful shutdown...")
    # Drain connections
    subprocess.run(["systemctl", "stop", "myapp"])
    # Deregister from load balancer (if not auto-handled)
    # Save state to S3 or database
    print("Graceful shutdown complete")

# Poll every 5 seconds
while True:
    if check_spot_interruption():
        break
    time.sleep(5)
```

**Spot Fleet Configuration**:
```json
{
  "SpotFleetRequestConfig": {
    "IamFleetRole": "arn:aws:iam::123456789012:role/aws-ec2-spot-fleet-tagging-role",
    "AllocationStrategy": "capacity-optimized",
    "TargetCapacity": 20,
    "LaunchTemplateConfigs": [
      {
        "LaunchTemplateSpecification": {
          "LaunchTemplateId": "lt-0123456789",
          "Version": "$Latest"
        },
        "Overrides": [
          {"InstanceType": "m5.large", "SubnetId": "subnet-abc", "WeightedCapacity": 1},
          {"InstanceType": "m5a.large", "SubnetId": "subnet-abc", "WeightedCapacity": 1},
          {"InstanceType": "m5.xlarge", "SubnetId": "subnet-def", "WeightedCapacity": 2},
          {"InstanceType": "m5a.xlarge", "SubnetId": "subnet-def", "WeightedCapacity": 2}
        ]
      }
    ]
  }
}
```

**Allocation Strategies**:
- **capacity-optimized**: Choose pools with most available capacity (recommended)
- **lowest-price**: Choose cheapest pools (higher interruption rate)
- **diversified**: Distribute across all pools
- **instance-pools-to-use-count**: Distribute across N lowest-priced pools

**BEST PRACTICE**: Use `capacity-optimized` strategy to minimize interruptions.

---

## AWS Lambda

### Overview

AWS Lambda, announced November 2014, pioneered serverless computing. It allows running code without provisioning or managing servers.

**Key Characteristics**:
- Event-driven execution
- Automatic scaling (0 to 1000s of concurrent executions)
- Pay per invocation and compute time (100ms granularity)
- Maximum execution time: 15 minutes
- Integrated with 200+ AWS services

### Execution Model

**Lambda Lifecycle**:
```
1. Cold Start (first invocation or scaling)
   ┌─────────────────────────────────────┐
   │ Download code from S3               │
   │ Start new execution environment     │
   │ Download dependencies (layers)      │
   │ Run initialization code (outside handler) │
   │ Run handler function                │
   └─────────────────────────────────────┘
   Duration: 100ms - 10s+ (depending on code size, dependencies)

2. Warm Start (subsequent invocations)
   ┌─────────────────────────────────────┐
   │ Run handler function                │
   └─────────────────────────────────────┘
   Duration: 1ms - 100ms+

3. Cold Start Again (after 15-30 minutes idle)
```

**Execution Environment Reuse**:
```python
# Initialization (runs once per cold start)
import boto3
import os

# These are cached across invocations
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table(os.environ['TABLE_NAME'])

# Handler (runs every invocation)
def lambda_handler(event, context):
    # This runs every time
    user_id = event['userId']
    
    # Reuse initialized resources (connection pooling)
    response = table.get_item(Key={'userId': user_id})
    
    return {
        'statusCode': 200,
        'body': json.dumps(response['Item'])
    }
```

**BEST PRACTICE**: Initialize expensive resources (DB connections, SDK clients) outside handler to reuse across invocations.

### Cold Starts

**Definition**: Latency added when Lambda creates new execution environment.

**Cold Start Duration** (typical):
- Python: 100-300ms
- Node.js: 100-200ms
- Java (without SnapStart): 1,000-3,000ms
- .NET: 500-2,000ms
- Go: 100-200ms

**Factors Affecting Cold Start**:
1. **Runtime**: Interpreted languages (Python, Node.js) faster than JVM (.NET, Java)
2. **Memory allocation**: Higher memory = faster cold start (more CPU)
3. **Code size**: Larger deployment package = slower download
4. **VPC**: VPC-attached Lambdas add 1-2 seconds (HyperPlane ENI since 2019, much improved)
5. **Dependencies**: More libraries = longer initialization

**Cold Start Mitigation Strategies**:

**1. Provisioned Concurrency**:
```bash
# Pre-warm N execution environments
aws lambda put-provisioned-concurrency-config \
  --function-name my-function \
  --provisioned-concurrent-executions 10 \
  --qualifier 1  # Version or alias

# Cost: $0.0000041667 per GB-second (in addition to normal Lambda costs)
# Example: 1 GB function, 10 concurrent = $30/month baseline
```

**2. Lambda SnapStart (Java only, as of 2025)**:
```bash
# Enable SnapStart for Java Lambda
aws lambda update-function-configuration \
  --function-name my-java-function \
  --snap-start ApplyOn=PublishedVersions

# Reduces Java cold start from 3s to 300ms (10x improvement)
```

**3. Keep Functions Warm** (scheduled pings):
```python
# Scheduled EventBridge rule to ping Lambda every 5 minutes
# Keeps 1 execution environment warm (not recommended for high scale)
import json

def lambda_handler(event, context):
    if event.get('source') == 'aws.events':
        # Warm-up ping, do nothing
        return {'statusCode': 200, 'body': 'warm'}
    
    # Normal request handling
    return process_request(event)
```

**4. Optimize Code**:
- Minimize deployment package size
- Lazy load libraries (import inside handler if only sometimes needed)
- Use Lambda layers for common dependencies
- Remove unused dependencies

**5. Choose Appropriate Runtime**:
- Python, Node.js, Go: Fast cold starts
- Java, .NET: Use SnapStart (Java) or minimize dependencies

**When Cold Starts Matter**:
- Synchronous APIs (user-facing, latency-sensitive)
- When NOT a problem:
  - Asynchronous processing (SQS, SNS, S3 events)
  - Background jobs
  - Scheduled tasks

### Lambda Layers

**Purpose**: Share code, libraries, and dependencies across multiple Lambda functions.

**Benefits**:
- Reduce deployment package size
- Separate code from dependencies
- Share common libraries across functions
- Faster deployments (upload code, reuse layers)

**Layer Structure**:
```
layer.zip
└── python/             # Or nodejs/, java/lib, etc.
    ├── requests/
    ├── boto3/
    └── mylib/
```

**Create and Use Layer**:
```bash
# Create layer
zip -r layer.zip python/
aws lambda publish-layer-version \
  --layer-name my-dependencies \
  --zip-file fileb://layer.zip \
  --compatible-runtimes python3.11 python3.12

# Output: LayerVersionArn

# Attach layer to function
aws lambda update-function-configuration \
  --function-name my-function \
  --layers arn:aws:lambda:us-east-1:123456789012:layer:my-dependencies:1
```

**Layer Limits**:
- Maximum 5 layers per function
- Total unzipped size (function + layers): 250 MB
- Each layer version is immutable

**Common Layer Use Cases**:
- Third-party libraries (Pandas, NumPy, Requests)
- Shared business logic
- Monitoring/observability agents (X-Ray, DataDog)
- Secrets retrieval helpers

**Public Layers**:
- AWS provides layers for common libraries
- Example: AWS Parameters and Secrets Lambda Extension
- Community layers available (verify trust before using)

### Async Invocation and Destinations

**Invocation Types**:

**1. Synchronous (RequestResponse)**:
- Caller waits for response
- API Gateway, ALB, SDK invoke
- Errors returned immediately to caller

**2. Asynchronous (Event)**:
- Lambda queues event and returns immediately
- Caller doesn't wait for response
- Built-in retries (2 times)
- S3, SNS, EventBridge, SES

**3. Poll-based (Stream)**:
- Lambda polls event source
- Kinesis, DynamoDB Streams, SQS
- Batch processing

**Async Invocation with Destinations**:
```bash
# Configure destinations for async invocation
aws lambda put-function-event-invoke-config \
  --function-name my-function \
  --destination-config '{
    "OnSuccess": {
      "Destination": "arn:aws:sqs:us-east-1:123456789012:success-queue"
    },
    "OnFailure": {
      "Destination": "arn:aws:sns:us-east-1:123456789012:failure-topic"
    }
  }' \
  --maximum-retry-attempts 1 \
  --maximum-event-age-in-seconds 3600
```

**Destinations vs DLQ**:
- **Destinations**: More flexible (Success and Failure, multiple targets)
- **DLQ**: Older approach (Failure only, SQS or SNS)
- **Recommendation**: Use Destinations for new functions

**Async Invocation Flow**:
```
Event Source (S3, SNS) ──▶ Lambda Service (queues event)
                               │
                               ▼
                          Lambda Function
                               │
                   ┌───────────┴───────────┐
                   │                       │
                Success                 Failure
                   │                       │
                   ▼                       ▼
            Success Queue           Retry (2x)
                                           │
                                        Failure
                                           │
                                           ▼
                                    Failure Topic (SNS)
                                           │
                                           ▼
                                    Alert / DLQ
```

### Lambda Concurrency

**Concurrency Model**:
- **Account-level quota**: 1,000 concurrent executions per region (soft limit, can increase)
- **Function-level quota**: Can reserve or limit concurrency per function

**Types of Concurrency**:

**1. Unreserved Concurrency**:
- Shared pool (account limit - reserved concurrency)
- Functions compete for available concurrency

**2. Reserved Concurrency**:
- Guarantees N concurrent executions for function
- Isolates function from other functions
- Also acts as maximum limit

```bash
# Reserve 100 concurrent executions
aws lambda put-function-concurrency \
  --function-name critical-function \
  --reserved-concurrent-executions 100

# Effect:
# - This function guaranteed 100 concurrent executions
# - Other functions limited to (1000 - 100) = 900
```

**3. Provisioned Concurrency**:
- Pre-initialized execution environments (eliminates cold starts)
- Used for latency-sensitive applications
- Additional cost

**Concurrency Calculation**:
```
Concurrent Executions = (Invocations per second) * (Average execution duration in seconds)

Example:
- 1,000 requests/second
- 200ms average duration
- Concurrent Executions = 1,000 * 0.2 = 200
```

**GOTCHA**: Bursting limit
- First burst: Up to 3,000 concurrent executions immediately
- After burst: Increases by 500 per minute until reaching account limit
- If you exceed, you'll get throttling errors

**Throttling Behavior**:
- **Synchronous**: Returns 429 TooManyRequestsException (caller should retry)
- **Asynchronous**: Queued and retried for up to 6 hours
- **Stream-based**: Blocked until concurrency available (no data loss)

### Lambda Pricing and Optimization

**Pricing Components** (us-east-1, May 2025):

**1. Requests**:
- $0.20 per 1 million requests
- Free tier: 1 million requests/month

**2. Duration**:
- $0.0000166667 per GB-second
- Free tier: 400,000 GB-seconds/month
- Charged in 1ms increments

**3. Provisioned Concurrency** (optional):
- $0.0000041667 per GB-second

**4. Data Transfer** (rare to matter for Lambda):
- Outbound data transfer to internet (standard AWS rates)

**Pricing Examples**:

**Example 1: API Backend**:
```
Function: 1,024 MB, 200ms average duration
Invocations: 10 million/month

Requests: (10,000,000 - 1,000,000) / 1,000,000 * $0.20 = $1.80
Duration: 10,000,000 * 1 GB * 0.2 sec = 2,000,000 GB-seconds
Billable: (2,000,000 - 400,000) * $0.0000166667 = $26.67
Total: $28.47/month
```

**Example 2: Background Job (Large Memory)**:
```
Function: 10,240 MB (10 GB), 60 second duration
Invocations: 100,000/month

Requests: (100,000 - 1,000,000) = covered by free tier = $0
Duration: 100,000 * 10 GB * 60 sec = 60,000,000 GB-seconds
Billable: (60,000,000 - 400,000) * $0.0000166667 = $993.33
Total: $993.33/month
```

**Cost Optimization Strategies**:

**1. Right-size Memory**:
- Memory determines CPU allocation
- More memory = faster execution (up to a point)
- Find optimal memory/cost ratio using AWS Lambda Power Tuning

```python
# Lambda Power Tuning (open source tool)
# Tests function at different memory sizes, finds optimal cost/performance
# https://github.com/alexcasalboni/aws-lambda-power-tuning
```

**2. Optimize Execution Time**:
- Reduce cold starts (see cold start strategies)
- Optimize code (profiling)
- Use appropriate SDK (AWS SDK v3 for JavaScript - smaller, faster)
- Connection pooling (reuse DB connections)

**3. Use Appropriate Memory**:
```
Example function: 1,000ms at 128 MB vs 200ms at 1,024 MB

Option 1: 128 MB
- Duration: 1,000ms * 0.128 GB = 0.128 GB-seconds per invocation
- Cost: 0.128 * $0.0000166667 = $0.0000021333

Option 2: 1,024 MB (8x memory = 8x CPU)
- Duration: 200ms * 1 GB = 0.2 GB-seconds per invocation
- Cost: 0.2 * $0.0000166667 = $0.0000033333

Faster execution, but 56% higher cost per invocation.
For 10M invocations:
- Option 1: $21.33
- Option 2: $33.33

Consider latency requirements vs cost.
```

**4. Avoid Provisioned Concurrency Unless Necessary**:
- Only for latency-sensitive, synchronous workloads
- Expensive: Adds $30/month per GB of provisioned concurrency
- Use Application Auto Scaling to scale provisioned concurrency with load

### Lambda@Edge and CloudFront Functions

**Lambda@Edge**:
- Run Lambda at CloudFront edge locations (Regional Edge Caches)
- Node.js and Python runtimes
- Maximum 5 seconds execution (viewer events), 30 seconds (origin events)

**CloudFront Functions**:
- Lightweight JavaScript execution at edge locations (all 600+)
- Sub-millisecond execution
- Maximum 1ms execution, 2 KB response size
- Much cheaper than Lambda@Edge ($0.10 per 1M vs $0.60 per 1M)

**When to Use**:
| Feature | CloudFront Functions | Lambda@Edge |
|---------|---------------------|-------------|
| Use Case | Simple header manipulation, URL rewrites | Complex logic, external API calls |
| Runtime | JavaScript (subset) | Node.js, Python (full) |
| Max Execution | 1ms | 5-30s |
| Max Memory | N/A (lightweight) | 128-10,240 MB |
| Network Access | No | Yes (can call external APIs) |
| Cost | $0.10 per 1M | $0.60 per 1M + duration |

**Example: URL Rewrite (CloudFront Function)**:
```javascript
function handler(event) {
    var request = event.request;
    var uri = request.uri;
    
    // Rewrite /posts/123 to /post.html?id=123
    if (uri.startsWith('/posts/')) {
        var id = uri.substring(7);
        request.uri = '/post.html';
        request.querystring = {id: {value: id}};
    }
    
    return request;
}
```

**Example: A/B Testing (Lambda@Edge)**:
```python
import json
import random

def lambda_handler(event, context):
    request = event['Records'][0]['cf']['request']
    headers = request['headers']
    
    # Check if user already has experiment cookie
    cookies = headers.get('cookie', [{}])[0].get('value', '')
    
    if 'experiment=A' in cookies or 'experiment=B' in cookies:
        # User already assigned
        return request
    
    # Assign user to A or B
    variant = 'A' if random.random() < 0.5 else 'B'
    
    # Set cookie
    response = {
        'status': '302',
        'statusDescription': 'Found',
        'headers': {
            'location': [{
                'key': 'Location',
                'value': request['uri']
            }],
            'set-cookie': [{
                'key': 'Set-Cookie',
                'value': f'experiment={variant}; Path=/; Max-Age=2592000'
            }]
        }
    }
    
    return response
```

---

## Container Services

### Amazon ECS (Elastic Container Service)

**Overview**: AWS's proprietary container orchestration service, launched 2014. Deeply integrated with AWS services.

**Key Concepts**:
- **Cluster**: Logical grouping of tasks or services
- **Task Definition**: Blueprint for application (Docker images, CPU, memory, networking)
- **Task**: Instantiation of task definition (one or more containers)
- **Service**: Maintains desired count of tasks (like Deployment in Kubernetes)
- **Capacity Provider**: Strategy for launching tasks (EC2 or Fargate)

**ECS on EC2 vs Fargate**:
| Feature | ECS on EC2 | ECS on Fargate |
|---------|-----------|----------------|
| Infrastructure Management | You manage EC2 instances | Fully managed (serverless) |
| Pricing | EC2 instance pricing | Per vCPU/GB-hour |
| Packing Density | Optimize yourself | AWS optimizes |
| Use Case | Cost optimization, specific instance types | Simplicity, variable workloads |

**Task Definition Example**:
```json
{
  "family": "web-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "2048",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest",
      "portMappings": [
        {
          "containerPort": 80,
          "protocol": "tcp"
        }
      ],
      "essential": true,
      "environment": [
        {
          "name": "ENVIRONMENT",
          "value": "production"
        }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:db-password"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/web-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ],
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/myAppTaskRole"
}
```

**IAM Roles for ECS**:
- **Task Execution Role**: Pulls images from ECR, writes logs to CloudWatch, fetches secrets
- **Task Role**: Permissions for application itself (access S3, DynamoDB, etc.)

**ECS Service with Auto Scaling**:
```bash
# Create service
aws ecs create-service \
  --cluster my-cluster \
  --service-name web-app-service \
  --task-definition web-app:5 \
  --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-abc,subnet-def],securityGroups=[sg-123],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/abc123,containerName=app,containerPort=80"

# Configure auto-scaling
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/my-cluster/web-app-service \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 3 \
  --max-capacity 20

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --resource-id service/my-cluster/web-app-service \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu-scaling \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "ScaleOutCooldown": 60,
    "ScaleInCooldown": 300
  }'
```

**Capacity Providers**:
- Manage capacity for ECS clusters
- **Fargate**: Serverless, fully managed
- **Fargate Spot**: 70% discount, can be interrupted
- **EC2**: You manage instances, use for cost optimization or specific requirements

```json
// Capacity provider strategy (mix Fargate + Fargate Spot)
{
  "capacityProviderStrategy": [
    {
      "capacityProvider": "FARGATE",
      "weight": 1,
      "base": 2
    },
    {
      "capacityProvider": "FARGATE_SPOT",
      "weight": 4
    }
  ]
}
// Result: 2 tasks on Fargate (base), then 1:4 ratio (20% Fargate, 80% Spot)
```

### Amazon EKS (Elastic Kubernetes Service)

**Overview**: Managed Kubernetes service, launched 2018. Provides control plane (managed), you manage nodes (or use Fargate).

**Key Components**:
- **Control Plane**: Managed by AWS (API server, etcd, scheduler, controller manager)
- **Data Plane**: Worker nodes (EC2 or Fargate)
- **Managed Node Groups**: Automated node provisioning and updates
- **Add-ons**: VPC CNI, CoreDNS, kube-proxy, EBS CSI driver

**EKS Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                 EKS Control Plane (Managed)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  API Server  │  │   Scheduler  │  │  Controller  │      │
│  └──────────────┘  └──────────────┘  │   Manager    │      │
│                                       └──────────────┘      │
│  ┌──────────────────────────────────────────────────┐      │
│  │               etcd (Multi-AZ)                     │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│   Worker Node   │  │   Worker Node   │  │   Worker Node   │
│     (AZ-A)      │  │     (AZ-B)      │  │     (AZ-C)      │
│  ┌──────────┐   │  │  ┌──────────┐   │  │  ┌──────────┐   │
│  │   Pod    │   │  │  │   Pod    │   │  │  │   Pod    │   │
│  │   Pod    │   │  │  │   Pod    │   │  │  │   Pod    │   │
│  └──────────┘   │  │  └──────────┘   │  │  └──────────┘   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

**Create EKS Cluster**:
```bash
# Using eksctl (CLI tool for EKS)
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --version 1.29 \
  --nodegroup-name standard-nodes \
  --node-type m5.xlarge \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 10 \
  --managed

# Configure kubectl
aws eks update-kubeconfig --name my-cluster --region us-east-1

# Deploy application
kubectl apply -f deployment.yaml
```

**EKS with Fargate** (serverless Kubernetes):
```yaml
# Fargate profile - runs pods on Fargate
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: my-cluster
  region: us-east-1

fargateProfiles:
  - name: fp-default
    selectors:
      - namespace: default
      - namespace: kube-system

# Pods matching selectors run on Fargate (no EC2 nodes)
```

**EKS Add-ons**:
```bash
# Install EBS CSI driver (for persistent volumes)
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster my-cluster \
  --service-account-role-arn arn:aws:iam::123456789012:role/AmazonEKS_EBS_CSI_DriverRole

# Install AWS Load Balancer Controller
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster
```

**ECS vs EKS**:
| Factor | ECS | EKS |
|--------|-----|-----|
| Learning Curve | Lower (AWS-specific) | Higher (Kubernetes expertise) |
| Portability | AWS-only | Kubernetes anywhere |
| AWS Integration | Native, deeper | Via controllers and drivers |
| Ecosystem | Smaller | Vast (CNCF ecosystem) |
| Cost | No control plane cost | $0.10/hour per cluster (~$73/month) |
| Use Case | AWS-native applications | Multi-cloud, hybrid, K8s expertise |

**BEST PRACTICE**: Choose ECS for AWS-first strategies, EKS for portability or existing Kubernetes expertise.

### Amazon ECR (Elastic Container Registry)

**Overview**: Managed Docker container registry, integrated with ECS/EKS, IAM, and encryption.

**Features**:
- Private registries per AWS account
- Public registries (ECR Public)
- Image scanning (vulnerability detection)
- Lifecycle policies (automated cleanup)
- Cross-region and cross-account replication

**Push Image to ECR**:
```bash
# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Create repository
aws ecr create-repository --repository-name myapp

# Tag and push
docker tag myapp:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
```

**Image Scanning**:
```bash
# Enable scan on push
aws ecr put-image-scanning-configuration \
  --repository-name myapp \
  --image-scanning-configuration scanOnPush=true

# Manually scan image
aws ecr start-image-scan \
  --repository-name myapp \
  --image-id imageTag=latest

# Get scan results
aws ecr describe-image-scan-findings \
  --repository-name myapp \
  --image-id imageTag=latest
```

**Lifecycle Policy** (auto-delete old images):
```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 production images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["prod"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {
        "type": "expire"
      }
    },
    {
      "rulePriority": 2,
      "description": "Delete untagged images older than 7 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 7
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

---

## Additional Compute Services

### AWS App Runner

**Overview**: Fully managed service for deploying containerized web applications and APIs, without infrastructure management. Launched 2021.

**Use Case**: Simplest way to run containers, ideal for developers who want zero infrastructure management.

**Create App Runner Service**:
```bash
aws apprunner create-service \
  --service-name my-app \
  --source-configuration '{
    "ImageRepository": {
      "ImageIdentifier": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest",
      "ImageConfiguration": {
        "Port": "8080",
        "RuntimeEnvironmentVariables": {
          "ENV": "production"
        }
      },
      "ImageRepositoryType": "ECR"
    },
    "AutoDeploymentsEnabled": true
  }' \
  --instance-configuration '{
    "Cpu": "1 vCPU",
    "Memory": "2 GB"
  }' \
  --auto-scaling-configuration-arn arn:aws:apprunner:us-east-1:123456789012:autoscalingconfiguration/my-config/1
```

**When to Use App Runner vs ECS/EKS**:
- App Runner: Simple web apps, APIs, no complex networking requirements
- ECS: More control, complex architectures, VPC requirements
- EKS: Kubernetes ecosystem, multi-cloud portability

### AWS Lightsail

**Overview**: Simplified virtual private servers, launched 2016. Fixed-price bundles, ideal for simple workloads.

**Pricing** (fixed monthly, includes bandwidth):
- $3.50/month: 512 MB RAM, 1 vCPU, 20 GB SSD, 1 TB transfer
- $5/month: 1 GB RAM, 1 vCPU, 40 GB SSD, 2 TB transfer
- $10/month: 2 GB RAM, 1 vCPU, 60 GB SSD, 3 TB transfer
- $20/month: 4 GB RAM, 2 vCPU, 80 GB SSD, 4 TB transfer

**Use Cases**:
- Simple web applications (WordPress, Joomla)
- Development and test servers
- Small business applications
- Learning AWS basics

**vs EC2**:
- Lightsail: Simpler, fixed price, less flexible
- EC2: Full control, variable pricing, more complex

---

## Compute Strategy and Selection

### Decision Matrix

**Choose EC2 when**:
- Long-running servers (24/7)
- Need specific instance types or OS
- Licensing requirements (BYOL)
- Require persistent instance store
- Complex networking (multiple ENIs, placement groups)

**Choose Lambda when**:
- Event-driven workloads
- Short-duration tasks (< 15 minutes)
- Variable, unpredictable load
- Want zero infrastructure management
- Cost-sensitive for variable workload

**Choose ECS when**:
- Containerized applications
- Deep AWS integration required
- Team familiar with AWS, not Kubernetes
- Cost-sensitive (no control plane cost)

**Choose EKS when**:
- Kubernetes expertise in team
- Portability required (multi-cloud, hybrid)
- Need Kubernetes ecosystem (Helm, operators)
- Large-scale container orchestration

**Choose App Runner when**:
- Simple web app or API
- Want absolute simplicity
- Don't need VPC integration or complex features

**Choose Fargate when**:
- Want serverless containers
- Variable workloads
- Don't want to manage servers

**Choose Lightsail when**:
- Simple workloads
- Predictable traffic
- Want fixed, simple pricing
- Small scale

### Cost Comparison Example

**Scenario**: Web application, 3 instances, moderate traffic

**Option 1: EC2 (m5.large, On-Demand)**:
- 3 instances * $0.096/hour * 730 hours = $210/month
- ALB: $16 + LCU charges ~$10 = $26/month
- Total: ~$236/month

**Option 2: EC2 (m5.large, 1-year Reserved, All Upfront)**:
- 3 instances * $0.061/hour * 730 hours = $133/month
- ALB: $26/month
- Total: ~$159/month (33% savings)

**Option 3: Lambda (assume 10M requests, 200ms, 1 GB)**:
- Requests: (10M - 1M) / 1M * $0.20 = $1.80
- Duration: 10M * 1 GB * 0.2s = 2M GB-sec; (2M - 400K) * $0.0000166667 = $26.67
- Total: ~$28.50/month (88% savings vs EC2)

**Option 4: ECS Fargate (3 tasks, 1 vCPU, 2 GB)**:
- 3 tasks * ($0.04048/vCPU-hour + $0.004445/GB-hour * 2) * 730 hours
- 3 * ($0.04048 + $0.00889) * 730 = $108.10/month
- ALB: $26/month
- Total: ~$134/month (43% savings vs EC2 On-Demand)

**Conclusion**: Lambda cheapest for variable load, Reserved Instances for steady-state, Fargate middle ground.

---

## Summary

**Key Takeaways**:
1. **EC2 Families**: Choose based on workload (T for burstable, M for balanced, C for compute, R for memory, I/D for storage)
2. **Graviton**: 20-40% better price/performance, migrate when possible
3. **Nitro System**: Modern instances, bare-metal performance, enhanced security
4. **Lambda**: Serverless, event-driven, optimize for cold starts and memory
5. **Containers**: ECS for AWS-native, EKS for Kubernetes, Fargate for serverless
6. **Pricing**: Reserved/Savings Plans for steady-state, Spot for fault-tolerant, On-Demand for flexibility

**Next**: [Part 3: Networking](03-networking.md) - VPC, security groups, load balancers, and advanced networking patterns.
