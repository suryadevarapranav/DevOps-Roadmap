# Core Banking Systems, Digital Banking & Channels

## 4.1 What is a Core Banking System?

A **Core Banking System** is the central system of record that processes daily banking transactions and maintains the authoritative state of all customer accounts, products, and balances. It is the heart of any financial institution's technology infrastructure.

### Definition and Function

The core banking system performs:
- **Account Management**: Opening, maintaining, and closing all account types
- **Transaction Processing**: Posting debits and credits in real-time or batch
- **Balance Management**: Maintaining current, available, and ledger balances
- **Interest Calculation**: Accrual and capitalization based on product rules
- **Fee Assessment**: Rule-based fee calculation and posting
- **Regulatory Reporting**: CRA, CTR, SAR, and other compliance reports
- **General Ledger Integration**: Maintaining the authoritative chart of accounts

### General Ledger and Sub-Ledger Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       GENERAL LEDGER (GL)                       │
│                                                                 │
│  Chart of Accounts   │  Consolidated Financial Position         │
│  Assets, Liabilities │  Trial Balance, P&L, Balance Sheet      │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │ Aggregated Postings (EOD)
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────▼──────┐    ┌────────▼────────┐   ┌───────▼──────┐
│   Deposit    │    │      Loan       │   │    Cards     │
│  Sub-Ledger  │    │   Sub-Ledger    │   │  Sub-Ledger  │
│              │    │                 │   │              │
│ Individual   │    │  Individual     │   │  Individual  │
│ Account      │    │  Loan           │   │  Card        │
│ Transactions │    │  Transactions   │   │  Transactions│
└──────────────┘    └─────────────────┘   └──────────────┘
```

The **General Ledger (GL)** maintains the consolidated financial position of the institution. **Sub-Ledgers** track individual customer transactions and account details. At EOD, sub-ledger totals are reconciled and posted to the GL.

### Double-Entry Bookkeeping in Digital Systems

Every transaction generates balanced entries:

```
Transaction: Customer deposits $1,000 cash
Entry 1: DEBIT   Cash Vault GL Account        +$1,000
Entry 2: CREDIT  Customer DDA Account          +$1,000

Transaction: Customer takes $5,000 loan
Entry 1: DEBIT   Customer Loan Receivable      +$5,000
Entry 2: CREDIT  Customer DDA Account          +$5,000
```

Modern cores enforce **double-entry integrity** at the API level, rejecting any unbalanced transaction. This is fundamental to financial accuracy and auditability.

### Product Catalog and Parameter-Driven Design

Rather than hard-coding product logic, modern cores use **product parameters**:

```
Product: Premium Checking Account
Parameters:
  - minimum_balance: $2,500
  - monthly_fee: $15.00
  - fee_waiver_conditions: [min_balance_met, direct_deposit_received]
  - overdraft_protection: true
  - interest_rate: 0.01% APY
  - interest_accrual_method: daily_balance
  - interest_compounding: monthly
  - transaction_limits: unlimited
  - atm_fee_reimbursement: $25/month
```

This approach allows:
- **Rapid product innovation** without code changes
- **A/B testing** different product configurations
- **Regulatory compliance** through parameter audit trails
- **Multi-brand support** from a single platform

### Real-Time vs. Batch Processing Models

**Legacy Batch Model**:
```
SOD (06:00)  →  Online Transaction Day  →  EOD (22:00)  →  Batch Processing (22:00-05:00)
                                                           - Interest calculation
                                                           - Fee assessment
                                                           - GL posting
                                                           - Statement generation
                                                           - Regulatory reports
```

**Modern Real-Time Model**:
```
Continuous Processing (24/7)
- Instant balance updates
- Real-time interest accrual
- Event-driven fee assessment
- Streaming GL updates
- On-demand statement generation
- Near-real-time regulatory reporting
```

### SOD (Start of Day) / EOD (End of Day) Processing

Even in real-time systems, **business day boundaries** matter for:
- **Regulatory reporting**: CTR, SAR filings must align to business days
- **Interest posting**: Often capitalized at month-end or period-end
- **Statement cycles**: Monthly/quarterly statement generation
- **Batch reconciliation**: Ensuring sub-ledgers balance with GL
- **Backup and archival**: Point-in-time snapshots for recovery

Typical EOD sequence:
1. **Transaction cutoff** (no new transactions accepted for current day)
2. **Sub-ledger balancing** (verify all debits = credits)
3. **Interest calculation and posting**
4. **Fee assessment and posting**
5. **GL aggregation and posting**
6. **Regulatory report generation**
7. **Data archival and backup**
8. **SOD preparation** (open new business day)

---

## 4.2 Legacy Core Banking Platforms

### IBM z/OS Mainframe Systems

The majority of the world's largest banks still run on **IBM z/OS mainframes**:
- **JP Morgan Chase**: Multiple mainframe instances processing billions of transactions daily
- **Bank of America**: Over 10,000 MIPS (Million Instructions Per Second) of mainframe capacity
- **Wells Fargo**: z/OS mainframes handling core deposit and loan systems

Mainframe advantages:
- **Proven reliability**: 99.999% uptime, decades of operational stability
- **Transaction throughput**: Handling millions of transactions per hour
- **Data integrity**: Hardware-enforced transaction isolation
- **Security**: Built-in encryption, MFA, audit trails at the silicon level

Mainframe challenges:
- **Talent scarcity**: COBOL programmers retiring, limited new talent
- **Cost structure**: High MIPS charges, specialized skills premium
- **Integration complexity**: Bridging mainframe and cloud-native systems
- **Development velocity**: Slower release cycles, extensive testing requirements

### Major Legacy Platforms

#### FIS Profile
- **Deployment**: Primarily on-premises, z/OS mainframe
- **Market**: Mid-to-large banks ($5B+ in assets)
- **Architecture**: Monolithic COBOL codebase, batch-oriented
- **Transaction Model**: Batch posting with intraday memo posting
- **Integration**: Proprietary APIs, file-based batch interfaces
- **Typical Clients**: Regions Financial, First Horizon

#### Fiserv DNA
- **Deployment**: On-premises or hosted, distributed systems (Unix/Linux)
- **Market**: Community banks, credit unions ($500M-$50B assets)
- **Architecture**: Modular but tightly coupled, mixed COBOL/Java
- **Transaction Model**: Real-time posting with nightly batch reconciliation
- **Integration**: RESTful APIs (newer versions), MQ Series, file-based
- **Typical Clients**: Over 200 community banks

#### Fiserv Signature
- **Deployment**: On-premises, IBM i (AS/400) platform
- **Market**: Credit unions ($100M-$10B assets)
- **Architecture**: RPG/COBOL codebase, parameter-driven product config
- **Transaction Model**: Real-time core with EOD processing
- **Integration**: CU*BASE messaging, file-based interfaces
- **Typical Clients**: 700+ credit unions

#### Fiserv Precision
- **Deployment**: On-premises, Unix-based
- **Market**: Large credit unions ($1B+ assets)
- **Architecture**: C++/Java hybrid, modular design
- **Transaction Model**: Real-time transaction processing
- **Integration**: XML/SOAP APIs, MQ Series
- **Typical Clients**: Navy Federal Credit Union, State Employees' Credit Union

#### Fiserv Premier
- **Deployment**: On-premises, Unix/Linux
- **Market**: Community banks ($200M-$5B assets)
- **Architecture**: PowerBuilder front-end, C backend
- **Transaction Model**: Real-time with nightly batch processing
- **Integration**: Proprietary APIs, flat-file interfaces
- **Typical Clients**: 1,200+ community banks

#### Jack Henry SilverLake
- **Deployment**: On-premises, IBM i platform
- **Market**: Community banks ($500M-$20B assets)
- **Architecture**: RPG codebase, highly parameter-driven
- **Transaction Model**: Real-time processing with EOD cycles
- **Integration**: XML APIs, jXchange integration framework
- **Typical Clients**: Bankers Bank, INTRUST Bank

#### Jack Henry CIF 20-20
- **Deployment**: On-premises, IBM i platform
- **Market**: Credit unions ($100M-$5B assets)
- **Architecture**: RPG/COBOL, integrated customer information file
- **Transaction Model**: Real-time posting with batch interest/fees
- **Integration**: jXchange APIs, Symitar interface
- **Typical Clients**: 800+ credit unions

#### Temenos T24 (Transact)
- **Deployment**: On-premises, private cloud, or hosted
- **Market**: Global banks, emerging markets, Islamic banking
- **Architecture**: jBASE (Pick-based) or Java, highly parameterized
- **Transaction Model**: Real-time, event-driven (newer versions)
- **Integration**: REST APIs, SOAP, ISO 20022 messaging
- **Typical Clients**: Standard Chartered, Barclays Africa, 1,000+ banks globally

#### Finastra Fusion Equation
- **Deployment**: On-premises or hosted, Windows/.NET
- **Market**: Mid-sized banks ($1B-$50B assets)
- **Architecture**: .NET/SQL Server, component-based
- **Transaction Model**: Real-time with configurable batch cycles
- **Integration**: REST APIs, WCF services, file-based
- **Typical Clients**: Aldermore Bank, Metro Bank UK

### COBOL Codebase Reality

The global financial system runs on an estimated **220 billion lines of COBOL code**:
- **43% of banking systems** are written in COBOL (Reuters, 2022)
- **95% of ATM transactions** touch COBOL systems
- **80% of in-person financial transactions** use COBOL
- **JP Morgan processes $10 trillion daily** through COBOL systems

Example legacy COBOL transaction posting routine:
```cobol
PROCESS-DEPOSIT-TRANSACTION.
    MOVE TRAN-AMOUNT TO WS-DEBIT-AMOUNT.
    MOVE ACCT-NUMBER TO WS-GL-ACCOUNT.
    PERFORM POST-DEBIT-ENTRY.
    MOVE TRAN-AMOUNT TO WS-CREDIT-AMOUNT.
    MOVE CUST-ACCT-NUMBER TO WS-SUBLEDGER-ACCOUNT.
    PERFORM POST-CREDIT-ENTRY.
    IF WS-DEBIT-TOTAL NOT EQUAL WS-CREDIT-TOTAL
        MOVE 'UNBALANCED ENTRY' TO ERROR-MESSAGE
        PERFORM ROLLBACK-TRANSACTION
        GO TO PROCESS-EXIT
    END-IF.
    PERFORM COMMIT-TRANSACTION.
PROCESS-EXIT.
    EXIT.
