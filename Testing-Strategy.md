# Testing Strategy

## Backend Tests (pytest)

### Test Files

| File | Coverage |
|------|----------|
| `tests/test_unit.py` | Utility functions, helpers |
| `tests/test_utils.py` | Security, permissions, cookies |
| `tests/test_auth.py` | Auth endpoints (register, login, refresh, reset) |
| `tests/test_crud.py` | Calendar, event, sub-calendar CRUD |
| `tests/test_sharing.py` | Permissions, access links, groups, invitations |

### Running
```bash
cd backend

# All tests
python -m pytest tests/ -v

# Specific test file
python -m pytest tests/test_unit.py -v

# CI tests only
python -m pytest tests/test_unit.py tests/test_utils.py -v
```

### Database
- Tests use a separate `agenda_test_db` database
- PostgreSQL service required (CI uses container)
- Async tests with `pytest-asyncio`

---

## Frontend Tests (Vitest)

### Running
```bash
cd frontend

# Run all tests
npx vitest run

# Watch mode
npx vitest

# With coverage
npx vitest run --coverage
```

### Test Types
- **Unit tests**: Utility functions, hooks, store logic (`src/tests/unit.test.ts`)
- **Component tests** (v2.0.0): React component rendering with `@testing-library/react` + `jsdom` (`src/tests/components/`)

### Component Test Setup
- **Environment**: `jsdom` (configured in `vite.config.ts`)
- **Setup file**: `src/tests/setup.ts` — imports `@testing-library/jest-dom/vitest` matchers + cleanup between tests
- **Libraries**: `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`

### Component Test Coverage
| Component | Tests |
|-----------|-------|
| `ErrorBoundary` | Renders children, catches errors, soft retry recovery |
| `ColoredItemTab` | Fetches and renders items, empty state, form submission |

---

## Build Verification

The production build serves as an integration test:

```bash
cd frontend
npm run build
```

This catches:
- TypeScript compilation errors
- Import/export issues
- Missing dependencies
- Dead code references

---

## CI Pipeline

Tests run automatically via GitHub Actions on:
- Push to `develop`
- Pull requests targeting `develop`

### CI Steps
1. **Frontend**: `npm ci` → `npm run build` → `npx vitest run`
2. **Backend**: `pip install` → `pytest tests/test_unit.py tests/test_utils.py`

### Requirements
- All tests must pass before merge
- Build must succeed
- No manual approval needed (auto-merge possible)

---

## E2E Tests (Playwright)

End-to-end tests for full user journeys:
- Login → Calendar view → Event creation
- Sharing flows
- Permission enforcement

```bash
cd frontend
npx playwright test
```

---

## Testing Checklist

Before merging any PR:

- [ ] Frontend unit tests pass (`npx vitest run`)
- [ ] Frontend build succeeds (`npm run build`)
- [ ] Backend unit tests pass (`pytest tests/test_unit.py tests/test_utils.py -v`)
- [ ] Backend syntax check passes
- [ ] CI pipeline green
