# Users & Access Control

This guide explains how to add team members, assign roles, and control what each person can see and do in the platform.

> **Who does this:** System Administrator or Business Owner

---

## Overview

```mermaid
flowchart LR
    A([👤 Create User]) --> B[Assign Role\ne.g. Sales Rep]
    B --> C[Role grants\nPermissions]
    C --> D([✅ User can\naccess features])
    A --> E[Override Permissions\noptional, user-level]
    E --> D
```

- A **User** is a person with a login (email + password)
- A **Role** is a named collection of permissions (e.g., "Sales Rep")
- A **Permission** is a specific action, like "Create Sales Invoice" or "View Reports"

---

## Add a User

### Steps

1. Go to **Settings → Users**
2. Click **+ Add User**
3. Fill in the user form:

| Field | Required | Description |
|-------|----------|-------------|
| **Full Name** | ✅ | Person's display name |
| **Email Address** | ✅ | Used to log in — must be unique |
| **Temporary Password** | ✅ | They will be asked to change it on first login |
| **Phone** | Optional | For internal reference |
| **Role(s)** | ✅ | Select one or more roles (see below) |
| **Is Active** | ✅ | Defaults to on; turn off to disable the account |

4. Click **Create User**
5. The user will receive a **welcome email** with their login details

---

## Built-in Roles

The platform comes with these default roles:

| Role | What they can do |
|------|-----------------|
| **Admin** | Full access to all modules and settings |
| **Sales Rep** | Customers, Quotations, Sales Orders, Invoices |
| **Purchasing Agent** | Vendors, Estimates, Purchase Orders, Bills |
| **Warehouse Staff** | Inventory items, Warehouses, Stock transactions |
| **Accountant** | Chart of Accounts, Journal Entries, Expenses, Reports |
| **Finance Manager** | All of Accountant + approve/post journal entries |
| **Report Viewer** | Read-only access to all reports and dashboards |

> **Tip:** A user can have multiple roles. For example, a small business owner may be both **Admin** and **Accountant**.

---

## Create a Custom Role

If the built-in roles don't fit, you can create a custom role with exactly the permissions you need.

### Steps

1. Go to **Settings → Roles**
2. Click **+ New Role**
3. Enter a **Role Name** (e.g., "Branch Manager")
4. Enter an optional **Description**
5. In the permissions list, check every action this role should be allowed to perform
6. Click **Save Role**
7. Assign this role to users as needed

---

## Permission Reference

Permissions are organized by module:

### Users & Platform
| Permission | What it allows |
|-----------|---------------|
| `users.view` | View user list and profiles |
| `users.create` | Add new users |
| `users.edit` | Edit user details |
| `users.delete` | Deactivate or delete users |
| `roles.manage` | Create and edit roles and permissions |

### Sales
| Permission | What it allows |
|-----------|---------------|
| `customers.view` | View customer list |
| `customers.create` | Add new customers |
| `quotations.create` | Create quotations |
| `sales_orders.create` | Convert quotations to orders |
| `invoices.create` | Create sales invoices |
| `credit_notes.create` | Issue credit notes / refunds |

### Purchases
| Permission | What it allows |
|-----------|---------------|
| `vendors.view` | View vendor list |
| `purchase_orders.create` | Create POs |
| `vendor_bills.create` | Record bills from vendors |
| `purchase_returns.create` | Create return orders |

### Inventory
| Permission | What it allows |
|-----------|---------------|
| `inventory.view` | View products and stock levels |
| `inventory.create` | Add new products |
| `inventory.adjust` | Do stock adjustments |
| `warehouses.manage` | Add and edit warehouses |

### Finance
| Permission | What it allows |
|-----------|---------------|
| `coa.manage` | Create and edit chart of accounts |
| `journal_entries.create` | Post journal entries |
| `journal_entries.approve` | Approve/post draft entries |
| `expenses.create` | Record expense claims |
| `reports.view` | View financial reports |

---

## Edit a User

1. Go to **Settings → Users**
2. Find the user and click their name
3. Update any fields
4. Click **Save Changes**

---

## Disable (Deactivate) a User

Deactivating a user prevents them from logging in without deleting their history.

1. Go to **Settings → Users**
2. Find the user and click their name
3. Toggle **Is Active** to **Off**
4. Click **Save Changes**

> Their historical records (invoices they created, etc.) are preserved.

---

## Reset a User's Password

1. Go to **Settings → Users**
2. Find the user and click **Reset Password**
3. A new temporary password will be emailed to them
4. They will be forced to set a new password on their next login

---

## Override Permissions for One User

If a user needs one extra permission that their role doesn't include (or one permission removed):

1. Go to **Settings → Users → [User Name] → Permissions**
2. Use the **grant** toggle to add a permission not in their role
3. Use the **deny** toggle to block a permission their role would normally allow
4. Click **Save**

> Permission overrides are user-specific and override role-level grants.

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **Least Privilege** | Users should only have the permissions they need to do their job |
| **Role Inheritance** | A user with multiple roles gets the combined set of permissions from all roles |
| **Deny Overrides Grant** | If a user-level deny is set, it overrides role-level grants |
| **Audit Trail** | All permission changes are logged for compliance |

---

## Next Steps

- [Set up inventory →](User-Manual-Inventory)
- [Start adding customers →](User-Manual-Sales)
- [Back to Manual Index →](User-Manual-Home)
