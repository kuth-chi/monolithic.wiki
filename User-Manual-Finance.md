# Finance & Accounting

This guide covers the Finance module step by step — chart of accounts, journal entries, expense management, and financial period management.

> **Who does this:** Accountant, Finance Manager, or Business Owner

---

## Key Concepts (Plain English)

| Term | What it means |
|------|--------------|
| **Chart of Accounts (COA)** | The master list of all financial categories (e.g., Cash, Revenue, Expenses) |
| **Journal Entry** | A record of a financial event with at least one debit and one credit |
| **Double-Entry Bookkeeping** | Every transaction affects two accounts — debits always equal credits |
| **Debit** | An entry that increases assets or expenses, or decreases liabilities/equity |
| **Credit** | An entry that increases liabilities, equity, or revenue, or decreases assets |
| **General Ledger (GL)** | The complete record of all journal entries, organized by account |
| **Trial Balance** | A report confirming total debits = total credits |
| **P&L (Profit & Loss)** | Revenue minus Expenses = Net Profit or Loss |
| **Balance Sheet** | A snapshot of Assets, Liabilities, and Equity at a point in time |

---

## Chart of Accounts

### Understanding Account Types

```mermaid
mindmap
    root((Chart of\nAccounts))
        1xxx Assets
            Cash & Bank
            Accounts Receivable
            Inventory
            Fixed Assets
        2xxx Liabilities
            Accounts Payable
            Sales Tax Payable
            Loans
        3xxx Equity
            Owner Capital
            Retained Earnings
        4xxx Revenue
            Sales Revenue
            Other Income
        5xxx Expenses
            Cost of Goods Sold
            Operating Expenses
            Payroll
```

### Add an Account

1. Go to **Finance → Chart of Accounts**
2. Click **+ Add Account**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Account Code** | ✅ | Numeric code, e.g., `1020` for Bank Account |
| **Account Name** | ✅ | Descriptive name, e.g., "Main Operating Bank" |
| **Account Type** | ✅ | Asset / Liability / Equity / Revenue / Expense |
| **Normal Balance** | ✅ | Debit (Assets, Expenses) or Credit (Liabilities, Equity, Revenue) |
| **Parent Account** | Optional | For sub-accounts (e.g., "Bank" under "1xxx Assets") |
| **Is Active** | ✅ | Toggle off to retire an unused account |
| **Description** | Optional | Notes on when to use this account |

4. Click **Save Account**

### Standard Account Codes

| Code Range | Type | Examples |
|-----------|------|---------|
| 1000–1999 | **Assets** | 1010 Cash, 1020 Bank, 1200 Accounts Receivable, 1300 Inventory |
| 2000–2999 | **Liabilities** | 2000 Accounts Payable, 2100 VAT Payable, 2500 Bank Loan |
| 3000–3999 | **Equity** | 3000 Owner Capital, 3900 Retained Earnings |
| 4000–4999 | **Revenue** | 4000 Sales Revenue, 4100 Service Revenue |
| 5000–5999 | **Cost of Sales** | 5000 Cost of Goods Sold |
| 6000–6999 | **Operating Expenses** | 6000 Salaries, 6100 Rent, 6200 Utilities |

---

## Journal Entries

A **Journal Entry** records a financial transaction in the General Ledger. Most entries are created automatically (from invoices, bills, payments), but you can also create manual entries.

### When to Create a Manual Journal Entry

- Month-end adjustments (depreciation, accruals, prepayments)
- Intercompany transfers
- Error corrections
- Opening balances when migrating from another system

### Create a Journal Entry

1. Go to **Finance → Journal Entries**
2. Click **+ New Journal Entry**
3. Fill in the header:

| Field | Required | Description |
|-------|----------|-------------|
| **Entry Date** | ✅ | The accounting date of the transaction |
| **Reference** | Optional | E.g., cheque number, bank ref, memo |
| **Description** | ✅ | What this entry records (e.g., "Monthly rent payment") |
| **Currency** | ✅ | Transaction currency |

