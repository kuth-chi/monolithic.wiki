# Purchases Module

The Purchases module manages everything your business **buys** from suppliers. From requesting prices, placing orders, receiving goods, paying bills, and returning items if something is wrong.

---

## Big Picture: The Purchasing Journey

```mermaid
flowchart LR
    A([🏭 Need to buy something]) --> B[Estimate / RFQ\nRequest for Quote]
    B -->|Vendor confirms price| C[Purchase Order\nPO-2026-xxxxx]
    C -->|Goods arrive| D[Receive Goods\nUpdate Inventory]
    D -->|Bill arrives from vendor| E[Vendor Bill\nBILL-2026-xxxxx]
    E -->|Pay vendor| F([✅ Paid])
    D -->|Wrong or damaged goods| G[Purchase Return\nPRN-2026-xxxxx]
    G -->|Vendor issues credit| F

    style F fill:#22c55e,color:#fff
```

---

## Data Structure (Database Model)

```mermaid
erDiagram
    Vendor {
        Guid    Id          PK
        Guid    BusinessId  FK
        string  Name
        string  Email
        string  Phone
        string  CurrencyCode
        string  PaymentTerms
        bool    IsActive
    }
    EstimatePurchaseOrder {
        Guid    Id              PK
        Guid    VendorId        FK
        string  EstimateNumber
        string  Status
        DateOnly EstimateDate
        DateOnly ExpiryDate
        decimal TotalAmount
    }
    PurchaseOrder {
        Guid    Id              PK
        Guid    VendorId        FK
        Guid    EstimatePOId    FK "optional"
        string  PoNumber
        string  Status
        bool    IsOnHold
        DateOnly OrderDate
        DateOnly ExpectedDeliveryDate
        decimal TotalAmount
    }
    PurchaseOrderItem {
        Guid    Id              PK
        Guid    PurchaseOrderId FK
        Guid    InventoryItemId FK
        string  Description
        decimal QuantityOrdered
        decimal QuantityReceived
        decimal UnitPrice
        decimal LineTotal
    }
    VendorBill {
        Guid    Id              PK
        Guid    VendorId        FK
        Guid    PurchaseOrderId FK "optional"
        string  BillNumber
        string  VendorInvoiceNumber
        string  Status
        DateOnly BillDate
        DateOnly DueDate
        decimal TotalAmount
        decimal AmountPaid
        decimal AmountDue
        int     DaysOverdue
    }
    VendorBillItem {
        Guid    Id          PK
        Guid    BillId      FK
        string  Description
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
    }
    VendorBillPayment {
        Guid    Id          PK
        Guid    BillId      FK
        DateOnly PaymentDate
        decimal Amount
        string  PaymentMethod
        string  Reference
    }
    ApCreditNote {
        Guid    Id              PK
        Guid    VendorId        FK
        Guid    VendorBillId    FK "optional"
        string  CreditNoteNumber
        string  Status
        DateOnly CreditNoteDate
        decimal TotalAmount
        decimal RemainingAmount
    }
    PurchaseReturn {
        Guid    Id              PK
        Guid    VendorId        FK
        Guid    PurchaseOrderId FK "optional"
        Guid    VendorBillId    FK "optional"
        string  ReturnNumber
        string  Status
        DateOnly ReturnDate
        string  Reason
        decimal TotalAmount
    }
    PurchaseReturnItem {
        Guid    Id              PK
        Guid    PurchaseReturnId FK
        Guid    InventoryItemId FK
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
    }

    Vendor ||--o{ EstimatePurchaseOrder : "quotes for"
    Vendor ||--o{ PurchaseOrder         : "supplies"
    Vendor ||--o{ VendorBill            : "bills"
    Vendor ||--o{ ApCreditNote          : "credits"
    Vendor ||--o{ PurchaseReturn        : "receives return"
    EstimatePurchaseOrder ||--o| PurchaseOrder : "converts to"
    PurchaseOrder ||--o{ PurchaseOrderItem     : "contains"
    PurchaseOrder ||--o{ VendorBill            : "billed as"
    PurchaseOrder ||--o{ PurchaseReturn        : "returned via"
    VendorBill ||--o{ VendorBillItem    : "contains"
    VendorBill ||--o{ VendorBillPayment : "paid by"
    PurchaseReturn ||--o{ PurchaseReturnItem : "contains"
```

