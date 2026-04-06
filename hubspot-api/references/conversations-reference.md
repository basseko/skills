# HubSpot Conversations API Reference

Manages inboxes, channels, threads, and messages within HubSpot's inbox and help desk.

**Scopes:** `conversations.read` (GET), `conversations.write` (mutations)

---

## Inboxes

```
GET /conversations/v3/conversations/inboxes              # List all
GET /conversations/v3/conversations/inboxes/{inboxId}    # Get specific
```

Returns type: `INBOX` or `HELP_DESK`

---

## Channels

```
GET /conversations/v3/conversations/channels             # List all
GET /conversations/v3/conversations/channel-accounts     # List connected accounts
```

---

## Threads

```
GET    /conversations/v3/conversations/threads              # List (filterable)
GET    /conversations/v3/conversations/threads/{threadId}   # Get specific
PATCH  /conversations/v3/conversations/threads/{threadId}   # Update
DELETE /conversations/v3/conversations/threads/{threadId}   # Archive
```

### Filters

- `archived` -- include archived threads
- `associatedContactId` -- filter by contact
- `associatedTicketId` -- filter by ticket
- `inboxId` -- filter by inbox

### Sorting

Sort by `latestMessageTimestamp`

### Pagination

Max 500 results per page, cursor-based via `paging.next.after`

---

## Messages

```
GET  /conversations/v3/conversations/threads/{threadId}/messages    # List messages
POST /conversations/v3/conversations/threads/{threadId}/messages    # Send/add comment
```

### Send Message

**Required fields:** `type`, `text`, `senderActorId`, `channelId`, `channelAccountId`
**Optional:** `richText`, `subject` (email), `recipients` (TO/CC/BCC)

### Actor ID Prefixes

| Prefix | Actor Type |
|--------|-----------|
| `A-` | HubSpot user (agent) |
| `E-` | Email |
| `I-` | Integration |
| `L-` | Customer Agent |
| `S-` | System |
| `V-` | Visitor/contact |

### Attachments

File attachments via `fileId` from HubSpot files tool. Quick replies supported for Facebook Messenger and LiveChat.

---

## Thread Assignment

```
POST   /conversations/v3/conversations/threads/{threadId}/assignee    # Assign
DELETE /conversations/v3/conversations/threads/{threadId}/assignee    # Unassign
```

---

## Webhook Events

With `conversations.read` scope:

| Event | Description |
|-------|-------------|
| `conversation.creation` | Thread created |
| `conversation.deletion` | Thread deleted |
| `conversation.privacyDeletion` | GDPR deletion |
| `conversation.propertyChange` | Change to `assignedTo`, `status`, or `isArchived` |
| `conversation.newMessage` | New message (includes `messageId`, `messageType`) |

**Message types:** `MESSAGE`, `COMMENT`, `WELCOME_MESSAGE`

---

## Limitations

- WhatsApp messages via connected WhatsApp business accounts are **NOT supported** through this API
- Use the Communications engagement API to log WhatsApp/LinkedIn/SMS on CRM records instead