4. Add lines — each line is either a **Debit** or a **Credit**:

| Column | Description |
|--------|-------------|
| **Account** | Select from Chart of Accounts |
| **Debit** | Enter amount if this line is a debit |
| **Credit** | Enter amount if this line is a credit |
| **Description** | Optional line-level note |

> **Rule:** Total Debits must always equal Total Credits. The system will not let you post an unbalanced entry.

5. Click **Save as Draft** or **Post Entry**

### Example: Recording a Rent Payment

| Account | Debit | Credit |
|---------|-------|--------|
| 6100 Rent Expense | $2,000 | |
| 1020 Bank Account | | $2,000 |

**Meaning:** Money left the bank (credit bank) to pay rent (debit expense).

### Journal Entry Statuses

| Status | Meaning |
|--------|---------|
| Draft | Saved but not yet posted — can be edited |
| Posted | Locked in the ledger — cannot be changed |
| Reversed | A reversal entry has been posted against it |

### Reverse a Journal Entry

If a posted entry was made in error:

1. Open the journal entry
2. Click **Reverse Entry**
3. Select the **Reversal Date** (usually the following accounting period)
4. Click **Post Reversal**

> A new journal entry is created with all debits and credits swapped, effectively cancelling the original.

---

## Record an Expense

Expenses are managed separately for easier approval workflows and expense reports.

### Steps

1. Go to **Finance → Expenses**
2. Click **+ New Expense**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Expense Date** | ✅ | Date the expense was incurred |
| **Category** | ✅ | E.g., Travel, Office Supplies, Meals |
| **Amount** | ✅ | Total amount including tax |
| **Tax Amount** | Optional | Tax component (if any) |
| **Paid By** | ✅ | Employee (for reimbursement) or Company Credit Card |
| **Description** | ✅ | What the expense was for |
| **Receipt** | Optional | Upload a photo of the receipt |
| **GL Account** | ✅ | Which expense account to charge |

4. Click **Submit Expense**

### Expense Approval Flow

```mermaid
flowchart LR
    A[Employee submits] --> B{Manager reviews}
    B -->|Approved| C[Finance posts journal entry]
    B -->|Rejected| D[Returned to employee]
    C --> E([✅ Reimbursed or accounted])
```

---

## Manage Bank Accounts

Bank accounts are linked to the Chart of Accounts for reconciliation.

### Add a Bank Account

1. Go to **Finance → Bank Accounts**
2. Click **+ Add Bank Account**
3. Enter:

| Field | Description |
|-------|-------------|
| **Account Name** | E.g., "Main Operating Account" |
| **Bank Name** | The bank institution |
| **Account Number** | Last 4 digits shown in the UI |
| **GL Account** | Link to the corresponding asset account in COA |
| **Currency** | The bank account currency |

4. Click **Save**

---

## Financial Periods

Financial periods (months or quarters) control which dates journal entries can be posted into.

### Close a Period

Closing a period prevents backdated entries from being posted accidentally.

1. Go to **Finance → Periods**
2. Find the period you want to close (e.g., January 2026)
3. Click **Close Period**
4. Confirm the action

> After closing, only the Finance Manager can post an entry to that period, and only with an explicit override reason.

---

## Common Automated Journal Entries

The platform automatically creates journal entries for the following events:

| Event | Debit | Credit |
|-------|-------|--------|
| Post a sales invoice | Accounts Receivable | Sales Revenue |
| Record a customer payment | Bank / Cash | Accounts Receivable |
| Post a vendor bill | Inventory / Expense | Accounts Payable |
| Record a vendor payment | Accounts Payable | Bank / Cash |
| Receive inventory | Inventory Asset | — |
| Stock write-down / adjustment | Inventory Loss Expense | Inventory Asset |
| Issue a credit note | Sales Revenue | Accounts Receivable |

---

## Next Steps

- [Run financial reports →](User-Manual-Reports-Analytics)
- [Back to Manual Index →](User-Manual-Home)
