# Monolithic Business Platform — User Manual

Welcome to the **User Manual** for the Monolithic Business Platform. This guide is written for day-to-day users — no technical knowledge required.

Use the sections below to find step-by-step instructions for any task.

---

## How to Use This Manual

Each guide follows this pattern:

> **Goal** → **Who does it** → **Step-by-step instructions** → **What happens next**

Screenshots are described in text so the guide remains useful even when the UI is updated.

---

## Manual Index

| # | Guide | Who Needs It | What You Can Do |
|---|-------|-------------|-----------------|
| 0 | [All Modules (Master Guide)](User-Manual-All-Modules) | Everyone | End-to-end module map and step-by-step quick procedures |
| 🗺️ | [Create a Business — User Journey Map](User-Journey-Create-Business) | Owner (first-time setup) | End-to-end journey from registration → wizard → activation → operations |
| 1 | [Getting Started](User-Manual-Getting-Started) | New users / Admins | Create your account, log in, tour the dashboard |
| 2 | [Business Setup](User-Manual-Business-Setup) | Owner / Admin | Set up your company profile, branches, currencies |
| 3 | [Users & Access Control](User-Manual-Users-Access-Control) | Admin | Add users, assign roles and permissions |
| 4 | [Inventory](User-Manual-Inventory) | Warehouse / Stock Manager | Add products, manage warehouses, track stock |
| 5 | [Sales](User-Manual-Sales) | Sales Team | Create customers, quotations, orders, invoices |
| 6 | [Purchases](User-Manual-Purchases) | Purchasing Team | Add vendors, create purchase orders, pay bills |
| 7 | [Vendors](User-Manual-Vendors) | Purchasing / Finance | Manage suppliers, AP profiles, vendor bills, overdue payables |
| 8 | [Finance & Accounting](User-Manual-Finance) | Accountant / Finance | Chart of accounts, journal entries, expenses |
| 9 | [Reports & Analytics](User-Manual-Reports-Analytics) | Manager / Owner | Run financial reports, dashboards, exports |
| 10 | [Platform Settings](User-Manual-Platform-Settings) | Admin | Themes, feature flags, notifications, templates |
| 11 | [My Profile](User-Manual-My-Profile) | All Users | View and edit your own name, phone number, and profile details |

---

## Quick Reference — Common Tasks

| I want to… | Go to |
|------------|-------|
| Start from scratch — create a business | [Create a Business — User Journey Map](User-Journey-Create-Business) |
| Add a new employee login | [Users & Access Control → Add a User](User-Manual-Users-Access-Control#add-a-user) |
| Add a new product to sell | [Inventory → Add an Inventory Item](User-Manual-Inventory#add-an-inventory-item) |
| Create a quote for a customer | [Sales → Create a Quotation](User-Manual-Sales#create-a-quotation) |
| Convert a quote into an order | [Sales → Convert Quotation to Sales Order](User-Manual-Sales#convert-quotation-to-sales-order) |
| Generate an invoice | [Sales → Create a Sales Invoice](User-Manual-Sales#create-a-sales-invoice) |
| Add a supplier | [Purchases → Add a Vendor](User-Manual-Purchases#add-a-vendor) |
| Place a purchase order | [Purchases → Create a Purchase Order](User-Manual-Purchases#create-a-purchase-order) |
| Record a vendor bill | [Purchases → Record a Vendor Bill](User-Manual-Purchases#record-a-vendor-bill) |
| Record an expense | [Finance → Record an Expense](User-Manual-Finance#record-an-expense) |
| View profit & loss | [Reports → Profit & Loss Report](User-Manual-Reports-Analytics#profit-and-loss-report) |
| Change the system theme | [Platform Settings → Themes](User-Manual-Platform-Settings#themes) |
| Update my name or phone number | [My Profile → Edit Your Profile](User-Manual-My-Profile#edit-your-profile) |
| Understand who can see my data | [My Profile → Self-Data Access](User-Manual-My-Profile#understanding-self-data-access) |

---

## Understanding Statuses

Many records in the system move through a lifecycle. Here is a quick reference:

### Document Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Created but not yet confirmed — can still be edited |
| **Pending** | Submitted and waiting for action |
| **Confirmed** | Approved and locked — no further editing |
| **Completed** | All actions done (delivered, paid, received) |
| **Cancelled** | Voided — no longer active |
| **Overdue** | Past the due date and not yet paid/completed |
| **On Hold** | Temporarily paused |

### User & Record Statuses

| Status | Meaning |
|--------|---------|
| **Active** | In use |
| **Inactive** | Disabled but not deleted |

---

## Getting Help

- Use the **?** icon on any page for context-sensitive help
- Check the [Developer Guide](Platform-Foundation-Developer-Guide) if you need to integrate or extend the platform
- Contact your system administrator for access issues

---

## Platform Version

| Item | Detail |
|------|--------|
| Platform | Monolithic Business Platform |
| Backend | ASP.NET Core (.NET 9) |
| Frontend | Next.js 15 |
| Last updated | February 2026 |
