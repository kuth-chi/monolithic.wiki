# Finance — Multi-Currency Financial Reports

Generates **Profit & Loss**, **Balance Sheet**, and **Trial Balance** reports from posted General Ledger journal entries, translated to any reporting currency using IAS 21-compliant exchange rates.  
Reports can be consolidated across multiple business entities and exported to **PDF**, **Excel (.xlsx)**, or **CSV**.

---

## Feature Scope

| Capability | Supported |
|---|---|
| Profit & Loss (Income Statement) | ✅ |
| Balance Sheet (Statement of Financial Position) | ✅ |
| Trial Balance | ✅ |
| ≥5 concurrent currencies (unlimited) | ✅ |
| IAS 21 — Average rate translation (income statement) | ✅ |
| IAS 21 — Current (closing) rate translation (monetary items) | ✅ |
| IAS 21 — Historical rate translation (non-monetary items) | ✅ |
| Daily exchange rate updates (from existing `ExchangeRate` table) | ✅ |
| Group / Company / Division consolidation | ✅ |
| Zero-balance account inclusion toggle | ✅ |
| Export to PDF (formatted, paginated) | ✅ |
| Export to Excel (.xlsx, formatted tables + exchange rate sheet) | ✅ |
| Export to CSV (UTF-8 BOM, all sections + metadata) | ✅ |

---

## Architecture

```
Controllers/V1/
  FinancialReportsController.cs          ← 8 HTTP endpoints (generate + export)

Modules/Finance/
  Domain/
    FinancialReportTypes.cs              ← 4 enums: FinancialReportType,
                                            ExchangeRateTranslationType,
                                            ConsolidationLevel, ExportFormat
  Application/
    IFinancialReportService.cs           ← report generation contract
    FinancialReportService.cs            ← core engine (P&L / BS / TB builders)
    IReportExportService.cs              ← file export contract
    ReportExportService.cs               ← PDF (QuestPDF), Excel (ClosedXML), CSV
    ExchangeRateResolver.cs              ← IAS 21 rate lookup (single DB round-trip)
  Contracts/
    FinancialReportContracts.cs          ← all request/response DTOs

Modules/Finance/
  FinanceModuleRegistration.cs           ← updated: registers new services

Monolithic.Api.csproj                    ← added: ClosedXML 0.104.2, QuestPDF 2025.1.0
```

### DRY Engine Design

All three report types share the same 5-step pipeline. Only sign conventions and account-type filters differ per report.

```
GenerateAsync()
  ├── 1. LoadBusinessesAsync()            → BaseCurrencyCode per entity
  ├── 2. BuildResolverAsync()             → single EF query builds Average +
  │                                          Current + sorted-series for Historical
  ├── 3. LoadAndTranslateLinesAsync()     → shared EF query (posted entries only)
  │         └── in-memory translation     → Σ base amounts × resolved rate
  ├── 4. Report-type builder              → BuildPnLReport / BuildBalanceSheetReport
  │         └── BuildSection() ×N         │   / BuildTrialBalanceReport
  │              (Func<> sign convention)  └── parameterised, not duplicated
  └── 5. BuildRatesSummary()             → exchange rate metadata for output
```

---

## Domain Enums

### `FinancialReportType`

| Value | Description |
|---|---|
| `ProfitAndLoss = 1` | Revenue & Expense accounts; reports Gross Profit and Net Income |
| `BalanceSheet = 2` | Asset, Liability, Equity accounts; cumulative to `ToDate`; validates Assets = Liabilities + Equity |
| `TrialBalance = 3` | All account types; raw debit/credit totals for period |

### `ExchangeRateTranslationType` (IAS 21)

| Value | IAS 21 Reference | Typical Use |
|---|---|---|
| `Average = 1` | §21.21 | Income statement items (Revenue, Expenses) — mean of daily rates over reporting period |
| `Current = 2` | §21.23(a) | Monetary balance sheet items (Cash, AR, AP) — closing rate at `ToDate` |
| `Historical = 3` | §21.23(b) | Non-monetary items at cost (PPE, Inventory) — rate at original transaction date |

### `ConsolidationLevel`

| Value | Description |
|---|---|
| `Group = 1` | All passed `BusinessIds` rolled up; title prefixed "Consolidated" |
| `Company = 2` | Single entity report |
| `Division = 3` | Sub-unit within a company |

### `ExportFormat`

| Value | MIME Type | Extension |
|---|---|---|
| `Csv = 1` | `text/csv; charset=utf-8` | `.csv` |
| `Excel = 2` | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | `.xlsx` |
| `Pdf = 3` | `application/pdf` | `.pdf` |

---

## Service Contracts

### `IFinancialReportService`

```csharp
Task<FinancialReportDto> GenerateAsync(FinancialReportRequest request, CancellationToken ct = default);
```

### `IReportExportService`

