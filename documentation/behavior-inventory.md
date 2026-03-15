# Legacy Behavior Inventory

## Routes and Templates

| Route | Controller | Template/Response | Inputs | Session Dependencies | DB Effects | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `/` | `index` | `pages/homePage.xhtml` | none | none | none | Landing page with links to sign-up and login. |
| `/citizenHomePage` | `citizenHomePage` | `pages/citizenHome.xhtml` | `municipality`, `description`, `location`, `urgency` | `name`, `email`, `calls` | Creates `EmergencyCall`, updates `MunicipalityUrgency`, refreshes `session['calls']` | Citizen dashboard and emergency-call form. |
| `/citizenSignUpPage` | `citizenSignUpPage` | `pages/citizenSignUpPage.xhtml` | `name`, `email`, `password`, `confirmPassword` | writes `name`, `email`, `calls` | Creates `User` | Creates citizens by setting `orgName='None'`. |
| `/providerHomePage` | `providerHomePage` | `pages/providerHome.xhtml` | `municipality`, `description`, `location`, `urgency` | `name`, `email`, `calls` | Creates `EmergencyCall`, updates `MunicipalityUrgency`, refreshes `session['calls']` | Provider dashboard and emergency-call form. |
| `/providerSignup` | `providerSignup` | `pages/providerSignUpPage.xhtml` | `name`, `orgEmail`, `orgID`, `password`, `confirmPassword`, `orgName` | writes `name`, `email`, `orgName`, `calls`, `municipality` | Reads `Orgs`, creates `User` | Provider role is inferred from non-`None` `orgName`. |
| `/hubPage` | `hubPage` | `pages/hubPage.xhtml` | `municipality`, `zipcode`, `city`, `streetAddr`, `aidDescription`, `currCapacity`, `delete_button` | `email`, `name` | Reads/creates/updates/deletes `Hubs` | One hub per provider email. |
| `/logIn` | `logIn` | `pages/login.xhtml` | `email`, `password` | writes `name`, `email`, `calls`, optional `orgName`, `municipality` | Reads `User` | Login form submits with `GET`, not `POST`. |
| `/municipalityCalls/{municipality_name}` | `municipalityCalls` | `pages/municipalityCallsPage.xhtml` | path param | `email` | Reads `MunicipalityUrgency`, `EmergencyCall`, `User`, `Hubs`, `MunicipalityChats` | Provider-facing municipality overview. |
| `/municipalityHubs/{municipality_name}` | `municipalityHubs` | `pages/municipalityHubsPage.xhtml` | path param | none | Reads `MunicipalityUrgency`, `Hubs`, `User` | Citizen-facing municipality hub view. |
| `/search` | `search` | JSON | `searchTerm` | `email` | Reads `User` | Returns redirect target based on inferred role. |
| `/vulnerabilityMap` | `vulnerabilityMap` | `pages/vulnerabilityMap.xhtml` | none | `email` | Reads `Hubs`, `User`, `MunicipalityUrgency` | Server injects JSON strings into template for Google Maps. |
| `/get_geojson` | `get_geojson` | JSON | none | none | Reads `myjson.json` file | Serves local GeoJSON file. |
| `/callRespondPage?callId=...` | `callRespondPage` | `pages/callRespondPage.xhtml` | `callId`, `urgency`, `resolution`, `description`, `location`, `messageToCaller`, `damages`, `resources`, `colab` | updates `calls` | Creates `EmergencyCallsResponses`, updates `EmergencyCall`, updates `MunicipalityUrgency` | Provider response workflow. |
| `/citCallResponsesPage?callId=...` | `citCallResponsesPage` | `pages/citCallResponsesPage.xhtml` | `callId`, optional `urgency`, `description`, `resolution`, `location` | `email`, updates `calls` | Updates or deletes `EmergencyCall`, deletes responses on resolution, updates `MunicipalityUrgency` | Citizen/provider self-service call update page. |
| `/chatPage` | `chatPage` | `pages/chatPage.xhtml` | `chatSubmit`, `send`, `municipalitySubmit`, `msend`, `minput` | `name`, `email`, `municipality` | Creates `Chats` or `MunicipalityChats`, updates `session['municipality']` | Provider-only chat shell in navigation. |
| `/chatSubmit` | `chatSubmit` | redirect | `municipalityName`, `municipalitySubmit`, `msend` | `email` | Creates `MunicipalityChats` | Used from municipality page to post municipality chat and redirect back. |

