# Development Workflow

## Git Flow

```
master (production)
  ▲
  │ merge (--admin to bypass protection)
  │
develop (integration)
  ▲
  │ PR + CI tests
  │
feature/branch-name
```

### Branch Naming
- `feature/description` — new features
- `fix/description` — bug fixes
- `perf/description` — performance improvements

### Rules
1. **Never code directly on `master` or `develop`**
2. Always create a feature branch from `develop`
3. Bump version in `frontend/package.json` in the feature branch
4. Run full tests before merging
5. PR to `develop` first, then `develop` to `master`

---

## Version Bumping

Version is tracked in `frontend/package.json`:

| Change Type | Bump | Example |
|-------------|------|---------|
| Bug fix, performance | Patch | 1.7.1 → 1.7.2 |
| New feature | Minor | 1.7.1 → 1.8.0 |
| Breaking change | Major | 1.7.1 → 2.0.0 |

**Always bump in the same branch as the code changes.**

---

## Testing

### Run All Tests

**Frontend**:
```bash
cd frontend
npx vitest run        # unit tests
npm run build         # TypeScript + production build
```

**Backend**:
```bash
cd backend
python -m pytest tests/test_unit.py tests/test_utils.py -v
python -m py_compile app/main.py   # syntax check
```

### Test Requirements
- All tests must pass before merging
- CI runs automatically on PRs to `develop`
- Frontend: vitest + production build
- Backend: pytest + PostgreSQL test database

---

## Merge & Deploy Process

```bash
# 1. Create feature branch
git checkout develop
git pull
git checkout -b feature/my-feature

# 2. Implement changes
# ... code ...

# 3. Bump version in frontend/package.json

# 4. Run tests
cd frontend && npx vitest run && npm run build && cd ..
cd backend && python -m pytest tests/ -v && cd ..

# 5. Commit and push
git add .
git commit -m "feat: description"
git push -u origin feature/my-feature

# 6. Create PR to develop
gh pr create --base develop --title "feat: description" --body "..."

# 7. Wait for CI, then merge
gh pr merge --merge

# 8. Deploy to production
gh pr create --base master --head develop --title "Release v1.x.x"
gh pr merge --merge --admin

# 9. Backend auto-deploys on Render
# 10. Frontend deploys via GitHub Actions
```

---

## Local Development

### Start Backend
```bash
cd backend
source venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Start Frontend
```bash
cd frontend
npm run dev
```

### Docker (Full Stack)
```bash
docker-compose up -d
cd frontend && npm run dev
```

---

## Code Quality

- **Backend**: Python type hints, Pydantic validation, SQLAlchemy ORM
- **Frontend**: TypeScript strict mode, ESLint, Vite fast refresh
- **Formatting**: Consistent style enforced by tooling
- **Tests**: Vitest (frontend), pytest (backend)
