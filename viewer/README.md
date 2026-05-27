# Viewer

Phase 2 Mac desktop app: open decrypted `msgstore.db`, browse chats, render media inline, search and export — **local only, no network**.

**Stack (TBD per PRD):**

- **Option A:** Electron + React + TypeScript + `better-sqlite3`
- **Option B:** Python (FastAPI/Flask) + HTML/Tailwind + PyInstaller/py2app

## Layout

```
viewer/
├── src/             # App source (UI, DB layer, path resolver, export)
└── tests/           # Parser tests, UI tests, schema adapters
```

## Input

Opens a folder produced by the extractor:

```
whatsapp_extracted/
├── msgstore.db
├── Media/
└── metadata.json
```

## Planned layers (`src/`)

| Layer | Responsibility |
|-------|----------------|
| Database | SQLite queries — `chat`, `message`, `message_media`, `jid` |
| Models | Chat, message, contact, media entities |
| Path resolver | DB `file_path` → files under `Media/` |
| UI | Chat list, thread, media viewers, search, export |

Requirements: PRD §4.2 (REQ-2.1–REQ-2.21).