## Template Inventory

| Template | Used By | Primary Behavior |
| --- | --- | --- |
| `pages/homePage.xhtml` | `/` | Public landing page with links to sign-up and login. |
| `pages/citizenSignUpPage.xhtml` | `/citizenSignUpPage` | Citizen registration form. |
| `pages/providerSignUpPage.xhtml` | `/providerSignup` | Provider registration form with organization validation. |
| `pages/login.xhtml` | `/logIn` | Login form. |
| `pages/citizenHome.xhtml` | `/citizenHomePage` | Citizen emergency-call form and personal call dashboard. |
| `pages/providerHome.xhtml` | `/providerHomePage` | Provider emergency-call form and personal call dashboard. |
| `pages/hubPage.xhtml` | `/hubPage` | Provider hub create/update/delete UI. |
| `pages/municipalityCallsPage.xhtml` | `/municipalityCalls/{municipality_name}` | Provider municipality dashboard with call lists, hubs, and municipality chat. |
| `pages/municipalityHubsPage.xhtml` | `/municipalityHubs/{municipality_name}` | Citizen municipality hub view. |
| `pages/vulnerabilityMap.xhtml` | `/vulnerabilityMap` | Google Maps view with municipality search and click-through behavior. |
| `pages/callRespondPage.xhtml` | `/callRespondPage` | Provider response form and response history. |
| `pages/citCallResponsesPage.xhtml` | `/citCallResponsesPage` | Citizen/provider call updates plus response history. |
| `pages/chatPage.xhtml` | `/chatPage` | Global chat plus municipality-scoped chat for providers. |

## Forms and Posted Fields

| Template | Target | Method | Fields |
| --- | --- | --- | --- |
| `citizenSignUpPage.xhtml` | `/citizenSignUpPage` | `POST` | `name`, `email`, `password`, `confirmPassword` |
| `providerSignUpPage.xhtml` | `/providerSignup` | `POST` | `name`, `orgEmail`, `orgName`, `orgID`, `password`, `confirmPassword` |
| `login.xhtml` | `/logIn` | `GET` | `email`, `password` |
| `citizenHome.xhtml` | `/citizenHomePage` | `POST` | `urgency`, `description`, `municipality`, `location` |
| `providerHome.xhtml` | `/providerHomePage` | `POST` | `urgency`, `description`, `municipality`, `location` |
| `hubPage.xhtml` | `/hubPage` | `POST` | `municipality`, `zipcode`, `city`, `streetAddr`, `aidDescription`, `currCapacity` |
| `hubPage.xhtml` | `/hubPage` | `POST` | `delete_button=Delete Your Hub` |
| `callRespondPage.xhtml` | `/callRespondPage?callId=...` | `POST` | `urgency`, `resolution`, `description`, `location`, `messageToCaller`, optional `damages`, `resources`, `colab` |
| `citCallResponsesPage.xhtml` | `/citCallResponsesPage?callId=...` | `POST` | optional `urgency`, optional `description`, optional `resolution`, optional `location` |
| `chatPage.xhtml` | `/chatPage` | `POST` | `chatSubmit`, `send` |
| `chatPage.xhtml` | `/chatPage` | `POST` | `municipalitySubmit`, `msend` |
| `chatPage.xhtml` | `/chatPage` | `POST` | `minput`, `msend` |
| `municipalityCallsPage.xhtml` | `/chatSubmit?municipalityName=...` | `POST` | `municipalitySubmit`, `msend` |

## Authentication and Role Behavior

### Registration

- Citizen registration stores password as plain text and forces `orgName='None'`.
- Provider registration requires:
  - matching passwords
  - organization name present in `organizations`
  - `orgID` matching `Orgs.orgPin`
- Successful provider registration seeds `session['municipality'] = "Adjuntas"`.

### Login

- Login compares the submitted password directly to `currUser.password`.
- Provider branch is selected when `currUser.orgName != "None"`.
- Provider login also seeds `session['municipality'] = "Adjuntas"`.
- No logout endpoint exists; "Sign Out" links point to `/` without clearing session.

