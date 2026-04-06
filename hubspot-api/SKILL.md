---
name: hubspot-api
description: HubSpot API integration reference. Use when working with HubSpot CRM objects (contacts, companies, deals, tickets), associations, properties, pipelines, search, marketing emails, forms, lists, workflows, webhooks, timeline events, conversations, files, imports, analytics, UI extensions, or any HubSpot API code. Triggers on HubSpot, hubapi, CRM API, HubSpot contacts, deals, associations, HubSpot webhook, HubSpot OAuth, private app, marketing email, transactional email, HubSpot forms, HubSpot lists, HubSpot workflows, CRM search, HubSpot SDK.
---

# HubSpot API Integration

HubSpot is a CRM platform with APIs for contacts, companies, deals, tickets, marketing, automation, and more. Base URL: `https://api.hubapi.com/`. APIs are transitioning to date-based versioning (`/YYYY-MM/`); v3 remains the current stable version for most endpoints.

## When to Use

- Building or modifying HubSpot API integrations
- CRUD operations on CRM objects (contacts, companies, deals, tickets, custom objects)
- Managing associations between CRM records
- Creating/updating properties and pipelines
- Searching/filtering CRM records
- Sending marketing or transactional emails
- Processing webhooks from HubSpot
- Building HubSpot apps (OAuth, UI extensions, workflow actions)
- Importing/exporting data in bulk
- Logging engagements (emails, calls, meetings, notes, tasks)

## Authentication

| Method | Use Case | Token Expiry |
|--------|----------|-------------|
| **Private App** | Single-account, internal tools | Never expires (static bearer token) |
| **OAuth 2.0** | Multi-account, marketplace apps | 30 min (refresh token long-lived) |

Both use: `Authorization: Bearer YOUR_TOKEN`

**OAuth flow:** Auth code grant -> exchange code at `POST /oauth/v1/token` -> refresh via `grant_type=refresh_token`. API keys deprecated since 2022.

## Rate Limits

| Tier | Burst (per 10s) | Daily |
|------|-----------------|-------|
| Free/Starter | 100/app | 250,000/account |
| Pro | 190/app | 625,000/account |
| Enterprise | 190/app | 1,000,000/account |
| OAuth public apps | 110/account | -- |
| **CRM Search** | **5/second** | -- |

Response headers: `X-HubSpot-RateLimit-Remaining`, `X-HubSpot-RateLimit-Daily-Remaining`. On 429: honor `Retry-After`, use exponential backoff with jitter.

## CRM Object CRUD Pattern

All objects follow the same REST pattern:

```
GET    /crm/v3/objects/{type}              # List
GET    /crm/v3/objects/{type}/{id}         # Get by ID
GET    /crm/v3/objects/{type}/{val}?idProperty={prop}  # Get by unique prop
POST   /crm/v3/objects/{type}              # Create
PATCH  /crm/v3/objects/{type}/{id}         # Update
DELETE /crm/v3/objects/{type}/{id}         # Archive
POST   /crm/v3/objects/{type}/batch/create  # Batch (max 100; contacts: 10)
POST   /crm/v3/objects/{type}/batch/read
POST   /crm/v3/objects/{type}/batch/update
POST   /crm/v3/objects/{type}/batch/upsert  # Create-or-update by idProperty
POST   /crm/v3/objects/{type}/batch/archive
POST   /crm/v3/objects/{type}/search       # Search (max 10,000 results)
```

Where `{type}` = `contacts`, `companies`, `deals`, `tickets`, `line_items`, `products`, or custom object ID.

**Query params:** `properties`, `propertiesWithHistory`, `associations`, `limit`, `after`

## Search API

```json
{
  "filterGroups": [{
    "filters": [{ "propertyName": "email", "operator": "EQ", "value": "x@y.com" }]
  }],
  "properties": ["firstname", "lastname"],
  "sorts": [{ "propertyName": "createdate", "direction": "DESCENDING" }],
  "limit": 100, "after": 0
}
```

Max 5 filterGroups (OR), 6 filters each (AND). Operators: `EQ`, `NEQ`, `LT`, `LTE`, `GT`, `GTE`, `BETWEEN`, `IN`, `NOT_IN`, `HAS_PROPERTY`, `NOT_HAS_PROPERTY`, `CONTAINS_TOKEN`, `NOT_CONTAINS_TOKEN`. Rate: 5 req/s.

## Pagination

Cursor-based. Continue until no `paging.next` in response:

```json
{ "results": [...], "paging": { "next": { "after": "cursor_token" } } }
```

## Error Handling

```json
{
  "status": "error",
  "message": "Human readable details",
  "errors": [{ "message": "...", "code": "PROPERTY_DOESNT_EXIST" }],
  "category": "VALIDATION_ERROR",
  "correlationId": "abc123"
}
```

Key codes: 400 (validation), 401 (auth), 403 (scopes), 404 (not found), 409 (conflict/duplicate), 429 (rate limit), 5xx (retry with backoff).

## Official SDKs

| Language | Package | Auto-pagination |
|----------|---------|-----------------|
| Node.js | `@hubspot/api-client` | `getAll()` |
| Python | `hubspot-api-client` | `get_all()` |
| Ruby | `hubspot-api-client` | `get_all` |
| PHP | `hubspot/api-client` | `getAll()` |

All SDKs include built-in rate limit handling and retry logic.

## Reference Files

| Topic | Reference |
|-------|-----------|
| CRM objects, associations, properties, pipelines, search, owners | [crm-reference](references/crm-reference.md) |
| Marketing emails, transactional email, forms, campaigns, lists | [marketing-reference](references/marketing-reference.md) |
| Engagements (emails, calls, meetings, notes, tasks, communications) | [engagements-reference](references/engagements-reference.md) |
| Webhooks (v3 push, v4 journal), webhook signatures, retries | [webhooks-reference](references/webhooks-reference.md) |
| Apps, OAuth, UI extensions, workflow actions, timeline events | [extensions-reference](references/extensions-reference.md) |
| CMS (blog posts, pages, templates), files API, imports, analytics | [cms-files-reference](references/cms-files-reference.md) |
| Conversations API (inboxes, threads, messages) | [conversations-reference](references/conversations-reference.md) |

## Best Practices

1. **Use batch endpoints** -- up to 100 records/call (10 for contacts)
2. **Request only needed properties** via `properties` param
3. **Use `upsert`** instead of separate create/update to avoid duplicates
4. **Use webhooks** over polling -- webhook calls don't count against rate limits
5. **Cache** owners, pipelines, property definitions locally
6. **Lifecycle stage** can only advance forward; clear first to move backward
7. **Line items** belong to ONE parent only (deal OR quote, not both)
8. **Use owner `id`** (not `userId`) for `hubspot_owner_id`
9. **Batch responses** may return 207 Multi-Status; check individual results
10. **Search indexing delay** -- newly created records take seconds to appear
