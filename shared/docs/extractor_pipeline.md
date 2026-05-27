# Extractor Pipeline Breakdown

Shared reference for the **extractor** app (`extractor/`). Derived from PRD §4.1, §8.2, and `project_plan.md`. The pipeline runs entirely on your Mac over USB/ADB—no network.

Interactive checklist: [`extractor/checklist/index.html`](../../extractor/checklist/index.html).

## High-Level Flow

```mermaid
flowchart TD
    A[Prerequisites] --> B[ADB: detect device]
    B --> C[Verify WhatsApp installed]
    C --> D[Obtain decryption key]
    D --> E[Pull Media + encrypted DB]
    E --> F[Validate transferred files]
    F --> G[Decrypt msgstore]
    G --> H{Valid SQLite?}
    H -->|yes| I[Organize output + metadata]
    H -->|no| J[SQLCipher path or retry key]
    J --> G
    I --> K[Ready for Viewer Phase 2]
```

## Components (PRD §8.2)

| Component | Responsibility | REQ IDs |
|-----------|----------------|---------|
| **ADB Manager** | Device detection, connection validation | 1.1, 1.2 |
| **Key Provider** | Rooted key pull or manual 64-digit hex | 1.8, 1.9, SEC-4 |
| **File Puller** | Media + encrypted database over ADB | 1.3–1.7 |
| **Decryptor** | AES-256, crypt14/crypt15, optional SQLCipher | 1.10–1.13 |
| **Validator** | Post-pull and post-decrypt integrity | 1.7, 1.11 |
| **Organizer** | `whatsapp_extracted/` layout + metadata | 1.14 |

---

## Stage 0: Prerequisites (before code runs)

User-facing setup—not automated yet, but required for every run.

1. **Mac**: macOS 12+, ADB on `PATH`, ~2× device WhatsApp size free disk.
2. **Phone**: Android 11+, USB debugging on, RSA fingerprint accepted.
3. **Privacy**: Confirm you will not upload extracted data anywhere.

**Verify:**
```bash
adb version
adb devices   # device must show "device", not "unauthorized"
```

---

## Stage 1: ADB Manager

| Step | Action | REQ |
|------|--------|-----|
| 1.1 | List devices; fail clearly if 0 or >1 without selection | 1.1 |
| 1.2 | `pm list packages` (or path probe) for `com.whatsapp` | 1.2 |

**Paths to know:**
- Media: `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Media/`
- DBs: `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Databases/`
- Key (root): `/data/data/com.whatsapp/files/key`

---

## Stage 2: Key Provider

| Path | When | Action | REQ |
|------|------|--------|-----|
| **Rooted** | `su` or root shell available | `adb pull` (or `adb shell cat`) from `files/key` | 1.8 |
| **Non-rooted** | Default for most users | User enables E2E encrypted backup; copies **64-digit hex** key from WhatsApp settings | 1.9 |

**Security (SEC-4):** Key never logged, never written to `metadata.json` in plaintext; optional keychain later (SEC-7).

---

## Stage 3: File Puller

| Step | Command / behavior | REQ |
|------|-------------------|-----|
| 3.1 | `adb pull` entire `Media/` tree to local staging | 1.3 |
| 3.2 | `adb pull` latest `msgstore.db.crypt14` or `.crypt15` | 1.4, 1.5 |
| 3.3 | Progress / byte counts during transfer | 1.6 |
| 3.4 | Size/hash compare or file existence checks | 1.7 |

**Note:** Large media pulls dominate time; target ≥10 MB/s (NFR §7.1).

---

## Stage 4: Decryptor + Validator

| Step | Detail | REQ |
|------|--------|-----|
| 4.1 | Parse crypt header (version 14 vs 15), IV, ciphertext, footer | 1.5, 1.10 |
| 4.2 | AES-256 decrypt with `pycryptodome` | 1.10 |
| 4.3 | `sqlite3` pragma or header check → valid DB | 1.11 |
| 4.4 | If encrypted at page level → `pysqlcipher3` branch | 1.13 |
| 4.5 | Actionable errors (bad key, corrupt file, wrong format) | 1.12 |

---

## Stage 5: Organizer (output contract)

Final layout consumed by Phase 2 viewer:

```
./whatsapp_extracted/
  ├── msgstore.db          # decrypted SQLite
  ├── Media/
  │   ├── WhatsApp Images/
  │   ├── WhatsApp Video/
  │   ├── WhatsApp Documents/
  │   └── ...
  └── metadata.json        # timestamp, device model, Android version, crypt version — NOT the key
```

| Field in metadata.json | Example |
|------------------------|---------|
| `extracted_at` | ISO-8601 |
| `device_model` | from `adb shell getprop` |
| `android_version` | SDK / release |
| `crypt_version` | `crypt14` \| `crypt15` |
| `rooted` | boolean |
| `media_bytes` | integer |
| `db_bytes` | integer |

---

## Implementation Order (PRD §9 Phase 1–2)

1. ADB detect + single-file pull POC  
2. Decrypt module + fixture DB tests  
3. Full media pull + progress  
4. Rooted + non-root key paths  
5. Validator + organizer + CLI prompts  
6. Integration tests (crypt14/15, error cases)

---

## Handoff to Viewer

Pipeline is **done** when:
- `msgstore.db` opens in SQLite and has `chat`, `message`, `message_media`, `jid`
- `Media/` paths in DB resolve under `whatsapp_extracted/Media/`
- No network calls were made during the run (SEC-1)
