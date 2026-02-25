# CI/CD Pipelines

## Overview

Two GitHub Actions workflows automate testing and deployment.

---

## CI — Tests (`ci.yml`)

**Triggers**: Push to `develop`, Pull requests to `develop`

### Frontend Job
1. Node.js 22, npm cache
2. `npm ci` — install dependencies
3. `npm run build` — TypeScript compilation + Vite build
4. `npx vitest run` — run unit tests

### Backend Job
1. Python 3.12, pip cache
2. PostgreSQL 15 service container (health-checked)
3. `pip install -r requirements.txt`
4. `python -m pytest tests/test_unit.py tests/test_utils.py -v`
5. Test database: `agenda_test_db`

---

## Deploy Frontend (`deploy-frontend.yml`)

**Trigger**: Push to `master`

### Steps
1. Checkout code
2. Node.js 22 setup
3. `npm ci` — install dependencies
4. `npm run build` — production build with `VITE_API_URL` from secrets
5. Deploy to **Cloudflare Pages** via `wrangler-action`

### Required Secrets
| Secret | Description |
|--------|-------------|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |
| `VITE_API_URL` | Production API base URL |

---

## Backend Deployment

The backend is deployed on **Render** with auto-deploy on push to `master`.

No GitHub Actions workflow needed — Render watches the `master` branch directly.

### Render Build Process
1. Pull latest `master`
2. Build Docker image
3. Run `start.sh` (migrations + uvicorn)

---

## Workflow Diagram

```
Feature Branch ──PR──▶ develop ──merge──▶ master
                          │                   │
                          ▼                   ▼
                      CI Tests            Deploy:
                   (frontend +         ┌── Cloudflare Pages (frontend)
                    backend)           └── Render auto-deploy (backend)
```
