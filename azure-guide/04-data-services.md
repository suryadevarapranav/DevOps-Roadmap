# Part 4: Database and Data Services

## Table of Contents
1. [Azure SQL Database](#azure-sql-database)
2. [Azure Cosmos DB](#azure-cosmos-db)
3. [PostgreSQL and MySQL](#postgresql-and-mysql)
4. [Azure Cache for Redis](#azure-cache-for-redis)
5. [Azure Synapse Analytics](#azure-synapse-analytics)
6. [Azure Data Factory](#azure-data-factory)
7. [Event Hubs and Service Bus](#messaging-services)
8. [Data Architecture Patterns](#data-architecture-patterns)

---

## Azure SQL Database

Fully managed SQL Server database (PaaS).

### Deployment Options

| Option | Description | Use Case |
|--------|-------------|----------|
| **Single Database** | Isolated database with dedicated resources | Microservices, SaaS apps |
| **Elastic Pool** | Shared resources across multiple databases | Multi-tenant apps, cost optimization |
| **Managed Instance** | Near 100% SQL Server compatibility | Lift-and-shift from on-premises |

### Purchasing Models

**DTU (Database Transaction Unit) - Simple pricing:**

| Tier | Max DTUs | Max Size | Use Case |
|------|----------|----------|----------|
| **Basic** | 5 | 2 GB | Dev/test, tiny workloads |
| **Standard** | 3000 | 1 TB | Small to medium apps |
| **Premium** | 4000 | 4 TB | High-performance apps |

**vCore - Flexible, predictable pricing:**

| Tier | Description | Use Case |
|------|-------------|----------|
| **General Purpose** | Balanced compute/storage | Most workloads (default) |
| **Business Critical** | Low latency, high IO | Mission-critical apps |
| **Hyperscale** | 100 TB+, rapid scaling | Very large databases |

**Service Tiers Comparison:**

| Feature | General Purpose | Business Critical | Hyperscale |
|---------|-----------------|-------------------|------------|
| **Max vCores** | 128 | 128 | 128 |
| **Max Memory** | 625 GB | 625 GB | 625 GB |
| **Max Data Size** | 4 TB | 4 TB | 100 TB |
| **Max IOPS** | 7000 | 200,000+ | 327,680 |
| **Local SSD** | No | Yes | Yes (multi-tier) |
| **Read Replicas** | No | 1-4 | 0-4 |
| **Price** | $ | $$$ | $$ |

### Create SQL Database

```bash
# Create SQL Server
az sql server create \
  --resource-group $RESOURCE_GROUP \
  --name "sql-webapp-prod-eus2-001" \
  --location $LOCATION \
  --admin-user "sqladmin" \
  --admin-password "ComplexPassword123!" \
  --enable-public-network false  # Secure: no public access

# Create firewall rule (if public access needed)
az sql server firewall-rule create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "AllowAzureServices" \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0

# Create database (vCore model, General Purpose)
az sql db create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "db-webapp-prod" \
  --edition GeneralPurpose \
  --family Gen5 \
  --capacity 4 \
  --compute-model Provisioned \
  --zone-redundant true \
  --backup-storage-redundancy Zone

# Create database (Serverless - auto-pause)
az sql db create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "db-webapp-dev" \
  --edition GeneralPurpose \
  --family Gen5 \
  --min-capacity 0.5 \
  --capacity 4 \
  --compute-model Serverless \
  --auto-pause-delay 60  # Auto-pause after 60 minutes idle
```

### Elastic Pools

Share resources across multiple databases.

```bash
# Create elastic pool
az sql elastic-pool create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "pool-tenants-prod" \
  --edition GeneralPurpose \
  --family Gen5 \
  --capacity 8 \
  --db-min-capacity 0 \
  --db-max-capacity 2 \
  --zone-redundant true

# Create database in elastic pool
az sql db create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "db-tenant-001" \
  --elastic-pool "pool-tenants-prod"

# Move database to elastic pool
az sql db update \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "db-tenant-002" \
  --elastic-pool "pool-tenants-prod"
```

### SQL Managed Instance

Near 100% SQL Server compatibility for lift-and-shift.

```bash
# Create virtual network for Managed Instance
az network vnet create \
  --resource-group $RESOURCE_GROUP \
  --name "vnet-sqlmi-prod-eus2-001" \
  --address-prefix 10.10.0.0/16

# Create dedicated subnet (required for Managed Instance)
az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name "vnet-sqlmi-prod-eus2-001" \
  --name "snet-sqlmi" \
  --address-prefixes 10.10.1.0/24 \
  --delegations Microsoft.Sql/managedInstances

# Create SQL Managed Instance (takes 4-6 hours!)
az sql mi create \
  --resource-group $RESOURCE_GROUP \
  --name "sqlmi-webapp-prod-eus2-001" \
  --location $LOCATION \
  --admin-user "sqladmin" \
  --admin-password "ComplexPassword123!" \
  --subnet $(az network vnet subnet show -g $RESOURCE_GROUP --vnet-name "vnet-sqlmi-prod-eus2-001" -n "snet-sqlmi" --query id -o tsv) \
  --capacity 8 \
  --edition GeneralPurpose \
  --family Gen5 \
  --storage 256GB

# Create database in Managed Instance
az sql midb create \
  --resource-group $RESOURCE_GROUP \
  --managed-instance "sqlmi-webapp-prod-eus2-001" \
  --name "db-webapp-prod"
```

### Connection Strings

**ADO.NET (C#):**
```csharp
Server=tcp:sql-webapp-prod-eus2-001.database.windows.net,1433;
Initial Catalog=db-webapp-prod;
Persist Security Info=False;
User ID=sqladmin;
Password={your_password};
MultipleActiveResultSets=False;
Encrypt=True;
TrustServerCertificate=False;
Connection Timeout=30;
```

**With Managed Identity:**
```csharp
using Azure.Identity;
using Microsoft.Data.SqlClient;

var credential = new DefaultAzureCredential();
var token = await credential.GetTokenAsync(
    new Azure.Core.TokenRequestContext(
        new[] { "https://database.windows.net/.default" }));

var connectionString = "Server=tcp:sql-webapp-prod-eus2-001.database.windows.net,1433;Initial Catalog=db-webapp-prod;";
using var connection = new SqlConnection(connectionString);
connection.AccessToken = token.Token;
await connection.OpenAsync();
```

### High Availability

**Geo-Replication:**
```bash
# Create secondary (readable replica in another region)
az sql db replica create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "db-webapp-prod" \
  --partner-resource-group $RESOURCE_GROUP_WEST \
  --partner-server "sql-webapp-prod-wus2-001" \
  --partner-database "db-webapp-prod-secondary"

# Failover to secondary
az sql db replica set-primary \
  --resource-group $RESOURCE_GROUP_WEST \
  --server "sql-webapp-prod-wus2-001" \
  --name "db-webapp-prod-secondary"
```

**Auto-Failover Groups:**
```bash
# Create failover group
az sql failover-group create \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2-001" \
  --name "fg-webapp-prod" \
  --partner-resource-group $RESOURCE_GROUP_WEST \
  --partner-server "sql-webapp-prod-wus2-001" \
  --failover-policy Automatic \
  --grace-period 1 \
  --add-db "db-webapp-prod"

# Connection string uses failover group endpoint:
# sql-webapp-prod-eus2-001.database.windows.net  → Read-write endpoint
# fg-webapp-prod.database.windows.net            → Failover group endpoint (use this)
```

---

## Azure Cosmos DB

Globally distributed, multi-model NoSQL database.

### Cosmos DB APIs

| API | Data Model | Use Case |
|-----|------------|----------|
| **Core (SQL)** | JSON documents | New apps, flexible schema |
| **MongoDB** | JSON documents | Migrate from MongoDB |
| **Cassandra** | Wide-column | Migrate from Cassandra |
| **Gremlin** | Graph | Social networks, recommendations |
| **Table** | Key-value | Migrate from Azure Table Storage |

### Consistency Levels

Trade-off between consistency, availability, and latency:

```
Strong         Bounded        Session        Consistent     Eventual
  │            Staleness         │            Prefix           │
  │              │               │              │              │
  ├──────────────┼───────────────┼──────────────┼──────────────┤
  │              │               │              │              │
Highest      Predictable    Good for       Read own     Highest
Consistency  staleness      most apps      writes       Availability
                                                         Lowest Latency
```

| Level | Description | Use Case |
|-------|-------------|----------|
| **Strong** | Linearizability (reads see latest write) | Financial, inventory |
| **Bounded Staleness** | Reads lag by K versions or T time | Collaborative apps |
| **Session** | Consistent within session (user) | Most apps (default) |
| **Consistent Prefix** | Reads never see out-of-order writes | Social feeds |
| **Eventual** | No ordering guarantees | Analytics, logging |

### Create Cosmos DB Account

```bash
# Create Cosmos DB account (SQL API)
az cosmosdb create \
  --resource-group $RESOURCE_GROUP \
  --name "cosmos-webapp-prod-eus2-001" \
  --locations regionName=$LOCATION failoverPriority=0 isZoneRedundant=true \
  --default-consistency-level Session \
  --enable-automatic-failover true \
  --enable-multiple-write-locations false

# Create multi-region account
az cosmosdb create \
  --resource-group $RESOURCE_GROUP \
  --name "cosmos-webapp-prod-global" \
  --locations regionName=eastus2 failoverPriority=0 isZoneRedundant=true \
  --locations regionName=westus2 failoverPriority=1 isZoneRedundant=true \
  --locations regionName=westeurope failoverPriority=2 isZoneRedundant=true \
  --default-consistency-level Session \
  --enable-automatic-failover true \
  --enable-multiple-write-locations true  # Multi-master

# Create database
az cosmosdb sql database create \
  --resource-group $RESOURCE_GROUP \
  --account-name "cosmos-webapp-prod-eus2-001" \
  --name "orders"

# Create container with partition key
az cosmosdb sql container create \
  --resource-group $RESOURCE_GROUP \
  --account-name "cosmos-webapp-prod-eus2-001" \
  --database-name "orders" \
  --name "orders-container" \
  --partition-key-path "/customerId" \
  --throughput 400
```

### Partition Key Design

**Critical for performance and cost:**

```
Good Partition Keys:
├── High Cardinality (many unique values)
├── Even Distribution (no hot partitions)
└── Used in Queries (avoid cross-partition queries)

Examples:
├── /userId          ✓ (if many users)
├── /tenantId        ✓ (multi-tenant SaaS)
├── /orderId         ✓ (for order database)
├── /category        ✗ (too few values, hot partitions)
└── /timestamp       ✗ (time-based hot partitions)
```

**Anti-patterns:**
```json
// BAD: All writes go to current day partition (hot partition)
{
  "id": "order-001",
  "date": "2025-05-13",  // Partition key - BAD!
  "customerId": "cust-123"
}

// GOOD: Distributed across customer IDs
{
  "id": "order-001",
  "date": "2025-05-13",
  "customerId": "cust-123"  // Partition key - GOOD!
}
```

### Request Units (RUs)

Cosmos DB pricing is based on Request Units (RU/s).

**RU Consumption:**

| Operation | Approximate RUs |
|-----------|-----------------|
| Read 1 KB document | 1 RU |
| Write 1 KB document | 5 RUs |
| Query simple (no aggregation) | 3-5 RUs |
| Query complex (aggregation) | 10-100+ RUs |
| Stored procedure execution | Varies (5-100+ RUs) |

**Provisioned vs Serverless:**

| Model | Pricing | Use Case |
|-------|---------|----------|
| **Provisioned** | Pay for RU/s capacity | Production, predictable traffic |
| **Autoscale** | Pay for actual RU/s (scales 0-max) | Variable traffic |
| **Serverless** | Pay per request | Dev/test, sporadic traffic |

```bash
# Create serverless container
az cosmosdb sql container create \
  --resource-group $RESOURCE_GROUP \
  --account-name "cosmos-webapp-dev-eus2-001" \
  --database-name "orders" \
  --name "orders-container" \
  --partition-key-path "/customerId"

# Create autoscale container
az cosmosdb sql container create \
  --resource-group $RESOURCE_GROUP \
  --account-name "cosmos-webapp-prod-eus2-001" \
  --database-name "orders" \
  --name "orders-container" \
  --partition-key-path "/customerId" \
  --max-throughput 4000  # Scales from 400 to 4000 RU/s
```

### Cosmos DB SDK Examples

**C# SDK:**
```csharp
using Microsoft.Azure.Cosmos;

// Create client
var cosmosClient = new CosmosClient(
    accountEndpoint: "https://cosmos-webapp-prod-eus2-001.documents.azure.com:443/",
    authKeyOrResourceToken: cosmosKey
);

// Or with Managed Identity
var credential = new DefaultAzureCredential();
var cosmosClient = new CosmosClient(
    accountEndpoint: "https://cosmos-webapp-prod-eus2-001.documents.azure.com:443/",
    tokenCredential: credential
);

// Get database and container
var database = cosmosClient.GetDatabase("orders");
var container = database.GetContainer("orders-container");

// Create document
var order = new Order
{
    Id = "order-001",
    CustomerId = "cust-123",
    Total = 99.99m,
    Items = new List<OrderItem>()
};

await container.CreateItemAsync(order, new PartitionKey(order.CustomerId));

// Read document
var response = await container.ReadItemAsync<Order>(
    id: "order-001",
    partitionKey: new PartitionKey("cust-123")
);
Order order = response.Resource;

// Query documents
var query = new QueryDefinition(
    "SELECT * FROM orders o WHERE o.customerId = @customerId"
).WithParameter("@customerId", "cust-123");

var iterator = container.GetItemQueryIterator<Order>(query);
while (iterator.HasMoreResults)
{
    var results = await iterator.ReadNextAsync();
    foreach (var order in results)
    {
        Console.WriteLine($"Order: {order.Id}");
    }
}

// Update document
order.Status = "Shipped";
await container.ReplaceItemAsync(order, order.Id, new PartitionKey(order.CustomerId));

// Delete document
await container.DeleteItemAsync<Order>("order-001", new PartitionKey("cust-123"));
```

### Cosmos DB Change Feed

React to changes in real-time:

```csharp
// Change Feed Processor
var processor = container
    .GetChangeFeedProcessorBuilder<Order>("orderProcessor", HandleChangesAsync)
    .WithInstanceName("instance1")
    .WithLeaseContainer(leaseContainer)
    .Build();

await processor.StartAsync();

static async Task HandleChangesAsync(
    ChangeFeedProcessorContext context,
    IReadOnlyCollection<Order> changes,
    CancellationToken cancellationToken)
{
    foreach (var order in changes)
    {
        Console.WriteLine($"Detected change: {order.Id}");
        // Send notification, update search index, etc.
    }
}
```

---

## PostgreSQL and MySQL

Managed open-source databases.

### PostgreSQL Flexible Server

**Service Tiers:**

| Tier | Use Case | Features |
|------|----------|----------|
| **Burstable** | Dev/test | B1ms (1 vCore, 2 GB) - B20ms (20 vCore) |
| **General Purpose** | Most workloads | D2s_v3 (2 vCore, 8 GB) - D64s_v3 |
| **Memory Optimized** | Memory-intensive | E2s_v3 (2 vCore, 16 GB) - E64s_v3 |

**Create PostgreSQL Server:**
```bash
# Create PostgreSQL Flexible Server
az postgres flexible-server create \
  --resource-group $RESOURCE_GROUP \
  --name "psql-webapp-prod-eus2-001" \
  --location $LOCATION \
  --admin-user "pgadmin" \
  --admin-password "ComplexPassword123!" \
  --sku-name Standard_D4s_v3 \
  --tier GeneralPurpose \
  --storage-size 128 \
  --version 15 \
  --high-availability ZoneRedundant \
  --zone 1 \
  --standby-zone 2 \
  --public-access None  # Private access only

# Create database
az postgres flexible-server db create \
  --resource-group $RESOURCE_GROUP \
  --server-name "psql-webapp-prod-eus2-001" \
  --database-name "webapp"

# Configure firewall (if public access)
az postgres flexible-server firewall-rule create \
  --resource-group $RESOURCE_GROUP \
  --name "psql-webapp-prod-eus2-001" \
  --rule-name "AllowMyIP" \
  --start-ip-address "1.2.3.4" \
  --end-ip-address "1.2.3.4"
```

**Connection String:**
```bash
# PostgreSQL connection string
postgresql://pgadmin:ComplexPassword123!@psql-webapp-prod-eus2-001.postgres.database.azure.com:5432/webapp?sslmode=require
```

**PostgreSQL Extensions:**
```sql
-- Enable PostGIS (geospatial)
CREATE EXTENSION IF NOT EXISTS postgis;

-- Enable pg_stat_statements (query performance)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Enable uuid-ossp (UUID generation)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

### MySQL Flexible Server

```bash
# Create MySQL Flexible Server
az mysql flexible-server create \
  --resource-group $RESOURCE_GROUP \
  --name "mysql-webapp-prod-eus2-001" \
  --location $LOCATION \
  --admin-user "mysqladmin" \
  --admin-password "ComplexPassword123!" \
  --sku-name Standard_D4ds_v4 \
  --tier GeneralPurpose \
  --storage-size 128 \
  --version 8.0.21 \
  --high-availability ZoneRedundant \
  --zone 1 \
  --standby-zone 2

# Create database
az mysql flexible-server db create \
  --resource-group $RESOURCE_GROUP \
  --server-name "mysql-webapp-prod-eus2-001" \
  --database-name "webapp"
```

### Read Replicas

```bash
# Create read replica (PostgreSQL)
az postgres flexible-server replica create \
  --resource-group $RESOURCE_GROUP \
  --replica-name "psql-webapp-prod-eus2-001-replica" \
  --source-server "psql-webapp-prod-eus2-001" \
  --location "westus2"

# Create read replica (MySQL)
az mysql flexible-server replica create \
  --resource-group $RESOURCE_GROUP \
  --replica-name "mysql-webapp-prod-eus2-001-replica" \
  --source-server "mysql-webapp-prod-eus2-001"
```

---

## Azure Cache for Redis

In-memory cache for high-performance applications.

### Redis Tiers

| Tier | Description | Use Case |
|------|-------------|----------|
| **Basic** | Single node, no SLA | Dev/test |
| **Standard** | 2 nodes (primary + replica) | Production |
| **Premium** | Clustering, persistence, VNet | Enterprise |
| **Enterprise** | Redis Enterprise, active geo-replication | Mission-critical |

**Create Redis Cache:**
```bash
# Create Redis (Standard tier)
az redis create \
  --resource-group $RESOURCE_GROUP \
  --name "redis-webapp-prod-eus2-001" \
  --location $LOCATION \
  --sku Standard \
  --vm-size C1 \
  --enable-non-ssl-port false

# Create Redis (Premium with clustering)
az redis create \
  --resource-group $RESOURCE_GROUP \
  --name "redis-webapp-prod-eus2-002" \
  --location $LOCATION \
  --sku Premium \
  --vm-size P1 \
  --shard-count 3 \
  --zones 1 2 3

# Get connection string
az redis list-keys \
  --resource-group $RESOURCE_GROUP \
  --name "redis-webapp-prod-eus2-001"
```

**Redis Client Examples:**

**C# (StackExchange.Redis):**
```csharp
using StackExchange.Redis;

var redis = ConnectionMultiplexer.Connect(
    "redis-webapp-prod-eus2-001.redis.cache.windows.net:6380,password=...,ssl=True,abortConnect=False"
);
var db = redis.GetDatabase();

// Set value
await db.StringSetAsync("user:123", "John Doe");

// Get value
string userName = await db.StringGetAsync("user:123");

// Set with expiration
await db.StringSetAsync("session:abc", "data", TimeSpan.FromHours(1));

// Increment counter
await db.StringIncrementAsync("page:views");
```

---

## Azure Synapse Analytics

Unified analytics platform (data warehouse + big data).

### Synapse Components

```
Synapse Workspace
├── SQL Pools
│   ├── Dedicated SQL Pool (DW)
│   └── Serverless SQL Pool (query data lake)
├── Spark Pools
│   └── Apache Spark for big data
├── Pipelines
│   └── ETL/ELT orchestration
└── Data Explorer Pools (Kusto)
    └── Time-series analytics
```

**Create Synapse Workspace:**
```bash
# Create storage account for data lake
az storage account create \
  --resource-group $RESOURCE_GROUP \
  --name "stdatalakeprodeus2001" \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2 \
  --hierarchical-namespace true  # Enable Data Lake Gen2

# Create container
az storage container create \
  --account-name "stdatalakeprodeus2001" \
  --name "data"

# Create Synapse workspace
az synapse workspace create \
  --resource-group $RESOURCE_GROUP \
  --name "synapse-analytics-prod-eus2" \
  --location $LOCATION \
  --storage-account "stdatalakeprodeus2001" \
  --file-system "data" \
  --sql-admin-login-user "sqladmin" \
  --sql-admin-login-password "ComplexPassword123!"

# Create dedicated SQL pool (data warehouse)
az synapse sql pool create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "synapse-analytics-prod-eus2" \
  --name "dwpool" \
  --performance-level DW100c

# Create Spark pool
az synapse spark pool create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "synapse-analytics-prod-eus2" \
  --name "sparkpool" \
  --node-count 3 \
  --node-size Medium \
  --spark-version 3.3
```

---

## Azure Data Factory

ETL/ELT orchestration service.

**Create Data Factory:**
```bash
# Create Data Factory
az datafactory create \
  --resource-group $RESOURCE_GROUP \
  --factory-name "adf-prod-eus2-001" \
  --location $LOCATION
```

**Sample Pipeline (Copy Activity):**
```json
{
  "name": "CopyBlobToSQL",
  "properties": {
    "activities": [
      {
        "name": "CopyData",
        "type": "Copy",
        "inputs": [
          {
            "referenceName": "BlobSource",
            "type": "DatasetReference"
          }
        ],
        "outputs": [
          {
            "referenceName": "SQLSink",
            "type": "DatasetReference"
          }
        ],
        "typeProperties": {
          "source": {
            "type": "BlobSource"
          },
          "sink": {
            "type": "SqlSink",
            "writeBatchSize": 10000
          }
        }
      }
    ]
  }
}
```

---

## Messaging Services

### Event Hubs vs Service Bus

| Feature | Event Hubs | Service Bus |
|---------|------------|-------------|
| **Pattern** | Event streaming | Message queuing |
| **Max Size** | 1 MB | 256 KB (Standard), 1 MB (Premium) |
| **Ordering** | Per partition | Per session |
| **Retention** | 1-90 days | Until consumed |
| **Protocols** | AMQP, Kafka | AMQP, HTTP |
| **Use Case** | Telemetry, logs, streaming | Commands, transactions |

### Event Hubs

**Create Event Hub:**
```bash
# Create Event Hubs namespace
az eventhubs namespace create \
  --resource-group $RESOURCE_GROUP \
  --name "evhns-telemetry-prod-eus2" \
  --location $LOCATION \
  --sku Standard \
  --capacity 2

# Create event hub
az eventhubs eventhub create \
  --resource-group $RESOURCE_GROUP \
  --namespace-name "evhns-telemetry-prod-eus2" \
  --name "device-telemetry" \
  --partition-count 4 \
  --message-retention 7
```

### Service Bus

**Create Service Bus:**
```bash
# Create Service Bus namespace
az servicebus namespace create \
  --resource-group $RESOURCE_GROUP \
  --name "sb-orders-prod-eus2" \
  --location $LOCATION \
  --sku Premium

# Create queue
az servicebus queue create \
  --resource-group $RESOURCE_GROUP \
  --namespace-name "sb-orders-prod-eus2" \
  --name "order-processing" \
  --max-size 5120 \
  --enable-dead-lettering-on-message-expiration true

# Create topic
az servicebus topic create \
  --resource-group $RESOURCE_GROUP \
  --namespace-name "sb-orders-prod-eus2" \
  --name "order-events" \
  --max-size 5120

# Create subscription
az servicebus topic subscription create \
  --resource-group $RESOURCE_GROUP \
  --namespace-name "sb-orders-prod-eus2" \
  --topic-name "order-events" \
  --name "inventory-service"
```

---

## Data Architecture Patterns

### Lambda Architecture

```
Data Sources
     │
     ├─────► Batch Layer ────► Batch Views ──┐
     │       (Synapse, Spark)                 │
     │                                        ├──► Query Layer
     └─────► Speed Layer ────► Real-time Views┘   (Serving Layer)
             (Stream Analytics)
```

### Medallion Architecture (Bronze/Silver/Gold)

```
Raw Data (Bronze)         Curated (Silver)       Analytics (Gold)
─────────────────         ────────────────       ────────────────
│ Raw JSON/CSV   │   →   │ Cleaned        │  →  │ Aggregated    │
│ No schema      │       │ Validated      │     │ Business views│
│ Immutable      │       │ Deduplicated   │     │ ML features   │
└────────────────┘       └────────────────┘     └───────────────┘
   Data Lake Gen2           Data Lake Gen2        Data Lake Gen2
                                                  + Synapse/Databricks
```

### Polyglot Persistence

Choose the right database for each use case:

| Data Type | Azure Service | Why |
|-----------|---------------|-----|
| **Transactional** | Azure SQL | ACID, relationships |
| **Document** | Cosmos DB | Flexible schema, global |
| **Cache** | Redis | Ultra-low latency |
| **Graph** | Cosmos DB (Gremlin) | Social networks |
| **Time-series** | Data Explorer | IoT, logs, metrics |
| **Search** | Cognitive Search | Full-text search |
| **Analytics** | Synapse | Data warehouse |

---

**Next:** [Part 5 - Azure Kubernetes Service](05-aks.md)
