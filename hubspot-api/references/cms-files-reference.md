# HubSpot CMS, Files, Imports & Analytics Reference

## Blog Posts API

**Base path:** `/cms/v3/blogs/posts`
**Scope:** `content`

### Endpoints

```
GET    /cms/v3/blogs/posts              # List (with filtering, sorting, pagination)
GET    /cms/v3/blogs/posts/{postId}     # Get
POST   /cms/v3/blogs/posts              # Create
PATCH  /cms/v3/blogs/posts/{postId}     # Update (draft + live)
DELETE /cms/v3/blogs/posts/{postId}     # Delete
POST   /cms/v3/blogs/posts/clone        # Clone
```

### Draft Management

```
GET    /cms/v3/blogs/posts/{postId}/draft              # Get draft
PATCH  /cms/v3/blogs/posts/{postId}/draft              # Update draft only
POST   /cms/v3/blogs/posts/{postId}/draft/reset        # Reset draft to live
POST   /cms/v3/blogs/posts/{postId}/draft/push-live    # Push draft live
```

### Revisions

```
GET    /cms/v3/blogs/posts/{postId}/revisions                       # List
GET    /cms/v3/blogs/posts/{postId}/revisions/{revId}               # Get
POST   /cms/v3/blogs/posts/{postId}/revisions/{revId}/restore       # Restore
POST   /cms/v3/blogs/posts/{postId}/revisions/{revId}/restore-to-draft  # Restore to draft
```

### Publishing

```
POST /cms/v3/blogs/posts/schedule    # Schedule publish
```

### Multi-Language

```
POST /cms/v3/blogs/posts/multi-language/create-language-variation
POST /cms/v3/blogs/posts/multi-language/attach-to-lang-group
POST /cms/v3/blogs/posts/multi-language/detach-from-lang-group
PUT  /cms/v3/blogs/posts/multi-language/set-new-lang-primary
POST /cms/v3/blogs/posts/multi-language/update-languages
```

### Key Properties

- **Required for creation:** `name`, `contentGroupId`
- **Required for publishing:** `name`, `contentGroupId`, `slug`, `blogAuthorId`, `metaDescription`, `state: PUBLISHED`
- **Content:** `postBody`, `postSummary`, `htmlTitle`, `featuredImage`, `featuredImageAltText`
- **Metadata:** `tagIds`, `language`, `publishDate`, `state` (`DRAFT`, `SCHEDULED`, `PUBLISHED`)

### Filter Operators

`eq`, `ne`, `contains`, `icontains`, `lt`, `lte`, `gt`, `gte`, `startswith`, `in`, `nin`

---

## CMS Pages API

**Site pages:** `/cms/v3/pages/site-pages`
**Landing pages:** `/cms/v3/pages/landing-pages`
**Scope:** `content`

Both share same endpoint patterns as blog posts (CRUD, draft, revisions, scheduling, multi-language, A/B testing).

### A/B Testing

```
POST /cms/v3/pages/{type}/ab-test/create-variation
POST /cms/v3/pages/{type}/ab-test/end
```

**Required for creation:** `name`, `templatePath`
**Note:** `layoutSections` requires full object definitions (no partial updates). `url` field is auto-generated.

---

## CMS Source Code API (Templates)

**Base path:** `/cms/v3/source-code/{environment}/`
**Scope:** `content`

```
GET    /cms/v3/source-code/{env}/content/{path}    # Download file
GET    /cms/v3/source-code/{env}/metadata/{path}   # Get metadata
PUT    /cms/v3/source-code/{env}/content/{path}     # Upload file
POST   /cms/v3/source-code/{env}/validate/{path}    # Validate
DELETE /cms/v3/source-code/{env}/content/{path}     # Delete
POST   /cms/v3/source-code/extract/{path}           # Extract zip (async, up to 60s)
```

**Environments:** `draft` (unpublished), `published` (live)

**Supported files:** CSS, JS, JSON, HTML, TXT, MD, JPG, JPEG, PNG, GIF, MAP, SVG, TTF, WOFF, WOFF2, ZIP

---

## Files API

**Base path:** `/files/v3/files`
**Scopes:** `files`, `files.ui_hidden.read` (for hidden files)

### Endpoints