```

### Why Legacy Persists

1. **Risk Aversion**: "If it ain't broke, don't fix it" mentality
2. **Regulatory Complexity**: Decades of compliance logic embedded in code
3. **Integration Sprawl**: 100-500 integrated systems in large banks
4. **Data Migration Risk**: Billions of historical transactions, account records
5. **Business Continuity**: Cannot afford even hours of downtime
6. **Cost vs. Benefit**: $500M+ migration projects with unclear ROI
7. **Talent Retention**: Existing COBOL teams maintain institutional knowledge

### Typical Legacy Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CHANNEL LAYER                               │
│  ATM Network  │  Branch Teller  │  Call Center  │  Internet Banking │
└────────┬────────────────┬────────────────┬──────────────┬───────────┘
         │                │                │              │
         │          ┌─────▼────────────────▼──────────────▼──────┐
         │          │      MIDDLEWARE / ESB (IBM MQ)             │
         │          │  - Message transformation                  │
         │          │  - Protocol bridging (3270 → REST)         │
         │          │  - Transaction orchestration               │
         │          └─────────────┬──────────────────────────────┘
         │                        │
         │                        │ CICS Transactions / Batch Jobs
         │                        │
    ┌────▼────────────────────────▼─────────────────────────────────┐
    │           IBM z/OS MAINFRAME CORE BANKING SYSTEM              │
    │                                                                │
    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
    │  │   Deposit    │  │     Loan     │  │  Customer    │       │
    │  │   Processing │  │   Processing │  │  Information │       │
    │  │   (COBOL)    │  │   (COBOL)    │  │  File (COBOL)│       │
    │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
    │         │                  │                  │               │
    │         └──────────────────┼──────────────────┘               │
    │                            │                                  │
    │  ┌─────────────────────────▼────────────────────────┐        │
    │  │     VSAM / DB2 / IMS Database                     │        │
    │  │  - Account master files                           │        │
    │  │  - Transaction history                            │        │
    │  │  - Customer records                               │        │
    │  └───────────────────────────────────────────────────┘        │
    └────────────────────────────────────────────────────────────────┘
```

### Batch Windows and Processing

**Typical Legacy Bank Batch Schedule**:

```
Time      Activity                           System State
--------------------------------------------------------------
06:00     SOD Processing Begins              READ-ONLY MODE
06:00     Previous day final reconciliation
06:15     Open new business day
06:30     Online systems resume              READ-WRITE MODE
          (Tellers, ATMs, digital channels)
          
18:00     Peak transaction processing
          (After-work deposits, withdrawals)
          
22:00     EOD Cutoff                         CUTOVER BEGINS
22:00     Stop accepting new transactions
22:15     Complete in-flight transactions
22:30     Sub-ledger balancing               READ-ONLY MODE
23:00     Interest calculation (20M accounts)
23:45     Fee assessment and posting
00:30     GL posting and reconciliation
01:00     Regulatory report generation
02:00     Statement processing
03:00     Data backup and archival
04:00     Database reorganization
05:00     Pre-SOD validation
05:45     SOD readiness check
06:00     SOD Processing (next day)          CYCLE REPEATS
```

**Critical Batch Cutover Considerations**:
- **Extended cutover windows**: 8-10 hours for large banks
- **Timezone complexity**: Multi-region banks process multiple EODs
- **Month-end extended cycles**: Can take 12-14 hours for interest capitalization
- **Disaster recovery windows**: Must complete before backup window closes
- **Regulatory filing deadlines**: CTR filings due by midnight (transaction date + 1)

---

## 4.3 Modern Core Banking Platforms

Modern cores are **cloud-native, API-first, event-driven, and microservices-based**. They enable real-time processing, rapid product innovation, and seamless integration with fintech ecosystems.

### Leading Modern Core Platforms

#### Thought Machine - Vault Core

**Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                   API GATEWAY LAYER                         │
│  REST APIs  │  GraphQL  │  gRPC  │  Webhooks               │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│               VAULT CORE MICROSERVICES                      │
│                                                             │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Account  │  │Transaction│  │ Product  │  │ Balance  │ │
│  │ Service  │  │  Service  │  │ Catalog  │  │ Service  │ │
│  └────┬─────┘  └─────┬─────┘  └────┬─────┘  └────┬─────┘ │
│       │              │              │              │       │
│       └──────────────┼──────────────┼──────────────┘       │
│                      │              │                      │
│              ┌───────▼──────────────▼─────┐               │
│              │  EVENT STREAMING (Kafka)   │               │
│              └───────┬────────────────────┘               │
│                      │                                    │
│              ┌───────▼────────────────────┐               │
│              │  SMART CONTRACTS ENGINE    │               │
│              │  (Python-based DSL)        │               │
│              │  - Product logic           │               │
│              │  - Interest calculation    │               │
│              │  - Fee rules               │               │
│              │  - Workflow orchestration  │               │
│              └───────┬────────────────────┘               │
└──────────────────────┼──────────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │  PostgreSQL     │
              │  (Multi-tenant) │
              └─────────────────┘
```

**Key Features**:
- **Smart Contracts**: Product logic defined in Python-based DSL
- **Universal Product Engine**: Single engine handles deposits, loans, cards, investments
- **Real-time processing**: Sub-100ms transaction latency
- **Multi-currency native**: Support for 100+ currencies out of the box
- **Cloud-native**: Kubernetes orchestration, auto-scaling
- **Clients**: Lloyds Banking Group, Intesa Sanpaolo, Atom Bank, JPMorgan Chase (UK retail)

#### 10x Banking

**Architecture**:
- **Cloud**: AWS-native, serverless components
- **Ledger**: Event-sourced, immutable transaction log
- **Product Engine**: Configuration over code, no-code product builder
- **Integration**: GraphQL and REST APIs
- **Processing Model**: Fully real-time, no batch windows
- **Clients**: Westpac (Australia), OakNorth Bank, Tandem Bank

**Differentiators**:
- **SuperCore**: Banking and lending in one platform
- **Configurability**: Products defined via UI, no code deployment
- **Instant product launch**: New products live in hours, not months

#### Mambu

**Architecture**:
- **Cloud**: AWS, Azure, Google Cloud deployments
- **Database**: NoSQL (Cassandra) for scale
- **API**: REST and webhooks
- **Processing**: Real-time, event-driven
- **Composability**: Headless core, designed for fintech wrapping
- **Clients**: N26, OakNorth, Tandem, Revolut (lending)

**Ideal For**:
- **Neobanks**: Rapid launch, low CapEx
- **Lending-focused fintechs**: Strong loan origination and servicing
- **BaaS platforms**: Embedded finance use cases

#### Temenos Transact (T24 Cloud-Native)

**Architecture**:
- **Cloud**: Multi-cloud (AWS, Azure, GCP), SaaS model
- **Modernization**: Java-based, migrated from jBASE
- **API**: REST, ISO 20022 native
- **Processing**: Real-time with optional batch cycles
- **Product Catalog**: Extensive pre-built products (200+)
- **Clients**: Standard Chartered, Virgin Money, Metro Bank

**Strengths**:
- **Global reach**: Proven in 150+ countries
- **Regulatory coverage**: Pre-configured for major regulatory regimes
- **Islamic banking**: Shariah-compliant product templates

#### Finxact (Fiserv)

**Architecture**:
- **Cloud**: AWS-native, containerized
- **Database**: PostgreSQL, event-sourced ledger
- **API**: RESTful, GraphQL
- **Microservices**: 50+ independent services
- **Processing**: Real-time, event-driven
- **Product Engine**: Message-driven configuration

**Strategic Position**:
- **Fiserv's cloud play**: Modern alternative to Premier/Signature/DNA
- **Target market**: Mid-sized banks ($1B-$50B assets) seeking cloud migration
- **Integration**: Native integration with Fiserv's card processing, payments network

#### nCino Bank Operating System

**Architecture**:
- **Platform**: Built on Salesforce Financial Services Cloud
- **Focus**: Commercial banking, loan origination, relationship management
- **Integration**: Wraps existing cores, doesn't replace them
- **Processing**: Workflow orchestration, not core transaction processing
- **Clients**: Barclays, FirstBank, Peoples Bank

**Not a true core**: nCino is a **front-office system** that orchestrates lending workflows but relies on underlying cores for transaction processing.

### Comparison of Modern Core Banking Platforms

| Platform | Deployment | Architecture | Ledger Model | API Style | Best For |
|----------|-----------|--------------|--------------|-----------|----------|
| **Thought Machine Vault** | AWS, GCP, Azure | Microservices, K8s | Event-sourced, immutable | REST, gRPC, GraphQL | Large banks, complex products, global scale |
| **10x Banking** | AWS | Microservices, serverless | Event-sourced | GraphQL, REST | Mid-sized banks, rapid product innovation |
| **Mambu** | AWS, Azure, GCP | Microservices, NoSQL | Document-based | REST, webhooks | Neobanks, lending fintechs, BaaS |
| **Temenos Transact** | Multi-cloud, on-prem | Modular monolith → microservices | Relational + event | REST, ISO 20022 | Global banks, regulatory-heavy markets |
| **Finxact** | AWS | Microservices, containers | Event-sourced, PostgreSQL | REST, GraphQL | US community/regional banks |
| **nCino** | Salesforce cloud | Salesforce platform | Not a core ledger | Salesforce APIs | Commercial lending, CRM integration |

### Event-Driven Architecture in Modern Cores

**Event Sourcing Pattern**:
```
Transaction Request → Event Published → Multiple Consumers

Example: Customer deposits $1,000

1. POST /accounts/12345/transactions
   {
     "type": "deposit",
     "amount": 1000.00,
     "currency": "USD",
     "channel": "mobile_app"
   }

2. Event Published to Kafka:
   {
     "event_id": "evt_abc123",
     "event_type": "account.transaction.posted",
     "timestamp": "2026-05-16T14:32:11Z",
     "account_id": "12345",
     "transaction_id": "txn_xyz789",
     "amount": 1000.00,
     "balance_after": 5000.00
   }

3. Multiple Consumers React:
   - Balance Service: Updates available balance
   - Interest Service: Recalculates accrued interest
   - Analytics Service: Updates customer spending patterns
   - Fraud Service: Evaluates transaction risk
   - Notification Service: Sends push notification
   - Reporting Service: Updates real-time dashboards
   - GL Service: Posts to general ledger
```

**Benefits**:
- **Auditability**: Complete history of all state changes
- **Reproducibility**: Replay events to reconstruct state
- **Scalability**: Independent scaling of consumers
- **Resilience**: Consumers can catch up after downtime
- **Real-time analytics**: Stream processing on event log

### API-First Design

Modern cores expose **100% of functionality via APIs**:

```
Core Banking API Surface Area:

Accounts API:
  POST   /accounts                    # Open new account
  GET    /accounts/{id}               # Retrieve account details
  PATCH  /accounts/{id}               # Update account parameters
  DELETE /accounts/{id}               # Close account
  GET    /accounts/{id}/balance       # Get current balance
  GET    /accounts/{id}/transactions  # Transaction history

