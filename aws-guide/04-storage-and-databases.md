# Part 4: Storage and Databases

---

## 4.1 Amazon S3

### Storage Classes

| Class | Durability | Availability | Min Duration | Use Case |
|-------|-----------|-------------|-------------|----------|
| **S3 Standard** | 99.999999999% | 99.99% | None | Frequently accessed data |
| **S3 Intelligent-Tiering** | 99.999999999% | 99.9% | None | Unknown/changing access patterns |
| **S3 Standard-IA** | 99.999999999% | 99.9% | 30 days | Infrequent access, rapid retrieval |
| **S3 One Zone-IA** | 99.999999999% | 99.5% | 30 days | Reproducible infrequent data |
| **S3 Glacier Instant** | 99.999999999% | 99.9% | 90 days | Archive with instant access |
| **S3 Glacier Flexible** | 99.999999999% | 99.99% | 90 days | Archive, 1-12 hour retrieval |
| **S3 Glacier Deep Archive** | 99.999999999% | 99.99% | 180 days | Long-term archive, 12-48 hour |

### Lifecycle Policy

```json
{
  "Rules": [
    {
      "ID": "transition-to-ia-then-glacier",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" },
        { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 },
      "NoncurrentVersionTransitions": [
        { "NoncurrentDays": 30, "StorageClass": "GLACIER" }
      ],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 90 }
    }
  ]
}
```

### Security

```json
// Bucket policy: enforce encryption + HTTPS
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencrypted",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    },
    {
      "Sid": "DenyHTTP",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
```

---

## 4.2 EBS and EFS

### EBS Volume Types

| Type | IOPS | Throughput | Latency | Use Case |
|------|------|-----------|---------|----------|
| **gp3** | 3,000-16,000 | 125-1,000 MB/s | ~1ms | General purpose (default) |
| **gp2** | 100-16,000 (burst) | 250 MB/s | ~1ms | Legacy general purpose |
| **io2 Block Express** | Up to 256,000 | 4,000 MB/s | sub-ms | Highest performance |
| **io1** | Up to 64,000 | 1,000 MB/s | sub-ms | High IOPS databases |
| **st1** | 500 IOPS | 500 MB/s | ~5ms | Throughput-optimized (big data) |
| **sc1** | 250 IOPS | 250 MB/s | ~10ms | Cold storage (lowest cost) |

### EFS vs FSx

| Feature | EFS | FSx for Lustre | FSx for NetApp ONTAP |
|---------|-----|---------------|---------------------|
| **Protocol** | NFS v4.1 | Lustre | NFS, SMB, iSCSI |
| **Performance** | Up to 10 GB/s | Up to 1 TB/s | Up to 2 GB/s |
| **Latency** | ~1ms (One Zone) | < 1ms | < 1ms |
| **Use case** | Shared app storage, CMS | HPC, ML training | Multi-protocol enterprise |

---

## 4.3 RDS and Aurora

### RDS Engine Comparison

| Feature | RDS PostgreSQL | RDS MySQL | Aurora PostgreSQL | Aurora MySQL |
|---------|---------------|-----------|------------------|-------------|
| **Storage** | Up to 64 TB | Up to 64 TB | Auto-grows to 128 TB | Auto-grows to 128 TB |
| **Read replicas** | 15 | 15 | 15 (in-region) | 15 (in-region) |
| **Failover** | 60-120s | 60-120s | < 30s | < 30s |
| **Replication lag** | Seconds | Seconds | ~10ms | ~10ms |
| **Multi-AZ** | Synchronous standby | Synchronous standby | 6 copies across 3 AZs | 6 copies across 3 AZs |
| **Serverless** | No | No | Aurora Serverless v2 | Aurora Serverless v2 |
| **Global** | Cross-region read replicas | Cross-region read replicas | Aurora Global Database | Aurora Global Database |

### Aurora Serverless v2

```bash
# Create Aurora Serverless v2 cluster
aws rds create-db-cluster \
  --db-cluster-identifier "app-db" \
  --engine aurora-postgresql \
  --engine-version "15.4" \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=64 \
  --master-username admin \
  --manage-master-user-password \
  --storage-encrypted \
  --kms-key-id "arn:aws:kms:us-east-1:123456789012:key/xxx"

# Add serverless instance
aws rds create-db-instance \
  --db-instance-identifier "app-db-instance-1" \
  --db-cluster-identifier "app-db" \
  --db-instance-class db.serverless \
  --engine aurora-postgresql
```

