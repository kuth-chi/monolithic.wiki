# General Ledger — Journal Entries

Provides full double-entry journal entry management for the General Ledger (GL).  
Accountants can create draft entries, post them to the GL in real time, and reverse any posted entry — with a complete, immutable audit trail on every operation.

---

## Feature Scope

| Capability | Supported |
|---|---|
| Manual journal entries | ✅ |
| Sub-ledger originated entries (AP, AR, Inventory, Payroll, …) | ✅ |
| Up to 999+ lines per entry | ✅ |
| Balance enforcement before posting | ✅ |
| Immutable posted entries | ✅ |
| Reversal via new counter-entry | ✅ |
| Audit trail (created / posted / reversed + timestamps) | ✅ |
| GL view with fiscal period & drill-down to source | ✅ |
| Multi-currency with base-currency conversion | ✅ |
| Cost-center & project-code dimensions on lines | ✅ |

---

## Architecture

```
Controllers/V1/
  JournalEntriesController.cs          ← HTTP endpoints

Modules/Finance/
  Application/
    IJournalEntryService.cs            ← service contract
    JournalEntryService.cs             ← business logic, validation, mappers
  Contracts/
    JournalEntryDto.cs                 ← read projection (header + lines + audit)
    JournalEntryLineDto.cs
    JournalEntryAuditLogDto.cs
    CreateJournalEntryRequest.cs       ← create command
    CreateJournalEntryLineRequest.cs
    PostJournalEntryRequest.cs         ← post command
    ReverseJournalEntryRequest.cs      ← reverse command
    JournalEntryFilter.cs              ← paged GL query filter
    PagedResult<T>.cs                  ← reusable paged response wrapper

Modules/Business/Domain/
  JournalEntry.cs                      ← header entity
  JournalEntryLine.cs                  ← debit/credit line entity
  JournalEntryAuditLog.cs              ← immutable audit row
  JournalEntryStatus.cs                ← Draft / Posted / Reversed / Reversal
  JournalEntrySourceType.cs            ← Manual / AP / AR / Inventory / …
  JournalEntryAuditAction.cs           ← Created / Posted / Reversed / Viewed
```

---

## Domain Model

### JournalEntry (header)

