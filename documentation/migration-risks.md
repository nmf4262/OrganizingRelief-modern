# Migration Risks

## High-Risk Security Issues

### Plaintext passwords

- Evidence: `User.password` is a plain string column in `setUp/myTables.py:21`, and login compares `currUser.password != password` in `setUp/rootController.py:319`.
- Risk: credential disclosure if the database is leaked, no password hashing migration path, no modern auth hygiene.
- Migration implication: imported users cannot be safely reused as-is for production authentication.
- Recommended treatment: create hashed password storage in the new app and decide whether to force password reset or support one-time migration for demo/staging data only.

### Hardcoded database credentials in source

- Evidence: `db_url = 'postgresql://postgres:Montegod111!!!@localhost:5432/OrganizingReliefeSignUp'` in `setUp/myTables.py:87`.
- Risk: secret leakage, environment inflexibility, unsafe local and hosted deployments.
- Migration implication: all new environments must switch to env-driven configuration from day one.
- Recommended treatment: use environment variables and never commit credentials into source.

### Embedded Google Maps API key

- Evidence: `pages/vulnerabilityMap.xhtml` loads Google Maps with a hardcoded key in the script URL.
- Risk: key exposure, billing abuse, vendor lock-in.
- Migration implication: modern frontend should replace this with MapLibre or Leaflet as already planned.
- Recommended treatment: remove embedded third-party keys from the client and use a replacement mapping stack.

## High-Risk Data and Schema Issues

### Import-time schema creation

- Evidence: `Base.metadata.create_all(bind=engine)` runs at import time in `setUp/myTables.py:89`.
- Risk: unmanaged schema drift, uncontrolled table creation, no migration history.
- Migration implication: schema recreation and data import are not traceable through migrations.
- Recommended treatment: all schema changes in the new app must go through Alembic.

### Startup-time mutation of municipality urgency rows

- Evidence: `main.py` inserts or recalculates `MunicipalityUrgency` on process startup in `setUpMunicipalityUrgencyRating()`.
- Risk: app startup mutates production data, expensive recalculation is coupled to web boot, race conditions in multi-process deployment.
- Migration implication: urgency logic must be moved into deterministic services/jobs or derived queries.
- Recommended treatment: define a single source of truth for urgency calculation and run it through services or explicit jobs.

### Resolved calls are deleted

- Evidence: `citCallResponsesPage` subtracts urgency contribution, deletes all responses, then deletes the call when `resolution == 'Resolved'` in `setUp/rootController.py:646-652`.
- Risk: loss of historical record, impossible audit trail, harder parity validation.
- Migration implication: import scripts cannot reconstruct resolved call history if it was already deleted in legacy data.
- Recommended treatment: preserve calls with terminal statuses in the new schema.

### Email as primary/foreign key across the model

- Evidence: `User.email` is the primary key and is reused as foreign key in calls, hubs, and chats.
- Risk: key churn if email changes, tight coupling, weak normalization.
- Migration implication: new schema should introduce stable user IDs and map legacy email references during import.
- Recommended treatment: use surrogate IDs in the new schema and keep email unique.

## Application Logic Risks

### Controller-level business logic

- Evidence: `setUp/rootController.py` performs validation, persistence, urgency math, status transitions, hub CRUD, chat writes, and redirects in one class.
- Risk: duplicated rules, brittle changes, poor testability.
- Migration implication: behavior parity work will be error-prone unless rules are extracted and named.
- Recommended treatment: define service-layer functions for call lifecycle, urgency updates, hub management, and chat posting.

### Duplicated and inconsistent urgency/status calculations

- Evidence: status score logic appears in `main.py`, `citizenHomePage`, `providerHomePage`, `callRespondPage`, and `citCallResponsesPage`.
- Risk: drift between flows, hidden bugs, hard-to-verify parity.
- Migration implication: Block 3 backend design must centralize these calculations.
- Recommended treatment: one tested urgency service with explicit status-to-score mapping.

