# Finance & Accounting Module

The Finance module is the **central record-keeper** for all money flowing in and out of the business. It uses **double-entry bookkeeping** — the same method accountants have used for 500+ years — to ensure every dollar is always accounted for.

> **Non-accountant summary:** Every financial event (a sale, a purchase, a salary payment) creates two equal and opposite entries in the books. This keeps everything balanced and auditable.

---

## Big Picture: Finance at a Glance

```mermaid
flowchart LR
    subgraph Sources["📥 Source Documents"]
        S1[Sales Invoice\nAR]
        S2[Vendor Bill\nAP]
        S3[Expense Report]
        S4[Manual Entry]
    end

    subgraph GL["📒 General Ledger"]
        JE[Journal Entry\nDebit & Credit Lines]
    end

    subgraph Reports["📊 Financial Reports"]
        R1[Trial Balance]
        R2[Profit & Loss]
        R3[Balance Sheet]
    end

    Sources -->|"Auto-posted or\nmanually created"| JE
    JE --> Reports

    style GL fill:#dbeafe,stroke:#3b82f6
```

---

## Chart of Accounts (COA)

The **Chart of Accounts** is the master list of all financial accounts your business uses. Think of it as the filing system for your money.

### Standard Account Numbering

```mermaid
mindmap
    root((Chart of\nAccounts))
        1xxx Assets
            1010 Cash
            1020 Bank Account
            1200 Accounts Receivable
            1300 Inventory
        2xxx Liabilities
            2000 Accounts Payable
            2100 Sales Tax Payable
            2500 Bank Loan
        3xxx Equity
            3000 Owner Capital
            3900 Retained Earnings
        4xxx Revenue
            4000 Sales Revenue
            4100 Service Revenue
        5xxx - 9xxx Expenses
            5000 Cost of Goods Sold
            6000 Salaries
            6100 Rent
            6200 Utilities
```

### COA Data Structure

```mermaid
erDiagram
    ChartOfAccount {
        Guid    Id              PK
        Guid    BusinessId      FK
        string  AccountNumber
        string  Name
        string  Description
        string  AccountType
        string  AccountCategory
        Guid    ParentAccountId FK "optional"
        bool    IsHeaderAccount
        string  CurrencyCode
        bool    IsActive
        bool    IsSystem
    }

    ChartOfAccount ||--o{ ChartOfAccount : "has child accounts"
```

---

## Journal Entry Data Structure

```mermaid
erDiagram
    JournalEntry {
        Guid    Id                  PK
        Guid    BusinessId          FK
        string  EntryNumber
        string  FiscalPeriod
        DateOnly TransactionDate
        string  Description
        string  Status
        string  SourceType
        string  SourceDocumentRef
        decimal TotalDebits
        decimal TotalCredits
        string  CurrencyCode
        decimal ExchangeRate
        Guid    ReversalOfEntryId   FK "optional"
    }
    JournalEntryLine {
        Guid    Id              PK
        Guid    JournalEntryId  FK
        Guid    AccountId       FK
        string  Description
        decimal DebitAmount
        decimal CreditAmount
        decimal DebitAmountBase
        decimal CreditAmountBase
    }

    JournalEntry ||--|{ JournalEntryLine  : "has"
    JournalEntry ||--o| JournalEntry      : "reverses"
```

---

## Expense Report Data Structure

```mermaid
erDiagram
    Expense {
        Guid    Id                  PK
        Guid    BusinessId          FK
        Guid    SubmittedByUserId   FK
        string  ExpenseNumber
        string  Title
        string  Status
        DateOnly ExpenseDate
        decimal TotalAmount
        decimal TotalAmountBase
        string  Notes
        string  RejectionReason
        Guid    ReviewedByUserId    FK
    }
    ExpenseItem {
        Guid    Id          PK
        Guid    ExpenseId   FK
        Guid    CategoryId  FK
        string  Description
        decimal Amount
        string  ReceiptUrl
    }
    ExpenseCategory {
        Guid    Id      PK
        string  Name
        string  Description
        bool    IsActive
    }

    Expense ||--|{ ExpenseItem    : "contains"
    ExpenseItem }o--|| ExpenseCategory : "classified as"
```

