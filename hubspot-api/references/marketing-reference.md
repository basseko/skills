# HubSpot Marketing API Reference

## Marketing Emails API

**Base path:** `/marketing/v3/emails`
**Scopes:** `content`, `marketing-email`, `transactional-email`

### Endpoints

```
POST   /marketing/v3/emails              # Create
GET    /marketing/v3/emails              # List
GET    /marketing/v3/emails/{emailId}    # Get
PATCH  /marketing/v3/emails/{emailId}    # Update
DELETE /marketing/v3/emails/{emailId}    # Delete
```

**Required for creation:** `name`, `subject`, `templatePath`
**Optional:** `businessUnitId`, `folderIdV2`

**Note:** Cannot create/retrieve sales emails -- use Engagements Email API instead. Four types: regular, automated, blog, RSS.

---

## Transactional / Single-Send API

**Endpoint:** `POST /marketing/v3/transactional/single-email/send`
**Status check:** `GET /marketing/v3/email/send-statuses/{statusId}`

### Request Body

```json
{
  "emailId": 12345,
  "message": {
    "to": "recipient@example.com",
    "from": "sender@yourdomain.com",
    "cc": ["cc@example.com"],
    "bcc": ["bcc@example.com"],
    "replyTo": ["reply@example.com"],
    "sendId": "unique-send-id"
  },
  "contactProperties": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "customProperties": {
    "order_number": "12345"
  }
}
```

- `contactProperties` -- sets contact record fields, accessible as `{{ contact.NAME }}`
- `customProperties` -- template variables, accessible as `{{ custom.PROPERTY_NAME }}`
- Contacts auto-created when email doesn't exist
- CC'd contacts are NOT tracked
- From addresses must use connected sending domains

### Send Status Values

`SENT`, `QUEUED`, `PORTAL_SUSPENDED`, `INVALID_TO_ADDRESS`, `BLOCKED_DOMAIN`, `PREVIOUSLY_BOUNCED`, `PREVIOUS_SPAM`, `INVALID_FROM_ADDRESS`, `MISSING_CONTENT`, `MISSING_TEMPLATE_PROPERTIES`

### SMTP API

- **Servers:** `smtp.hubapi.com` (non-EU), `smtp-eu1.hubapi.com` (EU)
- **Ports:** 25/587 (STARTTLS) or 465 (TLS)
- **Token endpoints:** CRUD at `/marketing/v3/transactional/smtp-tokens/`
- **Expiry:** Tokens expire after 12 months

---

## Forms API

**Base path:** `/marketing/v3/forms`
**Scope:** `forms`

### Management Endpoints

```
POST   /marketing/v3/forms              # Create
GET    /marketing/v3/forms              # List
GET    /marketing/v3/forms/{formId}     # Get
PATCH  /marketing/v3/forms/{formId}     # Update
DELETE /marketing/v3/forms/{formId}     # Delete
```

### Form Types

| Type | Description |
|------|-------------|
| `hubspot` | Standard forms (default) |
| `captured` | Auto-created from tracked external HTML forms |
| `flow` | Pop-up forms |
| `blog_comment` | Auto-generated for blog comments |

### Submission Endpoints

```
# Authenticated
POST /submissions/v3/integration/secure/submit/{portalId}/{formGuid}

# Unauthenticated (rate limit: 50 req/10s)
POST /submissions/v3/integration/submit/{portalId}/{formGuid}
```

### Submission Body

```json
{
  "fields": [
    { "objectTypeId": "0-1", "name": "email", "value": "user@example.com" },
    { "objectTypeId": "0-1", "name": "firstname", "value": "Jane" }
  ],
  "submittedAt": 1617000000000,
  "context": {
    "hutk": "cookie_value",
    "ipAddress": "1.2.3.4",
    "pageName": "Contact Us",
    "pageUri": "https://example.com/contact"
  },
  "legalConsentOptions": {}
}
```

Up to 1000 fields per submission. API rejects submissions with fields not on the form or missing required fields.

---

## Marketing Campaigns API

**Base path:** `/marketing/v3/campaigns`
**Scopes:** `marketing.campaigns.read`, `marketing.campaigns.write`
**Requires:** Marketing Hub Professional+

### Endpoints

```
POST   /marketing/v3/campaigns                   # Create
GET    /marketing/v3/campaigns                   # Search/list
GET    /marketing/v3/campaigns/{campaignGuid}    # Get
PATCH  /marketing/v3/campaigns/{campaignGuid}    # Update
DELETE /marketing/v3/campaigns/{campaignGuid}    # Delete
```

### Asset Management

```
GET    /marketing/v3/campaigns/{guid}/assets/{assetType}           # List assets
PUT    /marketing/v3/campaigns/{guid}/assets/{assetType}/{assetId} # Associate
DELETE /marketing/v3/campaigns/{guid}/assets/{assetType}/{assetId} # Disassociate
```

