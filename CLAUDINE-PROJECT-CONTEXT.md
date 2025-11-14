# CLAUDINE PROJECT - MASTER CONTEXT DOCUMENT

> **⚠️ BELANGRIJK: Dit document moet ALTIJD worden gelezen bij herstart van een sessie!**

**Laatst bijgewerkt:** 2025-11-12
**Project Status:** v0 → v1 Rebuild in progress

---

## 🎯 PROJECT MANDATE

### Scope
**Claudine** is een multi-module voice-first personal assistant met focus op:
- Voice commands (calendar, notes, reminders) en knoppen (notes, scan)
- Multi-provider integration (O365, Google)
- Multi-user support
- Offline-capable waar mogelijk

### Modules
1. **Claudine-Server** (Python FastAPI) - Central backend
   - v0: `/home/frank/claudine/server/` (MAINTENANCE MODE)
   - v1: `/home/frank/claudine/claudine-server-v1/` (ACTIVE DEVELOPMENT)
2. **Claudine-Voice** (Flutter) - Voice assistant app
   - v0: `/mnt/d/dev/Claudine/Claudine-Voice/` (MAINTENANCE MODE)
   - v1: `/mnt/d/dev/Claudine/Claudine-Assistent/` (PLANNED)
3. **Claudine-Notes** (Python FastAPI) - Notes microservice (ACTIVE)
4. **Toekomstig:** Scan, Documents, etc.

---

## 🏗️ ARCHITECTURAL PRINCIPLES (MANDATORY)

### 1. **Consistent Tech Stack Across ALL Modules**

**Geen afwijkingen zonder expliciete goedkeuring!**

#### Backend (ALL services)
```yaml
Language: Python 3.11+
Framework: FastAPI
Database: PostgreSQL 15
ORM: SQLAlchemy (indien nodig) of pure SQL
Auth: JWT tokens
API Style: REST (geen GraphQL tenzij goedgekeurd)
Deployment: Docker + Docker Compose
Logging: Python logging module
Testing: pytest
Documentation: OpenAPI/Swagger (automatic via FastAPI)
```

#### Frontend (Claudine-Voice v1)
```yaml
Framework: Flutter 3.x
Language: Dart 3.9+
Platform: Android (API 30+)
State Management: Riverpod (MANDATORY - geen Provider/Bloc/GetX)
Architecture: Clean Architecture (mandatory layers)
DI: get_it
HTTP: Dio (met interceptors)
Storage:
  - Secure: flutter_secure_storage
  - Local DB: sqflite (indien nodig)
Navigation: go_router
Testing: flutter_test + mockito
```

#### Databases
```yaml
Primary: PostgreSQL 15
  - Database: claudine (v0 - legacy)
  - Database: claudine_v1 (v1 - clean rebuild)
  - User data, settings, transactions

Local (client): SQLite via sqflite
  - Offline queue
  - Cache

Caching (server): Redis (planned for v1)
```

#### Infrastructure
```yaml
Containerization: Docker
Orchestration: Docker Compose (dev), mogelijk K8s (prod later)
CI/CD: Nog niet ingericht (TODO)
Monitoring: Nog niet ingericht (TODO)
```

### 2. **Identity-First Architecture**

**ALLE services MOETEN:**
- JWT tokens ondersteunen
- User scoping hebben
- Multi-tenant capable zijn
- Centrale Identity Service respecteren

**NO EXCEPTIONS.**

### 3. **Event-Driven Where Possible**

- Commands → Event Bus
- Async processing
- Retry/resilience patterns
- Audit trails via events

### 4. **Clean Architecture (ALL modules)**

```
Presentation Layer
    ↓
Application Layer (Use Cases)
    ↓
Domain Layer (Business Logic)
    ↓
Infrastructure Layer (APIs, DB, Storage)
```

**Dependency Rule:** Binnen → Buiten mag. Buiten → Binnen NOOIT.

---

## 🔧 DEVELOPMENT ENVIRONMENT & TOOLS

### Required Tools
```bash
# Flutter
Flutter SDK: 3.x (in $HOME/flutter of /home/frank/flutter)
Java: OpenJDK via Android Studio
  Location: C:\Program Files\Android\Android Studio\jbr
Android SDK: Via Android Studio

# Python
Python: 3.11+
pip: Latest
venv: Per project

# Database
PostgreSQL: 15 (via Docker)
psql: CLI tool

# Version Control
Git: Latest
GitHub: Frank19661129 account
Repos:
  - Claudine-Server (v0 - archived after v1 complete)
  - Claudine-Server-v1 (v1 - NEW, clean rebuild)
  - Claudine-Voice (v0 - maintenance mode)
  - Claudine-Assistent (v1 - planned)
  - Claudine-Notes (microservice)

# IDE
Primary: VSCode (assumed)
```