---

## Class Diagram: Finance Core

```mermaid
classDiagram
    class ChartOfAccount {
        +Guid Id
        +string AccountNumber
        +string Name
        +AccountType AccountType
        +AccountCategory AccountCategory
        +bool IsHeaderAccount
        +bool IsActive
        +ChartOfAccount ParentAccount
        +List~ChartOfAccount~ ChildAccounts
    }
    class AccountType {
        <<enumeration>>
        Asset
        Liability
        Equity
        Revenue
        Expense
    }
    class JournalEntry {
        +Guid Id
        +string EntryNumber
        +string FiscalPeriod
        +DateOnly TransactionDate
        +JournalEntryStatus Status
        +JournalEntrySourceType SourceType
        +decimal TotalDebits
        +decimal TotalCredits
        +List~JournalEntryLine~ Lines
    }
    class JournalEntryStatus {
        <<enumeration>>
        Draft
        Posted
        Reversed
        Void
    }
    class JournalEntrySourceType {
        <<enumeration>>
        Manual
        AccountsPayable
        AccountsReceivable
        Payroll
        Inventory
        Expense
    }
    class JournalEntryLine {
        +Guid AccountId
        +string Description
        +decimal DebitAmount
        +decimal CreditAmount
    }
    class Expense {
        +Guid Id
        +string ExpenseNumber
        +ExpenseStatus Status
        +decimal TotalAmount
        +List~ExpenseItem~ Items
    }
    class ExpenseStatus {
        <<enumeration>>
        Draft
        Submitted
        Approved
        Rejected
        Paid
        Cancelled
    }

    ChartOfAccount --> AccountType
    JournalEntry --> JournalEntryStatus
    JournalEntry --> JournalEntrySourceType
    JournalEntry "1" --> "2..*" JournalEntryLine
    JournalEntryLine --> ChartOfAccount
    Expense --> ExpenseStatus
```

---

## How a Journal Entry is Created (Sequence Diagram)

> Example: Recording a vendor bill of $1,000 for office supplies.

```mermaid
sequenceDiagram
    actor A  as 🧑‍💼 Accountant
    participant API as System API
    participant DB  as Database

    Note over A,DB: Auto-posting from Vendor Bill
    A->>API: Open Vendor Bill BILL-2026-00001\nClick "Post to GL"
    API->>API: Generate Journal Entry lines:\n  DEBIT  Office Supplies (6100)  $1,000\n  CREDIT Accounts Payable (2000) $1,000
    API->>API: Validate: Total Debits = Total Credits ✓
    API->>DB: Save JournalEntry (Draft)
    A->>API: Review and Post
    API->>DB: Status → Posted (immutable)
    API-->>A: ✅ JE-2026-00001 posted

    Note over A,DB: Manual Correction Entry
    A->>API: Create new Journal Entry (manual)
    A->>API: Add lines (Debit + Credit accounts)
    API->>API: Validate balance\n(Σ Debits must = Σ Credits)
    alt Balanced
        API->>DB: Save & Post JE
        API-->>A: ✅ Posted
    else Not balanced
        API-->>A: ❌ Error: "Entry must balance"
    end
```

---

## Journal Entry Reversal (Sequence Diagram)

> Sometimes a posted entry was wrong. A reversal creates the exact opposite entry.

```mermaid
sequenceDiagram
    actor A  as 🧑‍💼 Accountant
    participant API as System API
    participant DB  as Database

    A->>API: Find JE-2026-00001 (Posted)
    A->>API: Click "Reverse Entry"
    API->>DB: Create new JournalEntry:\n  ReversalOfEntryId = JE-2026-00001\n  Same lines with Debits ↔ Credits swapped
    API->>DB: Post reversal entry immediately
    API->>DB: Update original JE:\n  ReversedByEntryId = new JE ID
    API-->>A: ✅ Reversal JE-2026-00002 posted
    Note over A,DB: Original + Reversal net to zero.<br/>Both entries remain in audit trail.
```

---

## Expense Report Approval (Sequence Diagram)

