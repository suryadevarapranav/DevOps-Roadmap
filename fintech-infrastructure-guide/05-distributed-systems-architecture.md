# Distributed Systems Architecture for Financial Services

## Introduction

Modern financial services operate at a scale and reliability requirement that demands distributed systems. A tier-1 payment processor handles millions of transactions per second during peak periods, maintains 99.999% availability, and must comply with data residency regulations across dozens of jurisdictions. This guide provides architectural patterns, trade-offs, and implementation strategies for distributed financial systems.

## 5.1 Why Distributed Systems in Finance?

### Scalability Requirements

Financial systems face extreme traffic patterns:

- **Peak Transaction Volumes**: Black Friday generates 5-10x normal transaction volumes
- **Flash Sales**: Payment systems must scale from 10K TPS to 100K+ TPS in minutes
- **Market Events**: Trading platforms face 100x spikes during market volatility
- **Regional Patterns**: Cross-border systems face rolling peak loads across time zones

**Scale Requirements by System Type:**

| System Type | Normal Load | Peak Load | Latency Requirement | Data Volume |
|-------------|-------------|-----------|---------------------|-------------|
| Card Authorization | 50K TPS | 500K TPS | <200ms p99 | 10TB/day |
| Trading Platform | 100K TPS | 10M TPS | <100μs p99 | 50TB/day |
| Core Banking | 10K TPS | 50K TPS | <500ms p99 | 5TB/day |
| Payment Gateway | 20K TPS | 200K TPS | <300ms p99 | 8TB/day |
| Fraud Detection | 50K TPS | 500K TPS | <50ms p99 | 20TB/day |

### Availability Requirements

Financial systems require extreme uptime:

- **Payment Networks**: 99.999% (5.26 minutes/year downtime)
- **Trading Platforms**: 99.99% during market hours (52.6 minutes/year)
- **Core Banking**: 99.95% (4.38 hours/year)
- **ATM Networks**: 99.9% (8.76 hours/year)

Achieving five-nines requires:
- No single points of failure
- Multi-region active-active deployment
- Automated failover (<30 seconds)
- Zero-downtime deployments
- Graceful degradation strategies

### Regulatory Requirements for Data Residency

Financial data is subject to strict jurisdictional controls:

- **GDPR (EU)**: Personal data must remain in EU or adequate jurisdictions
- **Payment Card Industry Data Security Standard (PCI DSS)**: Cardholder data restrictions
- **Data Localization Laws**: Russia, China, India require in-country data storage
- **Cross-Border Transfer Restrictions**: SWIFT, ACH, SEPA have geographic constraints
- **Audit Trail Requirements**: Immutable logs retained for 7-10 years

**Architectural Implications:**
- Regional data partitioning with geo-fencing
- Multi-region primary databases (not just replicas)
- Encrypted cross-border data transfers for consolidated reporting
- Separate encryption keys per jurisdiction

### Disaster Recovery Mandates

Regulators mandate specific recovery capabilities:

**Recovery Time Objective (RTO) and Recovery Point Objective (RPO) by System:**

| System Category | RTO Requirement | RPO Requirement | Regulatory Source |
|-----------------|-----------------|-----------------|-------------------|
| Payment Processing | <1 minute | 0 (zero data loss) | PCI DSS, Fed Reserve |
| Core Banking Ledger | <5 minutes | 0 (zero data loss) | OCC, Basel III |
| Trading Systems | <10 seconds | 0 (zero data loss) | SEC, MiFID II |
| Customer Portal | <1 hour | <15 minutes | FFIEC |
| Reporting Systems | <4 hours | <1 hour | SOX, GDPR |

### Latency Requirements

Financial systems have widely varying latency needs:

**Latency Budgets:**

- **High-Frequency Trading**: <50 microseconds end-to-end
- **Card Authorization**: <200ms p99 (including network)
- **ACH Processing**: <2 seconds p99
- **Wire Transfer**: <5 seconds p99
- **Account Balance Query**: <100ms p99
- **Fraud Scoring**: <30ms p99 (inline) or <5 seconds (async)

**Latency Breakdown for Card Authorization (200ms budget):**

```
Network to Gateway:        50ms
API Gateway Processing:    10ms
Fraud Check:              30ms
Account Lookup:           20ms
Balance Validation:       15ms
Authorization Logic:      10ms
Ledger Update:           25ms
Response Processing:      10ms
Network Return:          30ms
                        ------
Total:                   200ms
```

## 5.2 CAP Theorem and Financial Systems

### CAP Theorem Fundamentals

The CAP theorem states that in the presence of a network partition, a distributed system must choose between Consistency and Availability.

**CAP Properties Defined:**

- **Consistency (C)**: Every read receives the most recent write or an error
- **Availability (A)**: Every request receives a response (without guarantee of most recent write)
- **Partition Tolerance (P)**: System continues operating despite network partitions

**Critical Insight**: Partition tolerance is non-negotiable in distributed systems. The real choice is CP vs. AP during partitions.

### CP vs. AP in Financial Systems

Financial systems make different CAP trade-offs based on use case:

**CP Systems (Consistency over Availability):**

Use cases where incorrect data is worse than service unavailability:

- **Account Ledgers**: Cannot show incorrect balance; better to fail request
- **Double-Spend Prevention**: Must reject duplicate transactions; unavailability is acceptable
- **Trading Order Books**: Cannot execute at wrong price; better to halt trading
- **ATM Withdrawals**: Cannot allow overdraft; better to decline transaction
- **Payment Authorization**: Cannot approve insufficient funds; better to timeout

**Implementation Pattern:**
```
if (canReachQuorum(ledgerNodes)) {
    // Perform strongly consistent read/write
    balance = readWithQuorum(accountId);
    if (balance >= amount) {
        writeWithQuorum(accountId, balance - amount);
        return SUCCESS;
    }
} else {
    // Partition detected, fail fast
    return SERVICE_UNAVAILABLE;
}
```

**AP Systems (Availability over Consistency):**

Use cases where stale data is acceptable:

- **Account History Queries**: Slightly stale data acceptable; availability critical
- **Market Data Feeds**: Can tolerate brief staleness; must remain available
- **Customer Profiles**: Eventual consistency acceptable for display
- **Transaction Search**: Read-only queries can use replicas
- **Analytics Dashboards**: Aggregate data can be minutes old

**Implementation Pattern:**
```
// Read from nearest available replica
balance = readFromLocalReplica(accountId);
// May be slightly stale, but always available
return balance;
```

### PACELC Extension

PACELC extends CAP to address normal operation (no partition):

- **If Partition**: Choose Availability or Consistency
- **Else (no partition)**: Choose Latency or Consistency

**PACELC Classification of Financial Systems:**

| System | Partition Behavior | Normal Operation | Classification |
|--------|-------------------|------------------|----------------|
| Core Ledger | Consistency | Consistency | PC/EC |
| Payment Gateway | Consistency | Consistency | PC/EC |
| Trading Platform | Consistency | Latency | PC/EL |
| Account Queries | Availability | Latency | PA/EL |
| Market Data | Availability | Latency | PA/EL |
| Fraud Scoring | Consistency | Latency | PC/EL |

### Practical Implications for System Design

**Design Decision Tree:**

```
Financial Operation
    |
    +-- Involves Money Movement?
    |       |
    |       Yes --> CP System (PC/EC or PC/EL)
    |       |       - Use distributed consensus (Raft/Paxos)
    |       |       - Require quorum for writes
    |       |       - Fail requests during partition
    |       |       Example: Payment authorization
    |       |
    |       No --> Consider AP System (PA/EL)
    |               - Use eventual consistency
    |               - Read from replicas
    |               - Resolve conflicts with CRDTs
    |               Example: Account history view
    |
    +-- Can Tolerate Stale Data?
    |       |
    |       Yes --> Eventual Consistency
    |       |       - Async replication
    |       |       - Read replicas
    |       |       Example: Transaction search
    |       |
    |       No --> Strong Consistency
    |               - Synchronous replication
    |               - Quorum reads
    |               Example: Account balance
    |
    +-- Latency Critical?
            |
            Yes --> Cache aggressively (with invalidation)
            |       Consider CRDT for local writes
            |       Example: Trading order entry
            |
            No --> Prioritize consistency
                    Use synchronous replication
                    Example: Wire transfer
```

