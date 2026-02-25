# Auth Endpoints

All routes prefixed with `/v1/auth`.

---

## POST `/auth/register`

Register a new user account.

**Rate limit**: 20/minute

**Body**:
```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "password": "securepassword"
}
```

**Response** (201):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "is_verified": false,
  "message": "Verification email sent"
}
```

**Side effects**:
- Sends verification email
- Resolves any pending invitations for this email

---

## POST `/auth/login`

Authenticate and receive tokens.

**Rate limit**: 20/minute

**Body**:
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "remember_me": false
}
```

**Response** (200):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "is_verified": true,
  "is_admin": false,
  "is_superadmin": false
}
```

**Cookies set**:
- `access_token` (15 min)
- `refresh_token` (7 days, or 30 days if `remember_me: true`)
- `csrf_token`

**Errors**:
- 401: Invalid credentials
- 403: Account banned

---

## POST `/auth/refresh`

Refresh access token using refresh cookie.

**Cookies required**: `refresh_token`

**Response** (200):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe"
}
```

**Cookies set**: New `access_token`, `refresh_token`, `csrf_token`

**Errors**:
- 401: No refresh token
- 403: Invalid/expired refresh token

---

## POST `/auth/logout`

Clear authentication cookies.

**Response** (200):
```json
{
  "message": "Logged out"
}
```

**Cookies cleared**: `access_token`, `refresh_token`, `csrf_token`

---

## GET `/auth/me`

Get the currently authenticated user.

**Auth**: Required

**Response** (200):
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "is_verified": true,
  "is_admin": false,
  "is_superadmin": false,
  "created_at": "2025-01-01T00:00:00"
}
```

---

## POST `/auth/verify-email?token=...`

Verify email address with JWT token from verification email.

**Rate limit**: 10/minute

**Query params**: `token` (JWT)

**Response** (200):
```json
{
  "message": "Email verified"
}
```

---

## POST `/auth/resend-verification`

Resend the verification email.

**Rate limit**: 3/minute

**Auth**: Required

**Response** (200):
```json
{
  "message": "Verification email sent"
}
```

---

## POST `/auth/forgot-password`

Request a password reset email.

**Rate limit**: 5/minute

**Body**:
```json
{
  "email": "user@example.com"
}
```

**Response** (200):
```json
{
  "message": "If the email exists, a reset link was sent"
}
```

> Always returns 200 to prevent email enumeration.

---

## POST `/auth/reset-password`

Reset password with token from email.

**Body**:
```json
{
  "token": "jwt-reset-token",
  "password": "new-secure-password"
}
```

**Response** (200):
```json
{
  "message": "Password reset successfully"
}
```

**Side effects**:
- Sets `password_changed_at` (invalidates old reset tokens)
