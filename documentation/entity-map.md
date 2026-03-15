# Legacy to Target Entity Map

## Mapping Summary

| Legacy Entity | Current Purpose | Likely Modern Target |
| --- | --- | --- |
| `User` | Stores identity, password, and implicit role signal | `users` plus explicit role/auth fields |
| `Orgs` | Provider organization registry with PIN | `organizations` |
| `EmergencyCall` | Core emergency request record | `calls` |
| `EmergencyCallsResponses` | Provider response history for a call | `call_responses` or `call_updates` |
| `Hubs` | Resource hub owned by a provider | `hubs` |
| `MunicipalityUrgency` | Denormalized urgency score by municipality | `municipality_urgency` or derived analytics table/view |
| `Chats` | Global provider chat | `global_chat_messages` |
| `MunicipalityChats` | Municipality-scoped provider chat | `municipality_chat_messages` |

## Entity Details

### `User`

Current schema from `setUp/myTables.py`:

| Field | Type | Notes |
| --- | --- | --- |
| `email` | `String` PK | Primary identity key |
| `name` | `String` | Display name |
| `password` | `String` | Plaintext password |
| `orgName` | `String` | Role signal and provider org reference |

Relationships:

- `children` -> `EmergencyCall`
- `children2` -> `Chats`
- `children3` -> `MunicipalityChats`

Observed behavior:

- Citizens are represented by `orgName == 'None'`.
- Providers are represented by any other `orgName`.
- Provider org membership is not enforced by foreign key.

Target mapping:

- Split role handling from organization membership.
- Preserve email and name.
- Replace plaintext `password` with password hash fields.
- Add explicit role enum and timestamps.

### `Orgs`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `orgName` | `String` PK | Organization name |
| `orgPin` | `Integer` | Shared registration PIN |

Observed behavior:

- Used only during provider sign-up validation.
- No relationship is declared from `User.orgName`.

Target mapping:

- Preserve as `organizations`.
- Add stable ID and unique display name.
- Treat PIN or invite logic as onboarding/auth policy rather than permanent domain data if appropriate.

### `EmergencyCall`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `callId` | `UUID` PK | Generated UUID |
| `urgency` | `Integer` | 0-4 scale in practice |
| `emergencyDescription` | `String` | Free text |
| `municipality` | `String` | Municipality name string |
| `extendedLocationInfo` | `String` nullable | Address/location details |
| `date_time_called` | `DateTime` | Creation timestamp |
| `user_email` | `String` FK | Owner email |
| `status` | `String` | Workflow state |
| `lastUpdated` | `DateTime` | Last update timestamp |

Relationships:

- many-to-one to `User`
- one-to-many to `EmergencyCallsResponses`

Observed behavior:

- Created by both citizens and providers.
- Deletion is used as the "resolved" terminal state.
- Municipality urgency depends on this record.

Target mapping:

- Preserve as primary incident/call table.
- Normalize status enum.
- Keep municipality and owner relationship.
- Add `created_at` and `updated_at` consistently.
- Prefer soft lifecycle completion over deleting resolved records.

### `EmergencyCallsResponses`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `resId` | `UUID` PK | Generated UUID |
| `callId` | `UUID` FK | Parent call |
| `date_time_responded` | `DateTime` | Response timestamp |
| `urgency` | `Integer` | Updated urgency assessment |
| `resolution` | `String` | Status/result |
| `emergencyDescription` | `String` | Description snapshot |
| `location` | `String` | Location snapshot |
| `messageToCaller` | `String` | Direct message |
| `damages` | `String` nullable | Optional, defaults to `"None"` in controller |
| `resources` | `String` nullable | Optional, defaults to `"None"` in controller |
| `colabOrg` | `String` nullable | Optional collaborating org |

Observed behavior:

- Acts as both response history and state transition event.
- Creating a response mutates the parent call's urgency and status.

Target mapping:

- Preserve as child event/history table for calls.
- Consider separating provider communication from state transition metadata if needed.
- Replace `"None"` sentinel strings with real nulls.

### `Hubs`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `mainProvider` | `String` PK/FK | Provider email, one hub per provider |
| `municipality` | `String` | Municipality name |
| `zipcode` | `String` | Zip code |
| `city` | `String` | City |
| `streetAddr` | `String` | Street address |
| `aidDescription` | `String` | Provisions description |
| `currCapacity` | `Integer` nullable | 1/2/3 capacity state |

Observed behavior:

- Keyed by provider email instead of a dedicated hub ID.
- Municipality pages aggregate hubs by municipality.

Target mapping:

- Preserve as `hubs`.
- Add dedicated hub ID.
- Preserve owner/provider relation, address fields, and capacity concept.
- Normalize capacity enum.

### `MunicipalityUrgency`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `municipality` | `String` PK | Municipality name |
| `urgency_rating` | `Float` | Aggregate urgency score |

Observed behavior:

- Seeded at startup for every municipality.
- Recomputed at startup if already present.
- Incrementally adjusted during call create/update/resolve flows.

Target mapping:

- Preserve municipality urgency as a supported output.
- Re-evaluate whether it should remain persisted or become derived.
- If persisted, move recalculation into services/jobs instead of startup/controller logic.

### `Chats`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `chat` | `String` | Message body |
| `resId` | `UUID` PK | Message ID |
| `user_email` | `String` FK | Sender email |
| `date_time` | `DateTime` | Message timestamp |

Observed behavior:

- Used as global provider chat feed.
- No municipality scoping.

Target mapping:

- Preserve as global chat messages.
- Add sender foreign key to explicit user ID if users stop keying on email.

### `MunicipalityChats`

Current schema:

| Field | Type | Notes |
| --- | --- | --- |
| `chat` | `String` | Message body |
| `resId` | `UUID` PK | Message ID |
| `user_email` | `String` FK | Sender email |
| `date_time` | `DateTime` | Message timestamp |
| `municipality` | `String` | Municipality scope |

Observed behavior:

- Municipality-specific provider chat.
- Scope is selected from mutable session state on `/chatPage` or path param on `/chatSubmit`.

Target mapping:

- Preserve as municipality-scoped chat messages.
- Add municipality index and explicit route-level scoping in the new API.

## Cross-Cutting Legacy Design Notes

- Emails are used as primary/foreign keys in multiple places.
- Municipality is stored as a free string everywhere instead of a normalized municipality table.
- Lifecycle transitions and analytics updates are encoded in controllers rather than a domain service layer.
- Resolved calls are removed, so the legacy system loses historical completion records.
