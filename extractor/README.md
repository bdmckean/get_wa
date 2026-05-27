# Extractor

Phase 1 pipeline: detect Android device via ADB, pull WhatsApp media and encrypted database, decrypt locally, emit `whatsapp_extracted/`.

**Stack (planned):** Python 3.9+, `pycryptodome`, optional `pysqlcipher3`, ADB on host.

## Layout

```
extractor/
├── checklist/       # Interactive pipeline checklist (HTML, local-only)
├── src/             # Python package (adb, pull, decrypt, validate, organize)
└── tests/           # Unit + integration tests (fixtures, crypt14/15)
```

## Pipeline checklist

Step-by-step guide while building or running extraction:

```bash
open checklist/index.html
# or: cd checklist && python3 -m http.server 8765
```

## Planned modules (`src/`)

| Module | PRD component |
|--------|----------------|
| `adb` | ADB Manager — REQ-1.1, 1.2 |
| `pull` | File Puller — REQ-1.3–1.7 |
| `decrypt` | Decryptor — REQ-1.8–1.13 |
| `validate` | Validator — REQ-1.7, 1.11 |
| `organize` | Organizer — REQ-1.14 |

See [`../shared/docs/extractor_pipeline.md`](../shared/docs/extractor_pipeline.md).

## Output

Default path (configurable later): `whatsapp_extracted/` at repo root or user-chosen directory.
