# Project Structure

```
agenda-souterrain/
│
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI app, routers, middleware, lifespan
│   │   ├── config.py                # Pydantic Settings (env vars)
│   │   ├── database.py              # AsyncSession engine (SQLAlchemy)
│   │   │
│   │   ├── models/                  # SQLAlchemy ORM models
│   │   │   ├── user.py              # User model
│   │   │   ├── calendar.py          # Calendar + SubCalendar models
│   │   │   ├── event.py             # Event + EventSignup models
│   │   │   ├── access.py            # CalendarAccess + AccessLink + Permission enum
│   │   │   ├── group.py             # Group + group_members junction
│   │   │   ├── invitation.py        # PendingInvitation model
│   │   │   ├── comment.py           # EventComment model
│   │   │   ├── attachment.py        # EventAttachment model
│   │   │   ├── tag.py               # Tag + event_tags junction
│   │   │   └── custom_field.py      # CustomEventField model
│   │   │
│   │   ├── schemas/                 # Pydantic request/response schemas
│   │   │   ├── auth.py              # Login, Register, Token schemas
│   │   │   ├── calendar.py          # Calendar CRUD schemas
│   │   │   ├── event.py             # Event CRUD schemas
│   │   │   ├── sharing.py           # Access, links, invitations schemas
│   │   │   └── admin.py             # Admin-only schemas
│   │   │
│   │   ├── routers/                 # API endpoint handlers
│   │   │   ├── auth.py              # /auth/* routes
│   │   │   ├── calendars.py         # /calendars/* routes
│   │   │   ├── events.py            # /calendars/{id}/events/* routes
│   │   │   ├── sharing.py           # Access links, permissions, invites
│   │   │   ├── comments.py          # Event comments
│   │   │   ├── attachments.py       # File uploads
│   │   │   ├── tags.py              # Tag management
│   │   │   ├── admin.py             # /admin/* routes
│   │   │   └── deps.py              # Dependency injection (auth, permissions)
│   │   │
│   │   ├── services/                # Business logic services
│   │   │   ├── email.py             # Resend email service
│   │   │   ├── storage.py           # File storage (local / R2)
│   │   │   └── translation.py       # Translation backends
│   │   │
│   │   ├── utils/                   # Utility functions
│   │   │   ├── security.py          # JWT tokens, bcrypt hashing
│   │   │   ├── permissions.py       # Permission resolution logic
│   │   │   ├── cookies.py           # HTTP-only cookie helpers
│   │   │   └── ical.py              # iCalendar export
│   │   │
│   │   └── middleware/
│   │       └── csrf.py              # CSRF token validation
│   │
│   ├── alembic/                     # Database migrations
│   │   ├── env.py
│   │   └── versions/                # Migration files
│   │
│   ├── tests/                       # Backend tests (pytest)
│   │   ├── test_unit.py
│   │   ├── test_utils.py
│   │   ├── test_auth.py
│   │   ├── test_crud.py
│   │   └── test_sharing.py
│   │
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── start.sh
│   └── uploads/                     # File storage directory
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx                  # Routes, auth check, token refresh
│   │   ├── main.tsx                 # Entry point, React Query, SW registration
│   │   │
│   │   ├── api/                     # API client layer
│   │   │   ├── client.ts            # Axios instance, interceptors
│   │   │   ├── auth.ts              # Auth API functions
│   │   │   ├── calendar.ts          # Calendar/event API functions
│   │   │   └── admin.ts             # Admin API functions
│   │   │
│   │   ├── components/              # React components (~34 files)
│   │   │   ├── Calendar/            # FullCalendar wrapper, event rendering
│   │   │   ├── Event/               # Event modal, detail view, signups
│   │   │   ├── Settings/            # Calendar settings, access controls
│   │   │   ├── Sidebar/             # Sub-calendar list, tag filters
│   │   │   ├── SubCalendar/         # Sub-calendar CRUD
│   │   │   └── ui/                  # ErrorBoundary, modals, shared UI
│   │   │
│   │   ├── pages/                   # Route-based page components
│   │   │   ├── LoginPage.tsx
│   │   │   ├── RegisterPage.tsx
│   │   │   ├── CalendarPage.tsx
│   │   │   ├── SettingsPage.tsx
│   │   │   ├── HomePage.tsx
│   │   │   └── ...
│   │   │
│   │   ├── hooks/                   # Custom React hooks
│   │   │   ├── useAutoTranslate.ts
│   │   │   └── useConfirm.ts
│   │   │
│   │   ├── store/                   # Zustand state stores
│   │   │   ├── authStore.ts         # Auth state (user, isAuthenticated)
│   │   │   ├── calendarStore.ts     # Calendar UI state (view, filters)
│   │   │   └── pwaStore.ts          # PWA install state
│   │   │
│   │   ├── types/                   # TypeScript type definitions
│   │   │   └── index.ts
│   │   │
│   │   └── i18n/                    # Internationalization
│   │       ├── index.ts             # i18next config
│   │       └── locales/             # fr, en, nl, de translations
│   │
│   ├── public/
│   │   ├── manifest.json            # PWA manifest
│   │   ├── sw.js                    # Service worker
│   │   ├── icon-192.png
│   │   └── icon-512.png
│   │
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── tailwind.config.js
│
├── docker-compose.yml               # Local dev environment
│
└── .github/workflows/
    ├── ci.yml                       # Tests (frontend + backend)
    └── deploy-frontend.yml          # Cloudflare Pages deploy
```
