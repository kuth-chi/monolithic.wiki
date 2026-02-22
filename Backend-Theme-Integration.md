# Backend Theme Integration

This document is the **definitive step-by-step guide** for integrating the Platform Foundation Theme Engine into a frontend application (or any consumer) backed by the Monolithic API. It covers every API endpoint, every design token, dark-mode derivation, logo-colour extraction, Redis caching contracts, and permission requirements.

> **Audience:** Frontend developers, full-stack developers, and system integrators  
> **Requires:** Authentication token with appropriate platform permissions (see [§ Permissions](#permissions))

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Permissions](#2-permissions)
3. [API Endpoint Reference](#3-api-endpoint-reference)
4. [Step-by-Step Integration Flow](#4-step-by-step-integration-flow)
   - [Step 1 — Bootstrap CSS variables (unauthenticated)](#step-1--bootstrap-css-variables-unauthenticated)
   - [Step 2 — Fetch the full theme profile (authenticated)](#step-2--fetch-the-full-theme-profile-authenticated)
   - [Step 3 — Create or update a theme profile](#step-3--create-or-update-a-theme-profile)
   - [Step 4 — Switch the active theme](#step-4--switch-the-active-theme)
   - [Step 5 — Auto-extract brand colours from a logo](#step-5--auto-extract-brand-colours-from-a-logo)
   - [Step 6 — Delete a non-active theme](#step-6--delete-a-non-active-theme)
5. [Design Token Reference](#5-design-token-reference)
   - [Brand Colours (Light)](#51-brand-colours-light)
   - [Surface & Neutral Colours (Light)](#52-surface--neutral-colours-light)
   - [Dark-Mode Colour Overrides](#53-dark-mode-colour-overrides)
   - [Typography](#54-typography)
   - [Spacing](#55-spacing)
   - [Shape (Border Radius)](#56-shape-border-radius)
   - [Shadows](#57-shadows)
   - [Layout](#58-layout)
   - [Extension Tokens](#59-extension-tokens)
6. [ShadCN / Tailwind CSS Variables](#6-shadcn--tailwind-css-variables)
   - [CSS Variable Map](#61-css-variable-map)
   - [Injecting into a Next.js / React App](#62-injecting-into-a-nextjs--react-app)
   - [Auto-derived Dark Mode Logic](#63-auto-derived-dark-mode-logic)
7. [Logo Colour Extraction](#7-logo-colour-extraction)
8. [Caching Contract](#8-caching-contract)
9. [Multi-Tenant Fallback Logic](#9-multi-tenant-fallback-logic)
10. [Error Handling](#10-error-handling)
11. [Complete Request / Response Schemas](#11-complete-request--response-schemas)
12. [Common Mistakes & Checklist](#12-common-mistakes--checklist)

---

## 1. Architecture Overview

```
Frontend / Consumer
        │
        │ 1. GET /api/v1/themes/shadcn-variables?businessId=<id>
        │    (no auth — safe for pre-login pages)
        │
        │ 2. GET /api/v1/themes/default?businessId=<id>
        │    (full typed ThemeProfileDto — use for PDF, email, server-side rendering)
        │
        ▼
   ThemesController
        │
        ▼
   ThemeService  ──reads──► Redis L2 cache (TTL = 15 min)
        │                         │ miss
        │                         ▼
        └──────────────────► ApplicationDbContext (PostgreSQL)
                                  ThemeProfiles table

Fallback chain:
   Business ThemeProfile (IsDefault = true)
        │  not found
        ▼
   System ThemeProfile (BusinessId = null, IsDefault = true)
```

**Key design decisions:**

| Decision | Detail |
|---|---|
| Public ShadCN endpoint | `GET /shadcn-variables` is intentionally unauthenticated so the frontend can style its login page and landing pages using the tenant's brand without requiring a JWT |
| Immutable fallback | If a business has no custom theme, the system-default profile is returned transparently — consumers never need to handle `null` for the common read path |
| Redis-first reads | Both `GetDefaultAsync` and `GetShadcnCssVarsAsync` check Redis before hitting the database — cache is invalidated automatically on every write |
| Logo extraction | Uploading a new logo can automatically derive `ColorPrimary` and `ColorSecondary` unless those have been manually overridden |

---

## 2. Permissions

| Permission | Required for |
|---|---|
| _(none / public)_ | `GET /api/v1/themes/shadcn-variables` |
| `platform:themes:read` | `GET /api/v1/themes`, `GET /api/v1/themes/default` |
| `platform:themes:write` | `POST /api/v1/themes`, `PUT /api/v1/themes/{id}/default`, `POST /api/v1/themes/{id}/extract-logo-colors`, `DELETE /api/v1/themes/{id}` |

Assign these permissions to the appropriate roles in the Identity module:

| Role | Permissions |
|---|---|
| `SystemAdmin` | `platform:themes:read`, `platform:themes:write` |
| `BusinessAdmin` / `BusinessOwner` | `platform:themes:read`, `platform:themes:write` |
| All other roles | _(no direct theme access — they consume the CSS variables endpoint)_ |

---

## 3. API Endpoint Reference

| # | Method | Endpoint | Auth | Description |
|---|---|---|---|---|
| 1 | `GET` | `/api/v1/themes/shadcn-variables` | Public | ShadCN/Tailwind CSS variable map (light + dark) |
| 2 | `GET` | `/api/v1/themes/default` | `themes:read` | Full `ThemeProfileDto` for the active theme |
| 3 | `GET` | `/api/v1/themes` | `themes:read` | List all `ThemeProfileDto` for a business |
| 4 | `POST` | `/api/v1/themes` | `themes:write` | Create or update a theme profile (upsert by `BusinessId + Name`) |
| 5 | `PUT` | `/api/v1/themes/{id}/default` | `themes:write` | Promote a profile to the active default |
| 6 | `POST` | `/api/v1/themes/{id}/extract-logo-colors` | `themes:write` | Download logo, extract dominant colours, optionally update profile |
| 7 | `DELETE` | `/api/v1/themes/{id}` | `themes:write` | Hard-delete a non-default theme profile |

> **Query parameter:** All read endpoints accept `?businessId=<guid>`. Omit to read the system-level theme (useful for system admins).

---

## 4. Step-by-Step Integration Flow

### Step 1 — Bootstrap CSS variables (unauthenticated)

Use this endpoint to apply brand colours **before** the user logs in (login page, landing page, marketing pages).

**Request:**

```http
GET /api/v1/themes/shadcn-variables?businessId=3fa85f64-5717-4562-b3fc-2c963f66afa6
```

**Response (`200 OK`):**

```json
{
  "light": {
    "--background":             "0 0% 100%",
    "--foreground":             "222.2 84% 4.9%",
    "--card":                   "210 40% 98%",
    "--card-foreground":        "222.2 84% 4.9%",
    "--popover":                "210 40% 98%",
    "--popover-foreground":     "222.2 84% 4.9%",
    "--primary":                "221.2 83.2% 53.3%",
    "--primary-foreground":     "0 0% 100%",
    "--secondary":              "210 40% 98%",
    "--secondary-foreground":   "222.2 84% 4.9%",
    "--muted":                  "210 40% 98%",
    "--muted-foreground":       "215.4 16.3% 46.9%",
    "--accent":                 "210 40% 98%",
    "--accent-foreground":      "222.2 84% 4.9%",
    "--destructive":            "0 84.2% 60.2%",
    "--destructive-foreground": "0 0% 100%",
    "--border":                 "214.3 31.8% 91.4%",
    "--input":                  "214.3 31.8% 91.4%",
    "--ring":                   "221.2 83.2% 53.3%",
    "--success":                "160.1 84.1% 39.4%",
    "--warning":                "37.7 92.1% 50.2%",
    "--info":                   "217.2 91.2% 59.8%"
  },
  "dark": {
    "--background":             "222.2 84% 4.9%",
    "--foreground":             "210 40% 98%",
    "...": "..."
  },
  "fontFamily":     "Inter, sans-serif",
  "fontFamilyMono": "'JetBrains Mono', monospace",
  "radius":         "0.500rem",
  "profileName":    "Corporate Blue"
}
```

**All values in `light` and `dark` are HSL channel strings** — the `H S% L%` part only, safe to inject directly into CSS custom properties:

```css
:root {
  --primary: 221.2 83.2% 53.3%;
}

/* Usage */
.btn-primary {
  background-color: hsl(var(--primary));
}
```

**Returns `404 Not Found`** when no theme profile exists for the given `businessId` and no system default is configured.

---

### Step 2 — Fetch the full theme profile (authenticated)

Use this endpoint server-side (PDF generation, email rendering, admin UIs) to get the full typed token set.

**Request:**

```http
GET /api/v1/themes/default?businessId=3fa85f64-5717-4562-b3fc-2c963f66afa6
Authorization: Bearer <token>
```

**Response (`200 OK`):** → `ThemeProfileDto` (see [§ 11](#11-complete-request--response-schemas))

**Use the typed tokens:**

```typescript
// TypeScript — using the full DTO
const theme = await api.get<ThemeProfileDto>('/api/v1/themes/default', { businessId });

// Apply to a QuestPDF invoice (C# server-side)
container
  .Background(theme.colorBackground)
  .Text("Invoice")
  .FontFamily(theme.fontFamily)
  .FontColor(theme.colorText);
```

---

### Step 3 — Create or update a theme profile

The `POST /api/v1/themes` endpoint uses **upsert semantics**: if a profile with the same `businessId + name` combination already exists it is updated; otherwise a new profile is created.

**Request:**

```http
POST /api/v1/themes
Authorization: Bearer <token>
Content-Type: application/json

{
  "businessId":      "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name":            "Corporate Blue",
  "description":     "Primary brand theme for all client-facing screens",
  "colorPrimary":    "#2563EB",
  "colorSecondary":  "#7C3AED",
  "colorAccent":     "#F59E0B",
  "colorSuccess":    "#10B981",
  "colorWarning":    "#F59E0B",
  "colorDanger":     "#EF4444",
  "colorInfo":       "#3B82F6",
  "colorBackground": "#FFFFFF",
  "colorSurface":    "#F9FAFB",
  "colorBorder":     "#E5E7EB",
  "colorText":       "#111827",
  "colorTextMuted":  "#6B7280",
  "fontFamily":      "Inter, sans-serif",
  "fontFamilyMono":  "'JetBrains Mono', monospace",
  "fontSizeBase":    "16px",
  "fontScaleRatio":  1.25,
  "spacingUnit":     4,
  "borderRadiusSm":  "4px",
  "borderRadiusMd":  "8px",
  "borderRadiusLg":  "12px",
  "borderRadiusFull":"9999px",
  "shadowSm":        "0 1px 2px 0 rgb(0 0 0 / 0.05)",
  "shadowMd":        "0 4px 6px -1px rgb(0 0 0 / 0.1)",
  "shadowLg":        "0 10px 15px -3px rgb(0 0 0 / 0.1)",
  "sidebarWidth":    "256px",
  "topbarHeight":    "64px",
  "contentMaxWidth": "1280px",
  "sidebarPosition": "left",
  "setAsDefault":    true
}
```

> **Note:** `colorPrimaryDark`, `colorSecondaryDark`, … (and all other `*Dark` fields) are **optional**. When omitted the service auto-derives dark-mode equivalents at read time using the HSL derivation algorithm (see [§ 6.3](#63-auto-derived-dark-mode-logic)).

**Response (`200 OK`):** → `ThemeProfileDto` of the created / updated profile.

**Upsert key:** `businessId + name`. Changing `name` creates a **new** profile; keeping the same name updates the existing one.

**Setting as default:** Pass `"setAsDefault": true` (the default value) to promote this profile immediately. All other profiles for the same business are set to `isDefault = false` in the same transaction.

---

### Step 4 — Switch the active theme

If a business has multiple theme profiles (e.g. `"Corporate Blue"` and `"High Contrast"`), promote one to active:

**Request:**

```http
PUT /api/v1/themes/a1b2c3d4-0000-0000-0000-000000000001/default
Authorization: Bearer <token>
```

**Response:** `204 No Content`

After this call, `GET /api/v1/themes/default` (and `GET /shadcn-variables`) will return the newly promoted profile. The Redis cache is invalidated automatically.

**Full workflow for a theme switcher UI:**

```
1. GET  /api/v1/themes?businessId=<id>       → list all profiles for the business
2. User selects a different profile
3. PUT  /api/v1/themes/{selectedId}/default  → promote to active
4. Refresh CSS variables in the browser
```

---

### Step 5 — Auto-extract brand colours from a logo

When a business updates their logo, call this endpoint to automatically derive `ColorPrimary` and `ColorSecondary` from the dominant pixels in the image.

**Request:**

```http
POST /api/v1/themes/a1b2c3d4-0000-0000-0000-000000000001/extract-logo-colors
Authorization: Bearer <token>
Content-Type: application/json

{
  "logoUrl":       "https://cdn.example.com/logos/acme-corp.png",
  "forceOverride": false
}
```

| Field | Description |
|---|---|
| `logoUrl` | Public HTTPS URL of the logo image (PNG, JPEG, WebP supported) |
| `forceOverride` | `false` = only set colours if they have not been manually overridden. `true` = always overwrite, even if overridden. |

**Response (`200 OK`):** → Updated `ThemeProfileDto` with:
- `logoExtractedColorsJson` — JSON array of up to 5 dominant swatches: `[{ "hex": "#2563EB", "percentage": 42.5 }, ...]`
- `colorPrimary` — updated to swatch[0] (unless `logocolorsOverridden = true` and `forceOverride = false`)
- `colorSecondary` — updated to swatch[1] (same guard)
- `logoColorsExtractedAtUtc` — UTC timestamp of extraction

**Manual-override guard:**

```
logoColorsOverridden = false  →  extraction always updates primary / secondary
logoColorsOverridden = true   →  extraction stores swatches only; colours untouched
                                 unless forceOverride = true
```

`logoColorsOverridden` is automatically set to `true` when you supply explicit `colorPrimaryDark` or `colorSecondaryDark` values in the upsert request — the system assumes you have intentionally taken control of the palette.

---

### Step 6 — Delete a non-active theme

```http
DELETE /api/v1/themes/a1b2c3d4-0000-0000-0000-000000000002
Authorization: Bearer <token>
```

**Response:** `204 No Content`

> **Constraint:** You cannot delete the default (active) theme. Promote another profile via [Step 4](#step-4--switch-the-active-theme) before deleting.

---

## 5. Design Token Reference

### 5.1 Brand Colours (Light)

| Token | DTO field | Default | Used for |
|---|---|---|---|
| Primary | `colorPrimary` | `#2563EB` | Buttons, links, active nav items, focus rings |
| Secondary | `colorSecondary` | `#7C3AED` | Badges, secondary actions, highlights |
| Accent | `colorAccent` | `#F59E0B` | Callout banners, featured items |
| Success | `colorSuccess` | `#10B981` | Positive states, success toasts |
| Warning | `colorWarning` | `#F59E0B` | Warning banners, caution indicators |
| Danger | `colorDanger` | `#EF4444` | Error states, destructive actions |
| Info | `colorInfo` | `#3B82F6` | Information badges, tips |

### 5.2 Surface & Neutral Colours (Light)

| Token | DTO field | Default | Used for |
|---|---|---|---|
| Background | `colorBackground` | `#FFFFFF` | Page / app background |
| Surface | `colorSurface` | `#F9FAFB` | Cards, panels, sidebars |
| Border | `colorBorder` | `#E5E7EB` | Dividers, input borders |
| Text | `colorText` | `#111827` | Body copy, headings |
| Text Muted | `colorTextMuted` | `#6B7280` | Placeholder text, secondary labels |

### 5.3 Dark-Mode Colour Overrides

All light tokens have an optional `*Dark` counterpart (`colorPrimaryDark`, `colorBackgroundDark`, etc.).

- **When `null` (not set):** The service auto-derives a dark-mode equivalent at read time using the HSL algorithm described in [§ 6.3](#63-auto-derived-dark-mode-logic). You never receive `null` in the CSS variables response — the derivation always produces a value.
- **When set explicitly:** The stored value is returned verbatim in the `dark` CSS variable map.

This means you can ship a fully-functional dark mode with **zero extra configuration** — the auto-derivation handles it. Only set explicit dark overrides when fine-tuning a brand that requires a specific dark-palette.

### 5.4 Typography

| Token | DTO field | Default | Description |
|---|---|---|---|
| Font Family | `fontFamily` | `Inter, sans-serif` | All UI text |
| Monospace Font | `fontFamilyMono` | `'JetBrains Mono', monospace` | Code blocks, invoice numbers |
| Base Font Size | `fontSizeBase` | `16px` | Root `font-size`; all `rem` values derive from this |
| Scale Ratio | `fontScaleRatio` | `1.25` | Major Third type scale. h1 = base × ratio^4, h2 = base × ratio^3, etc. |

**Computed scale at 16px / 1.25:**

| Level | Formula | Size |
|---|---|---|
| xs | `16 / 1.25` | `12.8px` |
| sm | `16 / 1.25^0.5` | `14.31px` |
| base | `16` | `16px` |
| lg | `16 × 1.25` | `20px` |
| xl | `16 × 1.25^2` | `25px` |
| 2xl | `16 × 1.25^3` | `31.25px` |
| 3xl | `16 × 1.25^4` | `39px` |

### 5.5 Spacing

| Token | DTO field | Default | Description |
|---|---|---|---|
| Spacing Unit | `spacingUnit` | `4` | Base spacing unit in pixels. `spacing-1 = 4px`, `spacing-2 = 8px`, `spacing-4 = 16px`, etc. |

### 5.6 Shape (Border Radius)

| Token | DTO field | Default | Used for |
|---|---|---|---|
| `sm` | `borderRadiusSm` | `4px` | Badges, small chips |
| `md` | `borderRadiusMd` | `8px` | Cards, inputs, modals |
| `lg` | `borderRadiusLg` | `12px` | Large panels, drawers |
| `full` | `borderRadiusFull` | `9999px` | Pills, avatar circles, toggle switches |

> The ShadCN `--radius` variable maps to `borderRadiusMd` (converted to `rem`).

### 5.7 Shadows

| Token | DTO field | Default |
|---|---|---|
| `sm` | `shadowSm` | `0 1px 2px 0 rgb(0 0 0 / 0.05)` |
| `md` | `shadowMd` | `0 4px 6px -1px rgb(0 0 0 / 0.1)` |
| `lg` | `shadowLg` | `0 10px 15px -3px rgb(0 0 0 / 0.1)` |

These are raw CSS `box-shadow` values — apply directly in your stylesheet or design system.

### 5.8 Layout

| Token | DTO field | Default | Description |
|---|---|---|---|
| Sidebar Width | `sidebarWidth` | `256px` | Width of the left/right navigation sidebar |
| Topbar Height | `topbarHeight` | `64px` | Height of the application header bar |
| Content Max Width | `contentMaxWidth` | `1280px` | Maximum width for main content area |
| Sidebar Position | `sidebarPosition` | `"left"` | `"left"` or `"right"` |

### 5.9 Extension Tokens

`extensionTokensJson` is a JSONB column for module-specific or future design tokens not covered by the first-class fields. Store and retrieve as a JSON object:

```json
{
  "extensionTokensJson": "{\"--chart-1\": \"220 70% 50%\", \"--chart-2\": \"160 60% 45%\"}"
}
```

You are responsible for deserializing `extensionTokensJson` and merging custom values into your CSS variable injection.

---

## 6. ShadCN / Tailwind CSS Variables

### 6.1 CSS Variable Map

The `ShadcnCssVarsDto` returned by `GET /api/v1/themes/shadcn-variables` maps directly to the [ShadCN UI](https://ui.shadcn.com/docs/theming) convention:

| CSS Variable | Source Token | Format |
|---|---|---|
| `--background` | `colorBackground` | HSL channels (`"H S% L%"`) |
| `--foreground` | `colorText` | HSL channels |
| `--card` | `colorSurface` | HSL channels |
| `--card-foreground` | `colorText` | HSL channels |
| `--popover` | `colorSurface` | HSL channels |
| `--popover-foreground` | `colorText` | HSL channels |
| `--primary` | `colorPrimary` | HSL channels |
| `--primary-foreground` | auto-contrast | HSL channels (white or near-black) |
| `--secondary` | `colorSurface` | HSL channels |
| `--secondary-foreground` | `colorText` | HSL channels |
| `--muted` | `colorSurface` | HSL channels |
| `--muted-foreground` | `colorTextMuted` | HSL channels |
| `--accent` | `colorSurface` | HSL channels |
| `--accent-foreground` | `colorText` | HSL channels |
| `--destructive` | `colorDanger` | HSL channels |
| `--destructive-foreground` | auto-contrast | HSL channels |
| `--border` | `colorBorder` | HSL channels |
| `--input` | `colorBorder` | HSL channels |
| `--ring` | `colorPrimary` | HSL channels |
| `--success` | `colorSuccess` | HSL channels |
| `--warning` | `colorWarning` | HSL channels |
| `--info` | `colorInfo` | HSL channels |
| `--radius` | `borderRadiusMd` | `rem` value (e.g. `"0.500rem"`) |

> `--primary-foreground` and `--destructive-foreground` are computed by the **WCAG contrast algorithm** — black or white is chosen to guarantee ≥ 4.5:1 contrast against the background colour.

### 6.2 Injecting into a Next.js / React App

#### A — Inline `<style>` tag on the server (recommended for SSR / SSG)

```typescript
// app/layout.tsx  (Next.js App Router)
import type { ShadcnCssVarsDto } from '@/types/theme';

async function getThemeVars(businessId: string): Promise<ShadcnCssVarsDto | null> {
  const res = await fetch(
    `${process.env.API_URL}/api/v1/themes/shadcn-variables?businessId=${businessId}`,
    { next: { revalidate: 900 } }   // 15-min ISR matches server-side Redis TTL
  );
  if (!res.ok) return null;
  return res.json();
}

function buildCssString(vars: ShadcnCssVarsDto): string {
  const lightVars = Object.entries(vars.light)
    .map(([k, v]) => `  ${k}: ${v};`)
    .join('\n');
  const darkVars = Object.entries(vars.dark)
    .map(([k, v]) => `  ${k}: ${v};`)
    .join('\n');

  return `
    :root {
${lightVars}
      --radius: ${vars.radius};
      --font-sans: ${vars.fontFamily};
      --font-mono: ${vars.fontFamilyMono};
    }
    .dark {
${darkVars}
    }
  `;
}

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const businessId = process.env.BUSINESS_ID!;
  const theme = await getThemeVars(businessId);

  return (
    <html lang="en">
      <head>
        {theme && (
          <style
            id="theme-vars"
            dangerouslySetInnerHTML={{ __html: buildCssString(theme) }}
          />
        )}
      </head>
      <body>{children}</body>
    </html>
  );
}
```

#### B — Client-side dynamic injection (for theme switcher)

```typescript
// lib/applyTheme.ts
import type { ShadcnCssVarsDto } from '@/types/theme';

export function applyTheme(vars: ShadcnCssVarsDto, dark: boolean): void {
  const root = document.documentElement;
  const source = dark ? vars.dark : vars.light;

  Object.entries(source).forEach(([key, value]) => {
    root.style.setProperty(key, value);
  });

  root.style.setProperty('--radius', vars.radius);
  root.style.setProperty('--font-sans', vars.fontFamily);
  root.style.setProperty('--font-mono', vars.fontFamilyMono);
}

// Usage in a theme switcher component:
const vars = await fetchShadcnVariables(businessId);
applyTheme(vars, prefersDark);
```

#### C — `tailwind.config.ts` integration

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: ['class'],
  content: ['./app/**/*.tsx', './components/**/*.tsx'],
  theme: {
    extend: {
      colors: {
        background:  'hsl(var(--background))',
        foreground:  'hsl(var(--foreground))',
        primary: {
          DEFAULT:    'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT:    'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        destructive: {
          DEFAULT:    'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        muted: {
          DEFAULT:    'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT:    'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        border:  'hsl(var(--border))',
        input:   'hsl(var(--input))',
        ring:    'hsl(var(--ring))',
        success: 'hsl(var(--success))',
        warning: 'hsl(var(--warning))',
        info:    'hsl(var(--info))',
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        mono: ['var(--font-mono)'],
      },
    },
  },
};

export default config;
```

### 6.3 Auto-derived Dark Mode Logic

When explicit `*Dark` tokens are not stored, the backend derives dark-mode values by role:

| Role | Algorithm | Example |
|---|---|---|
| **Brand** (primary, secondary, accent) | Lightness clamped to 55–70%; hue preserved | `#2563EB` → darker, slightly desaturated blue |
| **Status** (success, warning, danger, info) | Lightness adjusted to 45–60% | Status colours stay recognisable |
| **Background** | Lightness set to ~10% | Near-black page background |
| **Surface** | Lightness set to ~15% | Card slightly lighter than background |
| **Border** | Lightness set to ~25% | Subtle dividers on dark surfaces |
| **Text** | Lightness set to ~90% | Near-white body copy |
| **Text Muted** | Lightness set to ~60% | Readable secondary text |

This means a business configuring only the 12 light tokens automatically receives a complete, accessible dark palette with zero extra work.

---

## 7. Logo Colour Extraction

The extraction pipeline:

```
POST /api/v1/themes/{id}/extract-logo-colors
          │
          ▼
  LogoColorExtractor (HttpClient)
          │ downloads logo bytes
          ▼
  Pixel sampling algorithm
  (quantizes to up to 5 dominant colours)
          │
          ▼
  Swatches sorted by pixel percentage (descending)
  e.g. [{ "hex": "#2563EB", "percentage": 42.5 },
        { "hex": "#1E40AF", "percentage": 28.1 },
        { "hex": "#DBEAFE", "percentage": 15.7 }]
          │
          ▼
  ThemeProfile.LogoExtractedColorsJson  ← always stored
          │
          ├── if !LogoColorsOverridden || ForceOverride:
          │       ColorPrimary   ← swatches[0].Hex
          │       ColorSecondary ← swatches[1].Hex (if ≥ 2 swatches)
          │
          └── Redis cache invalidated
```

**When to call this endpoint:**

1. On first business setup after the business uploads their logo
2. Whenever the logo URL changes
3. When a business admin clicks "Re-derive colours from logo"

**Reading the extracted swatches in the frontend:**

```typescript
const profile = await upsertTheme(req);
const swatches: Array<{ hex: string; percentage: number }> =
  JSON.parse(profile.logoExtractedColorsJson ?? '[]');

// Render a colour palette picker showing the extracted swatches
swatches.forEach(s => console.log(`${s.hex} — ${s.percentage.toFixed(1)}%`));
```

---

## 8. Caching Contract

| Cache Key Pattern | Content | TTL |
|---|---|---|
| `theme:profile:<businessId>` | `ThemeProfileDto` JSON | 15 minutes |
| `theme:profile:shadcn:<businessId>` | `ShadcnCssVarsDto` JSON | 15 minutes |

- **Cache store:** Redis (IDistributedCache)
- **Cache population:** Lazy (on first read after a miss or invalidation)
- **Cache invalidation:** Immediate on every write — `UpsertAsync`, `SetDefaultAsync`, `DeleteAsync`, `ExtractLogoColorsAsync` all call `InvalidateCacheAsync` before returning
- **Empty GUID key:** When `businessId` is `null` (system-level theme), the key uses `Guid.Empty` (`00000000-0000-0000-0000-000000000000`)

**Frontend caching recommendation:**

Match your frontend cache TTL to the backend Redis TTL (`15 minutes`):

```typescript
// Next.js fetch with ISR
fetch(`/api/v1/themes/shadcn-variables?businessId=${id}`, {
  next: { revalidate: 900 }   // 900s = 15 min
});

// React Query
useQuery({
  queryKey: ['theme', businessId],
  queryFn:  () => fetchShadcnVariables(businessId),
  staleTime: 15 * 60 * 1000,  // 15 min
});
```

---

## 9. Multi-Tenant Fallback Logic

The service implements a transparent **two-level fallback**:

```
Step 1: Query ThemeProfiles WHERE BusinessId = <businessId> AND IsDefault = true
         ↓ found   → use it (business theme)
         ↓ not found
Step 2: Query ThemeProfiles WHERE BusinessId IS NULL AND IsDefault = true
         ↓ found   → use it (system default theme)
         ↓ not found
         → return null (consumer receives 404)
```

**What this means for you:**

- A **new business** with no configured theme automatically gets the system default — no error
- Setting `businessId = null` in `UpsertThemeProfileRequest` creates or updates the **system-level** default (requires `SystemAdmin` role)
- Businesses cannot accidentally see each other's themes — the lookup is strictly by `businessId`

---

## 10. Error Handling

| HTTP Status | When it occurs | Action |
|---|---|---|
| `200 OK` | Successful read or write | Consume response body |
| `204 No Content` | Successful set-default or delete | No body |
| `400 Bad Request` | Validation failure (e.g. missing required colour field) | Read `errors` object in body and surface to user |
| `401 Unauthorized` | Missing or invalid JWT | Redirect to login |
| `403 Forbidden` | JWT valid but permission missing | Show "insufficient permissions" message; do not retry |
| `404 Not Found` | Profile ID not found, or no theme configured for businessId | Show fallback UI or prompt business to configure theme |
| `500 Internal Server Error` | Unexpected server error (e.g. Redis unavailable, DB error) | Log and retry with exponential backoff |

---

## 11. Complete Request / Response Schemas

### `ThemeProfileDto` (response)

```typescript
interface ThemeProfileDto {
  id:          string;   // GUID
  businessId:  string | null;
  name:        string;
  description: string | null;
  isDefault:   boolean;

  // Light colours
  colorPrimary:    string;  // hex
  colorSecondary:  string;
  colorAccent:     string;
  colorSuccess:    string;
  colorWarning:    string;
  colorDanger:     string;
  colorInfo:       string;
  colorBackground: string;
  colorSurface:    string;
  colorBorder:     string;
  colorText:       string;
  colorTextMuted:  string;

  // Dark colour overrides (null = auto-derived at read time)
  colorPrimaryDark:    string | null;
  colorSecondaryDark:  string | null;
  colorAccentDark:     string | null;
  colorSuccessDark:    string | null;
  colorWarningDark:    string | null;
  colorDangerDark:     string | null;
  colorInfoDark:       string | null;
  colorBackgroundDark: string | null;
  colorSurfaceDark:    string | null;
  colorBorderDark:     string | null;
  colorTextDark:       string | null;
  colorTextMutedDark:  string | null;

  // Typography
  fontFamily:      string;
  fontFamilyMono:  string;
  fontSizeBase:    string;
  fontScaleRatio:  number;

  // Spacing
  spacingUnit: number;  // pixels

  // Shape
  borderRadiusSm:   string;
  borderRadiusMd:   string;
  borderRadiusLg:   string;
  borderRadiusFull: string;

  // Shadows
  shadowSm: string;
  shadowMd: string;
  shadowLg: string;

  // Layout
  sidebarWidth:     string;
  topbarHeight:     string;
  contentMaxWidth:  string;
  sidebarPosition:  'left' | 'right';

  // Logo palette
  logoExtractedColorsJson:   string | null;  // JSON array of swatches
  logoColorsOverridden:      boolean;
  logoColorsExtractedAtUtc:  string | null;  // ISO 8601 UTC

  extensionTokensJson: string | null;  // arbitrary JSONB
  createdAtUtc:        string;         // ISO 8601 UTC
}
```

### `ShadcnCssVarsDto` (response for `/shadcn-variables`)

```typescript
interface ShadcnCssVarsDto {
  light:         Record<string, string>;  // "--primary": "221.2 83.2% 53.3%"
  dark:          Record<string, string>;
  fontFamily:    string;
  fontFamilyMono: string;
  radius:        string;   // rem value, e.g. "0.500rem"
  profileName:   string;
}
```

### `UpsertThemeProfileRequest` (request body for `POST /api/v1/themes`)

All colour fields accept **hex strings** (`#RRGGBB`). The minimum required light-colour fields are:
`colorPrimary`, `colorSecondary`, `colorAccent`, `colorSuccess`, `colorWarning`, `colorDanger`, `colorInfo`, `colorBackground`, `colorSurface`, `colorBorder`, `colorText`, `colorTextMuted`.

All other fields have defaults (see [§ 5](#5-design-token-reference)) and are optional.

### `ExtractLogoColorsRequest`

```typescript
interface ExtractLogoColorsRequest {
  logoUrl:       string;            // public HTTPS URL
  forceOverride: boolean;           // default: false
}
```

---

## 12. Common Mistakes & Checklist

### Mistakes to Avoid

| ❌ Mistake | ✅ Correct approach |
|---|---|
| Passing `businessId` as a **request body field** from a controller for read endpoints | Read `businessId` from `ITenantContext.RequireBusinessId()` in services |
| Caching `ShadcnCssVarsDto` indefinitely | Match cache TTL to backend Redis TTL (15 min) and revalidate on theme change |
| Injecting raw hex values into Tailwind classes | Convert hex → HSL to use with `hsl(var(--token))` pattern |
| Calling `POST /api/v1/themes` with a changing `name` for every update | Keep `name` stable to trigger upsert semantics; only change it when creating a new variant |
| Setting explicit dark tokens for every colour | Only override dark tokens that differ meaningfully from the auto-derived value |
| Calling logo extraction before the profile exists | Create the profile via `POST /api/v1/themes` first, then call `extract-logo-colors` with the returned `id` |
| Deleting the default theme without promoting another first | `PUT /{otherId}/default` → then `DELETE /{oldId}` |
| Forgetting to invalidate the frontend cache after a theme write | Subscribe to a WebSocket or polling mechanism, or re-fetch on admin save events |

### Integration Checklist

- [ ] Public CSS variable endpoint returns correct values for the target `businessId`
- [ ] CSS variables injected into `:root {}` and `.dark {}` (or equivalent)
- [ ] Tailwind config references `hsl(var(--token))` for all theme-aware colours
- [ ] Frontend ISR / stale-while-revalidate TTL set to ≤ 15 minutes
- [ ] Admin theme editor calls `POST /api/v1/themes` and refreshes CSS variables after save
- [ ] Theme switcher calls `PUT /{id}/default` and triggers a re-fetch of CSS variables
- [ ] Logo upload flow calls `POST /{id}/extract-logo-colors` after logo URL is confirmed
- [ ] `platform:themes:read` and `platform:themes:write` granted to correct roles in Identity module
- [ ] Dark mode toggle works with `.dark` class applied to `<html>` element
- [ ] Extension tokens from `extensionTokensJson` parsed and merged into the CSS variable injection
- [ ] `404` response handled gracefully (fallback to hardcoded defaults when no theme is configured)
