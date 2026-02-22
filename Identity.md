# Identity & Authorization

The backend uses **ASP.NET Core Identity** with **PostgreSQL + EF Core** to provide scalable, role-based and permission-based authorization.

## Architecture

- **User Model:** `ApplicationUser` extends `IdentityUser<Guid>` with custom fields (`FullName`, `IsActive`, `CreatedAtUtc`, `LastLoginUtc`)
- **Role Model:** `ApplicationRole` extends `IdentityRole<Guid>` with `Description`
- **Permission Model:** Fine-grained permissions using `Permission`, `RolePermission`, and `UserPermission`
- **Authorization:** Custom `PermissionAuthorizationHandler` evaluates permission claims on controller actions

## Seeded Users

The system automatically seeds 4 users on first run:

| Email | Role | Password | Purpose |
| ------- | ------ | ---------- | --------- |
| `admin@example.com` | Owner | `AdminPassword123!` | Full system access |
| `accountant@example.com` | Staff | `AccountantPassword123!` | Accounting/Finance operations |
| `sales@example.com` | Staff | `SalesPassword123!` | Sales operations |
| `user1@example.com` | User | `UserPassword123!` | Read-only/limited access |

## Seeded Roles & Permissions

### Owner Role
- `*:full` - Full system access (superadmin)

### Staff Role
- User management (read)
- Employee management (read, create, update)
- Sales (read, create, update)
- Accounting (read)
- Inventory (read)
- Customers & Vendors (read, create, update)
- Analytics & Reports (read, export)

### User Role
- Users (read)
- Sales (read)
- Customers (read)
- Analytics & Reports (read)

## Permission Schema

Permissions follow a `<resource>:<action>` pattern:

- `users:read`, `users:create`, `users:update`, `users:delete`
- `employees:read`, `employees:create`, `employees:update`, `employees:delete`
- `sales:read`, `sales:create`, `sales:update`, `sales:delete`
- `accounting:read`, `accounting:create`, `accounting:update`, `accounting:delete`
- `inventory:read`, `inventory:create`, `inventory:update`, `inventory:delete`
- `customers:read`, `customers:create`, `customers:update`
- `vendors:read`, `vendors:create`, `vendors:update`
- `analytics:read`, `reports:read`, `reports:export`
- `*:full` (superadmin override)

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

Add new permissions to `SeedData.SeedPermissionsAsync()`:

```csharp
new() { Id = Guid.NewGuid(), Name = "reporting:advanced", Description = "Advanced reporting access" }
```

Then assign them to roles in `SeedRolesAsync()`:

```csharp
await AssignPermissionsToRoleAsync(context, staffRole, permissions,
[
   // ... existing
   "reporting:advanced"
]);
```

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