## 5.3 Consensus and Coordination

### Raft and Paxos in Financial Systems

Distributed consensus algorithms ensure agreement on state across nodes.

**Raft Consensus:**

Raft is easier to understand and implement than Paxos:

- **Leader Election**: One node becomes leader, handles all writes
- **Log Replication**: Leader replicates log entries to followers
- **Safety**: Once committed, entry will not be lost
- **Liveness**: System makes progress if majority available

**Financial Use Cases for Raft:**

- **Distributed Ledger Nodes**: Ensure all nodes agree on transaction order
- **Configuration Management**: Consistent view of system configuration
- **Leader Election**: Single coordinator for payment processing
- **Metadata Storage**: Account routing information

**Example: Account Balance Ledger with Raft:**

```
         +--------+       Log Replication      +--------+
         | Leader |-------------------------->| Node 2 |
         +--------+                            +--------+
         accountId: 12345                      (Follower)
         entries:
           [t1] +$100  ----------------------->  +--------+
           [t2] -$50                            | Node 3 |
           [t3] +$200  <----------------------- (Follower)
                            Ack                 +--------+
         
         Write committed when majority (2/3) acknowledges
```

**Paxos Variants in Finance:**

- **Multi-Paxos**: Used in Google Spanner (TrueTime) for global transactions
- **Fast Paxos**: Reduces latency for trading systems
- **Cheap Paxos**: Reduces cost by using fewer active replicas

### Distributed Transactions: 2PC, 3PC, Saga Pattern

**Two-Phase Commit (2PC):**

Traditional ACID transactions across distributed databases.

```
Coordinator                    Participant 1              Participant 2
    |                               |                          |
    |--- Prepare (debit $100) ----->|                          |
    |                               |--- Lock account -------->|
    |                               |<-- Vote: Yes ------------|
    |<-- Vote: Yes -----------------|                          |
    |                               |                          |
    |--- Commit ------------------>|                          |
    |--- Commit ----------------------------------->|          |
    |                               |--- Apply debit --------->|
    |<-- Done ----------------------|                          |
    |<-- Done --------------------------------------|          |
```

**Problems with 2PC in Financial Systems:**

- **Blocking**: Coordinator failure blocks all participants
- **Performance**: Synchronous protocol adds latency
- **Scalability**: Not suitable for high-throughput systems
- **Timeout Handling**: Difficult to tune for slow participants

**Modern Alternative: Saga Pattern**

Saga breaks long-lived transaction into sequence of local transactions with compensating actions.

### Saga Pattern Deep Dive for Payments

**Saga Pattern for Cross-Border Payment:**

```
Payment Initiation ($1000 USD -> EUR)
    |
    +--[1] Reserve USD from Source Account
    |       Success -> Continue
    |       Failure -> End (no compensation needed)
    |
    +--[2] Get FX Rate and Lock
    |       Success -> Continue
    |       Failure -> [C1] Release USD Reservation
    |
    +--[3] Calculate Fees and Debit
    |       Success -> Continue
    |       Failure -> [C2] Release FX Lock
    |                  [C1] Release USD Reservation
    |
    +--[4] Initiate Wire Transfer
    |       Success -> Continue
    |       Failure -> [C3] Refund Fees
    |                  [C2] Release FX Lock
    |                  [C1] Release USD Reservation
    |
    +--[5] Credit Destination Account (EUR)
    |       Success -> End
    |       Failure -> [C4] Cancel Wire
    |                  [C3] Refund Fees
    |                  [C2] Release FX Lock
    |                  [C1] Release USD Reservation
```

**Choreography vs. Orchestration:**

**Choreography (Event-Driven):**

Each service listens for events and decides what to do:

```
[Source Account Service]
    |
    | Publishes: AccountReserved
    v
[FX Service] (listens for AccountReserved)
    |
    | Publishes: FXRateLocked
    v
[Fee Service] (listens for FXRateLocked)
    |
    | Publishes: FeesDebited
    v
[Wire Service] (listens for FeesDebited)
    |
    | Publishes: WireInitiated
    v
[Destination Account Service] (listens for WireInitiated)
    |
    | Publishes: PaymentCompleted
```

**Pros:**
- Decoupled services
- Scales independently
- No single point of failure

**Cons:**
- Complex to trace and debug
- Difficult to understand overall flow
- Hard to implement timeouts and compensation

**Orchestration (Coordinator-Driven):**

Central coordinator directs the saga:

```
        [Payment Orchestrator]
                 |
     +-----------+-----------+
     |           |           |
     v           v           v
[Account]    [FX Svc]    [Wire Svc]
   Svc          |            |
     |          v            v
     |      [Fee Svc]   [Dest Acct]
     |          |            |
     +----------+------------+
                |
         Status Reports
```

**Pros:**
- Clear transaction flow
- Easier to implement timeouts
- Simpler compensation logic
- Better observability

**Cons:**
- Orchestrator is potential bottleneck
- Tighter coupling
- Single point of failure (mitigated with HA)

**Recommendation**: Use orchestration for financial systems due to complexity of compensation and regulatory audit requirements.

### Compensating Transactions in Financial Workflows

Compensating transactions undo the effect of completed transactions.

**Design Principles:**

1. **Semantic Compensation**: Undo business effect, not technical operation
   - Bad: Delete transaction record
   - Good: Create offsetting transaction

2. **Idempotent Compensation**: Safe to retry
   ```
   if (!compensationAlreadyApplied(txId)) {
       createOffsetTransaction(txId, -amount);
       markCompensationApplied(txId);
   }
   ```

3. **Atomic Compensation**: Compensation itself must be atomic
   - Use local database transaction
   - Persist compensation state

4. **Audit Trail**: Every compensation must be logged
   ```
   Original Transaction: txId=12345, +$100 to Account A
   Compensation: txId=12346, -$100 to Account A, reason=SAGA_ROLLBACK, parentTx=12345
   ```

### Idempotency Keys and Exactly-Once Semantics

**Idempotency Key Pattern:**

Client provides unique key for each request:

```
POST /api/v1/payments
Headers:
  Idempotency-Key: a7b3c9d2-4e5f-6a7b-8c9d-0e1f2a3b4c5d
Body:
  {
    "from": "account-123",
    "to": "account-456",
    "amount": 100.00,
    "currency": "USD"
  }
```

**Server-Side Implementation:**

```
function processPayment(request, idempotencyKey) {
    // Check if already processed
    existingResult = lookupByIdempotencyKey(idempotencyKey);
    if (existingResult != null) {
        if (existingResult.status == PROCESSING) {
            // Still processing, return 409 Conflict
            return 409;
        } else {
            // Already completed, return cached result
            return existingResult;
        }
    }
    
    // Start new transaction
    txn = database.beginTransaction();
    try {
        // Store idempotency key with PROCESSING status
        storeIdempotencyKey(idempotencyKey, PROCESSING, txn);
        
        // Execute payment
        result = executePayment(request, txn);
        
        // Update idempotency key with result
        updateIdempotencyKey(idempotencyKey, COMPLETED, result, txn);
        
        txn.commit();
        return result;
    } catch (error) {
        txn.rollback();
        updateIdempotencyKey(idempotencyKey, FAILED, error, null);
        throw error;
    }
}
```

**Idempotency Key Storage:**

