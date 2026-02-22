# Platform Foundation — Developer Guide

This guide explains how to build feature modules on top of the **Platform Foundation** layer. Follow these patterns to add new capabilities to the monolithic platform without touching any shared infrastructure code.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [Module Integration Contract](#2-module-integration-contract)
3. [Creating a New Module](#3-creating-a-new-module)
4. [Multi-Tenant Context](#4-multi-tenant-context)
5. [Using the Template Engine](#5-using-the-template-engine)
6. [Using the Theme Engine](#6-using-the-theme-engine)
7. [Using Feature Flags](#7-using-feature-flags)
8. [Sending Notifications](#8-sending-notifications)
9. [User Preferences & Dashboard Widgets](#9-user-preferences--dashboard-widgets)
10. [Platform Constants & Cache Keys](#10-platform-constants--cache-keys)
11. [Controllers & Permissions](#11-controllers--permissions)
12. [Database Migrations](#12-database-migrations)
13. [Common Mistakes & Checklist](#13-common-mistakes--checklist)
14. [Common Domain Base Classes](#14-common-domain-base-classes)
15. [Value Objects — Money & Address](#15-value-objects--money--address)
16. [Result\<T\> Pattern](#16-resultt-pattern)
17. [Input Validation — FluentValidation Pipeline](#17-input-validation--fluentvalidation-pipeline)
18. [OWASP Security Layer](#18-owasp-security-layer)

---

## 1. Core Concepts

### Architecture Overview

```text
HTTP Request
     │
     ▼
[Controller] ──injects──► [YourService]
                                 │
               ┌─────────────────┼─────────────────┐
               ▼                 ▼                  ▼
        [ITenantContext]  [IFeatureFlagService]  [INotificationService]
        [IThemeService]  [ITemplateService]      [IUserPreferenceService]
               │
               ▼
         ApplicationDbContext  ←  Redis (IDistributedCache)
```

- **Platform Foundation** owns all shared cross-cutting services. Modules **consume** them; they do not re-implement them.
- Every module is **auto-discovered** at startup via `ModuleRegistry` — you implement one interface and you are done.
- All data is scoped to the current tenant via **`ITenantContext`**, populated from the validated JWT claim — never from request input.

### Project Layout Convention

```text
Modules/
  YourFeature/
    Domain/               ← EF Core entities, enums, value objects
    Contracts/            ← Request / response DTOs (records preferred)
    Application/          ← Service interfaces + implementations
    YourFeatureModule.cs  ← IModule implementation (auto-discovered)
```

---

## 2. Module Integration Contract

Every plugin or application that integrates with the Platform Foundation **must** expose its surface area across exactly **two endpoint groups**. This is a hard architectural requirement — mixing settings and operations into a single controller is not permitted.

```text
┌─────────────────────────────────────────────────────────────────────┐
│                    MODULE ENDPOINT SURFACE                          │
│                                                                     │
│  ┌─────────────────────────────┐  ┌──────────────────────────────┐  │
│  │   PART 1 — SETTINGS         │  │  PART 2 — OPERATIONS         │  │
│  │                             │  │                              │  │
│  │  /api/v1/{module}/settings  │  │  /api/v1/{module}/{resource} │  │
│  │                             │  │                              │  │
│  │  • Admin / business-owner   │  │  • Day-to-day staff use      │  │
│  │  • Enable / disable module  │  │  • CRUD on domain entities   │  │
│  │  • Configure defaults       │  │  • Workflows & transactions  │  │
│  │  • Seed reference data      │  │  • Reports & dashboards      │  │
│  │  • Manage integrations      │  │  • Bulk operations           │  │
│  │                             │  │                              │  │
│  │  Permission suffix: :config │  │  Permission suffixes:        │  │
│  │    {module}:settings:read   │  │    {module}:{res}:read       │  │
│  │    {module}:settings:write  │  │    {module}:{res}:write      │  │
│  │                             │  │    {module}:{res}:delete     │  │
│  └─────────────────────────────┘  └──────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Why Two Surfaces?

| Reason | Detail |
|---|---|
| **Least-privilege access** | A warehouse operator needs `inventory:items:read` but must never reach `inventory:settings:write` |
| **Role separation** | Settings are assigned to `BusinessAdmin` / `SystemAdmin` roles; operations to functional staff roles |
| **Frontend separation** | Settings UI lives in the admin panel; operation UI lives in the daily workflow screens |
| **Audit trail clarity** | All writes to the settings surface are high-value audit events |
| **Feature-flag gating** | The settings surface can enable/disable the operations surface without code changes |

### URL Patterns

| Surface | Pattern | Example |
|---|---|---|
| **Settings** | `/api/v1/{module}/settings` | `/api/v1/inventory/settings` |
| **Settings (business-scoped)** | `/api/v1/businesses/{businessId}/{module}/settings` | `/api/v1/businesses/{id}/inventory/settings` |
| **Operations** | `/api/v1/{module}/{resource}` | `/api/v1/inventory/items` |
| **Operations (nested)** | `/api/v1/{module}/{resource}/{id}/{sub-resource}` | `/api/v1/inventory/items/{id}/stock` |

### Existing Module Examples

| Module | Settings Controller | Operations Controllers |
|---|---|---|
| **Business** | `BusinessSettingsController` → `/businesses/{id}/settings` | `BusinessManagementController` → `/businesses` |
| **Inventory** | _(warehouse configuration)_ → `/warehouses` | `InventoryController` → `/inventory/items`, `/inventory/stock` |
| **Customers** | _(no module-level config yet)_ | `CustomersController` → `/customers` |
| **Vendors** | _(no module-level config yet)_ | `VendorsController` → `/vendors` |
| **Platform** | `FeatureFlagsController`, `ThemesController` | `NotificationsController`, `TemplatesController` |

### Minimum Required Endpoints per Surface

**Settings surface** (minimum):

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/{module}/settings` | Read current configuration |
| `PUT` | `/api/v1/{module}/settings` | Update configuration (upsert semantics) |

**Operations surface** (minimum for a resource):

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/{module}/{resource}` | List with pagination |
| `GET` | `/api/v1/{module}/{resource}/{id}` | Get single record |
| `POST` | `/api/v1/{module}/{resource}` | Create |
| `PUT` | `/api/v1/{module}/{resource}/{id}` | Update |
| `DELETE` | `/api/v1/{module}/{resource}/{id}` | Delete (soft-delete preferred) |

---

## 3. Creating a New Module

### Step 1 — Create the `IModule` implementation

Place this file at `Modules/YourFeature/YourFeatureModule.cs`.

```csharp
using Monolithic.Api.Modules.Platform.Core.Abstractions;

namespace Monolithic.Api.Modules.YourFeature;

public sealed class YourFeatureModule : IModule
{
    // ── Required ──────────────────────────────────────────────────────────────
    public string ModuleId    => "your-feature";       // lowercase, hyphen-separated
    public string DisplayName => "Your Feature";
    public string Version     => "1.0.0";

    // ── Optional: declare modules that must register first ────────────────────
    public IEnumerable<string> Dependencies => ["platform"];

    // ── Required: register DI services ───────────────────────────────────────
    public void RegisterServices(IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<IYourFeatureService, YourFeatureService>();
        // add other scoped/singleton/transient registrations here
    }

    // ── Optional: middleware / endpoints ──────────────────────────────────────
    public void ConfigurePipeline(WebApplication app) { }

    // ── Optional: contribute widgets to the dashboard catalog ─────────────────
    public IEnumerable<WidgetDescriptor> GetWidgets() =>
    [
        new(
            WidgetKey:       "your-feature.summary",
            DisplayName:     "Your Feature Summary",
            Description:     "Shows a summary of your feature data.",
            ModuleId:        ModuleId,
            DataEndpoint:    "/api/v1/your-feature/summary",
            DefaultColSpan:  4,
            DefaultRowSpan:  2,
            DefaultVisible:  true,
            Icon:            "chart-bar"
        )
    ];

    // ── Optional: provide seed templates (Email / SMS / PDF / Push) ───────────
    public IEnumerable<DefaultTemplateDescriptor> GetDefaultTemplates() =>
    [
        new(
            Slug:               "your-feature.alert-email",
            DisplayName:        "Your Feature Alert",
            TemplateType:       "Email",
            DefaultContent:     "Hello {{ user.name }},\n\nAction required in Your Feature.",
            DefaultSubject:     "Action Required — Your Feature",
            AvailableVariables: "user.name, action.title, action.url"
        )
    ];
}
```

**That is all.** `ModuleRegistry` scans the assembly at startup, discovers `YourFeatureModule`, and calls `RegisterServices` and `ConfigurePipeline` in the correct dependency order. No other file needs to be changed.

### Step 2 — Create the two controller files

Create both controller files in `Controllers/V1/`. Keep them separate — do not merge into one class:

**Settings Controller** — `YourFeatureSettingsController.cs`

```csharp
[ApiController]
[Route("api/v1/your-feature/settings")]
public sealed class YourFeatureSettingsController(
    IYourFeatureSettingsService settings,
    ITenantContext tenant) : ControllerBase
{
    [HttpGet]
    [RequirePermission("your-feature:settings:read")]
    public async Task<IActionResult> Get(CancellationToken ct)
        => Ok(await settings.GetAsync(tenant.RequireBusinessId(), ct));

    [HttpPut]
    [RequirePermission("your-feature:settings:write")]
    public async Task<IActionResult> Upsert(
        [FromBody] UpsertYourFeatureSettingsRequest req, CancellationToken ct)
        => Ok(await settings.UpsertAsync(req, ct));
}
```

**Operations Controller** — `YourFeatureController.cs` (one controller per primary resource)

```csharp
[ApiController]
[Route("api/v1/your-feature/items")]
public sealed class YourFeatureController(
    IYourFeatureService service,
    ITenantContext tenant) : ControllerBase
{
    [HttpGet]
    [RequirePermission("your-feature:items:read")]
    public async Task<IActionResult> List(CancellationToken ct)
        => Ok(await service.ListAsync(ct));

    [HttpGet("{id:guid}")]
    [RequirePermission("your-feature:items:read")]
    public async Task<IActionResult> Get(Guid id, CancellationToken ct)
    {
        var item = await service.GetByIdAsync(id, ct);
        return item is null ? NotFound() : Ok(item);
    }

    [HttpPost]
    [RequirePermission("your-feature:items:write")]
    public async Task<IActionResult> Create(
        [FromBody] CreateYourItemRequest req, CancellationToken ct)
    {
        var created = await service.CreateAsync(req, ct);
        return CreatedAtAction(nameof(Get), new { id = created.Id }, created);
    }

    [HttpPut("{id:guid}")]
    [RequirePermission("your-feature:items:write")]
    public async Task<IActionResult> Update(
        Guid id, [FromBody] UpdateYourItemRequest req, CancellationToken ct)
    {
        var updated = await service.UpdateAsync(id, req, ct);
        return updated is null ? NotFound() : Ok(updated);
    }

    [HttpDelete("{id:guid}")]
    [RequirePermission("your-feature:items:delete")]
    public async Task<IActionResult> Delete(Guid id, CancellationToken ct)
    {
        var deleted = await service.DeleteAsync(id, ct);
        return deleted ? NoContent() : NotFound();
    }
}
```

### Step 3 — Verify at runtime

```
GET /api/v1/platform/modules
```

Expect your module to appear in the response:

```json
{
  "moduleId": "your-feature",
  "displayName": "Your Feature",
  "version": "1.0.0",
  "dependencies": ["platform"]
}
```

### Step 4 — Register permissions

Seed both permission sets in the Identity module permission list:

```
your-feature:settings:read
your-feature:settings:write
your-feature:items:read
your-feature:items:write
your-feature:items:delete
```

Assign `settings:*` permissions to the `BusinessAdmin` / `SystemAdmin` roles only. Assign `items:*` permissions to the appropriate functional roles.

### Dependency Ordering Rules

| Rule | Example |
|---|---|
| `"platform"` must always be listed | `Dependencies => ["platform"]` |
| Declare any module whose services you inject | `["platform", "inventory"]` |
| Circular dependencies cause a startup exception — avoid them | — |

---

## 4. Multi-Tenant Context

`ITenantContext` is an HTTP-scoped service that resolves the current tenant from the **validated JWT** only. Never pass `businessId` as a method parameter from a controller — always read it from the context.

### JWT Claims Expected

| Claim | Key (`PlatformConstants`) | Description |
|---|---|---|
| Business ID | `business_id` | Current business/tenant GUID |
| User ID | `sub` | Authenticated user GUID |
| Locale | `locale` | IETF locale, e.g. `en-US`, `km-KH` |
| Timezone | `timezone` | IANA timezone, e.g. `Asia/Phnom_Penh` |

### Injecting and Using

```csharp
public sealed class YourFeatureService(
    ApplicationDbContext db,
    ITenantContext tenant) : IYourFeatureService
{
    public async Task<IReadOnlyList<YourItemDto>> ListAsync(CancellationToken ct = default)
    {
        // ✅ Always scope queries to the current business
        var businessId = tenant.RequireBusinessId();  // throws 400 if missing

        return await db.YourItems
            .AsNoTracking()
            .Where(x => x.BusinessId == businessId)
            .Select(x => x.ToDto())
            .ToListAsync(ct);
    }

    public async Task<YourItemDto> CreateAsync(CreateYourItemRequest req, CancellationToken ct)
    {
        var item = new YourItem
        {
            Id         = Guid.NewGuid(),
            BusinessId = tenant.RequireBusinessId(),
            CreatedBy  = tenant.UserId,
            // ... map req fields
        };
        db.YourItems.Add(item);
        await db.SaveChangesAsync(ct);
        return item.ToDto();
    }
}
```

### Optional vs. Required Business Context

```csharp
// Use when the endpoint can be called without a business scope:
if (tenant.HasBusiness)
{
    query = query.Where(x => x.BusinessId == tenant.BusinessId);
}

// Use when business scoping is mandatory:
var businessId = tenant.RequireBusinessId();
```

### ⚠ Security Note (OWASP A01)

**Never** trust a `businessId` from the request body or query string:

```csharp
// ❌ Wrong — tenant spoofing vulnerability
public async Task<IActionResult> Get([FromQuery] Guid businessId) { ... }

// ✅ Correct — from validated JWT
var businessId = tenant.RequireBusinessId();
```

---

## 5. Using the Template Engine

The template engine uses **Scriban** syntax with **scope fall-through**: User → Business → System. Templates are versioned and immutable once published.

### Scriban Syntax Reference

```
Hello {{ user.name }},

Your order #{{ order.number }} for {{ order.total | math.format "N2" }} {{ order.currency }}
has been {{ order.status | string.downcase }}.

{% if order.tracking_url %}
Track your order: {{ order.tracking_url }}
{% end %}
```

### Registering a Default Template in Your Module

Declare it in `GetDefaultTemplates()` — the platform seeds it on first startup:

```csharp
public IEnumerable<DefaultTemplateDescriptor> GetDefaultTemplates() =>
[
    new(
        Slug:               "your-feature.order-confirmation",
        DisplayName:        "Order Confirmation",
        TemplateType:       "Email",
        DefaultSubject:     "Order #{{ order.number }} Confirmed",
        DefaultContent:     """
            Dear {{ customer.name }},
            
            Your order #{{ order.number }} has been confirmed.
            Total: {{ order.total | math.format "N2" }} {{ order.currency }}
            
            Thank you for your business.
            """,
        AvailableVariables: "customer.name, order.number, order.total, order.currency"
    )
];
```

### Rendering a Template in a Service

```csharp
public sealed class OrderService(
    ITemplateRenderService renderer,
    ITenantContext tenant) : IOrderService
{
    public async Task<string> BuildConfirmationEmailAsync(Order order, CancellationToken ct)
    {
        var variables = new Dictionary<string, object?>
        {
            ["customer"] = new { name = order.CustomerName },
            ["order"]    = new
            {
                number   = order.OrderNumber,
                total    = order.TotalAmount,
                currency = order.Currency,
            },
        };

        var result = await renderer.RenderAsync(
            new RenderTemplateRequest(
                Slug:       "your-feature.order-confirmation",
                Variables:  variables,
                BusinessId: tenant.BusinessId,
                UserId:     tenant.UserId),
            ct);

        if (!result.Success)
            throw new InvalidOperationException($"Template render failed: {result.ErrorMessage}");

        return result.RenderedBody!;
    }
}
```

### Validating Template Syntax (e.g. in an editor endpoint)

```csharp
var error = await renderer.ValidateSyntaxAsync(userProvidedBody);
if (error is not null)
    return BadRequest(new { error });
```

### Template API Endpoints (already provided by the platform)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/templates` | List with pagination + filters |
| `GET` | `/api/v1/templates/{id}` | Get by ID |
| `GET` | `/api/v1/templates/resolve` | Resolve by slug (scope fall-through) |
| `PUT` | `/api/v1/templates` | Create or update definition |
| `POST` | `/api/v1/templates/{id}/versions` | Add a new version |
| `PUT` | `/api/v1/templates/{id}/versions/{versionId}/activate` | Activate a version |
| `POST` | `/api/v1/templates/render` | Render template with variables |
| `POST` | `/api/v1/templates/validate` | Validate Scriban syntax |

---

## 6. Using the Theme Engine

Each business has one active `ThemeProfile`. The engine falls back to the system default when no business override exists.

### Injecting `IThemeService`

```csharp
public sealed class BrandingService(
    IThemeService themes,
    ITenantContext tenant) : IBrandingService
{
    public async Task<ThemeProfileDto> GetCurrentThemeAsync(CancellationToken ct)
    {
        // Resolves: business theme → system default
        return await themes.GetDefaultAsync(tenant.BusinessId, ct)
               ?? throw new InvalidOperationException("No system theme configured.");
    }
}
```

### Available Design Tokens

Pass the resolved `ThemeProfileDto` to the frontend or use tokens server-side for PDF generation:

```csharp
var theme = await themes.GetDefaultAsync(tenant.BusinessId, ct);

// Use in QuestPDF:
container.Background(theme.ColorBackground)
         .Text("Invoice")
         .FontFamily(theme.FontFamily)
         .FontColor(theme.ColorText);
```

### Theme API Endpoints (platform-provided)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/themes/default` | Active theme for current tenant |
| `GET` | `/api/v1/themes` | List all themes (admin) |
| `GET` | `/api/v1/themes/{id}` | Get specific theme |
| `PUT` | `/api/v1/themes` | Upsert business theme |
| `DELETE` | `/api/v1/themes/{id}` | Delete theme |

---

## 7. Using Feature Flags

Feature flags provide User → Business → System scope fall-through with Redis caching (5-minute TTL).

### Guard a Feature in a Service

```csharp
public sealed class AdvancedReportService(
    IFeatureFlagService flags,
    ITenantContext tenant) : IAdvancedReportService
{
    public async Task<ReportDto> GenerateAsync(CancellationToken ct)
    {
        var enabled = await flags.IsEnabledAsync(
            key:        "advanced-reports",
            businessId: tenant.BusinessId,
            userId:     tenant.UserId,
            ct:         ct);

        if (!enabled)
            throw new UnauthorizedAccessException("Advanced reports feature is not enabled.");

        // ... generate report
    }
}
```

### Checking the Resolved Scope

Use `CheckAsync` when you need to know which scope resolved the flag (useful for admin UIs):

```csharp
var result = await flags.CheckAsync("advanced-reports", tenant.BusinessId, tenant.UserId);

// result.IsEnabled      → bool
// result.ResolvedScope  → FeatureFlagScope.User / .Business / .System
// result.Key            → "advanced-reports"
```

### Creating / Updating a Flag via API

```http
PUT /api/v1/feature-flags
Content-Type: application/json

{
  "key":        "advanced-reports",
  "scope":      2,
  "businessId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "isEnabled":  true,
  "ttlMinutes": 1440
}
```

| `scope` value | Scope |
|---|---|
| `1` | System |
| `2` | Business |
| `3` | User |

### Cache Invalidation

Flags are cached under:
```
ff:{key}:system
ff:{key}:business:{businessId}
ff:{key}:user:{userId}
```
The service invalidates the relevant key automatically on `UpsertAsync` and `DeleteAsync`.

---

## 8. Sending Notifications

Use `INotificationService.SendAsync` to send Email, SMS, Push, or In-App notifications. Templates are resolved and rendered automatically.

### Simple Email Notification

```csharp
public sealed class OrderService(
    INotificationService notifications,
    ITenantContext tenant) : IOrderService
{
    public async Task NotifyOrderConfirmedAsync(Order order, string recipientEmail, CancellationToken ct)
    {
        await notifications.SendAsync(
            new SendNotificationRequest(
                Channel:    NotificationChannel.Email,
                Recipient:  recipientEmail,
                TemplateSl: "your-feature.order-confirmation",
                Variables: new Dictionary<string, object?>
                {
                    ["customer"] = new { name = order.CustomerName },
                    ["order"]    = new { number = order.OrderNumber, total = order.TotalAmount },
                },
                BusinessId: tenant.BusinessId,
                UserId:     tenant.UserId),
            ct);
    }
}
```

### Sending to Multiple Channels

```csharp
// Email
await notifications.SendAsync(new SendNotificationRequest(
    Channel: NotificationChannel.Email,
    Recipient: user.Email,
    TemplateSl: "your-feature.alert", ...));

// SMS
await notifications.SendAsync(new SendNotificationRequest(
    Channel: NotificationChannel.Sms,
    Recipient: user.PhoneNumber,
    TemplateSl: "your-feature.alert-sms", ...));

// In-App (persisted to NotificationLog, polled by frontend)
await notifications.SendAsync(new SendNotificationRequest(
    Channel: NotificationChannel.InApp,
    Recipient: user.Id.ToString(),
    TemplateSl: "your-feature.alert-inapp", ...));
```

### Overriding Template Body at Runtime

For dynamic one-off content where a template is not appropriate:

```csharp
await notifications.SendAsync(new SendNotificationRequest(
    Channel:       NotificationChannel.Email,
    Recipient:     "admin@example.com",
    TemplateSl:    "",                        // ignored when BodyOverride is set
    Variables:     [],
    SubjectOverride: "Urgent: System Alert",
    BodyOverride:    $"Error at {DateTime.UtcNow}: {errorMessage}"));
```

### Implementing a Custom Channel

If you need a new channel (e.g. Slack, WhatsApp), implement `INotificationChannel` and register it:

```csharp
public sealed class SlackNotificationChannel : INotificationChannel
{
    public NotificationChannel Channel => NotificationChannel.InApp; // reuse or extend the enum

    public async Task<(bool Success, string? Error)> SendAsync(
        string recipient, string? subject, string body, CancellationToken ct)
    {
        // Call Slack API
        // return (true, null) on success; (false, "error") on failure
    }
}

// In YourFeatureModule.RegisterServices:
services.AddScoped<INotificationChannel, SlackNotificationChannel>();
```

### Notification API Endpoints (platform-provided)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/notifications/send` | Send a notification |
| `GET` | `/api/v1/notifications` | List logs with filters |
| `POST` | `/api/v1/notifications/retry` | Retry all failed |

---

## 9. User Preferences & Dashboard Widgets

### Reading User Preferences

```csharp
public sealed class DashboardService(
    IUserPreferenceService preferences,
    ITenantContext tenant) : IDashboardService
{
    public async Task<DashboardLayoutDto> GetLayoutAsync(CancellationToken ct)
    {
        var userId     = tenant.UserId ?? throw new UnauthorizedAccessException();
        var businessId = tenant.BusinessId;

        var pref = await preferences.GetOrCreateAsync(userId, businessId, ct);
        return pref.DashboardLayout ?? DashboardLayoutDto.Default;
    }
}
```

### Updating the Dashboard Layout

```csharp
await preferences.UpdateLayoutAsync(
    new UpdateDashboardLayoutRequest(
        UserId:     userId,
        BusinessId: businessId,
        Layout: new DashboardLayoutDto(Widgets:
        [
            new DashboardWidget("your-feature.summary",  Column: 1, Row: 1, ColSpan: 4, RowSpan: 2),
            new DashboardWidget("finance.revenue-chart", Column: 5, Row: 1, ColSpan: 8, RowSpan: 2),
        ])),
    ct);
```

### Contributing Widgets

Declare `WidgetDescriptor` entries in your `IModule.GetWidgets()` method (see [Section 2](#2-creating-a-new-module)). The platform seeds them at startup and exposes them via:

```
GET /api/v1/platform/widgets
```

### User Preference API Endpoints (platform-provided)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/preferences/{userId}` | Get or create preferences |
| `PUT` | `/api/v1/preferences/{userId}` | Update preferences (patch) |
| `PUT` | `/api/v1/preferences/{userId}/layout` | Update dashboard layout |
| `DELETE` | `/api/v1/preferences/{userId}/layout` | Reset layout to defaults |

---

## 10. Platform Constants & Cache Keys

All shared string constants live in `PlatformConstants`. Use them instead of hardcoding strings.

```csharp
// ── Cache key prefixes ────────────────────────────────────────────────────────
PlatformConstants.FeatureFlagCachePrefix   // "ff:"
PlatformConstants.ThemeProfileCachePrefix  // "theme:"
PlatformConstants.UserPrefCachePrefix      // "upref:"
PlatformConstants.TemplateCachePrefix      // "tpl:"

// ── Cache TTLs ────────────────────────────────────────────────────────────────
PlatformConstants.FeatureFlagCacheTtl      // 5 minutes
PlatformConstants.ThemeCacheTtl            // 30 minutes
PlatformConstants.UserPrefCacheTtl         // 15 minutes
PlatformConstants.TemplateCacheTtl         // 60 minutes

// ── System template slugs ─────────────────────────────────────────────────────
PlatformConstants.WelcomeEmailSlug         // "system.welcome.email"
PlatformConstants.PasswordResetEmailSlug   // "system.password-reset.email"
PlatformConstants.InvoicePdfSlug           // "invoice.pdf"

// ── Widget keys ───────────────────────────────────────────────────────────────
PlatformConstants.RevenueChartWidget       // "finance.revenue-chart"
PlatformConstants.LowStockWidget           // "inventory.low-stock"
```

### Defining Your Own Cache Keys

Follow the prefix-pattern for consistency. Keep module-specific keys inside your module:

```csharp
// In YourFeature/Application/YourFeatureService.cs
private static string CacheKey(Guid businessId, string itemId)
    => $"your-feature:{businessId}:{itemId}";
```

---

## 11. Controllers & Permissions

> **Reminder:** every module exposes exactly two controller surfaces — see [Section 2](#2-module-integration-contract) for the full contract.

### Permission Naming Convention

```
{module}:{resource}:{action}
```

| Surface | Actions | Example |
|---|---|---|
| Settings | `read`, `write` | `inventory:settings:read` |
| Operations | `read`, `write`, `delete`, `export` | `inventory:items:read` |

### Permission ↔ Role Assignment Matrix

| Permission Pattern | Typical Roles |
|---|---|
| `{module}:settings:read` | `BusinessAdmin`, `SystemAdmin` |
| `{module}:settings:write` | `BusinessAdmin`, `SystemAdmin` |
| `{module}:{resource}:read` | All functional roles with access to this module |
| `{module}:{resource}:write` | Staff roles authorized to create/update records |
| `{module}:{resource}:delete` | Manager roles only |
| `{module}:{resource}:export` | Reporting roles |

### Settings Controller Pattern

```csharp
[ApiController]
[Route("api/v1/your-feature/settings")]
public sealed class YourFeatureSettingsController(
    IYourFeatureSettingsService settings,
    ITenantContext tenant) : ControllerBase
{
    [HttpGet]
    [RequirePermission("your-feature:settings:read")]
    [ProducesResponseType<YourFeatureSettingsDto>(StatusCodes.Status200OK)]
    public async Task<IActionResult> Get(CancellationToken ct)
        => Ok(await settings.GetAsync(tenant.RequireBusinessId(), ct));

    [HttpPut]
    [RequirePermission("your-feature:settings:write")]
    [ProducesResponseType<YourFeatureSettingsDto>(StatusCodes.Status200OK)]
    public async Task<IActionResult> Upsert(
        [FromBody] UpsertYourFeatureSettingsRequest req, CancellationToken ct)
        => Ok(await settings.UpsertAsync(req, ct));
}
```

### Operations Controller Pattern

```csharp
[ApiController]
[Route("api/v1/your-feature/items")]
public sealed class YourFeatureController(
    IYourFeatureService service) : ControllerBase
{
    [HttpGet]
    [RequirePermission("your-feature:items:read")]
    [ProducesResponseType<IReadOnlyCollection<YourItemDto>>(StatusCodes.Status200OK)]
    public async Task<IActionResult> List(
        [FromQuery] Guid? businessId, CancellationToken ct)
        => Ok(await service.ListAsync(businessId, ct));

    [HttpGet("{id:guid}")]
    [RequirePermission("your-feature:items:read")]
    [ProducesResponseType<YourItemDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id, CancellationToken ct)
    {
        var item = await service.GetByIdAsync(id, ct);
        return item is null ? NotFound() : Ok(item);
    }

    [HttpPost]
    [RequirePermission("your-feature:items:write")]
    [ProducesResponseType<YourItemDto>(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Create(
        [FromBody] CreateYourItemRequest req, CancellationToken ct)
    {
        var created = await service.CreateAsync(req, ct);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id:guid}")]
    [RequirePermission("your-feature:items:write")]
    [ProducesResponseType<YourItemDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Update(
        Guid id, [FromBody] UpdateYourItemRequest req, CancellationToken ct)
    {
        var updated = await service.UpdateAsync(id, req, ct);
        return updated is null ? NotFound() : Ok(updated);
    }

    [HttpDelete("{id:guid}")]
    [RequirePermission("your-feature:items:delete")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> Delete(Guid id, CancellationToken ct)
    {
        var deleted = await service.DeleteAsync(id, ct);
        return deleted ? NoContent() : NotFound();
    }
}
```

### Registering Permissions

Permissions are seeded alongside Identity permissions. Add your new permission strings to the Identity module's permission seed list so they appear in the admin role-management UI.

---

## 12. Database Migrations

### Adding Entities to `ApplicationDbContext`

Add your `DbSet` properties to `ApplicationDbContext` and register configurations in `OnModelCreating`:

```csharp
// In ApplicationDbContext:
public DbSet<YourItem> YourItems => Set<YourItem>();

// In OnModelCreating or a separate IEntityTypeConfiguration<YourItem>:
modelBuilder.Entity<YourItem>(b =>
{
    b.HasKey(x => x.Id);
    b.HasIndex(x => new { x.BusinessId, x.Slug }).IsUnique();
    b.Property(x => x.Name).HasMaxLength(200).IsRequired();
});
```

### Creating and Applying a Migration

```bash
# From the solution root
dotnet ef migrations add AddYourFeature \
  --project src/Monolithic.Api \
  --output-dir Migrations

# Apply
dotnet ef database update \
  --project src/Monolithic.Api
```

### Migration Naming Convention

Use `PascalCase` descriptions that describe what is added:

| Good | Avoid |
|---|---|
| `AddYourFeatureItems` | `Update1` |
| `AddYourFeatureIndexes` | `Fix` |
| `AddYourFeatureAuditFields` | `Changes` |

---

## 13. Common Mistakes & Checklist

### Two-Surface Architecture Checklist

- [ ] Settings controller is separate from operations controller(s) — never in the same class
- [ ] Settings route follows `/api/v1/{module}/settings` pattern
- [ ] Operations routes follow `/api/v1/{module}/{resource}` pattern
- [ ] Settings permissions use `:settings:read` / `:settings:write` suffix
- [ ] `BusinessAdmin` / `SystemAdmin` roles assigned settings permissions
- [ ] Functional staff roles assigned only operations permissions
- [ ] Settings service and operations service are separate DI registrations
- [ ] Settings entity (config/config table) is separate from domain entities in operations

### Module Registration Checklist

- [ ] `ModuleId` is unique, lowercase, and hyphen-separated
- [ ] `Dependencies` includes `"platform"` (and any other modules you consume)
- [ ] All services registered in `RegisterServices()` — not in `Program.cs`
- [ ] `IModule` implementation has a **parameterless constructor** (required by reflection)
- [ ] Widget `WidgetKey` follows `module-id.widget-name` convention
- [ ] Template `Slug` follows `module-id.template-name` convention

### Tenant Safety Checklist

- [ ] Never trust `businessId` from request body / query string
- [ ] Always use `tenant.RequireBusinessId()` for mandatory-business endpoints
- [ ] Every EF query scoped with `.Where(x => x.BusinessId == businessId)`
- [ ] `ITenantContext` is injected — do not instantiate `TenantContext` directly

### Template / Notification Checklist

- [ ] Template slugs are stable (do not change after first seed)
- [ ] `AvailableVariables` in the descriptor matches variables used in `DefaultContent`
- [ ] `RenderAsync` result is checked for `result.Success` before using the output
- [ ] `BodyOverride` is only used for truly dynamic one-off content

### Performance Checklist

- [ ] Hot-path service reads use `IDistributedCache` with the prefixes from `PlatformConstants`
- [ ] EF queries use `.AsNoTracking()` for read-only operations
- [ ] Cache keys include all scope dimensions (`businessId`, `userId`) to prevent cross-tenant leaks

---

## 14. Common Domain Base Classes

All entity classes must inherit from one of the three shared base classes in `Common/Domain/`. Do not manually repeat `Id`, `CreatedAtUtc`, or audit fields on your entities.

### Class Hierarchy

```text
EntityBase
└── AuditableEntity
    └── SoftDeletableEntity
```

### `EntityBase`

Use for entities that only need a stable GUID primary key with value equality.

```csharp
public abstract class EntityBase : IEquatable<EntityBase>
{
    /// <summary>EF-compatible public setter. Do not set manually — default is Guid.NewGuid().</summary>
    public Guid Id { get; set; } = Guid.NewGuid();

    // value equality based on Id
}
```

### `AuditableEntity`

Use for **all domain entities** that need creation and modification tracking. This eliminates manual duplication of `CreatedAtUtc`, `ModifiedAtUtc`, `CreatedByUserId`, and `ModifiedByUserId` on every entity.

```csharp
public abstract class AuditableEntity : EntityBase
{
    public DateTimeOffset CreatedAtUtc    { get; set; }
    public DateTimeOffset ModifiedAtUtc   { get; set; }
    public Guid?          CreatedByUserId  { get; set; }
    public Guid?          ModifiedByUserId { get; set; }
}
```

These fields are **automatically populated** by `ApplicationDbContext.SaveChangesAsync` via the `ITenantContext`. You do not set them manually in your services.

```csharp
// ✅ Correct — let the context fill audit fields
var item = new YourItem
{
    BusinessId = tenant.RequireBusinessId(),
    Name       = req.Name,
};
db.YourItems.Add(item);
await db.SaveChangesAsync(ct);

// ❌ Wrong — do not set audit fields yourself
var item = new YourItem
{
    CreatedAtUtc    = DateTimeOffset.UtcNow,   // Don't do this
    CreatedByUserId = tenant.UserId,           // Don't do this
};
```

### `SoftDeletableEntity`

Use for entities that must support **soft delete** (logical deletion — the row is kept in the database with `IsDeleted = true`). Extends `AuditableEntity` and implements `ISoftDeletable`.

```csharp
public abstract class SoftDeletableEntity : AuditableEntity
{
    public bool          IsDeleted      { get; set; }
    public DateTimeOffset? DeletedAtUtc  { get; set; }
    public Guid?          DeletedByUserId { get; set; }
}
```

The global EF query filter `WHERE IsDeleted = 0` is applied automatically. Call `db.YourItems.IgnoreQueryFilters()` only when you explicitly need to access deleted records (e.g. audit logs, restore operations).

### Choosing the Right Base Class

| Scenario | Use |
|---|---|
| Currency, Country code (string PK or immutable reference data) | Plain POCO — do not inherit |
| Domain entity with only an ID | `EntityBase` |
| Domain entity that needs audit trail | `AuditableEntity` ✅ default for most entities |
| Domain entity that is logically deleted | `SoftDeletableEntity` |

---

## 15. Value Objects — Money & Address

Value objects in `Common/Domain/ValueObjects/` are immutable `record` types. Use them instead of raw primitives to encode domain invariants.

### `Money`

```csharp
public record Money(decimal Amount, string CurrencyCode)
{
    // Validates: Amount >= 0, CurrencyCode is 3-letter ISO 4217
}
```

#### Usage Examples

```csharp
// Construction
var price    = new Money(100.00m, "USD");
var tax      = new Money(7.00m,   "USD");
var total    = price + tax;                // Money(107.00, "USD")
var halved   = price * 0.5m;              // Money(50.00, "USD")
var rounded  = total.Round(2);            // rounds to 2 decimal places
var zero     = Money.Zero("USD");

// Arithmetic throws InvalidOperationException on currency mismatch
var bad = new Money(1m, "USD") + new Money(1m, "KHR"); // throws
```

#### EF Core Mapping (Owned Entity)

```csharp
modelBuilder.Entity<InvoiceLine>(b =>
{
    b.OwnsOne(x => x.UnitPrice, m =>
    {
        m.Property(p => p.Amount)       .HasColumnName("UnitPriceAmount")      .HasPrecision(18, 6);
        m.Property(p => p.CurrencyCode) .HasColumnName("UnitPriceCurrencyCode") .HasMaxLength(3);
    });
});
```

### `Address`

```csharp
public record Address(
    string Line1,
    string? Line2,
    string City,
    string? State,
    string PostalCode,
    string CountryCode);   // ISO 3166-1 alpha-2 (e.g. "US", "KH")
```

#### EF Core Mapping

```csharp
modelBuilder.Entity<Customer>(b =>
{
    b.OwnsOne(x => x.BillingAddress, a =>
    {
        a.Property(p => p.Line1)      .HasMaxLength(200);
        a.Property(p => p.CountryCode).HasMaxLength(2);
        // ...
    });
});
```

---

## 16. Result\<T\> Pattern

The `Result<T>` pattern (railway-oriented programming) replaces null returns and exception-driven service flows. Services **return** `Result<T>`; controllers map them to HTTP responses without `try/catch`.

### Core Types

```csharp
// Successful result wrapping a value
Result<CustomerDto> success = customer.ToDto();           // implicit conversion from T

// Failed result wrapping an error descriptor
Result<CustomerDto> failure = Error.NotFound<Customer>(id); // implicit conversion from Error
```

### `Error` Factories

```csharp
Error.NotFound<T>(Guid id)               // 404 — resource not found
Error.Validation(code, desc, errors)     // 400 — validation failures
Error.Conflict(code, description)         // 409 — uniqueness conflict
Error.DomainRule(code, description)       // 422 — business rule violation
Error.Unauthorized(code, description)     // 401
Error.Forbidden(code, description)        // 403
Error.Unexpected(code, description)       // 500
```

### Service Pattern

```csharp
public sealed class CustomerService(
    IApplicationDbContext db,
    ITenantContext tenant) : ICustomerService
{
    public async Task<Result<CustomerDto>> GetByIdAsync(Guid id, CancellationToken ct)
    {
        var businessId = tenant.RequireBusinessId();

        var customer = await db.Customers
            .AsNoTracking()
            .Where(c => c.Id == businessId && c.Id == id)
            .Select(c => c.ToDto())
            .FirstOrDefaultAsync(ct);

        if (customer is null)
            return Error.NotFound<Customer>(id);

        return customer;   // implicit Result<CustomerDto>.Ok(customer)
    }

    public async Task<Result<CustomerDto>> CreateAsync(
        CreateCustomerRequest req, CancellationToken ct)
    {
        var businessId = tenant.RequireBusinessId();

        var exists = await db.Customers
            .AnyAsync(c => c.BusinessId == businessId && c.Email == req.Email, ct);

        if (exists)
            return Error.Conflict("customer.email.duplicate",
                "A customer with this email already exists.");

        var customer = new Customer
        {
            BusinessId = businessId,
            Name       = req.Name,
            Email      = req.Email,
        };
        db.Customers.Add(customer);
        await db.SaveChangesAsync(ct);
        return customer.ToDto();
    }
}
```

### Controller Pattern

Use the `ResultExtensions` helpers — never write `switch` on `ErrorType` in a controller.

```csharp
[HttpGet("{id:guid}")]
[RequirePermission("sales:customers:read")]
[ProducesResponseType<CustomerDto>(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<IActionResult> GetById(Guid id, CancellationToken ct)
    => (await _service.GetByIdAsync(id, ct)).ToActionResult(this);

[HttpPost]
[RequirePermission("sales:customers:write")]
[ProducesResponseType<CustomerDto>(StatusCodes.Status201Created)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status409Conflict)]
public async Task<IActionResult> Create(
    [FromBody] CreateCustomerRequest req, CancellationToken ct)
    => (await _service.CreateAsync(req, ct))
        .ToCreatedResult(this, nameof(GetById), r => new { id = r.Id });
```

### `ErrorType` → HTTP Status Mapping

| `ErrorType` | HTTP Status | Typical Use |
|---|---|---|
| `Validation` | `400 Bad Request` | Field validation failures |
| `Unauthorized` | `401 Unauthorized` | Missing / invalid token |
| `Forbidden` | `403 Forbidden` | Insufficient permission |
| `NotFound` | `404 Not Found` | Entity does not exist |
| `Conflict` | `409 Conflict` | Uniqueness violation |
| `DomainRule` | `422 Unprocessable Entity` | Business rule violated |
| `Unexpected` | `500 Internal Server Error` | Unhandled infrastructure error |

---

## 17. Input Validation — FluentValidation Pipeline

All `[FromBody]` request objects are validated **automatically before the action executes** by the global `ValidationActionFilter`. You never need to call `ModelState.IsValid` manually.

### Creating a Validator

Inherit from `AppValidator<T>` (not `AbstractValidator<T>` directly). This unlocks the shared `CommonRules` extension methods.

```csharp
// In YourModule/Contracts/CreateYourItemRequestValidator.cs
public sealed class CreateYourItemRequestValidator : AppValidator<CreateYourItemRequest>
{
    public CreateYourItemRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty()
            .MaximumLength(200)
            .IsSafeText();         // blocks HTML/script injection

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MaximumLength(256);

        RuleFor(x => x.Price)
            .IsPositiveAmount();   // > 0, not NaN

        RuleFor(x => x.CountryCode)
            .IsCountryCode();      // ISO 3166-1 alpha-2

        RuleFor(x => x.CurrencyCode)
            .IsCurrencyCode();     // ISO 4217 3-letter
    }
}
```

### `CommonRules` Extension Reference

| Rule | What it validates |
|---|---|
| `.IsSafeText()` | No `<`, `>`, `script`, SQL meta-characters |
| `.IsCurrencyCode()` | 3-letter uppercase, non-empty |
| `.IsCountryCode()` | 2-letter uppercase (ISO 3166-1 alpha-2) |
| `.IsPositiveAmount()` | `decimal > 0`, not NaN, `≤ 1,000,000,000` |
| `.IsNonNegativeAmount()` | `decimal >= 0` |
| `.IsLocale()` | IETF BCP 47 format (e.g. `en-US`, `km-KH`) |

### Validation Error Response

When validation fails the pipeline returns `400 Bad Request` with RFC 7807 `ValidationProblemDetails`:

```json
{
  "type":   "https://tools.ietf.org/html/rfc7807",
  "title":  "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "name":         ["'Name' must not be empty."],
    "currencyCode": ["'Currency Code' must be 3 uppercase letters."]
  }
}
```

### Using `AppValidator<T>.ValidateAsResult()`

Call this inside a service when re-validating a domain object (not a request DTO):

```csharp
var validator  = new CreateYourItemRequestValidator();
var result     = validator.ValidateAsResult(req);   // returns Result (unit)

if (!result.IsSuccess)
    return result.Error;    // propagate validation error up the Result chain
```

---

## 18. OWASP Security Layer

The platform ships a layered OWASP Top-10 2021/2026 defence. The middleware is wired in the correct order during startup — module developers consume the features, not configure them.

### `IApplicationDbContext` — Decoupled Data Access (OWASP A01)

Never inject the concrete `ApplicationDbContext` directly in module services. Use `IApplicationDbContext` from `Common/Data/`. This enforces interface segregation and keeps module tests easy to mock.

```csharp
// ✅ Correct
public sealed class InventoryService(
    IApplicationDbContext db,
    ITenantContext tenant) : IInventoryService { ... }

// ❌ Wrong — couples module to Identity infrastructure
public sealed class InventoryService(
    ApplicationDbContext db, ...) { ... }
```

`IApplicationDbContext` exposes every `DbSet<T>` and `SaveChangesAsync`. Register it in DI via the Identity module (already done) — do not re-register in your module.

### Security Headers Middleware (OWASP A05 / X-Frame)

`SecurityHeadersMiddleware` injects the following headers on every response:

| Header | Value |
|---|---|
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `X-XSS-Protection` | `1; mode=block` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Blocks camera, geolocation, payment, USB |
| `Content-Security-Policy` | Strict (configurable) |
| `Strict-Transport-Security` | HTTPS-only (configurable) |

Removed / stripped: `Server`, `X-Powered-By`, `X-AspNet-Version`, `X-AspNetMvc-Version`.

**Configuration** (`appsettings.json`):

```json
"SecurityHeaders": {
  "EnableStrictCsp": false,
  "EnableHsts":      false
}
```

Set both to `true` in production/staging environments.

### Rate Limiting (OWASP A04 / A07)

Three named policies are available. Apply them with `[EnableRateLimiting("policy-name")]`:

| Policy | Attribute | Limit | Use on |
|---|---|---|---|
| `"auth"` | `[EnableRateLimiting(RateLimitingExtensions.AuthPolicy)]` | 10 req / 1 min sliding | Login, Register, Password Reset |
| `"api"` | `[EnableRateLimiting(RateLimitingExtensions.ApiPolicy)]` | 100 req / min token bucket | Sensitive write endpoints |
| `"fixed"` | `[EnableRateLimiting(RateLimitingExtensions.FixedPolicy)]` | 200 req / min | High-traffic read endpoints |

On limit breach the platform returns `429 Too Many Requests` with a `Retry-After` header and RFC 7807 JSON body.

```csharp
[HttpPost("login")]
[EnableRateLimiting(RateLimitingExtensions.AuthPolicy)]
[ProducesResponseType(StatusCodes.Status429TooManyRequests)]
public async Task<IActionResult> Login([FromBody] LoginRequest req, CancellationToken ct)
    => (await _authService.LoginAsync(req, ct)).ToActionResult(this);
```

Limits are configurable at runtime via `appsettings.json`:

```json
"RateLimiting": {
  "AuthPermitLimit":      10,
  "AuthWindowMinutes":    1,
  "ApiTokenLimit":        100,
  "ApiTokensPerPeriod":   100,
  "FixedPermitLimit":     200
}
```

### Input Sanitizer (OWASP A03)

`IInputSanitizer` is registered in DI as a scoped service. Inject it when processing user-supplied content that will be stored as rich text or rendered as HTML (e.g. descriptions, notes, template overrides). **Not required for plain string fields** — EF Core parameterisation already prevents SQL injection.

```csharp
public sealed class ArticleService(
    IApplicationDbContext db,
    IInputSanitizer sanitizer) : IArticleService
{
    public async Task<Result<ArticleDto>> CreateAsync(
        CreateArticleRequest req, CancellationToken ct)
    {
        var article = new Article
        {
            Title   = sanitizer.Normalize(req.Title),
            Body    = sanitizer.StripHtml(req.Body),      // strip all tags
            Summary = sanitizer.HtmlEncode(req.Summary),  // encode for safe inline display
        };
        db.Articles.Add(article);
        await db.SaveChangesAsync(ct);
        return article.ToDto();
    }
}
```

| Method | Output |
|---|---|
| `HtmlEncode(input)` | `&lt;script&gt;` — safe for HTML display |
| `StripHtml(input)` | Plain text — all tags removed |
| `SanitizeSql(input)` | Removes SQL meta-characters (defence-in-depth) |
| `Normalize(input)` | Trims, collapses whitespace, normalises Unicode |

### CORS (OWASP A05)

Development allows any origin (`AllowAnyOrigin`). Production reads `Cors:AllowedOrigins` from configuration:

```json
"Cors": {
  "AllowedOrigins": [
    "https://app.yourdomain.com",
    "https://admin.yourdomain.com"
  ]
}
```

Never add `"*"` to `AllowedOrigins` in production — the startup code will reject it and fall back to rejecting all cross-origin requests.

### OWASP Coverage Summary

| OWASP Top-10 | Mechanism |
|---|---|
| A01 — Broken Access Control | `[RequirePermission]`, JWT-only `ITenantContext`, `IApplicationDbContext` interface boundary |
| A02 — Cryptographic Failures | HSTS header, JWT `ClockSkew=Zero`, password bcrypt (Identity) |
| A03 — Injection | EF Core parameterisation, `IInputSanitizer`, `[IsSafeText]` FluentValidation rule, CSP header |
| A04 — Insecure Design | Rate limiting on auth endpoints, `Result<T>` pattern prevents silent failures |
| A05 — Security Misconfiguration | `SecurityHeadersMiddleware` (all responses), origin-allowlist CORS |
| A06 — Vulnerable & Outdated Components | .NET 10 LTS, FluentValidation 11.x, EF Core 10 |
| A07 — Identification & Authentication | Rate limiting (`"auth"` policy), `LoginRequestValidator` (bcrypt DoS prevention via 128-char max) |

### Architecture Checklist (new patterns)

- [ ] Entity inherits `AuditableEntity` — no manual `CreatedAtUtc` / `Id` fields
- [ ] Inject `IApplicationDbContext`, not `ApplicationDbContext`
- [ ] Service methods return `Result<T>` / `Result` — not `T?` or exceptions
- [ ] Controller uses `.ToActionResult(this)` / `.ToCreatedResult(this, ...)` — no `try/catch`
- [ ] Request DTO has a corresponding `AppValidator<T>` in `Contracts/`
- [ ] FluentValidation uses `.IsSafeText()` on all free-text string fields
- [ ] Auth / sensitive endpoints decorated with `[EnableRateLimiting]`
- [ ] Stored rich-text content passes through `IInputSanitizer`
- [ ] `Cors:AllowedOrigins` is set in production `appsettings.Production.json`
- [ ] `SecurityHeaders:EnableStrictCsp` and `EnableHsts` are `true` in production

---

## Related Wiki Pages

- [Platform Foundation](Platform-Foundation) — Feature scope, architecture, and API endpoint reference
- [Identity](Identity) — JWT claims, roles, and permission seeding
- [Financial Reports](Financial-Reports) — Example module using `DefaultTemplateDescriptor` and `WidgetDescriptor`
- [GL Journal Entries](GL-Journal-Entries) — Example of the DRY module registration pattern
