# Inventory

This guide explains how to manage your product catalogue, warehouses, and stock levels — step by step.

> **Who does this:** Warehouse Manager, Stock Controller, or any user with Inventory permissions

---

## Overview

```mermaid
flowchart TD
    A([📋 Add Inventory Item\nProduct / SKU]) --> B[Set Warehouse\nPhysical building]
    B --> C[Set Warehouse Locations\nShelves / Bins]
    C --> D[Stock Receives\nFrom Purchase Order]
    D --> E[Stock Dispatches\nFrom Sales Order]
    D --> F[Stock Adjustments\nManual count correction]
    E --> G([📊 View Stock Levels])
    F --> G
```

---

## Add an Inventory Item

An **Inventory Item** is any product you sell, buy, or store.

### Steps

1. Go to **Inventory → Items**
2. Click **+ Add Item**
3. Fill in the item details:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | ✅ | Product name (e.g., "Office Chair — Black") |
| **SKU** | ✅ | Unique stock-keeping unit code (e.g., `CHR-BLK-001`) |
| **Description** | Optional | Detailed description for invoices and orders |
| **Unit** | ✅ | How it's measured — `Each`, `Kg`, `L`, `Box`, etc. |
| **Cost Price** | ✅ | What you pay to buy/produce this item |
| **Selling Price** | ✅ | Default price you charge customers |
| **Reorder Level** | Optional | Alert when stock falls below this quantity |
| **Reorder Quantity** | Optional | How many to re-order when restocking |
| **Category** | Optional | Group items for reporting |
| **Is Active** | ✅ | Toggle off to retire a product without deleting it |

4. Click **Save Item**

---

## Add Item Variants

Variants are different versions of the same product (e.g., different sizes or colors).

### Steps

1. Open an existing inventory item
2. Click the **Variants** tab
3. Click **+ Add Variant**
4. Fill in:

| Field | Description |
|-------|-------------|
| **Variant Name** | E.g., "Large — Red" |
| **Variant SKU** | Unique code for this variant |
| **Cost Price** | Override cost if different from parent |
| **Selling Price** | Override price if different from parent |
| **Attributes** | Key-value pairs — e.g., `Size: L`, `Color: Red` |

5. Click **Save Variant**

---

## Upload Item Images

1. Open the inventory item
2. Click the **Images** tab
3. Click **Upload Image** and select a file (JPG or PNG, max 5 MB)
4. Mark one image as **Primary** — this is shown on invoices and catalogues
5. Drag images to re-order them

---

## Add a Warehouse

A **Warehouse** is a physical building or storage site.

### Steps

1. Go to **Inventory → Warehouses**
2. Click **+ Add Warehouse**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Warehouse Code** | ✅ | Short identifier, e.g., `WH-01` |
| **Name** | ✅ | Descriptive name, e.g., "Main Warehouse" |
| **Address** | Optional | Physical address |
| **City / Country** | Optional | Location |
| **Is Default** | Optional | The default warehouse for new transactions |
| **Is Active** | ✅ | Toggle off to retire a warehouse |

4. Click **Save Warehouse**

---

## Add Warehouse Locations

A **Location** is a specific spot inside a warehouse — a shelf, bin, aisle, or zone.

### Steps

1. Go to **Inventory → Warehouses → [Warehouse Name]**
2. Click the **Locations** tab
3. Click **+ Add Location**
4. Enter:

| Field | Description |
|-------|-------------|
| **Location Code** | E.g., `A-01-03` (Aisle A, Shelf 1, Bin 3) |
| **Name** | Friendly description, e.g., "Shelf A-1 Bin 3" |
| **Zone** | Optional grouping — e.g., "Ambient", "Cold Storage", "Dispatch" |

5. Click **Save Location**

---

## View Stock Levels

1. Go to **Inventory → Stock**
2. The stock list shows:

| Column | What it means |
|--------|--------------|
| **Item / SKU** | Product name and code |
| **Warehouse** | Which warehouse holds this stock |
| **Location** | Specific bin or shelf |
| **Quantity on Hand** | Current available stock |
| **Qty Reserved** | Allocated to confirmed sales orders |
| **Qty Available** | On Hand minus Reserved |
| **Reorder Level** | Alert threshold |

3. Items highlighted in **red** are at or below their reorder level

---

## Do a Stock Adjustment

Use a stock adjustment to correct quantities after a physical stock count.

### Steps

1. Go to **Inventory → Stock Adjustments**
2. Click **+ New Adjustment**
3. Select the **Warehouse** and **Location**
4. For each item you counted:
   - Find the item by name or SKU
   - Enter the **Counted Quantity**
   - The system shows the **Difference** (positive = surplus, negative = shrinkage)
   - Add a **Reason** (e.g., "Annual stock count", "Damaged goods write-off")
5. Review all lines
6. Click **Post Adjustment**

> **Effect on Finance:** An adjustment that reduces stock automatically creates a **Journal Entry** debiting the inventory loss account. Your accountant can review these entries.

---

## View Inventory Transaction History

Every movement of stock (in, out, transfer, adjustment) is permanently recorded.

1. Go to **Inventory → Transactions**
2. Use the filters to narrow by:
   - Date range
   - Item or SKU
   - Warehouse
   - Transaction type (Received / Dispatched / Transferred / Adjusted)
3. Click any transaction to see its full detail and the linked source document (Purchase Order, Sales Order, etc.)

---

## Stock Status Reference

| Status | Meaning |
|--------|---------|
| **In Stock** | Qty available > 0 |
| **Low Stock** | Qty available ≤ Reorder Level |
| **Out of Stock** | Qty available = 0 |
| **Overstocked** | Qty on hand significantly above normal levels |

---

## Common Questions

**Q: Can I sell an item that is out of stock?**
A: By default, no. The system will warn you and block the transaction. An Admin can enable "allow negative stock" per item.

**Q: What happens to stock when I confirm a Sales Order?**
A: The quantity is **reserved** — it's still in your warehouse but counted as allocated. Stock is actually deducted when the goods are marked as dispatched.

**Q: What happens when a Purchase Order is received?**
A: Stock is added to the selected warehouse location, and a transaction record is created automatically.

---

## Next Steps

- [Create a Sales Order to dispatch stock →](User-Manual-Sales)
- [Create a Purchase Order to receive stock →](User-Manual-Purchases)
- [Back to Manual Index →](User-Manual-Home)