| Column | Type | Description |
|--------|------|-------------|
| idempotency_key | UUID | Primary key |
| status | ENUM | PROCESSING, COMPLETED, FAILED |
| request_hash | CHAR(64) | SHA-256 of request body |
| result | JSONB | Cached response |
| created_at | TIMESTAMP | Request time |
| ttl | TIMESTAMP | Expiry (24-72 hours) |

**Exactly-Once Semantics:**

Combination of idempotency and deduplication:

1. **Client generates unique ID** (UUID)
2. **Server checks for duplicate** (idempotency key lookup)
3. **Atomic state transition** (database transaction)
4. **Persistent result storage** (cache response)
5. **Retry with same key** (safe retries)

## 5.4 Event-Driven Architecture in Finance

### Event Sourcing for Financial Ledgers

Event sourcing stores state as sequence of events rather than current snapshot.

**Traditional State Storage:**

```
Account Table:
| account_id | balance | last_updated |
|------------|---------|--------------|
| ACC-123    | $1,500  | 2026-05-16   |
```

**Event Sourced Storage:**

```
Event Stream:
| event_id | account_id | event_type | amount | timestamp  | metadata |
|----------|------------|------------|--------|------------|----------|
| 1        | ACC-123    | CREATED    | $1000  | 2026-01-01 | {}       |
| 2        | ACC-123    | CREDITED   | $500   | 2026-02-15 | {src:..} |
| 3        | ACC-123    | DEBITED    | $200   | 2026-03-10 | {dst:..} |
| 4        | ACC-123    | CREDITED   | $200   | 2026-05-16 | {src:..} |

Current Balance = $1000 + $500 - $200 + $200 = $1,500
```

**Benefits for Financial Systems:**

1. **Complete Audit Trail**: Every state change is recorded
2. **Temporal Queries**: "What was balance on 2026-03-01?"
3. **Regulatory Compliance**: Immutable history for auditors
4. **Debugging**: Replay events to reproduce issues
5. **Event Replay**: Rebuild state after corruption
6. **Multiple Projections**: Different views of same events

**Challenges:**

- **Query Performance**: Calculating current state requires aggregation
- **Storage Growth**: Events accumulate indefinitely
- **Schema Evolution**: Old events must remain compatible
- **Snapshotting**: Periodic snapshots to avoid full replay

**Snapshot Strategy:**

```
Snapshot Table:
| account_id | snapshot_event_id | balance | timestamp  |
|------------|-------------------|---------|------------|
| ACC-123    | 1000              | $5,200  | 2026-05-01 |

To calculate current balance:
1. Load latest snapshot (event_id <= 1000)
2. Replay events from 1001 to current
3. Cache result as new snapshot every N events
```

### CQRS (Command Query Responsibility Segregation)

CQRS separates read and write models.

**Architecture:**

```
                    Commands (Writes)
                          |
                          v
                  [Command Handler]
                          |
                          v
                  [Event Store] -----> Events Published
                          |                    |
                          |                    v
                          |            [Event Processors]
                          |                    |
                          |                    v
                          |            [Read Model 1] (Denormalized)
                          |            [Read Model 2] (Aggregated)
                          |            [Read Model 3] (Search Index)
                          v
                  [Write Model]
                  (Normalized)
                          
                  Queries (Reads) -----> [Read Models]
                                        (Optimized per use case)
```

**Example: Payment Processing with CQRS:**

**Write Model (Commands):**
- InitiatePayment
- ApprovePayment
- RejectPayment
- CancelPayment

**Read Models:**
- Transaction History (time-ordered list)
- Account Balance (current state)
- Payment Analytics (aggregates)
- Fraud Dashboard (risk scores)

**Code Example:**

```
// Command Side
class InitiatePaymentCommand {
    UUID paymentId;
    String fromAccount;
    String toAccount;
    Money amount;
}

class PaymentCommandHandler {
    void handle(InitiatePaymentCommand cmd) {
        // Validate command
        validatePayment(cmd);
        
        // Generate events
        PaymentInitiatedEvent event = new PaymentInitiatedEvent(
            cmd.paymentId, cmd.fromAccount, cmd.toAccount, cmd.amount
        );
        
        // Store event
        eventStore.append(cmd.paymentId, event);
        
        // Publish for read model update
        eventBus.publish(event);
    }
}

// Query Side
class TransactionHistoryReadModel {
    void onPaymentInitiated(PaymentInitiatedEvent event) {
        // Update denormalized view
        db.execute(
            "INSERT INTO transaction_history (payment_id, from_account, to_account, amount, status, timestamp) " +
            "VALUES (?, ?, ?, ?, 'INITIATED', ?)",
            event.paymentId, event.fromAccount, event.toAccount, event.amount, event.timestamp
        );
    }
}
```

### Event Store Design for Audit Trails

**Event Store Requirements:**

- **Append-Only**: Never update or delete events
- **Ordered**: Events for an aggregate are totally ordered
- **Immutable**: Events cannot be changed after written
- **Durable**: Events must survive system failures
- **Queryable**: Support temporal and aggregate queries

**Schema Design:**

```sql
CREATE TABLE event_store (
    event_id BIGSERIAL PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    aggregate_type VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_version INT NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    correlation_id UUID,
    causation_id UUID,
    user_id VARCHAR(100),
    
    -- Ensure ordered events per aggregate
    UNIQUE (aggregate_id, event_id)
);

CREATE INDEX idx_event_store_aggregate ON event_store (aggregate_id, event_id);
CREATE INDEX idx_event_store_type ON event_store (aggregate_type, event_id);
CREATE INDEX idx_event_store_correlation ON event_store (correlation_id);
```

**Event Metadata:**

- **correlation_id**: Trace related events across aggregates
- **causation_id**: Event that caused this event
- **user_id**: Who initiated the action
- **timestamp**: When event occurred
- **event_version**: Schema version for evolution

### Apache Kafka in Financial Services

Kafka is the de facto standard for event streaming in finance.

**Kafka Architecture for Payments:**

```
                    [Payment Services]
                            |
                            | Produce
                            v
                  +-------------------+
                  |   Kafka Cluster   |
                  |                   |
    Topic: payments.initiated  (partition by account_id)
    Topic: payments.approved   (partition by account_id)
    Topic: payments.completed  (partition by account_id)
    Topic: payments.failed     (partition by account_id)
                  +-------------------+
                            |
                            | Consume
              +-------------+-------------+
              |             |             |
              v             v             v
        [Fraud Svc]   [Ledger Svc]  [Analytics Svc]
```

**Key Configuration for Financial Systems:**

```properties
# Producer Configuration
acks=all                          # Wait for all replicas
retries=Integer.MAX_VALUE        # Retry indefinitely
max.in.flight.requests=1         # Ensure ordering
enable.idempotence=true          # Exactly-once semantics
compression.type=lz4             # Compress for efficiency

# Topic Configuration
min.insync.replicas=2            # Require 2 replicas for ack
replication.factor=3             # 3 copies of data
unclean.leader.election=false    # Never elect out-of-sync replica
log.retention.hours=2160         # 90 days retention (adjust per regulation)

# Consumer Configuration
enable.auto.commit=false         # Manual commit for control
isolation.level=read_committed   # Only see committed messages
```

**Partition Strategy:**

Partition by account_id to ensure:
- All events for account are ordered
- Load distributed across brokers
- Parallelism for consumers

**Exactly-Once Delivery with Kafka:**

```java
// Producer with transactions
producer.initTransactions();
try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("payments.initiated", accountId, event));
    producer.commitTransaction();
} catch (Exception e) {
    producer.abortTransaction();
}

// Consumer with transactions
consumer.subscribe(Arrays.asList("payments.initiated"));
while (true) {
    ConsumerRecords<String, Event> records = consumer.poll(Duration.ofMillis(100));
    for (ConsumerRecord<String, Event> record : records) {
        processEvent(record.value());
    }
    consumer.commitSync();  // Commit offset after processing
}
```