Transactions API:
  POST   /transactions                # Initiate transaction
  GET    /transactions/{id}           # Get transaction status
  POST   /transactions/batch          # Batch transaction processing
  POST   /transactions/{id}/reverse   # Reverse transaction

Products API:
  GET    /products                    # List available products
  POST   /products                    # Create new product
  GET    /products/{id}               # Product details
  PATCH  /products/{id}               # Update product parameters

Customers API:
  POST   /customers                   # Onboard customer
  GET    /customers/{id}              # Customer profile
  PATCH  /customers/{id}              # Update KYC data
  GET    /customers/{id}/accounts     # List customer accounts

Interest API:
  POST   /interest/calculate          # Calculate interest
  POST   /interest/post               # Post interest to accounts
  GET    /interest/accruals/{account} # Get accrued interest

Fees API:
  POST   /fees/assess                 # Assess fees
  GET    /fees/schedules              # Fee schedule configuration
  POST   /fees/waive                  # Waive specific fees
```

### Microservices Decomposition

**Monolithic Core** (Legacy):
```
┌─────────────────────────────────────┐
│                                     │
│   SINGLE CORE BANKING EXECUTABLE    │
│                                     │
│  - Accounts                         │
│  - Transactions                     │
│  - Customers                        │
│  - Products                         │
│  - Interest                         │
│  - Fees                             │
│  - GL                               │
│  - Reporting                        │
│                                     │
│  (All components tightly coupled)   │
│  (Single deployment unit)           │
│  (Shared database)                  │
└─────────────────────────────────────┘
```

**Microservices Core** (Modern):
```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ Account  │  │  Trans.  │  │ Customer │  │ Product  │
│ Service  │  │ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │             │
┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
│ Account  │  │  Trans.  │  │ Customer │  │ Product  │
│ Database │  │ Database │  │ Database │  │ Database │
└──────────┘  └──────────┘  └──────────┘  └──────────┘

┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ Interest │  │   Fee    │  │    GL    │  │ Reporting│
│ Service  │  │ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │             │
┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
│ Interest │  │   Fee    │  │    GL    │  │ Reporting│
│ Database │  │ Database │  │ Database │  │ Database │
└──────────┘  └──────────┘  └──────────┘  └──────────┘

        All communicate via Event Streaming (Kafka)
```

**Benefits**:
- **Independent deployment**: Deploy Account Service without touching Transaction Service
- **Technology heterogeneity**: Use PostgreSQL for accounts, Cassandra for transactions
- **Team autonomy**: Separate teams own separate services
- **Fault isolation**: Failure in Reporting doesn't affect core transaction processing
- **Selective scaling**: Scale Transaction Service 10x without scaling others

### Headless Core Banking

**Headless core** = Core provides ledger and transaction processing but NO user interface. All UX is built separately.

```
┌─────────────────────────────────────────────────────────────┐
│               CUSTOM DIGITAL EXPERIENCES                    │
│                                                             │
│  Mobile App  │  Web Banking  │  Chatbot  │  Voice Banking  │
│  (React Native)  (React)      (Dialogflow)  (Alexa Skill)  │
└──────────────────────┬──────────────────────────────────────┘
                       │ REST APIs / GraphQL
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              HEADLESS CORE BANKING                          │
│                                                             │
│  Accounts  │  Transactions  │  Balances  │  Interest  │Fees│
│                                                             │
│  (No UI, pure API-driven transaction processing)           │
└─────────────────────────────────────────────────────────────┘
```

**Advantages**:
- **Differentiated UX**: Build unique customer experiences
- **Multi-brand**: One core, multiple front-end brands
- **Channel flexibility**: Add voice, AR/VR, wearables without core changes
- **Faster innovation**: Front-end teams move independently

**Challenges**:
- **Build complexity**: Must build ALL UX from scratch
- **Feature parity**: Ensuring consistent functionality across channels
- **Testing burden**: Testing all permutations of front-end + core

---

## 4.4 Core Banking Migration Strategies

Migrating core banking systems is **high-risk, high-cost, and multi-year**. Successful migrations require meticulous planning, phased execution, and robust rollback strategies.

### Migration Approaches

#### 1. Big Bang Migration

**Definition**: Switch off old core Friday night, switch on new core Monday morning.

```
Friday EOD              Weekend                Monday SOD
    │                      │                       │
    ▼                      ▼                       ▼
┌────────┐            ┌──────────┐            ┌────────┐
│ Legacy │  ────────▶ │ Data     │  ────────▶ │  New   │
│  Core  │  (cutover) │ Migration│  (go-live) │  Core  │
└────────┘            └──────────┘            └────────┘

All customers, all accounts, all products migrate simultaneously
```

**Pros**:
- **Fastest**: Shortest dual-run period
- **Simplest conceptually**: One cutover event
- **Cost-effective**: No prolonged parallel operations

**Cons**:
- **Massive risk**: If migration fails, entire bank is offline
- **No rollback**: Cannot revert after Monday SOD
- **All-or-nothing testing**: Limited production validation opportunity
- **Regulatory nervousness**: Regulators may block high-risk big bang

**Example**: **TSB IT Migration Disaster (2018)**
- Big bang migration from Lloyds Banking Group platform to Sabadell platform
- 1.9 million customers locked out of accounts
- Took 4 weeks to fully restore service
- Cost: £330 million, CEO resignation, regulatory investigation

**When to Use**: Only for small institutions (<$500M assets) with simple product suites and robust rollback plans.

#### 2. Strangler Fig Pattern

**Definition**: Gradually replace legacy core by routing new functionality to modern core, "strangling" the legacy system over time.

```
Phase 1: Both cores operational, legacy primary
┌──────────┐
│ Channels │
└────┬─────┘
     │
     ├──────────▶ 90% traffic ──────▶ ┌────────┐
     │                                 │ Legacy │
     │                                 │  Core  │
     │                                 └────────┘
     │
     └──────────▶ 10% traffic ──────▶ ┌────────┐
                 (new accounts only)   │  New   │
                                       │  Core  │
                                       └────────┘

Phase 2: Traffic shifts gradually
     ├──────────▶ 60% traffic ──────▶ Legacy Core
     └──────────▶ 40% traffic ──────▶ New Core

Phase 3: Legacy decomissioned
     └──────────▶ 100% traffic ─────▶ New Core
```

**Pros**:
- **Lower risk**: Gradual rollout limits blast radius
- **Real-world testing**: Production validation of new core
- **Rollback capability**: Can revert individual segments
- **Regulatory comfort**: Demonstrates controlled migration

**Cons**:
- **Prolonged dual-run**: 2-5 years of operating two cores
- **Expensive**: Licensing, infrastructure, and operational costs for both
- **Data synchronization**: Complex dual-write and reconciliation
- **Integration complexity**: All systems must talk to both cores

**When to Use**: Large institutions with complex products, risk-averse cultures, and regulatory scrutiny.

#### 3. Parallel Run

**Definition**: Run old and new cores simultaneously, processing every transaction in both, comparing results.

```
┌──────────┐
│ Channels │
└────┬─────┘
     │
     ├──────────────────────────────┐
     │                              │
     ▼                              ▼
┌────────┐                      ┌────────┐
│ Legacy │ ◄───────────────────▶│  New   │
│  Core  │  (Dual-write sync)   │  Core  │
│        │                      │        │
│ (Primary - used for customer │ (Shadow - validation only) │
│  balances and reporting)     │                            │
└────────┘                      └────────┘
     │                              │
     └──────────┬───────────────────┘
                ▼
         ┌─────────────┐
         │ Reconciliation │
         │ Engine         │
         │ (Compare results) │
         └─────────────┘
```

**Pros**:
- **Maximum validation**: Every transaction tested in production
- **Confidence building**: Prove new core parity before cutover
- **Defect detection**: Identify edge cases and bugs

**Cons**:
- **Highest cost**: Double processing, double infrastructure
- **Performance impact**: Synchronous dual-write increases latency
- **Reconciliation burden**: Millions of comparison records daily
- **Prolonged timeline**: Can run 12-18 months in parallel

**When to Use**: Highly regulated institutions, zero-tolerance for errors, ample budget.

### Progressive Migration Strategies

#### By Customer Segment
```
Phase 1: Internal employee accounts (100 accounts)
  - Lowest risk, sophisticated users, easy communication
  - Duration: 1-2 months

Phase 2: Pilot customer group (5,000 volunteer accounts)
  - Early adopters, willing to tolerate issues
  - Duration: 3-6 months

Phase 3: Low-complexity retail customers (100K accounts)
  - Simple DDA/savings, no loans, no overdraft
  - Duration: 6-12 months

Phase 4: Mass retail customers (1M accounts)
  - Full product suite, overdraft protection, linked accounts
  - Duration: 12-24 months

Phase 5: Small business customers (50K accounts)
  - Business checking, merchant services, ACH
  - Duration: 6-12 months

Phase 6: Commercial customers (5K accounts)
  - Complex credit facilities, treasury services, trade finance
  - Duration: 12-24 months
```

#### By Product Line
```
Phase 1: Demand Deposit Accounts (DDA)
  - Simplest product, highest volume
  - Establish transaction processing patterns

Phase 2: Savings Accounts
  - Add interest calculation complexity

Phase 3: Certificates of Deposit (CDs)
  - Term-based products, maturity logic

Phase 4: Consumer Loans (auto, personal)
  - Amortization schedules, payment processing

Phase 5: Credit Cards
  - Revolving credit, payment allocation rules

Phase 6: Mortgages
  - Complex interest calculation, escrow, servicing transfers

Phase 7: Commercial Loans
  - Multi-tranche, syndication, participation
```

### Data Migration Challenges

**Historical Transaction Data**:
- **Volume**: 10+ years of transactions = billions of records
- **Regulatory retention**: 7-10 year requirements for most transactions
- **Data format conversion**: Legacy field mappings to modern schemas
- **Performance**: ETL processes can take weeks for large datasets

**Account History Migration**:
```
Legacy Account Record:
  ACCT_NBR: 12345678 (8-digit numeric)
  ACCT_TYPE: 'DDA'
  CUST_ID: 987654 (6-digit numeric)
  OPEN_DT: 20150312 (YYYYMMDD)
  BAL: 000000123456 (implied 2 decimal places)
  STATUS: 'A' (Active)

Modern Account Record:
  account_id: uuid('550e8400-e29b-41d4-a716-446655440000')
  account_type: 'checking'
  customer_id: uuid('7c9e6679-7425-40de-944b-e07fc1f90ae7')
  opened_at: '2015-03-12T00:00:00Z' (ISO 8601)
  balance: { amount: 1234.56, currency: 'USD' }
  status: 'ACTIVE'
