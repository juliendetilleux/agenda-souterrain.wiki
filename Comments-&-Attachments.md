# Comments & Attachments

## Event Comments

Authenticated users can leave comments on events.

### Features
- One-to-many per event
- Only authenticated users can post
- Users can delete their own comments
- Comments can be translated (same system as events)
- Translations cached in `translations` JSON field

### Endpoints

```
GET    /calendars/{cal_id}/events/{eid}/comments              # List (requires read_only+)
POST   /calendars/{cal_id}/events/{eid}/comments              # Create (requires auth)
DELETE /calendars/{cal_id}/events/{eid}/comments/{cid}        # Delete own
POST   /calendars/{cal_id}/events/{eid}/comments/{cid}/translate?target_lang=en
```

### Comment Schema
```json
{
  "id": "uuid",
  "event_id": "uuid",
  "user_id": "uuid",
  "user_name": "John Doe",
  "content": "Great event!",
  "translations": {
    "en": {"content": "Great event!"},
    "fr": {"content": "Super événement !"}
  },
  "created_at": "2025-01-15T10:30:00"
}
```

---

## Event Attachments

Authenticated users can upload files to events.

### Features
- One-to-many per event
- Max file size: **10 MB**
- MIME-type validation (whitelist)
- Stored with UUID filename (prevents path traversal)
- Storage backends: **local filesystem** or **Cloudflare R2**
- Users can delete their own attachments

### Endpoints

```
GET    /calendars/{cal_id}/events/{eid}/attachments           # List
POST   /calendars/{cal_id}/events/{eid}/attachments           # Upload (multipart/form-data)
DELETE /calendars/{cal_id}/events/{eid}/attachments/{aid}     # Delete own
```

### Serving Files
```
GET /uploads/{stored_filename}
```
- **Local storage**: Serves file directly from `UPLOAD_DIR`
- **R2 storage**: Redirects to Cloudflare R2 public URL
- No authentication required (files accessed by UUID filename)

### Attachment Schema
```json
{
  "id": "uuid",
  "event_id": "uuid",
  "user_id": "uuid",
  "user_name": "John Doe",
  "original_filename": "meeting-notes.pdf",
  "stored_filename": "a1b2c3d4-e5f6-7890-abcd-ef1234567890.pdf",
  "mime_type": "application/pdf",
  "file_size": 245760,
  "created_at": "2025-01-15T10:30:00"
}
```

### MIME Validation

**Two-stage validation** (v1.8.0):
1. **Magic bytes detection**: The server reads the first bytes of the uploaded file to determine the real MIME type (not the client-provided `Content-Type` header)
2. **Whitelist check**: The detected MIME type must be in the allowed set

Supported magic signatures: JPEG (`FF D8 FF`), PNG (`89 50 4E 47`), GIF (`47 49 46`), WebP (`RIFF...WEBP`), PDF (`%PDF`), ZIP/Office (`PK`), 7z.

For ZIP-based formats (.docx, .xlsx), the client `Content-Type` refines the detected type. For text files (CSV vs plain text), the same refinement applies.

### Allowed MIME Types
- Documents: PDF, Word (.doc, .docx), Excel (.xls, .xlsx), text, CSV
- Images: JPEG, PNG, GIF, WebP
- Archives: ZIP, 7z

---

## Cascade Behavior

When an event is deleted:
- All comments are cascade-deleted
- All attachments are cascade-deleted
- Attachment files are removed from storage
