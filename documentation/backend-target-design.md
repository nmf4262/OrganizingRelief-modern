# Block 3: Backend Target Design

## Goal

Define the FastAPI backend target for the single-repo modernization so implementation can proceed without re-deciding core architecture, schema boundaries, auth behavior, or API semantics.

## Scope and Core Decisions

- Runtime: Python 3.12
- Framework: FastAPI
- ORM: SQLAlchemy 2.0 ORM with synchronous sessions in the first release
- Database: PostgreSQL
- Migrations: Alembic only
- API style: JSON-only REST under `/api/v1`
- Auth style: secure cookie-backed session auth with hashed opaque session tokens
- Business logic placement: service layer, not route handlers and not ORM models

This backend replaces the TurboGears controller-centric app. Legacy behavior remains the parity reference, but the new backend fixes known security and maintainability issues:

- no plaintext passwords
- no implicit role logic via `orgName == 'None'`
- no import-time schema creation
- no controller-level urgency or transition logic
- no mutable session state to decide municipality chat scope

## Alignment With Blocks 1 and 2

- Block 1 identified the core legacy behaviors: call submission, provider response workflow, municipality urgency, one-hub-per-provider behavior, and both global and municipality chat feeds.
- Block 2 fixed the monorepo shape: `apps/api` contains the backend, Alembic lives with the API app, and root tooling orchestrates Docker/dev/test workflows.
- This block keeps parity where behavior is meaningful and intentionally changes unsafe legacy behavior where required.

## Target Backend Layout

```text
apps/api/
  app/
    api/
      deps.py
      errors.py
      router.py
      v1/
        auth.py
        calls.py
        chats.py
        hubs.py
        map.py
        municipalities.py
    core/
      config.py
      security.py
      logging.py
    db/
      base.py
      models/
        user.py
        organization.py
        call.py
        call_response.py
        hub.py
        municipality_urgency.py
        chat.py
        auth_session.py
      session.py
    schemas/
      auth.py
      call.py
      call_response.py
      hub.py
      municipality.py
      chat.py
      map.py
      common.py
    services/
      auth_service.py
      call_service.py
      call_response_service.py
      urgency_service.py
      hub_service.py
      municipality_service.py
      chat_service.py
      map_service.py
    repositories/
      users.py
      organizations.py
      calls.py
      call_responses.py
      hubs.py
      chats.py
      municipalities.py
      auth_sessions.py
    main.py
  alembic/
  tests/
```

Repository classes are optional if service functions remain small, but business rules must still live in `services/`. Route handlers should do request parsing, auth dependency wiring, and response shaping only.

## Domain Model

## Roles

Use explicit roles instead of inferring user type from organization name.

- `citizen`: can register, login, create calls, view own calls, and view map or municipality read surfaces intended for citizens
- `provider`: can register against an approved organization, login, view calls, submit responses, manage hubs, and post chats
- `municipality_admin`: reserved for municipality operations and overview access where stricter write controls are needed
- `admin`: operational superuser for support, seed data, and future moderation tasks

Initial migration mapping:

- legacy user with `orgName == 'None'` -> `citizen`
- legacy user with any real `orgName` -> `provider`
- `municipality_admin` and `admin` are new roles, not inferred from legacy rows

## Tables

### `users`

Purpose: identity, login, role, organization membership, and account state.

Columns:

- `id` UUID PK
- `email` CITEXT or lowercased `VARCHAR`, unique, indexed
- `name` `VARCHAR`
- `password_hash` `VARCHAR`
- `role` enum `user_role`
- `organization_id` UUID nullable FK to `organizations.id`
- `municipality_scope` `VARCHAR` nullable
- `is_active` boolean default true
- `created_at` timestamptz
- `updated_at` timestamptz

Rules:

- email is the human login identifier but not the primary key
- `organization_id` is required for `provider`
- `organization_id` must be null for `citizen` unless future requirements change
- `municipality_scope` is optional and only relevant for municipality staff roles

### `organizations`

Purpose: provider organization registry, replacing the legacy `Orgs` table with stable IDs.

Columns:

- `id` UUID PK
- `name` `VARCHAR`, unique
- `verification_pin_hash` `VARCHAR`
- `is_active` boolean default true
- `created_at` timestamptz
- `updated_at` timestamptz

Rules:

- preserve the legacy org-PIN onboarding concept
- hash stored verification secrets rather than keeping plaintext PIN values when feasible
- provider registration validates organization existence and shared secret before attaching the user