### Event Schema Evolution and Compatibility

Events are long-lived; schema must evolve without breaking consumers.

**Schema Evolution Strategies:**

1. **Forward Compatibility**: Old code can read new data
2. **Backward Compatibility**: New code can read old data
3. **Full Compatibility**: Both forward and backward

**Use Apache Avro for Financial Events:**

```json
// Version 1
{
  "type": "record",
  "name": "PaymentInitiated",
  "namespace": "com.fintech.payments",
  "fields": [
    {"name": "paymentId", "type": "string"},
    {"name": "amount", "type": "long"},
    {"name": "currency", "type": "string"}
  ]
}

// Version 2 (backward compatible - adds optional field)
{
  "type": "record",
  "name": "PaymentInitiated",
  "namespace": "com.fintech.payments",
  "fields": [
    {"name": "paymentId", "type": "string"},
    {"name": "amount", "type": "long"},
    {"name": "currency", "type": "string"},
    {"name": "description", "type": ["null", "string"], "default": null}
  ]
}
```

**Schema Registry:**

- Centralized schema storage (Confluent Schema Registry)
- Enforce compatibility rules
- Version schemas automatically
- Validate events at produce time

### Dead Letter Queues for Failed Financial Events

DLQs capture events that fail processing.

**DLQ Architecture:**

```
[Primary Topic: payments.initiated]
        |
        v
[Consumer: Payment Processor]
        |
        +-- Success --> [Downstream Processing]
        |
        +-- Retriable Error --> [Retry with backoff]
        |                             |
        |                             +-- Max retries exceeded
        |                                       |
        +-- Non-Retriable Error ---------------+
                        |
                        v
        [DLQ Topic: payments.initiated.dlq]
                        |
                        v
        [DLQ Consumer: Alert + Manual Review]
```

**DLQ Event Structure:**

```json
{
  "originalTopic": "payments.initiated",
  "originalPartition": 3,
  "originalOffset": 12345,
  "originalTimestamp": "2026-05-16T10:30:00Z",
  "failureTimestamp": "2026-05-16T10:31:00Z",
  "retryCount": 5,
  "errorType": "ValidationException",
  "errorMessage": "Invalid account format",
  "stackTrace": "...",
  "originalEvent": { /* original event data */ }
}
```

**DLQ Handling Strategy:**

1. **Alert**: Page on-call engineer for financial events
2. **Investigate**: Determine root cause (bug vs. data issue)
3. **Fix**: Correct code or data
4. **Replay**: Reprocess DLQ events
5. **Audit**: Ensure no financial impact

## 5.5 Data Consistency Patterns

### Strong Consistency for Ledger Operations

Financial ledgers require linearizability: all operations appear atomic and ordered.

**Techniques:**

**1. Synchronous Replication:**

```
Client Request (Debit $100)
    |
    v
[Primary DB]
    |
    +---> Replicate ---> [Replica 1]
    |                        |
    +---> Replicate ---> [Replica 2]
    |                        |
    |                        v
    |                    [Ack to Primary]
    |                        |
    +<-----------------------+
    |
    v
[Ack to Client] (Only after all replicas confirm)
```

**2. Quorum Reads and Writes:**

```
Write Quorum: W = 2
Read Quorum: R = 2
Replicas: N = 3

Guarantee: R + W > N ensures reads see latest writes
           2 + 2 > 3 ✓

For strong consistency: R + W > N
For eventual consistency: R + W <= N
```

**3. Distributed Locks:**

```
function updateAccountBalance(accountId, delta) {
    lock = distributedLock.acquire("account:" + accountId, timeout=5s);
    try {
        balance = readBalance(accountId);
        newBalance = balance + delta;
        writeBalance(accountId, newBalance);
    } finally {
        lock.release();
    }
}
```

### Eventual Consistency for Reporting and Analytics

Reporting can tolerate staleness for better performance.

**Read Replicas for Reports:**

```
         [Primary DB]
         (Writes only)
              |
              | Async Replication
              |
    +---------+---------+
    |                   |
    v                   v
[Replica 1]        [Replica 2]
(Reports)          (Analytics)
(Lag: ~5 sec)      (Lag: ~10 sec)
```

**Materialized Views:**

```sql
-- Refresh every 5 minutes
CREATE MATERIALIZED VIEW daily_payment_summary AS
SELECT 
    DATE(timestamp) as date,
    currency,
    COUNT(*) as transaction_count,
    SUM(amount) as total_amount
FROM payments
WHERE status = 'COMPLETED'
GROUP BY DATE(timestamp), currency;

-- Scheduled refresh
REFRESH MATERIALIZED VIEW daily_payment_summary;
```

### Optimistic vs. Pessimistic Locking for Account Balances

**Pessimistic Locking:**

Lock account before reading balance.

```sql
BEGIN TRANSACTION;

-- Lock account row
SELECT balance FROM accounts WHERE account_id = 'ACC-123' FOR UPDATE;

-- Check and update
IF balance >= 100 THEN
    UPDATE accounts SET balance = balance - 100 WHERE account_id = 'ACC-123';
    COMMIT;
ELSE
    ROLLBACK;
END IF;
```

**Pros**: Prevents conflicts
**Cons**: Reduces concurrency, lock contention

**Optimistic Locking:**

Update only if version hasn't changed.

```sql
-- Read without lock
SELECT balance, version FROM accounts WHERE account_id = 'ACC-123';
-- balance = 500, version = 42

-- Attempt update with version check
UPDATE accounts 
SET balance = 400, version = 43
WHERE account_id = 'ACC-123' AND version = 42;

-- If 0 rows updated, someone else modified it; retry
```

**Pros**: Higher concurrency
**Cons**: Retries required under contention

**Recommendation**: Use pessimistic locking for accounts with high transaction volume (reduces retry storms).

### Distributed Locking (Redlock, ZooKeeper)

**Redlock Algorithm (Redis):**

Acquire locks on majority of Redis instances:

```
1. Get current time (milliseconds)
2. Acquire lock on all N Redis instances sequentially:
   - SET resource_name client_id NX PX 30000
3. If acquired locks on majority (N/2 + 1):
   - Compute elapsed time
   - If elapsed < lock validity time:
     - Lock acquired successfully
   - Else:
     - Release all locks, fail
4. Else:
   - Release all acquired locks, fail
```

**ZooKeeper for Coordination:**

```
Create ephemeral sequential node for lock acquisition:

/locks/account-123/
    lock-0000000001  (client A)
    lock-0000000002  (client B)
    lock-0000000003  (client C)

Client watches the node before it:
- Client A has lock (lowest sequence)
- Client B watches lock-0000000001
- When A releases, B acquires lock
```

**Trade-offs:**

| Solution | Latency | Complexity | Consistency | Use Case |
|----------|---------|------------|-------------|----------|
| Database Locks | Low | Low | Strong | Single DB locking |
| Redlock | Medium | Medium | Eventually Consistent | Distributed rate limiting |
| ZooKeeper | Medium | High | Strong | Leader election, coordination |
| Etcd (Raft) | Medium | Medium | Strong | Configuration locks |

### Conflict Resolution Strategies

When concurrent updates occur:

**1. Last-Write-Wins (LWW):**

Use timestamp to determine winner:

```
Account balance: $500

User A (10:00:00): Balance = $500, Debit $100 -> $400
User B (10:00:01): Balance = $500, Debit $50 -> $450

Result with LWW: $450 (B's write wins)
Problem: Lost update! A's debit disappeared.
```

**Danger**: Never use LWW for financial data.

**2. Vector Clocks:**

Track causality across replicas:

```
Account balance: $500 [A:0, B:0]

User A debits $100: $400 [A:1, B:0]
User B debits $50:  $450 [A:0, B:1]

Conflict detected: [A:1, B:0] and [A:0, B:1] are concurrent
Resolution: Flag for manual review or apply both: $500 - $100 - $50 = $350
```

