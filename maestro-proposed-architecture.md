# Frontend Architecture – March 2026 Delivery

## Scope

This document defines the frontend architecture and structural decisions required to deliver the **Maestro React rewrite** by **March 2026**.

### In Scope
- User-facing application
- Manager-facing functionality
- Shared UI, theming, and GraphQL client setup
- Structure designed for future extraction

### Explicitly Out of Scope (Post-March)
- Admin application
- Monorepo tooling (Turbo, Biome, workspaces)
- Package extraction (`@mission/ui`, `@mission/forms`, etc.)
- Storybook and advanced design tooling

---

## Context

The Maestro frontend is being rewritten in **React** with a fixed delivery deadline of **March 2026**.

### Long-term Vision
The platform is expected to evolve into:
- Multiple frontend applications (Main, Manager, Admin)
- Shared frontend packages (UI, Theme, GraphQL, Forms)
- A frontend-only monorepo

Introducing this complexity **before March** would significantly increase delivery risk without providing immediate user value.

### Architectural Priorities
- Delivery speed
- Low cognitive overhead
- Clear future migration paths
- Strong architectural boundaries without premature abstraction

---

## Key Architectural Decision

### Decision
Deliver Maestro as a **single React application** for March 2026.

- User and Manager functionality live in the same application
- Manager routes are gated via role-based routing
- Admin functionality is excluded from the March scope

### Rationale
- Avoids duplication of routing, auth, and data-fetching logic
- Simplifies iteration on shared flows (auth, profile, competitions, transfers)
- Reduces build, deployment, and operational complexity
- Preserves the option to split into multiple apps later with minimal refactor

---

## High-Level Application Structure

```text
src/
  app/
    providers/
    router/
    layout/
  theme/
    tokens.ts
    ThemeProvider.tsx
    globals.css
  ui/
    Button/
    Input/
    Modal/
    Card/
    Badge/
    index.ts
  features/
    auth/
    profile/
    competitions/
    fixtures/
    transfer-market/
    contracts/
    manager/
  graphql/
    generated/
    client.ts
  lib/
    auth/
    api/
    format/
````

---

## Feature-First Design

### Feature Boundaries

Each domain feature is isolated within its own folder:

```text
features/transfer-market/
  api/
  components/
  hooks/
  routes/
  types.ts
```

### Rules

* Features must **not** import from other features
* Features may import from:

  * `ui/*`
  * `theme/*`
  * `graphql/*`
  * `lib/*`

### Benefits

* Features remain self-contained
* Manager features can later be moved into a separate app
* Shared logic remains reusable without refactoring

---

## Manager Area Design

### Routing

Manager functionality is exposed via a dedicated route namespace:

```text
/manager
/manager/transfers
/manager/contracts
/manager/teams
```

### Access Control

* Centralised `ProtectedRoute` / `RoleRoute`
* Manager routes live under `features/manager/*`

### Constraint

Manager features:

* Must not assume they are running in a separate app
* Must rely only on shared UI, theme, and GraphQL layers

This guarantees **extractability later**.

---

## UI & Component Strategy

### Decision

Do **not** create a standalone component library before March.

### Approach

* Use Base UI primitives internally
* Wrap all primitives in local UI components
* Application code imports **only** from `ui/*`
* Use ShadCN **selectively** (e.g. data tables, complex combobox/autocomplete, date picker)

### Example Structure

```text
ui/Button/Button.tsx
ui/Input/TextField.tsx
ui/Modal/Modal.tsx
```

### Rules

* Feature code never imports Base UI or ShadCN directly
* All styling uses theme tokens
* No hardcoded colours, spacing, or values

### Rationale

* Maintains a consistent UI API
* Allows vendor libraries to change without feature refactors
* Enables clean extraction to `@mission/ui` post-launch

---

## Theme Strategy (Non-Negotiable)

### Design Tokens

Theme tokens are the foundation of the frontend and must be **stable from day one**.

```text
theme/
  tokens.ts
  ThemeProvider.tsx
```

### Tokens Define

* Colours
* Spacing
* Typography
* Radii
* Shadows

### Rules

* Components consume tokens **only**
* No raw values in components
* CSS variables used for runtime theming

This is the **primary enabler** for future app and package reuse.

---

## Tooling (March Scope)

### Included

* Vite
* React + TypeScript
* TanStack Query v5
* GraphQL Code Generator
* React Hook Form + Zod
* Tailwind (token-driven)
* ESLint + Prettier

### Deferred

* TurboRepo
* Biome
* PNPM workspaces
* Storybook

Tooling will be introduced **only when multi-app scale exists**.

---

## Post-March Migration Path

When scale justifies it, the architecture supports migration to:

```text
apps/
  web/
  manager/
  admin/
packages/
  ui/
  theme/
  graphql/
  forms/
```

### Migration Steps

1. Move `features/manager` into `apps/manager`
2. Extract `ui`, `theme`, and `graphql` into packages
3. Introduce workspaces and Turbo

➡️ **No rewrites required**

---

## Summary of Decisions

| Area                   | Decision           |
| ---------------------- | ------------------ |
| Number of apps (March) | Single app         |
| Manager separation     | Role-based routing |
| Admin app              | Out of scope       |
| Component library      | Deferred           |
| Theme tokens           | Mandatory          |
| Monorepo tooling       | Deferred           |
| Feature structure      | Feature-first      |

---

## Conclusion

This architecture maximises the likelihood of delivering **Maestro by March 2026** while preserving a clean, low-risk path to future scale.

It intentionally favours:

* Simplicity over abstraction
* Delivery over optimisation
* Proven boundaries over premature modularisation

This document represents the **agreed frontend architecture** for March delivery.
