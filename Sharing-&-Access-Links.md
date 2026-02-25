# Sharing & Access Links

## Overview

Calendars can be shared through three mechanisms:
1. **Direct user access** — invite by email
2. **Group-based access** — assign groups
3. **Access links** — public shareable URLs

---

## Direct User Access

### Invite by Email
```
POST /calendars/{cal_id}/invite
{
  "email": "user@example.com",
  "permission": "read_only",
  "sub_calendar_id": null,  // optional: scope to sub-calendar
  "group_id": null           // optional: add to group
}
```

**If the user exists**: Creates a `CalendarAccess` entry immediately
**If the user doesn't exist**: Creates a `PendingInvitation` (auto-resolved on registration)

### Email Notification
- If `enable_email_notifications` is enabled on the calendar
- Sends invitation email via Resend with link to the calendar

### Managing Access
- List all access entries: `GET /calendars/{cal_id}/access`
- Update permission: `PUT /calendars/{cal_id}/access/{id}`
- Revoke access: `DELETE /calendars/{cal_id}/access/{id}`

---

## Access Links

Public shareable URLs that grant specific permissions without login.

### Create a Link
```
POST /calendars/{cal_id}/links
{
  "permission": "read_only",
  "label": "Public read link",
  "group_id": null  // optional: auto-assign to group
}
```

Returns a link with a unique token:
```
https://agenda.example.com/c/my-calendar?token=abc123...
```

### Link Properties
| Field | Description |
|-------|-------------|
| `token` | URL-safe base64 token (unique) |
| `label` | Human-readable name |
| `active` | Enable/disable without deleting |
| `permission` | Permission level granted |
| `group_id` | Optional: auto-add link users to a group |

### Link Behavior
- No authentication required
- Token passed as `?token=` query parameter
- Frontend stores token in `calendarStore.accessToken`
- Axios interceptor appends token to API requests
- Events created via link get `creator_token` set (for modify_own)

### Managing Links
- List links: `GET /calendars/{cal_id}/links`
- Update: `PUT /calendars/{cal_id}/links/{id}`
- Deactivate: Set `active: false`
- Delete: `DELETE /calendars/{cal_id}/links/{id}`

---

## Pending Invitations

When inviting an email that hasn't registered yet:

1. A `PendingInvitation` is created
2. Email notification is sent (if enabled)
3. When the user registers with that email:
   - All pending invitations are resolved
   - `CalendarAccess` entries are created
   - User is added to specified groups
4. Admin can view/cancel pending invitations

---

## Permission Flow

```
User visits /c/my-calendar
        │
        ▼
  GET /my-permission ◄── checks all sources
        │
        ├── Owner? ──────────▶ administrator
        ├── Direct access? ──▶ stored permission
        ├── Group member? ───▶ group permission
        ├── ?token param? ───▶ link permission
        │
        ▼
  Highest permission wins
        │
        ▼
  UI adapts to permission level
  (show/hide buttons, fields, settings)
```
