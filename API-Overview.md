# API Overview

## Base URL

All API endpoints are prefixed with `/v1/`.

- **Development**: `http://localhost:8000/v1`
- **Production**: `https://your-api-domain.com/v1`

---

## Authentication

Most endpoints use **HTTP-only cookie** authentication:

| Cookie | Purpose |
|--------|---------|
| `access_token` | JWT access token (15 min) |
| `refresh_token` | JWT refresh token (7/30 days) |
| `csrf_token` | CSRF protection token |

### CSRF Protection
All state-changing requests (POST, PUT, PATCH, DELETE) must include:
```
X-CSRF-Token: <value from csrf_token cookie>
```

### Public Access
Some endpoints support unauthenticated access via `?token=<access_link_token>` query parameter.

---

## Response Format

### Success
```json
{
  "id": "uuid",
  "field": "value",
  ...
}
```

### Error
```json
{
  "detail": "Error description"
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content (deleted) |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized (not authenticated) |
| 403 | Forbidden (insufficient permission / banned / CSRF) |
| 404 | Not Found |
| 409 | Conflict (duplicate) |
| 422 | Unprocessable Entity (schema validation) |
| 429 | Too Many Requests (rate limited) |

---

## Endpoint Groups

| Prefix | Description | Auth Required |
|--------|-------------|---------------|
| `/auth/*` | Authentication | Varies |
| `/calendars/*` | Calendar CRUD | Varies |
| `/calendars/{id}/subcalendars/*` | Sub-calendar management | Yes (admin) |
| `/calendars/{id}/events/*` | Event CRUD | Varies by permission |
| `/calendars/{id}/links/*` | Access links | Yes (admin) |
| `/calendars/{id}/access/*` | Direct access entries | Yes (admin) |
| `/calendars/{id}/invite` | User invitations | Yes (admin) |
| `/calendars/{id}/groups/*` | Group management | Yes (admin) |
| `/calendars/{id}/tags/*` | Tag management | Yes (admin) |
| `/calendars/{id}/events/{eid}/comments/*` | Comments | Varies |
| `/calendars/{id}/events/{eid}/attachments/*` | File uploads | Yes |
| `/calendars/{id}/events/{eid}/signups/*` | Event signups | Varies |
| `/admin/*` | User administration | Yes (superadmin) |

See individual endpoint pages for full details:
- [[Auth Endpoints]]
- [[Calendar Endpoints]]
- [[Event Endpoints]]
- [[Sharing Endpoints]]
- [[Admin Endpoints]]
