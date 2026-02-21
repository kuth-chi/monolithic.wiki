# Business Setup

This guide explains how to configure your company profile, branches, currencies, and other platform-wide settings before your team starts using the platform.

> **Who does this:** Business Owner or System Administrator

---

## 1. Edit the Business Profile

Your business profile is shown on invoices, reports, and emails sent from the platform.

### Steps

1. Go to **Settings → Business Profile**
2. Fill in the following fields:

| Field | Description | Example |
|-------|-------------|---------|
| **Business Name** | Legal or trading name | Acme Trading Co. |
| **Business Type** | Industry category | Retail / Wholesale / Services |
| **Registration Number** | Company registration / tax ID | 123456789 |
| **Email** | Main contact email | info@acme.com |
| **Phone** | Main contact phone | +1-555-0100 |
| **Website** | Optional | https://acme.com |
| **Address Line 1** | Street address | 123 Main Street |
| **Address Line 2** | Suite / Unit (optional) | Suite 400 |
| **City** | City | New York |
| **State / Province** | State or province | NY |
| **Postal Code** | ZIP / postal code | 10001 |
| **Country** | Country | United States |

3. Upload your **Business Logo** (recommended: PNG, 400×400 px minimum)
4. Click **Save Business Profile**

---

## 2. Set the Default Currency

The default currency is used for all financial transactions unless a customer or vendor has a specific currency set.

### Steps

1. Go to **Settings → Business Profile → Currency**
2. From the **Default Currency** dropdown, select your currency (e.g., `USD — US Dollar`)
3. Click **Save**

> **Multi-currency:** The platform supports selling and buying in multiple currencies. Additional currencies are set per-customer or per-vendor. Financial reports can consolidate all currencies.

---

## 3. Add a Business Branch

Large businesses can have multiple branches or locations. Each branch can have its own address and contact details.

### Steps

1. Go to **Settings → Branches**
2. Click **+ Add Branch**
3. Fill in:

| Field | Description |
|-------|-------------|
| **Branch Name** | E.g., "Downtown Branch" or "Warehouse North" |
| **Branch Code** | Short identifier, e.g., `DT-01` |
| **Address** | Physical location |
| **Phone** | Branch contact number |
| **Manager** | Choose a user from the list |
| **Is Active** | Toggle on/off |

4. Click **Save Branch**

---

## 4. Set the Fiscal Year

The fiscal year determines how annual financial reports are computed.

### Steps

1. Go to **Settings → Finance → Fiscal Year**
2. Set the **Start Month** (e.g., January = Calendar year, July = July–June fiscal year)
3. Click **Save**

> **Important:** Changing the fiscal year after posting journal entries may affect comparative reports. Contact your accountant before changing this setting.

---

## 5. Configure Tax / VAT Settings

1. Go to **Settings → Finance → Tax Settings**
2. Enter the default **Tax Rate** (e.g., `10` for 10%)
3. Choose whether tax is **inclusive** (included in price) or **exclusive** (added on top)
4. Click **Save**

---

## 6. Business Owner Account

The account registered during initial setup is the **Business Owner**. This account:

- Has full administrative access to all modules
- Is the only account that can delete the business entity
- Receives all system-level notification alerts

### Change the Business Owner

1. Go to **Settings → Business Profile → Ownership**
2. Search for and select the new owner
3. Click **Transfer Ownership**
4. The previous owner is demoted to Admin

---

## 7. Business Settings Checklist

Use this checklist when setting up a new business profile:

- [ ] Business name, logo, and address are filled in
- [ ] Default currency is set
- [ ] Fiscal year start month is set
- [ ] Tax/VAT rate is configured
- [ ] At least one warehouse has been added (see [Inventory](User-Manual-Inventory#add-a-warehouse))
- [ ] Chart of Accounts is configured (see [Finance](User-Manual-Finance#chart-of-accounts))
- [ ] At least one admin user has been added (see [Users](User-Manual-Users-Access-Control))

---

## Next Steps

- [Add users and roles →](User-Manual-Users-Access-Control)
- [Set up the Chart of Accounts →](User-Manual-Finance#chart-of-accounts)
- [Back to Manual Index →](User-Manual-Home)
