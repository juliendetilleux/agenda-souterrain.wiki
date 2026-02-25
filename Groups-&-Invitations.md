# Groups & Invitations

## Groups

Groups are a way to manage permissions for **multiple users at once**.

### Concept
- A group belongs to a calendar
- Users are added as group members
- CalendarAccess entries can target a group instead of individual users
- All group members inherit the group's permission level

### CRUD

```
POST   /calendars/{cal_id}/groups              # Create group
GET    /calendars/{cal_id}/groups              # List groups
PUT    /calendars/{cal_id}/groups/{id}         # Update name
DELETE /calendars/{cal_id}/groups/{id}         # Delete group
```

### Member Management

```
POST   /calendars/{cal_id}/groups/{id}/members     # Add user
DELETE /calendars/{cal_id}/groups/{id}/members/{uid} # Remove user
GET    /calendars/{cal_id}/groups/{id}/members     # List members
```

### Group Permission

```
PUT /calendars/{cal_id}/groups/{id}/access
{
  "permission": "modify_own",
  "sub_calendar_id": null  // optional scoping
}
```

Sets a `CalendarAccess` entry with `group_id` — all members get this permission.

---

## Adding Members

When adding a member to a group:

**If user exists** (found by email):
1. Added to `group_members` junction table
2. Gets the group's CalendarAccess permission

**If user doesn't exist**:
1. A `PendingInvitation` is created with `group_id`
2. Email notification sent (if enabled)
3. On registration: user auto-added to group

---

## Access Links + Groups

Access links can optionally be associated with a group:

```
POST /calendars/{cal_id}/links
{
  "permission": "add_only",
  "label": "Team members link",
  "group_id": "uuid-of-group"
}
```

When a user accesses the calendar via this link:
- They get the link's permission level
- They are conceptually associated with the group
- Useful for tracking which link brought which users

---

## Invitation Flow

```
Admin invites user@example.com
         │
         ▼
  User registered? ──── Yes ──▶ Create CalendarAccess
         │                       Add to group (if specified)
         No
         │
         ▼
  Create PendingInvitation
  Send email notification
         │
         ▼
  User registers with user@example.com
         │
         ▼
  Resolve PendingInvitation:
    → Create CalendarAccess
    → Add to group (if specified)
    → Delete PendingInvitation
```

### Managing Pending Invitations
```
GET    /calendars/{cal_id}/pending-invitations          # List
DELETE /calendars/{cal_id}/pending-invitations/{id}     # Cancel
```
