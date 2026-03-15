# Block 5: Migration and Import Strategy

## Goal

Move from the legacy TurboGears app to the monorepo safely, with a repeatable path for schema migration, data import, parity checking, and feature-by-feature rollout.

## Scope and Core Decisions

- Treat `TurboGearsPractice` as the read-only behavioral reference until cutover.
- Build the new monorepo in parallel instead of modifying the legacy app in place.
- Import legacy data into the new PostgreSQL schema with a one-time staging/demo loader, not a live dual-write bridge.
- Migrate by feature slice so each shipped area includes backend models, API routes, frontend screens, and tests together.
- Build read paths before write paths where possible to validate the target schema and API shape against legacy data.

This block turns the target designs from Blocks 1 to 4 into an execution sequence that reduces parity risk and makes validation concrete.

## Alignment With Earlier Blocks

- Block 1 documented the legacy entities, status vocabulary, urgency behavior, and unsafe patterns that cannot simply be copied forward.
- Block 2 fixed the monorepo structure and one-command developer workflow.
- Block 3 defined the new FastAPI schema, service boundaries, and JSON API contracts.
- Block 4 defined the SPA routes and frontend integration pattern against those APIs.

The migration strategy preserves behavioral parity where required while intentionally changing the security model, schema quality, and deployment shape.

## Migration Principles

## Read-Only Legacy Reference

- Do not continue feature development in `TurboGearsPractice`.
- Use the legacy app only to inspect controller behavior, data outputs, and parity gaps.
- Freeze route behavior and schema assumptions in documentation before building the equivalent slice in the monorepo.

## Feature Slice Over Layer Slice

Do not build all backend layers first and all frontend layers second. Each migration slice should include:

- target DB tables and Alembic migration
- backend schemas, services, and routes
- frontend routes, forms, and queries
- test coverage for permissions, transitions, and parity-sensitive behavior

This reduces the risk of discovering data-model mistakes after too much code has already accumulated around them.

## Read Before Write

For parity-sensitive areas, expose read APIs early and validate outputs before enabling create/update flows.

Examples:

- list calls before enabling new call submission
- municipality overview before provider response mutations
- chat history reads before chat posting
- hub reads before hub CRUD writes

## Target Environments

### Local Development

- developers run the monorepo stack locally from one root command
- legacy app remains separate and optional for behavior comparison

### Staging or Demo Validation

- load imported legacy-derived data into the new schema
- run parity checks against the imported dataset
- use this environment for product review and acceptance walkthroughs

### Production Cutover

- production launch should start from the new monorepo schema and app stack only
- no production dependency on TurboGears runtime after cutover

## Legacy-to-New Data Import

## Import Use Cases

The import path is primarily for:

- staging parity validation
- demos with realistic data
- migration rehearsals
- developer confidence during feature rollout

The first release should not depend on a recurring bidirectional sync process.

## Import Tool Shape

Create a one-time import utility inside the monorepo, for example:

```text
infra/scripts/import_legacy_data.py
```

Recommended behavior:

- read from the legacy PostgreSQL schema using a dedicated read-only connection
- transform legacy rows into the new normalized schema
- write into the new PostgreSQL database using the FastAPI app models or dedicated import repositories
- emit a structured summary of inserted, skipped, and invalid rows

CLI modes:

- `--dry-run` for transformation validation without writes
- `--truncate-target` only for non-production rehearsal environments
- `--report-path` to save parity/import summaries

## Import Ordering

Import in dependency order:

1. organizations
2. users
3. calls
4. call responses
5. hubs
6. municipality urgency cache rebuild
7. global chat messages
8. municipality chat messages

Recompute derived data after import rather than trusting all legacy cached values.

## Record Mapping Rules

### Organizations

- map legacy `Orgs` rows into `organizations`
- preserve organization names as stable identifiers for user attachment
- do not carry plaintext PINs into the new schema
- if verification secrets are needed post-import, replace them with hashed values or seed new secrets for non-production environments

### Users

- map legacy user email and name fields directly where valid
- hash imported passwords only if legacy hashes already exist and are compatible
- if passwords are stored plaintext in legacy, force a password reset strategy for real users rather than re-importing insecure credentials
- derive initial roles from legacy behavior:
  - `orgName == 'None'` -> `citizen`
  - real organization name -> `provider`

### Calls

- preserve creation ordering and municipality values
- normalize legacy status strings into the new `call_status` enum
- keep resolved calls as records in the new schema even if legacy behavior deleted or effectively removed them from active lists
- retain original user-submitted urgency separately from recalculated municipality urgency