---

## Class Diagram

```mermaid
classDiagram
    class Vendor {
        +Guid Id
        +string Name
        +string Email
        +string Phone
        +string CurrencyCode
        +string PaymentTerms
        +bool IsActive
    }
    class PurchaseOrder {
        +Guid Id
        +Guid VendorId
        +string PoNumber
        +PurchaseOrderStatus Status
        +bool IsOnHold
        +string HoldReason
        +decimal TotalAmount
        +List~PurchaseOrderItem~ Items
    }
    class PurchaseOrderStatus {
        <<enumeration>>
        Draft
        PendingApproval
        Approved
        PartiallyReceived
        FullyReceived
        Billed
        Closed
        Cancelled
    }
    class VendorBill {
        +Guid Id
        +string BillNumber
        +VendorBillStatus Status
        +decimal TotalAmount
        +decimal AmountPaid
        +decimal AmountDue
        +int DaysOverdue
        +List~VendorBillPayment~ Payments
    }
    class VendorBillStatus {
        <<enumeration>>
        Draft
        Open
        PartiallyPaid
        Paid
        Overdue
        Void
    }
    class PurchaseReturn {
        +Guid Id
        +string ReturnNumber
        +PurchaseReturnStatus Status
        +string Reason
        +decimal TotalAmount
        +List~PurchaseReturnItem~ Items
    }
    class PurchaseReturnStatus {
        <<enumeration>>
        Draft
        Confirmed
        Shipped
        Credited
        Cancelled
    }
    class ApCreditNote {
        +Guid Id
        +string CreditNoteNumber
        +decimal TotalAmount
        +decimal RemainingAmount
    }

    Vendor "1" --> "0..*" PurchaseOrder
    Vendor "1" --> "0..*" VendorBill
    Vendor "1" --> "0..*" PurchaseReturn
    PurchaseOrder --> PurchaseOrderStatus
    PurchaseOrder "1" --> "0..*" VendorBill
    PurchaseOrder "1" --> "0..*" PurchaseReturn
    VendorBill --> VendorBillStatus
    PurchaseReturn --> PurchaseReturnStatus
    ApCreditNote --> VendorBill : applied to
```

---

## Purchase Order Lifecycle (Sequence Diagram)

```mermaid
sequenceDiagram
    actor PO as 🧑‍💼 Purchasing Officer
    actor MG as 👔 Manager
    actor VD as 🏭 Vendor
    participant API as System API
    participant DB  as Database
    participant INV as Inventory

    PO->>API: Create Purchase Order (Draft)
    API->>DB: Save PO-2026-00001 (Draft)
    PO->>API: Submit for Approval
    API->>DB: Status → PendingApproval
    MG->>API: Review & Approve
    API->>DB: Status → Approved
    API-->>VD: 📧 PO sent to vendor

    VD-->>PO: Goods shipped / delivered
    PO->>API: Record goods received (full or partial)
    API->>DB: Update PurchaseOrderItem.QuantityReceived
    API->>INV: Add stock to warehouse location
    alt All items received
        API->>DB: Status → FullyReceived
    else Some items still pending
        API->>DB: Status → PartiallyReceived
    end

    VD-->>PO: 📄 Invoice/Bill arrives
    PO->>API: Create Vendor Bill from PO
    API->>DB: Save BILL-2026-00001 (Draft)
    PO->>API: Open Bill for payment
    API->>DB: Status → Open
```

---

## Vendor Bill Payment (Sequence Diagram)

```mermaid
sequenceDiagram
    actor A  as 🧑‍💼 Accountant
    actor V  as 🏭 Vendor
    participant API as System API
    participant DB  as Database

    A->>API: Review Vendor Bill (BILL-2026-00001)
    API-->>A: Shows Amount Due & Due Date

    loop Make payments (may be partial)
        A->>API: Record payment\n(amount, date, method)
        API->>DB: Save VendorBillPayment
        API->>DB: Recalculate AmountDue
        alt AmountDue > 0
            API->>DB: Status → PartiallyPaid
        else AmountDue = 0
            API->>DB: Status → Paid ✅
        end
        API-->>V: Payment confirmation (optional)
    end

    Note over API,DB: If DueDate < today AND AmountDue > 0,<br/>nightly job → Status = Overdue ⚠️
```