| Field | Type | Notes |
|---|---|---|
| `Id` | `Guid` | PK |
| `BusinessId` | `Guid` | FK → Businesses |
| `EntryNumber` | `string` | Auto-generated `JE-YYYY-NNNNN` |
| `FiscalPeriod` | `string` | `YYYY-MM` derived from `TransactionDate` |
| `TransactionDate` | `DateOnly` | Effective accounting date |
| `Description` | `string` | Narrative / memo |
| `Status` | `JournalEntryStatus` | See lifecycle below |
| `SourceType` | `JournalEntrySourceType` | Originating subsystem |
| `SourceDocumentReference` | `string?` | Free-text drill-down ref (bill #, PO #, …) |
| `SourceDocumentId` | `Guid?` | Typed FK to source document |
| `ReversalOfEntryId` | `Guid?` | Points to original entry (set on Reversal entries) |
| `ReversedByEntryId` | `Guid?` | Points to reversal entry (set on Reversed entries) |
| `CurrencyCode` | `string` | ISO 4217, e.g. `"USD"` |
| `ExchangeRate` | `decimal(18,8)` | To base currency |
| `TotalDebits` | `decimal(18,2)` | Populated on post |
| `TotalCredits` | `decimal(18,2)` | Populated on post |
| `CreatedByUserId` | `Guid` | Audit: who created |
| `CreatedAtUtc` | `DateTimeOffset` | Audit: when created |
| `PostedByUserId` | `Guid?` | Audit: who posted |
| `PostedAtUtc` | `DateTimeOffset?` | Audit: when posted |
| `ReversedByUserId` | `Guid?` | Audit: who reversed |
| `ReversedAtUtc` | `DateTimeOffset?` | Audit: when reversed |

### JournalEntryLine

| Field | Type | Notes |
|---|---|---|
| `AccountId` | `Guid` | FK → ChartOfAccounts |
| `LineNumber` | `int` | 1-based, ordered |
| `DebitAmount` | `decimal(18,2)` | In entry currency; 0 on credit lines |
| `CreditAmount` | `decimal(18,2)` | In entry currency; 0 on debit lines |
| `DebitAmountBase` | `decimal(18,2)` | `DebitAmount × ExchangeRate` |
| `CreditAmountBase` | `decimal(18,2)` | `CreditAmount × ExchangeRate` |
| `CostCenter` | `string?` | Management reporting dimension |
| `ProjectCode` | `string?` | Project-based accounting dimension |
| `LineDescription` | `string?` | Per-line narrative |

### JournalEntryAuditLog

| Field | Type | Notes |
|---|---|---|
| `UserId` | `Guid` | Actor |
| `UserDisplayName` | `string` | Snapshot at time of action |
| `Action` | `JournalEntryAuditAction` | `Created / Posted / Reversed / Viewed` |
| `OccurredAtUtc` | `DateTimeOffset` | UTC timestamp |
| `Notes` | `string?` | Optional free-text (e.g. reversal reason) |

---

## Entry Lifecycle

```
               Create
                 │
                 ▼
            ┌─────────┐
            │  Draft  │──── Post ──────────────────────────────────────┐
            └─────────┘  (balance enforced)                            │
                                                                        ▼
                                                                  ┌──────────┐
                                                                  │  Posted  │──── Reverse ──┐
                                                                  └──────────┘               │
                                                                        │                    ▼
                                                                        │            ┌──────────────┐
                                                                        └──Reversed──│  Reversed    │
                                                                                     └──────────────┘
                                                                                           │  (new entry created)
                                                                                           ▼
                                                                                    ┌──────────────┐
                                                                                    │  Reversal    │ (auto-posted)
                                                                                    └──────────────┘
```

### Status rules

| Status | Mutable? | Actions allowed |
|---|---|---|
| `Draft` | ✅ Yes | Can be edited; Post |
| `Posted` | ❌ No | Reverse only |
| `Reversed` | ❌ No | View only |
| `Reversal` | ❌ No | View only |

---

## Source Types

| Value | Origin |
|---|---|
| `Manual` | Human-keyed by accountant |
| `AccountsPayable` | Auto-posted from vendor bills / AP payments |
| `AccountsReceivable` | Auto-posted from AR sub-ledger |
| `Inventory` | Inventory valuation / cost adjustments |
| `Payroll` | Payroll processing run |
| `PeriodClose` | Period-end closing entries |
| `BankReconciliation` | Bank reconciliation adjustments |
| `Depreciation` | Depreciation / amortisation run |
| `OpeningBalance` | System migration opening balances |

---

## API Endpoints

All endpoints are scoped to a business: `/api/v1/businesses/{businessId}/gl/journal-entries`

### `GET /`
Returns a paged GL view. Supports filtering by fiscal period, date range, status, source type, account, and free text.

**Query parameters:**

| Parameter | Type | Description |
|---|---|---|
| `fiscalPeriod` | `string?` | e.g. `2026-02` |
| `dateFrom` | `DateOnly?` | Inclusive from date |
| `dateTo` | `DateOnly?` | Inclusive to date |
| `status` | `int?` | `0`=Draft `1`=Posted `2`=Reversed `3`=Reversal |
| `sourceType` | `int?` | See source type enum values |
| `accountId` | `Guid?` | Filter entries that touch a specific account |
| `search` | `string?` | Full-text on entry number, description, source ref |
| `page` | `int` | Default `1` |
| `pageSize` | `int` | Default `50`, max `200` |

**Response:** `PagedResult<JournalEntryDto>`

---

### `GET /{id}`
Returns a single journal entry with all lines and full audit log.  
This endpoint satisfies the **drill-down from GL to source document** requirement.

**Response:** `JournalEntryDto`

---

### `POST /`
Creates a new **Draft** journal entry. Does not enforce balance at this stage — allows saving work in progress.

**Request body:** `CreateJournalEntryRequest`

```json
{
  "businessId": "...",
  "transactionDate": "2026-02-19",
  "description": "February office rent accrual",
  "sourceType": 0,
  "currencyCode": "USD",
  "exchangeRate": 1.0,
  "lines": [
    { "accountId": "...", "debitAmount": 2500.00, "creditAmount": 0, "lineDescription": "Rent expense" },
    { "accountId": "...", "debitAmount": 0, "creditAmount": 2500.00, "lineDescription": "Accrued liabilities" }
  ]
}
```

**Validations applied:**
- At least 2 lines required
- Each line must have `debitAmount` XOR `creditAmount` > 0 (not both, not neither)
- All amounts must be non-negative
- All accounts must belong to the business, be active, and be detail (non-header) accounts

**Response:** `201 Created` with `JournalEntryDto`

---

### `POST /{id}/post`
Posts a Draft entry to the GL. Once posted the entry is **permanently immutable**.

**Business rules enforced:**
- Entry must be in `Draft` status
- At least 2 lines
- `Σ DebitAmountBase = Σ CreditAmountBase` (balanced entry)

**Request body:** `PostJournalEntryRequest`
```json
{ "notes": "Approved by CFO" }
```

**Response:** `200 OK` with updated `JournalEntryDto`

---

### `POST /{id}/reverse`
Reverses a `Posted` entry. Creates a new **mirror-image** entry (debits ↔ credits swapped) that is automatically posted.

**Request body:** `ReverseJournalEntryRequest`
```json
{
  "reversalDate": "2026-03-01",
  "reason": "Accrual reversed after invoice received"
}
```

**What happens:**
1. Original entry status → `Reversed`; `ReversedByEntryId` set
2. New reversal entry created with `Status = Reversal`; `ReversalOfEntryId` points back to original
3. Both entries linked bidirectionally
4. Audit log written to **both** entries

**Response:** `201 Created` with the new reversal `JournalEntryDto`

---

### `GET /{id}/audit`
Returns the full ordered audit trail for a journal entry.

**Response:** `IReadOnlyList<JournalEntryAuditLogDto>`

---

## Permissions

| Action | Required Permission |
|---|---|
| View GL / entry detail / audit log | `accounting:read` |
| Create draft entry | `accounting:create` |
| Post entry | `accounting:create` |
| Reverse entry | `accounting:create` |

These are seeded by default:

| Role | Permissions granted |
|---|---|
| Owner | `*:full` (all access) |
| Staff (Accountant) | `accounting:read`, `accounting:create` |
| User | — (no accounting access) |

---

## Entry Number Format

Entry numbers are auto-generated and sequential per business per year:

```
JE-{YYYY}-{NNNNN}
```

Examples: `JE-2026-00001`, `JE-2026-00042`, `JE-2026-01000`

The sequence resets each calendar year.

---

## Balance Validation

The service enforces:

```
Σ (DebitAmount × ExchangeRate)  =  Σ (CreditAmount × ExchangeRate)
```

Computed as `DebitAmountBase` and `CreditAmountBase` on each line. Comparison uses exact `decimal` equality.

If the entry is not balanced, `PostAsync` throws `InvalidOperationException` with the actual totals in the message, and the entry remains in `Draft`.

---

## Reversal Linking

```
JournalEntry A (Posted → Reversed)
  ReversedByEntryId = B.Id
  ReversedByUserId  = <userId>
  ReversedAtUtc     = <timestamp>

JournalEntry B (Reversal, auto-Posted)
  ReversalOfEntryId = A.Id
  Description       = "Reversal of JE-2026-00001: <reason>"
```

Both entries carry audit log rows with `Action = Reversed`.

---

## Database

### Tables

| Table | Description |
|---|---|
| `JournalEntries` | Entry headers |
| `JournalEntryLines` | Debit/credit lines |
| `JournalEntryAuditLogs` | Immutable audit trail rows |

### Key Indexes

| Table | Index | Purpose |
|---|---|---|
| `JournalEntries` | `(BusinessId, EntryNumber)` UNIQUE | Entry number uniqueness |
| `JournalEntries` | `(BusinessId, FiscalPeriod)` | Period-based GL queries |
| `JournalEntries` | `(BusinessId, TransactionDate)` | Date-range queries |
| `JournalEntries` | `Status` | Filter by lifecycle state |
| `JournalEntryLines` | `(JournalEntryId, LineNumber)` UNIQUE | Line ordering |
| `JournalEntryLines` | `AccountId` | Account drill-down |
| `JournalEntryAuditLogs` | `JournalEntryId` | Audit log lookup |
| `JournalEntryAuditLogs` | `OccurredAtUtc` | Chronological queries |

### Migration

```bash
# Migration was generated 2026-02-19
20260219140005_AddGeneralLedgerJournalEntries

# Apply to database
dotnet ef database update --project src/Monolithic.Api
```

---

## DRY Design Notes

- `PagedResult<T>` is a generic wrapper reusable for any paged list endpoint in the system.
- All private mappers in `JournalEntryService` are `static` — no hidden state, fully unit-testable.
- `TimeProvider` is injected (not `DateTime.UtcNow`) to allow deterministic timestamp control in tests.
- Line amount calculation (`× ExchangeRate`) is centralised in `BuildLines()` — one place to change.
- Account validation is centralised in `ValidateAccountsAsync()` — reusable for both create and any future bulk-import path.

---

## Example: Full Workflow

```http
# 1. Create a draft rent accrual entry
POST /api/v1/businesses/{id}/gl/journal-entries
{
  "businessId": "...",
  "transactionDate": "2026-02-28",
  "description": "February office rent accrual",
  "currencyCode": "USD",
  "exchangeRate": 1.0,
  "lines": [
    { "accountId": "<8500-Rent Expense>",       "debitAmount": 2500, "creditAmount": 0 },
    { "accountId": "<3020-Accrued Liabilities>", "debitAmount": 0,    "creditAmount": 2500 }
  ]
}
# → 201 Created  JE-2026-00001  Status: Draft

# 2. Post it to the GL
POST /api/v1/businesses/{id}/gl/journal-entries/{id}/post
{ "notes": "Approved by CFO" }
# → 200 OK  Status: Posted  TotalDebits: 2500  TotalCredits: 2500

# 3. View in GL with period filter
GET /api/v1/businesses/{id}/gl/journal-entries?fiscalPeriod=2026-02&status=1
# → PagedResult with JE-2026-00001 in period 2026-02

# 4. Reverse when invoice arrives
POST /api/v1/businesses/{id}/gl/journal-entries/{id}/reverse
{ "reversalDate": "2026-03-01", "reason": "Invoice received; replaced by AP bill JE-2026-00018" }
# → 201 Created  JE-2026-00002  Status: Reversal
#    Original JE-2026-00001 → Status: Reversed
```

---

## Related Pages

- [Financial Reports](Financial-Reports) — P&L, Balance Sheet, and Trial Balance generated from posted journal entries with multi-currency IAS 21 translation
- [Identity](Identity) — permission model (`finance:read`, `finance:write`) used by GL endpoints