**3. CRDTs (Conflict-free Replicated Data Types):**

Data structures that converge without coordination.

**PN-Counter (Positive-Negative Counter):**

```
Replica A:  +100, +50, -20  = +130
Replica B:  +200, -30       = +170
Merged:     +350, -50       = +300
```

**Use case**: Counting events (impressions, views) where exact order doesn't matter.

**G-Counter (Grow-only Counter):**

Only increments, never decrements. Useful for:
- Total transactions processed
- Cumulative fees collected

**Limitations for Finance:**

CRDTs work for:
- Metrics and counters
- Eventually consistent views
- Analytics

CRDTs DO NOT work for:
- Account balances (need strong consistency)
- Payment authorization (need ordering)
- Double-spend prevention (need coordination)

## 5.6 High Availability and Fault Tolerance

### Active-Active vs. Active-Passive for Financial Systems

**Active-Passive (Failover):**

```
           [Load Balancer]
                 |
        +--------+--------+
        |                 |
        v                 v
   [Primary DC]      [Standby DC]
   (All traffic)     (Replication only)
        |                 |
        |   Replication   |
        +---------------->|
        
   On Primary Failure:
   - Promote Standby to Primary
   - Redirect traffic
   - Failover time: 30-60 seconds
```

**Pros:**
- Simpler to implement
- No conflict resolution
- Lower cost (standby can be smaller)

**Cons:**
- Failover time 30-60 seconds
- Standby capacity wasted
- Data loss risk if async replication

**Active-Active (Multi-Master):**

```
           [Global Load Balancer]
                    |
        +-----------+-----------+
        |                       |
        v                       v
   [DC - East]             [DC - West]
   (50% traffic)           (50% traffic)
        |                       |
        |  Bi-directional       |
        |    Replication        |
        +<--------------------->+
        
   On East Failure:
   - West handles 100% traffic
   - No failover needed
   - Impact: None (transparent)
```

**Pros:**
- Zero failover time
- Better resource utilization
- Lower latency (geo-distributed)

**Cons:**
- Conflict resolution required
- Higher complexity
- Higher cost

**Recommendation by System Type:**

| System | Pattern | Reason |
|--------|---------|--------|
| Payment Authorization | Active-Active | Zero downtime required |
| Core Ledger | Active-Passive | Avoid conflicts on balance |
| Trading Platform | Active-Active | Latency-sensitive |
| Batch Processing | Active-Passive | Avoid duplicate processing |
| Customer Portal | Active-Active | High availability |

### Multi-Region Deployment Strategies

**Strategy 1: Regional Sharding**

Each region handles customers in that geography:

```
North America          Europe               Asia
[US-East DC]          [EU-West DC]         [AP-South DC]
- US accounts         - EU accounts        - APAC accounts
- US data only        - EU data only       - APAC data only
```

**Pros**: Data locality, regulatory compliance
**Cons**: Cross-region transactions complex

**Strategy 2: Global Database with Regional Caching**

```
         [Global Primary Database]
         (US-East)
              |
              | Replication
              |
    +---------+---------+
    |                   |
    v                   v
[Regional Cache]   [Regional Cache]
(EU-West)          (AP-South)
```

**Pros**: Consistent global view
**Cons**: Writes must go to primary region

**Strategy 3: Multi-Master per Region**

```
[US-East Primary] <---> [EU-West Primary] <---> [AP-South Primary]
      |                       |                        |
      v                       v                        v
[US-East Replica]       [EU-West Replica]       [AP-South Replica]
```

**Pros**: Local writes, low latency
**Cons**: Conflict resolution, eventual consistency

### Circuit Breakers in Payment Processing

Circuit breakers prevent cascading failures.

**Circuit Breaker States:**

```
                  +----------+
                  |  CLOSED  |  (Normal operation)
                  +----------+
                       |
    Failure threshold  |
         exceeded      v
                  +----------+
                  |   OPEN   |  (Failing fast)
                  +----------+
                       |
       Timeout         |
        elapsed        v
                  +----------+
                  | HALF-OPEN|  (Testing recovery)
                  +----------+
                       |
       Success         |         Failure
          +------------+------------+
          |                         |
          v                         v
    +---------+               +----------+
    | CLOSED  |               |   OPEN   |
    +---------+               +----------+
```

**Implementation:**

```java
class PaymentCircuitBreaker {
    private State state = CLOSED;
    private int failureCount = 0;
    private Instant openedAt = null;
    
    private static final int FAILURE_THRESHOLD = 5;
    private static final Duration TIMEOUT = Duration.ofSeconds(30);
    
    public PaymentResponse processPayment(PaymentRequest request) {
        if (state == OPEN) {
            if (Duration.between(openedAt, Instant.now()).compareTo(TIMEOUT) > 0) {
                state = HALF_OPEN;
            } else {
                throw new CircuitBreakerOpenException("Payment service unavailable");
            }
        }
        
        try {
            PaymentResponse response = downstreamService.process(request);
            onSuccess();
            return response;
        } catch (Exception e) {
            onFailure();
            throw e;
        }
    }
    
    private void onSuccess() {
        failureCount = 0;
        state = CLOSED;
    }
    
    private void onFailure() {
        failureCount++;
        if (failureCount >= FAILURE_THRESHOLD) {
            state = OPEN;
            openedAt = Instant.now();
        }
    }
}
```

**Circuit Breaker Configuration by Service Type:**

| Service | Threshold | Timeout | Error Rate |
|---------|-----------|---------|------------|
| Core Authorization | 3 failures | 10s | 50% |
| Fraud Check | 5 failures | 30s | 60% |
| Account Lookup | 10 failures | 5s | 70% |
| Reporting API | 20 failures | 60s | 80% |

### Bulkhead Pattern for Isolation

Bulkheads isolate resources to prevent total system failure.

**Thread Pool Bulkheads:**

```
[Payment Gateway]
    |
    +-- Thread Pool: Card Authorization (50 threads)
    |       - Mastercard API
    |       - Visa API
    |
    +-- Thread Pool: Fraud Check (30 threads)
    |       - Fraud Service API
    |
    +-- Thread Pool: Account Lookup (20 threads)
    |       - Account Database
    |
    +-- Thread Pool: Notification (10 threads)
            - Email Service
            - SMS Service
```

If fraud service hangs, only its 30 threads are blocked. Authorization continues normally.

**Connection Pool Bulkheads:**

```
[Database Connection Pools]
    - Transactional Pool: 50 connections (critical operations)
    - Reporting Pool: 20 connections (read-only queries)
    - Batch Pool: 10 connections (background jobs)
```

### Retry Strategies with Exponential Backoff

**Exponential Backoff Algorithm:**

```
retryDelay = baseDelay * (2 ^ attemptNumber) + jitter

Attempt 1: 100ms + jitter(0-50ms) = ~125ms
Attempt 2: 200ms + jitter(0-100ms) = ~250ms
Attempt 3: 400ms + jitter(0-200ms) = ~500ms
Attempt 4: 800ms + jitter(0-400ms) = ~1000ms
Attempt 5: 1600ms + jitter(0-800ms) = ~2000ms
```

**Jitter prevents thundering herd**: All clients don't retry simultaneously.

**Retry Policy by Error Type:**

```java
class PaymentRetryPolicy {
    public boolean shouldRetry(Exception e, int attemptNumber) {
        // Never retry
        if (e instanceof ValidationException || 
            e instanceof AuthorizationException ||
            e instanceof InsufficientFundsException) {
            return false;
        }
        
        // Retry with backoff
        if (e instanceof TimeoutException || 
            e instanceof ConnectionException ||
            e instanceof ServiceUnavailableException) {
            return attemptNumber < MAX_RETRIES;
        }
        
        // Default: do not retry
        return false;
    }
}
```