---

## Purchase Return (Sequence Diagram)

> What happens when goods are damaged or wrong and must go back to the vendor.

```mermaid
sequenceDiagram
    actor W  as 🏭 Warehouse Staff
    actor PO as 🧑‍💼 Purchasing Officer
    actor VD as 🏭 Vendor
    participant API as System API
    participant DB  as Database
    participant INV as Inventory

    W->>PO: "5 units of Item X are damaged"
    PO->>API: Create Purchase Return (Draft)\nReason: "Damaged on arrival"
    API->>DB: Save PRN-2026-00001 (Draft)
    PO->>API: Confirm Return
    API->>DB: Status → Confirmed
    API->>INV: Deduct 5 units from stock ↓
    W->>VD: Ship damaged goods back
    PO->>API: Mark as Shipped
    API->>DB: Status → Shipped, record ShippedAt

    VD-->>PO: Issues Vendor Credit Note
    PO->>API: Record vendor credit reference
    API->>DB: Status → Credited ✅
    Note over API,DB: Credit can be applied against<br/>a future bill via AP Credit Note
```

---

## User Journey Map: Purchasing Officer

```mermaid
journey
    title Purchasing Officer: Buying Supplies
    section Identifying Need
      Inventory alert: low stock          : 4 : Purchasing Officer
      Check reorder levels in system      : 5 : Purchasing Officer
      Decide which vendor to use          : 4 : Purchasing Officer
    section Placing the Order
      Create Purchase Order               : 5 : Purchasing Officer
      Add line items & quantities         : 4 : Purchasing Officer
      Submit for manager approval         : 4 : Purchasing Officer
      Manager approves PO                 : 5 : Manager
      System sends PO to vendor           : 5 : System
    section Receiving Goods
      Vendor delivers goods               : 5 : Purchasing Officer
      Check items against PO              : 3 : Purchasing Officer
      Record received quantities          : 4 : Purchasing Officer
      Stock updated automatically         : 5 : System
    section Paying the Bill
      Vendor invoice arrives              : 4 : Accountant
      Create Vendor Bill in system        : 5 : Accountant
      Schedule payment                    : 4 : Accountant
      Record payment made                 : 5 : Accountant
```

---

## Status Reference

### Purchase Order Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being prepared |
| **Pending Approval** | Waiting for manager sign-off |
| **Approved** | Ready to send to vendor |
| **Partially Received** | Some items delivered, awaiting rest |
| **Fully Received** | All goods arrived |
| **Billed** | Vendor bill has been created |
| **Closed** | Complete — paid and done |
| **Cancelled** | Order was cancelled |

### Vendor Bill Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being set up |
| **Open** | Ready to pay |
| **Partially Paid** | Some payment made, balance outstanding |
| **Paid** | Fully paid ✅ |
| **Overdue** | Past due date, unpaid ⚠️ |
| **Void** | Cancelled |

### Purchase Return Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being prepared |
| **Confirmed** | Approved — stock deducted |
| **Shipped** | Goods sent back to vendor |
| **Credited** | Vendor issued a credit ✅ |
| **Cancelled** | Return was cancelled |

---

## Key Terms (Plain English)

| Term | Meaning |
|------|---------|
| **Vendor / Supplier** | A company you buy goods or services from |
| **Estimate PO / RFQ** | A "Request for Quote" — asking vendors for their prices before committing |
| **Purchase Order (PO)** | An official order to a vendor saying "please send us X at price Y" |
| **Vendor Bill** | The bill your vendor sends you after delivering goods |
| **AP** | Accounts Payable — money **you owe** to vendors |
| **AP Credit Note** | Vendor credit against a bill (e.g. for returned goods) |
| **On Hold** | PO is paused (e.g. price dispute) — no goods received or billed |
| **Overdue Bill** | A vendor bill not paid by its due date — may incur late fees |
