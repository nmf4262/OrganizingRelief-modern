# Block 6: Verification and Cutover Plan

## Goal

Make migration completion measurable by defining the required test layers, acceptance criteria, demo workflow, and cutover gates for the monorepo rebuild.

## Scope and Core Decisions

- Verification must cover backend rules, frontend behavior, and end-to-end user workflows.
- Root monorepo commands must run the standard quality gates.
- Seeded demo startup must work from one documented command.
- No hardcoded secrets or database URLs are allowed in committed source.
- Major legacy workflows must reach parity before user traffic is routed to the new app.

This block defines the evidence required before cutover, not just the code that should exist.

## Alignment With Earlier Blocks

- Block 1 identified the parity-sensitive rules that need targeted verification: urgency math, role behavior, status transitions, hubs, and chats.
- Block 2 established one root workflow for local development, testing, and CI.
- Block 3 defined the backend contracts and service boundaries that should be unit and API tested.
- Block 4 defined the SPA routes and interaction surfaces that require component and E2E coverage.
- Block 5 defined the staging import and parity comparison process that cutover validation depends on.

## Verification Strategy

Use a layered test model so fast feedback catches logic regressions early and broader workflows confirm system integration.

### Layer 1: Unit Tests

Required coverage:

- urgency calculation
- status transition rules
- role and permission rules
- hub capacity mapping
- municipality overview aggregation logic
- chat scope resolution logic

Primary target locations:

- `apps/api/app/services/*`
- pure mapping utilities in `apps/web/src/features/*` where UI state depends on status/role mapping
- shared API contract validation helpers in `packages/shared` if introduced

Expectation:

- unit tests run locally in seconds
- parity-sensitive business rules are isolated from HTTP and browser concerns

### Layer 2: API Tests

Required coverage:

- auth
- calls
- responses
- hubs
- municipalities
- chats
- map overview

Test focus:

- request/response contracts
- auth enforcement
- status transitions
- filtered visibility by role and municipality
- error cases and validation responses

Suggested stack:

- `pytest`
- FastAPI test client
- transactional test database or isolated test schema

### Layer 3: Frontend Component and Integration Tests

Required coverage:

- forms
- tables
- auth guards
- status-driven UI states

Test focus:

- React Hook Form + Zod validation behavior
- TanStack Router route guarding
- TanStack Query loading, success, and error states
- conditional rendering by role and status

Suggested stack:

- `vitest`
- React Testing Library
- `msw` for API mocking where component tests should not depend on a live backend

### Layer 4: Playwright End-to-End Tests

Required flows:

- sign-up and login
- call submission
- provider response workflow
- hub CRUD
- municipality overview
- chat posting
- map rendering

Test focus:

- real browser routing
- cross-page state continuity
- cookie-backed auth behavior
- full stack integration through API and database

Run model:

- from the monorepo root workflow
- against the seeded local or CI stack

### Layer 5: Data Validation and Parity Checks

Required comparison areas:

- legacy vs migrated call counts
- legacy vs migrated municipality urgency
- legacy vs migrated hub visibility
- legacy vs migrated chat visibility

Test focus:

- imported data integrity
- behavior parity on representative staging datasets
- intentional mismatch documentation for known deviations

## Root Workflow Requirements

The monorepo root must expose test and verification entrypoints such as:

- `make test`
- `make test-api`
- `make test-web`
- `make test-e2e`
- `make lint`
- `make typecheck`
- `make seed-demo`
- `make verify-parity`

Equivalent `pnpm`, `uv`, or CI-native commands may exist under the hood, but the documented operator surface should stay small and consistent.

## Minimum Automated Coverage by Area

## Urgency Rules

Must verify:

- weighted formula application
- effect of call count, urgency level, and status
- municipality recalculation after call and response changes

## Transition Rules

Must verify:

- allowed provider transitions
- forbidden transitions
- resolved-state handling
- history recording in `call_responses`

## Permissions

Must verify:

- citizen access limited to allowed call views and actions
- provider access to response and hub operations
- municipality-scoped reads and chats
- rejection of unauthorized cross-role actions

## Call Flows

Must verify:

- citizen call creation
- citizen history/detail
- provider call list visibility
- provider response effect on current call state

## Hubs

Must verify:

- create/update/delete behavior
- one-hub-per-provider parity if retained in first release
- municipality filtering and visibility
- normalized capacity display

## Chats

Must verify:

- global chat posting and history order
- municipality chat posting and history order
- municipality scoping and role visibility

## Municipality Overview

Must verify:

- call counts
- hub counts or visibility summaries
- urgency projection consistency
- map-facing municipality data shape

## Seeded Demo Requirement

The new monorepo must support a seeded demo environment started from one documented command.

The command should:

- boot Postgres, API, and web
- run pending migrations
- seed demo organizations, users, calls, responses, hubs, chats, and municipality urgency data
- make the main reviewer journey executable in under five minutes

Recommended command surface:

- `make demo`

The seed dataset should include at least:

- one citizen user
- one provider user
- one municipality/admin-scoped user if that role is implemented in the first release
- open and resolved calls across multiple municipalities
- at least one hub
- global chat history
- municipality chat history

## Acceptance Criteria

The rebuild is acceptable for cutover only when all of the following are true:

- local and demo stack start from one command
- passwords are hashed in the new system
- no hardcoded secrets or database URLs exist in committed source
- legacy critical workflows exist in the new app
- the seeded demo flow is stable and reviewable in under five minutes
- parity mismatches are tracked explicitly and resolved or accepted before cutover
- API, frontend, and E2E tests pass from the monorepo root workflow
- staging import and parity validation have been run on representative data

## Major Workflow Parity Checklist

The following workflows must be demonstrably present before routing users to the new app:

- account registration and login
- citizen call submission
- citizen call history and detail
- provider response workflow
- hub management
- municipality overview
- global chat
- municipality chat
- map and municipality search

Each workflow needs:

- an implemented API path
- a reachable SPA route or action
- automated coverage at the most relevant test layer
- a smoke-tested demo path

## CI and Review Gates

CI should block merges to the main modernization branch when any of the following fail:

- lint
- format check
- typecheck
- backend tests
- frontend tests
- Playwright smoke suite

Release or cutover candidates should additionally require:

- seeded demo verification
- parity validation artifact review
- security/config review confirming secret handling and environment wiring

## Cutover Readiness Checks

Immediately before cutover, confirm:

1. The target schema has been applied through Alembic in the destination environment.
2. The intended import or seed step completed without unresolved row-level failures.
3. Root quality gates and smoke tests passed on the deployment candidate.
4. Reviewers can complete the core demo path in under five minutes.
5. All known parity mismatches are either fixed or explicitly signed off.
6. The rollback/reference plan for the legacy app is documented for the verification window.

## Post-Cutover Verification

After launch, run a short verification checklist:

1. Confirm login works for expected user roles.
2. Submit a test call and verify it appears in the correct lists.
3. Post a provider response and verify status changes propagate.
4. Confirm hub pages and municipality overview reflect expected data.
5. Post to both chat surfaces and verify visibility boundaries.
6. Confirm the map loads and municipality overlays or markers render.

## Exit Conditions

The migration is complete only when:

- the monorepo passes its automated verification stack
- parity-critical workflows are validated on staging/demo data
- the new stack can be reviewed quickly by non-developers
- the team no longer depends on the legacy TurboGears runtime for normal operation
