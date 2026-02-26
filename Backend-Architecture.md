# Backend Architecture

The backend is a **FastAPI** application using **async SQLAlchemy** with PostgreSQL.

---

## Application Startup (`main.py`)

The FastAPI app initializes with:

1. **Lifespan** — Creates database tables on startup, optional self-ping background task
2. **CORS Middleware** — Allows `FRONTEND_URL` origin with credentials
3. **GZip Middleware** — Compresses responses >500 bytes
4. **CSRF Middleware** — Validates tokens on state-changing requests
5. **Security Headers** — X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy
6. **Rate Limiting** — SlowAPI per-endpoint limits
7. **Router Registration** — All API routes under `/v1/` prefix
8. **Static Files** — Serves uploaded files at `/uploads/`

---

## Database Layer

### Engine (`database.py`)
- **Async engine** using `asyncpg` driver
- **SSL support** auto-enabled for Neon.tech connections
- **Statement caching disabled** for PgBouncer compatibility
- **AsyncSession** with auto-commit/rollback

### Migrations (Alembic)
- Auto-run on startup via `start.sh`
- 15 migration versions tracking schema evolution
- Command: `alembic upgrade head`

---

## Dependency Injection (`routers/deps.py`)

| Dependency | Purpose |
|-----------|---------|
| `get_db()` | Yields an async database session |
| `get_current_user()` | Extracts user from access_token cookie/header; raises 401 |
| `get_optional_user()` | Returns user or None; raises 401 if refresh_token exists but access expired |
| `get_superadmin_user()` | Requires `ADMIN_EMAIL` match |
| `require_calendar_admin()` | Requires owner, administrator, app admin, or superadmin |

---

## Services

### Email Service (`services/email.py`)
- Provider: **Resend**
- Sends: verification emails, password resets, calendar invitations
- Runs as FastAPI `BackgroundTasks` (non-blocking)

### Storage Service (`services/storage.py`)
- **Local**: Files saved to `UPLOAD_DIR` with UUID filenames
- **Cloudflare R2**: S3-compatible object storage
- MIME-type validation whitelist
- 10 MB file size limit

### Translation Service (`services/translation.py`)
- Backends: `libretranslate`, `mymemory`, `lingva`
- Results cached in event/comment `translations` JSON field
- Languages: fr, en, nl, de

---

## Utilities

### Security (`utils/security.py`)
- **JWT creation**: access, refresh, email verification, password reset tokens
- **bcrypt hashing**: Password storage and verification
- **CSRF tokens**: Random 32-byte URL-safe generation

### Permission Resolution (`utils/permissions.py`)
- Evaluates user's highest permission from all sources (direct, group, link)
- Supports sub-calendar scoping
- See [[Permission System]] for details

### Cookie Management (`utils/cookies.py`)
- Sets HTTP-only, Secure, SameSite cookies
- Configurable domain for production

### iCalendar Export (`utils/ical.py`)
- Generates `.ics` files for single events or full calendars
- RFC 5545 compliant

---

## Middleware

### CSRF Protection (`middleware/csrf.py`)
- Validates `X-CSRF-Token` header against `csrf_token` cookie
- Required for POST, PUT, PATCH, DELETE requests
- Returns 403 on mismatch

---

## Rate Limiting

| Endpoint | Limit |
|----------|-------|
| `POST /auth/register` | 20/minute |
| `POST /auth/login` | 20/minute |
| `POST /auth/verify-email` | 10/minute |
| `POST /auth/forgot-password` | 5/minute |
| `POST /auth/resend-verification` | 3/minute |
