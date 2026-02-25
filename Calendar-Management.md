# Calendar Management

## Calendar

A **Calendar** is the top-level entity. Each calendar has:

- A unique **slug** (URL-friendly identifier, e.g., `/c/my-team`)
- A **title** displayed in the UI
- An **owner** (the user who created it)
- Configuration settings (timezone, language, views, etc.)

### Creation
- Only the **superadmin** can create calendars
- A default sub-calendar is automatically created with the calendar

### Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `timezone` | `Europe/Paris` | Calendar timezone for display |
| `language` | `fr` | UI and translation language |
| `week_start` | `1` (Monday) | First day of week |
| `date_format` | `DD/MM/YYYY` | Date display format |
| `default_view` | `month` | FullCalendar initial view |
| `visible_time_start` | `00:00` | Week/day view start time |
| `visible_time_end` | `24:00` | Week/day view end time |
| `default_event_duration` | `60` | Default event duration (minutes) |
| `show_weekends` | `true` | Show Saturday/Sunday |
| `enable_email_notifications` | `true` | Send invitation emails |

### Access
- Calendars are accessible via slug: `/c/:slug`
- Permission determines what users can see/do (see [[Permission System]])
- Public access possible via [[Sharing & Access Links]]

---

## Sub-Calendars

Sub-calendars are **color-coded categories** within a calendar. Think of them as layers.

### Properties
- **Name**: Display label (e.g., "Rehearsals", "Shows", "Meetings")
- **Color**: Hex color for event display (e.g., `#3788d8`)
- **Active**: Visibility toggle (can be hidden without deleting)
- **Position**: Sort order in the sidebar

### Behavior
- Every event belongs to exactly one sub-calendar
- Users can toggle sub-calendar visibility in the sidebar
- Permissions can be scoped to specific sub-calendars
- Deleting a sub-calendar deletes all its events (cascade)

### Management
- Created/edited/deleted by calendar administrators
- Drag-to-reorder supported in the UI
- Events inherit the sub-calendar's color

---

## Calendar Views

The frontend uses **FullCalendar** with these views:

| View | Description |
|------|-------------|
| `dayGridMonth` | Monthly grid (default) |
| `timeGridWeek` | Weekly with time slots |
| `timeGridDay` | Daily with time slots |
| `listMonth` | Monthly list view |
| `multiMonthYear` | Year overview |

The default view is configurable per calendar and saved in the `default_view` setting.
