# Monolithic Business Platform Wiki

Welcome to the **Monolithic Business Platform** wiki — your one-stop guide to understanding how the system works, written for both technical and non-technical readers.

---

## 📦 Business Modules

These pages cover the core business workflows with data models, diagrams, sequence flows, user journeys, and plain-English explanations.

| Module                      | What it covers                                              | Wiki Page                                      |
| --------------------------- | ----------------------------------------------------------- | ---------------------------------------------- |
| 👤 **User Management**      | Users, Roles, Permissions, Login & Access Control           | [User Management](User-Management)             |
| 💰 **Finance & Accounting** | Chart of Accounts, Journal Entries, Expense Reports, GL     | [Finance & Accounting](Finance-and-Accounting) |
| 🛒 **Sales**                | Customers, Quotations, Sales Orders, Invoices, Credit Notes | [Sales](Sales)                                 |
| 🏭 **Purchases**            | Vendors, Purchase Orders, Vendor Bills, Purchase Returns    | [Purchases](Purchases)                         |
| 📦 **Inventory**            | Products, Warehouses, Locations, Stock Levels, Transactions | [Inventory](Inventory)                         |

---

## 🔧 Platform & Developer Pages

| Module                                         | Wiki Page                                                                          |
| ---------------------------------------------- | ---------------------------------------------------------------------------------- |
| Platform Foundation (plug-and-play core)       | [Platform Foundation](Platform-Foundation)                                         |
| Identity & Authorization (technical deep-dive) | [Identity](Identity)                                                               |
| Finance — General Ledger (technical reference) | [GL Journal Entries](GL-Journal-Entries)                                           |
| Finance — Multi-Currency Financial Reports     | [Financial Reports](Financial-Reports)                                             |
| Platform Foundation Developer Guide            | [Platform Foundation Developer Guide](Platform-Foundation-Developer-Guide)         |
| HR Working Hours + Payroll Blueprint           | [HR Working Hours + Payroll Blueprint](HR-Working-Hours-Holiday-Payroll-Blueprint) |

---

## 🚀 Release Notes

| Date       | Summary                                  | Backend  | Frontend |
| ---------- | ---------------------------------------- | -------- | -------- | ------------------------------------------------------- |
| 2026-05-22 | Theme logo fallback + ImageSharp removal | main     | N/A      | [Release Notes](Release-2026-05-22-Theme-Logo-Fallback) |
| 2026-02-28 | System init probe + first-setup UX       | `v0.7.0` | `v0.6.0` | [Release Notes](Release-2026-02-28-System-Init-Probe)   |
| 2026-02-24 | Finance Chart of Accounts vertical slice | `v0.1.4` | `v0.1.3` | [Release Notes](Release-2026-02-24-Finance-COA)         |

---

## 📖 User Manuals (Step-by-Step Guides)

These guides are written for day-to-day users — no technical knowledge required.

| Guide                                                      | Who Needs It         | What You'll Learn                                 |
| ---------------------------------------------------------- | -------------------- | ------------------------------------------------- |
| [All Modules (Master Guide)](User-Manual-All-Modules)      | Everyone             | Unified step-by-step guidance across all modules  |
| [User Manual Home](User-Manual-Home)                       | Everyone             | Overview and quick-reference index                |
| [Getting Started](User-Manual-Getting-Started)             | New users            | First login, dashboard tour, setup order          |
| [Business Setup](User-Manual-Business-Setup)               | Owner / Admin        | Company profile, branches, currency, tax          |
| [Users & Access Control](User-Manual-Users-Access-Control) | Admin                | Add users, create roles, manage permissions       |
| [Inventory](User-Manual-Inventory)                         | Warehouse team       | Products, warehouses, stock levels                |
| [Sales](User-Manual-Sales)                                 | Sales team           | Customers, quotes, orders, invoices, credits      |
| [Purchases](User-Manual-Purchases)                         | Purchasing team      | Vendors, POs, bills, returns                      |
| [Vendors](User-Manual-Vendors)                             | Purchasing / Finance | Vendor records, AP profiles, bank accounts, bills |
| [Finance & Accounting](User-Manual-Finance)                | Accountant           | Chart of accounts, journal entries, expenses      |
| [Reports & Analytics](User-Manual-Reports-Analytics)       | Manager / Owner      | P&L, Balance Sheet, AR/AP Aging, exports          |
| [Platform Settings](User-Manual-Platform-Settings)         | Admin                | Themes, features flags, notifications, templates  |