### Inconsistent urgency label mapping

- Evidence: forms label `2` as `Medium`, but controller display code maps `2` to `Major` in `callRespondPage`.
- Risk: user-visible inconsistency and ambiguous migration requirements.
- Migration implication: parity docs must treat numeric values as source of truth and flag label mismatch.
- Recommended treatment: decide one canonical label set in the new app and record any intentional divergence.

### String-sentinel role model

- Evidence: citizen/provider behavior depends on `orgName == 'None'` or `!= "None"`.
- Risk: accidental privilege changes through arbitrary string values, unclear authorization semantics.
- Migration implication: imported users need explicit normalized role assignment.
- Recommended treatment: replace with explicit role enum and organization membership relation.

### Session as application data store

- Evidence: the app stores `session['calls']` and `session['municipality']` and uses them as workflow state.
- Risk: stale ORM-backed data in session, hidden state coupling, non-obvious refresh bugs.
- Migration implication: the new app should derive view state from fresh DB/API reads, not persisted object state in session.
- Recommended treatment: keep sessions limited to auth/session identity.

### No real sign-out

- Evidence: templates link "Sign Out" to `/`, but no logout handler clears session state.
- Risk: misleading UX and session leakage across shared browsers.
- Migration implication: the new app needs explicit logout semantics from the start.
- Recommended treatment: implement a proper logout endpoint and client session reset.

### Login submitted via GET

- Evidence: `pages/login.xhtml` submits credentials with `method="GET"`.
- Risk: credentials in URL history, server logs, browser caches, and referrers.
- Migration implication: do not mirror this behavior in the new API/UI.
- Recommended treatment: use secure POST-based auth only.

## Functional Correctness Risks

### Search role detection is likely wrong

- Evidence: `search()` uses `dbsession.query(User.orgName).filter_by(email=session['email']).first() == 'None'` in `setUp/rootController.py:436`, but `.first()` returns a row-like object, not the raw string.
- Risk: redirect logic may always take the provider branch or behave unexpectedly.
- Migration implication: municipality search behavior needs explicit parity verification during rebuild.
- Recommended treatment: treat current intended behavior as citizen -> hubs, provider -> calls, but verify with manual legacy testing if needed.

### DB session used after close

- Evidence: `citizenHomePage` closes `dbsession` and then immediately queries `User` with the same session object at `setUp/rootController.py:67-69`.
- Risk: undefined behavior and hidden runtime errors depending on session state.
- Migration implication: do not assume this flow is robust just because it exists in code.
- Recommended treatment: re-fetch data with an active session and avoid storing ORM objects in session.

### Mixed numeric/string comparisons

- Evidence: `hubPage` compares `currCapacity == 1` after form submission even though form values arrive as strings; capacity display logic elsewhere compares ints from the database.
- Risk: incorrect display text after update and other subtle coercion bugs.
- Migration implication: new APIs must validate and coerce types explicitly.
- Recommended treatment: use typed request models and normalized enums.

### Municipality string normalization issues

- Evidence: municipality names are compared as raw strings and the map template manually URL-encodes spaces and strips accents in JavaScript.
- Risk: mismatch across routes, search, and imported data.
- Migration implication: municipality naming should be normalized once in the new system.
- Recommended treatment: define canonical municipality identifiers and display names.

## Operational Risks

### No environment-based config

- Evidence: the current app expects direct source edits for DB config and uses local file paths directly.
- Risk: brittle setup, no deployment portability, weak secret handling.
- Migration implication: new repo needs env files and Docker-first local startup.
- Recommended treatment: standardize config loading from environment and document one-command startup.

### No migration/test boundary around business behavior

- Evidence: there are no visible migrations, service modules, or automated tests in the legacy app.
- Risk: parity breaks will be discovered late and manually.
- Migration implication: Block 6 verification work is mandatory, not optional.
- Recommended treatment: codify parity tests around call flows, urgency math, permissions, hubs, chats, and municipality pages.
