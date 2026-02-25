# Environment Variables

## Backend

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string (`postgresql+asyncpg://user:pass@host:5432/db`) |
| `SECRET_KEY` | Yes | `change-me-...` | JWT signing key (must be unique in production) |
| `ADMIN_EMAIL` | Yes | — | Email of the application superadmin |
| `FRONTEND_URL` | Yes | `http://localhost:5173` | Frontend origin for CORS |
| `ALGORITHM` | No | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | No | `15` | Access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | No | `7` | Default refresh token lifetime |
| `COOKIE_DOMAIN` | No | `""` | Cookie domain (`.example.com` for production) |
| `COOKIE_SECURE` | No | `false` | Set `true` in production (HTTPS only) |
| `RESEND_API_KEY` | No | — | Resend email service API key |
| `EMAIL_FROM` | No | `onboarding@resend.dev` | Sender email address |
| `TRANSLATION_BACKEND` | No | `libretranslate` | Translation service (`libretranslate`, `mymemory`, `lingva`) |
| `LIBRETRANSLATE_URL` | No | — | LibreTranslate instance URL |
| `STORAGE_BACKEND` | No | `local` | File storage (`local` or `r2`) |
| `UPLOAD_DIR` | No | `/app/uploads` | Local upload directory |
| `MAX_FILE_SIZE_MB` | No | `10` | Maximum file upload size |
| `R2_ACCOUNT_ID` | No | — | Cloudflare R2 account ID |
| `R2_ACCESS_KEY_ID` | No | — | Cloudflare R2 access key |
| `R2_SECRET_ACCESS_KEY` | No | — | Cloudflare R2 secret key |
| `R2_BUCKET_NAME` | No | — | Cloudflare R2 bucket name |
| `R2_PUBLIC_URL` | No | — | Cloudflare R2 public URL |
| `SELF_PING_URL` | No | — | URL to self-ping (prevents Render free-tier sleep) |

## Frontend

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_URL` | Yes | `/v1` | Backend API base URL |

## GitHub Actions Secrets

| Secret | Used In | Description |
|--------|---------|-------------|
| `CLOUDFLARE_API_TOKEN` | `deploy-frontend.yml` | Cloudflare Pages deployment token |
| `CLOUDFLARE_ACCOUNT_ID` | `deploy-frontend.yml` | Cloudflare account ID |
| `VITE_API_URL` | `deploy-frontend.yml` | Production API URL |

---

## Example `.env` (Backend)

```env
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/agenda_db
SECRET_KEY=your-very-secret-key-change-in-production
ADMIN_EMAIL=admin@example.com
FRONTEND_URL=http://localhost:5173
COOKIE_DOMAIN=
COOKIE_SECURE=false
RESEND_API_KEY=re_xxxxxxxx
EMAIL_FROM=Agenda <noreply@example.com>
TRANSLATION_BACKEND=libretranslate
LIBRETRANSLATE_URL=http://localhost:5000
STORAGE_BACKEND=local
```

## Production Notes

- Always set a strong, unique `SECRET_KEY`
- Set `COOKIE_SECURE=true` and `COOKIE_DOMAIN=.yourdomain.com`
- Use a managed PostgreSQL service (Neon, Render, Supabase)
- The `SELF_PING_URL` prevents Render free-tier instances from sleeping
