# User Journey — Create a Business from Scratch

A complete end-to-end walkthrough of setting up a new business on the SMERP platform, from first registration through to day-one operations. Covers every screen, decision point, and system action in sequence.

> **Who this is for:** A person starting fresh — no prior account, no existing business on the platform.

---

## Journey Overview

```mermaid
journey
    title Business Setup Journey — SMERP Platform
    section Account
      Visit platform URL:        5: Owner
      Register account:          5: Owner
      Verify email:              4: Owner
      First login:               5: Owner
    section Business Creation
      Launch Create Business:    5: Owner
      Step 1 - Business Info:    4: Owner
      Step 2 - Address:          4: Owner
      Step 3 - Copy Business ID: 4: Owner
      Contact support / activate: 3: Owner, Support
      Activation confirmed:      5: Owner, Support
    section Workspace Setup
      Configure business profile: 4: Owner
      Set currency & fiscal year: 3: Owner
      Configure Chart of Accounts: 3: Owner, Accountant
      Add warehouses:            3: Owner
    section Team Setup
      Add users:                 4: Owner
      Assign roles:              4: Owner
      Team confirms access:      5: Staff
    section Operational Readiness
      Add vendors / suppliers:   4: Staff
      Add inventory items:       4: Staff
      Create first purchase order: 5: Staff
      Add customers:             4: Staff
      Create first sales order:  5: Staff
```

---

## Stage 1 — Account Registration

### 1.1 Visit the Platform

| Actor | Action | System Response |
|-------|--------|-----------------|
| Owner | Opens the platform URL in a browser | Login page loads |
| Owner | Clicks **Sign Up** or **Create Account** | Registration form appears |

### 1.2 Register

```
┌──────────────────────────────────────────┐
│           Create Your Account            │
│                                          │
│  Full Name   [ Jane Doe              ]   │
│  Email       [ jane@company.com      ]   │
│  Password    [ ••••••••••••••        ]   │
│  Confirm     [ ••••••••••••••        ]   │
│                                          │
│           [ Create Account ]             │
└──────────────────────────────────────────┘
```

| Field | Rule |
|-------|------|
| Full Name | 2–120 characters |
| Email | Valid format, unique in the system |
| Password | 8+ characters, must include number and special character |

> **First-user rule:** The very first person to register on a fresh platform instance is automatically assigned the **Owner** role with full administrative access (`*:full`). After that, new accounts must be created by an existing administrator.

### 1.3 Email Verification

1. A verification email is sent to the registered address
2. Owner clicks the **Verify Email** link in the email
3. Account is activated and ready to log in

---

## Stage 2 — First Login

### 2.1 Sign In

1. Go to the platform login page
2. Enter **Email** and **Password**
3. Click **Sign In**

### 2.2 Onboarding Redirect

After the first successful login with no existing business, the platform automatically redirects to:

```
/workspace/business/create
```

```mermaid
flowchart TD
    A([First Login]) --> B{Has default\nbusiness?}
    B -- Yes --> C([Go to Workspace Dashboard])
    B -- No --> D{Has Business.Create\npermission / license?}
    D -- Yes --> E([Business Creation Wizard])
    D -- No --> F([Contact License Page\n/workspace/contact-license])

    style E fill:#3b82f6,color:#fff
    style F fill:#f59e0b,color:#fff
```

---

## Stage 3 — Business Creation Wizard

A **3-step guided wizard** walks the Owner through creating the business entity.

### Step 1 — Business Info

```
┌─────────────────────────────────────────────────┐
│  ● Business Info  ──  Address  ──  Complete      │
│                                                  │
│  Business Name *    [ Acme Trading Co.       ]   │
│  Business Code *    [ ACME                   ]   │
│  Industry           [ Retail ▼               ]   │
│  Phone              [ +1-555-0100            ]   │
│  Email              [ info@acme.com          ]   │
│                                                  │
│                              [ Next → ]          │
└─────────────────────────────────────────────────┘
```

