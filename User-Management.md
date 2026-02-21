# User Management

This page explains how **users**, **roles**, and **permissions** work in the system — written so anyone on the team can understand it, no coding knowledge required.

---

## What is a User?

A **User** is any person who has an account in the system — an employee, manager, cashier, accountant, etc. Each user has:

- A **name** and **email address** (used to log in)
- One or more **Roles** (e.g. "Admin", "Sales Rep", "Accountant")
- A set of **Permissions** that control exactly what they can see and do

---

## Data Structure

> Think of this as the "shape" of a user record in the database.

```mermaid
erDiagram
    AppUser {
        Guid    Id              PK
        string  FullName
        string  Email
        string  PasswordHash
        bool    IsActive
        DateTimeOffset CreatedAtUtc
    }

    Role {
        string  Name            PK
        string  Description
    }

    Permission {
        string  Code            PK
        string  Description
        string  Module
    }

    UserRole {
        Guid    UserId          FK
        string  RoleName        FK
    }

    UserPermission {
        Guid    UserId          FK
        string  PermissionCode  FK
    }

    AppUser ||--o{ UserRole       : "assigned"
    Role    ||--o{ UserRole       : "granted to"
    AppUser ||--o{ UserPermission : "has"
    Permission ||--o{ UserPermission : "granted via"
```

---

## Class Diagram

```mermaid
classDiagram
    class AppUser {
        +Guid Id
        +string FullName
        +string Email
        +IReadOnlyCollection~string~ Roles
        +IReadOnlyCollection~string~ Permissions
        +DateTimeOffset CreatedAtUtc
    }

    class AuthService {
        +Login(email, password) TokenResult
        +Logout(userId) void
        +RefreshToken(refreshToken) TokenResult
        +ChangePassword(userId, oldPwd, newPwd) void
    }

    class IUserService {
        <<interface>>
        +GetByIdAsync(id) AppUser
        +GetAllAsync() List~AppUser~
        +CreateAsync(request) AppUser
        +UpdateAsync(id, request) AppUser
        +DeleteAsync(id) void
    }

    AppUser --> AuthService : authenticates via
    IUserService --> AppUser : manages
```

---

## How User Registration & Login Works (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User as 👤 New User
    participant UI as Web App
    participant API as System API
    participant DB as Database

    User->>UI: Fills in name, email, password
    UI->>API: POST /api/auth/register
    API->>DB: Check if email already exists
    DB-->>API: Not found (OK)
    API->>DB: Save new user (hashed password)
    DB-->>API: User created ✓
    API-->>UI: Success — account created
    UI-->>User: "Welcome! Please log in."

    Note over User,DB: --- Login Flow ---

    User->>UI: Enter email + password
    UI->>API: POST /api/auth/login
    API->>DB: Fetch user by email
    DB-->>API: User record + hash
    API->>API: Verify password hash
    API-->>UI: JWT Token (access + refresh)
    UI-->>User: Redirected to dashboard
```

---

## Permission Check Flow (Sequence Diagram)

> Every time a user tries to do something (view a report, approve a bill, etc.), the system checks their permissions first.

```mermaid
sequenceDiagram
    actor U as 👤 User
    participant UI as Web App
    participant API as System API
    participant Auth as Auth Middleware

    U->>UI: Click "Approve Purchase Order"
    UI->>API: PUT /api/purchases/orders/123/approve
    API->>Auth: Check JWT token
    Auth->>Auth: Decode token → load roles + permissions
    alt Has permission "purchases.orders.approve"
        Auth-->>API: ✅ Allowed
        API-->>UI: Order approved
        UI-->>U: "Purchase Order approved!"
    else Missing permission
        Auth-->>API: ❌ Forbidden
        API-->>UI: 403 Forbidden
        UI-->>U: "You don't have permission to do this."
    end
```

---

## User Journey Map

> A journey map shows the steps a real person takes, from first opening the app to completing their goal.

```mermaid
journey
    title New Employee Onboarding Journey
    section HR Sets Up Account
      HR opens Admin panel          : 5 : HR Manager
      HR fills in name & email      : 5 : HR Manager
      HR assigns Role (e.g. Sales)  : 4 : HR Manager
      HR saves — invite email sent  : 5 : HR Manager
    section Employee First Login
      Employee opens email link     : 5 : Employee
      Employee sets password        : 4 : Employee
      Employee logs in              : 5 : Employee
      Employee sees their dashboard : 5 : Employee
    section Daily Use
      Employee logs in each day     : 5 : Employee
      Employee views allowed pages  : 5 : Employee
      Employee tries restricted page: 2 : Employee
      System shows "No Access" msg  : 3 : Employee
```

---

## Workflow: How Roles & Permissions Are Assigned

```mermaid
flowchart TD
    A([👤 Admin logs in]) --> B[Open User Management]
    B --> C[Create new user OR select existing user]
    C --> D[Assign one or more Roles\ne.g. Sales Rep, Accountant]
    D --> E{Need extra permissions\nbeyond the Role?}
    E -- Yes --> F[Add individual Permission overrides]
    E -- No --> G[Save user settings]
    F --> G
    G --> H([📧 User receives invite email])
    H --> I([User sets password & logs in])
    I --> J{Does user have\nrequired permission?}
    J -- Yes --> K([✅ Access granted])
    J -- No --> L([🚫 Access denied — contact Admin])

    style K fill:#22c55e,color:#fff
    style L fill:#ef4444,color:#fff
```

---

## Common Roles Overview

| Role | What they can do |
|------|-----------------|
| **Super Admin** | Full access to everything — manage users, settings, all modules |
| **Accountant** | Finance, journal entries, reports — no sales/purchase approval |
| **Sales Rep** | Create quotations and sales orders, view customers |
| **Purchasing Officer** | Create and send purchase orders, receive goods |
| **Warehouse Staff** | Update stock, manage inventory transactions |
| **Manager / Approver** | Approve orders and bills, view reports |
| **View Only** | Read-only access — cannot create or change anything |

---

## Key Concepts (Plain English)

| Term | Meaning |
|------|---------|
| **Role** | A group of permissions bundled together (like a job title) |
| **Permission** | One specific action allowed (e.g. "can approve purchase orders") |
| **JWT Token** | A secure digital pass the system gives after login — proves who you are |
| **Password Hash** | Your password is never stored directly — only a scrambled version |
| **Refresh Token** | Lets you stay logged in without re-entering your password every hour |
