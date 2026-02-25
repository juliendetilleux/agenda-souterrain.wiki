# Translations

## UI Translations (i18n)

The frontend uses **i18next** for interface translations.

### Supported Languages
| Code | Language |
|------|----------|
| `fr` | French (default) |
| `en` | English |
| `nl` | Dutch |
| `de` | German |

### Configuration
- Language detector: browser preference → stored preference
- Namespace-based organization
- Translation files in `frontend/src/i18n/locales/`
- Calendar-level language setting overrides for content

---

## Content Translation

Events and comments can be translated on-demand.

### Translation Backends

| Backend | Config Value | Description |
|---------|-------------|-------------|
| **LibreTranslate** | `libretranslate` | Self-hosted open-source (default) |
| **MyMemory** | `mymemory` | Free online API |
| **Lingva** | `lingva` | Privacy-friendly frontend for Google Translate |

Set via `TRANSLATION_BACKEND` environment variable.

### Event Translation
```
POST /calendars/{cal_id}/events/{eid}/translate?target_lang=en
```

Translates:
- `title` → target language
- `notes` → target language

Result cached in `event.translations`:
```json
{
  "en": {
    "title": "Team Meeting",
    "notes": "Weekly sync with the team..."
  },
  "nl": {
    "title": "Teamvergadering",
    "notes": "Wekelijkse sync met het team..."
  }
}
```

### Comment Translation
```
POST /calendars/{cal_id}/events/{eid}/comments/{cid}/translate?target_lang=en
```

Result cached in `comment.translations`:
```json
{
  "en": {
    "content": "Great event!"
  }
}
```

### Auto-Translation Hook
The frontend `useAutoTranslate` hook can automatically trigger translation when:
- Calendar language changes
- User switches language preference
- Cached translation doesn't exist for target language

### Caching
- Translations are stored directly in the database (JSON field)
- No re-translation if the cached version exists
- Re-translates only when content is updated
