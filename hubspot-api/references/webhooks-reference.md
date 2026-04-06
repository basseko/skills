# HubSpot Webhooks API Reference

HubSpot has three webhook approaches: Classic (v3 push), Journal (v4 pull), and Generic (beta).

---

## Classic Webhooks (v3 -- Push Model)

HubSpot POSTs events to your `targetUrl`. Requires a public HubSpot app (not private apps).

### Configuration

```
PUT /webhooks/v3/{appId}/settings
```

```json
{
  "targetUrl": "https://your-endpoint.com/webhooks/hubspot",
  "throttling": { "maxConcurrentRequests": 10 }
}
```

### Subscription Types

**Object lifecycle:**
- `{object}.creation` -- record created
- `{object}.deletion` -- record deleted
- `{object}.propertyChange` -- property value changed
- `contact.privacyDeletion` -- GDPR deletion

Where `{object}` = `contact`, `company`, `deal`, `ticket`

**Also:** Association changes, merge events, restore events across all object types.

### Payload Format

Delivered as JSON arrays, up to 100 events per batch:

```json
[{
  "objectId": 123456,
  "eventId": 100,
  "portalId": 987654,
  "occurredAt": 1684949400000,
  "subscriptionType": "contact.propertyChange",
  "attemptNumber": 0,
  "propertyName": "email",
  "propertyValue": "new@example.com",
  "changeSource": "CRM"
}]
```

### Signature Verification (v3 -- Recommended)

- **Header:** `X-HubSpot-Signature-v3`
- **Timestamp header:** `X-HubSpot-Request-Timestamp`
- **Algorithm:** HMAC SHA-256 of `{HTTP_METHOD}{URL}{BODY}{TIMESTAMP}` using app secret
- **Reject** requests older than 5 minutes (300,000ms)
- **Always** use constant-time comparison (`timingSafeEqual` / `compare_digest`)

### Node.js Verification Example

```javascript
const crypto = require('crypto');

function verifyHubSpotSignature(req, appSecret) {
  const signature = req.headers['x-hubspot-signature-v3'];
  const timestamp = req.headers['x-hubspot-request-timestamp'];
  
  // Reject old requests
  if (Date.now() - parseInt(timestamp) > 300000) return false;
  
  const sourceString = `${req.method}${req.url}${JSON.stringify(req.body)}${timestamp}`;
  const hash = crypto.createHmac('sha256', appSecret)
    .update(sourceString).digest('base64');
  
  return crypto.timingSafeEqual(Buffer.from(hash), Buffer.from(signature));
}
```

### Retry Logic

- Up to **10 retries over 24 hours** with exponential backoff
- **5-second delivery timeout** (non-configurable)
- Configurable concurrency: min 5, default 10 concurrent requests
- After all retries exhausted, events are **silently dropped** (no dead letter queue)

### Critical Limitations

- **No guaranteed event ordering** -- use `occurredAt` timestamps
- **Thin payloads** -- must make separate API calls for full record data
- **5-minute propagation delay** for configuration changes

---

## V4 Webhooks Journal API (Pull Model -- Beta)

Your app polls a journal instead of receiving pushed events.

### Key Differences from v3

- No `targetUrl` -- subscriptions write to a journal you poll
- Access to historical changes (up to 3 days)
- Offset-based sequential pagination
- OAuth 2.0 with client credentials token required

### Scopes

- `developer.webhooks_journal.read`
- `developer.webhooks_journal.subscriptions.read/write`
- `developer.webhooks_journal.snapshots.read/write`

### Creating Subscriptions

```
POST /webhooks/v4/subscriptions
```

```json
{
  "objectTypeId": "0-1",
  "subscriptionType": "OBJECT",
  "portalId": 123456,
  "actions": ["CREATE", "UPDATE", "DELETE", "MERGE", "RESTORE"]
}
```

### Journal Polling

```
GET /webhooks/v4/journal/earliest       # Oldest entry
GET /webhooks/v4/journal/latest         # Newest entry
GET /webhooks/v4/journal/offset/{offset}/next  # Paginate by UUID offset
```

### Snapshots API

```
POST /webhooks/v4/snapshots/crm        # Capture object state at specific moment
```

### Rate Limits

| Endpoint | Limit |
|----------|-------|
| Journal API | 100 req/s per app |
| Subscriptions API | 50 req/s per app |
| Snapshots API | 10 req/s per app |

**Best for:** High-scale, enterprise, or analytics integrations needing reliable, ordered, resumable event processing.

---

## Generic Webhooks (Beta)

Subscribe to multiple object types (CRM, commerce, custom objects) with unified payload. Toggle "use expanded object support" in webhook settings (public apps only).

---

## Best Practices

1. **Respond with 200 immediately**, process asynchronously via message queue
2. **Implement idempotency** using composite key: `{portalId}-{eventId}-{attemptNumber}`
3. **Handle out-of-order events** by comparing `occurredAt` timestamps
4. **Validate signatures** on every request using HMAC SHA-256 v3
5. **Use periodic API syncs** as safety net to catch missed events
6. **Store processed `eventId`s** in Redis/DB to deduplicate