**Idempotency is Critical**: Retries require idempotent operations.

### Graceful Degradation Patterns

When dependencies fail, provide reduced functionality:

**Example: Payment Authorization:**

```
Full Functionality:
    1. Validate account
    2. Check fraud (ML model)
    3. Check balance
    4. Apply authorization
    5. Send notification

Degraded Mode (fraud service down):
    1. Validate account
    2. Check fraud (rule-based fallback)  <-- Degraded
    3. Check balance
    4. Apply authorization
    5. Queue notification (async)         <-- Degraded
```

**Feature Flags for Degradation:**

```java
if (fraudService.isHealthy()) {
    fraudScore = fraudService.checkML(transaction);
} else {
    fraudScore = fraudService.checkRules(transaction);  // Fallback
    metrics.increment("fraud_check.degraded");
}
```

### Chaos Engineering in Financial Services

Intentionally inject failures to test resilience.

**Chaos Experiments for Finance:**

1. **Latency Injection**: Add 500ms delay to database calls
2. **Service Outage**: Kill random service instance
3. **Network Partition**: Block traffic between regions
4. **Resource Exhaustion**: Consume CPU/memory on host
5. **Data Corruption**: Inject invalid data

**Chaos Testing Schedule:**

- Development: Daily automated chaos
- Staging: Weekly controlled chaos
- Production: Monthly chaos (low-traffic periods)

**Safety Mechanisms:**

- Blast radius limits (affect <1% of traffic)
- Circuit breakers on chaos experiments
- Automatic rollback on SLO breach

### RPO and RTO Requirements Table by System Type

| System Type | RTO (Recovery Time) | RPO (Data Loss) | Strategy | Annual Downtime |
|-------------|---------------------|-----------------|----------|-----------------|
| Payment Authorization | <1 minute | 0 seconds | Active-Active Multi-Region | 5.26 minutes |
| Core Banking Ledger | <5 minutes | 0 seconds | Synchronous Replication | 26.3 minutes |
| Trading Platform | <10 seconds | 0 seconds | Active-Active + Fast Failover | 5.26 minutes |
| Wire Transfer | <15 minutes | <1 minute | Active-Passive + Replication | 2.19 hours |
| Customer Portal | <1 hour | <15 minutes | Multi-AZ Deployment | 4.38 hours |
| Fraud Detection | <5 minutes | <30 seconds | Active-Active | 26.3 minutes |
| Reporting System | <4 hours | <1 hour | Backup Restore | 43.8 hours |
| Batch Processing | <8 hours | <1 hour | Job Replay | 87.6 hours |

**RTO Calculation:**

```
RTO Components:
    Detection Time: Time to detect failure (monitoring alerts)
    Escalation Time: Time to page on-call engineer
    Diagnosis Time: Time to identify root cause
    Recovery Time: Time to execute recovery procedure
    Validation Time: Time to verify system operational

Example for Payment Authorization:
    Detection: 10 seconds (automated monitoring)
    Escalation: 5 seconds (automated failover)
    Diagnosis: 0 seconds (automated)
    Recovery: 30 seconds (DNS failover)
    Validation: 15 seconds (health checks)
    Total RTO: 60 seconds
```

## 5.7 Scalability Patterns

### Horizontal Scaling for Stateless Services

Stateless services scale by adding instances:

```
[Load Balancer]
      |
      +-- Instance 1 (no local state)
      +-- Instance 2 (no local state)
      +-- Instance 3 (no local state)
      ...
      +-- Instance N (no local state)
```

**Guidelines:**

- Store session state externally (Redis, database)
- Use sticky sessions sparingly (complicates scaling)
- Share configuration via external store (etcd, Consul)
- Use distributed caching (Redis Cluster)

**Auto-Scaling Policy:**

```yaml
min_instances: 10
max_instances: 100
target_cpu_utilization: 70%
scale_up_threshold: 80% for 2 minutes
scale_down_threshold: 50% for 10 minutes
cooldown_period: 5 minutes
```

### Database Sharding Strategies for Financial Data

Sharding distributes data across multiple databases.

**Sharding by Account ID:**

```
Shard Function: shard_id = hash(account_id) % num_shards

Shard 0: Accounts ending in 0-3
Shard 1: Accounts ending in 4-6
Shard 2: Accounts ending in 7-9

Example:
    account_id: ACC-12345 -> hash -> 17 -> 17 % 3 = 2 -> Shard 2
```

**Pros**: Even distribution, scales writes
**Cons**: Cross-shard queries expensive

**Sharding by Region:**

```
US-East Shard: US accounts
EU-West Shard: EU accounts
AP-South Shard: APAC accounts
```

**Pros**: Data locality, regulatory compliance
**Cons**: Uneven load, hotspots

**Sharding by Time (for immutable data):**

```
Shard 2026-01: Transactions from January 2026
Shard 2026-02: Transactions from February 2026
...
```

**Pros**: Easy to archive old data
**Cons**: Current shard is hotspot

**Recommendation**: Use composite sharding:
- Account ID for even distribution
- Region for compliance
- Time for historical data

**Resharding Strategy:**

```
1. Add new shards
2. Configure routing to use new shard count
3. Begin copying data to new shards
4. Run old and new shards in parallel
5. Switch reads to new shards
6. Switch writes to new shards
7. Decommission old shards
```

### Read Replicas for Reporting

Offload read traffic to replicas:

```
[Primary DB]
(Writes: 10K TPS)
    |
    | Replication
    |
    +-- [Replica 1] (Reports: 5K QPS)
    +-- [Replica 2] (Analytics: 2K QPS)
    +-- [Replica 3] (Search: 3K QPS)
```

**Replica Lag Considerations:**

| Replica | Use Case | Acceptable Lag | Monitoring |
|---------|----------|----------------|------------|
| Report Replica | Daily reports | <1 minute | Alert if >2 min |
| Analytics Replica | Dashboards | <5 minutes | Alert if >10 min |
| Search Replica | Transaction search | <30 seconds | Alert if >1 min |

### Caching Strategies (and when NOT to cache in finance)

**Cache Aggressively:**

- Static reference data (currency codes, country codes)
- User profiles (infrequently changing)
- Product configurations
- Routing tables
- Exchange rates (with TTL)

**NEVER Cache:**

- Account balances (consistency critical)
- Transaction status (real-time critical)
- Authorization decisions (security critical)
- Pending payments (state changes frequently)
- Fraud scores (must be fresh)

**Cache Invalidation:**

```
Event: Account Balance Updated
    |
    v
[Event Bus]
    |
    v
[Cache Invalidation Service]
    |
    v
DELETE cache["account:123:balance"]
```

**Cache-Aside Pattern:**

```python
def get_account_profile(account_id):
    # Try cache first
    profile = cache.get(f"account:{account_id}:profile")
    if profile:
        return profile
    
    # Cache miss, fetch from database
    profile = database.query("SELECT * FROM accounts WHERE id = ?", account_id)
    
    # Store in cache (with TTL)
    cache.set(f"account:{account_id}:profile", profile, ttl=300)
    
    return profile
```

### Rate Limiting and Throttling

Protect systems from overload:

**Token Bucket Algorithm:**

```
Bucket capacity: 100 tokens
Refill rate: 10 tokens/second

Request arrives:
    if bucket.tokens >= 1:
        bucket.tokens -= 1
        process_request()
    else:
        reject_request(429 Too Many Requests)
```

**Implementation:**

```python
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate
        self.last_refill = time.now()
    
    def consume(self, tokens=1):
        self.refill()
        if self.tokens >= tokens:
            self.tokens -= tokens
            return True
        return False
    
    def refill(self):
        now = time.now()
        elapsed = now - self.last_refill
        tokens_to_add = elapsed * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_to_add)
        self.last_refill = now
```