| Field | Required | Rules |
|-------|----------|-------|
| **Business Name** | ✅ | 2–120 characters |
| **Business Code** | ✅ | 2–20 characters, unique, uppercase letters/numbers |
| **Industry** | Optional | Select from list (Retail, Wholesale, Services, Manufacturing, etc.) |
| **Phone** | Optional | International format recommended |
| **Email** | Optional | Business contact email |

### Step 2 — Business Address

```
┌─────────────────────────────────────────────────┐
│  ✓ Business Info  ──  ● Address  ──  Complete    │
│                                                  │
│  Street Address *   [ 123 Main Street        ]   │
│  City *             [ New York               ]   │
│  State / Province   [ NY                     ]   │
│  Postal Code        [ 10001                  ]   │
│  Country *          [ United States ▼        ]   │
│                                                  │
│  [ ← Back ]                     [ Create → ]    │
└─────────────────────────────────────────────────┘
```

Clicking **Create** calls `POST /api/v1/owner/businesses` and creates the business record.

### Step 3 — Complete & Activation

```
┌─────────────────────────────────────────────────┐
│  ✓ Business Info  ──  ✓ Address  ──  ● Complete  │
│                                                  │
│  ✅  Business Created!                           │
│                                                  │
│  Your Business ID                                │
│  ┌─────────────────────────────────────────┐    │
│  │  3f7a1c20-...  [📋 Copy]                │    │
│  └─────────────────────────────────────────┘    │
│                                                  │
│  To activate, send this ID to support:           │
│  ┌─────────────────────────────────────────┐    │
│  │  Subject: Business Activation Request   │    │
│  │  Company: Acme Trading Co.              │    │
│  │  Business ID: 3f7a1c20-...             │    │
│  └─────────────────────────────────────────┘    │
│                                                  │
│  [ 🔄 Check Activation ]                        │
└─────────────────────────────────────────────────┘
```

**Activation flow:**
```mermaid
sequenceDiagram
    actor Owner
    participant Platform
    participant Support

    Owner->>Platform: Creates business (Step 1–2)
    Platform-->>Owner: Returns Business ID
    Owner->>Support: Sends email with Business ID
    Support->>Platform: Activates license for Business ID
    Owner->>Platform: Clicks "Check Activation"
    Platform-->>Owner: ✅ Activated → redirect to /workspace/business/:id/subscribe
```

---

## Stage 4 — Workspace Configuration

Once the business is activated the Owner lands in the **Workspace**. Before the team can work, four configuration areas need to be completed.

### 4.1 Business Profile

**Path:** Settings → Business Profile

| What to set | Why it matters |
|-------------|---------------|
| Logo | Appears on all invoices and reports |
| Legal name, registration number, tax ID | Required for compliant invoicing |
| Address | Printed on documents |
| Contact email / phone | Displayed to customers and vendors |

### 4.2 Currency & Fiscal Year

**Path:** Settings → Business Profile → Currency / Finance

```mermaid
flowchart LR
    A([Open Settings]) --> B[Set Default Currency\ne.g. USD, KHR, EUR]
    B --> C[Set Fiscal Year\nStart Month]
    C --> D[Set Tax / VAT Rate\nInclusive or Exclusive]
    D --> E([Finance settings complete ✅])
```

### 4.3 Chart of Accounts

**Path:** Settings → Finance → Chart of Accounts

The platform pre-seeds a starter chart of accounts. Review and customise:

1. Go to **Finance → Chart of Accounts**
2. Verify that account groups exist: Assets, Liabilities, Equity, Revenue, Cost of Sales, Expenses
3. Add any business-specific accounts as needed
4. Mark accounts as **Active**

> This step can be done in parallel by an **Accountant** role while the Owner does other setup tasks.

### 4.4 Warehouses

**Path:** Inventory → Warehouses → + Add Warehouse

