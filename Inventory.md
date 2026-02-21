# Inventory Module

The Inventory module tracks **what products you have**, **where they are stored**, and **how stock levels change** over time. Think of it as the digital version of a stockroom with a running log of every item that comes in or goes out.

---

## Big Picture: Inventory at a Glance

```mermaid
flowchart TD
    A([📦 Product Catalogue\nInventory Items]) --> B[Warehouses\nPhysical storage buildings]
    B --> C[Warehouse Locations\nShelves / Bins / Zones]
    C --> D[Stock Record\nQuantity at each location]
    D --> E[Inventory Transactions\nEvery in/out movement]

    E -->|Purchase received| F([📈 Stock IN])
    E -->|Sale dispatched| G([📉 Stock OUT])
    E -->|Transfer between locations| H([🔄 Stock MOVE])
    E -->|Stock count adjustment| I([✏️ Adjustment])

    style F fill:#22c55e,color:#fff
    style G fill:#ef4444,color:#fff
    style H fill:#3b82f6,color:#fff
    style I fill:#f59e0b,color:#fff
```

---

## Data Structure (Database Model)

```mermaid
erDiagram
    InventoryItem {
        Guid    Id              PK
        Guid    BusinessId      FK
        string  Sku
        string  Name
        string  Description
        string  Unit
        decimal ReorderLevel
        decimal ReorderQuantity
        decimal CostPrice
        decimal SellingPrice
        bool    IsActive
    }
    InventoryItemVariant {
        Guid    Id              PK
        Guid    InventoryItemId FK
        string  Sku
        string  Name
        decimal CostPrice
        decimal SellingPrice
        bool    IsActive
    }
    InventoryItemVariantAttribute {
        Guid    Id          PK
        Guid    VariantId   FK
        string  AttributeName
        string  AttributeValue
    }
    InventoryItemImage {
        Guid    Id              PK
        Guid    InventoryItemId FK
        Guid    VariantId       FK "optional"
        string  ImageUrl
        bool    IsPrimary
        int     SortOrder
    }
    Warehouse {
        Guid    Id          PK
        Guid    BusinessId  FK
        string  Code
        string  Name
        string  Address
        string  City
        string  Country
        bool    IsDefault
        bool    IsActive
    }
    WarehouseLocation {
        Guid    Id          PK
        Guid    WarehouseId FK
        string  Code
        string  Name
        string  Zone
        bool    IsActive
    }
    Stock {
        Guid    Id                  PK
        Guid    InventoryItemId     FK
        Guid    WarehouseLocationId FK
        decimal QuantityOnHand
        decimal QuantityReserved
        decimal QuantityAvailable
    }
    InventoryTransaction {
        Guid    Id                  PK
        Guid    InventoryItemId     FK
        Guid    WarehouseLocationId FK
        string  TransactionType
        decimal Quantity
        decimal UnitCost
        string  Reference
        DateTimeOffset TransactionDate
    }

    InventoryItem ||--o{ InventoryItemVariant          : "has variants"
    InventoryItem ||--o{ InventoryItemImage            : "has images"
    InventoryItemVariant ||--o{ InventoryItemVariantAttribute : "described by"
    InventoryItemVariant ||--o{ InventoryItemImage     : "has variant images"
    InventoryItem ||--o{ Stock                         : "stocked at"
    Warehouse ||--o{ WarehouseLocation                 : "contains"
    WarehouseLocation ||--o{ Stock                     : "holds"
    WarehouseLocation ||--o{ InventoryTransaction      : "records"
    InventoryItem ||--o{ InventoryTransaction           : "tracked by"
```

---

## Class Diagram