### `calls`

Purpose: core emergency request record.

Columns:

- `id` UUID PK
- `created_by_user_id` UUID FK to `users.id`, indexed
- `municipality` `VARCHAR`, indexed
- `description` `TEXT`
- `location_text` `TEXT`
- `reported_urgency` enum `urgency_level`
- `status` enum `call_status`, indexed
- `current_assigned_provider_id` UUID nullable FK to `users.id`
- `resolved_at` timestamptz nullable
- `created_at` timestamptz indexed
- `updated_at` timestamptz indexed

Rules:

- keep calls after resolution; do not delete resolved records as the legacy app effectively did
- `reported_urgency` preserves what the citizen submitted
- `status` is normalized and no longer free-text
- `current_assigned_provider_id` represents the most recent active provider owner if that concept remains useful in the UI

### `call_responses`

Purpose: provider response history and status transition record.

Columns:

- `id` UUID PK
- `call_id` UUID FK to `calls.id`, indexed
- `provider_user_id` UUID FK to `users.id`, indexed
- `message` `TEXT`
- `status_after_response` enum `call_status`
- `created_at` timestamptz indexed
- `updated_at` timestamptz

Rules:

- one row per provider response or transition event
- the `calls.status` value is the current projection; `call_responses` is the append-only history
- this replaces legacy `EmergencyCallsResponses`

### `hubs`

Purpose: provider-managed resource hub listings.

Columns:

- `id` UUID PK
- `provider_user_id` UUID FK to `users.id`, indexed, unique in first release
- `municipality` `VARCHAR`, indexed
- `street_address` `VARCHAR`
- `city` `VARCHAR`
- `postal_code` `VARCHAR`
- `aid_description` `TEXT`
- `capacity_status` enum `hub_capacity_status`
- `is_active` boolean default true
- `created_at` timestamptz indexed
- `updated_at` timestamptz indexed

Rules:

- preserve first-release parity of one hub per provider with a unique constraint on `provider_user_id`
- use soft delete via `is_active` if deletion should remain recoverable
- map legacy numeric capacity values onto a normalized enum

### `municipality_urgency`

Purpose: cached municipality urgency values for overview and map reads.

Columns:

- `municipality` `VARCHAR` PK
- `urgency_score` numeric(6, 3)
- `open_call_count` integer
- `last_recalculated_at` timestamptz
- `created_at` timestamptz
- `updated_at` timestamptz

Rules:

- keep this as a materialized data table owned by services, not as hand-edited business data
- recalculate whenever call or response changes affect urgency inputs
- preserve the legacy weighted formula initially, then refine only behind parity tests

### `global_chat_messages`

Purpose: provider/global operations chat.

Columns:

- `id` UUID PK
- `sender_user_id` UUID FK to `users.id`, indexed
- `message` `TEXT`
- `created_at` timestamptz indexed
- `updated_at` timestamptz

### `municipality_chat_messages`

Purpose: municipality-scoped chat feed.

Columns:

- `id` UUID PK
- `municipality` `VARCHAR`, indexed
- `sender_user_id` UUID FK to `users.id`, indexed
- `message` `TEXT`
- `created_at` timestamptz indexed
- `updated_at` timestamptz

Rules:

- municipality scope comes from the route path, not mutable session state
- index `(municipality, created_at)` for feed reads

### `auth_sessions`

Purpose: track active login sessions for browser clients.

Columns:

- `id` UUID PK
- `user_id` UUID FK to `users.id`, indexed
- `session_token_hash` `VARCHAR`, unique
- `expires_at` timestamptz indexed
- `last_seen_at` timestamptz
- `created_at` timestamptz
- `updated_at` timestamptz

Rules:

- send only the opaque raw token to the browser in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie
- store only a hash of the token server-side
- logout deletes the current row and clears the cookie

## Enums and Normalization

### `user_role`

- `citizen`
- `provider`
- `municipality_admin`
- `admin`

### `urgency_level`

- `low`
- `medium`
- `high`

Legacy mapping:

- `1` -> `low`
- `2` -> `medium`
- `3` -> `high`

The legacy "Medium" vs "Major" label inconsistency should be resolved now by using stable enum values and frontend display labels derived from shared contracts.

### `call_status`

- `submitted`
- `in_review`
- `accepted`
- `in_progress`
- `resolved`
- `cancelled`

