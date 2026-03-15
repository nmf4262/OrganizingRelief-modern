# Block 4: Frontend SPA Plan

## Goal

Define the `apps/web` target as a React + TypeScript SPA inside the monorepo so implementation can proceed with a fixed route structure, state model, API integration pattern, and map replacement strategy.

## Scope and Core Decisions

- app location: `apps/web`
- runtime/build tool: Vite
- framework: React + TypeScript
- routing: TanStack Router
- server state: TanStack Query
- forms: React Hook Form
- validation: Zod
- styling: Tailwind CSS
- component primitives: shadcn/ui
- API contract sharing: `packages/shared`
- rendering model: SPA only, no server-rendered HTML

The frontend consumes JSON APIs from `apps/api` only. It does not embed backend templates, TurboGears page logic, or Kajiki/XHTML rendering.

## Alignment With Blocks 1 to 3

- Block 1 identified the real user surfaces that must survive migration: auth, citizen/provider call flows, municipality views, hub management, chat, and map/search.
- Block 2 fixed the monorepo layout and made `apps/web` a standalone frontend app in the same repo.
- Block 3 fixed the backend API and auth model the SPA will target.

This plan maps the legacy pages into a client-routed SPA without carrying over the legacy session-driven page coupling.

## Target Frontend Layout

```text
apps/web/
  src/
    app/
      router.tsx
      providers.tsx
      query-client.ts
    routes/
      __root.tsx
      index.tsx
      login.tsx
      register.tsx
      app.tsx
      app.dashboard.tsx
      app.calls.index.tsx
      app.calls.$callId.tsx
      app.hubs.index.tsx
      app.hubs.new.tsx
      app.hubs.$hubId.tsx
      app.municipalities.index.tsx
      app.municipalities.$name.overview.tsx
      app.chats.global.tsx
      app.chats.municipality.tsx
      app.map.tsx
    features/
      auth/
      calls/
      responses/
      hubs/
      municipalities/
      chats/
      map/
      shell/
    components/
      ui/
      layout/
      data-display/
      forms/
      map/
    lib/
      api/
        client.ts
        auth.ts
        calls.ts
        hubs.ts
        municipalities.ts
        chats.ts
        map.ts
      auth.ts
      env.ts
      utils.ts
      format.ts
    styles/
      globals.css
  public/
```

Route files should remain thin. Feature modules own route loaders, query option factories, forms, tables, and view-specific composition.

## Legacy Page to SPA Mapping

| Legacy page | New route/view |
| --- | --- |
| `homePage.xhtml` | `/` landing page |
| `login.xhtml` | `/login` |
| `citizenSignUpPage.xhtml` | `/register?role=citizen` |
| `providerSignUpPage.xhtml` | `/register?role=provider` |
| `citizenHome.xhtml` | `/app/dashboard` and `/app/calls` |
| `providerHome.xhtml` | `/app/dashboard` and `/app/calls` with provider filters |
| `citCallResponsesPage.xhtml` | `/app/calls/$callId` |
| `callRespondPage.xhtml` | `/app/calls/$callId` response panel |
| `hubPage.xhtml` | `/app/hubs` and `/app/hubs/$hubId` |
| `municipalityCallsPage.xhtml` | `/app/municipalities/$name/overview` |
| `municipalityHubsPage.xhtml` | `/app/municipalities/$name/overview` with citizen-focused tab/section |
| `chatPage.xhtml` | `/app/chats/global` and `/app/chats/municipality?name=...` |
| `vulnerabilityMap.xhtml` | `/app/map` |

The SPA should collapse duplicated citizen/provider dashboard pages into role-aware route shells and shared screen components where behavior is genuinely the same.

## Route Structure

## Public Routes

### `/`

Purpose:

- landing page
- explain the app
- route users to login or role-specific registration

Notes:

- this replaces the legacy static home page
- keep it lightweight and mobile-first

### `/login`

Purpose:

- email/password login

Needs:

- form validation with Zod
- mutation to `POST /api/v1/auth/login`
- redirect to `/app/dashboard` on success

### `/register`

Purpose:

- citizen/provider registration

Needs:

