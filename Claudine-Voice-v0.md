# Claudine Voice v0 - Architecture & Capabilities Document

**Status:** Experimental POC (Proof of Concept)
**Versie:** v77
**Datum:** November 2025

---

## 1. Use Cases (Werkende Functionaliteit)

### ✅ Voice Commands
- **Afspraken maken**: "Maak een afspraak morgen om 14:00 met John"
- **Reminders**: "Herinner me morgen om boodschappen te doen"
- **Multi-calendar**: "Maak afspraak in al mijn agenda's" (O365 + Google)
- **Natuurlijke taal**: Relatieve tijden (morgen, overmorgen, volgende week)

### ✅ User Authentication
- **Google OAuth**: Login via Google account
- **Microsoft OAuth**: Login via Microsoft account (met redirect flow)
- **JWT tokens**: Session management met secure token storage
- **Multi-user support**: Per-user calendar isolation

### ✅ Calendar Integration
- **O365 Calendar**: CRUD operations via Microsoft Graph API
- **Google Calendar**: CRUD operations via Google Calendar API
- **Device Flow OAuth**: TV-style authentication voor calendar toegang
- **Primary provider**: Gebruiker kan voorkeur instellen
- **Multi-provider events**: Events aanmaken in meerdere calendars tegelijk

### ✅ Settings & Management
- **Calendar overzicht**: Status van O365 en Google authenticatie
- **Primary provider**: Instellen welke calendar standaard gebruikt wordt
- **Transaction logs**: Geschiedenis van uitgevoerde acties
- **Queue monitoring**: Inzicht in wachtende taken

### ⚠️ Experimenteel
- **Notes**: Basis notitie functionaliteit (niet volledig geïntegreerd)
- **Scan**: Document scanning (niet volledig geïntegreerd)
- **Local sync**: Offline queue management (disabled)

---

## 2. Technische Architectuur

### 2.1 Flutter App (Client)

