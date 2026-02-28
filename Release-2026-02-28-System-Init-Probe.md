# Release Notes — 2026-02-28 (System Init Probe + First-Setup UX)

## Scope

This release bundles:

- **Backend**: `monolithic` tag **v0.7.0**
- **Frontend**: `monolithic-web` tag **v0.6.0**

It introduces a **system initialisation probe** that enables the frontend to detect a fresh installation automatically and present the correct onboarding flow — eliminating the need to navigate manually to `/signup` on a brand-new deployment.

---

## Backend (`monolithic` — `v0.7.0`)

### Highlights

- New anonymous endpoint `GET /api/v1/auth/has-users` for system-state detection.
- Two-level cache (L1 30 s in-memory / L2 5 min Redis) keeps the probe near-zero cost.
- Demo seed data is now **opt-in via config** — production databases are no longer pre-populated with `admin@example.com` and sample accounts, which previously blocked real admin registration.

### New Endpoint

| Method | Path | Auth | Rate limit |
|---|---|---|---|
| `GET` | `/api/v1/auth/has-users` | Anonymous | `FixedPolicy` (200 req/min) |

**Response:**

```json
{ "hasUsers": true }
```

Returns `true` when at least one user account exists in the database; `false` on a fresh installation.

### Caching

| Level | Store | TTL | Key |
|---|---|---|---|
| L1 | In-memory | 30 s | `system:has-users:v1` |
| L2 | Redis | 5 min | `system:has-users:v1` |

The cache is consistent with the Next.js `revalidate: 30` set on the frontend helper.

### Demo Seed Data Gate

A new configuration flag controls whether demo users, businesses, and ownership records are seeded at startup:

```json
// appsettings.json (production default)
"Seed": {
  "DemoData": { "Enabled": false }
}

// appsettings.Development.json
"Seed": {
  "DemoData": { "Enabled": true }
}
```

| Flag value | Effect |
|---|---|
| `false` (default) | Only roles, permissions, and license mapping are seeded. No user accounts are created. |
| `true` | Demo users (`admin@example.com`, `sysadmin@example.com`, etc.), businesses, and ownerships are also seeded. |

> **Why this matters:** Previously, `admin@example.com` was unconditionally seeded on every startup, causing a `409 Conflict` ("An account with this email address already exists") when a real administrator tried to register on a fresh production deployment.

### Technical Changes

| File | Change |
|---|---|
| `Common/Caching/CacheKeys.cs` | Added `SystemHasUsers = "system:has-users:v1"` |
| `Modules/Identity/Contracts/AuthContracts.cs` | Added `SystemInitResponse(bool HasUsers)` sealed record |
| `Modules/Identity/Application/IAuthService.cs` | Added `HasAnyUserAsync(CancellationToken)` |
| `Modules/Identity/Application/AuthService.cs` | Implemented `HasAnyUserAsync` with `ITwoLevelCache` |
| `Controllers/V1/AuthController.cs` | Added `GET /api/v1/auth/has-users` action |
| `Modules/Identity/Infrastructure/Data/SeedData.cs` | Gated Steps 3-5 behind `Seed:DemoData:Enabled` |
| `appsettings.json` | Added `Seed:DemoData:Enabled: false` |
| `appsettings.Development.json` | Added `Seed:DemoData:Enabled: true` |

### Commit and tag

- Tag: `v0.7.0`
- Commit: `057cdaa`
- Branch: `dev`

---

## Frontend (`monolithic-web` — `v0.6.0`)

### Highlights

- Root `/` now smart-redirects: `/login` if users exist, `/signup` on a fresh install.
- `/login` guards against direct navigation on a fresh install — auto-redirects to `/signup`.
- `/signup` detects first-setup mode and presents an upgraded onboarding experience.
- Animated first-setup banner in `SignupForm` (Motion v12) identifies the account as the system administrator.
- Generic `AuthFormBoundary` eliminates duplicated error boundary code across auth forms.

### Smart Routing

```
User hits /
    │
    ▼
getSystemInitStatus()  ──► GET /api/v1/auth/has-users (cached 30 s)
    │
    ├── hasUsers: true  ──► redirect /login
    └── hasUsers: false ──► redirect /signup (first-setup mode)

User hits /login directly (fresh install)
    │
    ▼
getSystemInitStatus()
    └── hasUsers: false ──► redirect /signup
```

### First-Setup UX

When `isFirstSetup` is `true` (no users exist), the sign-up page:

| Element | Normal registration | First-setup mode |
|---|---|---|
| Page heading | "Create your account" | "Set up your account" |
| Animated banner | Hidden | "First-time setup — This account will be the system administrator" (ShieldCheck icon) |
| Submit button | "Create account" | "Set up admin account" |
| "Already have an account?" link | Shown | Hidden |

### New Files

| File | Purpose |
|---|---|
| `lib/system.ts` | Server-only `getSystemInitStatus()` helper — shared by all three pages, `revalidate: 30`, safe fallback `{ hasUsers: true }` |
| `components/auth/AuthFormBoundary.tsx` | Generic React error boundary for auth forms |

### Modified Files

| File | Change |
|---|---|
| `lib/auth.ts` | Added `SystemInitResponse` interface |
| `lib/api.ts` | Added `hasUsers()` to `CoreFoundationApi` |
| `app/page.tsx` | Smart redirect using `getSystemInitStatus()` |
| `app/(auth)/login/page.tsx` | Fresh-install guard redirect |
| `app/(auth)/signup/page.tsx` | `isFirstSetup` detection, parallel fetch, contextual headings |
| `components/auth/SignupForm.tsx` | `isFirstSetup` prop, Motion animated banner, contextual button text |
| `components/auth/LoginFormBoundary.tsx` | Refactored to thin delegate of `AuthFormBoundary` |
| `components/auth/SignupFormBoundary.tsx` | Refactored to thin delegate of `AuthFormBoundary` |
| `store/license.store.ts` | Removed unused `LicenseCode` import |

### Commit and tag

- Tag: `v0.6.0`
- Commit: `a6b8211`
- Branch: `main`

---

## Upgrade Notes

### Fresh production deployment

No special steps required. `Seed:DemoData:Enabled` defaults to `false`. Navigate to the frontend `/` and you will be redirected to `/signup` where you can create the first administrator account.

### Existing production deployment (users already exist)

No action needed. `has-users` will return `true`, all routes behave as before.

### Local / development environment

Demo data seeding continues to work automatically via `appsettings.Development.json` (`Seed:DemoData:Enabled: true`).

### Rolling back demo data only (without full DB reset)

```sql
-- Run inside monolithic-postgres container or any psql client
DELETE FROM "AspNetUsers";
```

This cascades to `AspNetUserRoles`, `AspNetUserClaims`, `AspNetUserLogins`, and `AspNetUserTokens` via FK constraints. After a container restart with `Seed:DemoData:Enabled: true`, seed data will be re-created.
