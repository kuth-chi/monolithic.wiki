# Reports & Analytics

This guide explains how to run, read, and export the platform's financial and operational reports.

> **Who does this:** Business Owner, Finance Manager, Report Viewer

---

## Finding Reports

All reports are found under the **Reports** section in the left sidebar, organized into categories:

| Category | Reports available |
|----------|-----------------|
| **Financial** | Trial Balance, Profit & Loss, Balance Sheet, Cash Flow |
| **Sales** | Sales by Customer, Sales by Period, AR Aging, Top Products |
| **Purchases** | Purchases by Vendor, AP Aging, Purchase by Period |
| **Inventory** | Stock Levels, Stock Movement, Low Stock Alert, Inventory Valuation |
| **Analytics** | Dashboards, KPI trends |

---

## Financial Reports

### Trial Balance

The Trial Balance verifies that all debits equal all credits across the General Ledger.

**How to run it:**
1. Go to **Reports → Financial → Trial Balance**
2. Select the **Date Range** (e.g., January 1 – January 31, 2026)
3. Select **Currency** (or choose "All Currencies" for consolidated view)
4. Click **Run Report**

**How to read it:**

| Column | Meaning |
|--------|---------|
| Account Code | The GL account number |
| Account Name | Description of the account |
| Opening Balance | Balance at the start of the period |
| Debits | Total debit movements in the period |
| Credits | Total credit movements in the period |
| Closing Balance | Balance at the end of the period |

> **Healthy sign:** Total Debits = Total Credits. If they don't match, there is an unbalanced entry that needs investigation.

---

### Profit & Loss (P&L / Income Statement)

The P&L shows whether the business made a profit or a loss over a period.

**How to run it:**
1. Go to **Reports → Financial → Profit & Loss**
2. Set the **From Date** and **To Date**
3. Optionally select a **Comparison Period** (e.g., same period last year)
4. Click **Run Report**

**How to read it:**

```
Revenue
  Sales Revenue          $150,000
  Other Income            $2,500
                         ─────────
  Total Revenue          $152,500

Cost of Goods Sold
  Cost of Sales           $85,000
                         ─────────
  Gross Profit            $67,500   ← Revenue minus COGS

Operating Expenses
  Salaries               $20,000
  Rent                    $5,000
  Utilities               $1,200
  Marketing               $3,000
                         ─────────
  Total Expenses          $29,200

Net Profit / (Loss)       $38,300   ← Gross Profit minus Expenses
```

---

### Balance Sheet

The Balance Sheet is a snapshot of what the business **owns** (Assets), **owes** (Liabilities), and **is worth** (Equity) at a point in time.

**How to run it:**
1. Go to **Reports → Financial → Balance Sheet**
2. Select the **As-Of Date** (e.g., January 31, 2026)
3. Click **Run Report**

**How to read it:**

```
ASSETS
  Current Assets
    Cash & Bank              $42,000
    Accounts Receivable      $28,000
    Inventory                $15,000
  Total Current Assets       $85,000

  Fixed Assets
    Equipment                $30,000
    Less: Depreciation       ($5,000)
  Total Fixed Assets         $25,000

TOTAL ASSETS                $110,000

LIABILITIES
  Current Liabilities
    Accounts Payable         $18,000
    VAT Payable               $4,500
  Total Current Liabilities   $22,500

  Long-Term Liabilities
    Bank Loan                $30,000

TOTAL LIABILITIES            $52,500

EQUITY
  Owner Capital              $19,200
  Retained Earnings          $38,300

TOTAL EQUITY                 $57,500

TOTAL LIABILITIES + EQUITY  $110,000  ← Must equal Total Assets
```

---

### AR Aging (Accounts Receivable)

Shows which customers owe you money and how overdue their invoices are.

**How to run it:**
1. Go to **Reports → Sales → AR Aging**
2. Select the **As-Of Date**
3. Click **Run Report**

