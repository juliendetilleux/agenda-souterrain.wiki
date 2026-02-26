# Authentication & Security

## Overview

Authentication uses **JWT tokens** stored in **HTTP-only cookies** with **CSRF protection**.

---

## Token Types

### Access Token
- **Expiry**: 15 minutes
- **Storage**: HTTP-only cookie `access_token`
- **Payload**: `{sub: user_id, type: "access", iat, exp}`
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
1. Every **13 minutes**, the frontend calls `authApi.getMe()` to keep the session alive
2. Also calls `getMe()` on **tab visibility change** (user returns to tab)
3. Both proactive refresh and React Query refetches flow through the **same API client interceptor**, which uses a single `isRefreshing` flag to coordinate token refresh
4. On refresh failure → automatic logout

> **Design note (v1.7.4):** The proactive refresh uses `authApi.getMe()` (not direct `POST /auth/refresh`) so that all 401 handling is unified through the API client's interceptor. This prevents race conditions where two parallel refresh calls could conflict, since the backend rotates both tokens on each `/auth/refresh` call.

### Auto-Refresh Interceptor (`api/client.ts`)
- Axios response interceptor catches **401 errors**
- Uses a single `isRefreshing` flag to deduplicate refresh calls
- Queues pending requests during refresh
- Retries all queued requests on success
- Logs out on failure
- Skips auth endpoints to avoid infinite loops

### Auth State Persistence
- `authStore` persists `user` to `localStorage` (`auth-user` key) on every `setUser()` call
- On app load, the store hydrates from localStorage → `isAuthenticated: !!storedUser`, `isLoading: !storedUser`
- If a cached user exists, the app renders immediately (no loading spinner) while `getMe()` validates the session in the background
- If `getMe()` fails and no cached user exists → logout; if cached user exists → keep session alive (resilient to transient network errors)

---

## Password Security

- **Hashing**: bcrypt with automatic salting
- **Verification**: Constant-time comparison
- **Reset flow**: Time-limited token, invalidated after password change via `password_changed_at`
- **Session invalidation**: `get_current_user` checks `token.iat >= user.password_changed_at` — changing password immediately invalidates all existing sessions

---

## Cookie Configuration

| Cookie | HTTP-Only | Secure | SameSite | Max-Age | Domain |
|--------|-----------|--------|----------|---------|--------|
| `access_token` | Yes | Configurable | Lax | 15 min | Configurable |
| `refresh_token` | Yes | Configurable | Lax | 7/30 days | Configurable |
| `csrf_token` | **No** (JS-readable) | Configurable | Lax | 7/30 days | Configurable |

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
- [x] Token invalidation on password change (`iat` vs `password_changed_at`)
- [x] LIKE/ILIKE wildcard escaping in search queries
- [x] Magic bytes validation on file uploads (not client MIME)
- [x] Generic error messages on registration (anti-enumeration)
- [x] Short-lived access_token cookie (max_age = 15 min)
- [x] Security headers (X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy)

## Security Headers (v1.9.0)

All API responses include the following security headers via `SecurityHeadersMiddleware`:

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevents MIME type sniffing |
| `X-Frame-Options` | `DENY` | Prevents clickjacking via iframe |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits referrer leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables unnecessary browser APIs |

> **Note:** HSTS is handled by Render/Cloudflare at proxy level. CSP is intentionally omitted due to FullCalendar/Leaflet inline style requirements.