- segmented role selection
- conditionally rendered provider fields for organization verification
- mutation to `POST /api/v1/auth/register`

## Authenticated App Shell

### `/app`

Purpose:

- protected route boundary
- shared app frame with navigation, auth bootstrap, role-aware menus, and logout action

Route loader behavior:

- call `GET /api/v1/auth/me`
- redirect unauthenticated users to `/login`
- expose current user role to child routes

### `/app/dashboard`

Purpose:

- role-aware summary screen after login

Citizen view:

- submit-a-call CTA
- recent own calls
- municipality/map entry point

Provider view:

- active call queue summary
- municipality overview shortcuts
- chat and hub shortcuts

Municipality/admin view:

- municipality overview shortcuts
- system summary cards if needed

## Calls Area

### `/app/calls`

Purpose:

- list and filter calls

Citizen behavior:

- own calls only
- compact list/table
- CTA to create new call

Provider behavior:

- all visible calls with status and municipality filters
- links to call detail and response actions

UI shape:

- table on desktop
- stacked cards on mobile

### `/app/calls/new`

Purpose:

- dedicated call submission route

Reason to split from dashboard:

- the legacy app embeds the form directly in the dashboard, but a dedicated SPA route gives cleaner mobile UX, direct linking, and simpler validation state

Form fields:

- municipality
- description
- location text
- urgency

### `/app/calls/$callId`

Purpose:

- single call detail
- response history
- provider response action if authorized

Citizen view:

- call details
- status timeline
- provider responses

Provider view:

- same detail plus response composer
- transition actions driven by allowed statuses from API/state

## Hubs Area

### `/app/hubs`

Purpose:

- provider-facing hub overview
- list or single owned hub in parity mode

Behavior:

- if release 1 keeps one hub per provider, this route can show the current hub and CTA to create/update
- admin users can see broader lists if needed later

### `/app/hubs/new`

Purpose:

- create provider hub

### `/app/hubs/$hubId`

Purpose:

- edit/delete owned hub

The legacy `hubPage.xhtml` combines display and editing. The SPA should keep a summary panel and an edit form on the same screen or as tabs, but the data flow should remain explicit and mutation-driven.

## Municipalities Area

### `/app/municipalities`

Purpose:

- searchable municipality index
- quick links to municipality overview pages

### `/app/municipalities/$name/overview`

Purpose:

- municipality summary screen that replaces both legacy municipality calls and municipality hubs pages

Sections:

- urgency summary
- open calls by status
- active hubs
- relevant chat preview or entry point
- map shortcut

Role handling:

- citizens primarily care about hubs and municipality conditions
- providers care about open calls, municipality chat, and hubs
- route can show role-aware tabs while sharing one data loader

## Chat Area

### `/app/chats/global`

Purpose:

- global provider chat feed

### `/app/chats/municipality`

Purpose:

- municipality chat feed driven by explicit municipality selection

Preferred URL shape:

- `/app/chats/municipality?name=Arecibo`

Alternative:

- `/app/chats/municipalities/$name`

Either is acceptable. The key requirement is that municipality scope is encoded in the URL, not hidden in session state.

## Map Area

### `/app/map`

Purpose:

- map of municipality urgency plus hub overlays
- municipality search and drill-in

Behavior:

- route reads `/api/v1/map/overview`
- clicking a municipality routes to `/app/municipalities/$name/overview`
- search input routes to the same overview page

This replaces the legacy Google Maps page and its role-branching redirect logic.

## Navigation Model

Use one protected shell with role-aware navigation:

- `Dashboard`
- `Calls`
- `Municipalities`
- `Map`
- `Hubs` for provider roles
- `Global Chat` for provider roles
- `Municipality Chat` for provider roles
- `Logout`

Do not preserve the legacy pattern where some pages are reachable only through controller redirects or mutable session values.

## State and Data Patterns

## Server State: TanStack Query

Use TanStack Query for all API-backed data.

Patterns:

- route loaders seed query cache for critical pages
- feature modules export query option factories
- mutations invalidate or optimistically update affected queries
- avoid duplicating API data in local component state

Primary query groups:

