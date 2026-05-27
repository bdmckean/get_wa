# Extractor Pipeline Checklist

Interactive walkthrough for **Phase 1** of the WhatsApp extractor (PRD §4.1).

## Open the checklist

```bash
# From repo root
open extractor/checklist/index.html

# Or serve locally (optional)
cd extractor/checklist && python3 -m http.server 8765
# → http://localhost:8765
```

## What it covers

| Phase | PRD components |
|-------|----------------|
| Prerequisites | System requirements §5.2 |
| ADB Manager | REQ-1.1, REQ-1.2 |
| Key Provider | REQ-1.8, REQ-1.9, SEC-4 |
| File Puller | REQ-1.3–REQ-1.7 |
| Decryptor | REQ-1.10–REQ-1.13 |
| Organizer | REQ-1.14 |
| Handoff | Viewer Phase 2 readiness |

Progress is stored in **browser `localStorage` only** — no server, no network.

## Related docs

- [`../../shared/docs/extractor_pipeline.md`](../../shared/docs/extractor_pipeline.md) — architecture breakdown
- [`../../PRD.md`](../../PRD.md) — full product requirements
- [`../README.md`](../README.md) — extractor app layout
