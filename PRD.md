# Product Requirements Document: WhatsApp Data Extractor & Viewer

## 1. Product Overview

### 1.1 Purpose
Build a privacy-focused, local-only tool to extract and view WhatsApp chat data from Android devices without relying on third-party closed-source tools or cloud services.

### 1.2 Problem Statement
Users want to access, backup, and view their WhatsApp chat history with full media (images, videos, documents) but:
- Third-party tools are often closed-source and pose security/privacy risks
- Cloud-based solutions expose private data to external servers
- Android sandboxing makes direct access difficult without root
- WhatsApp's encrypted database format requires specialized decryption

### 1.3 Solution
A two-phase system consisting of:
1. **Extractor Pipeline**: Python-based tool to safely extract and decrypt WhatsApp data via ADB
2. **Mac Desktop Viewer**: Local application to browse chats with full media support

---

## 2. Goals & Objectives

### 2.1 Primary Goals
- Extract WhatsApp chat database and media from Android devices securely
- Decrypt the WhatsApp database locally without external dependencies
- Provide a user-friendly interface to browse chat history with media
- Maintain complete data privacy (zero network requests, local-only operation)

### 2.2 Success Criteria
- Successfully extract and decrypt WhatsApp data from Android 11+ devices
- Support both rooted and non-rooted Android devices
- Render all media types (images, videos, PDFs) correctly in the viewer
- Complete extraction process in under 5 minutes for typical datasets
- Zero data leakage to external services

---

## 3. User Stories

### 3.1 As a User
- I want to extract my WhatsApp data from my Android phone via USB so I can back it up locally
- I want to decrypt my WhatsApp database without sending data to third-party services
- I want to view my chat history in a clean interface that resembles WhatsApp's UI
- I want to see all images, videos, and documents inline within the chat threads
- I want to search through my messages and filter by contact/group
- I want to export specific conversations or media to standard formats

### 3.2 As a Privacy-Conscious User
- I want confirmation that no data is sent over the network
- I want to verify the decryption happens locally on my machine
- I want the option to delete extracted data securely

---

## 4. Functional Requirements

### 4.1 Phase 1: Android Extractor Pipeline

#### 4.1.1 Data Extraction
- **REQ-1.1**: Detect connected Android device via ADB
- **REQ-1.2**: Verify WhatsApp is installed on the device
- **REQ-1.3**: Pull media directory from `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Media/`
- **REQ-1.4**: Pull encrypted database from `/storage/emulated/0/Android/media/com.whatsapp/WhatsApp/Databases/`
- **REQ-1.5**: Support both `.crypt14` and `.crypt15` database formats
- **REQ-1.6**: Display progress indicators during file transfer
- **REQ-1.7**: Validate file integrity after extraction

#### 4.1.2 Database Decryption
- **REQ-1.8**: Support rooted device key extraction from `/data/data/com.whatsapp/files/key`
- **REQ-1.9**: Support manual 64-digit encryption key input for non-rooted devices
- **REQ-1.10**: Decrypt database using AES-256 with `pycryptodome`
- **REQ-1.11**: Validate decrypted database is valid SQLite format
- **REQ-1.12**: Handle decryption errors gracefully with clear error messages
- **REQ-1.13**: Support SQLCipher format if detected

#### 4.1.3 Output Structure
- **REQ-1.14**: Create organized output directory structure:
  ```
  ./whatsapp_extracted/
    ├── msgstore.db (decrypted SQLite)
    ├── Media/
    │   ├── WhatsApp Images/
    │   ├── WhatsApp Video/
    │   ├── WhatsApp Documents/
    │   └── ...
    └── metadata.json (extraction timestamp, device info)
  ```

### 4.2 Phase 2: Mac Desktop Viewer Application

#### 4.2.1 Database Parsing
- **REQ-2.1**: Open and query decrypted `msgstore.db` SQLite database
- **REQ-2.2**: Parse `chat` table to list all conversations
- **REQ-2.3**: Parse `message` table to retrieve message content and metadata
- **REQ-2.4**: Parse `message_media` table to link media files to messages
- **REQ-2.5**: Handle database schema variations across WhatsApp versions

#### 4.2.2 User Interface
- **REQ-2.6**: Display chat list with contact/group names and last message preview
- **REQ-2.7**: Show message thread view with sender, timestamp, and content
- **REQ-2.8**: Render inline images with thumbnail/full-size toggle
- **REQ-2.9**: Embed video player for video attachments
- **REQ-2.10**: Display PDF documents in embedded viewer
- **REQ-2.11**: Show message delivery status indicators (sent/received)
- **REQ-2.12**: Display group chat participant info
- **REQ-2.13**: Support light/dark theme

#### 4.2.3 Search & Filter
- **REQ-2.14**: Full-text search across all messages
- **REQ-2.15**: Filter by contact/group
- **REQ-2.16**: Filter by date range
- **REQ-2.17**: Filter by media type