At least one warehouse must exist before adding inventory items.

| Field | Example |
|-------|---------|
| Warehouse Name | Main Warehouse |
| Code | WH-01 |
| Address | 123 Industrial Park |

---

## Stage 5 — Team Setup

### 5.1 Add Users

**Path:** Settings → Users → + Add User

```
┌──────────────────────────────────────────┐
│  Add New User                            │
│                                          │
│  Full Name   [ Alice Smith           ]   │
│  Email       [ alice@company.com     ]   │
│  Password    [ (temporary)           ]   │
│  Role(s)     [ Staff ▼               ]   │
│  Is Active   [ ✅ On                 ]   │
│                                          │
│           [ Create User ]               │
└──────────────────────────────────────────┘
```

> The new user receives a welcome email. On first login they must change their temporary password.

### 5.2 Assign Roles

| Role | Assign to |
|------|-----------|
| **System Admin** | IT or senior admin staff who manage platform settings |
| **Staff** | Operational employees (sales, purchasing, warehouse, accounting) |
| **User** | Limited-access users (e.g. read-only reporting access) |

> Custom roles can be created at **Settings → Roles → + New Role** with a specific combination of permissions.

### 5.3 Verify Team Access

Each new user should:
1. Log in with their temporary credentials
2. Change their password
3. Confirm they can see the modules expected for their role
4. Update their profile at **My Profile** (name, phone)

---

## Stage 6 — Operational Readiness

Follow this sequence — vendors and items come first so the first purchase order can be raised before customers are added.

### 6.1 Add Vendors / Suppliers

**Path:** Purchases → Vendors → + Add Vendor

| Field | Description |
|-------|-------------|
| Vendor Name | Supplier company name |
| Contact Details | Email, phone, account manager |
| Payment Terms | E.g. Net 60 |
| Bank Account | For payment processing |
| Currency | If buying in a foreign currency |

### 6.2 Add Inventory Items

**Path:** Inventory → Items → + Add Item

For each product or service:

| Field | Description |
|-------|-------------|
| Item Name & SKU | Unique product code |
| Category | E.g. Electronics, Clothing, Services |
| Unit of Measure | Each, Kg, Litre, Hour |
| Sale Price | Default selling price |
| Purchase Price | Default buying price |
| Reorder Level | Minimum stock before alert triggers |
| Warehouse Location | Which warehouse holds this item |

### 6.3 Create First Purchase Order

**Path:** Purchases → Vendors → select vendor → + New Purchase Order

1. Select the vendor created in step 6.1
2. Add line items with quantities and agreed prices
3. Review totals and tax; click **Save**
4. Send the PO to the vendor
5. When goods arrive: click **Receive Goods** — stock levels update automatically
6. Record the **Vendor Bill** and pay it when due

> Stock is now populated in your warehouse and ready to sell.

### 6.4 Add Customers

**Path:** Sales → Customers → + Add Customer

| Field | Description |
|-------|-------------|
| Customer Name | Individual or company name |
| Email / Phone | Contact details |
| Billing Address | For invoices |
| Currency | If selling in a foreign currency |
| Payment Terms | E.g. Net 30 |

### 6.5 Create First Sales Order

**Path:** Sales → Customers → select customer → + New Quotation

1. Select the customer created in step 6.4
2. Add line items from the items added in step 6.2
3. Set prices, apply tax, review totals
4. Send the quotation to the customer for approval
5. Click **Convert to Sales Order** once confirmed
6. Click **Create Invoice** when goods are ready to ship
7. Mark the invoice as **Paid** when payment is received

---

## Stage 7 — Finance & Ongoing Operations

With the first purchase order and sales order raised, the platform begins posting financial entries automatically.