```
POST   /files/v3/files                                          # Upload (multipart/form-data)
POST   /files/v3/files/import-from-url/async                    # Import from URL
GET    /files/v3/files/import-from-url/async/tasks/{taskId}/status  # Check import status
GET    /files/v3/files/{fileId}                                 # Get details
GET    /files/v3/files/{fileId}/signed-url                      # Get signed URL (private files)
PUT    /files/v3/files/{fileId}                                 # Replace content
PATCH  /files/v3/files/{fileId}                                 # Update properties
DELETE /files/v3/files/{fileId}                                 # Mark deleted
DELETE /files/v3/files/{fileId}/gdpr-delete                     # Permanent GDPR delete (within 7 days)
```

### Upload Fields

- `file` (required) -- the file
- `options` (required) -- JSON with `access` (required) + optional `ttl` (1 day to 1 year)
- `folderId` OR `folderPath` (not both)
- `fileName` (optional)

### Access Levels

| Level | Description |
|-------|-------------|
| `PUBLIC_INDEXABLE` | Public, search-engine indexable |
| `PUBLIC_NOT_INDEXABLE` | Public, blocked from search engines |
| `PRIVATE` | Requires signed URL |

### Duplicate Detection

- **Scope:** `ENTIRE_PORTAL`, `EXACT_FOLDER`, `NONE`
- **Strategy:** `REJECT` or `RETURN_EXISTING`

### Folders

```
POST /files/v3/folders   # Create (requires name + parentFolderId or parentFolderPath)
```

---

## Imports API

**Endpoint:** `POST /crm/v3/imports` (multipart/form-data)
**Scope:** `crm.import`

### Request Structure

Two form fields:
1. `importRequest` (text) -- JSON configuration
2. `files` (file) -- CSV or Excel

### Config Example

```json
{
  "name": "Contact Import",
  "dateFormat": "DAY_MONTH_YEAR",
  "files": [{
    "fileName": "contacts.csv",
    "fileFormat": "CSV",
    "fileImportPage": {
      "hasHeader": true,
      "columnMappings": [{
        "columnObjectTypeId": "0-1",
        "columnName": "Email",
        "propertyName": "email",
        "columnType": "HUBSPOT_ALTERNATE_ID"
      }]
    }
  }]
}
```

### Column Types

| Type | Description |
|------|-------------|
| `STANDARD` | Regular data field |
| `HUBSPOT_OBJECT_ID` | Record's HubSpot ID |
| `HUBSPOT_ALTERNATE_ID` | Unique identifier (email, domain) |
| `FLEXIBLE_ASSOCIATION_LABEL` | Association labels |
| `ASSOCIATION_KEYS` | Same-object association IDs |
| `EVENT_TIMESTAMP` | Event participant timestamps |

### Limits

| Constraint | Value |
|-----------|-------|
| Rows/day | 80,000,000 |
| Per file | 1,048,576 rows or 512 MB (whichever first) |
| Concurrent imports | 3 (additional enter `DEFERRED` state) |

### Management

```
GET  /crm/v3/imports/                       # List all
GET  /crm/v3/imports/{importId}             # Status
GET  /crm/v3/imports/{importId}/errors      # View errors
POST /crm/v3/imports/{importId}/cancel      # Cancel
```

### Import States

`STARTED` -> `PROCESSING` -> `DONE` / `FAILED` / `CANCELED` / `DEFERRED`

**Note:** API imports appear in HubSpot import history but are NOT filterable as import sources in views, lists, reports, or workflows.

---

## Analytics API

### Traffic Analytics

```
GET /analytics/v2/reports/{breakdown_by}/{time_period}
```

**Breakdown:** traffic source, geolocation
**Time periods:** `/totals/totals`, `/sources/total`, `/sources/daily`, weekly, monthly

**Query params:** `start`/`end` (YYYYMMDD format), `d1`/`d2` (drilldown), `f` (filter by source), `sort`

**Metrics:** `visits`, `contacts`, `sessionToContactRate`, `pageviewsPerSession`

### Custom Events (Behavioral Tracking)

```javascript
var _hsq = window._hsq = window._hsq || [];

// Track custom behavioral event
_hsq.push(['trackCustomBehavioralEvent', {
  name: 'eventname',
  properties: { key: 'value' }
}]);
```

**Requirements:** Marketing Hub Professional+ (Pro: 10M events/month, Enterprise: 30M)