Legacy mapping:

- `pending` or initial created state -> `submitted`
- provider acknowledgement -> `accepted` or `in_progress` depending on exact legacy wording validated in migration tests
- resolved flows -> `resolved`

The new backend should not use free-text statuses. Only enum values are valid.

### `hub_capacity_status`

- `under_capacity`
- `at_capacity`
- `over_capacity`

Legacy mapping:

- `1` -> `under_capacity`
- `2` -> `at_capacity`
- `3` -> `over_capacity`

## Timestamp Rules

Every mutable table gets:

- `created_at` set once on insert
- `updated_at` set on each mutation

Use timezone-aware timestamps in UTC. Application code and tests should treat them as UTC at rest and convert only in presentation layers.

## DB Constraints and Indexes

Required indexes from the modernization plan:

- unique index on `users.email`
- index on `calls.municipality`
- index on `municipality_chat_messages.municipality`
- timestamp indexes on read-heavy tables

Recommended additional indexes:

- `calls(status, municipality, created_at)`
- `call_responses(call_id, created_at)`
- `hubs(provider_user_id)`
- `hubs(municipality, is_active)`
- `global_chat_messages(created_at)`
- `municipality_chat_messages(municipality, created_at)`
- `auth_sessions(user_id, expires_at)`

Recommended constraints:

- check that `users.organization_id` presence matches role rules
- check that municipality values come from a canonical list or normalized reference table if that list is moved into the DB
- unique active hub per provider in release 1

## Municipality Normalization

The legacy system relies on free-text municipality names and also stores urgency records keyed by municipality string. The new backend should standardize this immediately.

Preferred approach:

- seed a `municipalities` reference table or an application-owned canonical list
- expose canonical municipality identifiers and display names
- store the canonical display name in release 1 if a full reference table is deferred
- normalize imported legacy names before insertion

Do not preserve the legacy behavior where a route-scoped municipality can drift from chat or overview state via session mutation.

## Auth Design

## Registration

### `POST /api/v1/auth/register`

Supports both citizen and provider registration through one endpoint.

Request shape:

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "plain-text-from-client",
  "role": "citizen",
  "organization_name": null,
  "organization_pin": null
}
```

Provider registration requires:

- `role = "provider"`
- valid `organization_name`
- valid organization shared secret or PIN

Behavior:

- normalize email
- reject duplicate email
- hash password with Argon2id or bcrypt via `pwdlib`/`passlib`
- create `users` row
- optionally create login session immediately after successful registration

### `POST /api/v1/auth/login`

Request:

```json
{
  "email": "jane@example.com",
  "password": "plain-text-from-client"
}
```

Behavior:

- normalize email
- verify password hash
- reject inactive users
- create `auth_sessions` row
- set secure session cookie
- return authenticated user payload

### `POST /api/v1/auth/logout`

Behavior:

- requires authenticated session
- delete current `auth_sessions` row
- clear cookie
- return `204 No Content`

### `GET /api/v1/auth/me`

Behavior:

- requires authenticated session
- returns current user identity, role, org summary, and scoped permissions needed by the SPA shell

Response shape:

```json
{
  "id": "uuid",
  "email": "jane@example.com",
  "name": "Jane Doe",
  "role": "provider",
  "organization": {
    "id": "uuid",
    "name": "Mutual Aid Org"
  }
}
```

## Authorization Rules

Base policy:

- all write endpoints require authentication
- citizen-only routes/actions are enforced server-side
- provider-only routes/actions are enforced server-side
- municipality overview reads can be allowed to `provider`, `municipality_admin`, and `admin` unless product decisions tighten that later
- `admin` bypasses normal role checks, but not data validation

Examples:

- only `citizen` can create a call in parity mode
- only `provider` and above can create responses
- only the owning provider or `admin` can update or delete a hub
- only authenticated provider-side roles can post to chat

## Service Boundaries

## `AuthService`

Owns:

- register citizen/provider users
- login and password verification
- session creation, rotation, and logout
- current-user lookup from cookie token

Must not own:

- call submission logic
- organization admin CRUD beyond lookup/verification

## `CallService`

Owns:

- create call
- fetch call list with filters
- fetch single call detail
- patch allowed call fields
- coordinate urgency recomputation triggers

Patch semantics:

- citizens can only view their own calls
- providers can view all relevant calls
- direct call patching is limited; status changes should usually flow through `CallResponseService`

## `CallResponseService`

Owns:

- add provider response
- validate status transitions
- update call projection fields after a response
- stamp resolution timestamps when transitions reach terminal states

Transition rules in first release:

- `submitted` -> `accepted`, `in_progress`, `cancelled`
- `accepted` -> `in_progress`, `cancelled`
- `in_progress` -> `resolved`, `cancelled`
- `resolved` and `cancelled` are terminal

If legacy parity testing proves a different accepted-state model is needed, update the transition matrix in one place here, not across route handlers.

## `UrgencyService`

Owns:

- municipality urgency recalculation
- weighted formula implementation
- backfill and full recompute jobs

Initial formula should preserve legacy behavior:

```text
urgency_score =
  0.6 * min(open_call_count / max_calls, 1.0)
  + 0.2 * average_reported_urgency_weight
  + 0.2 * status_pressure_weight
