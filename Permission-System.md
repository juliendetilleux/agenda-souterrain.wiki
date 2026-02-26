# Permission System

## 7 Permission Levels

| Level | Name | Can do |
|-------|------|--------|
| 0 | `no_access` | Nothing — explicitly blocked |
| 1 | `read_only_no_details` | See event times/blocks only (title, location, notes hidden) |
| 2 | `read_only` | View full event details |
| 3 | `add_only` | Create new events (cannot edit/delete existing) |
| 4 | `modify_own` | Edit and delete own events only |
| 5 | `modify` | Edit and delete any event |
| 6 | `administrator` | Full access: events + calendar settings + sharing |

---

## Permission Sources

A user's effective permission is the **highest** from all applicable sources:

### 1. Calendar Owner
- Always gets `administrator` — cannot be overridden

### 2. Direct User Access
- `CalendarAccess` entry with `user_id` matching the current user
- Can be global or scoped to a specific sub-calendar

### 3. Group-Based Access
- User is member of a `Group` (via `group_members`)
- `CalendarAccess` entry with `group_id` matching
- Inherited by all group members

### 4. Access Link
- Public URL with `?token=...` parameter
- `CalendarAccess` entry with `link_id` matching
- No authentication required

---

## Resolution Algorithm

```python
async def get_effective_permission(db, calendar_id, user=None, link_token=None, sub_calendar_id=None):
    # 1. Owner always wins
    if calendar.owner_id == user.id:
        return ADMINISTRATOR

    # 2. Collect all matching CalendarAccess entries
    entries = query(
        CalendarAccess.calendar_id == calendar.id,
        AND (
            CalendarAccess.user_id == user.id           # direct
            OR CalendarAccess.group_id IN user.groups   # group
            OR CalendarAccess.link_id == active_link    # link
        ),
        AND (
            CalendarAccess.sub_calendar_id IS NULL       # global
            OR CalendarAccess.sub_calendar_id == sub_calendar.id  # scoped
        )
    )

    # 3. Return highest permission
    return max(entry.permission for entry in entries)
```

> **Performance (v1.9.0):** The resolution uses 2-3 SQL queries instead of 4-6. Owner check uses `SELECT owner_id` (not full object). Direct user grants and group-based grants are merged into a single query via `IN` subquery. Link-based grants add at most 2 queries (only when `link_token` is provided).
```

---

## Sub-Calendar Scoping

Permissions can be **global** (applies to all sub-calendars) or **scoped** (applies to one specific sub-calendar):

- `sub_calendar_id = NULL` → permission applies to the entire calendar
- `sub_calendar_id = <uuid>` → permission applies only to that sub-calendar

When resolving: both global and scoped entries are considered, highest wins.

---

## Permission Helpers

| Function | Minimum Level |
|----------|---------------|
| `can_read_limited(perm)` | `read_only_no_details` (level 1+) |
| `can_read(perm)` | `read_only` (level 2+) |
| `can_add(perm)` | `add_only` (level 3+) |
| `can_modify_own(perm)` | `modify_own` (level 4+) |
| `can_modify(perm)` | `modify` (level 5+) |
| `is_admin(perm)` | `administrator` (level 6) |

---

## Special Roles

### Superadmin
- Determined by `ADMIN_EMAIL` environment variable
- **Not stored in database** — computed at runtime
- Has access to everything: all calendars, admin panel, user management
- Can create new calendars

### App Admin
- `user.is_admin = true` in database
- Promoted/demoted by superadmin
- Has elevated access but cannot create calendars

---

## Permission Matrix

| Action | no_access | read_no_details | read_only | add_only | modify_own | modify | admin |
|--------|:---------:|:---------------:|:---------:|:--------:|:----------:|:------:|:-----:|
| See event blocks | | x | x | x | x | x | x |
| See event details | | | x | x | x | x | x |
| Create events | | | | x | x | x | x |
| Edit own events | | | | | x | x | x |
| Delete own events | | | | | x | x | x |
| Edit any event | | | | | | x | x |
| Delete any event | | | | | | x | x |
| Calendar settings | | | | | | | x |
| Manage sharing | | | | | | | x |
| Manage sub-calendars | | | | | | | x |
| Manage tags | | | | | | | x |
