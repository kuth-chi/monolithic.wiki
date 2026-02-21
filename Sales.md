# Sales Module

The Sales module handles everything from the first conversation with a customer all the way to collecting payment. Think of it as the story of a sale: **propose → agree → deliver → bill → get paid**.

---

## Big Picture: The Sales Journey

```mermaid
flowchart LR
    A([👤 Customer inquiry]) --> B[Quotation\nQUO-2026-xxxxx]
    B -->|Customer accepts| C[Sales Order\nSO-2026-xxxxx]
    B -->|Rejected/Expired| Z1([❌ End])
    C -->|Goods delivered| D[Sales Invoice\nINV-2026-xxxxx]
    D -->|Overpayment or return| E[Credit Note\nCRN-2026-xxxxx]
    D -->|Payment received| F([✅ Paid & Closed])
    E -->|Applied to invoice| F

    style F fill:#22c55e,color:#fff
    style Z1 fill:#ef4444,color:#fff
```

---

## Data Structure (Database Model)

```mermaid
erDiagram
    Customer {
        Guid    Id          PK
        Guid    BusinessId  FK
        string  Name
        string  Email
        string  Phone
        string  CurrencyCode
        bool    IsActive
    }
    CustomerAddress {
        Guid    Id          PK
        Guid    CustomerId  FK
        string  AddressLine
        string  City
        string  Country
        bool    IsDefault
    }
    CustomerContact {
        Guid    Id          PK
        Guid    CustomerId  FK
        string  FullName
        string  Email
        string  Phone
        bool    IsPrimary
    }
    Quotation {
        Guid    Id              PK
        Guid    CustomerId      FK
        string  QuotationNumber
        string  Status
        DateOnly QuotationDate
        DateOnly ExpiryDate
        decimal TotalAmount
    }
    QuotationItem {
        Guid    Id            PK
        Guid    QuotationId   FK
        string  Description
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
    }
    SalesOrder {
        Guid    Id              PK
        Guid    CustomerId      FK
        Guid    QuotationId     FK "optional"
        string  OrderNumber
        string  Status
        DateOnly OrderDate
        decimal TotalAmount
    }
    SalesOrderItem {
        Guid    Id            PK
        Guid    SalesOrderId  FK
        string  Description
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
    }
    SalesInvoice {
        Guid    Id              PK
        Guid    CustomerId      FK
        Guid    SalesOrderId    FK "optional"
        string  InvoiceNumber
        string  Status
        DateOnly InvoiceDate
        DateOnly DueDate
        decimal TotalAmount
        decimal AmountPaid
        decimal AmountDue
    }
    SalesInvoiceItem {
        Guid    Id            PK
        Guid    SalesInvoiceId FK
        string  Description
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
    }
    SalesInvoicePayment {
        Guid    Id            PK
        Guid    SalesInvoiceId FK
        DateOnly PaymentDate
        decimal  Amount
        string   PaymentMethod
        string   Reference
    }
    ArCreditNote {
        Guid    Id              PK
        Guid    CustomerId      FK
        Guid    SalesInvoiceId  FK "optional"
        string  CreditNoteNumber
        string  Status
        DateOnly CreditNoteDate
        string  Reason
        decimal TotalAmount
        decimal RemainingAmount
    }
    ArCreditNoteApplication {
        Guid    Id              PK
        Guid    CreditNoteId    FK
        Guid    SalesInvoiceId  FK
        decimal AmountApplied
        DateOnly AppliedDate
    }

    Customer ||--o{ CustomerAddress      : "has"
    Customer ||--o{ CustomerContact      : "has"
    Customer ||--o{ Quotation            : "receives"
    Customer ||--o{ SalesOrder           : "places"
    Customer ||--o{ SalesInvoice         : "billed on"
    Customer ||--o{ ArCreditNote         : "credited on"
    Quotation ||--o{ QuotationItem       : "contains"
    Quotation ||--o| SalesOrder          : "converts to"
    SalesOrder ||--o{ SalesOrderItem     : "contains"
    SalesOrder ||--o{ SalesInvoice       : "billed as"
    SalesInvoice ||--o{ SalesInvoiceItem : "contains"
    SalesInvoice ||--o{ SalesInvoicePayment : "paid by"
    SalesInvoice ||--o{ ArCreditNoteApplication : "credited by"
    ArCreditNote ||--o{ ArCreditNoteApplication : "applied via"
```