```

**Data Cleansing Requirements**:
- **Orphaned records**: Accounts without customers, transactions without accounts
- **Duplicate customers**: Same person with multiple CIF records
- **Inconsistent formats**: SSN stored as '123-45-6789', '123456789', '***-**-6789'
- **Invalid dates**: '00/00/0000', '99/99/9999' placeholders
- **Currency inconsistencies**: Implicit USD vs. explicit multi-currency

### Dual-Write Patterns and Reconciliation

**Dual-Write Architecture**:
```
┌─────────────┐
│   Channel   │
│  (Mobile)   │
└──────┬──────┘
       │
       │ POST /transactions
       │
       ▼
┌──────────────────────┐
│  Migration Router    │
│  (Decision logic:    │
│   which core owns    │
│   this account?)     │
└──────┬────────┬──────┘
       │        │
       │        │
   Legacy       │
   Account?     │
       │        │
       ▼        ▼
┌──────────┐ ┌──────────┐
│  Legacy  │ │   New    │
│   Core   │ │   Core   │
└────┬─────┘ └────┬─────┘
     │            │
     │            │
     └────┬───────┘
          │
          ▼
    ┌─────────────┐
    │ Sync Engine │
    │ (Bi-directional) │
    └─────────────┘
```

**Reconciliation Process**:
```
Daily Reconciliation (03:00 AM):

1. Extract balances from both cores
   - Legacy Core: SELECT SUM(balance) FROM accounts WHERE migrated = 0
   - New Core: SELECT SUM(balance) FROM accounts WHERE migration_source = 'legacy'

2. Compare balances
   - Total balances must match
   - Individual account balances must match
   - Transaction counts must match

3. Investigate discrepancies
   - Timing differences (transaction in-flight)
   - Rounding differences (decimal precision)
   - Data sync lag (delayed replication)
   - Bugs in sync logic

4. Generate reconciliation report
   - Accounts out of balance: 47
   - Total discrepancy: $1,234.56
   - Root causes: ...
   - Resolution: ...
```

### Testing Strategies

**Pre-Migration Testing**:
1. **Data migration dry runs** (10+ iterations)
2. **Functional testing** (5,000+ test cases)
3. **Performance testing** (simulate 3x peak load)
4. **Disaster recovery testing** (test rollback procedures)
5. **Cutover rehearsal** (full dress rehearsal, 5+ times)

**Post-Migration Testing**:
1. **Smoke tests** (critical paths working?)
2. **Balance reconciliation** (all accounts balanced?)
3. **Transaction validation** (sample transactions processed correctly?)
4. **Channel testing** (all channels operational?)
5. **Customer acceptance testing** (pilot users validate functionality)

**Regression Testing**:
- **10,000+ automated test cases** for large banks
- **Continuous execution** during migration phases
- **Performance benchmarks** (ensure new core meets SLAs)

### Risk Management During Migration

**Rollback Plan**:
```
Rollback Trigger Criteria:
- More than 5% of transactions failing
- Core system unavailable for > 30 minutes
- Data loss detected (any amount)
- Critical functionality unavailable (e.g., ATM withdrawals)
- Regulatory reporting failure

Rollback Procedure (4-hour window):
1. Stop routing traffic to new core (15 min)
2. Restore legacy core to primary (30 min)
3. Reverse-sync transactions from new core to legacy (2 hours)
4. Validate reconciliation (1 hour)
5. Resume normal operations (15 min)
```

**Communication Plan**:
- **Customers**: Email, SMS, in-app notifications (1 week before, 1 day before, day-of)
- **Employees**: Training sessions, desktop alerts, branch signage
- **Regulators**: Pre-migration briefing, real-time updates during cutover
- **Board**: Weekly status reports, go/no-go decision briefings
- **Media**: Press release (for large banks), social media monitoring

### Case Study: TSB IT Disaster (2018)

**Background**:
- TSB split from Lloyds Banking Group in 2013
- Continued using Lloyds' IT platform under transition agreement
- 2018: Big bang migration to Sabadell platform (parent company)

**Migration Execution**:
- **April 20, 2018**: Cutover begins (Friday night)
- **April 23, 2018**: Go-live (Monday morning)
- **Immediate failures**:
  - 1.9 million customers locked out of accounts
  - Balances showing incorrect amounts
  - Direct debits failing
  - Mobile app non-functional
  - Customers seeing other customers' account details (data breach)

**Root Causes**:
1. **Insufficient testing**: Only 3 full dress rehearsals (industry standard: 10+)
2. **Data migration errors**: Customer data not properly migrated
3. **Performance issues**: New platform couldn't handle load
4. **Lack of rollback plan**: No viable way to revert to Lloyds platform
5. **Inadequate third-party due diligence**: Sabis (vendor) platform unproven at scale

**Impact**:
- **4 weeks** to fully restore service
- **£330 million** in costs (compensation, remediation, lost revenue)
- **CEO and CTO resignation**
- **£48.6 million fine** from regulators (FCA and PRA)
- **Thousands of customers** left TSB

**Lessons Learned**:
1. **Never big bang for large institutions** (1.9M customers is too large)
2. **Rollback is mandatory** (must have viable fallback)
3. **Test at scale** (synthetic load testing is insufficient)
4. **Pilot with small cohorts** (validate in production incrementally)
5. **Third-party risk management** (vendor platform must be proven)

---

## 4.5 Digital Banking Channels

Digital channels (mobile, web, ATM, voice) are the primary customer touchpoints. Modern channel architecture emphasizes **omnichannel consistency**, **API-driven integration**, and **real-time responsiveness**.

### Omnichannel Architecture

**Omnichannel** = Consistent experience across all channels, with seamless hand-offs.

```
                     ┌──────────────────────┐
                     │   CUSTOMER JOURNEY   │
                     │                      │
                     │  Start on mobile     │
                     │  Continue on web     │
                     │  Complete in branch  │
                     └──────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
    ┌───▼────┐           ┌──────▼─────┐         ┌──────▼─────┐
    │ Mobile │           │    Web     │         │   Branch   │
    │  App   │           │  Banking   │         │  Teller    │
    └───┬────┘           └──────┬─────┘         └──────┬─────┘
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                │
                        ┌───────▼────────┐
                        │  OMNICHANNEL   │
                        │  ORCHESTRATION │
                        │     LAYER      │
                        │                │
                        │ - Session mgmt │
                        │ - State sync   │
                        │ - Workflow     │
                        └───────┬────────┘
                                │
                     ┌──────────┼──────────┐
                     │                     │
              ┌──────▼─────┐        ┌─────▼──────┐
              │ Core       │        │  CRM /     │
              │ Banking    │        │  Customer  │
              │ System     │        │  Data      │
              └────────────┘        └────────────┘
```

**Key Capabilities**:
- **Cross-channel state**: Start loan application on mobile, finish on web
- **Unified authentication**: Single sign-on across channels
- **Consistent data**: Balance shown on mobile = balance shown in branch
- **Contextual handoff**: Branch teller sees customer's in-app activity
- **Notification routing**: Alert sent to customer's preferred channel

### Mobile Banking Platform Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   MOBILE APP (iOS/Android)                  │
│                                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
│  │  Account   │  │  Payments  │  │  Transfer  │          │
│  │   View     │  │    (P2P)   │  │            │          │
│  └────────────┘  └────────────┘  └────────────┘          │
│                                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐          │
│  │   Deposit  │  │  Bill Pay  │  │   Alerts   │          │
│  │  (RDC)     │  │            │  │            │          │
│  └────────────┘  └────────────┘  └────────────┘          │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │ HTTPS / TLS 1.3
                       │ Certificate Pinning
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                  MOBILE API GATEWAY                         │
│                                                             │
│  - Authentication (OAuth 2.0, biometric)                   │
│  - Rate limiting (per user, per endpoint)                  │
│  - Device fingerprinting                                   │
│  - Fraud detection (behavioral analytics)                  │
│  - API versioning (/v1, /v2)                               │
│  - Request/response transformation                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌─────▼────┐  ┌─────▼────┐
   │  Core    │  │ Payments │  │  Zelle/  │
   │  Banking │  │  Hub     │  │  RTP     │
   └──────────┘  └──────────┘  └──────────┘
```

**Technology Stack** (Typical):
- **Frontend**: React Native or Flutter (cross-platform)
- **State Management**: Redux or MobX
- **Networking**: Axios or Fetch API
- **Authentication**: OAuth 2.0 PKCE, biometric (Touch ID/Face ID)
- **Security**: Certificate pinning, root detection, jailbreak detection
- **Analytics**: Firebase Analytics, Mixpanel
- **Crash Reporting**: Sentry, Crashlytics

**Key Features**:
- **Check deposit (RDC)**: Remote Deposit Capture via camera
- **P2P payments**: Zelle, Venmo integration
- **Bill pay**: Payee management, scheduled payments
- **Card controls**: Freeze/unfreeze, spending limits, merchant restrictions
- **Alerts**: Transaction alerts, balance alerts, fraud alerts
- **Geolocation**: ATM/branch finder

### Internet Banking Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                WEB BANKING (SPA - React/Angular)            │
│                                                             │
│  Dashboard  │  Transfers  │  Bill Pay  │  Statements  │   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │ HTTPS / TLS 1.3
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                     WEB API GATEWAY                         │
│                                                             │
│  - OAuth 2.0 / OIDC authentication                         │
│  - CSRF protection                                          │
│  - XSS prevention (Content Security Policy)                │
│  - Rate limiting                                            │
│  - WAF (Web Application Firewall)                          │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              BACKEND FOR FRONTEND (BFF)                     │
│                                                             │
│  - Aggregates data from multiple services                  │
│  - Transforms responses for web consumption                │
│  - Implements web-specific business logic                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌─────▼────┐  ┌─────▼────┐
   │  Core    │  │ Document │  │   CRM    │
   │  Banking │  │ Service  │  │          │
   └──────────┘  └──────────┘  └──────────┘
```

**Security Considerations**:
- **Multi-factor authentication**: SMS OTP, email OTP, authenticator app, hardware token
- **Session timeout**: 15-minute idle timeout (configurable)
- **IP whitelisting**: Optional for commercial customers
- **Transaction limits**: Daily/weekly limits, stepped-up auth for large transfers
- **Fraud monitoring**: Device fingerprinting, behavioral biometrics

### API Gateway Patterns for Channels

**1. Single Gateway for All Channels** (Simple):
```
Mobile App ──┐
             ├───▶ API Gateway ───▶ Core Banking
Web App ────┐
```

**2. Channel-Specific Gateways** (Recommended):
```
Mobile App ───▶ Mobile API Gateway ──┐
                                      ├───▶ Core Banking
Web App ──────▶ Web API Gateway ─────┤
                                      │
ATM ───────────▶ ATM Gateway ────────┘
```

**3. Backend for Frontend (BFF) Pattern**:
```
Mobile App ───▶ Mobile BFF ───┐
                               ├───▶ Aggregation Layer ───▶ Core + Services