```csharp
Task<(byte[] Data, string ContentType, string FileName)> ExportAsync(
    FinancialReportDto report,
    ExportFormat format,
    CancellationToken ct = default);
```

---

## Request / Response Contracts

### `FinancialReportRequest`

```json
{
  "businessIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
  "fromDate": "2026-01-01",
  "toDate": "2026-01-31",
  "reportingCurrencyCode": "USD",
  "reportType": 1,
  "translationType": 1,
  "consolidationLevel": 2,
  "includeZeroBalances": false
}
```

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `businessIds` | `Guid[]` | ✅ | — | Pass multiple IDs for group consolidation |
| `fromDate` | `DateOnly` | ✅ | — | Period start (ignored for Balance Sheet — always cumulative) |
| `toDate` | `DateOnly` | ✅ | — | Period end / closing date |
| `reportingCurrencyCode` | `string` | ✅ | — | ISO 4217, e.g. `"USD"`, `"EUR"` |
| `reportType` | `int` | ❌ | `3` (TrialBalance) | See `FinancialReportType` enum |
| `translationType` | `int` | ❌ | `2` (Current) | See `ExchangeRateTranslationType` enum |
| `consolidationLevel` | `int` | ❌ | `2` (Company) | See `ConsolidationLevel` enum |
| `includeZeroBalances` | `bool` | ❌ | `false` | Include accounts with no activity |

### `ExportReportRequest`

```json
{
  "reportRequest": { ... },
  "format": 2
}
```

### `FinancialReportDto` (response)

```json
{
  "reportType": 1,
  "reportTitle": "Profit & Loss Statement",
  "fromDate": "2026-01-01",
  "toDate": "2026-01-31",
  "reportingCurrencyCode": "USD",
  "translationType": 1,
  "consolidationLevel": 2,
  "businessNames": ["Acme Corp"],
  "sections": [
    {
      "sectionName": "Revenue",
      "accountTypeName": "Revenue",
      "lines": [
        {
          "accountNumber": "6010",
          "accountName": "Sales Revenue",
          "accountType": "Revenue",
          "accountCategory": "OperatingRevenue",
          "totalDebits": 0.00,
          "totalCredits": 50000.00,
          "balance": 50000.00,
          "translatedDebits": 0.00,
          "translatedCredits": 50000.00,
          "translatedBalance": 50000.00,
          "exchangeRateApplied": 1.000000
        }
      ],
      "sectionTotalDebits": 0.00,
      "sectionTotalCredits": 50000.00,
      "sectionBalance": 50000.00,
      "translatedSectionBalance": 50000.00
    }
  ],
  "exchangeRatesUsed": [
    {
      "fromCurrency": "KHR",
      "toCurrency": "USD",
      "rateUsed": 0.000245,
      "translationType": 1,
      "rateAsOfDate": null
    }
  ],
  "totalRevenue": 50000.00,
  "totalExpenses": 32000.00,
  "netIncome": 18000.00,
  "generatedAtUtc": "2026-02-19T10:00:00Z"
}
```

---

## API Endpoints

All endpoints require permission: **`finance:read`**

### Generate (JSON response)

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/v1/financial-reports/generate` | Generic — report type specified in body |
| `POST` | `/api/v1/financial-reports/profit-and-loss` | Forces `reportType = ProfitAndLoss` |
| `POST` | `/api/v1/financial-reports/balance-sheet` | Forces `reportType = BalanceSheet` |
| `POST` | `/api/v1/financial-reports/trial-balance` | Forces `reportType = TrialBalance` |

### Export (file download)

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/v1/financial-reports/export` | Generic export — report type + format in body |
| `POST` | `/api/v1/financial-reports/profit-and-loss/export` | P&L forced; format in body |
| `POST` | `/api/v1/financial-reports/balance-sheet/export` | Balance Sheet forced; format in body |
| `POST` | `/api/v1/financial-reports/trial-balance/export` | Trial Balance forced; format in body |

### Export filename convention

`{ReportType}_{ReportingCurrency}_{ToDate}.{ext}`  
e.g. `PnL_USD_20260131.xlsx`, `BalanceSheet_EUR_20260131.pdf`

---

## Exchange Rate Resolution

Exchange rates are loaded from the existing `ExchangeRate` table.  
The `ExchangeRateResolver` performs a **single database round-trip** regardless of how many currencies are in use.

### Rate lookup strategy per translation type

| Type | Strategy |
|---|---|
| **Average** | Arithmetic mean of all rates with `EffectiveDate` inside `[FromDate, ToDate]` |
| **Current** | Most recent rate where `EffectiveDate ≤ ToDate` |
| **Historical** | Binary search over a per-currency `SortedList<DateOnly, decimal>` built in-memory; finds most recent rate on or before each transaction date. Falls back to Current if no earlier rate exists. |

