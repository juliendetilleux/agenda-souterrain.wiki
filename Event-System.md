# Event System

## Event Properties

| Field | Type | Description |
|-------|------|-------------|
| `title` | String (max 500) | Event name |
| `start_dt` / `end_dt` | DateTime (UTC) | Start and end times |
| `all_day` | Boolean | Full-day event flag |
| `location` | String (max 500) | Location name |
| `latitude` / `longitude` | Float | GPS coordinates for map |
| `notes` | String (max 10000) | Rich text description |
| `who` | String | Attendees/organizer info |
| `signup_enabled` | Boolean | Enable public signups |
| `signup_max` | Integer | Max signup capacity |
| `rrule` | String | Recurrence rule (RFC 5545) |
| `custom_fields` | JSON | Custom field values |
| `translations` | JSON | Cached translations by language |

---

## CRUD Operations

### Create
- Requires `add_only` permission or higher
- Event is assigned to a sub-calendar
- `creator_user_id` set for authenticated users
- `creator_token` set for access-link users (anonymous)

### Read
- `read_only_no_details` → sees time blocks only (title/location/notes masked)
- `read_only` or higher → sees full details

### Update
- `modify` → can edit any event
- `modify_own` → can edit only events they created
- `administrator` → full access

### Delete
- Same permission logic as update
- Cascade deletes signups, comments, attachments

---

## Event Recurrence

Events support **iCalendar RRULE** format (RFC 5545):

```
FREQ=WEEKLY;BYDAY=MO,WE,FR
FREQ=MONTHLY;BYMONTHDAY=15
FREQ=YEARLY;BYMONTH=12;BYMONTHDAY=25
```

- Stored in `event.rrule` field
- Frontend uses the **rrule** library to parse and expand occurrences
- FullCalendar renders expanded instances
- `recurrence_id` links modified instances back to the parent event

---

## Event Signups

Public registration system for events:

1. Event owner enables `signup_enabled`
2. Optionally sets `signup_max` capacity
3. Anyone (no login required) can register with name + email
4. Duplicate check: one signup per email per event
5. Signup list visible to users with `read_only` or higher

---

## Event Search

`GET /calendars/{cal_id}/events/search?q=...`

Searches across:
- Event title
- Location
- Notes

Returns matching events respecting the user's permission level.

---

## iCalendar Export

- **Full calendar**: `GET /calendars/{cal_id}/events/export.ics`
- **Single event**: `GET /calendars/{cal_id}/events/{event_id}/ics`

Generates RFC 5545 compliant `.ics` files with:
- VEVENT components
- DTSTART/DTEND
- SUMMARY, LOCATION, DESCRIPTION
- RRULE (if recurring)

---

## Event Translation

`POST /calendars/{cal_id}/events/{event_id}/translate?target_lang=...`

- Translates `title` and `notes` to the target language
- Result cached in `event.translations` JSON field:
  ```json
  {
    "en": {"title": "Meeting", "notes": "Important meeting..."},
    "nl": {"title": "Vergadering", "notes": "Belangrijke vergadering..."}
  }
  ```
- Uses configured translation backend (LibreTranslate/MyMemory/Lingva)

---

## Custom Fields

Calendar administrators can define custom form fields:

| Type | Description |
|------|-------------|
| `text` | Free text input |
| `number` | Numeric input |
| `select` | Dropdown with predefined options |
| `checkbox` | Boolean toggle |
| `url` | URL input with validation |

Custom field values are stored in `event.custom_fields` JSON.
