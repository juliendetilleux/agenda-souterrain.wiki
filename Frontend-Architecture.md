# Frontend Architecture

The frontend is a **React 18 + TypeScript** SPA built with **Vite** and styled with **TailwindCSS**.

---

## Entry Point (`main.tsx`)

1. Sets up **React Query** (QueryClient) with 5 min stale time, 1 retry
2. **Service Worker** registered automatically by `vite-plugin-pwa` (Workbox precaching + runtime API cache)
3. Clears legacy localStorage auth data
4. Renders `<App />` wrapped in `QueryClientProvider`

---

## Application Shell (`App.tsx`)

### Initialization
- Calls `authApi.getMe()` on mount → syncs to `useAuthStore`
- Captures `beforeinstallprompt` event → `usePwaStore`
- Detects standalone mode (installed PWA)

### Token Refresh
- **Proactive refresh** every 13 minutes via `authApi.getMe()` (routed through the API client interceptor)
- **Visibility-based refresh** when tab becomes visible (same `getMe()` path)
- All refresh calls share the API client's single `isRefreshing` flag — no parallel `/auth/refresh` race conditions
- On failure: automatic logout (handled by interceptor)

### Routing (React Router v6)

| Path | Component | Auth |
|------|-----------|------|
| `/` | HomePage | Optional |
| `/login` | LoginPage | Public |
| `/register` | RegisterPage | Public |
| `/verify-email` | VerifyEmailPage | Public |
| `/forgot-password` | ForgotPasswordPage | Public |
| `/reset-password` | ResetPasswordPage | Public |
| `/new` | CreateCalendarPage | Superadmin |
| `/c/:slug` | CalendarPage | Optional (respects permissions) |
| `/c/:slug/settings` | SettingsPage | Admin |
| `/privacy` | PrivacyPage | Public |

---

## State Management

### Zustand Stores

#### `authStore`
- `user`, `isAuthenticated`, `isLoading`
- Persists user to `localStorage` (`auth-user`) for instant restore on reload
- Hydrated on app load: `isLoading: !storedUser` (no spinner if cached user exists)
- `clearSession()`: synchronous — clears local state only (used by interceptor and App.tsx startup)
- `logout()`: async — calls `POST /auth/logout` (best-effort) then clears local state (used by UI logout buttons)

#### `calendarStore`
- `visibleSubCalendarIds` — filtered sub-calendars
- `currentView` — FullCalendar view (month/week/day/list/year)
- `currentDate` — current date position
- `accessToken` — public link token (`?token=...`)
- `effectivePermission` — resolved permission for current user
- `isOwner` — whether current user owns the calendar
- `selectedTagFilters` — active tag filters
- `sidebarOpen` — mobile drawer state
- `resetFilters()` — resets UI-only state (tag filters, sub-calendar visibility, sidebar) when navigating between calendars. Does NOT reset `effectivePermission` or `isOwner` (fixed in v1.9.0 — prevents permission loss after background return)

#### `pwaStore`
- `deferredPrompt` — captured install prompt event
- `dismissed` — user dismissed install banner
- `isStandalone` — app running as installed PWA

### localStorage Caching Pattern
Permission data (`my-permission`) is cached in `localStorage` (`perm-{calendarId}` key) and used as React Query `placeholderData` in both `CalendarPage` and `SettingsPage`. This ensures permissions are available instantly on tab restore, preventing "Access Denied" flashes while the API refetches.

---

## API Client (`api/client.ts`)

### Axios Instance
- Base URL: `VITE_API_URL` or `/v1`
- Credentials: `withCredentials: true` (sends cookies)
- Timeout: 15 seconds

### Request Interceptor
- Adds `X-CSRF-Token` header from cookie for state-changing requests
- Appends `?token=` query param for public link access

### Response Interceptor (Auto-Refresh)
1. On **401 response** → attempt token refresh via `/auth/refresh`
2. Queue pending requests while refresh is in progress (single `isRefreshing` flag)
3. On refresh success → retry all queued requests
4. On refresh failure → logout user
5. Skip refresh for auth endpoints (`/login`, `/register`, `/refresh`)

---

## Key Libraries

| Library | Purpose |
|---------|---------|
| **FullCalendar** | Calendar UI (month, week, day, list, multi-month views) |
| **React Query v5** | Server-state caching, auto-refetch, optimistic updates |
| **Zustand v5** | Lightweight client state management |
| **Axios** | HTTP client with interceptors |
| **react-hot-toast** | Toast notifications |
| **Leaflet** | Interactive maps for event locations |
| **Lucide React** | Icon library |
| **i18next** | Internationalization (fr, en, nl, de) |
| **date-fns** | Date formatting and manipulation |
| **rrule** | Recurrence rule parsing (RFC 5545) |

---

## Component Organization

```
components/
├── Calendar/          # FullCalendar wrapper, event rendering, navigation
├── Event/             # Event modal (create/edit), detail view, signup UI
├── Settings/          # Calendar settings tabs, access controls, ColoredItemTab<T> generic component
├── Sidebar/           # Sub-calendar list with toggles, tag filters
├── SubCalendar/       # Sub-calendar CRUD with color picker
└── ui/                # ErrorBoundary (i18n, soft retry), VerificationBanner, InstallPrompt,
                       # modals, form inputs, dropdown menus
```

---

## CalendarGrid Performance (v1.8.0)

- **`fcEvents`** memoized with `useMemo` — recomputed only when events, filters, sub-calendars, or language change
- **`renderEventContent`** and **`eventDidMount`** stabilized with `useCallback` — prevents FullCalendar from re-rendering all events on every parent render
- **Permission changes** handled via JSX props `selectable` and `editable` on FullCalendar (no imperative `useEffect` needed)
- **LocationPicker** (Leaflet, ~153kB) is lazy-loaded via `React.lazy()` in EventModal

## EventModal UX

- **Dirty check**: detects unsaved changes and shows `window.confirm()` on close (Escape key, X button, Cancel button)
- **Inline validation** (v1.9.0): title maxLength 500, notes maxLength 10000 with character counters near limits
- **Global error toast**: `QueryCache.onError` in `main.tsx` shows a toast for background refetch failures (when data was previously loaded)

---

## Custom Hooks

| Hook | Purpose |
|------|---------|
| `useAutoTranslate` | Translates event data when calendar language changes |
| `useConfirm` | Modal confirmation dialog for destructive actions |

---

## ColoredItemTab Generic Component (v2.0.0)

`SubCalendarsTab` and `TagsTab` share identical CRUD UI for colored items (list, inline edit, color picker, create form, delete with confirmation). The shared logic is extracted into a generic `ColoredItemTab<T>` component parameterized by:

| Prop | Purpose |
|------|---------|
| `queryKey` | React Query cache key (`"subcalendars"` or `"tags"`) |
| `i18nPrefix` | Translation key prefix (`"subcalendars"` or `"tags"`) |
| `fetchItems` | API method to list items |
| `createItem` | API method to create an item |
| `updateItem` | API method to update an item |
| `deleteItem` | API method to delete an item |

Each tab is now a ~20-line thin wrapper passing its specific API methods and i18n prefix.

---

## Bundle Analysis (v2.0.0)

`rollup-plugin-visualizer` is available as a dev dependency. Run with:

```bash
ANALYZE=true npm run build
```

Generates `dist/stats.html` — an interactive treemap of the production bundle (with gzip sizes).