---

## Class Diagram

```mermaid
classDiagram
    class Customer {
        +Guid Id
        +string Name
        +string Email
        +string Phone
        +string CurrencyCode
        +bool IsActive
    }
    class Quotation {
        +Guid Id
        +Guid CustomerId
        +string QuotationNumber
        +QuotationStatus Status
        +DateOnly ExpiryDate
        +decimal TotalAmount
        +List~QuotationItem~ Items
    }
    class QuotationStatus {
        <<enumeration>>
        Draft
        Sent
        Accepted
        Rejected
        Expired
        Converted
    }
    class SalesOrder {
        +Guid Id
        +Guid CustomerId
        +string OrderNumber
        +SalesOrderStatus Status
        +decimal TotalAmount
        +List~SalesOrderItem~ Items
    }
    class SalesOrderStatus {
        <<enumeration>>
        Draft
        Confirmed
        InProgress
        Invoiced
        Completed
        Cancelled
    }
    class SalesInvoice {
        +Guid Id
        +string InvoiceNumber
        +SalesInvoiceStatus Status
        +decimal TotalAmount
        +decimal AmountPaid
        +decimal AmountDue
        +int DaysOverdue
        +List~SalesInvoicePayment~ Payments
    }
    class SalesInvoiceStatus {
        <<enumeration>>
        Draft
        Sent
        PartiallyPaid
        Paid
        Overdue
        Void
    }
    class ArCreditNote {
        +Guid Id
        +string CreditNoteNumber
        +ArCreditNoteStatus Status
        +decimal TotalAmount
        +decimal RemainingAmount
    }
    class ArCreditNoteStatus {
        <<enumeration>>
        Draft
        Confirmed
        PartiallyApplied
        Applied
        Cancelled
    }

    Customer "1" --> "0..*" Quotation
    Customer "1" --> "0..*" SalesOrder
    Customer "1" --> "0..*" SalesInvoice
    Customer "1" --> "0..*" ArCreditNote
    Quotation --> QuotationStatus
    Quotation "1" --> "0..1" SalesOrder : converts to
    SalesOrder --> SalesOrderStatus
    SalesOrder "1" --> "0..*" SalesInvoice
    SalesInvoice --> SalesInvoiceStatus
    ArCreditNote --> ArCreditNoteStatus
```

---

## Quotation Lifecycle (Sequence Diagram)

> How a sales quote is created and turned into a real order.

```mermaid
sequenceDiagram
    actor SR as 🧑‍💼 Sales Rep
    actor C  as 👤 Customer
    participant API as System API
    participant DB as Database

    SR->>API: Create Quotation (Draft)
    API->>DB: Save QUO-2026-00001 (Draft)
    SR->>API: Send Quotation
    API->>DB: Update Status → Sent
    API-->>C: 📧 Email with quotation PDF

    alt Customer Accepts
        C->>SR: "We accept!"
        SR->>API: Mark Quotation as Accepted
        SR->>API: Convert to Sales Order
        API->>DB: Create SO-2026-00001 (Confirmed)
        API->>DB: Update Quotation → Converted
        API-->>SR: Sales Order created ✓
    else Customer Rejects
        C->>SR: "Not interested."
        SR->>API: Mark as Rejected
        API->>DB: Update Quotation → Rejected
    else No response before expiry date
        API->>DB: Auto-update → Expired (nightly job)
    end
```

---

## Sales Invoice & Payment (Sequence Diagram)

