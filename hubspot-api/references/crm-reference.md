# HubSpot CRM API Reference

## Object Type IDs

| Object | Type ID | Endpoint slug |
|--------|---------|---------------|
| Contacts | 0-1 | `contacts` |
| Companies | 0-2 | `companies` |
| Deals | 0-3 | `deals` |
| Tickets | 0-5 | `tickets` |
| Products | 0-7 | `products` |
| Line Items | 0-8 | `line_items` |
| Quotes | 0-14 | `quotes` |
| Tasks | 0-27 | `tasks` |
| Notes | 0-46 | `notes` |
| Meetings | 0-47 | `meetings` |
| Calls | 0-48 | `calls` |
| Emails | 0-49 | `emails` |
| Invoices | 0-53 | `invoices` |
| Orders | 0-123 | `orders` |
| Users | 0-115 | `users` |
| Leads | 0-136 | `leads` |
| Custom Objects | 2-XXX | use objectTypeId |

---

## Contacts

**Scopes:** `crm.objects.contacts.read`, `crm.objects.contacts.write`

**Required for creation:** At least one of `email`, `firstname`, `lastname` (email recommended as unique ID).

**Key properties:** `email`, `firstname`, `lastname`, `phone`, `mobilephone`, `jobtitle`, `lifecyclestage`, `hubspot_owner_id`, `hs_additional_emails`, `hs_pinned_engagement_id`

**Lifecycle stage values:** `subscriber`, `lead`, `marketingqualifiedlead`, `salesqualifiedlead`, `opportunity`, `customer`

**Critical:** Lifecycle stage can only advance forward. To move backward, clear it first (set to `""`), then set the new value.

---

## Companies

**Scopes:** `crm.objects.companies.read`, `crm.objects.companies.write`

**Required:** At least one of `name`, `domain`

**Key properties:** `name`, `domain`, `industry`, `phone`, `city`, `state`, `hs_additional_domains` (semicolon-separated: `"d1.com; d2.com"`), `lifecyclestage`

---

## Deals

**Scopes:** `crm.objects.deals.read`, `crm.objects.deals.write`

**Required:** `dealname`, `dealstage` (internal stage ID, not display name), `pipeline` (required if multiple pipelines exist)

**Key properties:** `dealname`, `amount`, `closedate` (ISO 8601), `pipeline`, `dealstage`, `hubspot_owner_id`, `hs_all_collaborator_owner_ids` (semicolon-delimited)

**Create example:**
```json
{
  "properties": {
    "amount": "1500.00",
    "closedate": "2025-12-07T16:50:06.678Z",
    "dealname": "New deal",
    "pipeline": "default",
    "dealstage": "contractsent",
    "hubspot_owner_id": "910901"
  },
  "associations": [{
    "to": { "id": 201 },
    "types": [{ "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 5 }]
  }]
}
```

---

## Tickets

**Scopes:** `tickets`

**Required:** `subject`, `hs_pipeline_stage` (internal ID number)

**Key properties:** `subject`, `hs_pipeline`, `hs_pipeline_stage`, `hs_ticket_priority` (`LOW`, `MEDIUM`, `HIGH`)

---

## Line Items

**Scopes:** `crm.objects.line_items.read`, `crm.objects.line_items.write`

**Key properties:** `name`, `quantity`, `price`, `amount`, `hs_sku`, `hs_product_id`, `hs_line_item_currency_code`, `hs_recurring_billing_start_date`, `recurringbillingfrequency`

**Constraints:**
- Belong to a **single parent** only (one deal OR one quote, not both)
- Prices cannot be negative
- Term accepts ISO-8601 duration format (`P3M` = 3 months)
- Deleting parent cascades to its line items

---

## Products

**Scopes:** `crm.objects.products.read`, `crm.objects.products.write`

**Key properties:** `name`, `price`, `hs_sku`, `description`, `hs_cost_of_goods_sold`, `hs_recurring_billing_period`