---

## 4.4 DynamoDB

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Partition Key** | Hash key — determines physical partition |
| **Sort Key** | Range key — enables range queries within partition |
| **GSI** | Global Secondary Index — different PK/SK |
| **LSI** | Local Secondary Index — same PK, different SK |
| **RCU** | Read Capacity Unit: 1 strongly consistent 4KB read/sec |
| **WCU** | Write Capacity Unit: 1 write of up to 1KB/sec |

### Access Patterns and Key Design

```
# Single-table design for an e-commerce application

Table: AppData
  PK (partition key)    SK (sort key)              Attributes
  ─────────────────     ──────────────────         ─────────────
  USER#12345            PROFILE                    name, email, created
  USER#12345            ORDER#2024-001             total, status, items
  USER#12345            ORDER#2024-002             total, status, items
  ORDER#2024-001        ITEM#SKU-ABC               quantity, price
  ORDER#2024-001        ITEM#SKU-DEF               quantity, price
  PRODUCT#SKU-ABC       METADATA                   name, price, category
  PRODUCT#SKU-ABC       INVENTORY#warehouse-1      quantity, reserved

GSI1:
  GSI1PK                GSI1SK                     (for querying orders by status)
  ───────               ──────                     
  STATUS#pending        ORDER#2024-001
  STATUS#shipped        ORDER#2024-002
```

### DynamoDB CLI

```bash
# Create table
aws dynamodb create-table \
  --table-name AppData \
  --attribute-definitions \
    AttributeName=PK,AttributeType=S \
    AttributeName=SK,AttributeType=S \
    AttributeName=GSI1PK,AttributeType=S \
    AttributeName=GSI1SK,AttributeType=S \
  --key-schema \
    AttributeName=PK,KeyType=HASH \
    AttributeName=SK,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --global-secondary-indexes '[{
    "IndexName": "GSI1",
    "KeySchema": [
      {"AttributeName": "GSI1PK", "KeyType": "HASH"},
      {"AttributeName": "GSI1SK", "KeyType": "RANGE"}
    ],
    "Projection": {"ProjectionType": "ALL"}
  }]'

# Query examples
aws dynamodb query \
  --table-name AppData \
  --key-condition-expression "PK = :pk AND begins_with(SK, :sk)" \
  --expression-attribute-values '{":pk": {"S": "USER#12345"}, ":sk": {"S": "ORDER#"}}'
```

---

## 4.5 ElastiCache and MemoryDB

| Feature | ElastiCache Redis | ElastiCache Memcached | MemoryDB for Redis |
|---------|------------------|----------------------|-------------------|
| **Durability** | Optional (AOF) | None | Multi-AZ transaction log |
| **Replication** | Yes (read replicas) | No | Yes |
| **Failover** | Automatic | No | Automatic |
| **Persistence** | Optional | No | Durable (primary database) |
| **Data structures** | Full Redis | Simple K/V | Full Redis |
| **Use case** | Cache, session store | Simple caching | Redis as primary database |
| **Consistency** | Eventual | N/A | Strong (within primary) |

---

## 4.6 Database Selection Matrix

| Requirement | Service | Why |
|-------------|---------|-----|
| Relational, < 64 TB | RDS PostgreSQL/MySQL | Managed, familiar SQL |
| Relational, high throughput | Aurora | 5x MySQL, 3x PostgreSQL performance |
| Key-value, millisecond latency | DynamoDB | Serverless, unlimited scale |
| Document store | DocumentDB | MongoDB-compatible API |
| Graph queries | Neptune | Property graph + RDF |
| Time series | Timestream | Built for IoT/metrics data |
| Ledger/immutable | QLDB | Cryptographic verification |
| In-memory cache | ElastiCache Redis | Sub-ms latency, ephemeral |
| In-memory database | MemoryDB | Sub-ms latency, durable |
| Data warehouse | Redshift | Petabyte-scale analytics |
| Search | OpenSearch | Full-text search, log analytics |

---

*Next: [Part 5 — Security and Identity](05-security-and-identity.md)*
