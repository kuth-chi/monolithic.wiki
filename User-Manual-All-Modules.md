# User Manual — All Modules

## Introduction

This manual provides step-by-step guidance for every functional module in the Monolithic Business Platform. It is designed to help first-time users complete day-to-day tasks with minimal confusion.

## Intended Audience

- First-time users with basic technical literacy
- Business owners and managers
- Finance, sales, purchasing, inventory, and operations staff
- System administrators (for setup and access control)

## Prerequisites

Before using module workflows, ensure:

- You can sign in successfully
- Your business profile is configured
- Your user role has the required permissions
- At least one active business is selected in the business switcher

## System Requirements

| Item | Minimum Requirement |
|---|---|
| Browser | Latest Chrome, Edge, Firefox, or Safari |
| Screen size | 1366x768 or higher recommended |
| Network | Stable internet connection |
| Account | Active user account with assigned role |

## Installation / Setup

For first-time setup, complete these in order:

1. Open the platform URL and sign in.
2. Complete **Business Setup** (company profile and settings).
3. Create user accounts and assign roles.
4. Verify module permissions for each role.
5. Open **Operation** workspace from the application launcher.

## Getting Started

Use this path when starting your daily work:

1. Open **Applications** from the top navigation.
2. Select the app you need (for example, **Finance**, **Sales**, **Vendors**).
3. Confirm the active business shown in the header.
4. Use the left menu to navigate to module pages.

> **Note:** Navigation in the frontend uses `/operation/<module>` for operation apps and `/admin/<module>` for administration apps.

## Core Features (by Module)

| Module | Primary Purpose | Typical Users |
|---|---|---|
| Business | Company settings, branding, chart of accounts, currencies | Owner, Admin, Accountant |
| Finance | Bank accounts, journal entries, expenses, financial reports | Accountant, Finance Manager |
| Inventory | Items, warehouses, stock movements | Warehouse, Operations |
| Sales | Customers, quotations, orders, invoices, credit notes | Sales Team |
| Purchases | RFQ, purchase orders, purchase returns | Procurement Team |
| Vendors | Vendor master data, AP profiles, bills, overdue payables | Procurement, Accountant |
| Analytics | Dashboards, trends, reports | Manager, Owner |
| Users & Access | Users, roles, permissions, profile | Admin |
| Platform Settings | Themes, feature controls, notifications, templates | Admin |

## Step-by-Step Procedures

### 1) Business Module

#### Common goal: update business settings

1. Open **Applications**.
2. Select **Business**.
3. In the left menu, click **Settings**.
4. Update required fields.
5. Click **Save**.

#### Common goal: review chart of accounts

1. Open **Business** module.
2. Click **Chart of Accounts**.
3. Use search and filters to locate accounts.
4. Open an account to review details.

### 2) Finance Module

#### Common goal: post a journal entry

1. Open **Finance** from Applications.
2. Click **Journal Entries**.
3. Click **New**.
4. Enter date, reference, and line items.
5. Verify debits equal credits.
6. Click **Post**.

#### Common goal: run a financial report

1. In **Finance**, click **Financial Reports**.
2. Choose report type.
3. Select date range.
4. Click **Run Report**.
5. Export if needed.

### 3) Inventory Module

#### Common goal: create an item

1. Open **Inventory**.
2. Click **Items**.
3. Click **New**.
4. Enter item details and unit settings.
5. Click **Save**.

#### Common goal: record stock movement

1. In **Inventory**, click **Stock Movements**.
2. Click **New Movement**.
3. Select item, warehouse, and quantity.
4. Enter reason or reference.
5. Click **Post**.

### 4) Sales Module

#### Common goal: create a quotation

1. Open **Sales**.
2. Click **Quotations**.
3. Click **New Quotation**.
4. Select customer and add items.
5. Click **Save** or **Confirm**.

#### Common goal: issue an invoice

1. In **Sales**, click **Invoices (AR)**.
2. Click **New Invoice**.
3. Enter customer and invoice lines.
4. Verify totals.
5. Click **Post**.