**Critical:** Products **cannot** associate directly with deals/quotes. Create a **Line Item** as intermediary, linking via `hs_product_id`.

---

## Custom Objects (Enterprise only)

### Schema Endpoints

```
POST   /crm/v3/schemas              # Create schema
GET    /crm/v3/schemas              # List schemas
GET    /crm/v3/schemas/{id}         # Get schema
PATCH  /crm/v3/schemas/{id}         # Update schema
DELETE /crm/v3/schemas/{type}       # Delete schema (all instances must be deleted first)
```

**Schema constraints:** `name` and `labels` are **immutable after creation**. Max 10 unique-value properties per object.

**Records:** Once schema exists, use standard `/crm/v3/objects/{objectTypeId}` pattern.

**Associations:** Custom objects auto-associate with emails, meetings, notes, tasks, calls, conversations. Define custom associations via:
```
POST /crm/v3/schemas/{objectTypeId}/associations
```

---

## Associations API (v4)

Associations define relationships between records. V4 is current standard.

### Concepts

- **Unlabeled:** Default relationship (e.g., contact is associated with company)
- **Labeled:** Describes relationship type (e.g., "Primary Contact", "Billing Contact")
- **Directional:** Contact->Company uses different typeId than Company->Contact
- **Categories:** `HUBSPOT_DEFINED` (built-in) or `USER_DEFINED` (custom)

### Key Association Type IDs

| Relationship | typeId |
|-------------|--------|
| Contact -> Company (unlabeled) | 279 |
| Contact -> Company (primary) | 1 |
| Contact -> Deal | 4 |
| Company -> Deal | 342 |
| Company -> Deal (primary) | 6 |
| Contact -> Ticket | 15 |
| Line Item -> Deal | 20 |

### Endpoints

```
# Create unlabeled
PUT /crm/v4/objects/{from}/{fromId}/associations/default/{to}/{toId}

# Create labeled
PUT /crm/v4/objects/{from}/{fromId}/associations/{to}/{toId}
Body: [{ "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 279 }]

# Batch create (unlabeled, max 2000)
POST /crm/v4/associations/{from}/{to}/batch/associate/default

# Batch create (labeled, max 2000)
POST /crm/v4/associations/{from}/{to}/batch/create

# Read associations for a record
GET /crm/v4/objects/{from}/{id}/associations/{to}

# Batch read (max 1000 inputs)
POST /crm/v4/associations/{from}/{to}/batch/read

# Delete all associations between two records
DELETE /crm/v4/objects/{from}/{fromId}/associations/{to}/{toId}

# Delete specific labels only
POST /crm/v4/associations/{from}/{to}/batch/labels/archive

# Get custom label definitions
GET /crm/v4/associations/{from}/{to}/labels
```

**Important:** Deleting the default unlabeled association removes ALL labels between those two records.

---

## Properties API

### Endpoints

```
POST   /crm/v3/properties/{objectType}                  # Create
GET    /crm/v3/properties/{objectType}                  # List all
GET    /crm/v3/properties/{objectType}/{propertyName}   # Get one
PATCH  /crm/v3/properties/{objectType}/{propertyName}   # Update
DELETE /crm/v3/properties/{objectType}/{propertyName}   # Delete
```

### Type System

| type | Valid fieldTypes |
|------|-----------------|
| `bool` | `booleancheckbox`, `calculation_equation` |
| `enumeration` | `booleancheckbox`, `checkbox`, `radio`, `select`, `calculation_equation` |
| `date` | `date` |
| `datetime` | `date` |
| `string` | `file`, `text`, `textarea`, `calculation_equation`, `html`, `phonenumber` |
| `number` | `number`, `calculation_equation` |

### Create Example

```json
{
  "groupName": "contactinformation",
  "name": "favorite_food",
  "label": "Favorite Food",
  "type": "string",
  "fieldType": "text"
}
```

