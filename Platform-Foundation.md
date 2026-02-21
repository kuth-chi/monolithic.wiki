# Platform Foundation

The **Platform Foundation** is the core infrastructure layer of the monolithic business platform. It provides a **plug-and-play module architecture** — any feature module can be defined once and automatically discovered, registered, and activated at startup with zero manual wiring (modelled after how native apps install on a mobile OS).

Beyond module orchestration, Platform Foundation delivers six cross-cutting capabilities available to every module: **Template Engine**, **Theme Engine**, **User Preferences**, **Feature Flags**, and **Notifications**.

---

## Feature Scope

| Capability | Supported |
|---|---|
| Auto-discover & register modules via reflection | ✅ |
| Dependency-ordered registration (topological sort) | ✅ |
| Multi-business (tenant) context from JWT — no request-body trust | ✅ |
| Email / SMS / PDF / Push / In-App templates (Scriban engine) | ✅ |
| Template versioning with scope fall-through (User → Business → System) | ✅ |
| Full design-token theme engine (30+ tokens) per business | ✅ |
| User dashboard layout & widget placement (CSS Grid) | ✅ |
| Per-business / per-user feature flag toggles with TTL | ✅ |
| Multi-channel notifications (Email SMTP, SMS stub, Push stub, In-App) | ✅ |
| Template-driven notification rendering (Scriban) | ✅ |
| Idempotent startup seeding (5 built-in templates + system theme) | ✅ |
| Redis L2 cache on all hot-path reads | ✅ |
| 11 fine-grained permissions (OWASP A01 least-privilege) | ✅ |

---

## Architecture

```
Modules/Platform/
  Core/
    Abstractions/
      IModule.cs                        ← plug-and-play module contract
      ITenantContext.cs                 ← multi-tenant request context
      PlatformConstants.cs              ← all magic strings, cache keys, TTLs
      ModuleDescriptors.cs              ← WidgetDescriptor, DefaultTemplateDescriptor
    Infrastructure/
      ModuleRegistry.cs                 ← auto-discovery + topological sort
      TenantContext.cs                  ← HTTP-scoped ClaimsPrincipal resolver
  Templates/
    Domain/
      TemplateDefinition.cs             ← master record (slug, type, scope)
      TemplateVersion.cs                ← immutable versioned content (Scriban body)
      TemplateType.cs                   ← Email / Sms / Pdf / Push / InApp
      TemplateScope.cs                  ← System / Business / User
    Contracts/
      TemplateContracts.cs              ← all request / response DTOs
    Application/
      ITemplateServices.cs              ← ITemplateService + ITemplateRenderService
      TemplateService.cs                ← EF Core + Redis CRUD, scope fall-through
      ScribanTemplateRenderService.cs   ← sandboxed Scriban rendering
  Themes/
    Domain/
      ThemeProfile.cs                   ← 30+ design tokens (colors, typography, spacing)
    Contracts/
      ThemeContracts.cs
    Application/
      IThemeService.cs
      ThemeService.cs                   ← Business → System fallback, Redis cache
  UserPreferences/
    Domain/
      UserPreference.cs                 ← per-user per-business; DashboardLayout JSONB
    Contracts/
      UserPreferenceContracts.cs
    Application/
      UserPreferenceService.cs          ← get-or-create + patch semantics
  FeatureFlags/
    Domain/
      FeatureFlag.cs                    ← key/value toggle, TTL, MetadataJson
      FeatureFlagScope.cs               ← System / Business / User
    Contracts/
      FeatureFlagContracts.cs
    Application/
      FeatureFlagService.cs             ← User → Business → System fall-through
  Notifications/
    Domain/
      NotificationLog.cs                ← immutable send-attempt record
      NotificationChannel.cs            ← Email / Sms / Push / InApp
      NotificationStatus.cs             ← Pending / Sent / Failed / Cancelled
    Contracts/
      NotificationContracts.cs
    Application/
      NotificationService.cs            ← orchestrator: render → route → log
      Channels/
        NotificationChannels.cs         ← SmtpEmailChannel, StubSmsChannel,
                                           StubPushChannel, InAppNotificationChannel

  PlatformModuleRegistration.cs         ← AddPlatformModule() DI entry point
  PlatformStartup.cs                    ← InitializePlatformAsync() seed + init

Controllers/V1/
  TemplatesController.cs                ← 10 endpoints
  ThemesController.cs                   ← 5 endpoints
  UserPreferencesController.cs          ← 4 endpoints
  FeatureFlagsController.cs             ← 4 endpoints
  NotificationsController.cs            ← 3 endpoints
  PlatformInfoController.cs             ← 2 endpoints

Monolithic.Api.csproj                   ← added: Scriban 5.12.0
Migrations/
  20260221071037_AddPlatformFoundation  ← creates 6 tables
```