> Rates are loaded with a **3-year rolling buffer** (`FromDate − 3 years`) to support historical lookups for long-lived non-monetary items such as PPE.

### Fallback chain

```
Historical lookup → Current rate → 1.0 (same currency / no rate found)
```

---

## Report Builders

### Profit & Loss

Sections generated:

| Section | Account Types | Sign Convention |
|---|---|---|
| Revenue | `Revenue` | Balance = Credits − Debits |
| Cost of Goods Sold | `Expense` where `Category = CostOfGoodsSold` | Balance = Debits − Credits |
| Operating Expenses | `Expense` (all other categories) | Balance = Debits − Credits |

Summary fields populated: `TotalRevenue`, `TotalExpenses`, `NetIncome`

### Balance Sheet

Balance Sheet queries are **cumulative** — all posted entries from the beginning of time up to `ToDate` are included (not limited to the `FromDate`).

| Section | Account Types | Sign Convention |
|---|---|---|
| Assets | `Asset` | Balance = Debits − Credits |
| Liabilities | `Liability` | Balance = Credits − Debits |
| Equity | `Equity` | Balance = Credits − Debits |

Summary fields populated: `TotalAssets`, `TotalLiabilities`, `TotalEquity`, `TotalLiabilitiesAndEquity`, `IsBalanced`  
`IsBalanced = true` when `|TotalAssets − (TotalLiabilities + TotalEquity)| < 0.01`

### Trial Balance

All five account types included:

`Assets → Liabilities → Equity → Revenue → Expenses`

Balance = Debits − Credits (raw, not sign-adjusted).  
Summary fields populated: `TrialBalanceTotalDebits`, `TrialBalanceTotalCredits`

---

## Export Formats

### CSV

- UTF-8 with BOM (compatible with Excel auto-open)
- Sections separated by blank lines with `── SECTION ──` headers
- All decimal values use invariant culture (`.` decimal separator)
- Final blocks: Summary rows + Exchange Rates Applied table

### Excel (.xlsx) — ClosedXML

- **Sheet 1** — Report data  
  - Metadata header block (title, period, currency, entities)  
  - Styled column headers (blue `#1E40AF` background, white text)  
  - Account rows with alternating column hints  
  - Section total rows (light blue `#EFF6FF` background)  
  - Auto-fitted columns; Account Name column locked to width 35  
  - Summary block with green/red conditional highlighting on key totals
- **Sheet 2** — `Exchange Rates` (when foreign currencies are present)  
  - One row per currency pair with rate, type, and effective date

### PDF — QuestPDF (Community Edition)

- A4 Landscape, 1.5 cm margins
- **Header:** Report title, period, currency, translation type, entity names, generated timestamp
- **Content:** Section band → table with alternating row shading → section total row
- **Summary block:** Key totals table with green highlight on Net Income / Balanced indicator
- **Exchange rates table:** per-currency rate metadata
- **Footer:** Branding text + `Page N of M` pagination
- Negative balances rendered in red

---

## Dependencies Added

| Package | Version | Purpose |
|---|---|---|
| `ClosedXML` | `0.104.2` | Excel (.xlsx) generation with formatting |
| `QuestPDF` | `2025.1.0` | PDF generation (Community Edition licence auto-activated) |

---

## Usage Examples

### Generate a USD P&L for January 2026

```http
POST /api/v1/financial-reports/profit-and-loss
Authorization: Bearer {token}
Content-Type: application/json

{
  "businessIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
  "fromDate": "2026-01-01",
  "toDate": "2026-01-31",
  "reportingCurrencyCode": "USD",
  "translationType": 1
}
```

### Export a consolidated group Balance Sheet as Excel

```http
POST /api/v1/financial-reports/balance-sheet/export
Authorization: Bearer {token}
Content-Type: application/json

{
  "reportRequest": {
    "businessIds": [
      "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "7cb96f74-6828-5673-c4fd-3d074g77bfb7"
    ],
    "fromDate": "2026-01-01",
    "toDate": "2026-01-31",
    "reportingCurrencyCode": "USD",
    "translationType": 2,
    "consolidationLevel": 1
  },
  "format": 2
}
```

Response: binary `.xlsx` file download  
Filename: `BalanceSheet_USD_20260131.xlsx`

### Export a Trial Balance as PDF

```http
POST /api/v1/financial-reports/trial-balance/export
Authorization: Bearer {token}
Content-Type: application/json

{
  "reportRequest": {
    "businessIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"],
    "fromDate": "2026-01-01",
    "toDate": "2026-01-31",
    "reportingCurrencyCode": "KHR",
    "translationType": 1
  },
  "format": 3
}
```

Response: binary `.pdf` file download  
Filename: `TrialBalance_KHR_20260131.pdf`

---

## Related Pages

- [GL Journal Entries](GL-Journal-Entries) — source of all posted transactions used in reports
- [Identity](Identity) — `finance:read` permission required for all report endpoints