### Unique Identifier Properties

Up to 10 per object. Set `hasUniqueValue: true`. Then retrieve records by: `/crm/v3/objects/deals/{value}?idProperty=system_a_unique`

### Setting Property Values

- **Date:** ISO 8601 (`YYYY-MM-DD`) or Unix ms
- **Datetime:** ISO 8601 with time or Unix ms
- **Boolean checkbox:** `true` or `false`
- **Multi-select:** Prefix with semicolon to append: `";BUDGET_HOLDER;END_USER"`
- **Owner:** Use owner `id` (not `userId`)
- **Clear value:** Set to empty string: `"firstname": ""`

### Calculation Properties

Use `fieldType: "calculation_equation"` with `calculationFormula`. Supports: `+`, `-`, `*`, `/`, comparisons, `if/elseif/else/endif`, `max()`, `min()`, `contains()`, `concatenate()`.

**Warning:** Calculation properties created via API cannot be edited in HubSpot UI.

---

## Pipelines API

### Supported Objects

Deals, Tickets, Leads, Appointments, Courses, Listings, Orders, Services, Custom Objects (Enterprise)

### Endpoints

```
POST   /crm/v3/pipelines/{objectType}                          # Create
GET    /crm/v3/pipelines/{objectType}                          # List
GET    /crm/v3/pipelines/{objectType}/{pipelineId}             # Get
PATCH  /crm/v3/pipelines/{objectType}/{pipelineId}             # Update
PUT    /crm/v3/pipelines/{objectType}/{pipelineId}             # Replace
DELETE /crm/v3/pipelines/{objectType}/{pipelineId}             # Delete

# Stages
POST   /crm/v3/pipelines/{objectType}/{pipelineId}/stages
GET    /crm/v3/pipelines/{objectType}/{pipelineId}/stages
PATCH  /crm/v3/pipelines/{objectType}/{pipelineId}/stages/{stageId}
DELETE /crm/v3/pipelines/{objectType}/{pipelineId}/stages/{stageId}

# Audit
GET    /crm/v3/pipelines/{objectType}/{pipelineId}/audit
GET    /crm/v3/pipelines/{objectType}/{pipelineId}/stages/{stageId}/audit
```

**Stage limits:** Deals/Tickets/Custom: 100 stages max. Others: 30 stages max.

**Stage metadata:** Deals require `probability` (0.0-1.0). Tickets accept optional `ticketState` (`OPEN`/`CLOSED`).

**Delete with validation:** `?validateReferencesBeforeDelete=true`

---

## Owners API (Read-only)

```
GET /crm/v3/owners          # List all (scope: crm.objects.owners.read)
GET /crm/v3/owners/{ownerId}
```

**Critical:** Use `id` (not `userId`) when setting `hubspot_owner_id` on records. `userId` causes errors.

Response includes: `id`, `userId`, `email`, `firstName`, `lastName`, `teams[]`, `archived`

---

## Search API Details

### Searchable Default Properties (for `query` param)

- **Contacts:** firstname, lastname, email, phone, hs_additional_emails, company
- **Companies:** website, phone, name, domain
- **Deals:** dealname, pipeline, dealstage, description
- **Products:** name, description, price, hs_sku

### Association Searching

```json
{
  "filterGroups": [{
    "filters": [{
      "propertyName": "associations.contact",
      "operator": "EQ",
      "value": "123"
    }]
  }]
}
```

Note: Custom object associations NOT supported via search.

### Constraints

| Limit | Value |
|-------|-------|
| Rate | 5 req/s per account |
| Query string | 3,000 chars max |
| Total results | 10,000 max |
| Page size | 200 max |
| Default page size | 10 |
| Sort rules | 1 per request |
| filterGroups | 5 max (OR logic) |
| Filters per group | 6 max (AND logic) |

**Indexing delay:** Newly created/updated records take a few seconds to appear.