```

Where:

- `max_calls = 10`
- the weights originate from the legacy app and should be kept until parity tests say otherwise

Implementation note:

- keep formula code pure and unit-testable
- `status_pressure_weight` should be explicitly derived from open call states rather than hidden in controller branches

## `HubService`

Owns:

- create/update/delete hub
- enforce one-hub-per-provider in release 1
- normalize capacity enum
- municipality and map-facing hub reads

## `MunicipalityService`

Owns:

- municipality list endpoint
- municipality overview query assembly
- aggregated read model for calls, urgency, and hubs by municipality

## `ChatService`

Owns:

- global chat read/post
- municipality chat read/post
- ordering, sender expansion, and write validation

It replaces the legacy session-driven chat municipality selection with route-scoped operations.

## `MapService`

Owns:

- map overview payload assembly
- municipality urgency plus hub overlays
- any GeoJSON enrichment required by the SPA

Do not embed third-party JavaScript keys in backend-generated HTML. The backend only returns JSON payloads.

## API Surface

## `POST /api/v1/auth/register`

- Creates citizen or provider user
- Returns `201 Created`
- Returns authenticated user payload and sets cookie if auto-login is enabled

## `POST /api/v1/auth/login`

- Authenticates user
- Returns `200 OK`
- Sets session cookie

## `POST /api/v1/auth/logout`

- Invalidates current session
- Returns `204 No Content`

## `GET /api/v1/auth/me`

- Returns current authenticated user

## `GET /api/v1/calls`

Query support:

- `municipality`
- `status`
- `created_by_me`
- `page`
- `page_size`

Behavior:

- citizen sees only own calls
- provider and higher roles can filter broader call lists

## `POST /api/v1/calls`

Request:

```json
{
  "municipality": "Arecibo",
  "description": "Need medical supplies",
  "location_text": "Sector 3 near the school",
  "reported_urgency": "high"
}
```

Behavior:

- parity default: citizen-only
- creates call with `status = "submitted"`
- triggers municipality urgency recompute

## `GET /api/v1/calls/{id}`

Returns:

- call core fields
- response history
- creator summary
- assigned provider summary if present

## `PATCH /api/v1/calls/{id}`

Allowed uses in release 1:

- admin/provider metadata corrections if needed
- limited citizen edits only before provider engagement if product wants them

Do not make this endpoint the primary mechanism for provider response transitions; use the responses endpoint for that workflow.

## `POST /api/v1/calls/{id}/responses`

Request:

```json
{
  "message": "Dispatch team is en route",
  "status_after_response": "in_progress"
}
```

Behavior:

- provider-only in release 1
- validates transition against current call status
- writes response history row
- updates `calls.status`
- triggers municipality urgency recompute

## `GET /api/v1/hubs`

Supports:

- `municipality`
- `provider_user_id`
- `active_only=true`

## `POST /api/v1/hubs`

- provider-only
- creates or replaces the caller's single active hub in parity mode

## `PATCH /api/v1/hubs/{id}`

- owning provider or admin

## `DELETE /api/v1/hubs/{id}`

- owning provider or admin
- soft delete preferred

## `GET /api/v1/municipalities`

Returns:

- canonical municipality list
- optional urgency summary for lightweight pickers

## `GET /api/v1/municipalities/{name}/overview`

Returns:

- municipality identity
- urgency summary
- open call counts by status
- active hubs
- recent provider responses if needed for parity
- recent municipality chat preview if the web app needs it

## `GET /api/v1/chats/global`

- provider-side roles only
- newest-first or oldest-first is acceptable if consistent; the API contract must specify ordering explicitly

## `POST /api/v1/chats/global`

Request:

```json
{
  "message": "We have water and food available in San Juan."
}
```

## `GET /api/v1/chats/municipalities/{name}`

- provider-side roles only
- municipality is explicit in the route

## `POST /api/v1/chats/municipalities/{name}`

Request:

```json
{
  "message": "Supplies arriving within 30 minutes."
}
```

## `GET /api/v1/map/overview`

Returns a JSON payload optimized for the SPA map:

- municipality urgency values
- active hubs with coordinates if available or geocoding-ready address fields if not
- optional summary counts per municipality

If coordinates are not available in release 1, return address-based hub data and keep geocoding concerns in the web layer or a later ingestion step.

## Pydantic Schema Conventions

- Separate request and response schemas
- Use enum types in schemas, not free strings
- Include pagination envelope for list endpoints if list size can grow materially
- Use explicit public DTOs rather than returning ORM objects directly
- Shared API contracts that the frontend consumes can be generated or mirrored into `packages/shared`

## Error Model

Use consistent JSON errors:

```json
{
  "error": {
    "code": "invalid_transition",
    "message": "Call cannot move from resolved to in_progress."
  }
}
```

Common codes:

- `authentication_required`
- `invalid_credentials`
- `forbidden`
- `not_found`
- `validation_error`
- `invalid_transition`
- `conflict`

## Session and Dependency Wiring

FastAPI dependencies should provide:

- DB session per request
- current authenticated user
- role guard helpers such as `require_provider`
- pagination/filter parsing helpers for list endpoints

Do not stash mutable business context like municipality choice in session state. Every scoped read or write should declare its scope in the route, query params, or body.

## Migration and Alembic Rules

- remove all uses of `Base.metadata.create_all()` from runtime code
- create the initial schema only through Alembic revision files
- every schema change after bootstrapping goes through Alembic
- seed reference data through explicit scripts or migrations, not import side effects

Recommended initial Alembic revisions:

1. create enums and core identity tables
2. create calls and responses tables
3. create hubs and municipality urgency tables
4. create chat tables
5. seed canonical municipalities and baseline organizations

## Data Import Compatibility Rules

The future Block 5 import script should follow these mappings:

- `user_table.email` -> `users.email`
- `user_table.password` -> cannot become a production hash directly; imported users must either receive forced password reset state or demo-only migrated hashes
- `user_table.orgName` -> `role` plus `organization_id`
- `emergencyCalls_table` -> `calls`
- `EmergencyCallsResponses` -> `call_responses`
- `hubs_table` -> `hubs`
- `municipalityUrgency_table` -> `municipality_urgency`
- `chats_table` -> `global_chat_messages`
- `munchats_table` -> `municipality_chat_messages`

Resolved legacy calls that were deleted cannot be reconstructed unless another source exists. The new design intentionally preserves terminal records.

## Testing Targets Required By This Design

At the backend layer, Block 6 should require automated coverage for:

- password hashing and login failure paths
- role-based authorization
- organization verification at provider registration
- call status transition matrix
- urgency formula calculations
- municipality urgency recomputation triggers
- hub capacity enum mapping
- global and municipality chat permissions and ordering
- session creation and logout invalidation

## Implementation Defaults

- SQLAlchemy declarative models should share a common base with UUID PK helpers and timestamp mixins
- use sync SQLAlchemy sessions first; async can be revisited after parity
- keep side effects explicit inside services and transactions
- prefer small service methods with deterministic unit tests over "fat" model methods
- expose OpenAPI docs in non-production environments only as configured

## Deferred Items

These are intentionally not required for release 1:

- async SQLAlchemy
- WebSocket chat
- multi-hub-per-provider support
- background workers beyond simple in-process recompute hooks
- OAuth/SSO
- full GIS storage if the first release can operate on municipality names and addresses

## Definition of Done for Block 3

Block 3 is complete when implementation can start against the following fixed assumptions:

- FastAPI + SQLAlchemy 2.0 sync + Alembic + PostgreSQL
- explicit roles and hashed passwords
- cookie-backed authenticated sessions with logout support
- normalized enums for urgency, status, and hub capacity
- service-owned business rules for urgency, responses, hubs, municipality overview, and chat
- JSON API under `/api/v1` matching the routes listed in the modernization plan
