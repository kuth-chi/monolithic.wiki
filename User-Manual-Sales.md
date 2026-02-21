# Sales

This guide covers everything in the Sales module — from adding customers to collecting payment.

> **Who does this:** Sales Representative, Sales Manager

---

## The Sales Journey

```mermaid
flowchart LR
    A([👤 Add Customer]) --> B[Create Quotation\nQUO-2026-xxxxx]
    B -->|Accepted| C[Sales Order\nSO-2026-xxxxx]
    B -->|Rejected| Z([❌ Close])
    C -->|Goods dispatched| D[Sales Invoice\nINV-2026-xxxxx]
    D -->|Customer overpaid or returns| E[Credit Note\nCRN-2026-xxxxx]
    D -->|Payment received| F([✅ Paid])
    E -->|Applied to invoice| F

    style F fill:#22c55e,color:#fff
    style Z fill:#ef4444,color:#fff
```

---

## Add a Customer

A **Customer** is any person or company you sell to.

### Steps

1. Go to **Sales → Customers**
2. Click **+ Add Customer**
3. Fill in the details:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | ✅ | Customer's full name or company name |
| **Email** | ✅ | Billing and communication email |
| **Phone** | Optional | Contact number |
| **Currency** | ✅ | The currency used for this customer's invoices |
| **Payment Terms** | Optional | E.g., "Net 30" — due 30 days after invoice date |
| **Tax ID / VAT** | Optional | For B2B customers |
| **Is Active** | ✅ | Toggle off to archive a customer |

4. Click **Save Customer**

### Add a Delivery Address

1. Open the customer record
2. Click **Addresses → + Add Address**
3. Fill in the address fields and mark one as **Default**
4. Click **Save**

### Add a Contact Person

For B2B customers with multiple contacts:

1. Open the customer record
2. Click **Contacts → + Add Contact**
3. Enter name, email, phone, and mark one as **Primary**
4. Click **Save**

---

## Create a Quotation

A **Quotation** (also called a Quote or Proposal) is a formal price offer sent to a customer before they commit to buying.

### Steps

1. Go to **Sales → Quotations**
2. Click **+ New Quotation**
3. Fill in the header:

| Field | Required | Description |
|-------|----------|-------------|
| **Customer** | ✅ | Select from your customer list |
| **Quotation Date** | ✅ | Date the quote is issued |
| **Expiry Date** | ✅ | Date after which the price is no longer valid |
| **Reference** | Optional | Your internal or customer's reference number |
| **Notes** | Optional | Terms, delivery notes, or special conditions |

4. Add line items:
   - Click **+ Add Line**
   - Search for an **Inventory Item** or type a free-text description
   - Enter **Quantity** and **Unit Price**
   - The **Line Total** is calculated automatically
   - Add a **Discount %** if applicable

5. Review the **Subtotal**, **Tax**, and **Total**
6. Click **Save as Draft** to save for later, or **Confirm** to send to the customer

### Quotation Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet sent |
| Sent | Emailed to the customer |
| Accepted | Customer confirmed — ready to convert |
| Rejected | Customer declined |
| Expired | Past expiry date without a decision |
| Cancelled | Voided |

### Send a Quotation by Email

1. Open the quotation
2. Click **Send Email**
3. The system pre-fills the email with your quotation details using your email template
4. Review and edit the message if needed
5. Click **Send**

---

## Convert Quotation to Sales Order

When the customer accepts, convert the quotation into a confirmed Sales Order.

### Steps

1. Open the accepted quotation
2. Click **Convert to Sales Order**
3. Review the order details (items and prices are copied from the quotation)
4. Optionally adjust:
   - Delivery date
   - Delivery address
   - Order notes
5. Click **Confirm Order**

> The quotation status changes to **Accepted** and a new Sales Order is created with status **Confirmed**.

---

## Create a Sales Order Directly

If no quotation was issued, you can create a Sales Order directly.

1. Go to **Sales → Sales Orders**
2. Click **+ New Sales Order**
3. Fill in customer, date, and line items (same as quotation)
4. Click **Confirm Order**

### Sales Order Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet confirmed |
| Confirmed | Approved and locked |
| Partially Delivered | Some items dispatched |
| Delivered | All items dispatched |
| Cancelled | Voided |

---

## Create a Sales Invoice

A **Sales Invoice** requests payment from the customer for goods or services delivered.

### Steps

#### From a Sales Order (recommended)

1. Open a **Delivered** or **Confirmed** Sales Order
2. Click **Create Invoice**
3. All items from the order are pre-filled
4. Set the **Invoice Date** and **Due Date**
5. Click **Post Invoice**

#### Create Manually

1. Go to **Sales → Invoices**
2. Click **+ New Invoice**
3. Select customer, date, due date, and add line items
4. Click **Post Invoice**

### Invoice Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet sent to customer |
| Posted | Confirmed and awaiting payment |
| Partially Paid | Some payment received |
| Paid | Fully settled |
| Overdue | Past due date with balance remaining |
| Cancelled | Voided |

### Record a Payment on an Invoice

1. Open the invoice
2. Click **Record Payment**
3. Enter:
   - **Amount received**
   - **Payment date**
   - **Payment method** (Cash / Bank Transfer / Card)
   - **Reference** (bank transaction ID, cheque number, etc.)
4. Click **Save Payment**

> If the payment matches the balance exactly, the invoice status changes to **Paid** automatically.

---

## Issue a Credit Note

A **Credit Note** reverses or reduces a posted invoice — used for returns, overcharges, or goodwill credits.

### Steps

1. Open the original **Sales Invoice**
2. Click **Create Credit Note**
3. Select the lines to credit (all or partial)
4. Enter the **Reason**
5. Click **Post Credit Note**

### Apply a Credit Note to an Invoice

1. Open the invoice you want to apply the credit to
2. Click **Apply Credit**
3. Select the credit note from the list
4. Click **Apply**

---

## Sales Reports

| Report | Where to find it | What it shows |
|--------|-----------------|---------------|
| Sales by Customer | Reports → Sales → By Customer | Revenue per customer |
| Sales by Period | Reports → Sales → By Period | Monthly/quarterly totals |
| Outstanding Invoices (AR Aging) | Reports → Finance → AR Aging | Who owes you and how overdue |
| Top Products | Reports → Sales → Top Products | Best-selling items |

---

## Next Steps

- [Manage purchases from vendors →](User-Manual-Purchases)
- [View financial reports →](User-Manual-Reports-Analytics)
- [Back to Manual Index →](User-Manual-Home)