**Rate Limits by API Type:**

| API | Rate Limit | Burst | Scope |
|-----|------------|-------|-------|
| Payment Initiation | 100 req/min | 150 | Per merchant |
| Balance Query | 1000 req/min | 1500 | Per user |
| Transaction History | 500 req/min | 750 | Per user |
| Admin API | 5000 req/min | 10000 | Global |

### Back-Pressure Handling

When downstream is overloaded, propagate back-pressure upstream:

**Techniques:**

1. **Queue Depth Monitoring**: Reject new requests if queue >80% full
2. **Adaptive Rate Limiting**: Reduce rate limit if latency increases
3. **Load Shedding**: Drop low-priority requests first
4. **Circuit Breaker**: Stop sending requests to overloaded service

**Example:**

```java
class BackPressureHandler {
    public Response handleRequest(Request req) {
        int queueDepth = messageQueue.size();
        int capacity = messageQueue.capacity();
        
        if (queueDepth > capacity * 0.9) {
            // Queue nearly full, reject low-priority requests
            if (req.priority == LOW) {
                return Response.error(503, "Service overloaded");
            }
        }
        
        if (queueDepth > capacity * 0.95) {
            // Critical load, reject medium-priority too
            if (req.priority <= MEDIUM) {
                return Response.error(503, "Service overloaded");
            }
        }
        
        // Enqueue request
        messageQueue.add(req);
        return Response.accepted();
    }
}
```

## 5.8 Messaging and Integration Patterns

### Synchronous vs. Asynchronous in Payments

**Synchronous (Request-Reply):**

```
Client                          Payment Service
  |                                    |
  |-- POST /payments ----------------->|
  |                                    |
  |                            [Process payment]
  |                                    |
  |<-- 200 OK (result) ----------------|
  |                                    |
```

**Use when:**
- Client needs immediate response
- Latency is acceptable (<500ms)
- Strong consistency required

**Examples**: Card authorization, balance check

**Asynchronous (Event-Driven):**

```
Client                 Queue              Payment Service
  |                      |                      |
  |-- POST /payments --->|                      |
  |<-- 202 Accepted -----|                      |
  |                      |                      |
  |                      |-- Event ------------>|
  |                      |              [Process payment]
  |                      |                      |
  |                      |<-- Result -----------|
  |<-- Webhook callback -|                      |
```

**Use when:**
- Long-running operations (>1 second)
- High throughput required
- Decoupling needed

**Examples**: Wire transfers, batch payments, settlement

### Request-Reply Pattern

For synchronous communication with correlation:

```
[Service A]
    |
    | 1. Send request with correlation_id
    v
[Request Queue]
    |
    v
[Service B]
    |
    | 2. Process request
    |
    | 3. Send reply with same correlation_id
    v
[Reply Queue]
    |
    v
[Service A]
    |
    | 4. Match reply to original request
```

**Implementation:**

```java
class RequestReplyHandler {
    private Map<String, CompletableFuture<Response>> pending = new ConcurrentHashMap<>();
    
    public Response sendRequest(Request request, Duration timeout) {
        String correlationId = UUID.randomUUID().toString();
        CompletableFuture<Response> future = new CompletableFuture<>();
        
        pending.put(correlationId, future);
        
        request.setCorrelationId(correlationId);
        requestQueue.send(request);
        
        try {
            return future.get(timeout.toMillis(), TimeUnit.MILLISECONDS);
        } catch (TimeoutException e) {
            pending.remove(correlationId);
            throw new ServiceTimeoutException("Request timed out");
        }
    }
    
    public void handleReply(Response response) {
        String correlationId = response.getCorrelationId();
        CompletableFuture<Response> future = pending.remove(correlationId);
        if (future != null) {
            future.complete(response);
        }
    }
}
```

### Publish-Subscribe for Market Data

One publisher, many subscribers:

```
[Market Data Provider]
        |
        | Publishes: Stock prices, FX rates, crypto prices
        v
[Pub/Sub Topic: market.data]
        |
        +---> [Trading Platform] (executes trades)
        +---> [Analytics Service] (calculates metrics)
        +---> [Notification Service] (price alerts)
        +---> [Compliance Service] (monitors trades)
```

**Message Format:**

```json
{
  "symbol": "AAPL",
  "price": 178.45,
  "volume": 1250000,
  "timestamp": "2026-05-16T14:30:00.123Z",
  "exchange": "NASDAQ"
}
```

**Subscription Filtering:**

```
Subscriber A: Interested in AAPL, GOOGL
Subscriber B: Interested in all stocks with volume >1M
Subscriber C: Interested in all FX rates
```

### Message Ordering Guarantees

**Kafka Ordering:**

- Messages within a partition are strictly ordered
- Messages across partitions are not ordered
- Partition by entity ID to maintain order per entity

```
Topic: account.transactions
    Partition 0: account-123 transactions (ordered)
    Partition 1: account-456 transactions (ordered)
    Partition 2: account-789 transactions (ordered)
```

**Ordering in Distributed Systems:**

```
Event Stream for Account-123:
    1. Deposit $100  (timestamp: T1)
    2. Withdraw $50  (timestamp: T2)
    3. Deposit $200  (timestamp: T3)

Processing out-of-order breaks correctness:
    Wrong order: Withdraw $50, Deposit $100, Deposit $200
    (Withdraw might fail if balance is $0)
```

**Solution: Sequence Numbers**

```json
{
  "accountId": "123",
  "sequenceNumber": 42,
  "operation": "WITHDRAW",
  "amount": 50
}
```

Consumer ensures sequence numbers are processed in order.

### Deduplication Strategies

Prevent duplicate message processing:

**1. Idempotency Key (Application-Level):**

```
Message:
{
  "idempotencyKey": "a7b3c9d2-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
  "operation": "TRANSFER",
  "amount": 100
}

Processing:
if (alreadyProcessed(idempotencyKey)) {
    return cachedResult(idempotencyKey);
}
process(message);
markProcessed(idempotencyKey, result);
```

**2. Exactly-Once Delivery (Kafka Transactions):**

```java
producer.initTransactions();
consumer.subscribe("payments");

while (true) {
    records = consumer.poll();
    producer.beginTransaction();
    for (record in records) {
        result = process(record);
        producer.send(result);
    }
    producer.sendOffsetsToTransaction(consumer.offsets());
    producer.commitTransaction();
}
```

### Poison Message Handling

Messages that consistently fail processing:

**Detection:**

```python
def process_message(message):
    retry_count = message.headers.get("retry_count", 0)
    
    try:
        business_logic(message)
        commit_offset()
    except Exception as e:
        retry_count += 1
        
        if retry_count > MAX_RETRIES:
            # Poison message detected
            send_to_dlq(message, e)
            commit_offset()  # Don't reprocess
        else:
            # Retry
            message.headers["retry_count"] = retry_count
            delay = calculate_backoff(retry_count)
            send_to_retry_queue(message, delay)
```

**Poison Message Characteristics:**