Web App ──────▶ Web BFF ──────┘
```

**Why Channel-Specific Gateways?**:
- **Optimized responses**: Mobile needs compact JSON, web can handle verbose
- **Security policies**: Mobile uses biometric, web uses session cookies
- **Rate limits**: Different limits for different channels
- **Feature flags**: Enable features per channel (e.g., RDC only on mobile)

### Session Management and Authentication

**OAuth 2.0 Authorization Code Flow (with PKCE)**:
```
1. User clicks "Login" in mobile app

2. App generates code_verifier and code_challenge

3. App redirects to authorization server:
   https://auth.bank.com/authorize?
     response_type=code&
     client_id=mobile_app&
     redirect_uri=bankapp://callback&
     code_challenge=<hash>&
     code_challenge_method=S256&
     scope=accounts transactions

4. User authenticates (username/password + biometric)

5. Authorization server redirects back:
   bankapp://callback?code=abc123

6. App exchanges code for token:
   POST https://auth.bank.com/token
   {
     "grant_type": "authorization_code",
     "code": "abc123",
     "client_id": "mobile_app",
     "code_verifier": "<original_verifier>",
     "redirect_uri": "bankapp://callback"
   }

7. Receives access token + refresh token:
   {
     "access_token": "eyJhbGciOiJSUzI1NiIs...",
     "refresh_token": "d3f5a2b1...",
     "expires_in": 3600,
     "token_type": "Bearer"
   }

8. App makes API calls with access token:
   GET /accounts
   Authorization: Bearer eyJhbGciOiJSUzI1NiIs...

9. Token expires after 1 hour, app uses refresh token:
   POST /token
   {
     "grant_type": "refresh_token",
     "refresh_token": "d3f5a2b1..."
   }
```

**FIDO2 / WebAuthn for Passwordless Authentication**:
```
1. User enrolls device (one-time):
   - Server generates challenge
   - Device creates public/private key pair
   - Public key sent to server, private key stored in secure enclave
   - Biometric (fingerprint/face) linked to private key

2. User logs in:
   - Server generates challenge
   - Device signs challenge with private key (after biometric verification)
   - Server verifies signature with stored public key
   - Access granted
```

**Benefits**:
- **No password storage**: Server never sees password
- **Phishing-resistant**: Challenge tied to domain (can't be used on fake site)
- **Biometric convenience**: Face ID / Touch ID

### Push Notifications and Real-Time Updates

**Push Notification Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                    CORE BANKING SYSTEM                      │
│                                                             │
│  Transaction posted → Event published                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │ Kafka / Event Stream
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              NOTIFICATION SERVICE                           │
│                                                             │
│  - Listen to transaction events                            │
│  - Apply user notification preferences                     │
│  - Enrich with account details                             │
│  - Route to appropriate channel                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌─────▼────┐  ┌─────▼────┐
   │   FCM    │  │   APNS   │  │   SMS    │
   │(Android) │  │  (iOS)   │  │ Gateway  │
   └────┬─────┘  └─────┬────┘  └─────┬────┘
        │              │              │
        └──────┬───────┴──────┬───────┘
               │              │
          ┌────▼─────┐   ┌────▼─────┐
          │  Android │   │   iOS    │
          │  Device  │   │  Device  │
          └──────────┘   └──────────┘
```

**Notification Types**:
- **Transaction alerts**: "You spent $45.32 at Starbucks"
- **Balance alerts**: "Your balance is below $100"
- **Fraud alerts**: "Unusual activity detected. Was this you?"
- **Payment reminders**: "Your credit card payment is due in 3 days"
- **Marketing**: "New savings account with 4.5% APY"

**WebSocket for Real-Time Balance Updates**:
```
Client-side (Mobile App):

const ws = new WebSocket('wss://api.bank.com/realtime');

ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'subscribe',
    channel: 'account.balance',
    account_id: '12345'
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // { type: 'balance.updated', account_id: '12345', balance: 1234.56 }
  updateBalanceInUI(data.balance);
};

Server-side (Node.js):

wss.on('connection', (ws) => {
  ws.on('message', (message) => {
    const { type, channel, account_id } = JSON.parse(message);
    if (type === 'subscribe') {
      subscribeToAccountUpdates(account_id, (newBalance) => {
        ws.send(JSON.stringify({
          type: 'balance.updated',
          account_id,
          balance: newBalance
        }));
      });
    }
  });
});
```

**Server-Sent Events (SSE)** (Alternative to WebSocket):
```
Client-side:

const eventSource = new EventSource('https://api.bank.com/accounts/12345/events');

eventSource.addEventListener('balance', (event) => {
  const balance = JSON.parse(event.data);
  updateBalanceInUI(balance);
});

Server-side (Express):

app.get('/accounts/:id/events', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  
  const accountId = req.params.id;
  const listener = (newBalance) => {
    res.write(`event: balance\n`);
    res.write(`data: ${JSON.stringify({ balance: newBalance })}\n\n`);
  };
  
  subscribeToAccountUpdates(accountId, listener);
});
```

---

## 4.6 Account and Transaction Processing

### Account Types and Structures

**Demand Deposit Account (DDA)**:
```
{
  "account_id": "12345678",
  "account_type": "checking",
  "customer_id": "CUST001",
  "product_code": "PREM_CHK",
  "status": "ACTIVE",
  "opened_date": "2020-01-15",
  "balances": {
    "current": 2500.00,
    "available": 2300.00,  // current - holds
    "ledger": 2500.00
  },
  "overdraft_protection": {
    "enabled": true,
    "source_account": "87654321",  // savings account
    "limit": 1000.00
  },
  "interest": {
    "rate": 0.01,  // 0.01% APY
    "accrual_method": "daily_balance",
    "last_posted": "2026-04-30"
  }
}
```

**Savings Account**:
```
{
  "account_id": "87654321",
  "account_type": "savings",
  "customer_id": "CUST001",
  "product_code": "HIGH_YIELD_SAV",
  "status": "ACTIVE",
  "opened_date": "2020-01-15",
  "balances": {
    "current": 10000.00,
    "available": 10000.00
  },
  "interest": {
    "rate": 4.50,  // 4.50% APY
    "accrual_method": "daily_balance",
    "compounding": "monthly",
    "last_posted": "2026-04-30"
  },
  "withdrawal_limits": {
    "regulation_d_limit": 6,  // per month (pre-2020)
    "current_month_withdrawals": 2
  }
}
```

**Certificate of Deposit (CD)**:
```
{
  "account_id": "11223344",
  "account_type": "cd",
  "customer_id": "CUST001",
  "product_code": "12M_CD",
  "status": "ACTIVE",
  "opened_date": "2025-05-16",
  "maturity_date": "2026-05-16",
  "term_months": 12,
  "balances": {
    "principal": 50000.00,
    "accrued_interest": 1245.32,
    "maturity_value": 51245.32
  },
  "interest": {
    "rate": 2.50,  // 2.50% APY
    "accrual_method": "daily_balance",
    "compounding": "monthly",
    "payment_at_maturity": true
  },
  "early_withdrawal_penalty": {
    "enabled": true,
    "penalty": "90_days_interest"
  }
}
```

**Consumer Loan** (Auto/Personal):
```
{
  "account_id": "99887766",
  "account_type": "installment_loan",
  "customer_id": "CUST001",
  "product_code": "AUTO_LOAN",
  "status": "ACTIVE",
  "originated_date": "2024-01-10",
  "maturity_date": "2029-01-10",
  "term_months": 60,
  "loan_details": {
    "original_principal": 30000.00,
    "current_principal": 24523.45,
    "interest_rate": 5.99,  // 5.99% APR
    "payment_amount": 579.98,
    "payment_frequency": "monthly",
    "next_payment_date": "2026-06-10"
  },
  "amortization": {
    "method": "equal_payment",
    "day_count": "ACT/365"
  },
  "collateral": {
    "type": "vehicle",
    "make": "Toyota",
    "model": "Camry",
    "year": 2024,
    "vin": "1HGBH41JXMN109186"
  }
}
```

**Mortgage**:
```
{
  "account_id": "55667788",
  "account_type": "mortgage",
  "customer_id": "CUST001",
  "product_code": "30Y_FIXED",
  "status": "ACTIVE",
  "originated_date": "2022-03-15",
  "maturity_date": "2052-03-15",
  "term_months": 360,
  "loan_details": {
    "original_principal": 400000.00,
    "current_principal": 385234.12,
    "interest_rate": 3.25,  // 3.25% APR
    "payment_amount": 1740.83,  // P&I only
    "total_payment": 2240.83,   // P&I + escrow
    "payment_frequency": "monthly",
    "next_payment_date": "2026-06-01"
  },
  "escrow": {
    "enabled": true,
    "balance": 3200.00,
    "property_tax": 350.00,  // monthly
    "homeowners_insurance": 150.00  // monthly
  },
  "collateral": {
    "type": "real_estate",
    "address": "123 Main St, Anytown, ST 12345",
    "appraised_value": 450000.00,
    "ltv": 85.61  // loan-to-value ratio
  }
}
```

### Transaction Posting and Memo Posting

**Posting States**:

1. **Pending (Memo Post)**: Transaction authorized but not yet settled
   - Reduces available balance
   - Does NOT reduce ledger balance
   - Displayed as "pending" in customer view

2. **Posted (Hard Post)**: Transaction settled
   - Reduces ledger balance
   - Removes from pending
   - Final and immutable (requires reversal to undo)

**Example**:
```
Account Balance: $1,000.00

Customer swipes debit card for $50.00 at gas station:

Step 1: Authorization (memo post)
  Current Balance:   $1,000.00 (unchanged)
  Holds:             $50.00    (new hold)
  Available Balance: $950.00   ($1,000 - $50)

Step 2: Settlement (1-2 days later, hard post)
  Current Balance:   $950.00   (reduced by $50)
  Holds:             $0.00     (hold released)
  Available Balance: $950.00   ($950 - $0)
```

**Memo Posting Database Schema**:
```sql
-- Pending transactions (memo postings)
CREATE TABLE pending_transactions (
    transaction_id UUID PRIMARY KEY,
    account_id VARCHAR(50) NOT NULL,
    transaction_type VARCHAR(20),
    amount DECIMAL(18, 2),
    hold_amount DECIMAL(18, 2),
    merchant_name VARCHAR(200),
    merchant_id VARCHAR(50),
    authorization_code VARCHAR(20),
    card_last_four VARCHAR(4),
    transaction_date TIMESTAMP,
    settlement_date DATE,  -- expected settlement
    status VARCHAR(20),  -- PENDING, SETTLED, REVERSED
    FOREIGN KEY (account_id) REFERENCES accounts(account_id)
);

-- Posted transactions (hard posts)
CREATE TABLE posted_transactions (
    transaction_id UUID PRIMARY KEY,
    account_id VARCHAR(50) NOT NULL,
    transaction_type VARCHAR(20),
    debit_amount DECIMAL(18, 2),
    credit_amount DECIMAL(18, 2),
    balance_after DECIMAL(18, 2),
    transaction_date TIMESTAMP,
    posting_date TIMESTAMP,
    description VARCHAR(500),
    reference_number VARCHAR(50),
    trace_number VARCHAR(50),
    is_reversed BOOLEAN DEFAULT FALSE,
    reversal_transaction_id UUID,
    FOREIGN KEY (account_id) REFERENCES accounts(account_id)
);
```

