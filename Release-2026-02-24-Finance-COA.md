# Release Notes — 2026-02-24 (Finance COA Vertical Slice)

## Scope

This release bundles:

- **Backend**: `monolithic` tag **v0.1.4**
- **Frontend**: `monolithic-web` tag **v0.1.3**

It introduces a complete Finance **Chart of Accounts (COA)** vertical slice with stronger backend access control and a live frontend workspace experience.

---

## Backend (`monolithic` — `v0.1.4`)

### Highlights

- Added explicit authorization gate on COA endpoints.
- Hardened business scoping in service contracts and queries.
- Strengthened validation and consistency checks on create/update flows.

### Technical changes

- Controller hardening:
  - `ChartOfAccountsController` now requires authenticated access.
  - Business access filter remains active for route business checks.
- Service contract updates:
  - `GetByIdAsync(businessId, id, ...)`
  - `UpdateAsync(businessId, id, request, ...)`
- Validation hardening:
  - Required account number/name.
  - Trim normalization for key text fields.
  - Duplicate account number check within the same business.
  - Parent account guardrails (same business, no self-parent).

### Commit and tag

- Tag: `v0.1.4`
- Commit: `ace14b5`

---

## Frontend (`monolithic-web` — `v0.1.3`)

### Highlights

- Added Finance workspace route flow and section rendering.
- Added live COA table view connected to backend APIs.
- Expanded shell/navigation architecture for scalable module growth.

### Technical changes

- Finance routes:
  - `/operation/finance`
  - `/operation/finance/[...slug]`
- COA integration:
  - New typed finance contracts (`lib/finance.ts`).
  - New finance API client methods in `lib/api.ts`.
  - `ChartOfAccountsView` with loading/error/success states and retry.
- Shell & UX platform enhancements:
  - Registry-driven sidebar/navbar chrome.
  - Shared sidebar model builder and app-level menu hook.
  - Mobile sidebar context + motion primitives.
  - App theme catalog and theme picker.

### Commit and tag

- Tag: `v0.1.3`
- Commit: `f80aae1`

---

## Compatibility Matrix

| Backend | Frontend | Status | Notes |
|---|---|---|---|
| `v0.1.4` | `v0.1.3` | ✅ Recommended | Fully aligned for Finance COA flow |
| `< v0.1.4` | `v0.1.3` | ⚠️ Partial | Auth/scoping behavior may differ |
| `v0.1.4` | `< v0.1.3` | ⚠️ Partial | Frontend may not expose full Finance COA UX |

---

## Verification Summary

- Backend solution build completed successfully before tagging.
- Tags and branches pushed to origin:
  - `monolithic`: `dev` + `v0.1.4`
  - `monolithic-web`: `main` + `v0.1.3`

---

## Upgrade Notes

1. Use backend `v0.1.4` with frontend `v0.1.3` for the intended COA behavior.
2. If deploying from source, ensure API is rebuilt/redeployed so authorization changes are active.
3. Seed COA for a business (if empty) before validating the populated UI list.