---

## Module System

### Plug-and-Play Workflow

Creating a new module requires implementing one interface. No changes to any other file:

```csharp
public class InventoryModule : IModule
{
    public string ModuleId    => "inventory";
    public string DisplayName => "Inventory Management";
    public string Version     => "1.0.0";
    public IEnumerable<string> Dependencies => ["platform"];

    public void RegisterServices(IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<IInventoryService, InventoryService>();
        // ...
    }

    public IEnumerable<WidgetDescriptor> GetWidgets() => [
        new() { Key = "inventory.low-stock",  DisplayName = "Low Stock Alert"  },
        new() { Key = "inventory.turnover",   DisplayName = "Inventory Turnover" },
    ];

    public IEnumerable<DefaultTemplateDescriptor> GetDefaultTemplates() => [
        new() { Slug = "inventory.low-stock-alert", Type = TemplateType.Email, ... }
    ];
}
```

The `ModuleRegistry` automatically:
1. Scans `Assembly.GetExecutingAssembly()` for all `IModule` implementations
2. Builds a dependency graph and performs a **topological sort** (Kahn's algorithm)
3. Calls `RegisterServices()` on each module in dependency order
4. Calls `ConfigurePipeline()` after all services are registered

```
GET /api/v1/platform/modules   → all registered modules (id, version, dependencies)
GET /api/v1/platform/widgets   → all available dashboard widgets across all modules
```

### `IModule` Interface

| Member | Required | Description |
|---|---|---|
| `ModuleId` | ✅ | Lowercase, hyphen-separated (e.g. `"inventory"`) |
| `DisplayName` | ✅ | Human-readable name for admin UI |
| `Version` | ✅ | SemVer string |
| `Dependencies` | ❌ | Other module IDs that must register first |
| `RegisterServices()` | ✅ | DI registrations scoped to this module |
| `ConfigurePipeline()` | ❌ | Middleware / endpoint configuration |
| `GetWidgets()` | ❌ | Dashboard widget descriptors |
| `GetDefaultTemplates()` | ❌ | Built-in template definitions |

---

## Multi-Business (Tenant) Context

`ITenantContext` is an HTTP-scoped service resolved **only from JWT claims** — never from request bodies or query strings (OWASP A01 compliant).

```csharp
public interface ITenantContext
{
    Guid?   BusinessId { get; }   // claim: "bid"
    Guid    UserId     { get; }   // claim: "sub"
    string  Locale     { get; }   // claim: "locale" (default: "en")
    string  TimezoneId { get; }   // claim: "tz"     (default: "UTC")

    Guid RequireBusinessId();     // throws 400 if null
}
```

Inject `ITenantContext` into any service or controller to scope data reads/writes:

```csharp
public class InventoryService(ApplicationDbContext db, ITenantContext tenant)
{
    public async Task<IEnumerable<ItemDto>> ListAsync()
        => await db.InventoryItems
            .Where(i => i.BusinessId == tenant.RequireBusinessId())
            .ToListAsync();
}
```

---

## Template Engine

Templates are **Scriban**-based, versioned immutable records with three execution scopes. The engine resolves a **scope fall-through**: User → Business → System.

### Template Types

| `TemplateType` | Value | Use Case |
|---|---|---|
| `Email` | 1 | HTML email with optional plain-text fallback |
| `Sms` | 2 | Short plain-text SMS body |
| `Pdf` | 3 | JSON layout descriptor consumed by QuestPDF renderer |
| `Push` | 4 | Push notification title + body |
| `InApp` | 5 | In-application notification message |

### Template Scopes

| `TemplateScope` | Resolution Priority | Description |
|---|---|---|
| `System` | 3 (fallback) | Shipped defaults, read-only in production |
| `Business` | 2 | Customised per business/tenant |
| `User` | 1 (highest) | Individual user overrides |

### Scriban Syntax

Templates use `{{ variable }}` interpolation:

```
Subject: Order #{{ order.number }} Confirmed ✓
Body:
Dear {{ customer.name }},
Your order of {{ items | array.size }} item(s) totalling
{{ total | math.format "N2" }} {{ currency }} has been confirmed.
```

### Service Contracts

```csharp
// CRUD + versioning
interface ITemplateService
{
    Task<PagedResult<TemplateDefinitionDto>> ListAsync(TemplateListRequest request, CancellationToken ct = default);
    Task<TemplateDefinitionDto?> GetBySlugAsync(string slug, TemplateScope scope, Guid? businessId, Guid? userId, CancellationToken ct = default);
    Task<TemplateDefinitionDto> UpsertAsync(UpsertTemplateDefinitionRequest request, CancellationToken ct = default);
    Task<TemplateVersionDto> CreateVersionAsync(Guid definitionId, CreateTemplateVersionRequest request, CancellationToken ct = default);
    Task SeedDefaultsAsync(IEnumerable<DefaultTemplateDescriptor> descriptors, CancellationToken ct = default);
}

// Scriban rendering
interface ITemplateRenderService
{
    Task<RenderTemplateResult> RenderAsync(RenderTemplateRequest request, CancellationToken ct = default);
    Task<IReadOnlyList<string>> ValidateAsync(string body, CancellationToken ct = default);
}
```

### Built-in Seeded Templates (on first startup)

| Slug | Type | Description |
|---|---|---|
| `platform.welcome-email` | Email | New user welcome |
| `platform.password-reset` | Email | Password reset link |
| `platform.otp-sms` | SMS | One-time passcode |
| `platform.notification-push` | Push | Generic push notification |
| `platform.invoice-pdf` | PDF | Invoice layout descriptor |

---

## Theme Engine

Each business has one active `ThemeProfile` (null `BusinessId` = system default). The engine provides a **Business → System fallback**.

### Design Tokens (30+)

| Category | Tokens |
|---|---|
| Brand colours | `PrimaryColor`, `SecondaryColor`, `AccentColor` |
| Surface / neutral | `BackgroundColor`, `SurfaceColor`, `TextColor`, `TextMutedColor`, `BorderColor` |
| Semantic states | `SuccessColor`, `WarningColor`, `ErrorColor`, `InfoColor` |
| Typography | `FontFamily`, `FontSizeBase`, `FontSizeSmall`, `FontSizeLarge`, `FontWeightNormal`, `FontWeightBold`, `LineHeight` |
| Spacing scale | `SpacingUnit` (base px unit — all spacing is multiples of this) |
| Shape | `BorderRadiusSmall`, `BorderRadiusMedium`, `BorderRadiusLarge`, `BorderRadiusFull` |
| Shadows | `ShadowSmall`, `ShadowMedium`, `ShadowLarge` |
| Layout | `SidebarWidth`, `TopBarHeight`, `ContentMaxWidth` |

### API Endpoints

```
GET  /api/v1/themes/default          → active theme for the calling tenant's business
GET  /api/v1/themes/{id}             → specific theme by ID
GET  /api/v1/themes                  → list all themes (admin)
PUT  /api/v1/themes                  → upsert theme for current business
DELETE /api/v1/themes/{id}           → delete theme
```

Permission required: **`platform:themes:read`** / **`platform:themes:write`**

---

## User Preferences & Dashboard Layout

Each user×business combination has one `UserPreference` row created on first access (get-or-create pattern).

### `DashboardLayout` (stored as JSONB)

```json
{
  "widgets": [
    {
      "widgetKey":    "inventory.low-stock",
      "column":       1,
      "row":          1,
      "columnSpan":   2,
      "rowSpan":      1
    },
    {
      "widgetKey":    "finance.revenue-chart",
      "column":       3,
      "row":          1,
      "columnSpan":   4,
      "rowSpan":      2
    }
  ]
}
```

`column`, `row`, `columnSpan`, `rowSpan` map directly to CSS Grid `grid-column` / `grid-row` properties, giving the frontend zero-transformation layout data.

### Other Preference Fields

| Field | Type | Description |
|---|---|---|
| `PreferredLocale` | `string` | Override locale (e.g. `"km-KH"`) |
| `PreferredTimezone` | `string` | IANA timezone id (e.g. `"Asia/Phnom_Penh"`) |
| `PreferredCurrency` | `string` | ISO 4217 display currency |
| `EmailNotificationsEnabled` | `bool` | Opt-in/out email notifications |
| `SmsNotificationsEnabled` | `bool` | Opt-in/out SMS notifications |
| `PushNotificationsEnabled` | `bool` | Opt-in/out push notifications |
| `DashboardLayoutJson` | `string` | Serialised `DashboardLayout` (see above) |

### API Endpoints

```
GET    /api/v1/preferences/{userId}          → get (or create) preferences
PUT    /api/v1/preferences/{userId}          → update preferences (patch semantics)
PUT    /api/v1/preferences/{userId}/layout   → update dashboard layout only
DELETE /api/v1/preferences/{userId}/layout   → reset layout to defaults
```

Permission required: **`platform:preferences:read`** / **`platform:preferences:write`**

---

## Feature Flags

Feature flags support **three resolution scopes** with a User → Business → System fall-through. Flags have optional TTL expiry and arbitrary `MetadataJson` for rollout-percentage payloads.

### Flag Scopes

| `FeatureFlagScope` | Resolution Priority | Description |
|---|---|---|
| `System` | 3 (fallback) | Platform-wide default |
| `Business` | 2 | Override per business/tenant |
| `User` | 1 (highest) | Override per individual user |

### Service Contract

```csharp
interface IFeatureFlagService
{
    Task<bool> IsEnabledAsync(string key, Guid? businessId = null, Guid? userId = null, CancellationToken ct = default);
    Task<FeatureFlagCheckResult> CheckAsync(string key, Guid? businessId = null, Guid? userId = null, CancellationToken ct = default);
    Task<FeatureFlagDto> UpsertAsync(UpsertFeatureFlagRequest request, CancellationToken ct = default);
    Task<PagedResult<FeatureFlagDto>> ListAsync(int page = 1, int size = 20, CancellationToken ct = default);
}
```

### API Endpoints

```
GET  /api/v1/feature-flags                   → paginated list
GET  /api/v1/feature-flags/{key}/check       → IsEnabled for current tenant context
PUT  /api/v1/feature-flags                   → upsert flag
DELETE /api/v1/feature-flags/{id}            → delete flag
```

Permission required: **`platform:feature-flags:read`** / **`platform:feature-flags:write`**

### Caching

All flag reads are cached in Redis with a **5-minute TTL**. Cache keys include all scope permutations for precise invalidation:

```
flag:{key}:system
flag:{key}:business:{businessId}
flag:{key}:user:{userId}
```

---

## Notifications

The notification system uses a **Strategy pattern** — each channel implements `INotificationChannel`. The orchestrator (`NotificationService`) renders the template via Scriban, routes to the appropriate channel, persists a `NotificationLog`, then updates the status.

### Channels

| Channel | Implementation | Status |
|---|---|---|
| `Email` | `SmtpEmailChannel` | Production-ready (SMTP) |
| `Sms` | `StubSmsChannel` | Stub — replace with Twilio / AWS SNS |
| `Push` | `StubPushChannel` | Stub — replace with Firebase FCM / VAPID |
| `InApp` | `InAppNotificationChannel` | Persists to `NotificationLog` — polled by frontend |

### Send Flow

```
SendAsync(request)
  ├── 1. Render template via ITemplateRenderService (Scriban)
  ├── 2. Create NotificationLog (status = Pending)
  ├── 3. Route to INotificationChannel.SendAsync()
  ├── 4. Update status → Sent  (or → Failed on exception)
  └── 5. Persist final NotificationLog
```

### `SendNotificationRequest`

```json
{
  "templateSlug": "platform.welcome-email",
  "channel": 1,
  "recipientUserId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "recipientAddress": "user@example.com",
  "data": {
    "customer": { "name": "Sophea" },
    "activationLink": "https://app.example.com/activate/abc123"
  }
}
```

| `NotificationChannel` Value | Channel |
|---|---|
| `1` | Email |
| `2` | SMS |
| `3` | Push |
| `4` | In-App |

### Retry Failed Notifications

```
POST /api/v1/notifications/retry    → re-queue all Failed notifications
```

### API Endpoints

```
POST /api/v1/notifications/send        → send a notification
GET  /api/v1/notifications             → paginated log (filter by userId, channel, status)
POST /api/v1/notifications/retry       → retry all failed notifications
```

Permission required: **`platform:notifications:read`** / **`platform:notifications:write`**

---

## Permissions

All Platform endpoints use fine-grained permissions following the `platform:<resource>:<action>` pattern.

| Permission | Endpoints |
|---|---|
| `platform:info:read` | GET /platform/modules, GET /platform/widgets |
| `platform:templates:read` | GET templates |
| `platform:templates:write` | POST/PUT/DELETE templates + render |
| `platform:themes:read` | GET themes |
| `platform:themes:write` | PUT/DELETE themes |
| `platform:preferences:read` | GET preferences |
| `platform:preferences:write` | PUT preferences, PUT/DELETE layout |
| `platform:feature-flags:read` | GET feature flags |
| `platform:feature-flags:write` | PUT/DELETE feature flags |
| `platform:notifications:read` | GET notification log |
| `platform:notifications:write` | POST send, POST retry |

---

## Database Schema

Six tables are created by migration `20260221071037_AddPlatformFoundation`.

| Table | Primary Key | Notable Indexes |
|---|---|---|
| `TemplateDefinitions` | `Id` (Guid) | Unique `(Slug, Scope, BusinessId, UserId)` |
| `TemplateVersions` | `Id` (Guid) | FK → TemplateDefinition, `IsActive` flag |
| `ThemeProfiles` | `Id` (Guid) | Unique `(BusinessId, Name)`, `IsDefault` flag |
| `UserPreferences` | `Id` (Guid) | Unique `(UserId, BusinessId)` |
| `FeatureFlags` | `Id` (Guid) | Unique `(Key, Scope, BusinessId, UserId)` |
| `NotificationLogs` | `Id` (Guid) | Index on `(RecipientUserId, Channel, Status)` |

Apply migration:
```bash
dotnet ef database update
```

---

## Configuration (`appsettings.json`)

```json
"Platform": {
  "Notifications": {
    "Smtp": {
      "Host": "smtp.example.com",
      "Port": 587,
      "Username": "notifications@example.com",
      "Password": "YOUR_SMTP_PASSWORD",
      "FromAddress": "no-reply@example.com",
      "FromDisplayName": "Monolithic Platform"
    },
    "SmsProvider": {
      "ApiKey": "YOUR_SMS_API_KEY",
      "SenderId": "PLATFORM"
    }
  }
}
```

---

## Dependencies Added

| Package | Version | Purpose |
|---|---|---|
| `Scriban` | `5.12.0` | Template rendering engine (Email / SMS / Push / InApp) |

> **QuestPDF** (`2026.2.1`) was already present in the project and is reused by the PDF template channel.

---

## Startup Sequence

Platform Foundation initialises after the Identity module during application startup:

```csharp
// Program.cs
await app.InitializeIdentityAsync();    // seeds roles, permissions, users
await app.InitializePlatformAsync();    // seeds system templates + default theme
```

`InitializePlatformAsync()` is **idempotent** — safe to run on every restart. It checks for existing records before inserting.

---

## Related Pages

- [Identity](Identity) — JWT claims used by `ITenantContext`; all platform permissions are seeded alongside identity permissions
- [Financial Reports](Financial-Reports) — example module that can declare its own `DefaultTemplateDescriptor` and `WidgetDescriptor` via `IModule`
- [GL Journal Entries](GL-Journal-Entries) — example of the DRY module registration pattern this foundation standardises