### Hold Management

**Hold Types**:

1. **Administrative Hold**: Bank-initiated, prevents withdrawals
   - Fraud investigation
   - Legal hold (court order, IRS levy)
   - Account review (suspicious activity)

2. **Debit Card Hold**: Merchant authorization
   - Pre-authorization (gas station, hotel)
   - Typical duration: 1-7 days

3. **Check Hold**: Regulation CC compliance
   - First $225 available next day
   - Remainder held 2-7 business days (depending on check type)
   - Longer holds for new accounts, large checks, re-deposited checks

4. **ACH Hold**: Electronic payment pending
   - Typical duration: 1-3 business days

**Hold Processing Logic**:
```python
def apply_hold(account_id, hold_type, amount, reason, expiration_date):
    """
    Apply a hold to an account, reducing available balance.
    """
    account = get_account(account_id)
    
    # Create hold record
    hold = {
        'hold_id': generate_uuid(),
        'account_id': account_id,
        'hold_type': hold_type,
        'amount': amount,
        'reason': reason,
        'applied_date': now(),
        'expiration_date': expiration_date,
        'status': 'ACTIVE'
    }
    
    # Insert hold
    db.insert('holds', hold)
    
    # Update available balance
    account['balances']['available'] -= amount
    db.update('accounts', account_id, account)
    
    # Log event
    log_event('hold_applied', account_id, hold)
    
    return hold['hold_id']

def release_hold(hold_id):
    """
    Release a hold, restoring available balance.
    """
    hold = db.get('holds', hold_id)
    account = get_account(hold['account_id'])
    
    # Update hold status
    hold['status'] = 'RELEASED'
    hold['released_date'] = now()
    db.update('holds', hold_id, hold)
    
    # Restore available balance
    account['balances']['available'] += hold['amount']
    db.update('accounts', hold['account_id'], account)
    
    # Log event
    log_event('hold_released', hold['account_id'], hold)
```

### Interest Calculation Methods

**Simple Interest**:
```
Interest = Principal × Rate × Time

Example:
Principal: $10,000
Rate: 5% per annum
Time: 1 year
Interest = $10,000 × 0.05 × 1 = $500
```

**Compound Interest**:
```
A = P(1 + r/n)^(nt)

Where:
A = final amount
P = principal
r = annual interest rate (decimal)
n = number of times interest compounds per year
t = time in years

Example:
Principal: $10,000
Rate: 5% per annum
Compounding: monthly (n = 12)
Time: 1 year
A = $10,000(1 + 0.05/12)^(12×1) = $10,511.62
Interest earned = $511.62
```

**Daily Balance Method** (Most common for savings/checking):
```
Daily Interest = Balance × (Rate / Days in Year)

Example:
Balance: $10,000
Rate: 5% APY
Days in year: 365

Daily interest = $10,000 × (0.05 / 365) = $1.37 per day

Month interest (30 days) = $1.37 × 30 = $41.10
Annual interest = $1.37 × 365 = $500.00
```

**Average Daily Balance Method** (Credit cards):
```
Average Daily Balance = Sum of daily balances / Days in period

Example (30-day billing cycle):
Days 1-10: Balance $1,000 → $1,000 × 10 = $10,000
Days 11-20: Balance $1,500 → $1,500 × 10 = $15,000
Days 21-30: Balance $800 → $800 × 10 = $8,000

Sum = $33,000
Average Daily Balance = $33,000 / 30 = $1,100

Interest (18% APR) = $1,100 × (0.18 / 365) × 30 = $16.27
```

### Day Count Conventions

**ACT/360** (Actual/360):
- **Numerator**: Actual days elapsed
- **Denominator**: 360-day year
- **Used for**: Commercial loans, money market instruments
- **Effect**: Slightly higher effective rate

```
Example:
Principal: $100,000
Rate: 6% per annum
Period: March 1 - March 31 (31 days)

Interest = $100,000 × 0.06 × (31/360) = $516.67
```

**ACT/365** (Actual/365):
- **Numerator**: Actual days elapsed
- **Denominator**: 365-day year
- **Used for**: Consumer loans, mortgages (some jurisdictions)

```
Interest = $100,000 × 0.06 × (31/365) = $510.14
```

**30/360** (30/360 ISDA):
- **Numerator**: Assumes 30 days per month
- **Denominator**: 360-day year
- **Used for**: Corporate bonds, mortgages (some jurisdictions)

```
Period: March 1 - March 31
Calculated as: 30 days (regardless of actual 31)

Interest = $100,000 × 0.06 × (30/360) = $500.00
```

### Fee Engines and Billing

**Common Fee Types**:

1. **Monthly maintenance fee**: $15/month (waived if minimum balance maintained)
2. **Overdraft fee**: $35 per occurrence
3. **NSF (Non-Sufficient Funds) fee**: $35 per occurrence
4. **ATM fee**: $3.00 (out-of-network ATM)
5. **Wire transfer fee**: $25 (outgoing domestic), $45 (international)
6. **Stop payment fee**: $30
7. **Paper statement fee**: $5/month

**Fee Assessment Logic**:
```python
def assess_monthly_fees(account_id, cycle_date):
    """
    Assess monthly fees based on account activity and balances.
    """
    account = get_account(account_id)
    product = get_product(account['product_code'])
    fees_assessed = []
    
    # Monthly maintenance fee
    if product['monthly_fee'] > 0:
        # Check waiver conditions
        waived = False
        
        if 'min_balance_waiver' in product:
            avg_balance = calculate_average_balance(account_id, cycle_date)
            if avg_balance >= product['min_balance_waiver']:
                waived = True
        
        if 'direct_deposit_waiver' in product:
            if has_direct_deposit_this_cycle(account_id, cycle_date):
                waived = True
        
        if not waived:
            fee_txn = post_transaction(
                account_id=account_id,
                transaction_type='FEE',
                amount=product['monthly_fee'],
                description='Monthly maintenance fee',
                posting_date=cycle_date
            )
            fees_assessed.append(fee_txn)
    
    # Paper statement fee
    if account['statement_delivery'] == 'PAPER':
        if product['paper_statement_fee'] > 0:
            fee_txn = post_transaction(
                account_id=account_id,
                transaction_type='FEE',
                amount=product['paper_statement_fee'],
                description='Paper statement fee',
                posting_date=cycle_date
            )
            fees_assessed.append(fee_txn)
    
    return fees_assessed

def assess_overdraft_fee(account_id, transaction_id):
    """
    Assess overdraft fee when account goes negative.
    """
    account = get_account(account_id)
    product = get_product(account['product_code'])
    
    if account['balances']['current'] < 0:
        # Check if already assessed fee today (max 1 per day)
        if not has_overdraft_fee_today(account_id):
            # Check overdraft fee limits (max 3 per month)
            monthly_od_fees = count_overdraft_fees_this_month(account_id)
            
            if monthly_od_fees < 3:
                fee_txn = post_transaction(
                    account_id=account_id,
                    transaction_type='FEE',
                    amount=product['overdraft_fee'],
                    description=f'Overdraft fee (transaction {transaction_id})',
                    posting_date=now()
                )
                return fee_txn
    
    return None
```

### Multi-Currency Account Handling

**Multi-Currency Account Structure**:
```json
{
  "account_id": "12345678",
  "account_type": "multi_currency",
  "customer_id": "CUST001",
  "base_currency": "USD",
  "currency_wallets": [
    {
      "currency": "USD",
      "balance": 10000.00
    },
    {
      "currency": "EUR",
      "balance": 5000.00
    },
    {
      "currency": "GBP",
      "balance": 3000.00
    }
  ],
  "fx_rates": {
    "EUR/USD": 1.0850,
    "GBP/USD": 1.2650
  },
  "equivalent_balance_usd": 19527.50
}
```

**Cross-Currency Transfer**:
```python
def transfer_cross_currency(
    from_account_id,
    to_account_id,
    from_currency,
    to_currency,
    from_amount
):
    """
    Transfer funds with currency conversion.
    """
    # Get current FX rate
    fx_rate = get_fx_rate(from_currency, to_currency)
    to_amount = from_amount * fx_rate
    
    # Apply FX spread (bank profit margin)
    fx_spread = 0.0050  # 50 basis points
    to_amount_after_spread = to_amount * (1 - fx_spread)
    
    # Debit source currency wallet
    post_transaction(
        account_id=from_account_id,
        transaction_type='FX_DEBIT',
        currency=from_currency,
        amount=from_amount,
        description=f'FX transfer to {to_currency}'
    )
    
    # Credit destination currency wallet
    post_transaction(
        account_id=to_account_id,
        transaction_type='FX_CREDIT',
        currency=to_currency,
        amount=to_amount_after_spread,
        description=f'FX transfer from {from_currency}'
    )
    
    # Log FX transaction
    log_fx_transaction(
        from_currency=from_currency,
        to_currency=to_currency,
        from_amount=from_amount,
        to_amount=to_amount_after_spread,
        fx_rate=fx_rate,
        fx_spread=fx_spread
    )
    
    return {
        'from_amount': from_amount,
        'from_currency': from_currency,
        'to_amount': to_amount_after_spread,
        'to_currency': to_currency,
        'fx_rate': fx_rate,
        'fx_spread': fx_spread
    }
```

---

## 4.7 Customer Information Systems

### CIF (Customer Information File) Architecture

The **Customer Information File (CIF)** is the authoritative source of customer demographic and KYC data.