```mermaid
classDiagram
    class InventoryItem {
        +Guid Id
        +string Sku
        +string Name
        +string Unit
        +decimal CostPrice
        +decimal SellingPrice
        +decimal ReorderLevel
        +decimal ReorderQuantity
        +bool IsActive
        +List~Stock~ Stocks
        +List~InventoryItemVariant~ Variants
    }
    class InventoryItemVariant {
        +Guid Id
        +string Sku
        +string Name
        +decimal CostPrice
        +decimal SellingPrice
        +List~InventoryItemVariantAttribute~ Attributes
        +List~InventoryItemImage~ Images
    }
    class Warehouse {
        +Guid Id
        +string Code
        +string Name
        +string Address
        +bool IsDefault
        +bool IsActive
        +List~WarehouseLocation~ Locations
    }
    class WarehouseLocation {
        +Guid Id
        +Guid WarehouseId
        +string Code
        +string Zone
        +bool IsActive
    }
    class Stock {
        +Guid InventoryItemId
        +Guid WarehouseLocationId
        +decimal QuantityOnHand
        +decimal QuantityReserved
        +decimal QuantityAvailable
    }
    class InventoryTransaction {
        +Guid Id
        +Guid InventoryItemId
        +Guid WarehouseLocationId
        +InventoryTransactionType TransactionType
        +decimal Quantity
        +decimal UnitCost
        +string Reference
        +DateTimeOffset TransactionDate
    }
    class InventoryTransactionType {
        <<enumeration>>
        PurchaseReceipt
        SaleDispatch
        ReturnFromCustomer
        ReturnToVendor
        Transfer
        Adjustment
        OpeningBalance
    }

    InventoryItem "1" --> "0..*" InventoryItemVariant
    InventoryItem "1" --> "0..*" Stock
    InventoryItem "1" --> "0..*" InventoryTransaction
    Warehouse "1" --> "1..*" WarehouseLocation
    WarehouseLocation "1" --> "0..*" Stock
    WarehouseLocation "1" --> "0..*" InventoryTransaction
    InventoryTransaction --> InventoryTransactionType
```

---

## How Stock Changes: Receiving Goods (Sequence Diagram)

> When a purchase order is received, inventory is automatically updated.

```mermaid
sequenceDiagram
    actor W  as 🏭 Warehouse Staff
    participant API as System API
    participant DB  as Database

    W->>API: Open Purchase Order PO-2026-00001
    API-->>W: Shows items to receive
    W->>API: Record received quantities\n(e.g. 100 units of Item A at Location B-02)
    API->>DB: Update PurchaseOrderItem.QuantityReceived
    API->>DB: Find or create Stock record\n(InventoryItemId + WarehouseLocationId)
    API->>DB: Add to QuantityOnHand (+100)
    API->>DB: Create InventoryTransaction\nType: PurchaseReceipt, Qty: +100
    alt All items received
        API->>DB: PurchaseOrder → FullyReceived
    else Partial receipt
        API->>DB: PurchaseOrder → PartiallyReceived
    end
    API-->>W: ✅ Stock updated
```

---

## How Stock Changes: Selling / Dispatching (Sequence Diagram)

```mermaid
sequenceDiagram
    actor W  as 🏭 Warehouse Staff
    participant API as System API
    participant DB  as Database

    Note over W,DB: Sales Order SO-2026-00001 confirmed
    API->>DB: Reserve stock for order\nQuantityReserved += ordered qty
    W->>API: Mark items as dispatched
    API->>DB: Reduce QuantityOnHand (- shipped qty)
    API->>DB: Release reservation\nQuantityReserved -= shipped qty
    API->>DB: Create InventoryTransaction\nType: SaleDispatch, Qty: -50
    API->>DB: Sales Order → InProgress / Completed
    API-->>W: ✅ Stock dispatched
```

---

## Stock Transfer Between Locations (Sequence Diagram)

```mermaid
sequenceDiagram
    actor W  as 🏭 Warehouse Staff
    participant API as System API
    participant DB  as Database

    W->>API: Transfer 20 units of Item X\nFrom: Location A-01 → To: Location C-05
    API->>DB: Check stock at A-01 (must have ≥ 20)
    alt Sufficient stock
        API->>DB: QuantityOnHand at A-01 -= 20
        API->>DB: QuantityOnHand at C-05 += 20
        API->>DB: Log Transaction (Transfer, A-01, -20)
        API->>DB: Log Transaction (Transfer, C-05, +20)
        API-->>W: ✅ Transfer complete
    else Not enough stock
        API-->>W: ❌ Error: only N units available
    end
```

