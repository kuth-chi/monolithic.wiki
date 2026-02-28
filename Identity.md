# Identity & Authorization

The backend uses **ASP.NET Core Identity** with **PostgreSQL + EF Core** to provide scalable, role-based and permission-based authorization.

## Architecture

- **User Model:** `ApplicationUser` extends `IdentityUser<Guid>` with custom fields (`FullName`, `IsActive`, `CreatedAtUtc`, `LastLoginUtc`)
- **Role Model:** `ApplicationRole` extends `IdentityRole<Guid>` with `Description`
- **Permission Model:** Fine-grained permissions using `Permission`, `RolePermission`, and `UserPermission`
- **Authorization:** Custom `PermissionAuthorizationHandler` evaluates permission claims on controller actions

## First-User Bootstrap (No Pre-Seeded Users)

The platform does **not** pre-seed any user accounts. Access is bootstrapped as follows:

1. The **first person to register** via the sign-up flow is automatically assigned the **Owner** role, which carries `*:full` (super-admin) access.
2. The Owner then creates additional accounts and assigns roles through **Settings → Users**.
3. Roles (**Owner**, **System Admin**, **Staff**, **User**) and permissions are seeded on startup — only the user accounts themselves are not pre-created.

> **Tip:** After the first registration, the sign-up endpoint is not available to arbitrary visitors. New accounts must be created by an existing administrator.

| Role | Who it's assigned to | Access level |
|---|---|---|
| **Owner** | First registered user of each business | `*:full` — super-admin bypass |
| **System Admin** | Assigned by Owner | Platform admin: users, roles, settings |
| **Staff** | Assigned by admin | Operational access + own profile (`users:profiles:self`) |
| **User** | Assigned by admin | Limited access + own profile (`users:profiles:self`) |

## Seeded Roles & Permissions

Four built-in roles are seeded on startup and **cannot be deleted**:

### Owner
- `*:full` — super-admin bypass on all permission checks
- `users:profiles:self` — own profile access

### System Admin
- Full users, roles, and platform settings permissions
- `users:profiles:self` — own profile access

### Staff
- Standard operational permissions across active modules
- `users:profiles:self` — own profile access

### User
- Read-only / limited access to assigned module features
- `users:profiles:self` — own profile access

## Permission Schema

Permissions follow a **`module:resource:action`** three-segment pattern:

```
users:profiles:read      — read any user profile (admin)
users:profiles:write     — edit any user profile (admin)
users:profiles:delete    — deactivate / delete any user
users:profiles:self      — read & edit own profile only (self-scoped 🔒)
sales:customers:read     — view customers
sales:customers:write    — create / edit customers
sales:invoices:write     — create sales invoices
purchases:vendors:read   — view vendors
finance:coa:write        — manage chart of accounts
finance:reports:read     — view financial reports
*:full                   — super-admin bypass (Owner role)
```

**Self-scoped permissions** end with the `:self` action token. The server enforces ownership automatically — the holder can only access their own record, never another user's. See [Identity — Self-Data ABAC](Identity#self-data-abac) for the decision flow.

## Using Authorization in Controllers

### Via Authorize Attribute (Role-based)

```csharp
[Authorize(Roles = "Owner")]
public async Task<IActionResult> DeleteUser(Guid id)
{
   // Only users in Owner role can access
}
```

### Via RequirePermissionAttribute (Permission-based)

```csharp
[RequirePermission("users:delete", "users:update")]
public async Task<IActionResult> UpdateUser(Guid id, UpdateUserRequest request)
{
   // User must have at least one of the listed permissions
}
```

## Authorization Flow

1. User logs in (JWT token issuance TODO)
2. Token contains user's roles and permissions as claims
3. `PermissionAuthorizationHandler` evaluates `[RequirePermission(...)]`
4. If user has matching permission claim, request proceeds; otherwise `403 Forbidden`

## Extending Permissions

Declare new permissions in your module's `GetPermissions()` override using the `Perm()` or `PermSelf()` helper from `ModuleBase`:

```csharp
// Standard RBAC permission
yield return Perm("reports", "advanced", "Advanced Reporting",
    description: "Access advanced analytics reports",
    defaultRoles: ["Owner", "System Admin"]);

// Self-scoped ABAC permission (holder can only access their own data)
yield return PermSelf("profiles", "View & Edit Own Profile",
    description: "Read and update the caller's own user profile",
    defaultRoles: ["Owner", "System Admin", "Staff", "User"]);
```

The seed pipeline picks up the declaration automatically on next startup — no manual `SeedData.cs` edits are needed.

## Multi-Tenancy Ready

The current single-tenant design can be extended with `TenantId` on users, roles, and permissions for SaaS isolation.

## Database

Migrations are applied automatically on first app startup via `SeedData.SeedAsync()`.

Create migration manually:

```bash
dotnet ef migrations add InitialIdentity --project src/Monolithic.Api
```

Apply migrations:

```bash
dotnet ef database update --project src/Monolithic.Api
```

## JWT Token (TODO)

Next step: Implement JWT token generation in `AuthController.Login()` containing user roles and permissions as claims.

---

## Data Access — `IApplicationDbContext`

`ApplicationDbContext` lives in the Identity module's infrastructure layer but is shared by every module. To keep module code decoupled from the Identity infrastructure, always **inject `IApplicationDbContext`** (from `Common/Data/`) rather than the concrete type.

```csharp
// ✅ Correct — decoupled, testable
public sealed class InventoryService(IApplicationDbContext db) { ... }

// ❌ Wrong — couples your module to the Identity infrastructure assembly
public sealed class InventoryService(ApplicationDbContext db) { ... }
```

`IApplicationDbContext` is registered by the Identity module at startup as `IApplicationDbContext → ApplicationDbContext`. You do not need to register it in your own module.

---

## Login Request Validation

The `LoginRequest` is validated by `LoginRequestValidator` (FluentValidation) **before `AuthController.Login` executes**:

| Field | Rules |
|---|---|
| `Email` | Required, valid email format, max 256 characters |
| `Password` | Required, max 128 characters (prevents bcrypt CPU-exhaustion DoS — OWASP A07) |

The global `ValidationActionFilter` runs the validator automatically. No `ModelState.IsValid` check is needed.

---

## Rate Limiting on Auth Endpoints

`AuthController.Login` is decorated with the `"auth"` rate limiting policy:

```csharp
[HttpPost("login")]
[EnableRateLimiting(RateLimitingExtensions.AuthPolicy)]
[ProducesResponseType(StatusCodes.Status429TooManyRequests)]
public async Task<IActionResult> Login([FromBody] LoginRequest req, CancellationToken ct) { ... }
```

**Policy:** sliding window — **10 requests per minute** per IP address. On breach, returns:
- `429 Too Many Requests`
- `Retry-After: <seconds>` header
- RFC 7807 JSON error body

Limits are configurable via `appsettings.json` `"RateLimiting:AuthPermitLimit"` / `"RateLimiting:AuthWindowMinutes"`.

Apply this same policy to any **Register**, **Forgot Password**, or **Reset Password** endpoints when they are implemented.

---

## Related Developer Pages

- [Platform Foundation Developer Guide §18](Platform-Foundation-Developer-Guide#18-owasp-security-layer) — Full OWASP security layer reference
- [Platform Foundation Developer Guide §17](Platform-Foundation-Developer-Guide#17-input-validation--fluentvalidation-pipeline) — FluentValidation pipeline