```mermaid
sequenceDiagram
    actor E  as 👤 Employee
    actor MG as 👔 Manager
    actor A  as 🧑‍💼 Accountant
    participant API as System API
    participant DB  as Database

    E->>API: Create Expense Report (Draft)\nAdd receipts & line items
    API->>DB: Save EXP-2026-00001 (Draft)
    E->>API: Submit for approval
    API->>DB: Status → Submitted
    API-->>MG: 📧 Notification: expense awaiting review

    MG->>API: Review expense items
    alt Approved
        MG->>API: Approve
        API->>DB: Status → Approved
        API-->>A: 📧 Ready for payment
        A->>API: Record reimbursement payment
        API->>DB: Status → Paid ✅
        API->>DB: Post GL Journal Entry\n(Debit Expense, Credit Cash/Bank)
    else Rejected
        MG->>API: Reject with reason
        API->>DB: Status → Rejected
        API-->>E: 📧 "Expense rejected: [reason]"
    end
```

---

## User Journey Map: Accountant

```mermaid
journey
    title Accountant Daily Workflow
    section Morning Review
      Log in to Finance dashboard         : 5 : Accountant
      Check overdue vendor bills          : 4 : Accountant
      Check overdue customer invoices     : 4 : Accountant
      Review pending expense approvals    : 4 : Manager
    section Processing Transactions
      Post vendor bills to GL             : 5 : Accountant
      Record customer payments received   : 5 : Accountant
      Process approved expense reports    : 4 : Accountant
    section Month-End Close
      Review trial balance                : 4 : Accountant
      Ensure all entries are posted       : 4 : Accountant
      Run P&L and Balance Sheet reports   : 5 : Accountant
      Export reports (PDF/Excel)          : 5 : Accountant
      Mark fiscal period as closed        : 5 : Accountant
```

---

## How Double-Entry Bookkeeping Works (Plain English Guide)

Every financial transaction affects **at least two accounts**. The system always keeps this equation balanced:

$$Assets = Liabilities + Equity$$

### Example Transactions

| Event | Debit (increases ↑) | Credit (increases ↑) |
|-------|--------------------|--------------------|
| Customer pays invoice ($500) | Cash / Bank (+$500) | Accounts Receivable (-$500) |
| Receive vendor goods ($1,000) | Inventory (+$1,000) | Accounts Payable (+$1,000) |
| Pay vendor bill ($1,000) | Accounts Payable (-$1,000) | Cash / Bank (-$1,000) |
| Record employee salary ($3,000) | Salary Expense (+$3,000) | Cash / Bank (-$3,000) |
| Customer returns goods ($200) | Sales Returns (+$200) | Accounts Receivable (-$200) |

> **The rule:** Every entry must have equal Debit and Credit totals. The system prevents posting an unbalanced entry.

---

## Financial Report Types

| Report | What it answers |
|--------|----------------|
| **Trial Balance** | "Are our books balanced?" — Lists all account balances |
| **Profit & Loss (P&L)** | "Did we make money this period?" — Revenue minus Expenses |
| **Balance Sheet** | "What do we own and what do we owe?" — Assets, Liabilities, Equity |
| **Cash Flow** | "Where did the cash actually go?" — Inflows and outflows |

---

## Key Terms (Plain English)

| Term | Meaning |
|------|---------|
| **Chart of Accounts (COA)** | The complete list of all financial accounts in your system |
| **Journal Entry (JE)** | A record of a financial transaction with balanced debit/credit lines |
| **Debit** | An entry on the left side — increases assets/expenses, decreases liab/equity |
| **Credit** | An entry on the right side — increases liab/equity/revenue, decreases assets |
| **Posted** | A journal entry that is final and cannot be changed |
| **Fiscal Period** | An accounting period (typically one month, e.g. "2026-02") |
| **Reversal** | A new entry that cancels out a previously posted entry |
| **Accounts Receivable (AR)** | Money customers owe you |
| **Accounts Payable (AP)** | Money you owe to vendors |
| **General Ledger (GL)** | The master record of all financial transactions |
| **Trial Balance** | A summary showing all account balances — if total debits ≠ credits, something is wrong |