---

## User Journey Map: Warehouse Staff

```mermaid
journey
    title Warehouse Staff Daily Workflow
    section Morning Stock Check
      Log in to system                   : 5 : Warehouse Staff
      View low stock alerts              : 4 : Warehouse Staff
      Flag items below reorder level     : 4 : Warehouse Staff
      Notify purchasing officer          : 4 : Warehouse Staff
    section Receiving Goods
      Delivery truck arrives             : 5 : Warehouse Staff
      Open matching PO in system         : 5 : Warehouse Staff
      Count & check items against PO     : 3 : Warehouse Staff
      Record received quantities         : 4 : Warehouse Staff
      Put items in correct shelf/bin     : 5 : Warehouse Staff
    section Dispatching Orders
      Sales Order flagged for dispatch   : 5 : Warehouse Staff
      Pick items from shelves            : 4 : Warehouse Staff
      Mark order as dispatched           : 5 : Warehouse Staff
      Stock levels update automatically  : 5 : System
    section End-of-Day Stock Count
      Count select items (cycle count)   : 3 : Warehouse Staff
      Compare with system quantities     : 3 : Warehouse Staff
      Submit adjustment if discrepancy   : 4 : Warehouse Staff
```

---

## Reorder Alert Workflow

```mermaid
flowchart TD
    A([⏰ Daily system check]) --> B{Is QuantityOnHand\n≤ ReorderLevel?}
    B -- No --> C([✅ Stock OK — no action])
    B -- Yes --> D[Generate low-stock alert]
    D --> E([📧 Notify Purchasing Officer])
    E --> F{Create purchase order?}
    F -- Yes --> G[Create PO for ReorderQuantity]
    F -- No, already ordered --> H([Wait for existing PO to arrive])
    G --> I([PO sent to vendor])

    style C fill:#22c55e,color:#fff
```

---

## Product Variants Explained

Some products come in multiple versions — like a T-shirt in different sizes and colours. The system handles this with **Variants**.

```mermaid
flowchart TD
    A["📦 InventoryItem\ne.g. 'Classic T-Shirt'"] --> B["Variant: Red / Small\nSKU: TSHIRT-RED-S"]
    A --> C["Variant: Red / Large\nSKU: TSHIRT-RED-L"]
    A --> D["Variant: Blue / Small\nSKU: TSHIRT-BLU-S"]
    B --> E["Attribute: Color = Red\nAttribute: Size = Small"]
    C --> F["Attribute: Color = Red\nAttribute: Size = Large"]
    D --> G["Attribute: Color = Blue\nAttribute: Size = Small"]
```

- Each **variant** has its own SKU, cost price, selling price, and stock level.
- The **parent item** is the product in the catalogue; variants are the sellable versions.

---

## Key Terms (Plain English)

| Term | Meaning |
|------|---------|
| **SKU** | Stock Keeping Unit — a unique code for each product or variant |
| **Warehouse** | A physical building where stock is stored |
| **Location** | A specific shelf, bin, or zone inside a warehouse |
| **Stock** | How many units of a product are at a given location |
| **Quantity on Hand** | Total units physically present |
| **Quantity Reserved** | Units set aside for outgoing orders (not yet dispatched) |
| **Quantity Available** | On Hand minus Reserved — what you can actually sell/use |
| **Reorder Level** | The minimum stock quantity that triggers a new purchase |
| **Reorder Quantity** | How many units to order when restocking |
| **Inventory Transaction** | A permanent record of every stock movement (in, out, adjust, transfer) |
| **Costing Method** | How you calculate the cost of goods sold (FIFO, Average, etc.) |