- Invalid schema (can't deserialize)
- Violates business rules (invalid account ID)
- Triggers bug in processing code
- External service permanently rejects

**Handling:**

1. Send to DLQ
2. Alert on-call engineer
3. Manual investigation
4. Fix and replay

### Message Routing Patterns for Multi-Tenant Platforms

**Content-Based Routing:**

```
[Message Router]
      |
      |-- If currency=USD --> [USD Processor]
      |-- If currency=EUR --> [EUR Processor]
      |-- If currency=GBP --> [GBP Processor]
```

**Header-Based Routing:**

```json
{
  "headers": {
    "tenant_id": "merchant-123",
    "region": "us-east"
  },
  "body": { /* payment data */ }
}
```

Route to tenant-specific queue:

```
[Router]
    |
    +-- tenant-123.payments.queue --> [Tenant 123 Processor]
    +-- tenant-456.payments.queue --> [Tenant 456 Processor]
```

**Priority-Based Routing:**

```
High Priority (Tier 1 merchants):    Queue with 10 consumers
Medium Priority (Tier 2 merchants):  Queue with 5 consumers
Low Priority (Tier 3 merchants):     Queue with 2 consumers
```

## 5.9 Observability for Distributed Financial Systems

### Distributed Tracing for Payment Flows

Track requests across multiple services:

```
Trace ID: 7a8b9c0d-1e2f-3a4b-5c6d-7e8f9a0b1c2d

Span 1: API Gateway (50ms)
    |
    +-- Span 2: Fraud Service (30ms)
    |       |
    |       +-- Span 3: Risk Model (20ms)
    |
    +-- Span 4: Account Service (40ms)
    |       |
    |       +-- Span 5: Database Query (25ms)
    |
    +-- Span 6: Payment Processor (60ms)
            |
            +-- Span 7: Ledger Update (35ms)

Total Duration: 160ms
Critical Path: API Gateway -> Payment Processor -> Ledger Update
```

**Instrumentation:**

```java
@Traced
public PaymentResponse processPayment(PaymentRequest request) {
    Span span = tracer.currentSpan();
    span.tag("payment_id", request.getPaymentId());
    span.tag("amount", request.getAmount());
    span.tag("currency", request.getCurrency());
    
    try {
        // Business logic
        PaymentResponse response = executePayment(request);
        span.tag("status", response.getStatus());
        return response;
    } catch (Exception e) {
        span.tag("error", true);
        span.tag("error.message", e.getMessage());
        throw e;
    }
}
```

### Correlation IDs Across Services

Unique ID propagated through entire request chain:

```
HTTP Request Headers:
    X-Correlation-ID: 7a8b9c0d-1e2f-3a4b-5c6d-7e8f9a0b1c2d
    X-Request-ID: unique-per-request
    X-Session-ID: unique-per-user-session
```

**Logging with Correlation ID:**

```
[2026-05-16 10:30:00] [correlation_id=7a8b9c0d] [service=api-gateway] Payment request received
[2026-05-16 10:30:01] [correlation_id=7a8b9c0d] [service=fraud-service] Fraud check started
[2026-05-16 10:30:01] [correlation_id=7a8b9c0d] [service=fraud-service] Fraud score: 0.15 (LOW)
[2026-05-16 10:30:02] [correlation_id=7a8b9c0d] [service=account-service] Account lookup: ACC-123
[2026-05-16 10:30:02] [correlation_id=7a8b9c0d] [service=payment-processor] Payment authorized
```

### Financial Transaction Monitoring

**Key Metrics:**

| Metric | Description | Threshold | Action |
|--------|-------------|-----------|--------|
| Authorization Success Rate | % of payments approved | >95% | Alert if <90% |
| Average Approval Latency | Time to approve payment | <200ms | Alert if >500ms |
| Fraud Detection Rate | % of fraud caught | >99% | Alert if <95% |
| False Positive Rate | % legitimate flagged as fraud | <1% | Alert if >5% |
| Settlement Success Rate | % of payments settled | >99.9% | Page if <99% |
| Reconciliation Accuracy | % of transactions matched | 100% | Page if <100% |

**Custom Metrics:**

```java
// Payment processing metrics
metrics.counter("payments.initiated").increment();
metrics.counter("payments.approved").increment();
metrics.counter("payments.declined").increment();
metrics.histogram("payment.amount").record(amount);
metrics.timer("payment.latency").record(duration);

// Fraud metrics
metrics.gauge("fraud.queue.depth").set(queueDepth);
metrics.counter("fraud.detected").increment();
metrics.histogram("fraud.score").record(score);

// Account metrics
metrics.gauge("accounts.negative.balance").set(count);
metrics.counter("accounts.locked").increment();
```

### SLIs, SLOs, SLAs for Payment Systems

**Service Level Indicators (SLIs):**

Quantitative measures of service level:

```
Availability SLI:
    (Successful requests / Total requests) * 100%
    
Latency SLI:
    95th percentile response time
    
Accuracy SLI:
    (Correct transactions / Total transactions) * 100%
```

**Service Level Objectives (SLOs):**

Internal targets for SLIs:

| SLI | SLO | Measurement Window |
|-----|-----|--------------------|
| Availability | 99.99% | 30 days |
| p95 Latency | <200ms | 7 days |
| p99 Latency | <500ms | 7 days |
| Error Rate | <0.1% | 24 hours |
| Fraud Detection | >99% | 30 days |

**Service Level Agreements (SLAs):**

Contractual commitments to customers:

```
Payment Processing SLA:
    - Availability: 99.9% uptime (measured monthly)
    - Latency: 95% of requests <300ms
    - Downtime Credit:
        99.9% - 99.0%:  10% credit
        99.0% - 95.0%:  25% credit
        <95.0%:         50% credit
```

**Error Budget:**

```
SLO: 99.99% availability
Error Budget: 0.01% = 43.2 minutes/month

If budget exhausted:
    - Freeze feature deployments
    - Focus on reliability
    - Post-mortem required
```

### Alerting Strategies and Escalation

**Alert Severity Levels:**

| Severity | Description | Response Time | Action |
|----------|-------------|---------------|--------|
| P1 - Critical | Service down, data loss | Immediate | Page on-call, all hands |
| P2 - High | Degraded service, SLA risk | 15 minutes | Page on-call |
| P3 - Medium | Potential issue, SLO risk | 1 hour | Slack alert |
| P4 - Low | Informational | Next business day | Email |

**Alert Examples:**

```yaml
# P1 - Critical
- name: PaymentServiceDown
  condition: http_availability < 90% for 2 minutes
  severity: P1
  action: page_oncall

# P2 - High
- name: PaymentLatencyHigh
  condition: http_p99_latency > 1000ms for 5 minutes
  severity: P2
  action: page_oncall

# P3 - Medium
- name: ErrorRateElevated
  condition: error_rate > 1% for 10 minutes
  severity: P3
  action: slack_alert

# P4 - Low
- name: FraudQueueBacklog
  condition: queue_depth > 1000 for 30 minutes
  severity: P4
  action: email_team
```

**Escalation Policy:**

```
Alert Triggered
    |
    v
Primary On-Call (Page)
    |
    | No ack in 5 minutes
    v
Secondary On-Call (Page)
    |
    | No ack in 5 minutes
    v
Engineering Manager (Page + Call)
    |
    | No resolution in 15 minutes
    v
VP Engineering (Page + Call)
    |
    | Major incident
    v
Incident Commander (Coordinate response)
```

**Alert Fatigue Prevention:**

1. **Tune thresholds**: Avoid false positives
2. **Use composite alerts**: Multiple conditions before alerting
3. **Implement auto-remediation**: Self-heal when possible
4. **Alert on symptoms, not causes**: Alert on user impact
5. **Regular alert review**: Disable noisy, actionable alerts

---

## Conclusion

Distributed systems are fundamental to modern financial services. The patterns described in this guide—from CAP theorem trade-offs to saga patterns, from event sourcing to circuit breakers—form the foundation for building resilient, scalable, and compliant financial platforms.

Key takeaways:

1. **Consistency over Availability**: For money movement, choose CP systems
2. **Event-Driven Architecture**: Enables audit trails and scalability
3. **Saga Patterns**: Handle distributed transactions without 2PC
4. **Observability is Critical**: Distributed tracing and correlation IDs are non-negotiable
5. **Design for Failure**: Circuit breakers, bulkheads, and chaos engineering
6. **Regulatory Compliance**: Data residency, audit trails, and RPO/RTO requirements

These patterns have been proven at scale by tier-1 financial institutions processing trillions of dollars annually. Apply them thoughtfully to your specific context.

**Next**: Part 6 will cover Cloud Infrastructure and FinOps for financial services.
