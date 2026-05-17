# Visa, Mastercard, Card Networks & Authorization Processing

## Table of Contents
- [3.1 Card Network Ecosystem Overview](#31-card-network-ecosystem-overview)
- [3.2 Card Transaction Lifecycle](#32-card-transaction-lifecycle)
- [3.3 ISO 8583 Message Standard](#33-iso-8583-message-standard)
- [3.4 EMV (Chip) Technology](#34-emv-chip-technology)
- [3.5 Tokenization](#35-tokenization)
- [3.6 3D Secure (3DS)](#36-3d-secure-3ds)
- [3.7 Payment Processors and Gateways](#37-payment-processors-and-gateways)
- [3.8 Interchange and Fee Economics](#38-interchange-and-fee-economics)

---

## 3.1 Card Network Ecosystem Overview

### Four-Party Model

The four-party model represents the dominant structure in card payments, employed by Visa and Mastercard. Understanding this architecture is critical for engineering leaders designing payment systems.

```
┌─────────────┐                                    ┌─────────────┐
│             │                                    │             │
│ Cardholder  │◄──────────── Goods/Services ──────►│  Merchant   │
│             │                                    │             │
└──────┬──────┘                                    └──────┬──────┘
       │                                                  │
       │ 1. Card Presented                               │ 2. Auth Request
       │ 6. Funds Debited                                │ 5. Funds Credited
       │                                                  │
       ▼                                                  ▼
┌─────────────┐              Network              ┌─────────────┐
│             │              Message               │             │
│   Issuer    │◄──────────────────────────────────►│  Acquirer   │
│    Bank     │         3. Route & Auth            │  Processor  │
│             │         4. Auth Response           │             │
└─────────────┘                                    └─────────────┘
       │                                                  │
       │                                                  │
       └──────────────────┐        ┐──────────────────────┘
                          │        │
                          ▼        ▼
                    ┌──────────────────┐
                    │                  │
                    │  Card Network    │
                    │ (Visa/Mastercard)│
                    │                  │
                    └──────────────────┘
```

**Key Parties:**

1. **Issuer**: Bank that issued the card to the cardholder. Maintains account, authorizes transactions, assumes credit/fraud risk.
2. **Acquirer**: Financial institution that maintains merchant relationship. Routes transactions to networks, manages settlement.
3. **Card Network**: Operates clearing and settlement infrastructure. Sets rules, manages brand, facilitates message routing.
4. **Merchant**: Accepts cards for payment. May contract directly with acquirer or through ISO/PayFac.

### Three-Party Model

Closed-loop systems where the network also acts as issuer and acquirer:

```
┌─────────────┐                                    ┌─────────────┐
│             │                                    │             │
│ Cardholder  │◄──────────── Goods/Services ──────►│  Merchant   │
│             │                                    │             │
└──────┬──────┘                                    └──────┬──────┘
       │                                                  │
       │                                                  │
       └──────────────────┐        ┐──────────────────────┘
                          │        │
                          ▼        ▼
                    ┌──────────────────┐
                    │                  │
                    │  American Express│
                    │   (or Discover)  │
                    │                  │
                    │ Issuer + Network │
                    │   + Acquirer     │
                    └──────────────────┘
```

**Advantages**: 
- Direct relationship with both sides
- Higher interchange margins
- Unified data visibility
- Faster innovation cycles

**Disadvantages**:
- Limited scale vs. open networks
- Higher merchant fees (typically 2.5-3.5% vs. 1.5-2.5%)
- Acceptance gap in emerging markets

### Global Card Network Landscape

| Network | Model | Global Market Share | Geographic Strength | Transaction Volume (2025) | Key Differentiators |
|---------|-------|---------------------|---------------------|---------------------------|---------------------|
| **Visa** | Four-party | 39% | Global, especially Americas | 193B txns | Largest acceptance network, VisaNet scale, VTS tokenization |
| **Mastercard** | Four-party | 28% | Global, strong in Europe | 121B txns | MDES tokenization, Decision Intelligence fraud platform |
| **UnionPay** | Mixed | 24% | China-dominant, expanding APAC | 183B txns (mostly domestic) | Government-backed, mandatory in China, QR code integration |
| **American Express** | Three-party | 5% | Premium segment, US-heavy | 8.9B txns | Premium rewards, closed-loop control, T&E focus |
| **Discover/Diners** | Three-party | 2% | US-focused | 3.2B txns | No foreign transaction fees, cashback programs |
| **JCB** | Mixed | 1% | Japan-dominant | 2.8B txns | Strong in Japan, APAC tourism, hybrid model |
| **RuPay** | Four-party | <1% global | India | 8.4B txns | Government-backed, domestic Indian network, low-cost |

### Network Revenue Models

Card networks generate revenue through multiple fee structures:

#### 1. Interchange Fees
- **Definition**: Fee paid by acquirer to issuer for each transaction
- **Set by**: Network, but economically flows to issuer
- **Range**: 0.05% - 3.5% depending on card type, merchant category, transaction characteristics
- **Example**: $100 purchase, 1.80% interchange = $1.80 to issuer

#### 2. Assessment Fees
- **Definition**: Fee charged by network to acquirer/issuer for use of network
- **Visa**: ~0.14% (Acquirer Processing Fee + International Service Assessment)
- **Mastercard**: ~0.13% (Assessment fee)
- **Volume**: Based on gross transaction volume

#### 3. Network Authorization Fees
- **Definition**: Per-transaction fee for authorization processing
- **Range**: $0.0195 - $0.025 per authorization
- **Applied**: Regardless of approval/decline

#### 4. Cross-Border Fees
- **Definition**: Additional fees for currency conversion and cross-border processing
- **Range**: 0.40% - 1.00% of transaction value
- **Components**: Currency conversion, international processing

#### 5. Other Revenue Streams
- Card issuance fees (BIN sponsorship)
- Fraud management services
- Data analytics products
- Consulting services
- Brand licensing

**Total Effective Fee**: For a $100 domestic consumer credit transaction:
```
Interchange:           $1.80  (1.80%)
Assessment:            $0.14  (0.14%)
Network Auth:          $0.02  (fixed)
──────────────────────────────
Total Network Cost:    $1.96
```

Acquirer adds markup (processor fee + margin), resulting in merchant discount rate of 2.3-3.0%.

---

## 3.2 Card Transaction Lifecycle

### Full Transaction Flow

A complete card transaction progresses through three distinct phases, each with specific technical requirements and timing characteristics.

```
PHASE 1: AUTHORIZATION (Real-time, ~500ms - 3s)
────────────────────────────────────────────────────────

[Cardholder]
     │
     │ 1. Insert/Tap/Swipe Card
     ▼
[POS Terminal / Payment Gateway]
     │
     │ 2. Build ISO 8583 0100 (Auth Request)
     │    - PAN, Amount, Merchant ID, Terminal ID
     │    - EMV data (if chip), CVV2 (if card-not-present)
     │
     ▼
[Acquirer / Processor]
     │
     │ 3. Validate format, add acquiring BIN
     │ 4. Route to appropriate network
     │
     ▼
[Card Network - VisaNet / Banknet]
     │
     │ 5. Identify issuer from BIN
     │ 6. Route to issuer processor
     │ 7. Apply network-level controls
     │
     ▼
[Issuer Processor / Core Banking]
     │
     │ 8. Fraud scoring (FICO, Feedzai, etc.)
     │ 9. Balance check
     │ 10. Velocity checks
     │ 11. Authorization decision
     │ 12. Generate auth code
     │
     │ 13. Build ISO 8583 0110 (Auth Response)
     │     - Response code (00 = approved)
     │     - Auth code (6-digit)
     │     - Available balance (optional)
     │
     ▼
[Card Network]
     │ 14. Route response back
     ▼
[Acquirer]
     │ 15. Update merchant account
     ▼
[POS Terminal]
     │ 16. Display result to merchant
     ▼
[Cardholder] → Goods/services released


PHASE 2: CLEARING (Batch, End of Day + 24-48hrs)
────────────────────────────────────────────────────────

[Acquirer]
     │
     │ 1. Aggregate day's transactions
     │ 2. Build clearing file
     │ 3. Send ISO 8583 0200 (Financial Presentment)
     │
     ▼
[Card Network]
     │
     │ 4. Validate clearing records
     │ 5. Match to authorization records
     │ 6. Calculate interchange
     │ 7. Route to issuers
     │
     ▼
[Issuer]
     │ 8. Post transaction to cardholder account
     │ 9. Generate statement data
     │ 10. Send 0210 (Financial Presentment Response)


PHASE 3: SETTLEMENT (Funding, T+1 to T+3)
────────────────────────────────────────────────────────

[Card Network]
     │
     │ 1. Calculate net positions
     │    - Acquirer owes: Σ(sales) - Σ(refunds) - fees
     │    - Issuer owes: Σ(purchases) from their cardholders
     │
     │ 2. Generate settlement files
     │
     ▼
[Settlement Bank / Central Bank]
     │
     │ 3. Debit issuer settlement accounts
     │ 4. Credit acquirer settlement accounts
     │ 5. Network retains assessment fees
     │
     ▼
[Acquirer]
     │ 6. Credit merchant account (minus MDR)
     │
     ▼
[Merchant] → Funds available


TIMING EXAMPLE:
────────────────────────────────────────────────────────
Monday 10:00 AM    - Authorization (instant)
Monday 11:59 PM    - Batch cutoff, clearing begins
Tuesday 3:00 AM    - Clearing complete
Tuesday 2:00 PM    - Settlement files generated
Wednesday 9:00 AM  - Funds arrive in merchant account
```

### Authorization Phase Deep Dive

**Real-time Requirements:**
- Target latency: 500ms - 2000ms (95th percentile)
- Availability: 99.95%+ (Visa VIP ~99.99%)
- Throughput: Visa peaks at 65,000 TPS (Holiday shopping)

**Authorization Types:**

| Type | ISO MTI | Use Case | Characteristics |
|------|---------|----------|-----------------|
| **Standard Auth** | 0100 | Normal purchase | Full amount reserved, single approval |
| **Pre-authorization** | 0100 + hold | Hotels, rentals | Initial hold, later adjusted via incremental auth |
| **Incremental Auth** | 0100 | Restaurant tips, fuel | Additional amount after initial auth |
| **Partial Approval** | 0110 (partial) | Gift cards, prepaid | Approve available balance, not full amount |
| **Reversal** | 0400 | Transaction cancellation | Undo authorization, release hold |
| **Balance Inquiry** | 0100 (specific code) | ATM, POS | Check available funds without purchase |
| **Account Verification** | 0100 ($0 or $1) | Card-on-file setup | Validate card active, no funds captured |

### Chargeback Lifecycle

Chargebacks represent a critical risk management mechanism that reverses the normal transaction flow:

```
CHARGEBACK FLOW
────────────────────────────────────────────────────────

Day 0:  [Cardholder] → Disputes transaction with issuer
        Reasons: Fraud, product not received, not as 
        described, duplicate charge, subscription cancelled

Day 1:  [Issuer] → Provisional credit to cardholder
                 → Files chargeback (ISO 8583 0442)

Day 3:  [Network] → Routes to acquirer with reason code

Day 5:  [Acquirer] → Debits merchant account
                   → Notifies merchant

Day 20: [Merchant] → Submits representment evidence
        Evidence: Delivery receipt, AVS/CVV match, 
        signature, terms & conditions acceptance

Day 40: [Issuer] → Reviews evidence
                 → Accepts representment OR
                 → Re-presents chargeback (pre-arbitration)

Day 60: [Merchant/Acquirer] → Accepts loss OR
                             → Files arbitration with network

Day 90: [Network] → Final binding decision
                  → Losing party pays arbitration fee
                    ($250-$500)


REASON CODE EXAMPLES (Visa):

Code    Description                          Merchant Fault?
──────────────────────────────────────────────────────────
10.1    EMV Liability Shift Counterfeit      Yes (no chip)
10.4    Other Fraud - Card Absent            Disputed
11.1    Card Recovery Bulletin               No
12.1    Late Presentment                     Yes
13.1    Services Not Provided                Yes
13.2    Cancelled Recurring                  Yes
13.3    Not as Described                     Disputed
13.5    Misrepresentation                    Yes
──────────────────────────────────────────────────────────

Mastercard uses different codes (4837, 4863, 4870, etc.)
```

**Chargeback Economics:**
- Chargeback fee: $15 - $100 per incident
- High chargeback ratio (>1%) triggers monitoring programs
- Excessive Chargeback Merchant (ECM) status: fees increase, reserve requirements
- Terminal: Network can terminate merchant processing

**Technical Prevention:**
- 3D Secure (liability shift to issuer)
- Address Verification Service (AVS)
- Card Verification Value (CVV/CVC)
- Device fingerprinting
- Fraud scoring (FICO Falcon, Mastercard Decision Intelligence)

### Pre-Authorization Holds and Adjustments

**Hotel Scenario:**
```
Day 1, Check-in:
  - Pre-auth $500 (estimated room + incidentals)
  - ISO 8583 0100 with partial authorization flag
  - Funds "held" but not captured

Day 3, Mini-bar charge:
  - Incremental auth +$45
  - ISO 8583 0100 with incremental flag
  - Total hold: $545

Day 5, Check-out:
  - Actual charges: $423
  - Capture $423 (clearing message 0200)
  - Remaining $122 hold released (automatic or 0400 reversal)
```

**Fuel Station Scenario:**
```
Pre-auth: $100 (before pumping)
Actual: $67.45 (after pumping)
Clearing: $67.45
Release: $32.55 (held for 1-3 days depending on issuer)
```

**Technical Considerations:**
- Pre-auth expiration: 3-7 days (issuer-specific)
- Partial approval: Must check response for approved amount
- Incremental auth limits: Network and issuer policies vary
- Reversal timing: Immediate reversals may not reach issuer instantly (async)

---

## 3.3 ISO 8583 Message Standard

ISO 8583 is the international standard for financial transaction card-originated messages. Understanding this wire protocol is essential for building or integrating with payment systems.

### Message Structure

```
┌────────────────────────────────────────────────────┐
│                  ISO 8583 MESSAGE                  │
├────────────────────────────────────────────────────┤
│                                                    │
│  1. MESSAGE TYPE INDICATOR (MTI)    [4 bytes]     │
│     Example: 0100                                  │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  2. BITMAP(S)                       [8-16 bytes]   │
│     Primary Bitmap:   [8 bytes]                    │
│     Secondary Bitmap: [8 bytes] (if bit 1 set)    │
│                                                    │
│     Indicates which data elements are present      │
│                                                    │
├────────────────────────────────────────────────────┤
│                                                    │
│  3. DATA ELEMENTS                   [variable]     │
│                                                    │
│     DE2:  PAN                                      │
│     DE3:  Processing Code                          │
│     DE4:  Transaction Amount                       │
│     DE7:  Transmission DateTime                    │
│     ...                                            │
│     DE128: MAC (Message Auth Code)                 │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Message Type Indicator (MTI)

4-digit code structured as: `VVFF`

**Version (VV):**
- `01` = ISO 8583:1987
- `02` = ISO 8583:1993
- `03` = ISO 8583:2003

**Function/Class (FF):**

| MTI | Message Class | Function | Direction | Description |
|-----|---------------|----------|-----------|-------------|
| **01xx** | Authorization | 00 = Request | Terminal → Issuer | Authorization request |
| **02xx** | Financial | 00 = Request | Terminal → Issuer | Financial transaction (with clearing) |
| **03xx** | File Actions | 00 = Request | Varies | Batch file transfer |
| **04xx** | Reversal | 00 = Request | Terminal → Issuer | Reverse previous transaction |
| **05xx** | Reconciliation | 00 = Request | Varies | Settlement reconciliation |
| **06xx** | Administrative | 00 = Request | Varies | Network management |
| **07xx** | Fee Collection | 00 = Request | Varies | Network fee messages |
| **08xx** | Network Mgmt | 00 = Request | Varies | Key exchange, sign-on |

**Common MTI Codes:**

| MTI | Name | Usage |
|-----|------|-------|
| **0100** | Authorization Request | Request approval for transaction |
| **0110** | Authorization Response | Approval/decline from issuer |
| **0120** | Authorization Advice | Notification of completed auth (advice, not request) |
| **0121** | Authorization Advice Repeat | Repeat of 0120 (timeout retry) |
| **0200** | Financial Request | Purchase, cash withdrawal (acquirer to issuer) |
| **0210** | Financial Response | Response to 0200 |
| **0220** | Financial Advice | Notification of financial transaction |
| **0221** | Financial Advice Repeat | Repeat of 0220 |
| **0400** | Reversal Request | Undo previous transaction |
| **0410** | Reversal Response | Confirmation of reversal |
| **0420** | Reversal Advice | Notification of reversal |
| **0800** | Network Management Request | Sign-on, key exchange, echo test |
| **0810** | Network Management Response | Response to 0800 |

### Bitmap Structure

The bitmap indicates which of the 64 (primary) or 128 (with secondary) data elements are present.

```
PRIMARY BITMAP (8 bytes = 64 bits)
────────────────────────────────────────────────────────
Byte 1:  Bit 1-8
Byte 2:  Bit 9-16
...
Byte 8:  Bit 57-64

Bit 1 = 1: Secondary bitmap present (extends to DE 128)
Bit 2 = 1: DE2 present (PAN)
Bit 3 = 1: DE3 present (Processing Code)
...

EXAMPLE:
────────────────────────────────────────────────────────
Hex:     F2 38 00 01 18 C0 80 00
Binary:  11110010 00111000 00000000 00000001 
         00011000 11000000 10000000 00000000

Bit 1 = 1: Secondary bitmap present
Bit 2 = 1: PAN present
Bit 3 = 1: Processing Code present
Bit 4 = 1: Amount present
Bit 7 = 1: Transmission DateTime present
...
```

### Key Data Elements

| DE | Name | Format | Length | Description | Example |
|----|------|--------|--------|-------------|---------|
| **DE2** | Primary Account Number (PAN) | LLVAR n | up to 19 | Card number | 164111111111111111 |
| **DE3** | Processing Code | n 6 | 6 | Transaction type and accounts | 000000 |
| **DE4** | Transaction Amount | n 12 | 12 | Amount in minor units (cents) | 000000010000 ($100.00) |
| **DE7** | Transmission DateTime | n 10 | 10 | MMDDhhmmss | 0516143022 |
| **DE11** | Systems Trace Audit Number (STAN) | n 6 | 6 | Unique transaction ID | 123456 |
| **DE12** | Local Transaction Time | n 6 | 6 | hhmmss | 143022 |
| **DE13** | Local Transaction Date | n 4 | 4 | MMDD | 0516 |
| **DE18** | Merchant Category Code (MCC) | n 4 | 4 | Business type | 5411 (Grocery) |
| **DE22** | POS Entry Mode | n 3 | 3 | How card was read | 051 (chip, contact) |
| **DE25** | POS Condition Code | n 2 | 2 | Transaction conditions | 00 (normal) |
| **DE32** | Acquiring Institution ID | LLVAR n | up to 11 | Acquirer BIN | 11123456 |
| **DE35** | Track 2 Data | LLVAR z | up to 37 | Magnetic stripe | (sensitive) |
| **DE37** | Retrieval Reference Number (RRN) | an 12 | 12 | Unique reference | 123456789012 |
| **DE38** | Authorization Code | an 6 | 6 | Approval code from issuer | 831000 |
| **DE39** | Response Code | an 2 | 2 | Transaction result | 00 (approved) |
| **DE41** | Card Acceptor Terminal ID | ans 8 | 8 | Terminal identifier | TERM0001 |
| **DE42** | Card Acceptor ID Code | ans 15 | 15 | Merchant identifier | 123456789012345 |
| **DE43** | Card Acceptor Name/Location | ans 40 | 40 | Merchant name & address | ACME STORE NYC NY US |
| **DE49** | Currency Code | n 3 | 3 | ISO 4217 currency | 840 (USD) |
| **DE52** | PIN Data | b 8 | 8 | Encrypted PIN block | (encrypted) |
| **DE53** | Security Related Control Info | n 16 | 16 | PIN key index, etc. | (varies) |
| **DE55** | Integrated Circuit Card (ICC) Data | LLLVAR b | up to 999 | EMV chip data (TLV) | (EMV tags) |
| **DE90** | Original Data Elements | n 42 | 42 | For reversals/advice | (original MTI, STAN, etc.) |
| **DE123** | POS Data | LLLVAR ans | up to 999 | Additional POS info | (varies by network) |

**Format Legend:**
- `n` = numeric
- `an` = alphanumeric
- `ans` = alphanumeric + special
- `b` = binary
- `z` = track data (special encoding)
- `LLVAR` = variable length, 2-digit length prefix
- `LLLVAR` = variable length, 3-digit length prefix

### Processing Code (DE3) Structure

6-digit field: `TTFFTT`

**Transaction Type (TT):**
- `00` = Purchase
- `01` = Cash withdrawal
- `09` = Purchase with cashback
- `20` = Refund
- `40` = Card verification

**From Account (FF):**
- `00` = Default/unspecified
- `10` = Savings
- `20` = Checking
- `30` = Credit

**To Account (TT):**
- `00` = Default/unspecified
- `10` = Savings
- `20` = Checking
- `30` = Credit

**Examples:**
- `000000` = Purchase from default account
- `012000` = Cash withdrawal from checking
- `092000` = Purchase with cashback from checking
- `200000` = Refund to default account

### Response Codes (DE39)

| Code | Description | Category | Action |
|------|-------------|----------|--------|
| **00** | Approved | Success | Complete transaction |
| **01** | Refer to card issuer | Soft decline | Contact issuer |
| **03** | Invalid merchant | Hard decline | Configuration issue |
| **04** | Pick up card | Hard decline | Suspected fraud |
| **05** | Do not honor | Soft decline | Generic decline |
| **12** | Invalid transaction | Hard decline | Unsupported transaction type |
| **13** | Invalid amount | Hard decline | Amount error |
| **14** | Invalid card number | Hard decline | PAN invalid |
| **15** | No such issuer | Hard decline | BIN not found |
| **41** | Lost card | Hard decline | Card reported lost |
| **43** | Stolen card | Hard decline | Card reported stolen |
| **51** | Insufficient funds | Soft decline | NSF |
| **54** | Expired card | Hard decline | Card past expiration |
| **55** | Invalid PIN | Soft decline | PIN entry error |
| **57** | Transaction not permitted to cardholder | Hard decline | Card restrictions |
| **58** | Transaction not permitted to terminal | Hard decline | Terminal/merchant restrictions |
| **61** | Exceeds withdrawal limit | Soft decline | Velocity limit |
| **62** | Restricted card | Hard decline | Card blocked |
| **63** | Security violation | Hard decline | Fraud suspected |
| **65** | Exceeds withdrawal frequency | Soft decline | Too many transactions |
| **75** | PIN tries exceeded | Hard decline | Too many PIN attempts |
| **91** | Issuer unavailable | Technical | Retry later |
| **96** | System malfunction | Technical | Network/system issue |

### Example Authorization Request (0100)

```
MTI:  0100
      ^^^^
      Authorization Request

Bitmap (Hex):
F238000118C08000

Data Elements:
DE2:  4111111111111111      (PAN)
DE3:  000000                (Purchase, default accounts)
DE4:  000000010000          ($100.00)
DE7:  0516143022            (May 16, 14:30:22)
DE11: 123456                (STAN)
DE12: 143022                (Time)
DE13: 0516                  (Date)
DE18: 5411                  (MCC: Grocery)
DE22: 051                   (Chip, contact)
DE25: 00                    (Normal presentment)
DE32: 11123456              (Acquirer ID)
DE37: 123456789012          (RRN)
DE41: TERM0001              (Terminal ID)
DE42: 123456789012345       (Merchant ID)
DE43: ACME GROCERY NYC NY US
DE49: 840                   (USD)
DE55: 9F2608... [EMV data]  (ICC data)
```

### Example Authorization Response (0110)

```
MTI:  0110
      ^^^^
      Authorization Response

Bitmap (Hex):
7238000108A00000

Data Elements:
DE2:  4111111111111111      (PAN echo)
DE3:  000000                (Processing code echo)
DE4:  000000010000          (Amount echo)
DE7:  0516143025            (Transmission date/time)
DE11: 123456                (STAN echo)
DE12: 143025                (Time)
DE13: 0516                  (Date)
DE37: 123456789012          (RRN echo)
DE38: 831000                (Authorization code)
DE39: 00                    (Approved!)
DE41: TERM0001              (Terminal ID echo)
DE42: 123456789012345       (Merchant ID echo)
DE55: 9F2701... [EMV data]  (Issuer script, if any)
```

### Technical Implementation Considerations

**Message Encoding:**
- ASCII (most common)
- EBCDIC (legacy mainframes)
- Binary (some elements like DE52, DE55)

**Network Protocols:**
- ISO 8583 over TCP/IP (most modern)
- X.25 (legacy)
- SNA (legacy mainframes)

**Message Security:**
- DE52: Encrypted PIN (DUKPT, Master/Session keys)
- DE53: Key management information
- DE64/DE128: Message Authentication Code (MAC)
- TLS/SSL for transport encryption

**High Availability Patterns:**
- Dual message centers (primary/secondary)
- Automatic failover (sub-second)
- Message queuing for offline scenarios
- Idempotency via STAN + Date/Time matching

---

## 3.4 EMV (Chip) Technology

EMV (Europay, Mastercard, Visa) represents the global standard for chip-based payment cards and acceptance terminals. The liability shift in most markets has made EMV understanding critical for payment systems architects.

### EMV Specification History

**Timeline:**
- **1994**: EMV 1.0 specification released
- **1996**: EMV 2.0 with DDA (Dynamic Data Authentication)
- **2000**: EMV 4.0 with CVM (Cardholder Verification Method) enhancements
- **2004**: EMV 4.1 with contactless specifications
- **2008**: EMV 4.2 with tokenization framework
- **2011**: EMV 4.3 with mobile payment enhancements
- **2016**: EMVCo publishes EMV 2nd Generation Kernel specs
- **2018**: EMV 3DS 2.0 for card-not-present
- **2025**: Current version EMV Contact/Contactless 7.0

**Governance:**
- **EMVCo**: Owned by Visa, Mastercard, Amex, Discover, JCB, UnionPay
- Manages specifications, testing, certification
- Type approval for terminals and cards

### Contact vs. Contactless

| Aspect | Contact (Chip) | Contactless (NFC) |
|--------|----------------|-------------------|
| **Interface** | ISO 7816 physical contact | ISO 14443 (13.56 MHz RFID) |
| **Speed** | ~2-4 seconds | <1 second |
| **Range** | Physical insertion | 1-4 cm |
| **Data Rate** | 9600-115200 bps | 106-424 kbps |
| **Power** | Terminal powered | RF powered (no battery in card) |
| **Use Cases** | All transaction types | Low-value, transit, retail |
| **CVM** | PIN, signature, no CVM | Often no CVM under limit |
| **Limits** | No inherent limit | Typically $50-$250 depending on market |
| **Kernels** | EMV Contact Kernel | Visa payWave, MC PayPass, Amex ExpressPay, Discover D-PAS |

### EMV Transaction Flow

```
EMV CONTACT TRANSACTION FLOW
────────────────────────────────────────────────────────

1. CARD DETECTION & ATR (Answer to Reset)
   ┌─────────┐         Power + Reset         ┌──────┐
   │Terminal │─────────────────────────────►│ Card │
   │         │◄──────────────────────────────│      │
   └─────────┘    ATR (card capabilities)    └──────┘

2. APPLICATION SELECTION
   Terminal:  SELECT PPSE (2PAY.SYS.DDF01)
   Card:      Returns list of applications (AIDs)
              Example: A0000000031010 (Visa Debit)
                       A0000000041010 (Mastercard Credit)
   
   Terminal:  SELECT Application (AID)
   Card:      Returns PDOL (Processing Data Object List)

3. INITIATE APPLICATION PROCESSING
   Terminal:  GET PROCESSING OPTIONS (with PDOL data)
              - Amount, currency, transaction type, date
   Card:      Returns AIP (Application Interchange Profile)
              Returns AFL (Application File Locator)
              - AIP indicates card capabilities (CDA, DDA, SDA)

4. READ APPLICATION DATA
   Terminal:  READ RECORD commands (per AFL)
   Card:      Returns card data elements:
              - PAN, expiry, cardholder name
              - Card risk management data
              - Issuer public key certificate
              - ICC public key certificate

5. OFFLINE DATA AUTHENTICATION
   Three methods (card capability dependent):
   
   a) SDA (Static Data Authentication) - DEPRECATED
      - Terminal verifies issuer's signature on static card data
      - Vulnerable to card cloning
      - Rarely used post-2010
   
   b) DDA (Dynamic Data Authentication)
      - Card generates unique signature for this transaction
      - Terminal verifies using card public key
      - Prevents cloning (each card has unique private key)
   
   c) CDA (Combined DDA with Application Cryptogram)
      - DDA + binds signature to transaction cryptogram
      - Highest security
      - Preferred for high-value transactions

6. CARDHOLDER VERIFICATION METHOD (CVM)
   Terminal determines CVM from cardholder verification list:
   
   Priority order (card-specified):
   1. Online PIN (encrypted, sent to issuer)
   2. Offline PIN (verified by card)
   3. Signature
   4. No CVM (for contactless under limit)
   
   Example CVM List:
   ┌─────────────────────────┬──────────┬──────────┐
   │ CVM                     │ Condition│ Amount   │
   ├─────────────────────────┼──────────┼──────────┤
   │ Online PIN              │ Always   │ Any      │
   │ Offline PIN             │ If online│ Any      │
   │ Signature               │ Supported│ < $50    │
   │ No CVM                  │ Supported│ < $25    │
   └─────────────────────────┴──────────┴──────────┘

7. TERMINAL RISK MANAGEMENT
   Terminal checks:
   - Transaction amount vs. floor limit
   - Offline transaction counter
   - Velocity checks
   - Random online forcing (issuer-configurable)
   
   Decision: OFFLINE or ONLINE

8. CARD ACTION ANALYSIS (1st Generate AC)
   Terminal:  GENERATE AC command (with CDOL1 data)
   Card:      Analyzes transaction risk
              
   Returns Cryptogram + Card Action:
   - AAC (Application Authentication Cryptogram) = DECLINE
   - TC (Transaction Certificate) = OFFLINE APPROVAL
   - ARQC (Authorization Request Cryptogram) = GO ONLINE
   
   Cryptogram = encrypted transaction data
   (PAN, amount, date, ATC, unpredictable number)

9. ONLINE AUTHORIZATION (if ARQC)
   Terminal:  Builds ISO 8583 0100 message
              - Includes ARQC in DE55 (EMV data)
              - Includes card & terminal capabilities
   
   Network:   Routes to issuer
   
   Issuer:    - Decrypts ARQC (shared secret key)
              - Validates cryptogram
              - Checks CVV/iCVV
              - Fraud scoring
              - Balance check
              - Generates ARPC (Auth Response Cryptogram)
   
   Response:  ISO 8583 0110
              - DE39: Response code
              - DE38: Auth code
              - DE55: ARPC + optional issuer scripts

10. CARD ACTION ANALYSIS (2nd Generate AC)
    Terminal:  GENERATE AC command (with CDOL2 data)
               - Includes issuer response, ARPC
    
    Card:      Verifies ARPC (proves issuer approved)
               Returns final cryptogram:
               - TC (Transaction Certificate) = APPROVED
               - AAC (Application Auth Cryptogram) = DECLINED

11. COMPLETION
    Terminal:  Prints receipt, displays result
    Card:      Increments transaction counter (ATC)
    
    Post-transaction processing:
    - Store transaction log
    - Send issuer script results (if any)
    - Batch clearing at end of day


CONTACTLESS TRANSACTION (NFC) - SIMPLIFIED
────────────────────────────────────────────────────────

1. Card Detection (14443 Type A/B activation)
2. Application Selection (Rapid PPSE)
3. GET PROCESSING OPTIONS (includes all data)
4. READ RECORD (only if needed, often skipped)
5. Risk Management (terminal + card)
6. Generate AC (single step)
   - If under CVM limit: Offline TC (instant approval)
   - If over limit: ARQC (go online) or PIN required
7. Complete transaction (< 500ms total)

Key Difference: Contactless optimized for speed
- Fewer round-trips
- Data pre-staged
- Offline approval common for low values
```

### EMV Data Elements (Tags)

EMV uses TLV (Tag-Length-Value) encoding for data elements:

```
TLV Structure:
┌─────┬────────┬─────────────────┐
│ Tag │ Length │     Value       │
└─────┴────────┴─────────────────┘

Example:
9F02 06 000000010000
│    │  └─ Value: $100.00 (6 bytes)
│    └─ Length: 6 bytes
└─ Tag: Amount, Authorized

Tag encoding:
- 1-2 bytes for tag
- 1-3 bytes for length (DER encoding)
- Variable bytes for value
```

**Critical EMV Tags:**

| Tag | Name | Description | Source |
|-----|------|-------------|--------|
| **9F02** | Amount, Authorized | Transaction amount | Terminal |
| **9F03** | Amount, Other | Cashback amount | Terminal |
| **9F10** | Issuer Application Data | Issuer-specific data | Card |
| **9F26** | Application Cryptogram | ARQC/TC/AAC | Card |
| **9F27** | Cryptogram Information Data | Cryptogram type & reason | Card |
| **9F33** | Terminal Capabilities | Terminal supported features | Terminal |
| **9F34** | CVM Results | Cardholder verification outcome | Terminal |
| **9F35** | Terminal Type | Terminal category (POS, ATM, etc.) | Terminal |
| **9F36** | Application Transaction Counter | Card transaction counter | Card |
| **9F37** | Unpredictable Number | Terminal random number | Terminal |
| **9F41** | Transaction Sequence Counter | Terminal transaction count | Terminal |
| **9F66** | Terminal Transaction Qualifiers | Terminal decision (contact/contactless) | Terminal |
| **5F2A** | Transaction Currency Code | ISO 4217 currency | Terminal |
| **82** | Application Interchange Profile | Card capabilities (DDA, CDA, etc.) | Card |
| **84** | Dedicated File Name | Application ID (AID) | Card |
| **95** | Terminal Verification Results | Terminal risk checks | Terminal |
| **9A** | Transaction Date | YYMMDD | Terminal |
| **9C** | Transaction Type | Purchase, cash, refund | Terminal |

### EMV Cryptogram Generation

The Application Cryptogram is the heart of EMV security:

```
CRYPTOGRAM GENERATION (ARQC Example)
────────────────────────────────────────────────────────

Input Data (from CDOL):
- Amount Authorized (9F02): 000000010000
- Amount Other (9F03): 000000000000
- Terminal Country Code: 0840 (US)
- Transaction Currency Code: 0840 (USD)
- Transaction Date (9A): 260516
- Transaction Type (9C): 00 (purchase)
- Unpredictable Number (9F37): 12345678
- Application Transaction Counter (9F36): 0042
- Terminal Transaction Qualifiers (9F66): 26000000
- [Additional CDOL elements]

Concatenated: 
0000000100000000000000000840084026051600123456780042...

Encryption:
1. Derive session key from master key + ATC
   Session Key = Master Key XOR f(ATC, ATC)
   
2. Apply 3DES or AES encryption
   Cryptogram = 3DES(Session Key, Input Data)
   
3. Truncate to 8 bytes (64 bits)
   ARQC (9F26) = 1234567890ABCDEF

Issuer Validation:
1. Issuer has same master key (provisioned during personalization)
2. Derives session key using ATC from transaction
3. Decrypts cryptogram
4. Validates input data matches transaction
5. Generates ARPC (Authorization Response Cryptogram)
   ARPC = 3DES(Session Key, ARQC XOR Response Code)
   
Terminal/Card validates ARPC to ensure issuer approved
```

### Kernel Specifications

Different card brands use different contactless "kernels" (processing logic):

| Kernel | Brand | Specification | Key Features |
|--------|-------|---------------|--------------|
| **Kernel 1** | - | EMV Contactless (general) | Base specification |
| **Kernel 2** | Mastercard | M/Chip | PayPass, QR/CT (Quick VSDC/EMV CT) |
| **Kernel 3** | Visa | payWave | MSD (mag stripe) + qVSDC (quick VSDC) |
| **Kernel 4** | American Express | ExpressPay | Similar to Mastercard |
| **Kernel 5** | JCB | J/Speedy | Asia-focused |
| **Kernel 6** | Discover | D-PAS, Zip | US-focused |
| **Kernel 7** | UnionPay | QuickPass | China-focused, QR integration |

**Key Differences:**
- **Data flow**: Number of round-trips (Kernel 3 optimized for speed)
- **CVM limits**: Vary by kernel and terminal configuration
- **Offline capabilities**: Some support pure offline, others prefer online
- **Transaction limits**: Configured per kernel and acquirer

### EMV Liability Shift

The liability shift fundamentally changed fraud economics:

**Pre-EMV (Magnetic Stripe):**
```
Counterfeit Fraud Liability:
┌─────────┐      Liability      ┌────────┐
│ Issuer  │◄────────────────────│Acquirer│
│  Bank   │                     │        │
└─────────┘                     └────────┘

Issuer bore fraud loss (card holder not liable)
```

**Post-EMV:**
```
Scenario 1: Both EMV-capable, chip used
┌─────────┐                     ┌────────┐
│ Issuer  │  No counterfeit     │Acquirer│
│  Bank   │  (chip can't clone) │        │
└─────────┘                     └────────┘
Fraud nearly eliminated

Scenario 2: EMV card, non-EMV terminal
┌─────────┐      Liability      ┌────────┐
│ Issuer  │─────────────────────►│Acquirer│
│  Bank   │                     │/Merchant│
└─────────┘                     └─────────┘
Merchant liable (failed to use chip)

Scenario 3: Non-EMV card, EMV terminal
┌─────────┐      Liability      ┌────────┐
│ Issuer  │◄────────────────────│Acquirer│
│  Bank   │                     │        │
└─────────┘                     └────────┘
Issuer liable (failed to issue chip card)
```

**Liability Shift Dates:**
- **Europe**: 2005
- **Canada**: 2010
- **Latin America**: 2012-2015
- **US**: October 2015 (POS), October 2017 (AFD/fuel)
- **Asia Pacific**: 2015-2018 (varied by country)

**Impact:**
- Counterfeit fraud migrated from EMV to non-EMV countries
- US saw fraud spike 2013-2015, then rapid decline post-shift
- Card-not-present fraud increased (fraud didn't disappear, it shifted)

---

## 3.5 Tokenization

Tokenization replaces sensitive payment credentials (PAN) with non-sensitive equivalents (tokens), reducing PCI scope and improving security and authorization rates.

### Network Tokenization vs. PCI Tokenization

| Aspect | Network Tokenization | PCI Tokenization (Vault) |
|--------|----------------------|--------------------------|
| **Provider** | Visa VTS, Mastercard MDES | Merchant/PSP-operated vault |
| **Scope** | Global, issuer-integrated | Single merchant/PSP |
| **Token Format** | PAN-like (passes BIN routing) | Arbitrary format |
| **Authorization** | Network/issuer aware | Network/issuer unaware (must detokenize first) |
| **Auth Rates** | Higher (issuer context) | Lower (looks like new card) |
| **Cryptogram** | Dynamic per transaction | Not applicable |
| **Lifecycle** | Network-managed | Merchant-managed |
| **Use Case** | Digital wallets, card-on-file | PCI scope reduction |

### Network Tokenization Architecture

```
TOKEN PROVISIONING FLOW (Visa VTS Example)
────────────────────────────────────────────────────────

1. TOKEN REQUEST
   [Mobile Wallet]
        │
        │ 1. User adds card to Apple Pay
        │ 2. Wallet requests token
        │
        ▼
   [Token Service Provider / Wallet Provider]
        │
        │ 3. Token request to VTS
        │    - PAN
        │    - Device fingerprint
        │    - Token requestor ID
        │
        ▼
   [Visa Token Service (VTS)]
        │
        │ 4. Validate request
        │ 5. Generate token (looks like PAN)
        │    Example: 4895370123456789
        │    (Visa BIN, but unique token)
        │ 6. Request issuer approval
        │
        ▼
   [Issuer]
        │
        │ 7. Risk analysis
        │    - Device fingerprint
        │    - Cardholder history
        │    - Fraud scoring
        │ 8. OTP via SMS/app (if required)
        │ 9. Approve or decline
        │
        │ 10. Token approved
        │
        ▼
   [VTS]
        │
        │ 11. Map Token ↔ PAN in vault
        │ 12. Assign Token to device/merchant
        │
        ▼
   [Mobile Wallet]
        │
        │ 13. Store token + cryptographic keys
        │ 14. Display last 4 of token to user
        │
        ▼
   [User Device] → Ready for payment


TRANSACTION FLOW WITH TOKEN
────────────────────────────────────────────────────────

   [Customer] taps phone at POS
        │
        ▼
   [Terminal]
        │ Receives:
        │ - Token (4895370123456789)
        │ - Cryptogram (unique per transaction)
        │ - Terminal data
        │
        ▼
   [Acquirer]
        │ Builds ISO 8583 0100
        │ - Token in DE2
        │ - Cryptogram in DE55
        │
        ▼
   [Visa Network]
        │
        │ 1. Recognizes token BIN
        │ 2. Routes to VTS for detokenization
        │
        ▼
   [VTS]
        │
        │ 3. Lookup token → PAN
        │ 4. Validate cryptogram
        │ 5. Check token status (active?)
        │ 6. Check device binding (correct device?)
        │ 7. Replace token with PAN in message
        │ 8. Add token assurance level (TAL)
        │    - High: cryptogram validated
        │    - Medium: token validated, no crypto
        │    - Low: token only
        │
        ▼
   [Visa Network]
        │ Routes to issuer with PAN
        │ (issuer sees both token and PAN)
        │
        ▼
   [Issuer]
        │
        │ Authorization decision
        │ - Sees token metadata
        │ - Higher confidence (TAL)
        │ - Better fraud scoring
        │ → Higher approval rates
        │
        ▼
   [Response flows back with auth code]
```

### Token Types

| Token Type | Use Case | Binding | Lifecycle | Example |
|------------|----------|---------|-----------|---------|
| **Device Token** | Mobile wallets (Apple Pay, Google Pay) | Specific device + SE (Secure Element) | Device-bound, de-provision on device loss | In-store NFC payments |
| **E-commerce Token** | Online checkout, stored credentials | Domain-bound (merchant) | Merchant-specific, long-lived | Amazon, Netflix subscriptions |
| **Merchant Token** | Card-on-file, recurring billing | Merchant-bound | Merchant-specific, managed lifecycle | Utility bills, SaaS |
| **Cloud Token** | HCE (Host Card Emulation), no SE | Cloud-based, device-agnostic | Multi-device, cloud-managed | Samsung Pay (MST mode) |

### Token Lifecycle Management

```
TOKEN LIFECYCLE
────────────────────────────────────────────────────────

1. PROVISIONING
   - Request token
   - Issuer approval (yellow path/green path)
   - Token issued
   - Keys provisioned

2. ACTIVE
   - Token used for transactions
   - Cryptogram generation
   - PAN remains secure

3. SUSPEND (temporary)
   - Device lost, pending recovery
   - Transactions declined
   - Can reactivate

4. RESUME
   - Device recovered
   - Reactivate token
   - Transactions resume

5. DELETE / DE-PROVISION
   - Device permanently lost
   - User removed payment method
   - Token permanently revoked
   - New token required for re-provisioning

6. UNDERLYING ACCOUNT CHANGES
   - PAN expired → Token remains valid
   - PAN reissued → Token automatically updated
   - Card lost/stolen → All tokens suspended
   
   Benefit: User doesn't update tokens in all apps/devices
```

### Token Cryptogram Generation

Network tokens include dynamic cryptograms (similar to EMV):

```
CRYPTOGRAM GENERATION (Apple Pay Example)
────────────────────────────────────────────────────────

Input:
- Token PAN: 4895370123456789
- Amount: $100.00
- Currency: USD
- Transaction counter (ATC): 0042
- Unpredictable number: 12345678
- Terminal data

Keys (provisioned during token creation):
- Device Master Key (unique per device)
- Token Master Key (unique per token)

Process:
1. Derive session key
   Session Key = KDF(Device Master Key, ATC)
   
2. Concatenate input data
   Data = Token + Amount + Currency + ATC + UN + ...
   
3. Encrypt
   Cryptogram = 3DES or AES (Session Key, Data)
   
4. Include in EMV data (DE55, Tag 9F26)

Validation (at VTS):
- VTS has same device/token keys (from provisioning)
- Decrypts cryptogram
- Validates transaction data
- Verifies ATC is sequential (replay protection)
- Returns validation result to issuer

Result: Issuer has high confidence transaction is legitimate
```

### Token Assurance Levels (TAL)

Visa and Mastercard provide Token Assurance Levels to issuers:

| Level | Description | Confidence | Auth Rate Impact |
|-------|-------------|------------|------------------|
| **High** | Cryptogram validated, device authenticated, ATC verified | Very High | +10-15% approval rate |
| **Medium** | Token validated, no cryptogram (e.g., legacy POS) | Medium | +5-8% approval rate |
| **Low** | Token present, minimal validation | Low | +2-3% approval rate |
| **None** | PAN used, no tokenization | Baseline | Baseline |

### Tokenization Benefits

**For Merchants:**
- **Reduced PCI scope**: Token not sensitive, easier compliance
- **Higher auth rates**: Issuers trust tokens more (less fraud)
- **Reduced cart abandonment**: Fewer false declines
- **Account updater**: Network automatically updates expired cards
- **Cross-device**: Tokens work across devices (for cloud tokens)

**For Issuers:**
- **Lower fraud**: Cryptograms prevent replay attacks
- **Better risk signals**: Device, merchant, token type inform fraud models
- **Lifecycle control**: Suspend/resume tokens without reissuing cards
- **Reduced call center**: Fewer "my card doesn't work" calls

**For Networks:**
- **New revenue**: Token service fees (~$0.01-0.02 per transaction)
- **Competitive differentiation**: Better token service = more volume
- **Data insights**: Token usage patterns inform network strategies

### Visa Token Service (VTS) vs. Mastercard MDES

| Feature | Visa VTS | Mastercard MDES (Digital Enablement Service) |
|---------|----------|---------------------------------------------|
| **Launch** | 2014 | 2014 |
| **Token Format** | PAN-like (4xxxx...) | PAN-like (5xxxx...) |
| **Cryptogram** | Yes (dynamic) | Yes (dynamic) |
| **Token Types** | Device, e-commerce, merchant | Payment, Device, Cloud |
| **Assurance Levels** | 3 levels (High/Med/Low) | Similar, with Digital Transaction ID (DT ID) |
| **Account Updater** | Automatic | Automatic (Automatic Billing Updater) |
| **APIs** | VTS API | MDES API |
| **Adoption** | Apple Pay, Google Pay, Samsung Pay, all major wallets | Same |

---

## 3.6 3D Secure (3DS)

3D Secure is an authentication protocol designed to add security to card-not-present (CNP) transactions. Version 2.x dramatically improved user experience while meeting Strong Customer Authentication (SCA) requirements under PSD2.

### 3DS 1.0 vs. 3DS 2.x

| Aspect | 3DS 1.0 (3D Secure 1) | 3DS 2.0/2.1/2.2 |
|--------|------------------------|------------------|
| **Launch** | 1999 (Visa: "Verified by Visa", MC: "SecureCode") | 2016 |
| **User Experience** | Full-page redirect, password | Invisible (frictionless) or biometric |
| **Mobile Support** | Poor (not designed for mobile) | Native mobile SDK support |
| **Data Fields** | ~15 fields | 150+ fields (rich context) |
| **Risk-Based Auth** | Limited | Full risk-based decisioning |
| **Abandonment Rate** | 10-30% (poor UX) | 1-5% (improved UX) |
| **PSD2 SCA Compliant** | No | Yes |
| **Protocol** | Browser-based, synchronous | Asynchronous, app-based capable |

### 3DS 2.x Protocol Flow

```
3DS 2.X TRANSACTION FLOW
────────────────────────────────────────────────────────

FRICTIONLESS FLOW (80-95% of transactions)
────────────────────────────────────────────────────────

[Cardholder] enters card on merchant site
      │
      ▼
[Merchant / 3DS Requestor]
      │
      │ 1. Collect transaction data:
      │    - PAN, amount, currency
      │    - Device data (IP, fingerprint, browser)
      │    - Shipping address, email
      │    - Order history
      │
      ▼
[3DS Server] (Merchant's or PSP's)
      │
      │ 2. Build AReq (Authentication Request)
      │    - 100+ data fields
      │    - Device fingerprint
      │    - Transaction risk indicators
      │
      ▼
[3DS Directory Server] (DS - operated by network)
      │
      │ 3. Lookup card BIN
      │ 4. Identify issuer's ACS
      │ 5. Route AReq to ACS
      │
      ▼
[ACS - Access Control Server] (Issuer's 3DS system)
      │
      │ 6. Risk analysis:
      │    - Transaction amount
      │    - Device fingerprint match?
      │    - Cardholder behavior
      │    - Fraud scoring
      │    - Merchant risk
      │
      │ 7. Decision: FRICTIONLESS APPROVAL
      │    (Low risk, no challenge needed)
      │
      │ 8. Build ARes (Authentication Response)
      │    - transStatus: Y (authenticated)
      │    - authenticationValue (CAVV/AAV)
      │    - eci (Electronic Commerce Indicator)
      │
      ▼
[3DS Directory Server]
      │ 9. Route ARes to 3DS Server
      ▼
[3DS Server]
      │ 10. Validate ARes
      │ 11. Extract CAVV
      ▼
[Merchant]
      │
      │ 12. Proceed to authorization
      │     ISO 8583 with CAVV in DE55
      │
      ▼
[Issuer Authorization]
      │ 13. Validates CAVV
      │ 14. Approves transaction
      │ 15. LIABILITY SHIFTED TO ISSUER
      │
      ▼
[Transaction Approved] ✓


CHALLENGE FLOW (5-20% of transactions)
────────────────────────────────────────────────────────

[Steps 1-6 same as above]
      │
      │ 7. Decision: CHALLENGE REQUIRED
      │    (High risk, need cardholder verification)
      │
      │ 8. Build ARes with challenge
      │    - transStatus: C (challenge required)
      │    - acsURL (challenge page URL)
      │    - challenge data
      │
      ▼
[3DS Server]
      │ 9. Receives challenge response
      │ 10. Prepare challenge interaction
      ▼
[Merchant / Browser]
      │
      │ 11. Open iframe or redirect to ACS
      │     (acsURL from ARes)
      │
      ▼
[ACS Challenge Page]
      │
      │ 12. Present challenge to cardholder:
      │     - SMS OTP
      │     - App push notification (biometric)
      │     - Security question
      │     - Issuer app authentication
      │
      ▼
[Cardholder] completes challenge
      │
      ▼
[ACS]
      │ 13. Validate challenge response
      │ 14. Build RReq (Results Request)
      │     - transStatus: Y or N
      │     - CAVV (if authenticated)
      │
      ▼
[3DS Directory Server]
      │ 15. Route RReq to 3DS Server
      ▼
[3DS Server]
      │ 16. Build RRes (Results Response)
      │ 17. Return to merchant
      ▼
[Merchant]
      │
      │ 18. If authenticated (Y):
      │     - Proceed with authorization + CAVV
      │     - Liability shift
      │
      │ 19. If not authenticated (N):
      │     - Decline or proceed at risk
      │     - NO liability shift
      │
      ▼
[Authorization flows as above]
```

### 3DS Message Types

| Message | Direction | Purpose | Key Fields |
|---------|-----------|---------|------------|
| **AReq** (Authentication Request) | Merchant → ACS | Initiate authentication | Device data, transaction details, merchant info |
| **ARes** (Authentication Response) | ACS → Merchant | Authentication result or challenge | transStatus (Y/N/C/R), CAVV, eci, challengeURL |
| **CReq** (Challenge Request) | Browser → ACS | Submit challenge data | OTP, biometric result |
| **CRes** (Challenge Response) | ACS → Browser | Challenge result | Success or failure |
| **RReq** (Results Request) | ACS → Merchant | Final authentication result (post-challenge) | transStatus, CAVV |
| **RRes** (Results Response) | Merchant → ACS | Acknowledgment | Receipt confirmation |

### Transaction Status Values

| Status | Description | Meaning | Liability Shift? |
|--------|-------------|---------|-----------------|
| **Y** | Authenticated | Cardholder authenticated successfully | Yes |
| **N** | Not Authenticated | Authentication failed | No |
| **U** | Unable to Authenticate | Technical issue, ACS unavailable | No (but attempt liability shift possible) |
| **A** | Attempted | Authentication attempted but not completed | Possible (if issuer supports) |
| **C** | Challenge Required | Further cardholder interaction needed | Pending (wait for RReq) |
| **R** | Rejected | Transaction rejected by issuer | No |

### Key Data Elements in 3DS 2.x

3DS 2.x supports 150+ data fields. Key categories:

**Device Information:**
- Browser user agent
- Browser accept headers
- IP address
- Screen resolution
- Time zone
- Language
- JavaScript enabled?
- Java enabled?
- Color depth

**Transaction Information:**
- Transaction amount
- Currency
- Transaction date/time
- Purchase category (goods, services, etc.)
- Delivery timeframe
- Pre-order indicator
- Shipping address
- Billing address match

**Cardholder Account Information:**
- Account age with merchant
- Last password change
- Number of transactions last 6 months
- Number of add card attempts last 24 hours
- Number of purchases last 6 months
- Suspicious activity indicator

**Merchant Risk Indicators:**
- Delivery address indicator (new, same as billing, etc.)
- Delivery email address
- Purchase indicator (first time, merchandise available, etc.)
- Re-order indicator
- Shipping address age

**This rich data enables ACS to make accurate risk decisions WITHOUT challenging the cardholder.**

### Strong Customer Authentication (SCA) under PSD2

**PSD2 Requirements (EU regulation, effective Sept 2019):**

SCA requires TWO of THREE factors:
1. **Knowledge**: Something the cardholder knows (password, PIN)
2. **Possession**: Something the cardholder has (phone, token device)
3. **Inherence**: Something the cardholder is (biometric)

**Exemptions from SCA:**
- **Low-value transactions**: Under €30 (and <€100 cumulative or <5 txns since last SCA)
- **Trusted beneficiary**: Merchant whitelisted by cardholder
- **Transaction Risk Analysis (TRA)**: Low-fraud merchants (<0.13% fraud rate)
  - Up to €100 if fraud <0.13%
  - Up to €250 if fraud <0.06%
  - Up to €500 if fraud <0.01%
- **Corporate cards**: B2B payments
- **Recurring subscriptions**: After initial SCA
- **Mail/Telephone Order (MOTO)**: Not customer-initiated

**3DS 2.x Implements SCA:**
- Frictionless + TRA = exemption applied
- Challenge flow = SCA performed (OTP + device = 2 factors)

### CAVV/AAV (Cardholder Authentication Verification Value)

The CAVV is a cryptographic value proving authentication occurred:

```
CAVV GENERATION
────────────────────────────────────────────────────────

Input (at ACS):
- PAN
- Amount
- Currency
- Transaction date/time
- Authentication result
- ACS transaction ID

Key:
- ACS Master Key (shared with issuer)

Process:
1. Concatenate input data
2. Encrypt with ACS key
   CAVV = Hash(ACS_Key, Input_Data)
3. Encode as Base64 (20 bytes typically)

Example CAVV:
AAABCZIhcQAAAABZlyFxAAAAAAA=

Transmission:
- Included in ARes (3DS response)
- Merchant includes in authorization (ISO 8583 DE55)
- Issuer validates CAVV to confirm authentication

Validation:
- Issuer decrypts CAVV
- Verifies transaction data matches
- Confirms ACS identity (shared key)
- Approves if valid → LIABILITY SHIFT
```

### ECI (Electronic Commerce Indicator)

ECI values indicate authentication status:

**Visa:**
| ECI | Description | Liability Shift? |
|-----|-------------|------------------|
| **05** | 3DS authenticated, CAVV present | Yes |
| **06** | 3DS attempted, CAVV may be present | Possible (issuer discretion) |
| **07** | Non-3DS transaction | No |

**Mastercard:**
| ECI | Description | Liability Shift? |
|-----|-------------|------------------|
| **02** | 3DS authenticated, CAVV present | Yes |
| **01** | 3DS attempted, CAVV may be present | Possible (issuer discretion) |
| **00** | Non-3DS transaction | No |

---

## 3.7 Payment Processors and Gateways

The payment processing landscape involves multiple roles and entities, often with overlapping functions. Understanding the distinctions is critical for architecture decisions.

### Processor Landscape

**Global Leaders:**

| Processor | Parent Company | Brands | Processing Volume (2025) | Geographic Strength |
|-----------|----------------|--------|---------------------------|---------------------|
| **FIS** | Fidelity National Information Services | Worldpay, FIS Global | $9.5T+ | Global, especially Americas |
| **Fiserv** | - | First Data, Clover, Carat | $4.3T+ | Global, merchant acquiring focus |
| **TSYS** | Global Payments | TSYS, Netspend | $2.8T+ | US-heavy, card issuing strong |
| **Adyen** | - | Adyen | $1.2T+ | Europe, global growth |
| **Stripe** | - | Stripe | $1.1T+ | Global, dev-friendly |
| **PayPal** | - | PayPal, Braintree, Venmo | $1.4T+ | Global, wallet-focused |
| **Square** | Block | Square, Cash App | $0.2T+ | US SMB-focused |
| **Checkout.com** | - | Checkout.com | $0.5T+ | Europe, global expansion |

### Role Definitions

```
ROLE SEPARATION
────────────────────────────────────────────────────────

┌─────────────┐
│  MERCHANT   │ Accepts payments
└──────┬──────┘
       │
       │ Integrate via API/SDK
       │
       ▼
┌─────────────┐
│   GATEWAY   │ Front-end: Tokenization, fraud, routing
└──────┬──────┘ Examples: Stripe, Braintree, Adyen
       │
       │ Route to processor
       │
       ▼
┌─────────────┐
│  PROCESSOR  │ Back-end: Authorization, clearing, settlement
└──────┬──────┘ Examples: First Data, TSYS, FIS
       │
       │ Route to network
       │
       ▼
┌─────────────┐
│  ACQUIRER   │ Legal entity, network member, settlement bank
└──────┬──────┘ Examples: Bank of America Merchant Services, Chase Paymentech
       │
       │ Send to network
       │
       ▼
┌─────────────┐
│   NETWORK   │ Route to issuer
└─────────────┘ Visa, Mastercard, etc.


COMMON INTEGRATIONS
────────────────────────────────────────────────────────

1. Full-Stack Processor (FIS, Fiserv):
   Merchant → Processor (includes gateway, acquiring, processing)
   
2. Gateway + Processor (Stripe):
   Merchant → Gateway/Processor (Stripe)
   
3. Gateway + Separate Processor:
   Merchant → Gateway → Processor → Acquirer
   
4. Direct Acquirer Relationship:
   Merchant → Acquirer (bank) → Processor → Network
   
5. PayFac Model:
   Sub-merchant → PayFac → Processor → Network
```

### Front-End vs. Back-End Processing

| Function | Front-End Processor | Back-End Processor |
|----------|---------------------|---------------------|
| **Primary Role** | Merchant-facing integration | Network-facing integration |
| **Services** | Tokenization, fraud, routing, reporting | Authorization, clearing, settlement, chargeback |
| **Integration** | API, SDK, hosted checkout | ISO 8583, network protocols |
| **Examples** | Stripe, Braintree, Adyen | First Data, TSYS, FIS |
| **Merchant Control** | High (merchant direct relationship) | Low (usually via acquirer) |
| **Switching Cost** | Medium (API integration) | High (affects settlement) |

### Processor Selection Criteria

| Criterion | Considerations | Weight |
|-----------|----------------|--------|
| **Geographic Coverage** | Acquiring in target markets, local payment methods | High |
| **Card Network Relationships** | Direct relationships with Visa/MC, qualification for best rates | High |
| **Technology Platform** | API quality, documentation, SDKs, webhooks | High |
| **Pricing** | Interchange++, blended, or custom; transparency | High |
| **Fraud Tools** | Machine learning, 3DS, velocity checks, rules engine | Medium-High |
| **Reporting** | Real-time dashboards, data exports, reconciliation | Medium |
| **Settlement Speed** | T+0, T+1, T+2, T+3 | Medium |
| **Chargeback Management** | Dispute tools, representment automation | Medium |
| **Compliance** | PCI certification, SOC 2, local regulations | High |
| **Integrations** | ERP, accounting, POS, e-commerce platforms | Medium |
| **Support** | 24/7, dedicated account manager, technical depth | Medium |
| **Stability** | Financial health, uptime SLA, disaster recovery | High |

### ISO vs. PayFac Model

**ISO (Independent Sales Organization):**
```
Traditional Model
────────────────────────────────────────────────────────

[ISO/Reseller]
     │
     │ Refers merchant
     │ (underwriting, onboarding)
     │
     ▼
[Acquirer/Bank]
     │
     │ Direct relationship with merchant
     │ (merchant has own MID - Merchant ID)
     │
     ▼
[Processor] → [Network]

Characteristics:
- Each merchant underwritten individually
- Onboarding: days to weeks
- ISO earns referral commission (residuals)
- Merchant settles directly with acquirer
- Merchant liable for chargebacks (reserves held)
```

**PayFac (Payment Facilitator):**
```
Aggregator Model
────────────────────────────────────────────────────────

[Sub-merchants] (100s-1000s)
     │
     │ Instant onboarding (minutes)
     │
     ▼
[PayFac] (Stripe, Square, PayPal, Shopify Payments)
     │
     │ Master Merchant ID (MMID)
     │ PayFac underwrites & assumes risk
     │
     ▼
[Acquirer/Bank]
     │
     ▼
[Processor] → [Network]

Characteristics:
- Sub-merchants onboarded instantly
- PayFac underwrites (KYC, risk)
- PayFac holds chargeback liability
- PayFac settles to sub-merchants
- Higher fees but instant activation
- Platform business model (Shopify, Etsy, etc.)
```

**Comparison:**

| Aspect | ISO Model | PayFac Model |
|--------|-----------|--------------|
| **Onboarding Time** | Days to weeks | Minutes to hours |
| **Underwriting** | Acquirer underwrites each merchant | PayFac underwrites |
| **Merchant ID** | Individual MID per merchant | Sub-merchant under MMID |
| **Liability** | Merchant holds chargeback liability | PayFac holds liability |
| **Settlement** | Direct acquirer to merchant | PayFac to sub-merchant |
| **Fees** | Lower (interchange++) | Higher (blended + platform fee) |
| **Use Case** | Large merchants, negotiated rates | Marketplaces, SaaS platforms, SMBs |

---

## 3.8 Interchange and Fee Economics

Interchange fees represent the largest component of merchant processing costs and the primary revenue source for issuing banks.

### Interchange Fee Components

```
TRANSACTION FEE BREAKDOWN ($100 Purchase)
────────────────────────────────────────────────────────

Sale Amount:              $100.00

Network Fees:
  Interchange (to issuer)  $1.80   (1.80%)
  Assessment (to network)  $0.14   (0.14%)
  Network Auth Fee         $0.02   (fixed)
                          ─────────────────
  Total Network Costs:     $1.96   (1.96%)

Acquirer/Processor Markup:
  Processor Fee            $0.10   (0.10%)
  Acquirer Margin          $0.14   (0.14%)
                          ─────────────────
  Total Markup:            $0.24   (0.24%)

Merchant Discount Rate:    $2.20   (2.20%)
                          ═════════════════

Merchant Receives:        $97.80
```

### Interchange Determination

Interchange rates vary based on:

**Card Type:**
| Card Type | Typical Interchange | Rationale |
|-----------|---------------------|-----------|
| **Debit (regulated, US)** | 0.05% + $0.21 | Durbin Amendment cap |
| **Debit (unregulated, US)** | 0.70% + $0.15 | Small bank/prepaid |
| **Credit (consumer, rewards)** | 1.65% - 2.60% | Funds rewards programs |
| **Credit (consumer, non-rewards)** | 1.45% - 2.00% | Lower cost to issuer |
| **Commercial / Corporate** | 2.20% - 2.95% | Higher credit risk, B2B benefits |
| **Premium / Platinum** | 2.40% - 3.25% | Luxury rewards, high-net-worth |

**Transaction Characteristics:**
- **Card-present (CP)**: Lower risk → lower interchange (1.50-2.00%)
- **Card-not-present (CNP)**: Higher risk → higher interchange (2.00-2.60%)
- **E-commerce**: Mid-range with 3DS → potential discount
- **Recurring billing**: Lower than ad-hoc CNP
- **Keyed entry**: Highest risk, highest interchange

**Merchant Category:**
- **Supermarkets**: Lower interchange (negotiated, high volume)
- **Gas stations**: Specific interchange tiers
- **Utilities**: Lower interchange (essential services)
- **Restaurants**: Standard rates
- **Travel/Lodging**: Higher interchange (chargeback risk)

**Network Qualification:**
- **EMV chip**: Lower interchange (liability shift)
- **Contactless**: Often qualifies for lowest rates
- **Signature**: Higher than PIN in some markets
- **AVS + CVV**: Lowers CNP interchange
- **3DS authenticated**: Lower interchange (liability shift)

### Interchange Categories (Visa US Example)

| Category | Card Type | Transaction Type | Qualification | Rate |
|----------|-----------|------------------|---------------|------|
| **CPS Retail** | Consumer Credit | In-person, EMV | Settle within 1 day, AVS, EMV | 1.51% + $0.10 |
| **CPS Retail 2** | Consumer Credit | In-person, mag stripe | Settle within 1 day, signature | 1.65% + $0.10 |
| **CPS Card Not Present** | Consumer Credit | Online, phone | AVS match, settle quickly | 1.80% + $0.10 |
| **CPS E-commerce** | Consumer Credit | Online, 3DS | 3DS authenticated, AVS | 1.65% + $0.10 |
| **CPS Retail Debit** | Debit (regulated) | In-person, PIN/signature | EMV, settle quickly | 0.05% + $0.21 |
| **CPS Supermarket** | Consumer Credit | Grocery, EMV | EMV, low average ticket | 1.19% + $0.10 |
| **CPS Rewards 1** | Premium Rewards | In-person, EMV | EMV, settle quickly | 1.65% + $0.10 |
| **CPS Rewards 2** | Premium Rewards | In-person, fallback | Non-EMV or slow settlement | 2.10% + $0.10 |
| **Commercial Data Rate 1** | Business card | Any | Level 2/3 data provided | 2.20% + $0.10 |
| **Commercial Data Rate 3** | Business card | Any | No Level 2/3 data | 2.95% + $0.10 |

**Note**: Mastercard has similar but distinct categories (Merit I, II, III, etc.)

### Durbin Amendment Impact

**Regulation (US, 2011):**
- Caps debit interchange for banks with >$10B in assets
- Rate: 0.05% + $0.21 (+ optional $0.01 fraud adjustment)
- Applies to: Signature and PIN debit
- Does NOT apply to: Credit, prepaid, small bank debit

**Impact:**
```
Pre-Durbin (2010):
────────────────────────────────────────────────────────
$100 Debit Transaction
Interchange: $1.30 (1.30%)
Merchant cost: $1.50 (with acquirer markup)

Post-Durbin (2011+):
────────────────────────────────────────────────────────
$100 Debit Transaction (large bank)
Interchange: $0.26 (0.05% + $0.21 + $0.01)
Merchant cost: $0.45 (with acquirer markup)

SAVINGS TO MERCHANT: ~$1.00 per transaction
LOSS TO ISSUER: ~$1.00 per transaction

Issuer Response:
- Eliminated free checking accounts
- Reduced debit card rewards
- Increased fees on low-balance accounts
- Pushed customers to credit cards
```

### Assessment Fees (Network Fees)

**Visa:**
| Fee | Rate | Applied To |
|-----|------|------------|
| **Acquirer Processing Fee (APF)** | 0.14% | Transaction volume |
| **International Service Assessment (ISA)** | 1.00% | Cross-border volume |
| **Network Authorization Fee** | $0.0195 | Each authorization |
| **FANF (Fixed Acquirer Network Fee)** | $10,000-$100,000/year | Flat fee per acquirer |
| **Base II Network Fee** | $0.0025 | International transactions |

**Mastercard:**
| Fee | Rate | Applied To |
|-----|------|------------|
| **Assessment** | 0.13% | Transaction volume |
| **Network Authorization Fee** | $0.0195 | Each authorization |
| **Cross-Border Assessment** | 1.00% | Currency conversion |
| **Network Access and Brand Usage (NABU)** | $0.0025 | All transactions |
| **Location Fee (EMEA)** | Varies | Europe-specific |

### Merchant Discount Rate (MDR) Calculation

**Interchange++ Pricing (Transparent):**
```
MDR = Interchange + Network Fees + Processor Fee

Example:
Transaction: $100 consumer credit, card-present
─────────────────────────────────────────────────
Interchange:         $1.51   (1.51% + $0.10)
Visa Assessment:     $0.14   (0.14%)
Network Auth:        $0.02   (fixed)
Processor Markup:    $0.20   (0.20%)
─────────────────────────────────────────────────
Total MDR:           $1.87   (1.87%)

Merchant receives: $98.13
```

**Blended Pricing (Simple but opaque):**
```
MDR = Fixed rate regardless of card type

Example:
Blended Rate: 2.50% + $0.10
─────────────────────────────────────────────────
$100 transaction → $2.60 cost to merchant

Components hidden:
- Actual interchange: $1.51
- Actual network fees: $0.16
- Processor profit: $0.93 (customer doesn't see breakdown)
```

**Tiered Pricing (Common but misleading):**
```
Tiers:
- Qualified:     1.79% + $0.10  (best case: debit, card-present)
- Mid-Qualified: 2.49% + $0.15  (credit, card-present)
- Non-Qualified: 3.49% + $0.20  (rewards cards, CNP)

Problem: Processor defines tiers, not transparent
Most transactions fall into mid/non-qualified
```

### Interchange Optimization Strategies

**For Merchants:**

1. **Ensure EMV acceptance**: Lower CP interchange
2. **Capture AVS + CVV for CNP**: Qualify for better rates
3. **Implement 3DS**: Liability shift + lower interchange
4. **Settle quickly**: Within 1-2 days for best rates
5. **Provide Level 2/3 data**: For B2B, lower commercial card interchange
6. **Negotiate**: High-volume merchants can negotiate better rates
7. **Surcharge or cash discounts**: Pass costs to customer (where legal)
8. **Route debit to PIN**: Lower than signature debit in some cases
9. **Multi-currency**: Avoid dynamic currency conversion (DCC) markups

**Level 2/3 Data (B2B Optimization):**

| Level | Data Elements | Benefit |
|-------|---------------|---------|
| **Level 1** | Standard transaction data (PAN, amount, date) | Standard interchange |
| **Level 2** | + Tax amount, customer code, merchant postal code | ~0.50% lower B2B interchange |
| **Level 3** | + Line item detail, product codes, quantities, freight | ~1.00% lower B2B interchange |

Example: $1000 B2B transaction
- Level 1: 2.95% = $29.50
- Level 3: 1.95% = $19.50
- **Savings: $10.00 per transaction**

---

## Summary

Card network and authorization processing represents a complex, multi-party ecosystem operating at massive global scale:

- **Four-party model** (Visa/Mastercard) separates issuing, acquiring, and network roles, enabling competition and innovation
- **Transaction lifecycle** spans authorization (real-time, sub-second), clearing (batch, daily), and settlement (T+1 to T+3)
- **ISO 8583** provides the wire protocol for financial messages, with precise bitmaps and data elements defining every transaction
- **EMV chip technology** has dramatically reduced counterfeit fraud through cryptographic authentication and dynamic data
- **Tokenization** (Visa VTS, Mastercard MDES) replaces PANs with network tokens, improving security and authorization rates
- **3D Secure 2.x** enables frictionless authentication for card-not-present transactions while meeting SCA requirements
- **Processor landscape** includes full-stack providers (FIS, Fiserv), developer-focused platforms (Stripe, Adyen), and PayFac aggregators
- **Interchange economics** drive the industry, with rates varying by card type, merchant category, and transaction risk factors

For engineering leaders building payment systems, deep protocol-level understanding enables better architecture decisions, optimized transaction routing, effective fraud prevention, and cost management strategies.

**Key Architectural Principles:**
- Design for high availability (99.95%+) with sub-second latency targets
- Implement idempotency via STAN + date/time matching to handle retries
- Build comprehensive logging and reconciliation for three-phase lifecycle
- Leverage tokenization to reduce PCI scope and improve auth rates
- Implement 3DS 2.x for card-not-present with frictionless optimization
- Optimize interchange through EMV, Level 2/3 data, and fast settlement
- Plan for multi-processor routing and failover capabilities
- Monitor authorization rates, decline reasons, and chargeback ratios as key metrics

The card payment infrastructure represents decades of evolution, balancing fraud prevention, user experience, global interoperability, and economic incentives for all parties.

---

**Next**: [Part 4 - ACH, Wire Transfers & Bank-to-Bank Payment Rails](./04-ach-wire-bank-transfers.md)