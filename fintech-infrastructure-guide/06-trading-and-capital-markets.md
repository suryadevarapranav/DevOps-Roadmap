# Trading Platforms, Capital Markets & Investment Systems

A comprehensive guide to capital markets infrastructure, trading systems, and investment platforms for Principal/Staff-level architects, VPs of Engineering, and CTOs.

---

## 6.1 Capital Markets Overview

### Asset Classes

**Equities (Stocks)**
- Common stock, preferred stock, ADRs, ETFs
- Listed on exchanges (NYSE, NASDAQ, LSE, Euronext)
- Electronic trading dominates; human floor traders rare
- Settlement: T+1 in US (as of May 2024), T+2 in Europe

**Fixed Income (Bonds)**
- Government bonds (Treasuries, Gilts, Bunds)
- Corporate bonds (investment grade, high yield)
- Municipal bonds, mortgage-backed securities (MBS)
- Primarily OTC market; electronic platforms growing (Tradeweb, MarketAxess)

**Foreign Exchange (FX)**
- Spot, forwards, swaps, options
- 24/5 global market, $7.5 trillion daily volume
- Primary venues: EBS, Reuters Matching, banks' single-dealer platforms
- Settlement via CLS Bank for major currencies

**Commodities**
- Energy: crude oil, natural gas, power
- Metals: gold, silver, copper, aluminum
- Agriculture: wheat, corn, soybeans, coffee
- Traded on futures exchanges (CME, ICE, LME)

**Derivatives**
- Futures, options, swaps, forwards
- Exchange-traded (standardized) vs. OTC (customized)
- Used for hedging, speculation, arbitrage
- Central clearing mandated for many OTC derivatives (Dodd-Frank, EMIR)

### Market Structure

**Exchanges**
- Centralized, regulated marketplaces
- Examples: NYSE, NASDAQ, CME, Eurex, Tokyo Stock Exchange
- Provide price discovery, liquidity, transparency
- Operate matching engines with strict latency SLAs

**Over-The-Counter (OTC)**
- Bilateral trading between counterparties
- Dealer networks, phone/chat/electronic
- Less transparent than exchanges
- Common for bonds, FX, customized derivatives

**Dark Pools**
- Private exchanges for institutional block trades
- No pre-trade transparency (orders hidden)
- ~15-20% of US equity volume
- Examples: Liquidnet, ITG Posit, bank-operated pools

**Electronic Communication Networks (ECNs)**
- Automated order matching systems
- Lower fees than traditional exchanges
- Direct market access for participants
- Examples: BATS (now Cboe), ARCA, Direct Edge

### Market Participants

**Buy-Side**
- Asset managers, hedge funds, pension funds, insurance companies
- Invest capital on behalf of clients or institutions
- Consume liquidity from markets
- Technology focus: OMS, EMS, portfolio analytics

**Sell-Side**
- Investment banks, broker-dealers
- Provide liquidity, facilitate trades, offer research
- Market making, proprietary trading (restricted post-Volcker Rule)
- Technology focus: risk management, algorithmic execution, connectivity

**Market Makers**
- Provide continuous bid/ask quotes
- Profit from bid-ask spread
- Required on many exchanges (Designated Market Makers)
- High-frequency firms increasingly dominate (Citadel Securities, Virtu)

**Custodians**
- Safeguard assets for institutional clients
- Settle trades, collect income, process corporate actions
- Major players: BNY Mellon, State Street, JP Morgan

### Global Exchanges Comparison

| Exchange | Location | Asset Classes | Daily Volume (Avg) | Matching Engine | Co-location |
|----------|----------|---------------|-------------------|----------------|-------------|
| NYSE | New York | Equities, ETFs, options | $50-80B | Pillar | Yes, Mahwah NJ |
| NASDAQ | New York | Equities, ETFs, options | $60-100B | INET | Yes, Carteret NJ |
| CME Group | Chicago | Futures, options | 20M contracts | CME Globex | Yes, Aurora IL |
| LSE | London | Equities, bonds, derivatives | £5-8B | Millennium Exchange | Yes, Basildon |
| Euronext | Pan-Europe | Equities, derivatives, bonds | €8-12B | Optiq | Yes, multiple DCs |
| Tokyo SE | Tokyo | Equities, ETFs, REITs | ¥3-4T | Arrowhead | Yes, Tokyo |
| Deutsche Börse | Frankfurt | Equities, derivatives | €6-10B | Xetra/Eurex | Yes, Frankfurt |
| Shanghai SE | Shanghai | Equities, bonds, funds | ¥400-600B | - | Limited |

---

## 6.2 Trading System Architecture

### Core Systems

**Order Management System (OMS)**
- Central hub for order lifecycle management
- Portfolio managers create orders (parent orders)
- Order staging, approval workflows, compliance checks
- Position tracking across strategies and accounts
- Vendor examples: Charles River IMS, Bloomberg AIM, Eze OMS

**Execution Management System (EMS)**
- Traders execute orders efficiently
- Smart order routing across venues
- Algorithmic execution strategies (VWAP, TWAP, POV, IS)
- FIX connectivity to brokers and exchanges
- Real-time market data visualization
- Vendor examples: FlexTrade, TradingScreen, Fidessa

**Key Distinction:**
- OMS is buy-side focused (portfolio management)
- EMS is execution focused (traders)
- Modern trend: integrated OEMS platforms

### Front/Middle/Back Office Separation

**Front Office**
- Portfolio managers, traders, researchers, quants
- Systems: OMS, EMS, market data, analytics, research platforms
- Real-time performance focus
- P&L responsibility

**Middle Office**
- Risk management, compliance, operations support
- Systems: risk engines, compliance monitoring, P&L verification
- Intraday and end-of-day processes
- Independent from front office (Chinese wall)

**Back Office**
- Trade settlement, confirmations, reconciliation
- Systems: clearing platforms, accounting, corporate actions
- Batch processing, exception management
- Cost center; often outsourced or automated

### Trade Lifecycle

```
Order Entry → Pre-Trade Risk → Routing → Matching → Execution → 
Allocation → Confirmation → Clearing → Settlement → Reconciliation
```

**Order Entry**
- PM/Trader enters order in OMS/EMS
- Order details: symbol, side (buy/sell), quantity, price, order type, time-in-force
- Compliance checks: restricted list, watch list, policy violations

**Pre-Trade Risk**
- Real-time checks before order submission
- Available buying power, position limits, concentration limits
- Reject violating orders; alert for breaches

**Routing**
- Smart order router selects venue(s)
- Factors: liquidity, fees, fill probability, latency
- FIX messages sent to broker or exchange

**Matching**
- Exchange matching engine pairs buyers and sellers
- Price-time priority (most common), pro-rata, or hybrid
- Partial fills possible

**Execution**
- Trade confirmed; execution report (FIX 35=8) received
- Average price calculated for multiple fills
- Slippage measured vs. benchmark

**Allocation**
- Block orders allocated to individual accounts
- Pro-rata, by percentage, or manual allocation
- Generates individual settlement instructions

**Confirmation**
- Trade details sent to counterparty and custodian
- Affirmation: counterparty agrees to terms
- Exceptions handled by operations team

**Clearing**
- Central counterparty (CCP) becomes buyer to seller, seller to buyer
- Novation: bilateral trade becomes two trades with CCP
- Margin collected to cover risk

**Settlement**
- Securities delivered; cash exchanged
- T+1 for US equities (as of May 28, 2024)
- DTCC, Euroclear, Clearstream for different markets

**Reconciliation**
- Front office, middle office, custodian records compared
- Breaks investigated and resolved
- Position, cash, trade reconciliations

### Trading Platform Architecture

