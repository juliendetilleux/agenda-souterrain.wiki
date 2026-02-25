# Calendar Endpoints

All routes prefixed with `/v1/calendars`.

---

## POST `/calendars`
Create a new calendar. **Superadmin only.**

**Body**:
```json
{
  "title": "My Calendar",
  "slug": "my-calendar"
}
```

---

## GET `/calendars/mine`
List calendars owned by the current user.

**Auth**: Required

---

## GET `/calendars/accessible`
List all accessible calendars (owned + shared). Superadmin sees all.

**Auth**: Required

---

## GET `/calendars/slug/{slug}`
Get calendar by slug. **Public** (permission checked on data access).

---

## GET `/calendars/{cal_id}`
Get calendar by UUID. **Public.**

---

## PUT `/calendars/{cal_id}`
Update calendar settings. **Owner only.**

**Body**: Any calendar setting fields (title, timezone, language, etc.)

---

## DELETE `/calendars/{cal_id}`
Delete calendar and all related data. **Owner only.**

---

## Sub-Calendar Endpoints

### GET `/calendars/{cal_id}/subcalendars`
List sub-calendars.

### POST `/calendars/{cal_id}/subcalendars`
Create sub-calendar. **Admin or owner.**

**Body**:
```json
{
  "name": "Rehearsals",
  "color": "#e74c3c",
  "position": 1
}
```

### PUT `/calendars/{cal_id}/subcalendars/{sc_id}`
Update sub-calendar. **Admin or owner.**

### DELETE `/calendars/{cal_id}/subcalendars/{sc_id}`
Delete sub-calendar and all its events. **Admin or owner.**
