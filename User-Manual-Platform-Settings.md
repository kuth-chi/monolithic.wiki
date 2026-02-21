# Platform Settings

This guide covers the administrative settings that control the look, behavior, and capabilities of the platform — themes, feature flags, notifications, and document templates.

> **Who does this:** System Administrator or Business Owner

---

## Settings Overview

All platform settings are found under **Settings** in the left sidebar:

| Section | What you configure there |
|---------|-------------------------|
| **Business Profile** | Company name, logo, address, currency |
| **Users & Roles** | Team members, roles, permissions |
| **Themes** | Colors, fonts, brand identity |
| **Feature Flags** | Turn features on/off per business or user |
| **Notifications** | Email, SMS, push, and in-app alerts |
| **Templates** | Customize invoice, email, and report layouts |
| **Currencies** | Exchange rates for multi-currency trading |
| **Integrations** | Connect to third-party services |

---

## Themes

The **Theme Engine** lets you customize the visual identity of the platform — colors, typography, and spacing — to match your brand.

### Apply a Theme

1. Go to **Settings → Themes**
2. Browse the available themes
3. Click **Preview** to see how it looks
4. Click **Apply** on the theme you want

### Create a Custom Theme

1. Go to **Settings → Themes**
2. Click **+ New Theme**
3. Enter a **Theme Name** (e.g., "Corporate Blue")
4. Customize the design tokens:

| Token | What it controls |
|-------|-----------------|
| **Primary Color** | Buttons, links, active states |
| **Secondary Color** | Accents, badges, highlights |
| **Background Color** | Page background |
| **Surface Color** | Cards, panels |
| **Text Color** | Body text |
| **Heading Font** | Font for h1–h4 headings |
| **Body Font** | Font for paragraphs and labels |
| **Border Radius** | How rounded corners are (0 = sharp, 12 = very rounded) |
| **Spacing Scale** | Compact vs. comfortable layout density |
| **Logo URL** | Your company logo displayed in the header |
| **Favicon URL** | Browser tab icon |

5. Click **Save Theme**
6. Click **Apply** to activate it

---

## Feature Flags

**Feature Flags** let you turn specific platform capabilities on or off — for your whole business or for individual users. This is useful for phased rollouts, testing new features, or restricting capabilities to specific teams.

### View Feature Flags

1. Go to **Settings → Feature Flags**
2. You will see a list of available flags:

| Flag | Description |
|------|-------------|
| `multi-currency` | Enable invoicing and reporting in multiple currencies |
| `inventory-variants` | Enable product variants (size, color, etc.) |
| `purchase-estimates` | Enable the RFQ / estimate step before purchase orders |
| `expense-approval` | Require manager approval for expense claims |
| `analytics-dashboard` | Show the advanced analytics dashboard |
| `pdf-export` | Enable PDF export on reports and documents |
| `email-notifications` | Send system emails (invoices, reminders, etc.) |
| `sms-notifications` | Enable SMS alerts (requires SMS gateway setup) |

### Enable / Disable a Feature for Your Business

1. Go to **Settings → Feature Flags**
2. Find the flag you want to change
3. Toggle it **On** or **Off**
4. Click **Save**

> Changes take effect immediately for all users in your business.

### Enable / Disable a Feature for a Specific User

1. Go to **Settings → Feature Flags**
2. Find the flag
3. Click **User Overrides**
4. Search for the user
5. Set their override to **Enabled** or **Disabled**
6. Click **Save**

---

## Notifications

The platform can send notifications through multiple channels when important events happen.

### Notification Channels

| Channel | Description | Setup required |
|---------|-------------|---------------|
| **In-App** | Alerts shown in the 🔔 bell icon | Always on |
| **Email** | Sent to the user's email address | SMTP configuration |
| **SMS** | Text message to the user's phone | SMS gateway + phone number |
| **Push** | Browser or mobile push notification | Push service config |

### Configure Email (SMTP)

1. Go to **Settings → Notifications → Email Settings**
2. Enter your SMTP server details:

| Field | Example |
|-------|---------|
| SMTP Host | `smtp.sendgrid.net` |
| SMTP Port | `587` |
| Username | Your API username |
| Password | Your API key or password |
| Sender Name | `Acme Business Platform` |
| Sender Email | `noreply@acme.com` |
| Use TLS | ✅ On |

3. Click **Test Connection** to verify
4. Click **Save**

### Configure Which Events Send Notifications

1. Go to **Settings → Notifications → Notification Rules**
2. For each event, choose which channels to use:

| Event | Suggested channels |
|-------|--------------------|
| New sales invoice posted | Email to customer, In-App to sales rep |
| Invoice overdue | Email to customer, In-App to finance |
| Purchase order confirmed | Email to vendor, In-App to purchasing |
| Low stock alert | In-App to warehouse manager |
| New user created | Email to new user |
| Journal entry requires approval | In-App to finance manager |
| Expense submitted | In-App to manager |

3. Click **Save Rules**

### Notification Preferences (Per User)

Users can manage their own notification preferences:

1. Click your **profile avatar** (top-right)
2. Select **Notification Preferences**
3. Toggle on/off per event and channel
4. Click **Save**

---

## Document Templates

**Templates** control the layout and content of documents and emails generated by the platform — invoices, purchase orders, quotations, and notification emails.

Templates use the **Scriban** engine, which allows dynamic content (e.g., `{{ invoice.customer_name }}`).

### Available Template Types

| Template Type | Used for |
|--------------|---------|
| Email | Notification emails, invoice delivery emails |
| PDF | Invoice PDFs, purchase order PDFs, report exports |
| In-App | In-application notification messages |
| SMS | Text message notifications |

### Edit a Template

1. Go to **Settings → Templates**
2. Find the template (e.g., "Sales Invoice Email")
3. Click **Edit**
4. Modify the content using the Scriban syntax:

| Syntax | Meaning |
|--------|---------|
| `{{ customer.name }}` | Insert the customer's name |
| `{{ invoice.number }}` | Insert the invoice number |
| `{{ invoice.total_amount | currency }}` | Format a number as currency |
| `{{ invoice.due_date | date.to_string "%B %d, %Y" }}` | Format a date |
| `{% if invoice.is_overdue %}...{% end %}` | Conditional content |

5. Use the **Preview** button to see how it renders with sample data
6. Click **Save as New Version** to preserve the current version before saving

### Template Versioning

Every edit creates a new version. To revert to an earlier version:

1. Click **Version History**
2. Find the version you want
3. Click **Restore This Version**

---

## Currencies

### Add a Currency

1. Go to **Settings → Currencies**
2. Click **+ Add Currency**
3. Select the currency code (e.g., `EUR — Euro`)
4. Enter the **Exchange Rate** (relative to your base currency)
5. Click **Save**

### Update Exchange Rates

Exchange rates need to be updated periodically for accurate multi-currency reporting.

1. Go to **Settings → Currencies**
2. Click on a currency
3. Update the **Exchange Rate**
4. Click **Save**

> For IAS 21 compliance, financial reports use the exchange rate at the transaction date for P&L items and the closing rate for Balance Sheet items.

---

## Audit Log

The platform keeps a full audit trail of all significant actions.

1. Go to **Settings → Audit Log**
2. Filter by:
   - **User** — who performed the action
   - **Action** — created, edited, deleted, approved
   - **Module** — Sales, Finance, Users, etc.
   - **Date Range**
3. Click any row to see full details

> Audit logs cannot be edited or deleted. They are retained for compliance purposes.

---

## Next Steps

- [Back to the Getting Started guide →](User-Manual-Getting-Started)
- [Back to Manual Index →](User-Manual-Home)