**CIF Data Model**:
```
┌─────────────────────────────────────────────────────────────┐
│                     CUSTOMER (CIF)                          │
│                                                             │
│  customer_id (PK)                                          │
│  customer_type (INDIVIDUAL, BUSINESS, TRUST)               │
│  tax_id (SSN/EIN)                                          │
│  date_of_birth                                             │
│  citizenship                                               │
│  resident_status                                           │
│  kyc_status (VERIFIED, PENDING, EXPIRED)                   │
│  risk_rating (LOW, MEDIUM, HIGH)                           │
│  cip_verified (Customer Identification Program)           │
│  ofac_checked (Last OFAC screening date)                  │
└─────────────────────────────────────────────────────────────┘
       │
       │ 1:N
       ▼
┌─────────────────────────────────────────────────────────────┐
│                        ADDRESSES                            │
│                                                             │
│  address_id (PK)                                           │
│  customer_id (FK)                                          │
│  address_type (RESIDENTIAL, MAILING, BUSINESS)            │
│  street_1, street_2, city, state, postal_code             │
│  country                                                   │
│  is_primary (boolean)                                      │
│  verified_date                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    CONTACT METHODS                          │
│                                                             │
│  contact_id (PK)                                           │
│  customer_id (FK)                                          │
│  contact_type (PHONE, EMAIL)                               │
│  contact_value                                             │
│  is_primary (boolean)                                      │
│  verified (boolean)                                        │
│  opt_in_marketing (boolean)                                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    RELATIONSHIPS                            │
│                                                             │
│  relationship_id (PK)                                      │
│  customer_id_1 (FK)                                        │
│  customer_id_2 (FK)                                        │
│  relationship_type (SPOUSE, PARENT, BUSINESS_PARTNER)     │
└─────────────────────────────────────────────────────────────┘
```

### KYC Data Requirements