**How to read it:**

| Customer | Current | 1–30 days | 31–60 days | 60+ days | Total Due |
|----------|---------|-----------|-----------|---------|----------|
| Acme Ltd | $5,000 | $2,000 | — | — | $7,000 |
| Beta Corp | — | — | $1,500 | $800 | $2,300 |

> **Action:** Follow up with customers in the **60+ days** column immediately.

---

### AP Aging (Accounts Payable)

Shows which vendors you owe money to and how overdue your bills are.

**How to run it:**
1. Go to **Reports → Purchases → AP Aging**
2. Select the **As-Of Date**
3. Click **Run Report**

> Same format as AR Aging but from the vendor perspective. Use this to prioritize which bills to pay.

---

## Sales Reports

### Sales by Customer

1. Go to **Reports → Sales → By Customer**
2. Set the date range
3. Optionally filter by one customer
4. Click **Run Report**

> Shows total revenue per customer, number of invoices, and average order value.

### Sales by Period

1. Go to **Reports → Sales → By Period**
2. Select **Monthly**, **Quarterly**, or **Yearly** grouping
3. Set the date range
4. Click **Run Report**

> Useful for spotting seasonal trends.

---

## Inventory Reports

### Stock Levels

1. Go to **Reports → Inventory → Stock Levels**
2. Filter by warehouse or category if needed
3. Click **Run Report**

> Shows current quantity on hand, reserved, available, and reorder level for every item.

### Low Stock Alert

1. Go to **Reports → Inventory → Low Stock Alert**
2. This report automatically lists all items at or below their reorder level

> Use this weekly to plan your next purchase orders.

### Inventory Valuation

1. Go to **Reports → Inventory → Valuation**
2. Select the **As-Of Date**
3. Click **Run Report**

> Shows the total value of stock on hand using cost price, useful for balance sheet reporting.

---

## Multi-Currency Reports

For businesses trading in multiple currencies:

1. Run any financial report
2. In the **Currency** dropdown, select:
   - A specific currency to see only those transactions
   - **Consolidated (Functional Currency)** to see all transactions translated to your base currency using IAS 21 exchange rate rules

> Exchange rate differences are automatically recognized as "Foreign Exchange Gain/Loss" in the P&L.

---

## Export a Report

Every report has an **Export** button in the top-right corner:

| Format | Best for |
|--------|---------|
| **PDF** | Sending to accountants, printing, board packs |
| **Excel (.xlsx)** | Further analysis, pivot tables |
| **CSV** | Importing into other systems |

### Steps

1. Run the report
2. Click **Export** in the top-right
3. Select the format
4. The file downloads to your browser

---

## Schedule a Report

You can have reports emailed to you automatically on a schedule:

1. Run the report you want to schedule
2. Click **Schedule** in the top-right
3. Set:
   - **Frequency:** Daily / Weekly / Monthly
   - **Day and time** to send
   - **Recipients** (email addresses)
   - **Format:** PDF or Excel
4. Click **Save Schedule**

---

## Dashboard Widgets

The **Dashboard** shows live widgets that summarize key metrics. You can customize which widgets appear and where.

### Customize the Dashboard

1. Go to **Dashboard**
2. Click **Customize Dashboard** (gear icon, top-right)
3. Drag and drop widgets to rearrange
4. Click **+ Add Widget** to add new cards:

| Widget | Shows |
|--------|-------|
| Revenue Today | Sales invoiced today |
| Open Orders | Sales orders not yet invoiced |
| Overdue Invoices | Invoices past due date |
| Pending Bills | Vendor bills due soon |
| Low Stock Items | Items below reorder level |
| Cash Balance | Bank account balances |
| P&L Summary | Revenue vs Expenses this month |

5. Click **Save Layout**

---

## Next Steps

- [Configure platform settings →](User-Manual-Platform-Settings)
- [Back to Manual Index →](User-Manual-Home)
