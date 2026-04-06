# HubSpot Apps, Extensions & Timeline Events Reference

## App Types

| Auth Model | Use Case | Webhooks v4 | Marketplace |
|------------|----------|-------------|-------------|
| Private App (static token) | Internal, single-account | No | No |
| OAuth (Private) | Multi-account, private | Yes | No |
| OAuth (Marketplace) | Public distribution | Yes | Yes |

**Private apps** cannot use: Webhooks API, Timeline Events, or Marketplace listing.

---

## OAuth 2.0 Flow

### Authorization Code Grant

1. Redirect user to HubSpot with `client_id`, `redirect_uri`, `scopes`
2. User grants access, HubSpot redirects with `code` param
3. Exchange code for tokens:

```
POST https://api.hubapi.com/oauth/v1/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=AUTH_CODE
&redirect_uri=YOUR_REDIRECT_URI
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
```

**Response:**
```json
{
  "access_token": "...",
  "refresh_token": "...",
  "expires_in": 1800,
  "token_type": "bearer"
}
```

### Refresh Flow

```
POST https://api.hubapi.com/oauth/v1/token
grant_type=refresh_token
&refresh_token=REFRESH_TOKEN
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
```

- Access tokens expire in **30 minutes**
- Refresh tokens are long-lived (valid until revoked or app uninstalled)
- Plan for access token sizes up to **512 characters**

### Token Metadata

```
GET /oauth/v1/access-tokens/{token}
```

Returns: user email, Hub ID, scopes, expiry.

---

## UI Extensions (App Cards)

Modern replacement for legacy CRM cards (deprecated June 2025, sunset Oct 2026).

### Key Features

- React-based rendering within HubSpot's native UX
- Placement: record middle panes, right sidebars, preview panels, Help Desk sidebar
- Data access via `hubspot.fetch()` and GraphQL
- Built and deployed via HubSpot CLI

### Project Structure

```
/src/app/
  app.json                    # App manifest (scopes, extensions)
  /extensions/                # React card components (JSX/TSX)
  /functions/                 # Serverless backend functions
  serverless.json             # Function mapping
  fulfillment-card.json       # Card definition
```

### Card Definition Example

```json
{
  "type": "crm-card",
  "location": "crm.record.tab",
  "objectTypes": ["companies", "contacts", "deals"],
  "module": { "file": "card-frontend.jsx" }
}
```

### HubSpot CLI Commands

```bash
hs get-started          # Scaffold starter app
hs project create       # New project
hs project install-deps # Install dependencies
hs project dev          # Local dev server
hs project upload       # Deploy to HubSpot
```

### Requirements

Sales or Service Hub Enterprise, HubSpot CLI, Node.js

---

## Custom Workflow Actions

Extend workflows with external service integrations via webhook-based actions.

### Configuration

Defined as `*-hsmeta.json` files in `/src/app/workflow-actions/`:

| Field | Purpose |
|-------|---------|
| `uid` | Unique identifier within app |
| `actionUrl` | HTTPS endpoint receiving execution POSTs |
| `objectTypes` | Compatible CRM objects (CONTACT, COMPANY, DEAL, TICKET) |
| `inputFields` | User-configurable parameters |
| `outputFields` | Values returned for downstream steps |
| `labels` | Localized UI text (English required) |
| `published` | `true` to expose to end users |

### Input Field Types

- `STATIC_VALUE` -- user-entered data
- `OBJECT_PROPERTY` -- dynamic values from enrolled objects

### Functions

JavaScript for request/response transformation:
- `PRE_ACTION_EXECUTION` -- modify request before sending
- `PRE_FETCH_OPTIONS` -- transform option-fetch requests
- `POST_FETCH_OPTIONS` -- process fetched options

**Scope:** `automation`
**Signature:** Uses `X-HubSpot-Signature` v2

---

## Timeline Events API (v3)

Display external system data on CRM record activity timelines.

**Supported objects:** Contacts, Companies, Deals, Tickets
**Authentication:** OAuth 2.0 access tokens **only** (not private apps or developer keys)

### Event Templates

