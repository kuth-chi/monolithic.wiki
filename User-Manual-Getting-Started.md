# Getting Started

This guide walks you through your first login, a tour of the dashboard, and the recommended setup order so your team can start using the platform as quickly as possible.

---

## 1. First-Time Login

### Step 1 — Open the application

Navigate to your platform URL in any modern browser (Chrome, Edge, Firefox, Safari).

### Step 2 — Enter your credentials

1. On the login page, enter your **Email address**
2. Enter your **Password**
3. Click **Sign In**

> **First time?** Your system administrator will have sent you a welcome email with a temporary password. Use that password to log in, then change it immediately.

### Step 3 — Change your temporary password (first login only)

1. After logging in, you will be prompted to set a new password
2. Enter your new password (minimum 8 characters, must include a number and a special character)
3. Confirm the new password and click **Save**

---

## 2. The Dashboard

After login you land on the **Dashboard** — your home screen.

```
┌─────────────────────────────────────────────────────────┐
│  🏢 Business Name         [Notifications 🔔]  [Profile] │
├──────────────┬──────────────────────────────────────────┤
│              │                                          │
│  Navigation  │           Dashboard Widgets              │
│  Sidebar     │    [Revenue Today]  [Orders Pending]     │
│              │    [Low Stock]      [Overdue Bills]      │
│  • Dashboard │                                          │
│  • Sales     │           Recent Activity               │
│  • Purchases │    • INV-2026-0041 — $1,200 created      │
│  • Inventory │    • PO-2026-0012 — Approved             │
│  • Finance   │    • Stock LOW — SKU-00198               │
│  • Reports   │                                          │
│  • Settings  │                                          │
└──────────────┴──────────────────────────────────────────┘
```

| Area | What it shows |
|------|---------------|
| **Top bar** | Business name, notification bell, your profile menu |
| **Sidebar** | Main navigation to all modules |
| **Widgets** | Key metrics — revenue, open orders, stock alerts, overdue bills |
| **Activity feed** | Recent events across the platform |

---

## 3. Update Your Profile

1. Click your **name or avatar** in the top-right corner
2. Select **My Profile**
3. Update your **Full Name**, **Phone**, and **Language / Timezone**
4. Click **Save Changes**

---

## 4. Recommended First-Time Setup Order

Follow this order to set up the platform correctly before your team starts working:

```mermaid
flowchart TD
    A([🚀 Start]) --> B[1. Business Profile\nName, logo, address, currency]
    B --> C[2. Add Users & Roles\nCreate employee accounts]
    C --> D[3. Chart of Accounts\nFinancial account structure]
    D --> E[4. Add Warehouses\nWhere inventory is stored]
    E --> F[5. Add Inventory Items\nProducts & SKUs]
    F --> G[6. Add Customers\nWho you sell to]
    G --> H[7. Add Vendors\nWho you buy from]
    H --> I([✅ Ready to use!])

    style A fill:#3b82f6,color:#fff
    style I fill:#22c55e,color:#fff
```

| Step | Guide | Time needed |
|------|-------|-------------|
| 1 | [Business Setup](User-Manual-Business-Setup) | 5 minutes |
| 2 | [Users & Access Control](User-Manual-Users-Access-Control) | 10 minutes |
| 3 | [Finance — Chart of Accounts](User-Manual-Finance#chart-of-accounts) | 15 minutes |
| 4 | [Inventory — Add Warehouses](User-Manual-Inventory#add-a-warehouse) | 5 minutes |
| 5 | [Inventory — Add Items](User-Manual-Inventory#add-an-inventory-item) | Varies |
| 6 | [Sales — Add Customers](User-Manual-Sales#add-a-customer) | Varies |
| 7 | [Purchases — Add Vendors](User-Manual-Purchases#add-a-vendor) | Varies |

---

## 5. Navigation Tips

| Action | How |
|--------|-----|
| Go to a module | Click its name in the left sidebar |
| Search for a record | Use the 🔍 search bar at the top |
| View notifications | Click the 🔔 bell icon |
| Log out | Click your avatar → **Sign Out** |
| Collapse sidebar | Click the ← arrow at the bottom of the sidebar |

---

## 6. Understanding Permissions

You will only see menu items and buttons that your role allows. If something is missing, contact your administrator to review your permissions.

| Role example | What they can access |
|-------------|---------------------|
| **Admin** | Everything |
| **Sales Rep** | Customers, Quotations, Orders, Invoices |
| **Accountant** | Chart of Accounts, Journal Entries, Expenses, Reports |
| **Warehouse** | Inventory Items, Warehouses, Stock transactions |
| **Purchasing** | Vendors, Purchase Orders, Bills |

---

## 7. Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + K` | Open global search |
| `Ctrl + N` | Create new record (on any list page) |
| `Esc` | Close modal / cancel dialog |
| `Ctrl + S` | Save current form |

---

## Next Steps

- [Set up your Business Profile →](User-Manual-Business-Setup)
- [Add your team members →](User-Manual-Users-Access-Control)
- [Back to Manual Index →](User-Manual-Home)
