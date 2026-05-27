Extracting and viewing WhatsApp data safely without relying on sketchy third-party closed-source tools is a great project. Because of Android’s sandboxing restrictions and WhatsApp’s end-to-end encryption, the architecture requires splitting this into two distinct phases: an **Extractor Pipeline** (to safely pull and decrypt the data from Android) and a **Mac Desktop Viewer** (to parse, reconstruct, and read the media).

Here is a comprehensive technical blueprint to build this system yourself.

---

## Phase 1: The Android Extractor Pipeline

On Android 11 and newer, WhatsApp stores its unencrypted operational database inside its secure app sandbox (`/data/data/com.whatsapp`), which is inaccessible unless the phone is rooted. However, we can build an extraction pipeline that targets the **local backup system** and unencrypted **media directory**.

### Step 1: Extract the Raw Media and Encrypted DB

Your extraction script or tool can leverage Android Debug Bridge (`adb`) to safely pull the files over a USB connection without sending any data to the cloud.

The media and encrypted database directories are located in the shared storage space:

* **Media Path:** `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Media/`
* **Encrypted Database Path:** `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Databases/msgstore.db.crypt14` *(or `.crypt15` depending on your version)*

You can write a simple shell script or Python wrapper utilizing `subprocess` to pull these components to your local machine:

```bash
# Pull the entire media directory (Images, Videos, Documents/PDFs)
adb pull /sdcard/Android/media/com.whatsapp/WhatsApp/Media/ ./whatsapp_extracted/Media/

# Pull the most recent encrypted chat database
adb pull /sdcard/Android/media/com.whatsapp/WhatsApp/Databases/msgstore.db.crypt14 ./whatsapp_extracted/msgstore.db.crypt14

```

### Step 2: Decrypt the Database safely

The `msgstore.db.crypt14` file is an AES-256 encrypted SQLite database. To decrypt it, you need the unique cryptographic key assigned to your account.

* **If the phone is rooted:** You can extract the key file directly via ADB from `/data/data/com.whatsapp/files/key`.
* **If the phone is not rooted:** The safest legal approach is to turn on **End-to-End Encrypted Backups** within your WhatsApp settings on the phone. Opt to use the **64-digit encryption key** rather than a password. Write down this 64-digit hex key string.

With your 64-digit key or key file, you can integrate a Python script using the `pycryptodome` library to handle the AES decryption locally on your Mac. The file structure consists of a specific header, an initialization vector (IV), the encrypted data block, and a footer.

---

## Phase 2: The Mac Desktop Viewer App

Once your extractor outputs a decrypted `msgstore.db` (which is standard SQLite) and a structured `Media/` folder, you can build a lightweight desktop app to view them.

An excellent stack for this on macOS is **Electron + React** or a **Python-based FastAPI back-end with a Tailwind/HTML front-end** wrapped in an app window via PyInstaller.

### 1. Database Schema Mapping

Your Mac app needs an SQLite client layer to query the decrypted `msgstore.db`. Open the database and focus on these primary tables to reconstruct the threads:

| Table | Key Columns Used | Purpose |
| --- | --- | --- |
| `chat` | `_id`, `jid_row_id`, `subject` | Holds chat rooms/contacts. `subject` identifies group names. |
| `message` | `_id`, `chat_row_id`, `from_me`, `text_data`, `timestamp` | Stored text messages, timestamps, and relational foreign keys. |
| `message_media` | `message_row_id`, `file_path`, `file_size`, `mime_type` | Links specific rows in `message` to local file paths in your `Media/` folder. |

### 2. File Path Resolution Engine

When WhatsApp downloads media on Android, it writes the relative path into the database (e.g., `WhatsApp Images/Sent/IMG-XYZ.jpg`).

Your viewer application must include a path mapping utility. When rendering a message row with a media attachment:

1. Parse the `file_path` column from the database entry.
2. Direct the UI source tag to look inside your locally extracted `./whatsapp_extracted/Media/` directory.
3. Dynamically map the standard MIME types to render the appropriate UI components:

```javascript
// Example component routing logic inside the Viewer App
if (mimeType.startsWith('image/')) {
    return <img src={`local-file-protocol://${localMAPPEDPath}`} alt="Chat Attachment" />;
} else if (mimeType.startsWith('video/')) {
    return <video src={`local-file-protocol://${localMAPPEDPath}`} controls />;
} else if (mimeType === 'application/pdf') {
    return <iframe src={`local-file-protocol://${localMAPPEDPath}`} title="PDF Viewer" />;
}

```

---

## Technical Considerations for Security

* **Local-Only Execution:** Ensure your desktop viewer never makes external API requests. Keep your code running completely sandbox-isolated so no chat indexes or decrypted files leak.
* **SQL CIPHER Note:** If you are dealing with a direct memory image rather than a `.crypt` file, some database versions use SQLCipher instead of standard SQLite. If you hit encryption blocks inside the file itself, utilize the `pysqlcipher3` library to pass the raw key arguments.
