# Maestro – Feature & Component Scope

## March 2026 Delivery

### Status
**Scoped / Pending Final Approval**

---

## Objective

Define the **minimum viable feature set** required to deliver **Maestro by March 19**, while clearly identifying extended features that will follow shortly after or be gated behind premium plans.

### This scope:
- Groups work into cohesive **Epics**
- Avoids fragmentation and over-ticketing
- Protects the March deadline
- Supports phased rollout (**Free → Premium → Advanced**)

---

## EPIC 1 — Application & Platform Foundations

### Goal
Provide a stable, production-ready frontend platform.

### In Scope (Minimum – March)
- Frontend repository creation (Vite + React + TypeScript + ESLint)
- Routing (public / authenticated / manager)
- Auth bootstrapping & session handling
- GraphQL client wrapper + GraphQL Codegen
- Global error boundaries
- Fallback UI (error + empty states)
- Global loading patterns
- Environment configuration (dev / prod)
- Base layouts (public / app)

### Notes
- GraphQL, error handling, and loading are treated as **one cohesive platform concern**

---

## EPIC 2 — Theme, Design System & Theme Selector

### Goal
Deliver a premium, brand-consistent UI with controlled theming.

### In Scope (Minimum – March)

**Theme tokens**
- Colours (primary purple + accents)
- Typography (Inter)
- Spacing
- Radii
- Shadows

**Foundation**
- ThemeProvider using the theme tokens
- Responsive breakpoints (mobile / tablet / desktop)
- Theme Selector (initial set – 1 theme to start)
- Transition standards (sidebar, modal, drawer)

### Deferred
- User-created custom themes
- Marketplace themes

### Notes
- CSS handled via **Tailwind v4**
- Responsive breakpoints implemented via Tailwind (must be defined explicitly)

---

## EPIC 3 — Core UI Components, Forms & Hooks

### Goal
Enable all features to be built using consistent, reusable primitives.

### In Scope (Minimum – March)

#### UI Components
- Button / IconButton
- TextField / PasswordField
- Select / MultiSelect
- Checkbox / Radio
- Modal / Drawer
- Tabs
- Card
- Badge / Pill
- Tooltip
- Toast / Notification
- Loader / Skeleton
- Empty State
- Avatar

#### Data & Interaction Components
- Table (sorting, filtering, pagination)  
  → *Evaluate TanStack Table*
- Search input
- Filters (checkbox, range, text)
- Dropdown menus

#### Hooks & Utilities
- `useAuth`
- `useRole`
- `useMediaQuery`
- `usePagination`
- `useFilters`
- React Hook Form wrappers

### Rules
- Components consume **theme tokens only**
- Feature code imports **only from `ui/*`**
- Base UI / ShadCN allowed internally  
  → ShadCN only for complex cases; prefer Base UI

---

## EPIC 4 — Navigation, Layout & UX Framework

### Goal
Deliver the full mobile, tablet, and desktop navigation experience.

### In Scope (Minimum – March)
- Sidebar (open / closed states)
- Desktop sidebar (icons / expanded)
- Tablet behaviour
- Search entry points
- Notification indicators
- Avatar, tier pill, logout
- Role-based navigation visibility
- Basic transitions

---

## EPIC 5 — Authentication, Registration & Compliance

### Goal
Provide compliant user onboarding and access control.

### In Scope (Minimum – March)
- Login / Logout
- Updated registration flow:
  - Age verification (13+)
  - Country selection
  - Sanctions & geolocation blocking
  - Account details
- Email verification
- Auth error handling
- Redirect to premium plans after signup

---

## EPIC 6 — Home, Dashboard & Live Activity

### Goal
Primary user entry point and activity overview.

### In Scope (Minimum – March)
- Dashboard
- Calendar (2-week view)
- Live notification feed (basic)
- Updates / announcements
- Competition sign-up CTAs

---

## EPIC 7 — Team & Manager Operations

### Goal
Enable managers to operate and manage their club.

### In Scope (Minimum – March)

#### Team Area
- Team dashboard
- Squad (desktop table + mobile cards)
- Stats Lab (basic)
- Schedule
- Finances
- Club history

#### Stats Lab (MVP)
- Player data
- Match reports (basic)
- Team stats
- Leaderboards (basic)

#### Finances (MVP)
- Transfer budget
- Recent activity
- Cash injection (premium-linked)

### Extended / Premium (Post-March)
- Sponsorship deals
- Challenges / missions
- Advanced analytics
- Player suggestions (LLM)

---

## EPIC 8 — Transfer Market & Recruitment

### Goal
Deliver the core player market experience.

### Descoped (Post-March)
- Player Market (Buy / Sell / Shortlist)
- Filters (position, value, rating, nation, specialisations)
- Custom player cards
- Player overview modal
- Budget validation messaging
- Shortlisting
- Offers / activity view

---

## EPIC 9 — Contracts, Match Reports & Rankings

### Goal
Enable competitive participation and tracking.

### In Scope (Minimum – March)
- View incoming contracts
- Accept / decline contracts
- Match reports (basic)
- Rankings / leaderboards (basic)

---

## EPIC 10 — Competitions & Tournament Creator

### Goal
Enable organised competitive events.

### Descoped (Post-March)

**Competitions**
- Competitions dashboard
- Standings
- Fixtures
- Rankings

**Tournament Creator**
- Round robin
- Swiss format
- League
- Knockout
- Team signup
- Region / language
- Date & time
- Platform / crossplay
- Player requirements
- Entry fee / F2P (premium validation)
- Prize payout configuration

---

## EPIC 11 — Memberships, Billing & Premium Features

### Goal
Enable monetisation and premium experiences.

### In Scope (Minimum – March)
- Membership overview
- Plan management
- Light Stripe integration
- Upgrade flows
- Premium CTAs

### Extended
- Missions
- Rewards
- Advanced premium analytics

---

## EPIC 12 — Internationalisation & Compliance

### Goal
Support global users and regulatory requirements.

### In Scope (Minimum – March)
- Language support:
  - German
  - Ukrainian
  - French
  - Spanish
  - Italian
  - Portuguese
- Geolocation blocking
- UK sanctions compliance

---

## EPIC 13 — Ranked & Unranked Modes (Phase-Next)

### Goal
Structured competitive play beyond organised tournaments.

### Phase-Next (Post-March)
- Ranked / Unranked friendlies
- ELO system
- Availability scheduling
- Live leaderboards
- Match tracking via API

---

## Summary

### Minimum Required by March
- Platform foundations
- Theme + Theme Selector
- Core UI & forms
- Navigation
- Auth & compliance
- Team & manager operations
- Competitions
- Memberships & billing

### Explicitly Staged
- Internationalisation
- AI features
- OCR
- Ranked matchmaking
- Sponsorships & missions
- Advanced analytics
- Transfer market
- Tournament Creator