- `auth.me`
- `calls.list(filters)`
- `calls.detail(callId)`
- `hubs.list(filters)` and `hubs.detail(hubId)`
- `municipalities.list`
- `municipalities.overview(name)`
- `chats.global`
- `chats.municipality(name)`
- `map.overview`

## Client State

Keep client state minimal and local:

- open/closed drawers
- selected tabs
- filters not yet committed to URL
- map hover/selection state

If state affects refreshability or shareable navigation, put it in the URL through TanStack Router search params.

Examples:

- current municipality filter
- status filter
- pagination
- selected municipality chat scope

## Form Handling

Use React Hook Form + Zod for:

- login
- registration
- call submission
- response submission
- hub create/update
- chat post composer

Patterns:

- schema-driven validation
- show field errors inline
- disable submit during pending mutations
- display mutation-level errors in a shared alert component

## API Client Pattern

Create a typed fetch wrapper in `src/lib/api/client.ts`.

Requirements:

- include credentials on requests for cookie auth
- normalize backend error payloads
- return typed DTOs from `packages/shared` when shared contracts exist
- handle `401` by invalidating `auth.me` and redirecting through router logic, not ad hoc per screen

Avoid embedding fetch calls directly inside UI components beyond very small prototypes.

## Shared Contracts

`packages/shared` should hold only frontend-consumable API contracts:

- enums such as `UserRole`, `CallStatus`, `UrgencyLevel`, `HubCapacityStatus`
- request/response DTO types
- optional Zod schemas if shared generation is adopted

Do not move frontend business logic or React code into `packages/shared`.

## Screen Composition

## Auth and Session Shell

Create reusable app-frame components:

- `AppShell`
- `AppSidebar` or `TopNav`
- `AuthGate`
- `RoleNav`
- `PageHeader`
- `EmptyState`
- `ErrorState`

This replaces the repeated fixed-header layout duplicated across the XHTML pages.

## Calls UI

Shared primitives:

- `CallForm`
- `CallTable`
- `CallCard`
- `CallStatusBadge`
- `UrgencyBadge`
- `CallTimeline`
- `ResponseComposer`
- `ResponseList`

Behavior notes:

- desktop-first tables are fine for provider lists
- mobile cards are required for call details and lists
- status actions should be shown as explicit buttons or select controls only when allowed by role and current status

## Hubs UI

Shared primitives:

- `HubForm`
- `HubSummaryCard`
- `CapacityBadge`
- `HubTable`

The legacy hub page is form-heavy and text-dense. The SPA should separate "current hub summary" from "edit form" and use clear capacity badges rather than raw numeric values.

## Municipality Overview UI

Shared primitives:

- `MunicipalityHeader`
- `UrgencyMeter`
- `MunicipalityStatCards`
- `MunicipalityCallsTable`
- `MunicipalityHubsTable`
- `MunicipalityChatPreview`

This screen is the main place to replace legacy page duplication with one aggregated overview.

## Chat UI

Shared primitives:

- `ChatLayout`
- `ChatMessageList`
- `ChatMessageItem`
- `ChatComposer`
- `MunicipalitySelector`

Requirements:

- explicit municipality selection control for municipality chat
- message ordering clearly defined and consistent
- auto-scroll behavior should be intentional, not disruptive

Do not carry over the legacy behavior where municipality chat silently depends on `session['municipality']`.

## Map UI and Replacement Strategy

## Map Library Choice

Prefer MapLibre GL first, Leaflet second.

Recommendation:

- use MapLibre GL if vector tiles and richer interaction are desired
- use Leaflet if the team wants the simplest release-1 integration and can accept more limited styling

Preferred default for this project: MapLibre GL.

Reasoning:

- it is a clean replacement for the legacy Google Maps embed
- it avoids hardcoded vendor API keys in source
- it supports a richer municipality overlay if the team later adds better geospatial assets

## Map Data Model

The frontend should not hardcode municipality urgency into the DOM.

Inputs:

- GeoJSON for municipalities from static app assets or API
- `/api/v1/map/overview` for urgency and hub overlay data

Rendering layers:

- municipality fill layer colored by urgency
- municipality hover/selection outline
- hub markers or clustered markers
- optional legend panel and info drawer

## Map Interactions