#### **Lagen & Verantwoordelijkheden**

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│  (Screens, Widgets, UI Components)      │
├─────────────────────────────────────────┤
│         Business Logic Layer            │
│  (State Management, Voice Processing)   │
├─────────────────────────────────────────┤
│         Service Layer                   │
│  (API Clients, Auth, Storage)           │
├─────────────────────────────────────────┤
│         Infrastructure Layer            │
│  (HTTP, Storage, Device APIs)           │
└─────────────────────────────────────────┘
```

#### **Modules & Verantwoordelijkheden**

**Presentation Layer:**
- `lib/main.dart` - App entry point, theme, routing, voice state machine
- `lib/screens/` - UI screens
  - `home_screen.dart` - Voice interface (MONOLITH - te groot!)
  - `login_screen.dart` - OAuth login flows
  - `settings_screen.dart` - Configuratie
  - `transactions_screen.dart` - Logs viewer
  - `queue_screen.dart` - Queue monitoring
  - `note_detail_screen.dart`, `notes_list_screen.dart` - Notes (experimenteel)
- `lib/widgets/` - Reusable components
  - `device_flow_dialog.dart` - OAuth Device Flow UI

**Business Logic Layer:**
- `lib/main.dart` (voice state) - **PROBLEEM**: State in UI file!
  - VoiceState enum (idle, listening, processing, speaking)
  - Audio playback management
  - Speech-to-text orchestration
  - Queue management
- `lib/services/queue_manager.dart` - Command queue (retry logic)

**Service Layer:**
- `lib/services/claudine_api.dart` - **Centrale API client**
  - Health checks
  - Voice commands
  - Device flow auth (O365/Google)
  - Calendar info
- `lib/services/auth_service.dart` - User authentication
  - Google OAuth
  - Microsoft OAuth (native + web redirect)
  - JWT token management
  - Secure storage
- `lib/services/notes_service.dart` - Notes API client (experimenteel)
- `lib/services/notes_api_service.dart` - Notes operations (experimenteel)
- `lib/services/local_database.dart` - SQLite local storage (experimenteel)

**Infrastructure Layer:**
- `flutter_secure_storage` - Token opslag
- `speech_to_text` - Native Android STT
- `http` - REST API calls
- `audioplayers` - Audio playback
- `google_sign_in`, `aad_oauth` - OAuth providers

---

### 2.2 Backend Server (Python FastAPI)

#### **Lagen & Verantwoordelijkheden**

```
┌─────────────────────────────────────────┐
│            API Layer                    │
│  (Routers, Endpoints, Request/Response) │
├─────────────────────────────────────────┤
│         Business Logic Layer            │
│  (Claude AI, Calendar Manager)          │
├─────────────────────────────────────────┤
│         Service Layer                   │
│  (Auth Services, Calendar APIs)         │
├─────────────────────────────────────────┤
│         Data Layer                      │
│  (Databases, Token Storage)             │
└─────────────────────────────────────────┘
```

#### **Modules & Verantwoordelijkheden**

**API Layer:**
- `app/routers/auth.py` - Authenticatie endpoints
  - User login (Google/Microsoft) → JWT
  - Calendar device flow (O365/Google)
  - Auth status checks
  - Multi-user JWT extraction
- `app/routers/calendar.py` - Calendar endpoints
  - Create events
  - Voice command processing
  - Calendar listing
  - Provider synonym support (madano, alle, etc.)
- `app/routers/notes.py` - Notes endpoints (experimenteel)
- `app/routers/scan.py` - Document scan endpoints (experimenteel)
- `app/routers/monitor.py` - Monitoring/health
- `app/routers/config.py` - Configuration

**Business Logic Layer:**
- `app/services/claude_ai.py` - AI orchestration
  - Natural language understanding
  - Calendar event extraction
  - Command interpretation
- `app/services/calendar_manager.py` - **Centrale calendar orchestrator**
  - Multi-provider abstraction
  - Route naar O365/Google
  - Bepaal active provider
- `app/services/relative_time_parser.py` - Tijd parsing
  - "morgen", "volgende week" → absolute dates

**Service Layer:**
- `app/services/o365_auth.py` - O365 OAuth
  - Device flow
  - Token management
  - Multi-user token storage
- `app/services/google_auth.py` - Google OAuth
  - Device flow
  - Token management
  - Multi-user token storage
- `app/services/o365_calendar.py` - Microsoft Graph API
- `app/services/google_calendar.py` - Google Calendar API
- `app/services/jwt_service.py` - JWT token creation/verification
- `app/services/user_db.py` - User database operations
- `app/services/user_settings_db.py` - User preferences (primary provider)

**Data Layer:**
- `PostgreSQL` - User accounts, settings
- `SQLite` - Transaction logs
- `Encrypted files` - OAuth tokens (per user_id)
- `app/services/transaction_log_db.py` - Logging operations

---

## 3. Kritische Analyse

### ✅ **Wat Werkt Goed**

1. **OAuth Flows**: Multi-provider auth (O365/Google) is robuust
2. **JWT Multi-user**: User isolation werkt correct
3. **Calendar Integration**: Graph API en Google Calendar API calls zijn stabiel
4. **Claude AI Integration**: Natural language processing werkt goed
5. **Device Flow**: TV-style OAuth voor calendar toegang werkt
6. **Multi-calendar Support**: Events in meerdere providers tegelijk

### ❌ **Grote Problemen**

1. **MONOLITH UI**: `lib/main.dart` bevat ALLES
   - 1500+ regels code
   - State management IN UI layer
   - Business logic verspreid door UI
   - Onmogelijk te testen
   - Moeilijk te onderhouden

2. **Geen State Management Pattern**
   - Alles in StatefulWidget
   - Geen Riverpod/Bloc/GetX
   - setState() chaos
   - State verspreid over meerdere widgets

3. **Ontbrekende Separation of Concerns**
   - Voice processing logic in UI
   - API calls direct vanuit widgets
   - Geen clear business layer

4. **Queue Management Te Simpel**
   - Basis retry logic
   - Geen persistent queue
   - Geen error recovery strategy

5. **Experimentele Features Half-Af**
   - Notes: Database bestaat, maar niet volledig geïntegreerd
   - Scan: Code aanwezig maar disabled
   - Sync manager: Disabled
   - Veel ongebruikte code

6. **Geen Testing**
   - Geen unit tests
   - Geen integration tests
   - Geen mocking strategy

7. **Error Handling Inconsistent**
   - Sommige errors worden gelogd
   - Sommige worden genegeerd
   - Geen centralized error handling
   - Gebruiker krijgt vaak generieke foutmeldingen

### ⚠️ **Technische Schuld**

1. **Dependencies Verouderd**: 37 packages hebben updates
2. **Code Duplicatie**: API call patterns herhalen zich
3. **Magic Strings**: Hardcoded strings overal
4. **Geen Constants File**: Configuration verspreid
5. **Geen Dependency Injection**: Services worden overal direct geïnstantieerd

---

## 4. Data Flow (Huidige Situatie)

### Voice Command Flow (Simplified)

```
User spreekt
    ↓
speech_to_text (native Android)
    ↓
main.dart _onSpeechResult()
    ↓
_processVoiceCommand()
    ↓
queue_manager.dart addToQueue()
    ↓
claudine_api.dart sendVoiceCommand()
    ↓
HTTP POST /api/calendar/create-from-voice
    ↓
calendar.py create_from_voice_command()
    ↓
claude_ai.py process_voice_command()
    ↓
calendar_manager.py create_event()
    ↓
o365_calendar.py | google_calendar.py
    ↓
Microsoft Graph API | Google Calendar API
    ↓
Response terug door hele stack
    ↓
UI update via setState()
    ↓