### 5) Purchases Module

#### Common goal: create a purchase order

1. Open **Purchases**.
2. Click **Purchase Orders**.
3. Click **New Purchase Order**.
4. Select vendor and add lines.
5. Click **Confirm**.

#### Common goal: process a purchase return

1. In **Purchases**, click **Purchase Returns**.
2. Click **New Return**.
3. Select source order and return lines.
4. Enter return reason.
5. Click **Confirm Return**.

### 6) Vendors Module

#### Common goal: add a vendor

1. Open **Vendors**.
2. Click **All Vendors**.
3. Click **Add Vendor**.
4. Enter profile details.
5. Click **Save**.

#### Common goal: review overdue payables

1. Open **Vendors**.
2. Click **Overdue Payables**.
3. Filter by vendor or date.
4. Open a bill to review actions.

### 7) Analytics Module

#### Common goal: review KPI dashboard

1. Open **Analytics**.
2. Click **Dashboard**.
3. Set business/date filters.
4. Review KPI cards and charts.

#### Common goal: inspect trend reports

1. In **Analytics**, click **Trends**.
2. Choose metric and time range.
3. Compare periods if needed.
4. Export data when required.

### 8) Users & Access Control Module

#### Common goal: create a user

1. Open **Admin** workspace.
2. Open **Users & Access**.
3. Click **All Users**.
4. Click **Add User**.
5. Enter user details.
6. Assign role.
7. Click **Save**.

#### Common goal: update role permissions

1. In **Users & Access**, click **Roles**.
2. Open a role.
3. Adjust permissions.
4. Click **Save**.

### 9) Platform Settings

#### Common goal: apply visual theme

1. Open **Settings**.
2. Click **Themes**.
3. Select a theme.
4. Click **Apply**.

#### Common goal: configure notifications

1. Open **Settings**.
2. Click **Notifications**.
3. Set channels and rules.
4. Click **Save**.

## Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Module is missing in Applications | Permission not granted | Ask admin to assign required role/permissions |
| You cannot save a record | Required fields are missing | Complete required fields marked in the form |
| Page opens but data is empty | Wrong business context selected | Switch to the correct business in the header |
| Access denied message | Restricted action | Use an account with proper permission |
| Report export fails | Network/browser interruption | Retry export and verify connection |

> **Warning:** Do not use browser back/refresh during critical posting actions (for example, journal posting or payment posting) unless the system confirms completion.

## FAQs

### Q1: Why do I only see some modules?
Your role controls visible modules and actions. Contact your administrator for access updates.

### Q2: Can I work across multiple businesses?
Yes. Use the business switcher to change active context before creating or approving records.

### Q3: Why are menu names different from older screenshots?
Menus may be reorganized by workspace (`Operation` vs `Admin`) after upgrades.

### Q4: What if a button name is slightly different?
Use the nearest matching action in the same section. UI labels can vary by release.

## Glossary

| Term | Meaning |
|---|---|
| AP | Accounts Payable (money you owe vendors) |
| AR | Accounts Receivable (money customers owe you) |
| COA | Chart of Accounts |
| Journal Entry | Accounting record with debit and credit lines |
| RFQ | Request for Quotation |
| KPI | Key Performance Indicator |
| Business Context | The active business tenant currently selected |

## Support / Contact Information

- First line support: your internal system administrator
- Access and permissions: Admin team
- Data correction requests: module owner (Finance, Sales, Inventory, etc.)

For module-specific guides, use:

- [User Manual Home](User-Manual-Home)
- [Vendors User Manual](User-Manual-Vendors)
- [Finance User Manual](User-Manual-Finance)
- [Sales User Manual](User-Manual-Sales)
- [Purchases User Manual](User-Manual-Purchases)
- [Inventory User Manual](User-Manual-Inventory)
- [Reports & Analytics User Manual](User-Manual-Reports-Analytics)
- [Users & Access Control User Manual](User-Manual-Users-Access-Control)
- [Platform Settings User Manual](User-Manual-Platform-Settings)
