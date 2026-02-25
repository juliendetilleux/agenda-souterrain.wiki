# Sharing Endpoints

All routes prefixed with `/v1/calendars/{cal_id}`.

---

## Permission Check

### GET `/my-permission`
Get current user's effective permission. **No auth required** (supports access links).

**Response**:
```json
{
  "permission": "read_only",
  "is_owner": false
}
```

---

## Access Links

Admin-only endpoints for managing public sharing links.

### GET `/links`
List all access links.

### POST `/links`
Create a new access link.

**Body**:
```json
{
  "permission": "read_only",
  "label": "Public read link",
  "group_id": null
}
```

**Response**: Includes generated `token` for the URL.

### PUT `/links/{link_id}`
Update link (label, active status, permission, group).

### DELETE `/links/{link_id}`
Delete an access link.

---

## Direct Access

Admin-only endpoints for managing user access entries.

### GET `/access`
List all CalendarAccess entries.

### PUT `/access/{access_id}`
Update a permission entry.

### DELETE `/access/{access_id}`
Revoke user access.

---

## Invitations

### POST `/invite`
Invite a user by email.

**Body**:
```json
{
  "email": "user@example.com",
  "permission": "modify_own",
  "sub_calendar_id": null,
  "group_id": null
}
```

### GET `/pending-invitations`
List pending invitations (for unregistered emails).

### DELETE `/pending-invitations/{inv_id}`
Cancel a pending invitation.

---

## Groups

Admin-only endpoints for group management.

### GET `/groups`
List all groups.

### POST `/groups`
Create a group.

**Body**:
```json
{
  "name": "Team A"
}
```

### PUT `/groups/{group_id}`
Update group name.

### DELETE `/groups/{group_id}`
Delete group.

### POST `/groups/{group_id}/members`
Add user to group (by email). Creates pending invitation if user doesn't exist.

**Body**:
```json
{
  "email": "user@example.com"
}
```

### DELETE `/groups/{group_id}/members/{user_id}`
Remove user from group.

### GET `/groups/{group_id}/members`
List group members.

### PUT `/groups/{group_id}/access`
Set group-wide permission.

**Body**:
```json
{
  "permission": "modify_own",
  "sub_calendar_id": null
}
```
