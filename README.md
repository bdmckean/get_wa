# get_wa

Privacy-focused, local-only WhatsApp data **extractor** and **viewer** for macOS + Android (see [PRD.md](PRD.md)).

## Repository layout

```
get_wa/
├── extractor/          # Phase 1: ADB pull, decrypt, organize output
├── viewer/             # Phase 2: browse chats and media from extracted data
├── shared/docs/        # Cross-app architecture and pipeline notes
├── PRD.md
└── project_plan.md
```

## Apps

| App | Directory | Output / input |
|-----|-----------|----------------|
| **Extractor** | [`extractor/`](extractor/) | Produces `./whatsapp_extracted/` (decrypted `msgstore.db` + `Media/`) |
| **Viewer** | [`viewer/`](viewer/) | Reads `whatsapp_extracted/` — no network |

## Quick start

**Extractor checklist** (manual pipeline walkthrough):

```bash
open extractor/checklist/index.html
```

**Extractor implementation** (when available):

```bash
cd extractor
# python -m extractor ...
```

**Viewer** (when available):

```bash
cd viewer
# stack TBD: Electron+React or Python desktop — see viewer/README.md
```

## Shared contract

The extractor writes a directory the viewer opens:

```
whatsapp_extracted/
├── msgstore.db
├── Media/
└── metadata.json
```

Details: [`shared/docs/extractor_pipeline.md`](shared/docs/extractor_pipeline.md).