- Max **750 templates per app**, **500 tokens per template**
- Templates use **Markdown** for formatting, **Handlebars** for dynamic content
- `headerTemplate` (one-line summary) + `detailTemplate` (expanded view)

### Endpoints

```
POST /crm/v3/timeline/{appId}/event-templates    # Create template
POST /crm/v3/timeline/events                      # Create event
POST /crm/v3/timeline/events/batch/create         # Batch create
```

### Token Types

`string`, `number`, `enumeration`, `date` (Unix ms or ISO 8601)

Tokens can map to CRM properties via `objectPropertyName` for **property stamping** (update contact properties during event creation).

### Object Association

- **Contacts:** by `email` (auto-creates if nonexistent), `objectId`, or `utk`
- **Companies/Deals/Tickets:** by `objectId` only

### Extra Data

Arbitrary JSON via `extraData` attribute, accessible only in detail templates.

### Size Limits

- Event instance ID: 500 bytes max
- Individual property/token: 510 KB max
- Total event instance: 1 MB max

**Important:** Events are **immutable** -- cannot be modified after creation.

---

## Calling Extensions SDK

**Package:** `@hubspot/calling-extensions-sdk`

### SDK Methods

| Method | Purpose |
|--------|---------|
| `extensions.initialized(payload)` | Soft phone ready |
| `extensions.userLoggedIn()` | User logged in |
| `extensions.userLoggedOut()` | User logged out |
| `extensions.outgoingCall(payload)` | Outgoing call started |
| `extensions.incomingCall()` | Incoming call |
| `extensions.callAnswered()` | Call connected |
| `extensions.callEnded()` | Call terminated |
| `extensions.callCompleted(payload)` | Call completed with data |

### Event Handlers

| Handler | Trigger |
|---------|---------|
| `onReady` | HubSpot ready for communication |
| `onDialNumber` | User initiates call from CRM |
| `onEndCall` | User ends call from HubSpot UI |
| `onCreateEngagementSucceeded` | Engagement created |
| `onCreateEngagementFailed` | Engagement creation failed |

---

## Official SDKs

### Node.js (`@hubspot/api-client`)

```javascript
const hubspot = require('@hubspot/api-client');
const client = new hubspot.Client({ accessToken: 'TOKEN' });

// Create contact
await client.crm.contacts.basicApi.create({ properties: { firstname: 'John' } });

// Search
await client.crm.contacts.searchApi.doSearch({ filterGroups: [...], limit: 100 });

// Auto-pagination
const all = await client.crm.contacts.getAll();
```

Rate limiting: default 9 req/s, 6 concurrent. Search: 550ms min between requests, 3 concurrent max. Configurable retries (0-6) for 429/5xx.

### Python (`hubspot-api-client`)

```python
from hubspot import HubSpot
client = HubSpot(access_token='token')

# Create
client.crm.contacts.basic_api.create(SimplePublicObjectInputForCreate(properties={...}))

# Auto-pagination
client.crm.contacts.basic_api.get_all()

# Direct API request for unwrapped endpoints
client.api_request(method='GET', path='/some/endpoint')
```

Webhook validation: `Signature.is_valid()`. Configurable `urllib3.util.retry.Retry`.

### Ruby (`hubspot-api-client`)

```ruby
client = Hubspot::Client.new(access_token: 'token')
contacts = client.crm.contacts.basic_api.get_page
all = client.crm.contacts.basic_api.get_all
```

### PHP (`hubspot/api-client`)

```php
$client = \HubSpot\Factory::createWithAccessToken('token');
$contacts = $client->crm()->contacts()->basicApi()->getPage();
```

All SDKs target v3 API, support auto-pagination, and provide `apiRequest()` for unwrapped endpoints.

---

## Marketplace Distribution

- Apps on v2025.2+ are **capped at 25 installs** until listed on Marketplace
- Solution Partners: up to 100 private customers
- Regular partners: up to 10 private customers

## API Versioning (2025-2026)

- Transitioning to **date-based versioning**: `/YYYY-MM/` (e.g., `/2026-03/`)
- Breaking changes: only twice yearly (March and September)
- Support window: 18 months minimum per version
- Beta: `/YYYY-MM-beta/` suffix
- Current v3/v4 APIs remain functional until EOL