### Build Commands (CRITICAL - MEMORIZE!)

#### Flutter APK Build
```bash
# ALWAYS use PowerShell with explicit JAVA_HOME
cd /mnt/d/dev/Claudine/Claudine-Voice

# BUILD COMMAND (PowerShell via WSL):
powershell.exe -Command "\$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'; flutter build apk --release"

# APK Output:
build/app/outputs/flutter-apk/app-release.apk

# Copy to builds directory:
cp build/app/outputs/flutter-apk/app-release.apk /mnt/d/dev/Claudine/builds/claudine-voice-vXX.apk
```

#### Server Start (Docker)
```bash
cd /home/frank/claudine/server
docker-compose up -d claudine-server

# Restart after code changes:
docker restart claudine-server

# Logs:
docker logs claudine-server -f
```

### File Locations (WSL)
```bash
# Claudine Voice (Flutter)
/mnt/d/dev/Claudine/Claudine-Voice/        # v0 (maintenance)
/mnt/d/dev/Claudine/Claudine-Assistent/    # v1 (planned)

# Claudine Server (Python)
/home/frank/claudine/server/               # v0 (maintenance, port 8001)
/home/frank/claudine/claudine-server-v1/   # v1 (active dev, port 8002)

# Other Services
/home/frank/claudine/claudine-notes/       # Notes microservice

# Builds Archive
/mnt/d/dev/Claudine/builds/

# Context Documents
/mnt/d/dev/Claudine/*.md
```

---

## 🎨 DESIGN SYSTEM (ALL UI modules)

### Color Palette (Corporate Dark - Royal Blue + Ash)
```dart
// MANDATORY for all Claudine Flutter apps
const royalBlue = Color(0xFF002366);      // Primary
const lighterBlue = Color(0xFF003d99);    // Accents, buttons
const ashGray = Color(0xFFB2BEB5);        // Secondary
const darkSurface = Color(0xFF1a1a1a);    // Cards
const darkBorder = Color(0xFF2a2a2a);     // Borders
const darkBg = Color(0xFF0a0a0a);         // Alternative background
```

### Typography
```dart
// Material Design 3
font: System default (Roboto on Android)
```

### Components
- Cards: Dark surface + subtle borders
- Buttons: Lighter blue background
- Gradients: Royal blue variations per state
- Icons: Material Icons

---

## 🔐 AUTHENTICATION & AUTHORIZATION

### User Authentication Flow
```
1. User opens app
2. Check JWT token in secure storage
3. If valid → Home screen
4. If invalid/missing → Login screen
5. Login via Google OAuth or Microsoft OAuth
6. Receive JWT from server
7. Store in flutter_secure_storage
8. All API calls include JWT in Authorization header
```

### Calendar Authentication (separate!)
```
1. User authenticated (has JWT)
2. User wants calendar access
3. Device Flow OAuth (O365 or Google)
4. Calendar tokens stored server-side per user_id
5. Calendar API calls use JWT for user identification
```

### Token Format
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "provider": "google|microsoft",
  "iat": timestamp,
  "exp": timestamp
}
```

---

## 📝 CODE STANDARDS

### Naming Conventions
```dart
// Dart
Classes: PascalCase
Functions: camelCase
Constants: lowerCamelCase (const)
Private: _underscore
Files: snake_case.dart
```

```python
# Python
Classes: PascalCase
Functions: snake_case
Constants: UPPER_SNAKE_CASE
Private: _underscore
Files: snake_case.py
```

### Git Commit Messages
```
Format: <type>: <subject>

Types:
- feat: New feature
- fix: Bug fix
- refactor: Code restructuring
- docs: Documentation
- style: Formatting
- test: Testing
- chore: Maintenance

Example:
feat: Add voice command retry logic with exponential backoff
```

### Code Comments
- Use `//` in Dart, `#` in Python
- Explain WHY, not WHAT
- TODO: Include ticket/issue reference

---

## 🚧 CURRENT STATUS (v0 → v1 Transition)

### v0 (Claudine-Voice POC)
**Status:** Feature complete, in production use
**Version:** v77
**Repository:** https://github.com/Frank19661129/Claudine-Voice
**Branch:** main

**What works:**
- Voice commands (calendar, reminders)
- Google + Microsoft user auth
- O365 + Google calendar integration
- Multi-calendar events ("al mijn agenda's")
- Corporate dark theme