### Call Responses

- transform legacy response rows into append-only `call_responses`
- preserve provider association and response ordering
- map response-driven status changes into `status_after_response`

### Hubs

- map legacy hub ownership to `provider_user_id`
- convert numeric or freeform capacity values into the new `hub_capacity_status` enum
- preserve municipality visibility because hub listing parity is a named cutover concern

### Chats

- separate legacy global chat rows from municipality-scoped chat rows
- preserve sender identity and ordering
- validate municipality scoping explicitly instead of relying on session-derived behavior

### Municipality Urgency

- do not trust imported cached urgency as final truth
- import raw call data, then recalculate municipality urgency in the new service layer
- compare recalculated results against legacy outputs and document acceptable drift only if the legacy formula itself is inconsistent

## Schema and Data Quality Rules

- All target schema creation goes through Alembic before import runs.
- The importer must be idempotent only within explicit rehearsal rules; production cutover should use a controlled single import window or a clean go-live seed state.
- Every import run must produce a machine-readable report with row counts and mismatch details.
- Invalid legacy rows should be quarantined into a report, not silently dropped.
- The importer must fail fast on referential integrity errors unless a skip rule is explicitly documented.

## Feature Slice Migration Order

## 1. Auth and App Shell

Deliver:

- user model, organizations, auth sessions
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`
- SPA public auth routes and protected app shell

Why first:

- every other workflow depends on identity, role resolution, and session bootstrapping

Validation:

- legacy login behavior understood and replaced with secure session handling
- citizen and provider accounts route to the correct shell state

## 2. Citizen and Provider Call Submission and History

Deliver:

- call models and migrations
- read APIs for lists and detail
- create flow for citizen call submission
- citizen own-call history
- provider call list and detail surfaces

Validation:

- compare call counts by municipality and by user
- compare detail screens for representative records

## 3. Response Workflow and Status Transitions

Deliver:

- response history model and routes
- provider response posting
- status transition rules in services
- citizen call timeline updates

Validation:

- compare visible provider responses for matching calls
- compare status evolution and municipality urgency effects

## 4. Hubs and Municipality Overview

Deliver:

- hub CRUD
- municipality overview read models
- municipality urgency projections
- citizen/provider views that depend on municipality data

Validation:

- compare hub visibility by municipality
- compare municipality overview counts and urgency ordering

## 5. Map and Municipality Search

Deliver:

- `/api/v1/map/overview`
- municipality listing/search
- SPA map route and municipality drill-in

Validation:

- compare municipality set, urgency display, and rendered map markers or overlays

## 6. Global and Municipality Chat

Deliver:

- global chat APIs and UI
- municipality chat APIs and UI
- scoped authorization checks

Validation:

- compare chat visibility and ordering for representative municipalities
- verify scope separation between global and municipality feeds

## Parity Comparison Framework

For each migrated slice, compare legacy and new outputs for the same dataset across:

- call counts
- municipality urgency
- hub visibility
- chat visibility

Recommended comparison artifacts:

- JSON snapshots from legacy endpoints or scripted DB queries
- JSON snapshots from new `/api/v1` endpoints
- a parity report committed to `documentation/` or generated in CI artifacts

Example report structure:

```text
documentation/parity-reports/
  auth-parity.md
  calls-parity.md
  municipalities-parity.md
  chats-parity.md
```

## Rollout and Cutover Approach

### Before Cutover

- complete all migration slices in staging
- import legacy-derived data into the new schema
- run parity checks and document mismatches
- resolve blockers or mark intentional behavior changes explicitly

### During Cutover

- freeze legacy writes for the cutover window if real data migration is required
- run the final import or start from the approved clean target dataset
- validate smoke-test flows in the new stack

### After Cutover

- keep legacy app available only for rollback reference during a limited verification period
- do not resume feature changes in the TurboGears codebase

## Risks to Watch During Migration

- legacy deleted-or-hidden resolved calls may not map cleanly into the new persistent call history model
- plaintext legacy passwords cannot be safely migrated as-is
- municipality urgency may expose inconsistencies between cached legacy values and recomputed target values
- session-derived municipality scope in chats may hide undocumented authorization behavior
- one-hub-per-provider parity may conflict with future product expectations, so first-release constraints must be explicit

## Definition of Success for This Block

This block is complete when the team has:

- a documented feature-slice sequence
- a defined one-time import tool shape
- explicit record-mapping rules for each legacy entity area
- parity checks for calls, urgency, hubs, and chats
- a cutover path that does not require the legacy app to remain part of the runtime