```mermaid
flowchart TD
    subgraph Purchases
        P1([PO created in Stage 6.3]) --> P2[Receive Goods
Stock updated]
        P2 --> P3[Vendor Bill recorded]
        P3 --> P4[Pay Vendor]
    end

    subgraph Sales
        S1([Sales Order created in Stage 6.5]) --> S2[Invoice generated]
        S2 --> S3[Record Payment received]
    end

    subgraph Finance
        P4 --> F1[Journal Entry auto-posted]
        S3 --> F1
        F1 --> F2[Review Reports
P&L, Balance Sheet]
    end
```

> Journal entries for all purchase and sales transactions are posted automatically. Review them at **Finance → Journal Entries**.

---

## Complete Journey Flowchart

```mermaid
flowchart TD
    A([🌐 Visit Platform]) --> B[Sign Up\nFirst user = Owner]
    B --> C[Verify Email]
    C --> D[First Login]
    D --> E{Has business?}
    E -- No --> F[Business Creation Wizard\nStep 1: Info → Step 2: Address]
    F --> G[Copy Business ID\nContact Support for Activation]
    G --> H{Activation\nconfirmed?}
    H -- No --> G
    H -- Yes --> I[Workspace Unlocked]
    E -- Yes --> I

    I --> J[Configure Business Profile\nLogo · Address · Tax · Currency]
    J --> K[Set up Chart of Accounts]
    K --> L[Add Warehouses]
    L --> M[Add Team Members\nAssign Roles]
    M --> N1[Add Vendors]
    N1 --> N2[Add Inventory Items]
    N2 --> N3[First Purchase Order
Receive Goods]
    N3 --> N4[Add Customers]
    N4 --> N5[First Sales Order]
    N5 --> P([✅ Ready for Operations])

    P --> S[Finance
Reports · Journal Entries]

    style A fill:#6366f1,color:#fff
    style P fill:#22c55e,color:#fff
    style S fill:#8b5cf6,color:#fff
```

---

## Setup Checklist

Use this checklist to track progress for a new business:

### Account & Business
- [ ] Account registered and email verified
- [ ] Business created (name, code, address)
- [ ] Business ID sent to support for activation
- [ ] Activation confirmed — workspace unlocked

### Configuration
- [ ] Business logo uploaded
- [ ] Legal name, registration number, and tax ID filled in
- [ ] Default currency set
- [ ] Fiscal year start month set
- [ ] Tax / VAT rate configured
- [ ] Chart of Accounts reviewed and customised
- [ ] At least one warehouse added

### Team
- [ ] All user accounts created
- [ ] Roles assigned to each user
- [ ] Each user has logged in and changed their temporary password
- [ ] Each user can access the modules required for their role

### Operational Data
- [ ] All vendors / suppliers added
- [ ] All inventory items / services added
- [ ] First purchase order raised and goods received
- [ ] All customers added
- [ ] First sales order created
- [ ] Opening stock balances entered (via stock adjustment) — for pre-existing stock
- [ ] Opening financial balances entered (via journal entries)

---

## Estimated Time to Go Live

| Phase | Estimated Time |
|-------|---------------|
| Account registration & verification | 5 minutes |
| Business creation wizard | 5 minutes |
| Activation (depends on support) | Minutes to hours |
| Business profile & finance settings | 15 minutes |
| Chart of accounts setup | 30–60 minutes |
| Add warehouses | 5 minutes |
| Add team members | 10–30 minutes |
| Add inventory items | Varies (30 min to several hours) |
| Add customers & vendors | Varies |
| **Total (minimum viable)** | **~2 hours** |

---

## Related Guides

- [Getting Started →](User-Manual-Getting-Started)
- [Business Setup →](User-Manual-Business-Setup)
- [Users & Access Control →](User-Manual-Users-Access-Control)
- [Finance & Chart of Accounts →](User-Manual-Finance)
- [Inventory Setup →](User-Manual-Inventory)
- [Sales Workflow →](User-Manual-Sales)
- [Purchases Workflow →](User-Manual-Purchases)
- [Back to Manual Index →](User-Manual-Home)
