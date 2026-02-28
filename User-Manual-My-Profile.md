# My Profile

Every user in the platform has a personal profile page where they can view and update their own information — no administrator required.

> **Who this applies to:** All users with an active account

---

## Overview

```mermaid
flowchart LR
    A([👤 Logged-in User]) --> B[View My Profile\n GET /me]
    A --> C[Edit My Profile\n PUT /me]
    B --> D([Name · Email\nPhone · Roles])
    C --> E([Update Full Name\nor Phone Number])
```

Your profile is **always accessible to you** regardless of your role or permission set. Administrators can also view and edit other users' profiles if they have the appropriate `users:profiles:read` or `users:profiles:write` permission.

---

## View Your Profile

1. Click your **avatar / name** in the top-right corner of the navigation bar
2. Select **My Profile** (or go to **Settings → My Account**)
3. Your profile card displays:

| Field | Description |
|-------|-------------|
| **Full Name** | Your display name, shown across the platform |
| **Email Address** | Your login email — contact an administrator to change this |
| **Phone Number** | Optional contact number |
| **Account Status** | Active / Inactive |
| **Member Since** | Date your account was created |
| **Last Login** | Timestamp of your most recent sign-in |
| **Assigned Roles** | The roles currently assigned to your account |

> **Note:** Email address changes require administrator approval to prevent account hijacking.

---

## Edit Your Profile

You can update your **Full Name** and **Phone Number** at any time.

### Steps

1. Go to **My Profile**
2. Click **Edit** (pencil icon) or the **Edit Profile** button
3. Update the fields:

| Field | Rules |
|-------|-------|
| **Full Name** | 2–120 characters; letters, spaces, hyphens, and apostrophes allowed |
| **Phone Number** | Optional; up to 30 characters; digits, spaces, `+`, `-`, `(`, `)`, `.` allowed |

4. Click **Save Changes**
5. A confirmation banner confirms the update was saved

> Your name change takes effect immediately across all modules.

---

## What You Cannot Change Yourself

Some fields are protected and require an administrator:

| Field | Why it's restricted |
|-------|---------------------|
| **Email address** | Used for authentication; changes require identity verification |
| **Password** | Use the **Change Password** page (separate from profile) |
| **Roles & Permissions** | Role assignment is managed by Administrators or System Admins |
| **Account Status** | Only administrators can activate or deactivate accounts |

---

## Understanding Self-Data Access

The platform uses a **self-data permission model** — a hybrid RBAC + ABAC system that grants you automatic access to your own records without needing an explicit administrator-level permission.

### How It Works

```mermaid
flowchart TD
    R([Request to read/edit a user profile]) --> SA{Super-admin?}
    SA -- Yes --> GRANT1([✅ Granted])
    SA -- No --> OWN{Is the\nrequesting user\nthe profile owner?}
    OWN -- Yes --> GRANT2([✅ Granted — owner access])
    OWN -- No --> PERM{Holds elevated\npermission?\ne.g. users:profiles:read}
    PERM -- Yes --> GRANT3([✅ Granted — elevated access])
    PERM -- No --> DENY([❌ Denied — 403])
```

| Scenario | Access |
|----------|--------|
| You are reading/editing **your own** profile | ✅ Always allowed |
| You hold `users:profiles:read` or `users:profiles:write` | ✅ Can access **any** user's profile |
| You hold `users:profiles:self` | ✅ Can access **only your own** profile |
| None of the above | ❌ Access denied (403) |

> **Security note:** Client-side navigation and UI guards are convenience aids only. All access decisions are enforced by the server on every request.

---

## The `users:profiles:self` Permission

This is a special **self-scoped** permission that is automatically included in the **Staff** and **User** built-in roles. It allows the holder to read and edit their own profile — and **only** their own.

| Permission Key | What it grants |
|----------------|---------------|
| `users:profiles:self` | View & edit **your own** profile only |
| `users:profiles:read` | View **any** user's profile (admin-level) |
| `users:profiles:write` | Edit **any** user's profile (admin-level) |
| `users:profiles:delete` | Deactivate/delete user profiles (admin-level) |

> Roles such as **Owner**, **System Admin**, **Staff**, and **User** all receive `users:profiles:self` by default during system seed.

---

## Frequently Asked Questions

**Q: Can I see other users' profiles?**
Only if you have the `users:profiles:read` permission (or the `*:full` super-admin grant). Regular users can only see their own profile.

**Q: Why is my email greyed out on the edit form?**
Email changes require administrator action to protect your account security. Contact your System Administrator.

**Q: I changed my name but it still shows the old name in some places.**
Refresh the page — the updated name propagates immediately but some cached UI elements (like the top-right avatar) may require a page reload.

**Q: I can't find the My Profile page.**
Make sure you are logged in and your account is active. The profile link is accessible from the user avatar menu in the top-right corner.

---

## Related Pages

- [Users & Access Control →](User-Manual-Users-Access-Control)
- [Change Password →](User-Manual-Getting-Started)
- [Back to Manual Index →](User-Manual-Home)
