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
| **Owner** | Full access to everything — assigned to the first registered user of each business |
| **System Admin** | Platform-level administration: users, roles, permissions, system settings |
| **Staff** | Standard operational access; can view/edit their own profile |
| **User** | Limited access; can only view/edit their own profile and assigned module features |

> **Tip:** A user can have multiple roles. Permissions are combined — the user gets the union of all role permissions.

> **Note:** Built-in roles (**Owner**, **System Admin**, **Staff**, **User**) cannot be deleted. They are protected by the platform to ensure every business always has at least one fully privileged account.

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

Permissions follow the format **`module:resource:action`** and are organized by module. Permissions marked 🔒 are self-scoped — they apply to **your own data only**.

### Users & Platform
| Permission Key | What it allows |
|----------------|----------------|
| `users:profiles:read` | View any user's profile (admin-level) |
| `users:profiles:write` | Edit any user's profile (admin-level) |
| `users:profiles:delete` | Deactivate or delete any user account |
| `users:profiles:self` 🔒 | View & edit **your own** profile only |
| `roles:read` | View roles and their permission assignments |
| `roles:write` | Create and edit custom roles |
| `roles:delete` | Delete custom roles (built-in roles are protected) |
| `roles:assign` | Assign roles to users |

> 🔒 **Self-scoped permissions** use the `self` action token. The platform automatically enforces ownership — a `users:profiles:self` holder can only access their own record, never another user's.

### Sales
| Permission Key | What it allows |
|----------------|----------------|
| `sales:customers:read` | View customer list |
| `sales:customers:write` | Add and edit customers |
| `sales:quotations:write` | Create quotations |
| `sales:orders:write` | Convert quotations to sales orders |
| `sales:invoices:write` | Create sales invoices |
| `sales:credit-notes:write` | Issue credit notes / refunds |

### Purchases
| Permission Key | What it allows |
|----------------|----------------|
| `purchases:vendors:read` | View vendor list |
| `purchases:orders:write` | Create purchase orders |
| `purchases:bills:write` | Record bills from vendors |
| `purchases:returns:write` | Create purchase return orders |

### Inventory
| Permission Key | What it allows |
|----------------|----------------|
| `inventory:items:read` | View products and stock levels |
| `inventory:items:write` | Add and edit products |
| `inventory:adjustments:write` | Post stock adjustments |
| `inventory:warehouses:write` | Add and edit warehouses |

### Finance
| Permission Key | What it allows |
|----------------|----------------|
| `finance:coa:write` | Create and edit chart of accounts |
| `finance:journal-entries:write` | Post journal entries |
| `finance:journal-entries:approve` | Approve and post draft entries |
| `finance:expenses:write` | Record expense claims |
| `finance:reports:read` | View financial reports |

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

## Self-Data Permissions

Starting from **v0.6.0**, the platform supports **self-scoped permissions** — a hybrid RBAC + ABAC model that automatically grants you access to your own records, independent of admin-level permissions.

### How Access is Decided

```mermaid
flowchart TD
    R([Access request to a user profile]) --> SA{Super-admin\n *:full ?}
    SA -- Yes --> G1([✅ Full Access])
    SA -- No --> OWN{Requester =\nRecord Owner?}
    OWN -- Yes --> G2([✅ Owner Access])
    OWN -- No --> PERM{Holds elevated\npermission?}
    PERM -- Yes --> G3([✅ Elevated Access])
    PERM -- No --> D([❌ 403 Forbidden])
```

| Access Level | Who qualifies |
|---|---|
| **Super-admin** | Holders of `*:full` — bypasses all other checks |
| **Owner (self)** | The user whose ID matches the resource's owner ID |
| **Elevated** | Holders of `users:profiles:read` / `users:profiles:write` |

> All three levels are checked server-side on every request. Client-side UI guards are presentation aids only and cannot be relied on for security.

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| **Least Privilege** | Users should only have the permissions they need to do their job |
| **Role Union** | A user with multiple roles gets the combined set of permissions from all roles |
| **Self-Scoped Permission** | Permissions ending in `:self` are ownership-enforced — they only apply to the holder's own records |
| **Protected Roles** | Built-in roles (Owner, System Admin, Staff, User) cannot be deleted |
| **Audit Trail** | All permission changes are logged for compliance |

---

## Next Steps

- [View & edit your own profile →](User-Manual-My-Profile)
- [Set up inventory →](User-Manual-Inventory)
- [Start adding customers →](User-Manual-Sales)
- [Back to Manual Index →](User-Manual-Home)
