# Database Schema

PostgreSQL 15 with async SQLAlchemy ORM. All IDs are UUIDs.

---

## Entity Relationship Diagram

```
┌─────────┐       ┌───────────┐       ┌──────────────┐
│  User   │──owns─│ Calendar  │──has──│ SubCalendar  │
│         │       │           │       │              │
│         │       │           │       └──────┬───────┘
│         │       │           │              │
│         │       │           │       ┌──────┴───────┐
│         │       │           │       │    Event     │
│         │       │           │       │              │
│         │       │           │       ├── Signups    │
│         │       │           │       ├── Comments   │
│         │       │           │       ├── Attachments│
│         │       │           │       └── Tags (M2M) │
│         │       │           │
│         │       │  ┌────────┴────────┐
│         │       │  │ CalendarAccess  │──permission──▶ User / Group / Link
│         │       │  └─────────────────┘
│         │       │
│         │       │  ┌────────┐
│         │       ├──│ Group  │──members──▶ User (M2M)
│         │       │  └────────┘
│         │       │
│         │       │  ┌────────────┐
│         │       ├──│ AccessLink │──token──▶ public URL
│         │       │  └────────────┘
│         │       │
│         │       │  ┌───────────┐
│         │       ├──│   Tag     │
│         │       │  └───────────┘
│         │       │
│         │       │  ┌─────────────────┐
│         │       └──│ CustomEventField│
│         │          └─────────────────┘
│         │
│         │  ┌───────────────────┐
│         └──│ PendingInvitation │
│            └───────────────────┘
└─────────┘
```

---

## Tables

### `users`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `email` | String | Unique, indexed |
| `name` | String | |
| `hashed_password` | String | bcrypt |
| `is_verified` | Boolean | Default: false |
| `is_admin` | Boolean | Default: false |
| `is_banned` | Boolean | Default: false |
| `ban_until` | DateTime | Nullable |
| `ban_reason` | String | Nullable |
| `password_changed_at` | DateTime | Nullable |
| `created_at` | DateTime | Auto |

### `calendars`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `slug` | String | Unique, indexed |
| `title` | String | |
| `owner_id` | UUID | FK → users |
| `timezone` | String | Default: `Europe/Paris` |
| `language` | String | Default: `fr` |
| `week_start` | Integer | Default: 1 (Monday) |
| `date_format` | String | Default: `DD/MM/YYYY` |
| `default_view` | String | Default: `month` |
| `visible_time_start` | String | Default: `00:00` |
| `visible_time_end` | String | Default: `24:00` |
| `default_event_duration` | Integer | Default: 60 min |
| `show_weekends` | Boolean | Default: true |
| `enable_email_notifications` | Boolean | Default: true |
| `created_at` | DateTime | Auto |

### `sub_calendars`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `name` | String | |
| `color` | String | Default: `#3788d8` |
| `active` | Boolean | Default: true |
| `position` | Integer | Sort order |
| `created_at` | DateTime | Auto |

### `events`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `sub_calendar_id` | UUID | FK → sub_calendars, indexed |
| `title` | String | Max 500 |
| `start_dt` | DateTime | Indexed, UTC |
| `end_dt` | DateTime | Indexed, UTC |
| `all_day` | Boolean | Default: false |
| `location` | String | Max 500, nullable |
| `latitude` | Float | -90 to 90, nullable |
| `longitude` | Float | -180 to 180, nullable |
| `notes` | String | Max 10000, nullable |
| `who` | String | Nullable |
| `signup_enabled` | Boolean | Default: false |
| `signup_max` | Integer | Nullable |
| `rrule` | String | Max 500, nullable (RFC 5545) |
| `recurrence_id` | UUID | Nullable (parent link) |
| `custom_fields` | JSON | Default: `{}` |
| `translations` | JSON | Default: `{}` |
| `creator_token` | String | Nullable (access link) |
| `creator_user_id` | UUID | FK → users, nullable |
| `creation_dt` | DateTime | Auto |
| `update_dt` | DateTime | Auto-updated |

### `event_signups`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `event_id` | UUID | FK → events |
| `name` | String | |
| `email` | String | |
| `note` | String | Nullable |
| `created_at` | DateTime | Auto |

### `event_comments`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `event_id` | UUID | FK → events, indexed |
| `user_id` | UUID | FK → users |
| `content` | String | |
| `translations` | JSON | Default: `{}` |
| `created_at` | DateTime | Auto |

### `event_attachments`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `event_id` | UUID | FK → events, indexed |
| `user_id` | UUID | FK → users |
| `original_filename` | String | |
| `stored_filename` | String | Unique (UUID) |
| `mime_type` | String | Validated |
| `file_size` | Integer | |
| `created_at` | DateTime | Auto |

### `tags`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `name` | String | |
| `color` | String | Default: `#3788d8` |
| `position` | Integer | Sort order |
| `created_at` | DateTime | Auto |

### `event_tags` (junction)

| Column | Type | Constraints |
|--------|------|-------------|
| `event_id` | UUID | FK → events, PK, cascade delete |
| `tag_id` | UUID | FK → tags, PK, cascade delete |

### `custom_event_fields`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `name` | String | |
| `field_type` | Enum | `text`, `number`, `select`, `checkbox`, `url` |
| `required` | Boolean | Default: false |
| `options` | JSON | Array (for `select` type) |
| `position` | Integer | Sort order |

### `groups`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `name` | String | |
| `created_at` | DateTime | Auto |

### `group_members` (junction)

| Column | Type | Constraints |
|--------|------|-------------|
| `group_id` | UUID | FK → groups, PK |
| `user_id` | UUID | FK → users, PK |

### `access_links`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `token` | String | Unique, indexed |
| `label` | String | Nullable |
| `active` | Boolean | Default: true |
| `group_id` | UUID | FK → groups, nullable |
| `created_at` | DateTime | Auto |

### `calendar_access`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars |
| `sub_calendar_id` | UUID | FK → sub_calendars, nullable |
| `user_id` | UUID | FK → users, nullable |
| `group_id` | UUID | FK → groups, nullable |
| `link_id` | UUID | FK → access_links, nullable |
| `permission` | Enum | Permission level |

### `pending_invitations`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `calendar_id` | UUID | FK → calendars, cascade |
| `email` | String | Indexed |
| `permission` | Enum | Permission level |
| `sub_calendar_id` | UUID | FK, nullable |
| `group_id` | UUID | FK, nullable |
| `invited_by` | UUID | FK → users, cascade |
| `created_at` | DateTime | Auto |
| | | Unique: `(calendar_id, email)` |

---

## Key Indexes

- `users.email` (unique)
- `calendars.slug` (unique)
- `events.sub_calendar_id`
- `events.start_dt`, `events.end_dt` (range queries)
- `events.title`, `events.location`, `events.notes` — GIN trigram indexes (`pg_trgm`) for ILIKE search acceleration (v1.9.0)
- `event_comments.event_id`
- `event_attachments.event_id`
- `access_links.token` (unique)
- `pending_invitations.email`

## Cascade Deletes

- Calendar → SubCalendars → Events → Signups, Comments, Attachments
- Calendar → CalendarAccess, AccessLinks, Groups, Tags, CustomFields
- AccessLink → CalendarAccess entries
- Group → CalendarAccess entries