**Individual Customer KYC**:
- **Legal name** (first, middle, last, suffix)
- **Date of birth**
- **SSN** or ITIN (Individual Taxpayer Identification Number)
- **Citizenship** and resident status
- **Government-issued ID** (driver's license, passport)
- **Residential address** (cannot be PO Box)
- **Occupation** and employer
- **Source of funds** (salary, investments, inheritance, etc.)
- **Purpose of account** (personal banking, business, investment)

**Business Customer KYC**:
- **Legal business name** and DBA (Doing Business As)
- **EIN** (Employer Identification Number)
- **Business type** (corporation, LLC, partnership, sole proprietorship)
- **Incorporation state** and date
- **Business address**
- **Industry** (NAICS code)
- **Beneficial owners** (individuals owning 25%+ of entity)
- **Control person** (individual with significant control)
- **Business purpose** and expected activity

**Regulatory Requirements** (USA):
- **CIP (Customer Identification Program)**: Verify identity using government-issued ID
- **CDD (Customer Due Diligence)**: Understand customer activity and risk
- **EDD (Enhanced Due Diligence)**: For high-risk customers (PEPs, high-value accounts)
- **OFAC Screening**: Check against sanctioned entities list
- **Beneficial Ownership Rule**: Identify individuals owning 25%+ of legal entity customers

### Party-Account Relationship Models

**1. Single Ownership**:
```
Customer (John Doe) ───── owns 100% ────▶ Account (12345678)
```

**2. Joint Ownership**:
```
Customer A (John Doe) ─────┐
                           ├── own jointly ──▶ Account (12345678)
Customer B (Jane Doe) ─────┘

Joint account types:
- Joint Tenants with Rights of Survivorship (JTWROS): Most common
- Tenants in Common (TIC): Each owns specific percentage
- Tenants by Entirety: Only for married couples (some states)
```

**3. Trust Account**:
```
Customer (Trust Entity) ───── owns ────▶ Account (12345678)
     │
     ├─── Trustee: John Doe (authorized signer)
     ├─── Beneficiary: Jane Doe
     └─── Beneficiary: Jimmy Doe
```

**4. Power of Attorney (POA)**:
```
Customer (Elderly Parent) ───── owns ────▶ Account (12345678)
                                               │
                              Attorney-in-fact │
                              (can transact)   │
                                               │
                            Customer (Adult Child)
```

**5. Business Account**:
```
Customer (Acme Corp LLC) ───── owns ────▶ Account (87654321)
     │
     ├─── Authorized Signer: CEO (John Doe)
     ├─── Authorized Signer: CFO (Jane Smith)
     └─── Beneficial Owner: John Doe (100%)
```

**Database Schema**:
```sql
CREATE TABLE party_account_relationships (
    relationship_id UUID PRIMARY KEY,
    party_id VARCHAR(50) NOT NULL,  -- customer_id
    account_id VARCHAR(50) NOT NULL,
    relationship_type VARCHAR(50) NOT NULL,
    -- OWNER, JOINT_OWNER, TRUSTEE, BENEFICIARY, AUTHORIZED_SIGNER, POA
    ownership_percentage DECIMAL(5, 2),  -- for TIC accounts
    authority_level VARCHAR(20),  -- FULL, LIMITED, VIEW_ONLY
    effective_date DATE NOT NULL,
    expiration_date DATE,  -- for POA with expiration
    status VARCHAR(20),  -- ACTIVE, INACTIVE, SUSPENDED
    FOREIGN KEY (party_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id)
);
```

### Customer 360 View Architecture

**Customer 360** = Unified view of all customer data across all systems.

```
┌─────────────────────────────────────────────────────────────┐
│              CUSTOMER 360 DASHBOARD (UI)                    │
│                                                             │
│  Customer Profile │ Accounts │ Transactions │ Interactions │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│          CUSTOMER 360 AGGREGATION LAYER                     │
│                                                             │
│  - Aggregates data from multiple sources                   │
│  - Caches frequently accessed data                         │
│  - Provides unified API                                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬───────────────┐
        │              │              │               │
   ┌────▼─────┐  ┌─────▼────┐  ┌─────▼────┐  ┌──────▼─────┐
   │  Core    │  │   CRM    │  │  Card    │  │  Lending   │
   │ Banking  │  │ (Customer│  │ Platform │  │  Platform  │
   │          │  │ Service) │  │          │  │            │
   └──────────┘  └──────────┘  └──────────┘  └────────────┘
```

**Customer 360 Data Elements**:
- **Demographics**: Name, DOB, address, contact info
- **Accounts**: All deposit, loan, card, investment accounts
- **Transactions**: Recent activity across all accounts
- **Service interactions**: Call center, chat, branch visits
- **Products owned**: Current products and usage patterns
- **Marketing campaigns**: Campaigns received, responses, conversions
- **Credit profile**: Credit score, utilization, payment history
- **Profitability**: Lifetime value, revenue, costs
- **Risk indicators**: Fraud alerts, credit risk, AML flags
- **Next best action**: AI-driven recommendations for cross-sell/upsell

### Master Data Management (MDM) for Banking

**MDM** ensures a single, authoritative source of customer data across all systems.

**MDM Architecture**:
```
┌─────────────────────────────────────────────────────────────┐
│                    MDM HUB (MASTER)                         │
│                                                             │
│  Golden Record: Customer Master Data                       │
│  - Deduplication logic                                     │
│  - Data quality rules                                      │
│  - Matching algorithms                                     │
│  - Survivorship rules (which source wins)                 │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬───────────────┐
        │ Synchronization              │               │
        │ (bi-directional)             │               │
        ▼              ▼              ▼               ▼
   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │  Core   │   │   CRM   │   │  Card   │   │ Lending │
   │ Banking │   │         │   │ System  │   │ System  │
   └─────────┘   └─────────┘   └─────────┘   └─────────┘
```

**MDM Challenges in Banking**:
1. **Multiple systems of record**: Core, CRM, loan servicing all have customer data
2. **Data quality**: Inconsistent formats, missing data, duplicates
3. **Real-time sync**: Changes must propagate to all systems quickly
4. **Regulatory requirements**: Data lineage, audit trails
5. **Merger/acquisition integration**: Combining customer bases from acquired institutions

**MDM Vendors**:
- **Informatica MDM**
- **Oracle Customer Hub**
- **IBM InfoSphere MDM**
- **SAP Master Data Governance**
- **Reltio MDM**

---

## 4.8 Integration Patterns in Banking

### Message Queues (IBM MQ / IBM MQ Series)

**IBM MQ** (formerly MQSeries/WebSphere MQ) is the dominant messaging middleware in banking.

**Architecture**:
```
┌──────────────┐                        ┌──────────────┐
│  Channel     │                        │  Core        │
│  Application │                        │  Banking     │
└──────┬───────┘                        └──────▲───────┘
       │                                       │
       │ PUT message                           │ GET message
       │                                       │
       ▼                                       │
┌─────────────────────────────────────────────┴────────┐
│              IBM MQ QUEUE MANAGER                    │
│                                                      │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐   │
│  │  QUEUE 1   │  │  QUEUE 2   │  │  QUEUE 3   │   │
│  │ (Deposits) │  │(Transfers) │  │ (Payments) │   │
│  └────────────┘  └────────────┘  └────────────┘   │
└──────────────────────────────────────────────────────┘
```

**Message Structure** (Financial Transaction):
```xml
<?xml version="1.0"?>
<Transaction>
  <Header>
    <MessageID>MSG-20260516-001234</MessageID>
    <Timestamp>2026-05-16T14:32:11Z</Timestamp>
    <SourceSystem>MOBILE_APP</SourceSystem>
    <DestinationSystem>CORE_BANKING</DestinationSystem>
  </Header>
  <Body>
    <TransactionType>TRANSFER</TransactionType>
    <FromAccount>12345678</FromAccount>
    <ToAccount>87654321</ToAccount>
    <Amount>500.00</Amount>
    <Currency>USD</Currency>
    <Description>Transfer to savings</Description>
  </Body>
</Transaction>
```

**IBM MQ Key Concepts**:
- **Queue Manager**: Manages queues and message flow
- **Queues**: Named message stores (point-to-point)
- **Topics**: Named subjects for publish/subscribe
- **Channels**: Communication paths between queue managers
- **Transactions**: 2-phase commit support for atomicity
- **Persistence**: Messages survive queue manager restarts

**Use Cases in Banking**:
- **Transaction routing**: Channel → Core integration
- **Batch file processing**: Nightly file-based workflows
- **System of record updates**: Propagating customer data changes
- **Regulatory reporting**: Sending transaction data to reporting systems

### ESB (Enterprise Service Bus) Patterns

**Traditional ESB Architecture**:
```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  Mobile  │  │   Web    │  │   ATM    │  │  Branch  │
│   App    │  │ Banking  │  │ Network  │  │  Teller  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │              │              │
     └─────────────┼──────────────┼──────────────┘
                   │              │
              ┌────▼──────────────▼────┐
              │                        │
              │    ENTERPRISE          │
              │    SERVICE BUS         │
              │                        │
              │ - Routing              │
              │ - Transformation       │
              │ - Orchestration        │
              │ - Protocol bridging    │
              │ - Security             │
              │ - Monitoring           │
              └────┬───────────┬───────┘
                   │           │
      ┌────────────┼───────────┼────────────┐
      │            │           │            │
  ┌───▼────┐  ┌────▼───┐  ┌───▼────┐  ┌────▼───┐
  │  Core  │  │ Payments│  │  Card  │  │ Loan   │
  │Banking │  │  Hub    │  │ System │  │System  │
  └────────┘  └─────────┘  └────────┘  └────────┘
```

**ESB Problems** (Why banks are moving away):
1. **Single point of failure**: ESB outage = entire bank offline
2. **Performance bottleneck**: All traffic flows through ESB
3. **Tight coupling**: Changes require ESB configuration updates
4. **Vendor lock-in**: Proprietary ESB platforms (Oracle, IBM, TIBCO)
5. **Complex governance**: Central team becomes bottleneck for changes
6. **Difficult to scale**: Horizontal scaling of monolithic ESB is hard

**ESB Vendors** (Legacy):
- **Oracle Service Bus**
- **IBM Integration Bus** (formerly WebSphere Message Broker)
- **TIBCO BusinessWorks**
- **MuleSoft Anypoint Platform**
- **WSO2 Enterprise Integrator**

### Modern Alternative: API Gateway + Event Streaming

**Decentralized Integration Architecture**:
```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  Mobile  │  │   Web    │  │   ATM    │  │  Branch  │
│   App    │  │ Banking  │  │ Network  │  │  Teller  │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │              │              │
     └─────────────┼──────────────┼──────────────┘
                   │              │
              ┌────▼──────────────▼────┐
              │    API GATEWAY         │
              │  (Authentication,      │
              │   Rate Limiting,       │
              │   Routing)             │
              └────┬───────────────────┘
                   │
         ┌─────────┼─────────┐
         │         │         │
    ┌────▼───┐ ┌──▼───┐ ┌───▼────┐
    │ Account│ │Trans │ │Payment │
    │ Service│ │Service│ │Service │
    └────┬───┘ └──┬───┘ └───┬────┘
         │        │         │
         └────────┼─────────┘
                  │
           ┌──────▼──────┐
           │    KAFKA    │
           │   (Event    │
           │   Streaming)│
           └─────────────┘
```

**Benefits**:
- **Decentralized**: Services integrate directly, no central bottleneck
- **Scalable**: Each service scales independently
- **Resilient**: Failure in one service doesn't cascade
- **Flexible**: Teams choose their own tech stacks
- **Event-driven**: Asynchronous processing, real-time event propagation

### Event Streaming (Kafka) for Banking Events

**Kafka Architecture in Banking**:
```
┌─────────────────────────────────────────────────────────────┐
│                    KAFKA CLUSTER                            │
│                                                             │
│  Topic: account.events                                     │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐│
│  │Part 0│Part 1│Part 2│Part 3│Part 4│Part 5│Part 6│Part 7││
│  └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘│
│                                                             │
│  Topic: transaction.events                                 │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐│
│  │Part 0│Part 1│Part 2│Part 3│Part 4│Part 5│Part 6│Part 7││
│  └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘│
└─────────────────────────────────────────────────────────────┘
              ▲                               │
              │ Producers                     │ Consumers
              │                               ▼
    ┌─────────┴──────┐          ┌─────────────────────────┐
    │  Core Banking  │          │ - Fraud Detection       │
    │  System        │          │ - Analytics             │
    │                │          │ - Notifications         │
    │ (Publishes     │          │ - Reporting             │
    │  events)       │          │ - Audit Trail           │
    └────────────────┘          │ - GL Posting            │
                                 └─────────────────────────┘
```

**Event Schema Example**:
```json
{
  "event_id": "evt_20260516_143211_abc123",
  "event_type": "transaction.posted",
  "event_timestamp": "2026-05-16T14:32:11.234Z",
  "aggregate_id": "account_12345678",
  "aggregate_type": "account",
  "event_version": "1.0",
  "payload": {
    "transaction_id": "txn_xyz789",
    "account_id": "12345678",
    "transaction_type": "DEBIT",
    "amount": 50.00,
    "currency": "USD",
    "description": "Starbucks purchase",
    "merchant": {
      "name": "Starbucks",
      "mcc": "5814",
      "city": "Seattle",
      "state": "WA"
    },
    "balance_before": 1000.00,
    "balance_after": 950.00,
    "posting_timestamp": "2026-05-16T14:32:11.234Z"
  },
  "metadata": {
    "source_system": "core_banking",
    "correlation_id": "corr_abc123",
    "user_id": "CUST001"
  }
}
```

**Use Cases**:
1. **Real-time fraud detection**: Consume transaction events, score for fraud
2. **Real-time analytics**: Stream transactions to data warehouse
3. **Audit trail**: Immutable log of all events (regulatory requirement)
4. **Notification service**: Send push notifications on transaction events
5. **GL posting**: Asynchronously post to general ledger
6. **Data replication**: Replicate data to secondary data centers

### File-Based Integration (Still Prevalent)

Despite modern APIs, **file-based integration remains common** in banking:

**Common File Formats**:
- **ACH (NACHA format)**: Batch payment files
- **BAI2**: Bank Account Information (account activity)
- **MT940/MT942**: SWIFT account statement formats
- **ISO 20022**: XML-based financial messaging (replacing MT formats)
- **Fixed-width positional**: Legacy mainframe formats
- **CSV**: Simple tabular data

**Example ACH File** (NACHA format):
```
101 123456789 9876543210260516120000A094101BANK OF AMERICA    ACME CORP            
5220PAYROLL         1234567890PPDPAYROLL   260516   1123456780000001
62712345678901234567890       0000050000123456789JOHN DOE             0123456780000001
62712345678901234567891       0000075000987654321JANE SMITH           0123456780000002
820000000200246913580000000125000000000000001234567890                         123456780000001
9000001000001000000020024691358000000012500000000000000
```

**File Transfer Methods**:
- **SFTP**: Secure File Transfer Protocol (most common)
- **FTPS**: FTP over SSL/TLS
- **AS2**: Applicability Statement 2 (EDI standard)
- **MFT**: Managed File Transfer (IBM Sterling, Axway, etc.)

**Batch Processing Workflow**:
```
1. External system generates file (e.g., payroll provider)
2. File uploaded to SFTP server (secure zone)
3. File picked up by batch processor
4. File validated (schema, checksums, record counts)
5. File parsed and transformed
6. Transactions posted to core banking
7. Confirmation file generated
8. Confirmation file sent back to external system
```

### API Management for Open Banking

**API Management Platform**:
```
┌─────────────────────────────────────────────────────────────┐
│                  EXTERNAL DEVELOPERS / FINTECHS             │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS / OAuth 2.0
                       │
┌──────────────────────▼──────────────────────────────────────┐
│               API MANAGEMENT PLATFORM                       │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  Developer   │  │  API         │  │  Analytics   │    │
│  │  Portal      │  │  Gateway     │  │  Dashboard   │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
│  - API documentation (OpenAPI/Swagger)                     │
│  - API key provisioning                                    │
│  - Rate limiting (per API key)                             │
│  - OAuth 2.0 authorization                                 │
│  - Request/response logging                                │
│  - Monetization (billing per API call)                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌─────▼────┐  ┌─────▼────┐
   │ Accounts │  │ Payments │  │ Customer │
   │   API    │  │   API    │  │   API    │
   └──────────┘  └──────────┘  └──────────┘
```

**Open Banking API Standards**:
- **PSD2 (Europe)**: Payment Services Directive 2, mandates open APIs
- **Open Banking UK**: UK implementation of PSD2
- **FDX (USA)**: Financial Data Exchange, industry-led standard
- **CDR (Australia)**: Consumer Data Right, mandates data sharing

**API Management Platforms**:
- **Apigee** (Google Cloud)
- **AWS API Gateway**
- **Azure API Management**
- **Kong**
- **MuleSoft Anypoint**
- **Tyk**

### Anti-Corruption Layers for Legacy Integration

**Anti-Corruption Layer (ACL)** = Translation layer between modern systems and legacy systems, preventing legacy data models from "corrupting" modern architecture.

```
┌──────────────────────────────────────────────────────────┐
│               MODERN MICROSERVICES                       │
│                                                          │
│  Account Service │ Transaction Service │ Payment Service│
│                                                          │
│  (Modern domain model: AccountAggregate, TransactionVO) │
└──────────────────────┬───────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────┐
│          ANTI-CORRUPTION LAYER (ACL)                     │
│                                                          │
│  - Translates modern domain objects to legacy format    │
│  - Translates legacy responses to modern domain objects │
│  - Handles legacy quirks (date formats, codes, etc.)    │
│  - Isolates modern services from legacy changes         │
└──────────────────────┬───────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────┐
│               LEGACY CORE BANKING SYSTEM                 │
│                                                          │
│  (Legacy data model: COBOL copybooks, fixed-width files) │
└──────────────────────────────────────────────────────────┘
```

**Example Translation**:

Modern domain model:
```json
{
  "account_id": "550e8400-e29b-41d4-a716-446655440000",
  "account_type": "checking",
  "balance": {
    "amount": 1234.56,
    "currency": "USD"
  },
  "opened_at": "2020-03-15T00:00:00Z"
}
```

Legacy system format:
```
ACCT-NBR: 12345678
ACCT-TYPE: DDA
BAL: +00000123456  (implied 2 decimals)
OPEN-DATE: 20200315
```

ACL translation logic:
```python
def translate_to_legacy(modern_account):
    return {
        'ACCT-NBR': generate_legacy_account_number(modern_account.account_id),
        'ACCT-TYPE': translate_account_type(modern_account.account_type),
        'BAL': int(modern_account.balance.amount * 100),  # cents
        'OPEN-DATE': modern_account.opened_at.strftime('%Y%m%d')
    }

def translate_from_legacy(legacy_account):
    return Account(
        account_id=uuid_from_legacy_number(legacy_account['ACCT-NBR']),
        account_type=translate_from_legacy_type(legacy_account['ACCT-TYPE']),
        balance=Money(
            amount=Decimal(legacy_account['BAL']) / 100,
            currency='USD'
        ),
        opened_at=datetime.strptime(legacy_account['OPEN-DATE'], '%Y%m%d')
    )
```

**Benefits**:
- **Isolation**: Modern services don't depend on legacy data structures
- **Testability**: ACL can be tested in isolation
- **Replaceability**: When legacy is replaced, only ACL needs updating
- **Domain purity**: Modern domain models remain clean and expressive

---

## Summary

Core banking systems are the foundational technology of financial institutions. Legacy cores (mainframes, COBOL) persist due to proven reliability, regulatory embeddedness, and migration risk. Modern cores (Thought Machine, 10x, Mambu) enable real-time processing, API-first architecture, and rapid product innovation.

Core migration is high-risk and multi-year, requiring phased approaches (strangler fig, parallel run) and robust testing. Digital channels (mobile, web) provide omnichannel experiences through API gateways and event-driven architectures.

Transaction processing involves complex account structures, interest calculations, fee engines, and multi-currency handling. Customer information systems (CIF) maintain KYC data and party-account relationships. Integration patterns range from legacy (IBM MQ, ESB) to modern (Kafka, API management), with file-based integration still prevalent. Anti-corruption layers isolate modern systems from legacy complexity.

For Principal/Staff engineers and senior leaders, understanding both legacy and modern patterns is critical for architecting migration strategies, evaluating vendor platforms, and building digital banking experiences.