Required interactions:

- search municipality by name
- hover or click municipality to show urgency summary
- click municipality to navigate to `/app/municipalities/$name/overview`
- toggle hubs overlay

Optional interactions:

- fit-to-municipality on selection
- filter hubs by capacity state

## Map Migration Strategy

Release 1 map replacement should avoid overreaching:

- replace Google Maps with MapLibre or Leaflet
- keep the same high-value outcome: see municipalities, urgency, and hubs
- remove the hardcoded Google Maps key entirely
- keep search simple and route-driven

If precise hub coordinates do not exist yet:

- use municipality-level overlays immediately
- show hub list/details in side panels
- add geocoding or coordinates later

## Styling Direction

The legacy pages use repeated blue headers, Bootstrap tables, and page-local CSS. The SPA should keep the sense of urgency and public-service clarity, but with a cleaner and more deliberate system.

Suggested visual direction:

- deep navy base
- warm relief accent for urgent states
- calm neutral surfaces for dense tables and forms
- clear type scale with one expressive heading face and one readable UI face

Tailwind guidance:

- define CSS variables for semantic colors
- extend spacing, radius, and shadow tokens once
- avoid one-off per-route styling

shadcn/ui usage:

- forms
- dialogs
- dropdowns
- tables
- toasts
- tabs
- sheet/drawer for mobile navigation

## Responsive Rules

Release 1 must work on desktop and mobile.

Minimum expectations:

- app shell collapses cleanly on small screens
- call tables degrade into cards or horizontally scroll within clear boundaries
- map page remains usable on touch screens
- chat composer remains anchored and accessible on mobile

Do not reproduce the legacy fixed-header + large absolute layout patterns that assume a desktop viewport.

## Error, Empty, and Loading States

Every major route should define:

- loading skeleton
- empty state
- error state with retry

Critical examples:

- no calls yet
- no hub created yet
- no municipality chat messages yet
- map data unavailable

This is an area where the SPA should materially improve on the legacy template behavior.

## Route Guards and Permissions

TanStack Router route guards should rely on `auth.me`.

Guard rules:

- `/app/**` requires authentication
- provider-only routes or route actions guard hubs, global chat, municipality chat posting, and provider response actions
- citizen-only route affordances guard call creation if parity mode keeps provider call creation disabled

The UI may hide unavailable actions, but backend permission checks remain authoritative.

## Data Freshness and Mutation Strategy

Recommended mutation behavior:

- login/register: refetch `auth.me`, redirect to dashboard
- create call: invalidate `calls.list`, `municipalities.overview`, and `map.overview`
- create response: invalidate `calls.detail`, `calls.list`, `municipalities.overview`, and `map.overview`
- hub CRUD: invalidate `hubs.*`, `municipalities.overview`, and `map.overview`
- chat post: append or invalidate corresponding chat feed

Prefer optimistic updates only where the failure path is simple and obvious, such as chat posting. For call transitions and hub edits, correctness is more important than aggressive optimism.

## Testing Targets Implied By This Frontend Plan

Block 6 should cover at least:

- auth form validation and guarded redirects
- call form validation and submission
- status-driven response UI states
- hub create/edit/delete flows
- municipality overview rendering
- global and municipality chat posting
- map rendering and municipality drill-in

## Migration Plan for the Frontend

Build the SPA by feature slice, matching the overall modernization order:

1. auth shell and protected routing
2. citizen call submission and own-call history
3. provider response workflow and call detail
4. hubs and municipality overview
5. map and municipality search
6. global and municipality chat

This keeps the frontend aligned with the backend and import strategy without building disconnected screens first.

## Definition of Done for Block 4

Block 4 is complete when implementation can start against the following fixed assumptions:

- `apps/web` is a React + TypeScript + Vite SPA
- TanStack Router, TanStack Query, React Hook Form, Zod, Tailwind CSS, and shadcn/ui are the standard stack
- auth, calls, responses, hubs, municipalities, chat, and map are represented as explicit client routes
- URL state replaces legacy hidden session state for municipality selection and filters
- the frontend consumes JSON API contracts only
- Google Maps and server-rendered XHTML are not carried into the target system
