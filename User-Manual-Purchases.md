# Purchases

This guide covers everything in the Purchases module — from sourcing vendors to paying bills.

> **Who does this:** Purchasing Agent, Procurement Manager

---

## The Purchasing Journey

```mermaid
flowchart LR
    A([🏭 Add Vendor]) --> B[Estimate / RFQ\nEPO-2026-xxxxx]
    B -->|Price agreed| C[Purchase Order\nPO-2026-xxxxx]
    C -->|Goods arrive| D[Receive Goods\nUpdate Inventory]
    D -->|Bill arrives| E[Vendor Bill\nBILL-2026-xxxxx]
    E -->|Pay vendor| F([✅ Paid])
    D -->|Damaged / Wrong| G[Purchase Return\nPRN-2026-xxxxx]
    G -->|Vendor credit| F

    style F fill:#22c55e,color:#fff
```

---

## Add a Vendor

A **Vendor** (also called Supplier) is any company or individual you buy goods or services from.

### Steps

1. Go to **Purchases → Vendors**
2. Click **+ Add Vendor**
3. Fill in the details:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | ✅ | Vendor's company or trading name |
| **Email** | ✅ | Main contact email |
| **Phone** | Optional | Contact number |
| **Currency** | ✅ | Currency used for this vendor's transactions |
| **Payment Terms** | Optional | E.g., "Net 30", "Due on Receipt" |
| **Tax ID / VAT** | Optional | For tax reporting |
| **Bank Account** | Optional | For recording payments |
| **Is Active** | ✅ | Toggle off to retire a vendor |

4. Click **Save Vendor**

---

## Create an Estimate / Request for Quote (RFQ)

An **Estimate Purchase Order** (EPO) is sent to a vendor to ask for pricing before committing to a purchase. This is optional — you can go straight to a Purchase Order if prices are already known.

### Steps

1. Go to **Purchases → Estimates**
2. Click **+ New Estimate**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Vendor** | ✅ | Select the vendor |
| **Estimate Date** | ✅ | Date of the RFQ |
| **Expiry Date** | ✅ | Date by which vendor should respond |
| **Reference** | Optional | Your internal ref or vendor's quote number |

4. Add line items (items you want to get priced):
   - Click **+ Add Line**
   - Select the **Inventory Item**
   - Enter the expected **Quantity**
   - Leave **Unit Price** blank (to be filled by vendor) or enter an expected price

5. Click **Save** and then **Send to Vendor** to email the RFQ

### Estimate Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet sent |
| Sent | RFQ emailed to vendor |
| Quoted | Vendor responded with prices |
| Converted | Turned into a Purchase Order |
| Expired | No response before expiry date |
| Cancelled | Voided |

---

## Create a Purchase Order

A **Purchase Order (PO)** is a formal commitment to buy from a vendor.

### From an Estimate (recommended)

1. Open a **Quoted** Estimate
2. Update any line prices based on the vendor's response
3. Click **Convert to Purchase Order**
4. Review and confirm

### Create Directly

1. Go to **Purchases → Purchase Orders**
2. Click **+ New Purchase Order**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Vendor** | ✅ | Select from vendor list |
| **Order Date** | ✅ | Date the PO is issued |
| **Expected Delivery Date** | Optional | When goods are expected to arrive |
| **Delivery Address** | Optional | Where to deliver (defaults to main address) |
| **Notes** | Optional | Special instructions for the vendor |

4. Add line items:
   - Select **Inventory Item**
   - Enter **Quantity Ordered** and **Unit Price**
   - The **Line Total** calculates automatically

5. Click **Confirm PO** to lock it and send to vendor

### Purchase Order Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet confirmed |
| Confirmed | Sent to vendor — awaiting delivery |
| On Hold | Temporarily paused |
| Partially Received | Some items delivered |
| Received | All items delivered |
| Cancelled | Voided |

### Put a PO On Hold

If a purchase needs to pause (vendor issue, budget freeze), you can put it on hold without cancelling.

1. Open the Purchase Order
2. Click **Put On Hold**
3. Enter a reason
4. Click **Confirm**

To resume, click **Remove Hold**.

---

## Receive Goods

When the vendor delivers the goods, record the receipt to update inventory.

### Steps

1. Open the **Confirmed** Purchase Order
2. Click **Receive Goods**
3. For each line item:
   - Check the **Quantity Received** (pre-filled with ordered qty — adjust if partial delivery)
   - Select the **Warehouse** and **Location** where goods are being stored
4. Click **Post Receipt**

> Inventory stock levels are updated immediately after posting.

### Partial Deliveries

If only some items arrive, enter the received quantity for those items and leave others at 0. The PO status will change to **Partially Received**. You can receive the remaining items later.

---

## Record a Vendor Bill

A **Vendor Bill** is the invoice your supplier sends you, requesting payment for goods delivered.

### From a Purchase Order (recommended)

1. Open a **Received** or **Partially Received** Purchase Order
2. Click **Create Bill**
3. Fill in:

| Field | Required | Description |
|-------|----------|-------------|
| **Bill Date** | ✅ | Date on the vendor's invoice |
| **Due Date** | ✅ | Payment deadline |
| **Vendor Invoice #** | ✅ | The number on the vendor's invoice |
| **Amount** | ✅ | Verify against the PO lines |

4. Click **Post Bill**

### Create a Bill Directly

1. Go to **Purchases → Vendor Bills**
2. Click **+ New Bill**
3. Fill in vendor, dates, and line items
4. Click **Post Bill**

### Vendor Bill Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet posted |
| Posted | Confirmed and payable |
| Partially Paid | Some payment made |
| Paid | Fully settled |
| Overdue | Past due date with balance remaining |
| Cancelled | Voided |

### Record a Payment on a Vendor Bill

1. Open the bill
2. Click **Record Payment**
3. Enter:
   - **Amount paid**
   - **Payment date**
   - **Payment method**
   - **Bank reference** (if applicable)
4. Click **Save Payment**

---

## Create a Purchase Return

A **Purchase Return** is used when you need to send goods back to a vendor — due to damage, wrong items, or surplus.

### Steps

1. Open the original **Purchase Order** (must be in Received status) **or** go directly to **Purchases → Purchase Returns** and click **+ New Return**
2. Select the **Vendor** and the original **Purchase Order** it relates to
3. Add the items and quantities being returned
4. Enter a **Reason** (e.g., "Damaged on arrival", "Wrong specification")
5. Click **Confirm Return**

> The system automatically creates a **Journal Entry** to reverse the inventory cost and records an amount owed back from the vendor (debit note).

### Purchase Return Statuses

| Status | Meaning |
|--------|---------|
| Draft | Being prepared |
| Confirmed | Return approved and sent to vendor |
| Received by Vendor | Vendor acknowledged the return |
| Refunded | Vendor issued a credit or refund |

---

## Accounts Payable (AP) Summary

Go to **Reports → Finance → AP Aging** to see:

| Column | Meaning |
|--------|---------|
| **Vendor** | Supplier name |
| **Total Due** | Outstanding balance |
| **Current** | Not yet due |
| **1–30 days** | Overdue up to 30 days |
| **31–60 days** | Overdue 31–60 days |
| **60+ days** | Seriously overdue |

---

## Next Steps

- [Record expenses →](User-Manual-Finance#record-an-expense)
- [View AP reports →](User-Manual-Reports-Analytics)
- [Back to Manual Index →](User-Manual-Home)