---

## How to Read the Diagrams

Each business module page contains the following diagram types:

| Diagram Type         | What it shows                                       |
| -------------------- | --------------------------------------------------- |
| **ER Diagram**       | Database structure — tables and their relationships |
| **Class Diagram**    | Code structure — objects and their properties       |
| **Sequence Diagram** | Step-by-step flow of a process over time            |
| **Flowchart**        | Decision trees and process workflows                |
| **User Journey Map** | A real person's experience using the system         |

---

## Recent Changes

| Date       | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-05-24 | Added HR implementation blueprint for working hours, day-off/holiday policy, leave integration, and payroll-accuracy phases. See [HR Working Hours + Payroll Blueprint](HR-Working-Hours-Holiday-Payroll-Blueprint)                                                                                                                                                                                                                                           |
| 2026-05-22 | Backend theme extraction fallback release: removed direct ImageSharp package usage and switched logo extraction to a fixed safe palette (`#2563EB`, `#7C3AED`, `#F59E0B`, `#10B981`, `#3B82F6`). See [Release Notes — 2026-05-22](Release-2026-05-22-Theme-Logo-Fallback)                                                                                                                                                                                     |
| 2026-02-28 | **v0.6.1 backend / v0.5.0 frontend** — Self-data ABAC + RBAC hybrid permission system. `users:profiles:self` permission, `SelfOwnershipAuthorizationHandler`, `GET/PUT /me` self-profile endpoints, `IsSelfScoped` migration (PostgreSQL boolean fix in v0.6.1). CI workflow updated to trigger on `git push --tags`.                                                                                                                                         |
| 2026-02-24 | Released **Finance COA Vertical Slice** across backend `v0.1.4` and frontend `v0.1.3` with COA auth/scoping hardening and live finance workspace UI. See [Release Notes — 2026-02-24](Release-2026-02-24-Finance-COA)                                                                                                                                                                                                                                         |
| 2026-02-22 | **Backend Architecture Refactoring** — Introduced `EntityBase`/`AuditableEntity`/`SoftDeletableEntity` base classes, `Money`/`Address` value objects, railway-oriented `Result<T>` pattern, `IApplicationDbContext` abstraction, FluentValidation pipeline with `AppValidator<T>`, OWASP security headers middleware, rate limiting (3 policies), and `InputSanitizer`. See [Platform Foundation Developer Guide](Platform-Foundation-Developer-Guide) §14–18 |
| 2026-02-21 | Added full User Manuals: Getting Started, Business Setup, Users & Access Control, Inventory, Sales, Purchases, Finance, Reports & Analytics, Platform Settings — step-by-step guides for end users                                                                                                                                                                                                                                                            |
| 2026-02-21 | Added full business module documentation: User Management, Finance & Accounting, Sales, Purchases, Inventory — with ER diagrams, class diagrams, sequence diagrams, user journey maps, and workflow flowcharts                                                                                                                                                                                                                                                |
| 2026-02-21 | Added Platform Foundation — plug-and-play Module Registry, Scriban Template Engine, Theme Engine, User Preferences/Dashboard Layout, Feature Flags, and multi-channel Notifications                                                                                                                                                                                                                                                                           |
| 2026-02-19 | Added multi-currency financial reports (P&L, Balance Sheet, Trial Balance) with IAS 21 translation and PDF/Excel/CSV export                                                                                                                                                                                                                                                                                                                                   |
