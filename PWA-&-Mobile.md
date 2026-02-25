# PWA & Mobile

## Progressive Web App

Agenda Souterrain is installable as a **Progressive Web App** on desktop and mobile.

---

## Manifest (`public/manifest.json`)

```json
{
  "name": "Agenda Souterrain",
  "short_name": "Agenda",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#f8f7f4",
  "theme_color": "#292524",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

---

## Service Worker (`public/sw.js`)

### Strategy
- **Cache-first** for app shell (`/` and `/index.html`)
- **Network-first** for navigation requests
- Falls back to cached `/index.html` for SPA routing

### Lifecycle
1. **Install**: Pre-caches app shell, calls `skipWaiting()`
2. **Activate**: Cleans old cache versions, claims all clients
3. **Fetch**: Intercepts navigation, serves from cache or network

### Limitations
- Minimal caching — only ensures installability
- No offline data sync (events require network)
- No push notifications

---

## Installation Flow

### Desktop / Android (Chrome, Edge)

1. Browser fires `beforeinstallprompt` event
2. App captures it in `usePwaStore.deferredPrompt`
3. UI shows install banner/button
4. User clicks → `deferredPrompt.prompt()` triggers browser install dialog
5. On accept → app installs to home screen/taskbar
6. Runs in `standalone` mode (no browser chrome)

### iOS (Safari)

1. Manual process: Share → Add to Home Screen
2. Uses `<link rel="apple-touch-icon">` and manifest meta tags
3. Runs in standalone mode

---

## PWA State Management (`pwaStore`)

```typescript
{
  deferredPrompt: BeforeInstallPromptEvent | null,  // captured prompt
  dismissed: boolean,          // user dismissed install banner (persisted)
  isStandalone: boolean        // running as installed app
}
```

### Detection
```javascript
// Detect if running as installed PWA
const isStandalone =
  window.matchMedia('(display-mode: standalone)').matches ||
  window.navigator.standalone;  // iOS
```

---

## Mobile UX Features

- **Responsive design**: TailwindCSS breakpoints
- **Sidebar drawer**: Slides in on mobile, toggleable
- **Touch-friendly**: FullCalendar touch events for swipe navigation
- **Install prompt**: Banner with dismiss option (persisted in localStorage)
- **Standalone mode**: Adapts UI when running as installed app
