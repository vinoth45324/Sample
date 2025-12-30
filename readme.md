# Aggregator Service

The Aggregator Service is a core microservice in the Twigg platform responsible for managing Account Aggregator (AA) consent flows, fetching financial data from Wealthscape APIs, and storing processed financial information.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [API Reference](#api-reference)
  - [Authenticated Endpoints](#authenticated-endpoints)
  - [Webhook Endpoints](#webhook-endpoints)
- [Data Flow](#data-flow)
- [External API Integrations](#external-api-integrations)
- [Database Models](#database-models)
- [Supported FI Types](#supported-fi-types)
- [Storage](#storage)
- [Configuration](#configuration)
- [Known Issues](#known-issues)

---

## Overview

The Aggregator Service handles:

1. **Consent Management** - Initiating and tracking AA consent journeys
2. **Data Fetching** - Retrieving financial data (transactions, account details) from Wealthscape
3. **Metrics Processing** - Fetching insights and storing calculated metrics
4. **Webhook Handling** - Processing consent and data availability notifications from Wealthscape

### Service Structure

```
aggregator_service/
├── main.py                         # FastAPI app entry point
├── routes/
│   ├── aggregator_routes.py        # User-facing APIs (authenticated)
│   └── webhook_routes.py           # Wealthscape webhook endpoints
└── service/
    └── aggregator_service.py       # Core business logic
```

---

## Architecture

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│  Aggregator Service  │────▶│   Wealthscape   │
└─────────────────┘     └──────────────────────┘     └─────────────────┘
                               │      │
                               ▼      ▼
                        ┌──────────┐ ┌─────┐
                        │PostgreSQL│ │ S3  │
                        └──────────┘ └─────┘
                               │
                               ▼
                        ┌──────────┐
                        │ Prefect  │
                        │(Workflows)│
                        └──────────┘
```

### Platform Support

The service supports two platforms (configurable via `FINFACTOR_PLATFORM` env var):

| Platform | Status | Description |
|----------|--------|-------------|
| **Wealthscape** | Primary | Modern AA platform with webhook support |
| **Finsense** | Legacy | Older platform requiring polling |

---

## API Reference

### Authenticated Endpoints

All endpoints under `/api/v1/aggregator` require Firebase authentication via the `get_current_user` dependency.

#### 1. Initiate Consent

```http
POST /api/v1/aggregator/consent/initiate
```

Initiates the Account Aggregator consent journey.

**Request Body:**
```json
{
  "redirect_url": "https://your-app.com/callback"
}
```

**Response:**
```json
{
  "finsense_consent_journey_url": "https://wealthscape.../aa-connect?session=..."
}
```

**Flow:**
1. Authenticates with Wealthscape (`/pfm/api/v2/channel-token`)
2. Subscribes user (`/pfm/api/v2/user-subscriptions`)
3. Submits consent request (`/pfm/api/v2/submit-consent-request-plus`)
4. Creates `Consent` record with status `REQUESTED`
5. Sets `User.data_status = "pending"`

---

#### 2. Refresh Consent Status

```http
GET /api/v1/aggregator/consent/refreshstatus
```

Read-only endpoint to check the latest consent status.

**Response:**
```json
{
  "consent_status": "Consent accepted. 1 active consent(s)."
}
```

> **Note:** For Wealthscape, this is read-only (no API calls). For Finsense, it polls the API since webhooks are not available.

---

#### 3. Get Consent Details

```http
GET /api/v1/aggregator/consent/details
```

Returns all consent details for the authenticated user.

**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "user_uid": "user-uuid",
      "consent_id": "consent-uuid",
      "consent_start": "2024-01-01T00:00:00",
      "consent_end": "2024-12-31T23:59:59",
      "fi_type": "DEPOSIT",
      "fip_id": "FIP001",
      "acc_type": "SAVINGS",
      "link_ref_number": "account-uuid",
      "masked_acc_number": "XXXX1234",
      "created_at": "2024-01-01T00:00:00",
      "updated_at": "2024-01-01T00:00:00"
    }
  ]
}
```

---

#### 4. Get Consent Details by FI Type

```http
GET /api/v1/aggregator/consent/details/{fi_type}
```

**Path Parameters:**
- `fi_type` - Financial Information type (e.g., `DEPOSIT`, `MUTUAL_FUNDS`)

---

#### 5. Fetch Data

```http
POST /api/v1/aggregator/data/fetch
```

Directly fetches data from Wealthscape and stores in the database.

**Response:**
```json
{
  "message": "Data fetched and stored successfully",
  "fi_types_processed": ["DEPOSIT", "MUTUAL_FUNDS"],
  "accounts_processed": 3,
  "transactions_fetched": 450,
  "account_summaries_stored": 3,
  "transactions_stored": 450
}
```

**Flow:**
1. Gets authentication token
2. Retrieves consented FI types from database
3. For each FI type, fetches linked accounts
4. For each account, fetches 365 days of statements
5. Stores `AccountSummary` and `Transaction` records
6. Uploads raw data to S3

---

#### 6. Fetch Metrics

```http
POST /api/v1/aggregator/metrics/fetch
```

Fetches insights from Wealthscape and stores as metrics.

**Response:**
```json
{
  "message": "Metrics fetched and stored successfully",
  "metrics": {
    "DEPOSIT": {
      "summary": {
        "totalBalance": 150000.00,
        "averageBalance": 125000.00,
        "totalDebit": 50000.00,
        "totalCredit": 75000.00,
        "averageMonthlyDebit": 12500.00
      },
      "trends": {
        "balance": [...],
        "debitByMonth": {...}
      },
      "breakdowns": {
        "debitByCategory": {...},
        "debitByCategoryByMonth": {...}
      },
      "period": {
        "start": "2024-01-01",
        "end": "2024-12-30"
      }
    }
  },
  "insights": {...}
}
```

**Insights Availability:**

| FI Type | Insights API | Analysis API | Net Worth API |
|---------|-------------|--------------|---------------|
| DEPOSIT | ✅ | ❌ | Balance only |
| MUTUAL_FUNDS | ✅ | ✅ | ✅ |
| ETF | ✅ | ❌ | ✅ |
| EQUITIES | ❌ | ❌ | ✅ |
| NPS | ❌ | ❌ | ✅ |

---

#### 7. Test Info (Development Only)

```http
GET /api/v1/aggregator/consent/test-info
```

Helper endpoint for testing - returns consent information needed for webhook testing.

---

### Webhook Endpoints

Webhook endpoints are under `/internal/webhook` and do not require user authentication (they use webhook token verification).

#### 1. Consent Webhook

```http
POST /internal/webhook/consent
```

Handles consent status changes from Wealthscape.

**Request Body:**
```json
{
  "uniqueIdentifier": "9876543210",
  "consentHandle": "consent-handle-uuid",
  "status": "ACTIVE",
  "consentId": "consent-id-uuid",
  "consentStartDate": "2024-01-01",
  "consentEndDate": "2024-12-31",
  "accounts": [
    { "accountId": "acc-uuid-1", "fiType": "DEPOSIT" },
    { "accountId": "acc-uuid-2", "fiType": "MUTUAL_FUNDS" }
  ]
}
```

**Supported Status Values:**
- `ACTIVE` - Consent accepted
- `REJECTED` - Consent rejected
- `REVOKED` - Consent revoked by user
- `EXPIRING_SOON` - Consent about to expire
- `EXPIRED` - Consent expired

**Processing (when status=ACTIVE):**
1. Updates `Consent` status to `ACCEPTED`
2. Sets `User.aa_consent_status = true`
3. Fetches linked accounts for all FI types
4. Creates `ConsentDetails` records
5. Creates `ConsentCompletionTracker` with expected account count
6. Creates `UserFITypeInsightsTracker` for each FI type
7. Uploads raw data to S3

---

#### 2. Data Webhook

```http
POST /internal/webhook/data
```

Handles data availability notifications from Wealthscape.

**Request Body:**
```json
{
  "uniqueIdentifier": "9876543210",
  "consentId": "consent-id-uuid",
  "consentHandle": "consent-handle-uuid",
  "accountId": "acc-uuid-1",
  "fiType": "DEPOSIT",
  "fiDataStatus": "SUCCESS",
  "dataType": "RAW",
  "dataOrigin": "AA",
  "fipId": "FIP001"
}
```

**Processing (when fiDataStatus=SUCCESS, dataType=RAW):**
1. Fetches account statement (365 days)
2. Stores `Transaction` records
3. Stores `AccountSummary` records
4. Updates `ConsentCompletionTracker.completed_accounts`
5. When all accounts processed, triggers Prefect workflow `process-insights-flow`

**Error Handling:**
- If `fiDataStatus=FAILED`, increments `failed_accounts` counter
- Tracks errors in `errMsg` and `errStage` fields

---

## Data Flow

### Complete Consent-to-Insights Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CONSENT INITIATION                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. User calls POST /consent/initiate                                   │
│  2. Service authenticates with Wealthscape                              │
│  3. Service subscribes user and submits consent request                 │
│  4. Returns AA journey URL to user                                      │
│  5. User completes consent in browser                                   │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                         CONSENT WEBHOOK                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  6. Wealthscape sends POST /webhook/consent with status=ACTIVE          │
│  7. Service fetches all linked accounts (unified API)                   │
│  8. Service fetches consent details per account                         │
│  9. Creates ConsentDetails, ConsentCompletionTracker records            │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                         DATA WEBHOOKS (per account)                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  10. Wealthscape sends POST /webhook/data for each account              │
│  11. Service fetches account statement (365 days)                       │
│  12. Stores transactions and account summaries                          │
│  13. Uploads raw data to S3                                             │
│  14. Updates completion tracker                                         │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                         INSIGHTS TRIGGER                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  15. When all accounts processed (completed + failed >= expected)       │
│  16. Triggers Prefect workflow "process-insights-flow"                  │
│  17. Workflow fetches and stores metrics                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## External API Integrations

### Wealthscape APIs

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/pfm/api/v2/channel-token` | POST | Authenticate and get bearer token |
| `/pfm/api/v2/user-subscriptions` | POST | Subscribe/upsert user |
| `/pfm/api/v2/submit-consent-request-plus` | POST | Initiate AA consent |
| `/pfm/api/v2/user-linked-accounts` | POST | Get all linked accounts (unified) |
| `/pfm/api/v2/{fi_type}/user-linked-accounts` | POST | Get FI-specific linked accounts |
| `/pfm/api/v2/{fi_type}/user-account-statement` | POST | Get account transactions |
| `/pfm/api/v2/account-consents-latest` | POST | Get consent details per account |
| `/pfm/api/v2/{fi_type}/insights` | POST | Get insights (DEPOSIT, MF, ETF) |
| `/pfm/api/v2/net-worth/insights` | POST | Get net worth summary |
| `/pfm/api/v2/mutual-fund/analysis` | POST | Get MF portfolio analysis |

### FI Type to Endpoint Mapping

| FI Type | Normalized Path |
|---------|-----------------|
| DEPOSIT | `/deposit/` |
| TERM_DEPOSIT | `/term-deposit/` |
| RECURRING_DEPOSIT | `/recurring-deposit/` |
| MUTUAL_FUNDS | `/mutual-fund/` |
| ETF | `/etf/` |
| EQUITIES | `/equities/` |

---

## Database Models

### Core Tables

| Model | Table | Purpose |
|-------|-------|---------|
| `Consent` | `twigg.consents` | Tracks consent requests and status |
| `ConsentDetails` | `twigg.consent_details` | Per-account consent info |
| `AccountSummary` | `twigg.account_summary` | Account metadata |
| `Transaction` | `twigg.transactions` | Individual transactions |
| `ConsentCompletionTracker` | `twigg.consent_completion_tracker` | Webhook completion tracking |
| `UserFITypeInsightsTracker` | `twigg.user_fi_type_insights_tracker` | Insights status per FI type |
| `MetricValue` | `twigg.metric_values` | Calculated metrics |

### Entity Relationship

```
User (1) ─────────────────────┬──────────────────────────────────┐
                              │                                  │
                              ▼                                  ▼
               Consent (N) ───────────────────▶ ConsentDetails (N)
                    │                                   │
                    ▼                                   │
    ConsentCompletionTracker (1)                        │
                                                        ▼
                              ┌──────────────────────────────────┐
                              │                                  │
                              ▼                                  ▼
                    AccountSummary (N)              Transaction (N)
```

### Transaction Metadata (JSONB)

The `transaction_metadata` field stores FI-specific data:

**For Equities/ETF:**
```json
{
  "isin": "INE001A01036",
  "isin_description": "HDFC Bank Ltd",
  "broker_id": "BROKER001",
  "units": 10.0,
  "rate": 1500.50,
  "company_name": "HDFC Bank",
  "exchange": "NSE",
  "equity_category": "EQUITY",
  "order_id": "ORD123456"
}
```

**For Mutual Funds:**
```json
{
  "scheme_code": "SC001",
  "scheme_plan": "DIRECT",
  "isin": "INF123456789",
  "amc": "HDFC AMC",
  "nav": 45.67,
  "nav_date": "2024-01-15",
  "units": 100.5,
  "ucc": "UCC001"
}
```

---

## Supported FI Types

```python
ALL_SUPPORTED_FI_TYPES = [
    "DEPOSIT",
    "TERM_DEPOSIT",
    "RECURRING_DEPOSIT",
    "SIP",
    "CP",
    "GOVT_SECURITIES",
    "EQUITIES",
    "BONDS",
    "DEBENTURES",
    "MUTUAL_FUNDS",
    "ETF",
    "IDR",
    "CIS",
    "AIF",
    "INSURANCE_POLICIES",
    "GENERAL_INSURANCE",
    "LIFE_INSURANCE",
    "NPS",
    "INVIT",
    "REIT",
    "GSTR1_3B",
    "OTHER",
    "EQUITIES_ETF"
]
```

### Feature Support Matrix

| FI Type | Linked Accounts | Statements | Insights | Analysis |
|---------|----------------|------------|----------|----------|
| DEPOSIT | ✅ | ✅ | ✅ | ❌ |
| TERM_DEPOSIT | ✅ | ✅ | ❌ | ❌ |
| RECURRING_DEPOSIT | ✅ | ✅ | ❌ | ❌ |
| MUTUAL_FUNDS | ✅ | ✅ | ✅ | ✅ |
| ETF | ✅ | ✅ | ✅ | ❌ |
| EQUITIES | ✅ | ✅ | ❌ | ❌ |
| NPS | ✅ | ❌ | ❌ | ❌ |
| INSURANCE_* | ✅ | ❌ | ❌ | ❌ |

---

## Storage

### S3 Structure

Raw API responses are stored in S3 with the following hierarchy:

```
s3://{bucket}/{env_prefix}/raw-data/users/{user_uid}/{fi_type}/{account_id}/{data_type}_{timestamp}.json
```

**Example:**
```
s3://twigg-data/dev/raw-data/users/user-123/DEPOSIT/acc-456/account-statement_2024-01-15T10-30-00Z.json
```

**Data Types Stored:**
- `consent-details` - Raw consent details API response
- `linked-accounts` - Raw linked accounts API response
- `account-statement` - Raw account statement with transactions

### S3 Upload Behavior

- Uploads are **asynchronous and non-blocking**
- Uses daemon threads for fire-and-forget uploads
- 120-second timeout per upload
- Failed uploads are logged but don't fail the main operation

---

## Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `FINFACTOR_BASE_URL` | ✅ | Wealthscape API base URL |
| `FINFACTOR_USER_ID` | ✅ | Wealthscape authentication user ID |
| `FINFACTOR_PASSWORD` | ✅ | Wealthscape authentication password |
| `FINFACTOR_PLATFORM` | ❌ | Platform: `wealthscape` (default) or `finsense` |
| `WEALTHSCAPE_WEBHOOK_TOKEN` | ❌ | Token for webhook authentication |
| `GOOGLE_APPLICATION_CREDENTIALS` | ✅ | Path to Firebase credentials JSON |
| `AWS_S3_BUCKET_NAME` | ❌ | S3 bucket for raw data storage |
| `AWS_REGION` | ❌ | AWS region (default: `ap-south-1`) |
| `AWS_ACCESS_KEY_ID` | ❌ | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | ❌ | AWS secret key |
| `S3_ENV_PREFIX` | ❌ | Environment prefix for S3 paths (e.g., `dev`, `prod`) |
| `LOG_LEVEL` | ❌ | Logging level (default: `INFO`) |
| `ENV` | ❌ | Environment name (default: `development`) |

---

## Known Issues

### 🔴 Critical

1. **Webhook Authentication Disabled**
   - Location: `webhook_routes.py:22-45`
   - The `verify_webhook_auth()` function always returns `True`
   - **Security Risk:** Anyone can call webhook endpoints

2. **Database Session Management**
   - Location: `aggregator_service.py:59-68`
   - Sessions created in `__init__` rely on `__del__` for cleanup
   - **Risk:** Connection leaks on exceptions

### 🟡 Medium

3. **No Retry Logic for API Failures**
   - Failed API calls during webhook processing can leave incomplete data

4. **S3 Upload Fire-and-Forget**
   - Failed uploads have no retry mechanism
   - Data loss possible if uploads fail

5. **Duplicate ConsentDetails Risk**
   - Complex deduplication logic needed due to schema design

### 🟢 Minor

6. **Hardcoded Values**
   - `NUMBER_OF_DAYS = 365` should be configurable
   - Default FI type fallback to `DEPOSIT`

7. **Legacy Code**
   - Finsense platform code still present but may not be tested

---

## Development

### Running Locally

```bash
# Install dependencies
cd services/aggregator_service
pip install -e .

# Run the service
uvicorn aggregator_service.main:app --reload --port 8001
```

### Testing Webhooks

Use the `/consent/test-info` endpoint to get sample webhook payloads:

```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8001/api/v1/aggregator/consent/test-info
```

---

## Related Services

- **User Service** - User management and authentication
- **Metric Service** - Metric definitions and retrieval
- **Workflows** - Prefect workflows for data processing (`process-insights-flow`)

---

## License

Proprietary - Twigg Financial Technologies
