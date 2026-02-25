# Admin Endpoints

All routes prefixed with `/v1/admin`. **Superadmin only** (user email must match `ADMIN_EMAIL` env var).

---

## GET `/admin/users`
List all registered users.

**Response**:
```json
[
  {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe",
    "is_verified": true,
    "is_admin": false,
    "is_banned": false,
    "ban_until": null,
    "ban_reason": null,
    "created_at": "2025-01-01T00:00:00"
  }
]
```

---

## PUT `/admin/users/{user_id}/promote`
Grant app admin privileges to a user.

Sets `is_admin = true`.

---

## PUT `/admin/users/{user_id}/demote`
Revoke app admin privileges.

Sets `is_admin = false`.

---

## DELETE `/admin/users/{user_id}`
Hard-delete a user and all their data.

**Warning**: This is irreversible. Removes user, their calendar access, group memberships, comments, and attachments.

---

## PUT `/admin/users/{user_id}/ban`
Ban a user (temporary or permanent).

**Body**:
```json
{
  "reason": "Violation of terms",
  "until": "2025-06-01T00:00:00"
}
```

- Omit `until` or set to `null` for permanent ban
- Sets `is_banned = true`, `ban_until`, `ban_reason`

---

## PUT `/admin/users/{user_id}/unban`
Remove a ban from a user.

Sets `is_banned = false`, clears `ban_until` and `ban_reason`.
