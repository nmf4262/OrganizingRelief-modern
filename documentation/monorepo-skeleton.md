# Block 2: Monorepo Skeleton Design

## Goal

Define the single-repo target structure for the modernized application so backend, frontend, shared contracts, local development workflow, and CI all fit one repository without collapsing into a single runtime.

## Core Decision

The new system will be one git repository containing separate applications:

- `apps/api` for the backend
- `apps/web` for the frontend
- `packages/shared` for shared API contracts only
- root and `infra/` for container, migration, and developer workflow support

Frontend and backend remain separate deployable services inside one monorepo. Shared business logic is out of scope for `packages/shared`.

## Target Repository Layout

```text
OrganizingRelief-modern/
  apps/
    api/
      app/
      tests/
      alembic/
      pyproject.toml
      Dockerfile
      .env.example
    web/
      src/
      public/
      tests/
      package.json
      vite.config.ts
      Dockerfile
      .env.example
  packages/
    shared/
      src/
      package.json
      tsconfig.json
  infra/
    docker/
    scripts/
  documentation/
  .env.example
  docker-compose.yml
  package.json
  pnpm-workspace.yaml
  pyproject.toml
  Makefile
  README.md
  .github/
    workflows/
```

## Directory Responsibilities

### `apps/api`

- FastAPI application code under `app/`
- SQLAlchemy 2.0 models, session management, services, routers, and settings
- Alembic migration environment under `alembic/`
- Python test suite under `tests/`
- Backend-local Dockerfile and env example

Expected substructure:

```text
apps/api/
  app/
    api/v1/
    core/
    db/
    models/
    schemas/
    services/
    main.py
  alembic/
  tests/
```

### `apps/web`

- React + TypeScript SPA built with Vite
- Router, query, forms, UI components, and feature modules
- Frontend tests colocated under `src/` and broader flows under `tests/`
- Frontend-local Dockerfile and env example

Expected substructure:

```text
apps/web/
  src/
    app/
    routes/
    features/
    components/
    lib/
    api/
  public/
  tests/
```

### `packages/shared`

- Shared API types only
- Hand-maintained DTO/type definitions or generated types from the backend OpenAPI schema
- No database models, no domain services, no backend/frontend runtime business logic

Expected substructure:

```text
packages/shared/
  src/
    api/
    enums/
    index.ts
```

### `infra`

- container helper files
- local bootstrap scripts
- seed/dev helper scripts
- optional reverse proxy or deployment-specific compose overrides later

Keep production deployment policy outside the app folders.

## Root Tooling Standard

## Package and Tool Choices

- Use `pnpm` workspaces for JavaScript/TypeScript packages at the repo root.
- Use `uv` plus `pyproject.toml` for Python dependency and task management in `apps/api`.
- Use `Makefile` as the single human-facing command surface for common workflows.
- Use Docker Compose for the default local/dev/demo stack.

This gives one-command startup while preserving language-specific tooling inside each app.

## Root Files

### `.env.example`

Define all shared environment variables at the repo root:

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_PORT`
- `API_PORT`
- `WEB_PORT`
- `API_BASE_URL`
- `VITE_API_BASE_URL`
- `SECRET_KEY`
- `ENVIRONMENT`

Rule:

- local developers copy root `.env.example` to `.env`
- app-local `.env.example` files document app-specific overrides only
- no committed secrets

### `docker-compose.yml`

Compose services:

- `db`: PostgreSQL
- `api`: FastAPI app container
- `web`: Vite dev server or preview container depending on environment

Optional later service:

- `test` or `playwright` profile for E2E execution

Compose requirements:

- bind mount source for local development
- inject root `.env`
- expose API and web ports
- wire API dependency on Postgres
- support one command to boot the full stack

### Root `package.json`

Use it only for workspace orchestration, not app logic.

Scripts:

- `dev`: run web dev workflow from root when not using Docker
- `lint`: run all JS/TS lint targets and shared checks
- `format`: run Prettier
- `typecheck`: run TS type checks
- `test`: run web/shared tests
- `test:e2e`: run Playwright
- `contracts:generate`: generate or refresh shared API types if generation is adopted

### Root `pyproject.toml`

Use it for Python shared tool configuration at repo level only:

- `ruff`
- `mypy` configuration for backend path targeting
- common pytest defaults if useful

Do not use the root Python project to turn the monorepo into one Python package.

### `pnpm-workspace.yaml`

Include:

- `apps/web`
- `packages/shared`

Do not include `apps/api` in the JS workspace.

### `Makefile`

Human-facing commands:

- `make dev`
- `make up`
- `make down`
- `make lint`
- `make format`
- `make typecheck`
- `make test`
- `make test-e2e`
- `make api-migrate`
- `make api-seed`

`make dev` is the standard local startup command for API, web, and Postgres.

## API and Web Interface Contract

### API base path

All public backend routes live under:

- `/api/v1`

Examples:

- `/api/v1/auth/...`
- `/api/v1/calls/...`
- `/api/v1/hubs/...`

### Shared contract scope

`packages/shared` may contain:

- TypeScript types generated from OpenAPI
- shared REST payload interfaces
- frontend-safe enums/constants tied to API contracts

`packages/shared` may not contain:

- SQLAlchemy models
- Python service logic
- shared database code
- validation/business rules that become a second source of truth

Validation and behavior stay owned by the API. Shared types exist to reduce drift at the interface boundary.

## Linting, Formatting, and Type Checking

### Backend

- `ruff check` for linting
- `ruff format` for formatting
- `mypy` for Python type checking
- `pytest` for backend tests

### Frontend and shared

- `eslint` for linting
- `prettier` for formatting
- `tsc --noEmit` for type checking
- `vitest` for unit/component tests
- `playwright` for end-to-end tests

### Root behavior

Root commands must aggregate app-level commands so CI and local workflows use the same entrypoints.

## CI Entrypoints

Create GitHub Actions workflows with these responsibilities:

- `ci.yml`
  - install dependencies
  - run lint
  - run format check
  - run typecheck
  - run backend tests
  - run frontend/shared tests
- `e2e.yml`
  - build or boot the stack
  - run Playwright against API + web + Postgres

Prefer root commands in CI:

- `make lint`
- `make typecheck`
- `make test`
- `make test-e2e`

## Local Development Standard

## Default developer flow

One command starts the full stack:

```bash
make dev
```

Behavior of `make dev`:

- ensure `.env` exists
- start Postgres
- start or build API
- start web dev server
- print service URLs

Default local URLs:

- web: `http://localhost:5173`
- api: `http://localhost:8000`
- postgres: `localhost:5432`

### Secondary commands

```bash
make down
make api-migrate
make test
make lint
```

## Docker and Migration Policy

- PostgreSQL is the default database in all local/demo workflows.
- Alembic lives with the API app but is executed through root commands.
- Schema changes are created and applied from `apps/api`, not from root-level custom SQL.
- Docker Compose is the default onboarding path even if non-Docker commands exist for faster local iteration later.

## Repository Standards Locked by This Block

- One git repo, multiple apps.
- API and web are separate codebases within the same repository.
- Shared package is contracts-only.
- Public API is versioned under `/api/v1`.
- Root command surface is standardized around `make`.
- Docker Compose is the default local/dev/demo workflow.
- CI runs through root entrypoints rather than bespoke per-app commands.

## Follow-On Work Enabled by This Block

- Block 3 backend target design can assume `apps/api` and Alembic live together.
- Block 4 frontend design can assume `apps/web` is a Vite SPA consuming `/api/v1`.
- Block 5 migration planning can assume one repo with root orchestration and a contracts package.