```mermaid
sequenceDiagram
    actor A  as 🧑‍💼 Accountant
    actor C  as 👤 Customer
    participant API as System API
    participant DB  as Database

    A->>API: Create Invoice from Sales Order
    API->>DB: Save INV-2026-00001 (Draft)
    A->>API: Send Invoice
    API->>DB: Update Status → Sent, record SentAt
    API-->>C: 📧 Invoice email with PDF

    loop Customer makes payment(s)
        C->>A: Sends payment (bank transfer / cash)
        A->>API: Record payment (amount, date, method)
        API->>DB: Save SalesInvoicePayment
        API->>DB: Update AmountPaid, recalculate AmountDue
        alt AmountDue > 0
            API->>DB: Status → PartiallyPaid
        else AmountDue = 0
            API->>DB: Status → Paid ✅
        end
    end

    Note over API,DB: If DueDate passes with AmountDue > 0,<br/>nightly job sets Status → Overdue
```

---

## Credit Note Application (Sequence Diagram)

> A credit note is issued when a customer overpays, returns goods, or you need to correct an invoice.

```mermaid
sequenceDiagram
    actor A  as 🧑‍💼 Accountant
    participant API as System API
    participant DB  as Database

    A->>API: Create Credit Note (Draft)\nReason: "Returned 5 units"
    API->>DB: Save CRN-2026-00001 (Draft)
    A->>API: Confirm Credit Note
    API->>DB: Status → Confirmed
    A->>API: Apply Credit Note to Invoice INV-2026-00001
    API->>DB: Create ArCreditNoteApplication\n(amount applied = $200)
    API->>DB: Reduce Invoice AmountDue by $200
    API->>DB: Reduce CreditNote RemainingAmount by $200
    alt Invoice fully paid
        API->>DB: Invoice → Paid ✅
    end
    alt Credit fully used
        API->>DB: CreditNote → Applied
    else Credit partially used
        API->>DB: CreditNote → PartiallyApplied
    end
```

---

## User Journey Map: Sales Representative

```mermaid
journey
    title Sales Rep Daily Workflow
    section Morning — Incoming Inquiry
      Customer calls / emails           : 5 : Sales Rep
      Open New Quotation form           : 5 : Sales Rep
      Add customer & line items         : 4 : Sales Rep
      Save as Draft & review            : 4 : Sales Rep
      Send quotation to customer        : 5 : Sales Rep
    section Following Up
      Check quotation status            : 4 : Sales Rep
      Follow up call with customer      : 3 : Sales Rep
      Customer requests price change    : 2 : Sales Rep
      Edit and re-send quotation        : 4 : Sales Rep
    section Closing the Deal
      Customer confirms acceptance      : 5 : Sales Rep
      Convert quote to Sales Order      : 5 : Sales Rep
      Confirm Sales Order               : 5 : Sales Rep
    section After Delivery
      Notify accountant to invoice      : 4 : Sales Rep
      Accountant creates & sends invoice: 5 : Accountant
      Payment received & recorded       : 5 : Accountant
```

---

## Status Reference

### Quotation Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being prepared, not yet sent to customer |
| **Sent** | Sent to the customer, awaiting response |
| **Accepted** | Customer agreed — ready to convert to order |
| **Rejected** | Customer declined |
| **Expired** | Passed the expiry date with no response |
| **Converted** | Turned into a Sales Order |

### Sales Order Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being set up, not confirmed |
| **Confirmed** | Agreed — production/fulfilment can start |
| **In Progress** | Being prepared / shipped |
| **Invoiced** | Invoice has been created |
| **Completed** | Fully delivered and paid |
| **Cancelled** | Order was cancelled |

### Invoice Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being prepared |
| **Sent** | Emailed to customer |
| **Partially Paid** | Some payment received, balance outstanding |
| **Paid** | Fully paid ✅ |
| **Overdue** | Past due date, still unpaid |
| **Void** | Cancelled / invalid |

---

## Key Terms (Plain English)

| Term | Meaning |
|------|---------|
| **Quotation** | A price proposal sent to a potential buyer |
| **Sales Order** | A confirmed agreement to sell goods or services |
| **Sales Invoice** | The official bill sent to the customer to request payment |
| **Credit Note (AR)** | A document reducing what the customer owes (like a refund on paper) |
| **AR** | Accounts Receivable — money customers owe **you** |
| **Due Date** | The deadline for the customer to pay |
| **Overdue** | Invoice not paid after the due date |
