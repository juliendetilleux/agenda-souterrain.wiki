# Event Endpoints

All routes prefixed with `/v1/calendars/{cal_id}/events`.

---

## GET `/events`
List events with optional filters.

**Query params**:
| Param | Type | Description |
|-------|------|-------------|
| `start_dt` | ISO datetime | Filter start (inclusive) |
| `end_dt` | ISO datetime | Filter end (inclusive) |
| `subcalendar_ids` | comma-separated UUIDs | Filter by sub-calendars |

---

## POST `/events`
Create a new event. Requires `add_only` permission or higher.

**Body**:
```json
{
  "sub_calendar_id": "uuid",
  "title": "Team Meeting",
  "start_dt": "2025-03-15T10:00:00",
  "end_dt": "2025-03-15T11:00:00",
  "all_day": false,
  "location": "Room 42",
  "latitude": 48.8566,
  "longitude": 2.3522,
  "notes": "Weekly sync",
  "who": "Engineering team",
  "signup_enabled": false,
  "signup_max": null,
  "rrule": null,
  "tags": ["tag-uuid-1"],
  "custom_fields": {"priority": "high"}
}
```

---

## GET `/events/{event_id}`
Get a single event.

---

## PUT `/events/{event_id}`
Update an event. Requires `modify` or `modify_own` (if creator).

---

## DELETE `/events/{event_id}`
Delete an event. Same permission as update.

---

## GET `/events/search?q=...`
Search events by title, location, and notes.

---

## POST `/events/{event_id}/translate?target_lang=en`
Translate event title and notes to target language.

---

## GET `/events/export.ics`
Export all calendar events as iCalendar (.ics) file.

---

## GET `/events/{event_id}/ics`
Export a single event as iCalendar (.ics) file.

---

## Signup Endpoints

### GET `/events/{event_id}/signups`
List signups. Requires `read_only` or higher.

### POST `/events/{event_id}/signups`
Register for event signup. No auth required.

**Body**:
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "note": "Looking forward to it!"
}
```

### DELETE `/events/{event_id}/signups/{signup_id}`
Remove a signup.

---

## Comment Endpoints

### GET `/events/{event_id}/comments`
List comments. Requires `read_only` or higher.

### POST `/events/{event_id}/comments`
Post a comment. Requires auth.

**Body**:
```json
{
  "content": "Great event!"
}
```

### DELETE `/events/{event_id}/comments/{comment_id}`
Delete own comment.

### POST `/events/{event_id}/comments/{comment_id}/translate?target_lang=en`
Translate a comment.

---

## Attachment Endpoints

### GET `/events/{event_id}/attachments`
List file attachments.

### POST `/events/{event_id}/attachments`
Upload a file. **Multipart/form-data.** Max 10 MB.

### DELETE `/events/{event_id}/attachments/{attachment_id}`
Delete own attachment.
