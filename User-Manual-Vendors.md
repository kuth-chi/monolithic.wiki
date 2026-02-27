# Vendors User Manual

## Introduction

This guide explains how to use the **Vendors** module to maintain supplier records, track payables, and manage vendor-related financial data.

## Intended Audience

- Procurement staff
- Finance and accounting staff
- Business managers
- Administrators (for vendor classes and credit terms)

## Prerequisites

Before starting:

- You are signed in and assigned to the correct business
- You have one or more vendor permissions (read/write)
- The active business context is correct

## System Requirements

| Item | Requirement |
|---|---|
| Browser | Latest Chrome, Edge, Firefox, or Safari |
| Access | Vendor module permission |
| Workspace | Operation workspace for daily tasks; Admin for configuration |

## Installation / Setup

No separate installation is required.

Initial setup checklist:

1. Confirm permission assignment for vendor actions.
2. Open **Vendors** from the application launcher.
3. Verify menu pages are visible:
   - **All Vendors**
   - **AP Profiles**
   - **Vendor Bank Accts**
   - **Vendor Bills (AP)**
   - **Overdue Payables**

> **Note:** Admin users also have vendor configuration pages under `/admin/vendors`.

## Getting Started

1. Open **Applications**.
2. Select **Vendors**.
3. Start with **All Vendors** to create or review supplier records.
4. Continue to **AP Profiles** and **Vendor Bank Accts** as needed.

## Core Features

| Feature | What It Does |
|---|---|
| All Vendors | Create and maintain vendor master records |
| AP Profiles | Store payable-related details and controls |
| Vendor Bank Accounts | Maintain vendor payment account information |
| Vendor Bills (AP) | Record and manage vendor bills |
| Overdue Payables | Track unpaid bills past due date |
| Admin: Vendor Classes | Standardize vendor classification |
| Admin: Credit Terms | Define reusable payment terms |

## Step-by-Step Procedures

### Add a New Vendor

1. Go to **Vendors → All Vendors**.
2. Click **Add Vendor**.
3. Enter vendor identity details.
4. Enter contact information.
5. Set active status.
6. Click **Save**.

### Update Vendor Details

1. Open **Vendors → All Vendors**.
2. Search for the vendor.
3. Open the vendor record.
4. Edit required fields.
5. Click **Save**.

### Configure Vendor AP Profile

1. Open **Vendors → AP Profiles**.
2. Click **New AP Profile** or open an existing profile.
3. Set payable configuration fields.
4. Click **Save**.

### Add Vendor Bank Account

1. Open **Vendors → Vendor Bank Accts**.
2. Click **Add Bank Account**.
3. Enter account and banking details.
4. Validate information.
5. Click **Save**.

> **Warning:** Always verify bank account details before saving to avoid failed or misdirected payments.

### Record a Vendor Bill

1. Open **Vendors → Vendor Bills (AP)**.
2. Click **New Bill**.
3. Select vendor and bill date.
4. Enter due date and bill lines.
5. Review total amount.
6. Click **Post**.

### Review Overdue Payables

1. Open **Vendors → Overdue Payables**.
2. Filter by date, vendor, or status.
3. Open a bill for details.
4. Coordinate payment or approval action.

### Admin: Manage Vendor Classes

1. Open **Admin → Vendors → Vendor Classes**.
2. Click **Add Class**.
3. Enter class name and attributes.
4. Click **Save**.

### Admin: Manage Credit Terms

1. Open **Admin → Vendors → Credit Terms**.
2. Click **Add Credit Term**.
3. Enter term name and due-day rule.
4. Click **Save**.

## Troubleshooting

| Problem | Likely Cause | What to Do |
|---|---|---|
| Vendors module not visible | Missing permission | Ask admin to grant vendor access |
| Cannot post bill | Required fields missing | Complete vendor, dates, and amount fields |
| Bank account section hidden | Permission restriction | Request `vendors:bank-accounts:*` access |
| Overdue list is empty | No overdue bills or wrong filters | Clear filters and verify business context |

## FAQs

### Why can I view vendors but not edit them?
Your account likely has read-only permission.

### Why does Purchases link to Vendors?
Vendor management is centralized in the Vendors module and reused by Purchases.

### Can I deactivate a vendor instead of deleting it?
Yes. Use active/inactive status where available to preserve history.

### Who can manage credit terms?
Admin users or users with credit-term management permission.

## Glossary

| Term | Meaning |
|---|---|
| Vendor | Supplier from whom your business buys goods/services |
| AP | Accounts Payable |
| Credit Term | Payment rule such as Net 30 |
| Overdue Payable | Vendor bill past due date and unpaid |
| Vendor Class | Grouping used for reporting or policy rules |

## Support / Contact Information

- Access issues: platform administrator
- Vendor data policy: finance/procurement lead
- Technical issues: application support team

See also:

- [Purchases User Manual](User-Manual-Purchases)
- [Finance User Manual](User-Manual-Finance)
- [User Manual — All Modules](User-Manual-All-Modules)