**Known issues:**
- Monolithic main.dart (1500+ lines)
- No state management pattern
- Auth added as afterthought
- Queue is too simple
- No offline support
- No testing

**Decision:** Keep running, but NO new features. Bug fixes only.

### v1 (Claudine-Assistent - Clean Rebuild)
**Status:** Design phase
**Target:** Production-ready MVP
**Timeline:** 6-8 weeks
**Repository:** TBD (nieuwe repo of branch?)

**Core Principles:**
1. Identity-first architecture
2. Clean architecture (layers)
3. Riverpod state management
4. Event-driven commands
5. Test coverage from day 1
6. Offline-first where possible

**Phase 1 (Week 1-2):** Foundation
- Identity service
- Event bus
- Clean architecture setup
- Riverpod + DI
- Error handling service

**Phase 2 (Week 3-4):** Voice MVP
- Voice UI
- Calendar integration
- Auth flows
- Basic retry

**Phase 3 (Week 5+):** Expand
- Notes
- Offline sync
- Testing
- Polish

---

## 📚 REFERENCE DOCUMENTS

### Project Documentation
- `CLAUDINE-PROJECT-CONTEXT.md` ← THIS FILE (read first!)
- `ARCHITECTURE.md` - Overall system architecture
- `DECISIONS.md` - Architectural Decision Records (ADR)
- `STATUS.md` - Current sprint/progress
- `Claudine-Voice-v0.md` - v0 analysis (legacy)
- `Claudine-Assistent-v1.md` - v1 design (WIP)

### Per-Module Docs
```
claudine-server/
  ├─ README.md
  ├─ API.md (endpoints documentation)
  └─ DEPLOYMENT.md

claudine-voice/ (v0)
  ├─ README.md
  └─ ARCHITECTURE.md (legacy, refer to v0 doc)

claudine-assistent/ (v1 - new)
  ├─ README.md
  ├─ ARCHITECTURE.md (clean arch)
  ├─ FEATURES.md
  └─ TESTING.md
```

---

## 🔄 SESSION RESTART PROTOCOL

### When starting a NEW session:

1. **READ THIS FILE FIRST** (`CLAUDINE-PROJECT-CONTEXT.md`)
2. **READ STATUS.md** for current sprint/tasks
3. **READ DECISIONS.md** for recent architectural choices
4. **ASK USER:** "Where were we? What's the priority?"

### Never assume:
- Build commands (they're in this doc!)
- Tech stack choices (they're mandated above!)
- File locations (they're documented!)
- Architectural patterns (Clean Architecture is mandatory!)

### Always reference:
- This context document for standards
- Status document for progress
- User for priority/direction

---

## ⚠️ CRITICAL RULES

### DO:
✅ Follow tech stack mandates
✅ Use Clean Architecture
✅ Write tests
✅ Update STATUS.md after significant work
✅ Document decisions in DECISIONS.md
✅ Ask before introducing new dependencies
✅ Commit frequently with clear messages
✅ Use specified build commands

### DON'T:
❌ Introduce new frameworks without approval
❌ Skip testing
❌ Hardcode secrets (use .env)
❌ Put business logic in UI layer
❌ Use setState() in v1 (use Riverpod!)
❌ Assume previous decisions (read docs!)
❌ Change tech stack without discussing

---

## 🤝 COLLABORATION PROTOCOL

### Decision Making
**Small decisions (implementation details):** Just do it
**Medium decisions (library choice within stack):** Propose + explain
**Large decisions (architecture, new stack component):** MUST discuss first

### When to ask Frank:
- Before adding new major dependency
- Before changing architectural approach
- When stuck > 30 minutes
- Before deviating from mandates
- For priority/direction

### What to propose (not ask permission):
- Code structure within architecture
- Variable/function names
- Implementation patterns (within clean arch)
- Test approaches
- Refactoring opportunities

---

## 📞 CONTACTS & RESOURCES

### GitHub Repositories
- **Claudine-Voice:** https://github.com/Frank19661129/Claudine-Voice
- **Claudine-Server:** https://github.com/Frank19661129/Claudine-Server
- **User:** Frank19661129

### Key Services
- **Claude AI:** Anthropic API (for NLP)
- **O365:** Azure AD + Graph API
- **Google:** OAuth + Calendar API

---

## 🔖 VERSION HISTORY

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-12 | 1.0 | Initial context document created |

---

**END OF MASTER CONTEXT DOCUMENT**

⚠️ **Remember:** Read STATUS.md next for current progress!