**Supported asset types (27):** `AD_CAMPAIGN`, `BLOG_POST`, `CALL`, `CTA`, `EXTERNAL_WEB_URL`, `FORM`, `LANDING_PAGE`, `MARKETING_EMAIL`, `MARKETING_EVENT`, `SOCIAL_BROADCAST`, `SITE_PAGE`, `AUTOMATION_PLATFORM_FLOW`, and more.

### Campaign Properties

**Writable:** `hs_name` (max 256), `hs_start_date`, `hs_end_date` (YYYY-MM-DD), `hs_notes`, `hs_audience`, `hs_currency_code`, `hs_campaign_status` (`planned`, `in_progress`, `active`, `paused`, `completed`), `hs_utm` (max 256)

**Read-only:** `hs_owner`, `hs_created_by_user_id`, `hs_object_id`, `hs_budget_items_sum_amount`, `hs_spend_items_sum_amount`

---

## Marketing Events API

**Base path:** `/marketing/v3/marketing-events`
**Scopes:** `crm.objects.marketing_events.read`, `crm.objects.marketing_events.write`

### Event CRUD

```
POST   /marketing/v3/marketing-events/events        # Create
GET    /marketing/v3/marketing-events                # List
GET    /marketing/v3/marketing-events/{objectId}     # Get
PATCH  /marketing/v3/marketing-events/{objectId}     # Update
POST   /marketing/v3/marketing-events/events/upsert  # Upsert
DELETE /marketing/v3/marketing-events/{objectId}     # Delete
```

**Properties:** `eventName`, `eventType`, `eventOrganizer`, `eventDescription`, `eventUrl`, `eventCancelled`, `eventStartTime`, `eventEndTime` (ISO 8601)

### Attendance Tracking

```
# By contact ID
POST /marketing/v3/marketing-events/attendance/{externalEventId}/{subscriberState}/create

# By email (auto-creates contact)
POST /marketing/v3/marketing-events/attendance/{externalEventId}/{subscriberState}/email-create

# Mark event complete
POST /marketing/v3/marketing-events/events/{externalEventId}/complete
```

**Subscriber states:** `REGISTERED`, `ATTENDED`, `CANCELLED`, `NO_SHOW`

### ID Types

- **ObjectId:** accessible by any authenticated app
- **External IDs (externalEventId + externalAccountId):** restricted to originating app only

---

## Lists (Segments) API

**Base path:** `/crm/v3/lists`
**Scopes:** `crm.lists.read`, `crm.lists.write`
**Note:** Legacy v1 lists API sunset April 30, 2026.

### Processing Types

| Type | Behavior |
|------|----------|
| **MANUAL** | Records added/removed only via API or manual action |
| **DYNAMIC** | Auto-updates based on filter criteria |
| **SNAPSHOT** | Filters applied at creation; subsequent changes manual only |

### Core Endpoints

```
POST   /crm/v3/lists                                    # Create (requires name, objectTypeId, processingType)
GET    /crm/v3/lists/{listId}                           # Get by ID
GET    /crm/v3/lists/object-type-id/{typeId}/name/{name}  # Get by name
GET    /crm/v3/lists?listIds=940&listIds=938            # Get multiple
POST   /crm/v3/lists/search                             # Search
PUT    /crm/v3/lists/{listId}/update-list-name          # Rename
PUT    /crm/v3/lists/{listId}/update-list-filters       # Update filters (DYNAMIC/SNAPSHOT)
DELETE /crm/v3/lists/{listId}                           # Delete
PUT    /crm/v3/lists/{listId}/restore                   # Restore (within 90 days)
```

### Membership Management

```
GET    /crm/v3/lists/{listId}/memberships                    # Get all members
PUT    /crm/v3/lists/{listId}/memberships/add                # Add (MANUAL/SNAPSHOT only)
PUT    /crm/v3/lists/{listId}/memberships/remove             # Remove specific
PUT    /crm/v3/lists/{listId}/memberships/add-and-remove     # Simultaneous add/remove
PUT    /crm/v3/lists/{listId}/memberships/add-from/{srcId}   # Bulk transfer (100K limit)
DELETE /crm/v3/lists/{listId}/memberships                    # Remove all
```

**Key:** DYNAMIC lists cannot have members manually added/removed. Supports contacts, deals, companies, and custom objects.

---

## Workflows API (Beta)

**Base path:** `/automation/v4/flows`
**Scope:** `automation`

### Endpoints

```
POST   /automation/v4/flows              # Create
GET    /automation/v4/flows              # List (summary)
GET    /automation/v4/flows/{flowId}     # Get details
POST   /automation/v4/flows/batch/read   # Batch read
PUT    /automation/v4/flows/{flowId}     # Update
DELETE /automation/v4/flows/{flowId}     # Delete
```

### Workflow Types

- `CONTACT_FLOW` -- for contacts
- `PLATFORM_FLOW` -- for other objects

### Update Requirements

When using PUT:
- **Must include** current `revisionId` and workflow `type`
- **Must omit** `createdAt`, `updatedAt`, `dataSources`
- Data from GET not included in PUT **will be removed** (not preserved)

**Warning:** Deleted workflows cannot be restored via API (requires HubSpot Support).
