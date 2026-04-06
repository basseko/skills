# HubSpot Engagements (Activities) API Reference

All engagement types follow the standard CRM object pattern: `/crm/v3/objects/{type}`. Each supports CRUD, batch operations, associations, and search.

**Scopes:** `crm.objects.contacts.read`, `crm.objects.contacts.write` (also `sales-email-read` for emails)

## Common Patterns

### Creating with Associations

```json
{
  "properties": { "hs_timestamp": "2025-01-15T10:00:00.000Z", "...": "..." },
  "associations": [{
    "to": { "id": "record_id" },
    "types": [{ "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 200 }]
  }]
}
```

### Query Parameters (GET)

`properties` (comma-separated), `associations`, `archived`, `limit`, `after`

### Pinning

All engagement types can be pinned to record timelines via `hs_pinned_engagement_id` on the parent CRM record. Activity must already exist and be associated before pinning.

---

## Emails (Logged)

**Endpoint:** `/crm/v3/objects/emails`

| Property | Description |
|----------|-------------|
| `hs_timestamp` | **Required.** Creation time (Unix ms or UTC) |
| `hs_email_direction` | `EMAIL` (outbound), `INCOMING_EMAIL`, `FORWARDED_EMAIL` |
| `hs_email_subject` | Subject line |
| `hs_email_text` | Plain text body |
| `hs_email_html` | HTML body |
| `hs_email_status` | `BOUNCED`, `FAILED`, `SCHEDULED`, `SENDING`, `SENT` |
| `hs_email_headers` | JSON-escaped header data |
| `hubspot_owner_id` | Owner user ID |
| `hs_attachment_ids` | Semicolon-separated file IDs |

**Auto-populated from headers (read-only):** `hs_email_from_email`, `hs_email_from_firstname`, `hs_email_from_lastname`, `hs_email_to_email`, `hs_email_to_firstname`, `hs_email_to_lastname`

---

## Calls

**Endpoint:** `/crm/v3/objects/calls`

| Property | Description |
|----------|-------------|
| `hs_timestamp` | **Required.** Call creation time |
| `hs_call_title` | Call name/subject |
| `hs_call_body` | Description and notes |
| `hs_call_direction` | `INBOUND` or `OUTBOUND` |
| `hs_call_duration` | Duration in **milliseconds** |
| `hs_call_from_number` | Caller number |
| `hs_call_to_number` | Recipient number |
| `hs_call_recording_url` | HTTPS link to .mp3/.wav |
| `hs_call_status` | `BUSY`, `CALLING_CRM_USER`, `CANCELED`, `COMPLETED`, `CONNECTING`, `FAILED`, `IN_PROGRESS`, `NO_ANSWER`, `QUEUED`, `RINGING` |
| `hs_call_disposition` | Call outcome (GUID) |
| `hs_call_source` | Must be `INTEGRATIONS_PLATFORM` for recordings/transcriptions |
| `hubspot_owner_id` | Owner user ID |

### Default Call Disposition GUIDs

| Outcome | GUID |
|---------|------|
| Busy | `9d9162e7-6cf3-4944-bf63-4dff82258764` |
| Connected | `f240bbac-87c9-4f6e-bf70-924b57d47db7` |
| Left live message | `a4c4c377-d246-4b32-a13b-75a56a4cd0ff` |
| Left voicemail | `b2cf5968-551e-4856-9783-52b3da59a7d0` |
| No answer | `73a0d17f-1163-4015-bdd5-ec830791da20` |
| Wrong number | `17b47fee-58de-441e-a44c-c6300d46f273` |

---

## Meetings

**Endpoint:** `/crm/v3/objects/meetings`

| Property | Required | Description |
|----------|----------|-------------|
| `hs_timestamp` | Yes | Meeting occurrence time |
| `hs_meeting_title` | No | Title |
| `hs_meeting_body` | No | Description |
| `hs_meeting_start_time` | No | Start time |
| `hs_meeting_end_time` | No | End time |
| `hs_meeting_outcome` | No | `scheduled`, `completed`, `rescheduled`, `no show`, `canceled` |
| `hs_meeting_location` | No | Physical or virtual location |
| `hs_meeting_external_url` | No | Calendar event link |
| `hs_internal_meeting_notes` | No | Internal notes (not shared) |
| `hubspot_owner_id` | No | Creator user ID |

---

## Notes

**Endpoint:** `/crm/v3/objects/notes`

| Property | Description |
|----------|-------------|
| `hs_timestamp` | **Required.** Creation time |
| `hs_note_body` | Text content, **max 65,536 characters** |
| `hubspot_owner_id` | Owner ID |
| `hs_attachment_ids` | Semicolon-separated file IDs |

---

## Tasks

**Endpoint:** `/crm/v3/objects/tasks`

| Property | Description |
|----------|-------------|
| `hs_timestamp` | **Required.** Task due date |
| `hs_task_subject` | Task title |
| `hs_task_body` | Task notes |
| `hs_task_status` | `COMPLETED` or `NOT_STARTED` |
| `hs_task_priority` | `LOW`, `MEDIUM`, `HIGH` |
| `hs_task_type` | `EMAIL`, `CALL`, `TODO` |
| `hubspot_owner_id` | Assigned user ID |
| `hs_task_reminders` | Reminder timestamp (Unix ms) |

---

## Communications

**Endpoint:** `/crm/v3/objects/communications`

Logs external communications (WhatsApp, LinkedIn, SMS) on CRM records.

| Property | Description |
|----------|-------------|
| `hs_communication_channel_type` | `WHATS_APP`, `LINKEDIN_MESSAGE`, or `SMS` |
| `hs_communication_logged_from` | Must be `"CRM"` |
| `hs_communication_body` | Message text |
| `hubspot_owner_id` | Creator user ID |
| `hs_timestamp` | Creation time |

**Limitation:** Does NOT apply to marketing SMS messages. Supports batch operations and restoration from recycling bin.