### Authorization Shape

- No route-level auth decorators are present.
- Routes assume session keys exist and may error if the user is unauthenticated.
- Role checks are inline string comparisons against `orgName`.

## Emergency Call Behavior

### Call Creation

- Citizens and providers can both create calls from their respective home dashboards.
- Required inputs are municipality, description, location, and urgency.
- Municipality must match a string from the `municipalities` list.
- New calls are created with:
  - `status = 'Not seen'`
  - `date_time_called = now`
  - `lastUpdated = now`
  - `user_email = session['email']`

### Call Dashboard

- Both home pages display the current user's calls as a flattened list.
- Each row links to `/citCallResponsesPage` regardless of whether the caller is a citizen or provider.

### Call Update by Caller

- `citCallResponsesPage` allows the owner-side workflow to:
  - update urgency
  - update description
  - update location
  - change status
  - resolve and delete the call
- Choosing `Resolved` deletes the call and all its responses instead of retaining a closed record.

### Call Response by Provider

- `callRespondPage` requires urgency, resolution, description, location, and message to caller.
- It creates a response record and also mutates the parent call's urgency and status.
- Optional provider response fields default to the literal string `"None"` if omitted.

## Status and Urgency Rules

### Status values observed

- `Not seen`
- `Seen`
- `Arrived`
- `NeedHelp`
- `NeedCriticalHelp`
- `Resolved`

### Status normalization currently implied

| Status | Status score |
| --- | --- |
| `Arrived` | `0.25` |
| `Seen` | `0.50` |
| `Not seen` | `0.75` |
| `NeedHelp` | `0.75` |
| `NeedCriticalHelp` | `1.00` |

`Resolved` is not part of the persisted status scoring table; it triggers deletion.

### Urgency scale observed

| Numeric value | Display label |
| --- | --- |
| `0` | `None` |
| `1` | `Minor` |
| `2` | `Medium` in forms, `Major` in some controller display mapping |
| `3` | `Major` |
| `4` | `Critical` |

The controller contains inconsistent label mapping for value `2`.

### Municipality urgency behavior

- Startup path attempts to insert zeroed urgency rows for every municipality.
- If the rows already exist, startup recalculates urgency by scanning all calls per municipality.
- Call creation increments the municipality urgency score in place.
- Provider response flow increments/decrements urgency based on changed status and urgency.
- Caller-side resolution subtracts call-count, status, and urgency contributions, then deletes the call.

## Municipality, Hub, and Chat Behavior

### Municipality pages

- `/municipalityCalls/{municipality_name}` is provider-facing and shows:
  - urgency rating
  - citizen call list
  - provider call list
  - hub list
  - municipality chat feed
- `/municipalityHubs/{municipality_name}` is citizen-facing and shows:
  - urgency rating
  - hub list

### Hubs

- A hub is keyed by provider email, so each provider can own at most one hub.
- Capacity values are stored as integers:
  - `1` = Under Capacity
  - `2` = Maximum/Max Capacity
  - `3` = Over Capacity
- Hub page supports create, update, and delete in one controller method.

### Chat

- `/chatPage` contains:
  - a global chat feed across all municipalities
  - a municipality-specific chat feed using `session['municipality']`
- Municipality chat can also be posted from `/municipalityCalls/{municipality_name}` through `/chatSubmit`.
- The chosen municipality for provider chat is mutable session state.

## Map and Search Behavior

- `vulnerabilityMap.xhtml` loads the Google Maps JavaScript API with a hardcoded API key.
- It fetches GeoJSON from `/get_geojson`.
- It injects urgency and hub data into the DOM as JSON strings.
- Search sends an XHR request to `/search`.
- Clicking a municipality on the map routes citizens to `/municipalityHubs/{municipality}` and providers to `/municipalityCalls/{municipality}`.

## Source References

- Controller routes and behavior: `TurboGearsPractice/setUp/rootController.py`
- Startup urgency recomputation: `TurboGearsPractice/main.py`
- Models and schema bootstrap: `TurboGearsPractice/setUp/myTables.py`
- Urgency weights: `TurboGearsPractice/setUp/urgencyRatingWeights.py`
