# Tags & Custom Fields

## Tags

Tags are **color-coded labels** for categorizing events within a calendar.

### Properties
| Field | Description |
|-------|-------------|
| `name` | Display label |
| `color` | Hex color (default: `#3788d8`) |
| `position` | Sort order |

### Many-to-Many
- Events can have multiple tags
- Tags can be applied to multiple events
- Junction table: `event_tags`

### Filtering
- Sidebar shows all tags with color chips
- Users can filter calendar view by selected tags
- State managed in `calendarStore.selectedTagFilters`

### Endpoints
```
GET    /calendars/{cal_id}/tags              # List tags
POST   /calendars/{cal_id}/tags              # Create (admin)
PUT    /calendars/{cal_id}/tags/{id}         # Update (admin)
DELETE /calendars/{cal_id}/tags/{id}         # Delete (admin, cascade removes from events)
```

### Assigning Tags to Events
Tags are included in event create/update payloads:
```json
{
  "title": "Concert",
  "tags": ["tag-uuid-1", "tag-uuid-2"],
  ...
}
```

---

## Custom Event Fields

Calendar administrators can define **custom form fields** that appear in the event creation/edit form.

### Field Types

| Type | UI Element | Description |
|------|-----------|-------------|
| `text` | Text input | Free-text entry |
| `number` | Number input | Numeric value |
| `select` | Dropdown | Predefined options list |
| `checkbox` | Toggle | Boolean true/false |
| `url` | URL input | Validated URL field |

### Properties
| Field | Description |
|-------|-------------|
| `name` | Field label |
| `field_type` | One of the types above |
| `required` | Whether the field is mandatory |
| `options` | JSON array of choices (for `select` type) |
| `position` | Sort order in the form |

### Storage
Custom field values are stored in the event's `custom_fields` JSON column:
```json
{
  "ticket_price": 25,
  "category": "concert",
  "sold_out": false,
  "website": "https://example.com"
}
```

### Management
Only calendar administrators can manage custom fields. Fields are defined at the calendar level and apply to all events.