```
                         ┌─────────────────────────────────┐
                         │      Market Data Sources        │
                         │  (Exchanges, Vendors, Direct)   │
                         └──────────────┬──────────────────┘
                                        │
                         ┌──────────────▼──────────────────┐
                         │    Market Data Infrastructure    │
                         │  (Normalization, Distribution)   │
                         └──────────────┬──────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
┌───────▼────────┐          ┌───────────▼──────────┐        ┌──────────▼─────────┐
│  OMS/OEMS      │          │   Algorithmic        │        │   Risk Engine      │
│  (Order Mgmt)  │◄────────►│   Trading Engine     │◄──────►│  (Pre/Post Trade)  │
└───────┬────────┘          └───────────┬──────────┘        └──────────┬─────────┘
        │                               │                               │
        └───────────────┬───────────────┴───────────┬───────────────────┘
                        │                           │
                 ┌──────▼──────────┐        ┌───────▼────────┐
                 │  FIX Gateway    │        │  Exchange APIs │
                 │  (Multi-broker) │        │  (Direct Feed) │
                 └──────┬──────────┘        └───────┬────────┘
                        │                           │
        ┌───────────────┴───────────────────────────┴───────────────────┐
        │                                                                │
┌───────▼──────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────▼────┐
│  Broker 1    │  │ Broker 2 │  │ Broker 3 │  │  NYSE    │  │   NASDAQ     │
│  (via FIX)   │  │(via FIX) │  │(via FIX) │  │ (Direct) │  │   (Direct)   │
└───────┬──────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘
        │              │             │             │                │
        └──────────────┴─────────────┴─────────────┴────────────────┘
                                     │
                      ┌──────────────▼──────────────┐
                      │   Post-Trade Processing     │
                      │ (Confirmation, Clearing,    │
                      │  Settlement, Reconciliation)│
                      └─────────────────────────────┘
```

### Low-Latency Architecture Considerations

**Network Infrastructure**
- 10/40/100 Gbps Ethernet; InfiniBand for ultra-low latency
- Kernel bypass technologies (DPDK, OpenOnload, EF_VI)
- RDMA (Remote Direct Memory Access) for inter-server communication
- Precision Time Protocol (PTP) for nanosecond clock sync

**Hardware**
- FPGA-based order processing (sub-microsecond latency)
- CPU selection: cache size, memory bandwidth, PCIe lanes
- NUMA architecture awareness for memory locality
- NVMe SSDs for tick data logging

**Software**
- Lock-free data structures (ring buffers, queues)
- Memory-mapped files for shared state
- Busy-wait loops instead of interrupts for critical paths
- Static memory allocation; no garbage collection in hot paths

**Co-location**
- Servers in same data center as exchange matching engine
- Latency advantage: microseconds vs. milliseconds
- Cross-connects for direct fiber to exchange
- Premium pricing: $10K-50K+ per month per cabinet

**Typical Latency Budget (Co-located HFT)**
- Market data receipt: 50-200 ns (FPGA) to 1-5 us (software)
- Strategy logic: 100-500 ns (FPGA) to 1-10 us (software)
- Order generation: 100-500 ns (FPGA) to 1-5 us (software)
- Network to exchange: 5-20 us (same DC)
- Total tick-to-trade: 1-10 us (FPGA) to 10-50 us (optimized software)

---

## 6.3 FIX Protocol Deep Dive

### Overview

FIX (Financial Information eXchange) is the de facto standard for electronic trading communication between financial institutions.

**History**
- Created in 1992 by Fidelity Investments and Salomon Brothers
- Goal: standardize order routing and execution reporting
- Managed by FIX Trading Community (fixtrading.org)

**Versions**
- FIX 4.0-4.4: Most widely adopted (4.2 and 4.4 dominant)
- FIX 5.0: Major redesign; component-based messages
- FIXT 1.1: Transport layer for FIX 5.0+
- FIX Latest: Continuous evolution model

### Message Structure

FIX messages are tag=value pairs separated by SOH (Start of Header, ASCII 0x01, displayed as | or ^A):

```
8=FIX.4.4|9=154|35=D|49=SENDER|56=TARGET|34=1|52=20240516-14:30:00|
11=ORD123456|21=1|55=AAPL|54=1|38=100|40=2|44=150.50|59=0|10=234|
```

**Message Format:**
```
Header | Body | Trailer
```

**Header Fields (Required)**
- Tag 8: BeginString (FIX version)
- Tag 9: BodyLength (byte count from tag 35 to tag before checksum)
- Tag 35: MsgType (message type)
- Tag 49: SenderCompID
- Tag 56: TargetCompID
- Tag 34: MsgSeqNum (sequence number)
- Tag 52: SendingTime (UTC timestamp)

**Trailer Fields**
- Tag 10: CheckSum (3-digit sum modulo 256)

### Key Message Types

| MsgType (35) | Name | Direction | Purpose |
|--------------|------|-----------|---------|
| D | New Order Single | Client → Broker | Submit new order |
| 8 | Execution Report | Broker → Client | Order status update, fill notification |
| F | Order Cancel Request | Client → Broker | Request to cancel order |
| G | Order Cancel/Replace | Client → Broker | Modify existing order |
| 9 | Order Cancel Reject | Broker → Client | Cancel request rejected |
| V | Market Data Request | Client → Vendor | Subscribe to market data |
| W | Market Data Snapshot | Vendor → Client | Full market data refresh |
| X | Market Data Incremental | Vendor → Client | Market data updates |
| j | Business Message Reject | Either | Application-level rejection |
| 0 | Heartbeat | Either | Keep session alive |
| 1 | Test Request | Either | Request heartbeat response |
| 2 | Resend Request | Either | Request retransmission |
| 4 | Sequence Reset | Either | Gap fill or reset sequence |
| 5 | Logout | Either | Terminate session |
| A | Logon | Either | Initiate session |
| 3 | Reject | Either | Invalid message received |

### Key Tags

| Tag | Name | Type | Description |
|-----|------|------|-------------|
| 11 | ClOrdID | String | Client order ID (unique per order) |
| 17 | ExecID | String | Execution ID (unique per fill) |
| 35 | MsgType | String | Message type |
| 37 | OrderID | String | Exchange/broker order ID |
| 38 | OrderQty | Qty | Quantity ordered |
| 39 | OrdStatus | Char | Order status (0=New, 1=Partial, 2=Filled, 4=Canceled, 8=Rejected) |
| 40 | OrdType | Char | Order type (1=Market, 2=Limit, 3=Stop, 4=Stop Limit) |
| 44 | Price | Price | Limit price |
| 54 | Side | Char | Side (1=Buy, 2=Sell, 5=Sell Short) |
| 55 | Symbol | String | Ticker symbol |
| 59 | TimeInForce | Char | TIF (0=Day, 1=GTC, 3=IOC, 4=FOK) |
| 60 | TransactTime | UTCTimestamp | Transaction time |
| 150 | ExecType | Char | Execution type (0=New, 1=Partial Fill, 2=Fill, 4=Canceled, 8=Rejected) |
| 151 | LeavesQty | Qty | Quantity still open |
| 14 | CumQty | Qty | Cumulative quantity filled |
| 6 | AvgPx | Price | Average fill price |
| 31 | LastPx | Price | Price of this fill |
| 32 | LastQty | Qty | Quantity of this fill |

### Session Layer vs. Application Layer

**Session Layer**
- Establishes and maintains connection
- Sequence number management
- Message recovery (gap fill, resend)
- Heartbeat mechanism (default 30 seconds)
- Logon/Logout

**Application Layer**
- Business messages (orders, executions, market data)
- Order management logic
- Market data distribution
- Higher-level business logic

**Separation Benefits:**
- Session layer handles reliability; application focuses on business logic
- Standardized recovery mechanisms
- FIXT 1.1 decouples transport from application version

