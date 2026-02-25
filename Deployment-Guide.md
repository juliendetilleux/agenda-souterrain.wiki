# Deployment Guide

## Architecture

```
┌──────────────┐      ┌──────────────────┐      ┌─────────────┐
│  Cloudflare  │      │     Render       │      │    Neon      │
│    Pages     │─API─▶│   (FastAPI)      │─SQL─▶│ (PostgreSQL) │
│  (Frontend)  │      │                  │      │              │
└──────────────┘      └──────────────────┘      └─────────────┘
                              │
                      ┌───────┴───────┐
                      │ Cloudflare R2 │ (optional file storage)
                      └───────────────┘
```

---

## Frontend: Cloudflare Pages

### Setup
1. Connect GitHub repo to Cloudflare Pages
2. Or use GitHub Actions (`deploy-frontend.yml`) with wrangler

### Environment
- `VITE_API_URL`: Production backend URL (e.g., `https://api.agenda.com/v1`)

### Build Command
```bash
cd frontend && npm ci && npm run build
```

### Output Directory
```
frontend/dist
```

### Features
- Global CDN distribution
- Automatic HTTPS
- Custom domain support
- HTTP/2 + Brotli compression

---

## Backend: Render

### Setup
1. Create a new **Web Service** on Render
2. Connect to GitHub repo, point to `backend/` directory
3. Set **Docker** as build environment
4. Enable auto-deploy on `master` branch

### Environment Variables
Set all backend env vars (see [[Environment Variables]]):
- `DATABASE_URL` — Neon PostgreSQL URL
- `SECRET_KEY` — unique random string
- `ADMIN_EMAIL` — your email
- `FRONTEND_URL` — Cloudflare Pages URL
- `COOKIE_DOMAIN` — `.yourdomain.com`
- `COOKIE_SECURE` — `true`
- `RESEND_API_KEY` — for emails
- etc.

### Health Check
Set health check path to `/v1/` or configure `SELF_PING_URL` to prevent free-tier sleep.

### Start Command
```bash
./start.sh
```
This runs: `alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT`

---

## Database: Neon PostgreSQL

### Setup
1. Create a Neon project at [neon.tech](https://neon.tech)
2. Copy the connection string
3. Replace `postgresql://` with `postgresql+asyncpg://` for SQLAlchemy
4. Set as `DATABASE_URL` in Render

### Notes
- Statement caching is disabled automatically for PgBouncer compatibility
- SSL is auto-enabled for Neon connections
- Neon has automatic scaling and branching

---

## File Storage: Cloudflare R2 (Optional)

For production file uploads, R2 is recommended over local storage.

### Setup
1. Create R2 bucket in Cloudflare dashboard
2. Create API token with R2 read/write permissions
3. Set environment variables:
   - `STORAGE_BACKEND=r2`
   - `R2_ACCOUNT_ID`
   - `R2_ACCESS_KEY_ID`
   - `R2_SECRET_ACCESS_KEY`
   - `R2_BUCKET_NAME`
   - `R2_PUBLIC_URL`

---

## Domain Configuration

### DNS Setup
```
agenda.example.com      → Cloudflare Pages (frontend)
api.agenda.example.com  → Render (backend)
```

### Cookie Domain
Set `COOKIE_DOMAIN=.example.com` to share cookies between subdomains.

---

## Deploy Workflow

```
1. Create feature branch from develop
2. Implement changes + bump version in package.json
3. Push and create PR to develop
4. CI tests run automatically
5. Merge PR to develop
6. Create PR from develop to master
7. Merge to master (gh pr merge --merge --admin)
8. Automatic deploy:
   - Frontend → Cloudflare Pages (via GitHub Actions)
   - Backend → Render (auto-deploy)
```