TTS response naar gebruiker
```

**Problemen:**
- Veel lagen, maar geen duidelijke boundaries
- State updates door hele stack
- Moeilijk te debuggen
- Geen clear error propagation

---

## 5. Huidige Tech Stack

### Client (Flutter)
- **Framework**: Flutter 3.x
- **Language**: Dart 3.9
- **Platform**: Android (API 30+)
- **Key Dependencies**:
  - `speech_to_text` - STT
  - `flutter_tts`, `audioplayers` - Audio
  - `google_sign_in`, `aad_oauth` - OAuth
  - `http` - API client
  - `flutter_secure_storage` - Token storage
  - `sqflite` - Local database (experimenteel)

### Server (Python)
- **Framework**: FastAPI
- **Language**: Python 3.11
- **Database**: PostgreSQL 15
- **Key Dependencies**:
  - `httpx` - HTTP client
  - `anthropic` - Claude AI
  - `msal` - Microsoft authentication
  - `cryptography` - Token encryption
  - `asyncpg` - PostgreSQL driver

### Infrastructure
- **Deployment**: Docker Compose
- **Database**: PostgreSQL + SQLite
- **API**: REST (geen GraphQL, geen gRPC)

---

## 6. Missing Features (Niet Geïmplementeerd)

1. **Offline Mode**: Geen echte offline support
2. **Conflict Resolution**: Geen sync conflict handling
3. **Rich Notifications**: Basis Android notifications alleen
4. **Background Processing**: Geen background tasks
5. **Voice Feedback Customization**: Geen user preferences voor TTS
6. **Multi-device Sync**: Geen sync tussen devices
7. **Search**: Geen zoeken in notities/afspraken
8. **Categories/Tags**: Geen organisatie van notities
9. **Attachments**: Geen file uploads
10. **Collaboration**: Geen sharing of permissions

---

## 7. Performance & Scalability

### ✅ Current Performance
- Voice command response: ~2-5 seconden (acceptabel)
- Login flow: ~3-8 seconden (acceptabel)
- Calendar sync: Real-time via API calls (geen caching)

### ❌ Bottlenecks
- Geen caching van calendar data
- Elke call naar API = network roundtrip
- Geen pagination (calendars, events)
- Geen lazy loading
- State rebuilds kunnen UI freezes veroorzaken

---

## 8. Security

### ✅ Goed
- JWT tokens voor sessie management
- OAuth 2.0 flows correct geïmplementeerd
- Encrypted token storage (Fernet)
- Secure storage op client (flutter_secure_storage)

### ⚠️ Risico's
- Tokens in memory tijdens app lifecycle
- Geen token refresh strategy (tokens expiren)
- Geen rate limiting op API
- Geen input validation op veel endpoints
- Hardcoded secrets in .env (dev only, maar gevaarlijk)

---

## 9. Deployment & DevOps

### Current Setup
- Manual builds via Flutter CLI
- Docker Compose voor server
- Geen CI/CD pipeline
- Geen automated testing
- Geen staging environment

### Missing
- Geen version tagging strategy
- Geen automated releases
- Geen monitoring/alerting
- Geen crash reporting (Sentry/Firebase Crashlytics)
- Geen analytics

---

## 10. Conclusie: Wat Bewaren vs. Herschrijven

### 🟢 **Behouden & Hergebruiken**
1. ✅ OAuth flows (`auth_service.dart`, `o365_auth.py`, `google_auth.py`)
2. ✅ Calendar API clients (`o365_calendar.py`, `google_calendar.py`)
3. ✅ JWT service (`jwt_service.py`)
4. ✅ Claude AI integration (`claude_ai.py`)
5. ✅ Device flow dialog (`device_flow_dialog.dart`)
6. ✅ Database schemas (users, settings)
7. ✅ API endpoint contracts (als interface)

### 🔴 **Herschrijven/Refactoren**
1. ❌ `main.dart` - Volledig opnieuw met clean architecture
2. ❌ State management - Implementeer Riverpod/Bloc
3. ❌ `home_screen.dart` - Splits in kleinere components
4. ❌ Queue manager - Robuustere implementatie
5. ❌ Error handling - Centralized error service
6. ❌ API client - Gestructureerde client met interceptors
7. ❌ Notes/Scan modules - Herschrijven of weglaten

### 🟡 **Verbeteren**
1. ⚠️ Theme/styling - Verder verfijnen
2. ⚠️ Settings screen - Uitbreiden met meer opties
3. ⚠️ Transaction logs - Betere filtering/search
4. ⚠️ Server routers - Splitsen in kleinere modules

---

## 11. Lessons Learned (Voor v1)

### Architectuur
- ✅ Start met **clean architecture** vanaf dag 1
- ✅ Gebruik **state management pattern** (Riverpod)
- ✅ **Separation of concerns** is cruciaal
- ✅ **Dependency injection** vanaf het begin
- ✅ **Feature-based** folder structure (niet layer-based)

### Development
- ✅ **Test-first** waar mogelijk
- ✅ **Small commits**, frequent pushes
- ✅ **Code reviews** (zelfs solo - wacht een dag, review eigen code)
- ✅ **Documentation** tijdens bouwen, niet achteraf

### Features
- ✅ **MVP first** - niet alles tegelijk
- ✅ **One feature at a time** - fully done
- ✅ **User feedback** vroeg en vaak
- ✅ **Experimentele features** in separate branches

---

**Einde v0 Analyse Document**