### FIX Engine Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    Trading Application                      │
│                  (OMS/EMS/Algo Engine)                      │
└────────────────┬──────────────────────────────┬────────────┘
                 │                              │
        ┌────────▼────────┐          ┌──────────▼─────────┐
        │  FIX Adapter    │          │   FIX Adapter      │
        │  (Broker A)     │          │   (Exchange B)     │
        └────────┬────────┘          └──────────┬─────────┘
                 │                              │
        ┌────────▼──────────────────────────────▼─────────┐
        │             FIX Engine Core                      │
        │  ┌──────────────────────────────────────────┐   │
        │  │  Session Management (Logon, Seq#, HB)    │   │
        │  └──────────────────────────────────────────┘   │
        │  ┌──────────────────────────────────────────┐   │
        │  │  Message Parser/Validator                │   │
        │  └──────────────────────────────────────────┘   │
        │  ┌──────────────────────────────────────────┐   │
        │  │  Message Store (Persist/Replay)          │   │
        │  └──────────────────────────────────────────┘   │
        │  ┌──────────────────────────────────────────┐   │
        │  │  Routing Logic (SenderCompID/TargetID)   │   │
        │  └──────────────────────────────────────────┘   │
        └──────────────────┬───────────────────────────────┘
                           │
                ┌──────────▼──────────┐
                │   TCP/IP Network    │
                │   (Encrypted TLS)   │
                └─────────────────────┘
```

**Commercial FIX Engines:**
- QuickFIX (open source, C++/Java/Python/.NET)
- Cameron FIX (low latency, C++)
- Ullink (Java)
- OnixS (C++, .NET, Java)
- B2BITS (FIX Antenna)

**Key Features:**
- Session state persistence (survive restarts)
- Message logging (regulatory requirement)
- Data dictionary validation (per FIX version)
- Custom tag support
- Message throttling
- Fail-over and redundancy

### Example FIX Messages

**New Order Single (35=D)**
```
8=FIX.4.4|9=198|35=D|49=CLIENTOMS|56=BROKER|34=42|52=20240516-14:30:00.000|
11=CLO123456789|21=1|55=MSFT|54=1|38=500|40=2|44=420.50|59=0|
60=20240516-14:30:00.000|100=NASDAQ|10=123|
```
- Client order ID: CLO123456789
- Symbol: MSFT
- Side: Buy (54=1)
- Quantity: 500
- Order type: Limit (40=2)
- Price: $420.50
- Time in force: Day (59=0)
- Exchange: NASDAQ

**Execution Report - Partial Fill (35=8)**
```
8=FIX.4.4|9=245|35=8|49=BROKER|56=CLIENTOMS|34=87|52=20240516-14:30:01.234|
11=CLO123456789|17=EXEC001|37=BRK987654|39=1|150=1|54=1|55=MSFT|38=500|
14=200|151=300|6=420.45|31=420.45|32=200|60=20240516-14:30:01.234|10=234|
```
- Order status: Partially filled (39=1)
- Exec type: Partial fill (150=1)
- Cumulative filled: 200 shares
- Leaves quantity: 300 shares
- Average price: $420.45
- Last fill: 200 @ $420.45

**Order Cancel Request (35=F)**
```
8=FIX.4.4|9=154|35=F|49=CLIENTOMS|56=BROKER|34=43|52=20240516-14:30:05.000|
11=CLO123456789|41=CLO123456789|37=BRK987654|55=MSFT|54=1|
60=20240516-14:30:05.000|10=098|
```
- Original client order ID: CLO123456789 (tag 41)
- Order ID: BRK987654

**Execution Report - Canceled (35=8)**
```
8=FIX.4.4|9=223|35=8|49=BROKER|56=CLIENTOMS|34=88|52=20240516-14:30:05.123|
11=CLO123456789|17=EXEC002|37=BRK987654|39=4|150=4|54=1|55=MSFT|38=500|
14=200|151=0|6=420.45|60=20240516-14:30:05.123|10=145|
```
- Order status: Canceled (39=4)
- Exec type: Canceled (150=4)
- Final cumulative: 200 shares
- Leaves quantity: 0

---

## 6.4 Market Data Systems

### Market Data Levels

**Level 1 (L1) - Top of Book**
- Best bid and ask price (BBO - Best Bid Offer)
- Size at best bid and ask
- Last trade price and size
- Daily open, high, low, close, volume
- Use case: Retail trading, basic analytics
- Latency tolerance: 100+ ms

**Level 2 (L2) - Depth of Book**
- Full order book (all price levels, not just top)
- Typically 5-10 levels deep on each side
- Aggregate size at each level (not individual orders)
- Use case: Professional trading, liquidity assessment
- Latency tolerance: 10-100 ms

**Level 3 (L3) - Full Order Book**
- Every individual order in the book
- Order IDs for tracking adds/cancels/modifies
- Complete market depth
- Use case: Market making, HFT, academic research
- Latency tolerance: <1-10 ms
- Restricted availability; exchange membership often required

### Market Data Feed Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       Exchanges                               │
│  NYSE | NASDAQ | CME | ICE | LSE | Euronext | Tokyo SE       │
└────┬──────┬──────┬──────┬──────┬──────┬──────────┬───────────┘
     │      │      │      │      │      │          │
     │ Direct Feeds (Proprietary Binary Protocols)  │
     │      │      │      │      │      │          │
┌────▼──────▼──────▼──────▼──────▼──────▼──────────▼───────────┐
│              Market Data Feed Handlers                        │
│    (UDP Multicast, Binary Parsers, Sequence Management)       │
└────┬──────┬──────┬──────┬──────┬──────┬──────────┬───────────┘
     │      │      │      │      │      │          │
┌────▼──────▼──────▼──────▼──────▼──────▼──────────▼───────────┐
│              Market Data Normalization Layer                  │
│  (Convert proprietary formats to internal canonical format)   │
└───────────────────────────┬───────────────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────────────┐
│              Market Data Distribution Bus                     │
│  (Pub/Sub: Solace, 29West LBM, Aeron, Kafka, ZeroMQ)         │
└───┬──────────┬──────────┬──────────┬──────────┬──────────────┘
    │          │          │          │          │
┌───▼────┐ ┌──▼─────┐ ┌──▼─────┐ ┌──▼─────┐ ┌──▼──────────┐
│Trading │ │ Risk   │ │ Quant  │ │Display │ │Tick Data    │
│Algos   │ │Engines │ │Analytics│ │Systems │ │Capture/Store│
└────────┘ └────────┘ └────────┘ └────────┘ └─────────────┘
```

### Multicast and UDP Distribution

**Why UDP/Multicast?**
- Extremely low latency (no TCP handshake/ACK overhead)
- Efficient one-to-many distribution
- Exchanges use multicast for real-time feeds
- Typical latency: 50-500 microseconds

**Challenges:**
- Packet loss possible (no guaranteed delivery)
- Out-of-order packets
- Requires gap detection and recovery mechanisms

**Gap Detection and Recovery:**
```
Sequence numbers in each message:
  Msg 100, 101, 102, [gap], 105, 106

Recovery options:
  1. Request retransmission from dedicated recovery feed
  2. Snapshot refresh from separate channel
  3. Fallback to TCP-based backup feed
```

**Typical Feed Configuration:**
- Primary feed (A): UDP multicast
- Secondary feed (B): UDP multicast (different network path)
- Retransmission/recovery feed: UDP unicast or TCP
- Snapshot feed: TCP

### Consolidated Tape and Data Providers

**US Equities:**
- **SIP (Securities Information Processor)**: CTA (NYSE stocks) and UTP (NASDAQ stocks)
- Consolidated best bid/offer across all exchanges
- Required for compliance (best execution, NBBO)
- Latency: 300 microseconds to several milliseconds
- Insufficient for HFT; direct feeds required

**OPRA (Options Price Reporting Authority)**
- Consolidated options data for all US options exchanges
- Binary protocol (OPRA FAST)
- Critical for options market making

**Direct Feeds vs. Consolidated:**
| Aspect | Consolidated (SIP) | Direct Feeds |
|--------|-------------------|--------------|
| Latency | 300 us - 5 ms | 50-300 us |
| Cost | $1K-10K/month | $10K-100K+/month per exchange |
| Coverage | All symbols | Single exchange |
| Complexity | Simple integration | Multiple feed handlers |
| Regulatory | Sufficient for NBBO | Not official NBBO |

**Vendor-Normalized Feeds:**
- Bloomberg B-PIPE
- Thomson Reuters Elektron
- ICE Global Data Platform
- Refinitiv Real-Time
- Advantage: Single API for multiple exchanges
- Disadvantage: Added latency (microseconds to milliseconds)

### Market Data Normalization

**Challenges:**
- Each exchange uses proprietary binary protocol
- Field names, units, conventions differ
- Order book representation varies
- Time zones and timestamp formats

**Normalization Pipeline:**
```
Raw Exchange Data → Parse → Validate → Transform → Canonical Format → Publish
```

**Canonical Message Structure:**
```
{
  "symbol": "AAPL",
  "venue": "NASDAQ",
  "timestamp": 1715866200123456789,  // Nanosecond epoch
  "bidPrice": [180.50, 180.49, 180.48, ...],
  "bidSize": [500, 1200, 800, ...],
  "askPrice": [180.51, 180.52, 180.53, ...],
  "askSize": [700, 900, 1500, ...],
  "lastPrice": 180.51,
  "lastSize": 100,
  "tradeCount": 12543,
  "volume": 8234567,
  "sequenceNumber": 9876543210
}
```

### Tick Data Storage and Replay

**Storage Volume:**
- Level 1: ~10-50 KB/symbol/day
- Level 2: ~1-10 MB/symbol/day
- Level 3: ~100 MB - 10 GB/symbol/day (active symbols)
- Full market: Terabytes per day

**Storage Technologies:**
- Time-series databases: KDB+/q, InfluxDB, TimescaleDB
- Columnar storage: Parquet, ORC
- Compressed binary: Custom formats, Zstandard, LZ4
- Object storage: S3, Azure Blob (for historical data)

**KDB+ Example (Common in Finance):**
```q
/ Store tick data
trade:([]time:`timestamp$();sym:`symbol$();price:`float$();size:`int$())
insert[`trade;(2024.05.16D14:30:00.123456789;`AAPL;180.51;100)]

/ Query average trade price
select avg price by sym from trade where date=2024.05.16

/ Replay tick data for backtesting
replay: {[ticks; callback] callback each ticks}
```

**Replay Use Cases:**
- Algorithm backtesting
- Strategy optimization
- Regulatory investigation
- Model training (ML)

---

## 6.5 High-Frequency and Low-Latency Trading

### HFT Strategies Overview

**Market Making**
- Continuously quote bid and ask
- Profit from bid-ask spread
- Inventory risk management critical
- Requires sub-millisecond latency
- Example: Citadel Securities, Virtu Financial

**Statistical Arbitrage**
- Exploit mean reversion or correlation between instruments
- Pairs trading, basket trading
- Holding periods: seconds to minutes
- Requires fast computation and execution

**Latency Arbitrage**
- Exploit price discrepancies across venues due to latency differences
- Fastest connection wins
- Controversial; criticized as "picking off" slow liquidity
- Example: Front-running based on faster data feeds

**Liquidity Detection**
- Identify hidden large orders (icebergs)
- Small "pinging" orders to probe liquidity
- Execute ahead of anticipated price movement

**News-Based Trading**
- Parse news, earnings, economic data
- NLP and machine learning for sentiment
- Execution within milliseconds of news release
- Example: Trading on FOMC announcements

### FPGA and Hardware Acceleration

**FPGA (Field-Programmable Gate Array)**
- Programmable hardware logic
- Latency: 100 nanoseconds to 5 microseconds (full stack)
- Use cases: Order book processing, strategy logic, FIX encoding/decoding
- Vendors: Xilinx (AMD), Intel (Altera)

**FPGA Architecture:**
```
Market Data In → FPGA NIC → Order Book Logic → Strategy Logic → 
Order Generation → FIX Encoder → FPGA NIC → Network Out
```

**Advantages:**
- Deterministic latency (no OS jitter)
- Parallel processing
- Low power consumption

**Disadvantages:**
- High development cost (Verilog/VHDL, months of effort)
- Limited flexibility (harder to change strategies)
- Requires specialized expertise

**ASIC (Application-Specific IC):**
- Even faster than FPGA (sub-100 ns possible)
- Custom silicon for specific algorithms
- Extremely high NRE (Non-Recurring Engineering) cost: $1M-10M+
- Only for largest, most stable strategies

### Kernel Bypass Networking

**Problem with Standard Networking:**
- OS kernel processes packets (context switches, interrupts)
- TCP/IP stack overhead
- Latency: 50-200 microseconds

**Kernel Bypass Solutions:**

**DPDK (Data Plane Development Kit)**
- User-space networking for Intel NICs
- Poll-mode drivers (no interrupts)
- Latency reduction: 10-50 microseconds
- Open source, widely adopted

**Solarflare OpenOnload**
- User-space TCP/IP stack
- Direct hardware access
- Latency: 1-5 microseconds for UDP
- Supports FIX and market data protocols

**Mellanox VMA (Voltaire Messaging Accelerator)**
- User-space acceleration for Mellanox NICs
- Socket API compatible
- Optimized for InfiniBand and Ethernet

**RDMA (Remote Direct Memory Access)**
- Memory-to-memory transfer without CPU involvement
- Latency: <1 microsecond
- Protocols: InfiniBand, RoCE (RDMA over Converged Ethernet), iWARP
- Use case: Inter-server communication in trading clusters

### Co-location and Proximity Hosting

**Co-location:**
- Servers in exchange's data center
- Minimizes network latency (same building)
- Typical latency to matching engine: 5-50 microseconds

**Costs:**
- Cabinet rental: $10K-50K+ per month
- Cross-connects: $500-2K per connection per month
- Power, cooling, security included

**Proximity Hosting:**
- Servers in nearby data center (not exchange-operated)
- Latency: 50-500 microseconds
- Lower cost: $2K-10K per month
- Examples: Equinix NY4 (near NYSE), Equinix CH1 (near CME)

**Microwave Links:**
- Point-to-point wireless for inter-city arbitrage
- Speed of light faster in air than fiber
- Example: Chicago to New York in ~4 ms (vs. 7 ms fiber)
- Cost: $1M+ setup, $100K+/year
- Use case: S&P 500 futures (Chicago) vs. SPY ETF (New York) arbitrage

### Nanosecond Timestamps and Clock Synchronization

**Why Nanosecond Precision?**
- Market events happen in microseconds
- Accurate timestamps required for compliance (MiFID II, CAT)
- Reordering events crucial for backtesting

**PTP (Precision Time Protocol, IEEE 1588)**
- Achieves sub-microsecond synchronization
- Grand Master Clock (atomic or GPS) distributes time
- Hardware timestamping in NIC (bypasses OS)
- Typical accuracy: 10-100 nanoseconds

**NTP vs. PTP:**
| Protocol | Accuracy | Use Case |
|----------|----------|----------|
| NTP | 1-50 ms | General IT systems |
| PTP | 10-100 ns | Trading, telecom |

**Hardware Timestamping:**
- Timestamp applied by network card (not CPU)
- Eliminates OS delay variation
- Supported by Solarflare, Mellanox, Intel XL710

**GPS Clock:**
- GPS receiver for nanosecond-accurate time
- Stratum 1 reference
- Backup: Atomic clock (rubidium, cesium)

### Tick-to-Trade Latency Measurement

**Definition:**
Time from market data receipt to order sent to exchange.

**Measurement Points:**
```
T0: Market data packet arrives at NIC (hardware timestamp)
T1: Application receives parsed market data
T2: Strategy decision made
T3: Order generated and serialized
T4: Order packet leaves NIC (hardware timestamp)

Tick-to-trade = T4 - T0
```

**Latency Breakdown (Typical Low-Latency System):**
| Component | Latency |
|-----------|---------|
| NIC to application | 1-5 us |
| Market data parsing | 0.5-2 us |
| Strategy logic | 1-10 us |
| Order generation | 0.5-2 us |
| FIX encoding | 1-3 us |
| Application to NIC | 1-5 us |
| **Total (software)** | **10-50 us** |
| FPGA alternative | 1-5 us |

**Benchmarking Tools:**
- Wireshark with PTP timestamps
- Custom packet capture (libpcap, DPDK)
- Exchange-provided latency statistics
- Third-party audits (Corvil, Exegy)

### Order Types

**Basic Order Types:**
- **Market:** Execute immediately at best available price
- **Limit:** Execute only at specified price or better
- **Stop (Stop-Loss):** Becomes market order when stop price reached
- **Stop-Limit:** Becomes limit order when stop price reached

**Advanced Order Types:**
- **Iceberg:** Display small portion, hide total size
- **Fill-or-Kill (FOK):** Execute entire order immediately or cancel
- **Immediate-or-Cancel (IOC):** Execute what's available immediately, cancel rest
- **Good-Til-Canceled (GTC):** Remains active until filled or manually canceled
- **Day:** Expires at end of trading day

**Algorithmic Order Types:**
- **VWAP (Volume-Weighted Average Price):**
  - Execute order to match historical intraday volume profile
  - Goal: Minimize market impact
  - Typical duration: Full trading day or custom interval
  
- **TWAP (Time-Weighted Average Price):**
  - Execute order evenly over specified time period
  - Ignores volume; fixed schedule
  - Simpler than VWAP; predictable pace
  
- **POV (Percentage of Volume):**
  - Participate at fixed percentage of market volume (e.g., 10%)
  - Adapts to market activity
  - Balances urgency and impact
  
- **Implementation Shortfall (IS):**
  - Minimize difference between decision price and execution price
  - Front-loads orders, then adapts to market impact
  - More aggressive than VWAP

**Smart Order Routing (SOR) Logic:**
- Route order to venue(s) with best liquidity and price
- Factors: displayed liquidity, fill probability, fees/rebates, latency
- Continuous re-evaluation as market changes
- Example: Split order across NYSE, NASDAQ, BATS

---

## 6.6 Post-Trade Processing

### Trade Confirmation and Affirmation

**Confirmation:**
- Trade details sent to counterparty
- Methods: Email, SWIFT, FIX, proprietary platforms
- Details: instrument, quantity, price, settlement date, counterparty

**Affirmation:**
- Counterparty agrees to trade details
- Both sides match: trade proceeds to clearing
- Mismatch: DK (Don't Know) or DTC (Depository Trust Company) dispute

**Automated Affirmation:**
- Omgeo CTM (Central Trade Manager)
- SWIFT for cross-border trades
- FIX post-trade messages (allocation, confirmation)
- Target: T+0 (day of trade) affirmation

**DK (Don't Know):**
- Counterparty claims no knowledge of trade
- Causes: wrong account, incorrect details, fraud
- Resolution: Operations team investigates, corrects, or cancels

### Central Clearing (CCPs)

**Central Counterparty (CCP):**
- Becomes buyer to every seller, seller to every buyer
- Eliminates bilateral counterparty risk
- Manages risk through margining and default fund

**Major CCPs:**
- **DTCC (Depository Trust & Clearing Corporation)** - US equities, bonds, repos
- **LCH (London Clearing House)** - Interest rate swaps, bonds, equities
- **CME Clearing** - Futures, options
- **ICE Clear** - Credit default swaps, energy derivatives
- **Eurex Clearing** - European derivatives

**Novation Process:**
```
Original: Buyer A ↔ Seller B

After Clearing:
  Buyer A ↔ CCP ↔ Seller B
  
CCP is now:
  - Seller to Buyer A
  - Buyer from Seller B
```

**Benefits:**
- Credit risk mutualized across all members
- Netting reduces settlement volumes
- Margin requirements based on portfolio risk
- Default waterfall protects against member failures

**CCP Risk Management:**
- Initial margin (upfront collateral)
- Variation margin (daily mark-to-market)
- Default fund contributions from all members
- Guaranty fund for extreme losses
- Right to tear up contracts in default scenario

### DTCC Services

**NSCC (National Securities Clearing Corporation)**
- Clears and settles equities, corporate bonds, ETFs
- Continuous Net Settlement (CNS): Multilateral netting
- Reduces settlement obligations by ~98%
- Guarantees settlement even if member defaults

**DTC (Depository Trust Company)**
- Securities depository (holds certificates)
- Book-entry settlement (electronic transfers)
- Immobilizes physical certificates
- Dividend/interest payments processing

**FICC (Fixed Income Clearing Corporation)**
- Clears US Treasury securities, agency debt, mortgage-backed securities
- Government Securities Division (GSD): Treasuries
- Mortgage-Backed Securities Division (MBSD): MBS

**DTCC Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│                    DTCC Services                             │
│                                                              │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐ │
│  │     NSCC       │  │      DTC       │  │     FICC      │ │
│  │  (Equities,    │  │  (Depository,  │  │  (Fixed       │ │
│  │   Corp Bonds)  │  │   Settlement)  │  │   Income)     │ │
│  └────────┬───────┘  └────────┬───────┘  └───────┬───────┘ │
│           │                   │                   │          │
└───────────┼───────────────────┼───────────────────┼──────────┘
            │                   │                   │
┌───────────▼───────────────────▼───────────────────▼──────────┐
│              Broker-Dealers, Custodians, Banks               │
│          (Goldman Sachs, JPM, BNY Mellon, Fidelity)          │
└──────────────────────────────────────────────────────────────┘
```

### T+1 Settlement

**Background:**
- Historically T+3 (trade date plus 3 business days)
- Moved to T+2 in 2017 (US), 2014 (Europe)
- SEC mandated T+1 for US equities, corporate bonds, municipal bonds, UITs
- Effective: May 28, 2024

**Benefits:**
- Reduced counterparty risk (less time for defaults)
- Lower margin requirements (shorter exposure period)
- Faster access to cash and securities
- Global harmonization (Canada also T+1)

**Challenges:**
- Accelerated operational timelines
- Affirmation must happen same day (T+0)
- Cross-border trades complex (time zones)
- Technology upgrades required (allocations, confirmations)

**Settlement Cycle:**
```
T (Trade Date):
  - Trade executed
  - Confirmation sent
  - Affirmation required by EOD (for T+1)

T+1 (Settlement Date):
  - Securities transferred
  - Cash exchanged
  - DTCC guarantees settlement
```

### Fails Management

**Settlement Fail:**
- One party unable to deliver securities or cash on settlement date
- Reasons: Short inventory, operational error, corporate action

**Fail Rates:**
- Normal: <1% of trades
- Elevated during market stress or short squeezes

**Consequences:**
- Regulatory fines (FINRA Rule 4310)
- Forced buy-ins (buyer purchases securities elsewhere, seller pays difference)
- Reputation damage

**Fails Tracking:**
- Daily monitoring of aged fails (>1 day overdue)
- Escalation to senior management
- Reporting to regulators (SEC Rule 204)

**Buy-In Process:**
```
Day 1: Trade executed, seller fails to deliver
Day 2: Buyer sends fail notice
Day 3: Buyer initiates buy-in, purchases from market
Day 4: Original seller charged difference if buy-in price higher
```

### Corporate Actions Processing

**Types:**
- **Dividends:** Cash or stock payments to shareholders
- **Stock Splits:** Increase shares, decrease price proportionally (e.g., 2-for-1)
- **Mergers/Acquisitions:** Company A acquires Company B; B shares convert to A
- **Spin-offs:** Company distributes subsidiary shares to shareholders
- **Rights Offerings:** Existing shareholders offered new shares at discount
- **Tender Offers:** Company or acquirer offers to buy shares at premium

**Processing Workflow:**
```
Announcement → Ex-Date → Record Date → Payable Date

Ex-Date: First day stock trades without dividend (buyer doesn't get dividend)
Record Date: Shareholder list determined
Payable Date: Dividend paid
```

**System Impact:**
- Positions must be adjusted
- Cost basis recalculated (for taxes)
- Pending orders may need cancellation or adjustment (e.g., during merger)
- P&L impact from dividend income

**Automation:**
- Data vendors (Bloomberg, Refinitiv) provide corporate action feeds
- Straight-through processing for common actions (cash dividends)
- Manual intervention for complex events (mergers, spin-offs)

### Reconciliation

**Position Reconciliation:**
- Compare internal position with custodian
- Frequency: Daily (intraday for active trading)
- Discrepancies ("breaks"): Investigate trades, corporate actions, fails

**Trade Reconciliation:**
- Match internal trade records with broker confirmations
- Ensure all trades captured in both systems
- Exceptions: Missing trades, incorrect details

**Cash Reconciliation:**
- Compare cash balances with custodian
- Account for: trade settlements, dividends, fees, margin calls
- Discrepancies: Interest, FX differences, timing

**Three-Way Reconciliation:**
```
Front Office (OMS) ↔ Middle Office (Risk) ↔ Back Office (Accounting/Custodian)

All three must agree on:
  - Positions (quantity per security)
  - Cash balances
  - P&L
```

**Break Management:**
- Aged breaks tracked (1 day, 3 days, 1 week)
- Root cause analysis
- Process improvement to prevent recurrence
- Regulatory reporting if material

---

## 6.7 Risk Management Systems

### Real-Time Pre-Trade Risk Checks

**Purpose:**
- Prevent erroneous or non-compliant orders from reaching market
- Protect firm from "fat finger" errors, rogue traders, system bugs

**Checks Performed:**
- **Price Collar:** Order price within X% of last trade or NBBO
- **Quantity Limit:** Order size below maximum per security
- **Notional Limit:** Order value below dollar threshold
- **Position Limit:** New position won't exceed concentration limit
- **Buying Power:** Sufficient cash/margin for purchase
- **Restricted List:** Security not on prohibited/watch list
- **Market Hours:** Trading allowed for this security now
- **Order Rate:** Not exceeding X orders per second (prevent runaway algos)

**Latency Requirement:**
- Pre-trade checks must complete in <100 microseconds (HFT) to 1 millisecond (institutional)
- Cached data (positions, limits) for speed
- Database updates async

**Kill Switch:**
- Emergency stop for all trading
- Triggered by risk officer or automated (breach threshold)
- All pending orders canceled immediately

### Position Management and P&L Calculation

**Position Tracking:**
- Real-time updates as orders fill
- Account for pending orders (exposure)
- Net vs. gross positions

**P&L Components:**
```
Realized P&L = Sum of (Sell Price - Buy Price) × Quantity for closed trades
Unrealized P&L = (Current Market Price - Cost Basis) × Current Position
Total P&L = Realized + Unrealized
```

**Cost Basis Methods:**
- FIFO (First In, First Out)
- LIFO (Last In, First Out)
- Average Cost
- Tax Lot (specific identification)

**Intraday P&L:**
- Updated in real-time as market prices change
- Mark-to-market using live quotes (bid for long, ask for short)
- Used by traders to monitor performance, risk managers to set limits

**End-of-Day (EOD) P&L:**
- Official P&L using closing prices
- Reconciled with back office accounting
- Reported to management, used for compensation

**P&L Attribution:**
- Break down P&L by source:
  - Price changes (market movement)
  - New trades
  - Corporate actions
  - Fees and commissions
  - FX impact (for multi-currency portfolios)

### VaR (Value at Risk) Computation

**Definition:**
Maximum expected loss over a time horizon (e.g., 1 day) at a confidence level (e.g., 95% or 99%).

**Example:**
"1-day 99% VaR of $1 million" means 99% confidence that losses won't exceed $1M over the next day (or 1% chance of exceeding $1M).

**Calculation Methods:**

**1. Historical Simulation:**
- Apply historical returns to current portfolio
- Sort losses, pick percentile
- Pros: No distributional assumptions, captures fat tails
- Cons: Assumes past repeats, limited by history length

**2. Variance-Covariance (Parametric):**
- Assume returns are normally distributed
- Calculate portfolio volatility
- VaR = Mean - (Z-score × Volatility)
- Pros: Fast, analytical solution
- Cons: Assumes normality (fails for options, fat tails)

**3. Monte Carlo Simulation:**
- Generate thousands of scenarios using stochastic models
- Compute portfolio value in each scenario
- Percentile of loss distribution is VaR
- Pros: Handles complex portfolios, options, path dependency
- Cons: Computationally expensive, model risk

**Infrastructure:**
- Real-time VaR: Updated continuously during trading day
- Batch VaR: Nightly calculation for EOD positions
- Data: Historical prices, volatilities, correlations
- Technology: Grid computing, GPU acceleration for Monte Carlo

**Regulatory VaR:**
- Basel III: Banks must calculate VaR for market risk capital
- 99% confidence, 10-day horizon
- Backtesting required (compare VaR to actual losses)

### Stress Testing Infrastructure

**Purpose:**
- Assess portfolio impact under extreme but plausible scenarios
- Complement VaR (which may underestimate tail risk)

**Scenarios:**
- **Historical:** 2008 Financial Crisis, 1987 Black Monday, 2020 COVID crash
- **Hypothetical:** Fed raises rates 200 bps, China-Taiwan conflict, oil supply shock
- **Regulatory:** Dodd-Frank Act Stress Test (DFAST), Comprehensive Capital Analysis and Review (CCAR)

**Stress Test Workflow:**
```
1. Define scenario (shocks to risk factors: interest rates, FX, equity prices, credit spreads)
2. Revalue portfolio under scenario
3. Calculate loss vs. base case
4. Compare loss to capital, limits
5. Report to management, regulators
```

**Infrastructure:**
- Scenario library (stored scenarios, updated quarterly)
- Portfolio valuation engine (can price under stressed conditions)
- Parallel processing (hundreds of scenarios × thousands of positions)
- Reporting dashboards

**Reverse Stress Testing:**
- Start with outcome (e.g., loss exceeds capital)
- Work backward to find scenario that causes it
- Reveals hidden vulnerabilities

### Margin Calculation

**Initial Margin:**
- Collateral required to open position
- Covers potential loss before position can be closed
- Regulation T (US equities): 50% margin (can buy $2 of stock for $1)
- Futures: Determined by exchange (e.g., CME SPAN)

**Maintenance Margin:**
- Minimum collateral to keep position open
- If account falls below, margin call issued
- Typical: 25-30% for equities

**SPAN (Standard Portfolio Analysis of Risk):**
- Margin methodology for futures/options, developed by CME
- Risk-based: Higher risk positions require more margin
- Simulates 16 scenarios (price up/down, volatility up/down)
- Worst-case loss is required margin
- Widely adopted globally (CME, Eurex, ICE, ASX)

**TIMS (Theoretical Intermarket Margin System):**
- Options Clearing Corporation (OCC) margin system
- Similar to SPAN but different scenario methodology
- Used for US equity options

**Cross-Margin:**
- Offset risk between correlated positions (e.g., S&P futures and SPY options)
- Reduces total margin requirement
- Requires approval from clearing firms and regulators

**Margin Call:**
- Notification that account below maintenance margin
- Investor must deposit cash/securities or close positions
- Failure to meet: Forced liquidation by broker

### Counterparty Credit Risk

**Definition:**
Risk that counterparty defaults on obligation (fails to deliver securities, pay cash).

**Mitigation:**
- **Central Clearing:** Shifts risk to CCP
- **Collateralization:** Margin, CSAs (Credit Support Annexes) for OTC derivatives
- **Netting Agreements:** ISDA Master Agreement allows offsetting exposures
- **Credit Limits:** Maximum exposure per counterparty
- **Credit Valuation Adjustment (CVA):** Price adjustment for counterparty risk

**CVA Calculation:**
- Expected Exposure (EE): Average exposure over time
- Probability of Default (PD): Likelihood counterparty defaults
- Loss Given Default (LGD): Recovery rate
- CVA = EE × PD × LGD (simplified)

**CVA Desk:**
- Dedicated team managing counterparty credit risk
- Hedges CVA with CDS (credit default swaps)
- Reports CVA P&L separately from trading desks

**FRTB (Fundamental Review of Trading Book):**
- Basel III regulation (effective 2025+)
- Revised capital requirements for market and credit risk
- Stricter treatment of counterparty risk

### Greeks Calculation for Derivatives

**Options Greeks:**
- **Delta (Δ):** Sensitivity to underlying price change. Call delta: 0 to 1; put delta: -1 to 0.
- **Gamma (Γ):** Rate of change of delta. Highest for at-the-money options near expiration.
- **Vega (ν):** Sensitivity to implied volatility change. Highest for at-the-money options.
- **Theta (Θ):** Time decay. Options lose value as expiration approaches.
- **Rho (ρ):** Sensitivity to interest rate change. Less important for short-dated options.

**Portfolio Greeks:**
- Sum individual Greeks for all positions
- Delta-neutral portfolio: Δ = 0 (hedged against small price moves)
- Vega-neutral: ν = 0 (hedged against volatility changes)

**Hedging:**
- Market makers continuously adjust hedges to remain delta-neutral
- Buy/sell underlying or other options to offset Greeks
- Example: Sold 100 call options with Δ=0.6 each → Δ = -6000 → Buy 6000 shares to hedge

**Calculation:**
- Black-Scholes model for European options
- Binomial trees or finite difference for American options
- Monte Carlo for exotic options (path-dependent, multi-asset)

**Real-Time Greeks:**
- Updated every market data tick
- Low latency: <1 millisecond
- Used by trading algos to auto-hedge

---

## 6.8 Investment Management Systems

### Portfolio Management Systems

**Core Functions:**
- Position tracking across multiple accounts, strategies, asset classes
- Order generation and routing to EMS
- Compliance monitoring (investment guidelines, prospectus limits)
- Performance attribution
- Portfolio analytics (risk, optimization, what-if scenarios)

**Leading Vendors:**
- **Charles River IMS:** Dominant in institutional asset management
- **Bloomberg AIM (Asset and Investment Manager):** Integrated with Bloomberg Terminal
- **SimCorp Dimension:** European leader, full front-to-back
- **Aladdin (BlackRock Solutions):** Risk and portfolio management platform
- **Eze Software (SS&C):** Hedge fund focused

**Data Model:**
```
Client → Account → Portfolio → Strategy → Positions → Orders → Executions
```

**Multi-Asset Support:**
- Equities, fixed income, FX, commodities, derivatives, alternatives
- Unified view across asset classes
- Cross-asset risk aggregation

**Compliance Rules Engine:**
- Pre-trade checks: "No more than 5% in any single stock"
- Post-trade monitoring: Flag violations for review
- Reporting to Chief Compliance Officer

### Performance Measurement

**Return Calculation Methods:**
- **Time-Weighted Return (TWR):** Removes impact of cash flows. Standard for fund managers (GIPS compliant).
- **Money-Weighted Return (MWR / IRR):** Includes timing of cash flows. Reflects investor experience.

**TWR Calculation:**
```
Period Returns: R1, R2, ..., Rn
TWR = [(1 + R1) × (1 + R2) × ... × (1 + Rn)] - 1

Example:
  Start: $100, Return: +10% → $110
  Deposit $50 → $160, Return: -5% → $152
  TWR: [(1.10) × (0.95)] - 1 = 4.5%
```

**GIPS (Global Investment Performance Standards):**
- Industry standard for reporting performance
- Mandates TWR, specific calculation and presentation rules
- Requires verification by third party
- Enhances credibility with institutional investors

**Attribution Analysis:**
- Decompose return into sources:
  - **Allocation Effect:** Return from sector/asset class weights
  - **Selection Effect:** Return from security selection within sectors
  - **Interaction Effect:** Combined allocation and selection
- Brinson-Fachler model most common

**Benchmark Comparison:**
- Compare portfolio return to index (S&P 500, Bloomberg Aggregate Bond, etc.)
- Active return (alpha) = Portfolio return - Benchmark return
- Information ratio = Alpha / Tracking error

### Investment Book of Record (IBOR)

**Definition:**
Real-time, investment-view representation of positions, reflecting orders and executions immediately.

**IBOR vs. ABOR:**
- **IBOR (Investment Book of Record):** Real-time, front/middle office view, accrual accounting, unsettled trades included
- **ABOR (Accounting Book of Record):** End-of-day, back office view, settled trades only, financial reporting focus

**Use Cases:**
- Portfolio managers see real-time positions for trading decisions
- Risk managers calculate exposure intraday
- Compliance checks against live positions
- Performance calculated intraday

**Data Sources:**
- OMS/EMS (orders, executions)
- Market data (prices, FX rates)
- Corporate actions (dividends, splits)
- Custodian (settled positions, cash)

**Reconciliation:**
- IBOR vs. ABOR daily (identify timing differences, errors)
- IBOR vs. Custodian (final settlement check)

### Asset Servicing and Custody

**Custodian Services:**
- Safekeeping of assets (securities held in nominee name)
- Trade settlement
- Income collection (dividends, interest, coupon payments)
- Corporate actions processing
- Tax reclaim (foreign withholding taxes)
- Securities lending
- Reporting (statements, regulatory)

**Global Custodians:**
- BNY Mellon, State Street, JP Morgan, Northern Trust, Citi
- Multi-market coverage (domestic and international)
- Sub-custodian networks for local market access

**Prime Brokerage:**
- Services for hedge funds
- Margin lending, securities lending, short locates
- Trade clearing and settlement
- Capital introduction (connect to investors)
- Leading prime brokers: Goldman Sachs, Morgan Stanley, JP Morgan

**Custody Architecture:**
```
Asset Manager → Custodian → Sub-Custodian (Local Market) → CSD (Central Securities Depository)

Example:
  US Asset Manager → BNY Mellon (Global Custodian) → 
  Local Bank in Japan → JASDEC (Japan Securities Depository Center)
```

### NAV Calculation for Funds

**NAV (Net Asset Value):**
```
NAV = (Total Assets - Total Liabilities) / Shares Outstanding

NAV per Share: What investors buy/sell at (for open-end funds)
```

**Calculation Frequency:**
- Mutual funds: Daily (after market close)
- Hedge funds: Monthly or quarterly
- ETFs: Intraday indicative NAV (iNAV) published every 15 seconds

**NAV Components:**
- **Assets:** Market value of all holdings (equities, bonds, cash, derivatives)
- **Liabilities:** Accrued expenses, payables, redemptions pending
- **Valuation:** Use closing prices (equities), matrix pricing (bonds), model values (illiquids)

**Pricing Sources:**
- Exchange closing prices (equities)
- Bond pricing services (Bloomberg BVAL, ICE Data Services)
- Broker quotes (OTC derivatives, illiquid securities)
- Fair value pricing (if market closed or stale prices)

**NAV Calculation Workflow:**
```
4:00 PM: Market close
4:00-6:00 PM: Positions extracted, prices obtained, valuations performed
6:00-7:00 PM: NAV calculated, reviewed, approved
7:00 PM: NAV published to fund administrator, transfer agent, data vendors
```

**NAV Errors:**
- Pricing errors, missing trades, incorrect accruals
- Immaterial: <0.5% typically not corrected
- Material: Fund restatement, shareholder notification, potential reimbursement

### Rebalancing Engines

**Purpose:**
- Maintain target portfolio weights
- Triggers: Drift from target, model changes, cash flows

**Rebalancing Strategies:**
- **Calendar-based:** Monthly, quarterly (simple, predictable)
- **Threshold-based:** When asset drifts >X% from target (tax-efficient, lower turnover)
- **Tolerance bands:** Rebalance only if outside range (e.g., target 60% equities, band 55-65%)

**Optimization:**
- Minimize transaction costs (commissions, spread, market impact)
- Tax-loss harvesting (sell losers to offset gains)
- Consider cash flows (use inflows to rebalance rather than selling)

**Trade Generation:**
```
1. Calculate target positions (weights × NAV)
2. Compare to current positions
3. Generate trade list (buy/sell to reach target)
4. Optimize trade list (lot optimization, minimize costs)
5. Send orders to OMS/EMS
```

**Smart Beta / Factor Rebalancing:**
- Rules-based strategies (value, momentum, low volatility)
- Rebalancing on fixed schedule (e.g., quarterly)
- Index providers (MSCI, S&P, FTSE) publish index changes
- Portfolio must track index closely (minimize tracking error)

---

## 6.9 Regulatory Reporting for Markets

### MiFID II / MiFIR Transaction Reporting

**MiFID II (Markets in Financial Instruments Directive):**
- European regulation (effective 2018)
- Enhances transparency, investor protection

**MiFIR (Markets in Financial Instruments Regulation):**
- Companion to MiFID II, focuses on reporting

**Transaction Reporting:**
- All transactions in financial instruments must be reported to regulators (ESMA - European Securities and Markets Authority)
- Reported to Approved Reporting Mechanism (ARM) or directly to National Competent Authority (NCA)
- T+1 reporting deadline (by end of next business day)

**Reportable Fields (65+ fields):**
- Instrument identification (ISIN)
- Buyer and seller identifiers (LEI - Legal Entity Identifier)
- Trading capacity (principal vs. agent)
- Venue (exchange, OTC, systematic internalizer)
- Quantity, price, timestamp
- Transaction type (buy, sell, short sale)
- Waiver/deferral flags

**Challenges:**
- Data quality (missing LEIs, incorrect ISINs)
- Clock synchronization (microsecond accuracy required for HFT)
- Complex derivatives reporting
- Cross-border trades (which jurisdiction?)

**Penalties:**
- Fines up to €5 million or 10% of annual turnover
- Reputational damage

### CAT (Consolidated Audit Trail) - US

**Overview:**
- SEC-mandated system (Rule 613, effective 2020+)
- Comprehensive surveillance database of all US equity and options orders and trades
- Operated by CAT NMS, LLC (consortium of exchanges and FINRA)

**Reporting Requirement:**
- Broker-dealers report all orders (received, originated, routed) and executions
- Reported for each customer (individual investor, institution)
- Reporting timeline: T+1 (next business day by 8 AM)

**Data Elements:**
- Customer ID (masked for PII protection)
- Order details (symbol, side, quantity, price, order type, timestamp)
- Order lifecycle (new, cancel, replace, execution)
- Routing information (venue, MPID - Market Participant ID)

**Purpose:**
- Detect market manipulation, insider trading
- Reconstruct market events during investigations (e.g., flash crashes)
- Monitor best execution compliance

**CAT Architecture:**
```
Broker-Dealers → CAT Reporter (Firm's System) → CAT SFTP/API → 
CAT Central Repository (Massive Data Warehouse) → Regulators (SEC, FINRA, Exchanges)
```

**Data Volume:**
- 100+ billion records per day
- Petabyte-scale storage

**Privacy Concerns:**
- Contains personal investor data (PII)
- Security breach risk
- Ongoing debate over PII masking and access controls

### EMIR Derivatives Reporting

**EMIR (European Market Infrastructure Regulation):**
- Regulates OTC derivatives (effective 2012, revised EMIR Refit 2019)
- Goals: Increase transparency, reduce systemic risk

**Key Requirements:**
- **Central Clearing:** Standardized OTC derivatives must be cleared through CCP
- **Trade Reporting:** All derivatives transactions reported to Trade Repository (TR)
- **Risk Mitigation:** Non-cleared OTC derivatives require collateral exchange

**Trade Repositories:**
- Authorized by ESMA to collect and maintain records
- Examples: DTCC Data Repository (DDR), Regis-TR, UnaVista
- Regulators access TR data for surveillance

**Reportable Derivatives:**
- Interest rate swaps, credit default swaps, FX derivatives, equity derivatives, commodity derivatives

**Reporting Timeline:**
- T+1 (next business day)
- Errors corrected within 2 business days

**Reported Fields (100+ fields):**
- Counterparty identifiers (LEI)
- Product details (underlying, notional, maturity, strike)
- Trade economics (price, spread, upfront payment)
- Collateral (initial margin, variation margin)
- Valuation (mark-to-market)

**Lifecycle Reporting:**
- New trade, modification, compression, early termination, maturity
- Valuation updates (daily or at agreed frequency)

### Best Execution Monitoring

**Best Execution Obligation:**
- Broker-dealers must seek best price and execution quality for client orders
- Regulation NMS (US), MiFID II (Europe)

**Factors in Best Execution:**
- Price, speed, likelihood of execution and settlement
- Size, nature, and market conditions

**Monitoring:**
- Compare execution price to NBBO (National Best Bid Offer) at time of order
- Measure price improvement (better than NBBO) or price disimprovement
- Analyze fill rates, speed

**Rule 606 (US):**
- Broker-dealers publish quarterly reports on order routing
- Disclose payment for order flow (PFOF), rebates
- Customer-specific reports available on request

**MiFID II RTS 27 & 28:**
- **RTS 27:** Venues publish execution quality data quarterly
- **RTS 28:** Firms publish top 5 execution venues used, quality summary

**Transaction Cost Analysis (TCA):**
- Detailed analysis of execution costs
- Compares execution price to benchmarks: arrival price, VWAP, closing price
- Implementation shortfall (decision price vs. execution price)
- Slippage, market impact, timing cost

**TCA Vendors:**
- ITG (now Virtu), Bloomberg TCA, Abel Noser (now SS&C), Elkins/McSherry (now FIS)

### Trade Surveillance and Market Abuse Detection

**Market Abuse:**
- Insider trading, market manipulation, spoofing, layering
- Regulated by MAR (Market Abuse Regulation - Europe), Dodd-Frank / Exchange Act (US)

**Surveillance Systems:**
- Monitor trading activity across markets
- Alert on suspicious patterns
- Used by broker-dealers (for own traders and clients) and exchanges

**Detection Techniques:**

**1. Insider Trading:**
- Unusual trading before material news (earnings, M&A)
- Compare trader's activity to insider list, corporate action calendar
- Statistical anomaly detection (abnormal volume, price movement)

**2. Spoofing/Layering:**
- Placing non-bona fide orders to create false impression of supply/demand
- Cancel orders before execution
- Detection: High cancel rate, orders away from market suddenly canceled when price moves

**3. Wash Trading:**
- Buying and selling same security to create artificial volume
- Detection: Self-trades (same account/entity on both sides)

**4. Marking the Close:**
- Trades near market close to manipulate closing price (affects NAV, benchmarks)
- Detection: Disproportionate volume in last minutes, price reversal

**5. Pump and Dump:**
- Promote stock to inflate price, then sell
- Detection: Social media scraping, correlation with unusual buying

**Surveillance Vendors:**
- NICE Actimize, FIS, Nasdaq Market Surveillance (SMARTS), ACA Compliance Group

**Workflow:**
```
Trading Data → Surveillance System → Alerts Generated → 
Compliance Review → Investigation → Regulatory Filing (SAR - Suspicious Activity Report) or Dismissal
```

**Machine Learning in Surveillance:**
- Reduce false positives (traditional rules generate many alerts)
- Learn patterns from historical cases
- Network analysis (detect coordinated manipulation across accounts)

---

## Conclusion

Capital markets infrastructure is the backbone of global finance, processing trillions of dollars in transactions daily with microsecond precision. Building and operating these systems requires deep technical expertise across networking, distributed systems, real-time processing, and domain-specific protocols like FIX.

Key architectural principles for capital markets systems:

1. **Low Latency:** Every microsecond matters in competitive markets. Hardware acceleration, kernel bypass, and co-location are essential.

2. **High Availability:** Markets operate globally, 24/5. Redundancy, failover, and disaster recovery are non-negotiable.

3. **Determinism:** Reproducible behavior under all conditions. Nondeterministic latency or ordering can lead to losses or regulatory violations.

4. **Auditability:** Every order, trade, and risk decision must be logged with nanosecond timestamps for regulatory compliance and forensic analysis.

5. **Scalability:** Market data volumes and order rates grow exponentially. Systems must scale horizontally.

6. **Security:** Financial systems are prime targets. Defense-in-depth, encryption, and continuous monitoring are critical.

As markets evolve—with increased electronic trading, algorithmic strategies, and regulatory demands—the technology will continue to advance, pushing the boundaries of performance and sophistication.