#### 4.2.4 Export Capabilities
- **REQ-2.18**: Export individual conversations to HTML
- **REQ-2.19**: Export messages to JSON format
- **REQ-2.20**: Bulk export media files from a conversation
- **REQ-2.21**: Export search results

---

## 5. Technical Requirements

### 5.1 Technology Stack

#### 5.1.1 Extractor Pipeline
- **Language**: Python 3.9+
- **Dependencies**:
  - `pycryptodome` - AES decryption
  - `pysqlcipher3` - SQLCipher support (optional)
  - Standard library: `subprocess`, `pathlib`, `json`
- **Platform**: macOS (with ADB installed)

#### 5.1.2 Viewer Application (Option A: Electron)
- **Frontend**: React 18+ with TypeScript
- **UI Framework**: Tailwind CSS or Material-UI
- **Desktop Framework**: Electron
- **Database Client**: `better-sqlite3` (Node.js SQLite binding)
- **Build Tool**: Vite or Create React App

#### 5.1.3 Viewer Application (Option B: Python)
- **Backend**: FastAPI or Flask
- **Frontend**: HTML/CSS/JavaScript with Tailwind
- **Database Client**: `sqlite3` (Python standard library)
- **Desktop Wrapper**: PyInstaller or py2app
- **Template Engine**: Jinja2

### 5.2 System Requirements
- macOS 12.0 (Monterey) or later
- Android device running Android 11+
- USB debugging enabled on Android device
- ADB (Android Debug Bridge) installed on Mac
- Minimum 4GB RAM
- Storage: 2x the size of WhatsApp data on device

### 5.3 Database Schema Support
Must support querying these primary tables:

| Table | Key Columns | Purpose |
|-------|-------------|---------|
| `chat` | `_id`, `jid_row_id`, `subject` | Chat rooms/contacts, group names |
| `message` | `_id`, `chat_row_id`, `from_me`, `text_data`, `timestamp` | Message content and metadata |
| `message_media` | `message_row_id`, `file_path`, `file_size`, `mime_type` | Media file references |
| `jid` | `_id`, `user`, `server` | Contact identifiers |

### 5.4 File Path Resolution
- **REQ-5.1**: Map database relative paths to extracted media directory
- **REQ-5.2**: Support MIME type detection for proper rendering:
  - `image/*` → Image viewer
  - `video/*` → Video player
  - `application/pdf` → PDF viewer
  - `audio/*` → Audio player
- **REQ-5.3**: Handle missing media files gracefully

---

## 6. Security & Privacy Requirements

### 6.1 Network Isolation
- **SEC-1**: No outbound network requests during extraction or viewing
- **SEC-2**: Implement network firewall checks/warnings in the viewer app
- **SEC-3**: All operations must run in local sandbox environment

### 6.2 Data Protection
- **SEC-4**: Encryption key must never be logged or stored unencrypted
- **SEC-5**: Provide secure deletion option for extracted data
- **SEC-6**: Warn users about file system permissions before extraction
- **SEC-7**: Support keychain/credential manager for storing encryption key (optional)

### 6.3 Code Security
- **SEC-8**: Open-source the entire codebase for transparency
- **SEC-9**: No dependencies on closed-source libraries
- **SEC-10**: Dependency vulnerability scanning in CI/CD
- **SEC-11**: Code signing for macOS application

---

## 7. Non-Functional Requirements

### 7.1 Performance
- Extract data at minimum 10 MB/s over USB connection
- Viewer app should load chat list in under 2 seconds
- Message thread should render in under 1 second for typical conversations
- Support databases with 100,000+ messages

### 7.2 Usability
- Extractor CLI should have clear step-by-step prompts
- Viewer UI should be intuitive without requiring documentation
- Error messages must be actionable and user-friendly
- Include troubleshooting guide for common issues

### 7.3 Reliability
- Handle interrupted extractions gracefully with resume capability
- Validate data integrity at each step
- Comprehensive error handling and logging
- Automated tests for core decryption and parsing logic

### 7.4 Maintainability
- Modular architecture for easy updates
- Support WhatsApp database schema changes
- Comprehensive documentation for developers
- Automated testing (unit tests, integration tests)

---

## 8. Architecture

### 8.1 System Architecture Diagram
```
┌─────────────────┐         USB/ADB          ┌──────────────────┐
│  Android Device │ ◄──────────────────────► │  Mac (Extractor) │
│                 │                           │                  │
│  - Media Files  │                           │  - ADB Client    │
│  - msgstore.db  │                           │  - Decryption    │
│    (encrypted)  │                           │  - File Organizer│
└─────────────────┘                           └────────┬─────────┘
                                                       │
                                                       ▼
                                              ┌─────────────────┐
                                              │ Extracted Data  │
                                              │                 │
                                              │ - msgstore.db   │
                                              │   (decrypted)   │
                                              │ - Media/        │
                                              └────────┬────────┘
                                                       │
                                                       ▼
                                              ┌─────────────────┐
                                              │  Viewer App     │
                                              │                 │
                                              │ - SQLite Reader │
                                              │ - UI Renderer   │
                                              │ - Media Player  │
                                              └─────────────────┘
```

