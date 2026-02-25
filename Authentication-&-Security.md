# Authentication & Security

## Overview

Authentication uses **JWT tokens** stored in **HTTP-only cookies** with **CSRF protection**.

---

## Token Types

### Access Token
- **Expiry**: 15 minutes
- **Storage**: HTTP-only cookie `access_token`
- **Payload**: `{sub: user_id, type: "access", exp}`
- **Also accepted** via `Authorization: Bearer` header (backward compatibility)

### Refresh Token
- **Expiry**: 7 days (default) or 30 days ("Remember me")
- **Storage**: HTTP-only cookie `refresh_token`
- **Payload**: `{sub: user_id, type: "refresh", rm: true|false, exp}`

### Email Verification Token
- **Expiry**: 24 hours
- **Payload**: `{sub: user_id, type: "email_verification", exp}`
- Sent via email after registration

### Password Reset Token
- **Expiry**: 1 hour
- **Payload**: `{sub: user_id, type: "password_reset", iat, exp}`
- Invalidated if `password_changed_at > iat` (prevents reuse)

### CSRF Token
- Random 32-byte URL-safe string
- Sent in `X-CSRF-Token` response header
- Stored in `csrf_token` HTTP-only cookie
- Required in request header for POST/PUT/PATCH/DELETE

---

## Auth Flow

```
┌─────────┐     POST /auth/login      ┌─────────┐
│ Browser  │ ──────────────────────▶  │ Backend │
│          │                           │         │
│          │  ◀── Set-Cookie:          │         │
│          │      access_token (15m)   │         │
│          │      refresh_token (7/30d)│         │
│          │      csrf_token           │         │
└─────────┘                            └─────────┘

┌─────────┐     GET /calendars/mine    ┌─────────┐
│ Browser  │ ──────────────────────▶  │ Backend │
│          │  Cookie: access_token     │         │
│          │  X-CSRF-Token: ...        │         │
│          │                           │         │
│          │  ◀── 200 OK + data        │         │
└─────────┘                            └─────────┘

┌─────────┐     POST /auth/refresh     ┌─────────┐
│ Browser  │ ──────────────────────▶  │ Backend │
│          │  Cookie: refresh_token    │         │
│          │                           │         │
│          │  ◀── Set-Cookie:          │         │
│          │      new access_token     │         │
│          │      new refresh_token    │         │
└─────────┘                            └─────────┘
```

### Proactive Token Refresh (Frontend)
1. Every **13 minutes**, the frontend calls `/auth/refresh`
2. Also refreshes on **tab visibility change** (user returns to tab)
3. On refresh failure → automatic logout

### Auto-Refresh Interceptor
- Axios response interceptor catches **401 errors**
- Queues pending requests during refresh
- Retries all queued requests on success
- Logs out on failure
- Skips auth endpoints to avoid infinite loops

---

## Password Security

- **Hashing**: bcrypt with automatic salting
- **Verification**: Constant-time comparison
- **Reset flow**: Time-limited token, invalidated after password change via `password_changed_at`

---

## Cookie Configuration

| Cookie | HTTP-Only | Secure | SameSite | Domain |
|--------|-----------|--------|----------|--------|
| `access_token` | Yes | Configurable | Lax | Configurable |
| `refresh_token` | Yes | Configurable | Lax | Configurable |
| `csrf_token` | Yes | Configurable | Lax | Configurable |

- Development: `Secure=false`, no domain restriction
- Production: `Secure=true`, `Domain=.yourdomain.com`

---

## CSRF Protection

1. Backend generates CSRF token on login/refresh
2. Token stored in HTTP-only cookie + returned in `X-CSRF-Token` header
3. Frontend reads cookie and sends as `X-CSRF-Token` request header
4. Middleware validates header matches cookie for non-GET requests
5. Returns **403** on mismatch

---

## Ban System

| State | `is_banned` | `ban_until` | Effect |
|-------|------------|-------------|--------|
| Not banned | false | null | Normal access |
| Temporary | true | future date | Blocked until date |
| Permanent | true | null | Blocked indefinitely |

- Enforced during auth check via `check_ban_status()`
- Temporary bans auto-lift when `ban_until < now` (checked on login)
- Returns **403** with ban reason

---

## Rate Limiting

Prevents brute-force attacks:

| Endpoint | Limit |
|----------|-------|
| Register | 20/min |
| Login | 20/min |
| Verify email | 10/min |
| Forgot password | 5/min |
| Resend verification | 3/min |

Powered by **SlowAPI** middleware.

---

## Security Checklist

- [x] JWT with short expiry (15 min access)
- [x] HTTP-only cookies (no JS access)
- [x] CSRF token validation
- [x] bcrypt password hashing
- [x] Rate limiting on auth endpoints
- [x] Parameterized SQL queries (SQLAlchemy)
- [x] MIME-type validation on uploads
- [x] File size limits (10 MB)
- [x] UUID-based stored filenames (prevent traversal)
- [x] Permission checks on every data access
- [x] Superadmin via env var only (not DB)
- [x] Token invalidation on password change