### 8.2 Component Breakdown

#### Extractor Pipeline Components
1. **ADB Manager**: Device detection, connection validation
2. **File Puller**: Media and database extraction via ADB
3. **Decryptor**: AES-256 database decryption
4. **Validator**: File integrity checks
5. **Organizer**: Output directory structure creation

#### Viewer Application Components
1. **Database Layer**: SQLite query interface
2. **Data Models**: Chat, Message, Contact, Media entities
3. **Path Resolver**: Media file path mapping
4. **UI Components**:
   - Chat List View
   - Message Thread View
   - Media Viewers (Image, Video, PDF)
   - Search Interface
   - Export Module
5. **State Management**: Application state (selected chat, filters, etc.)

---

## 9. Implementation Phases

### Phase 1: Foundation (Week 1-2)
- Set up project structure and development environment
- Implement ADB detection and basic file extraction
- Create basic decryption module with test databases
- Build proof-of-concept SQLite query layer

### Phase 2: Extractor Pipeline (Week 3-4)
- Complete full media extraction
- Implement both rooted and non-rooted decryption paths
- Add progress indicators and error handling
- Create extraction validation tests
- Write CLI interface with clear prompts

### Phase 3: Viewer Foundation (Week 5-6)
- Choose and set up viewer tech stack (Electron vs Python)
- Implement database parsing for chat list
- Build basic UI with chat list and message thread views
- Implement file path resolution for media

### Phase 4: Viewer Features (Week 7-8)
- Add inline media rendering (images, videos, PDFs)
- Implement search and filter functionality
- Build export features
- Add theme support

### Phase 5: Polish & Security (Week 9-10)
- Security audit and network isolation verification
- Performance optimization
- Comprehensive testing (unit, integration, E2E)
- Documentation (user guide, developer docs)
- Package application for distribution

---

## 10. Testing Strategy

### 10.1 Extractor Testing
- Unit tests for decryption algorithms
- Integration tests with sample encrypted databases
- Device compatibility testing (Android 11, 12, 13, 14+)
- Test both `.crypt14` and `.crypt15` formats
- Error handling tests (missing keys, corrupted databases)

### 10.2 Viewer Testing
- Unit tests for database parsing logic
- UI component tests (React Testing Library or similar)
- Integration tests for full chat rendering
- Performance tests with large datasets
- Cross-database schema version testing
- Media rendering tests for all MIME types

### 10.3 Security Testing
- Network isolation verification
- Dependency vulnerability scanning
- Code review for potential data leaks
- File permission validation

---

## 11. Documentation Requirements

### 11.1 User Documentation
- Installation guide (prerequisites, setup)
- Extraction tutorial with screenshots
- Viewer user guide
- Troubleshooting common issues
- FAQ section

### 11.2 Developer Documentation
- Architecture overview
- API documentation
- Database schema reference
- Contributing guide
- Build and deployment instructions

---

## 12. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| WhatsApp changes database format | High | Medium | Modular parser design, version detection |
| Android permission changes | High | Low | Document required USB debugging steps |
| Decryption key extraction blocked | High | Medium | Support multiple key extraction methods |
| Database schema variations | Medium | High | Schema version detection and adapters |
| Media file path mapping changes | Medium | Medium | Flexible path resolution with fallbacks |
| Performance with large datasets | Medium | Medium | Implement pagination and lazy loading |

---

## 13. Future Enhancements (Post-MVP)

- iOS support (different extraction method required)
- Advanced analytics (message frequency, word clouds)
- Backup scheduling and automation
- Encryption for stored extracted data
- Contact photo extraction and display
- Message reaction and poll support
- WhatsApp Status/Stories extraction
- Multi-device support (extract from multiple phones)
- Windows/Linux viewer versions

---

## 14. Success Metrics

### 14.1 Technical Metrics
- 95%+ successful extraction rate on supported devices
- <5 minute average extraction time
- <2 second chat list load time
- Zero network requests during operation
- <0.1% crash rate

### 14.2 User Metrics
- Clear documentation requiring <5 minutes to complete first extraction
- Viewer UI intuitive enough for non-technical users
- Positive user feedback on privacy and security

---

## 15. Acceptance Criteria

The project is considered complete when:
1. Extractor successfully pulls and decrypts WhatsApp data from Android 11+ devices
2. Viewer displays all chat types (individual, group) with correct formatting
3. All media types (image, video, PDF, audio) render correctly
4. Search and export functionality works as specified
5. Zero network requests confirmed via testing
6. Comprehensive documentation completed
7. Automated test suite passes with >90% coverage
8. Application packaged and ready for distribution
9. Security audit completed with no critical issues
10. User guide and troubleshooting docs finalized
