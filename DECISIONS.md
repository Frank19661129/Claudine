# CLAUDINE PROJECT - ARCHITECTURAL DECISION RECORDS (ADR)

> **Purpose:** Log all significant architectural and technical decisions
> **Format:** Based on Michael Nygard's ADR format

---

## ADR-010: Separate Repository for Server v1

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
Rebuilding Claudine-Server with Clean Architecture. Need to decide repository strategy:
- Option A: v1 branch in existing Claudine-Server repo
- Option B: New repo Claudine-Server-v1

### Decision
Create **new repository: Claudine-Server-v1**

### Rationale
- Clean separation between v0 (legacy) and v1 (production)
- No git history pollution
- Clear signal to team: this is a new codebase
- Easier to archive v0 later
- Parallel development without branch conflicts
- Can have different CI/CD pipelines

### Consequences

**Positive:**
- Clean slate in git history
- Clear version distinction
- No accidental commits to wrong branch
- Independent release cycles

**Negative:**
- Two repos to manage (temporarily)
- Need to recreate GitHub settings

**Mitigation:**
- Archive Claudine-Server repo after v1 is stable
- Document migration in both repos

**Repository URLs:**
- v0: https://github.com/Frank19661129/Claudine-Server
- v1: https://github.com/Frank19661129/Claudine-Server-v1

---

## ADR-011: Separate Database for v1 Development

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
During v1 rebuild, need to decide database strategy:
- Option A: Shared PostgreSQL, separate schemas (public vs v1)
- Option B: Separate databases (claudine vs claudine_v1)

### Decision
Use **separate database: claudine_v1**

### Rationale
- No schema conflicts during development
- Safe experimentation without affecting v0
- Different migration strategies (Alembic for v1 vs manual for v0)
- Can drop/recreate v1 DB during development
- Clean separation of concerns

### Database Setup
```yaml
PostgreSQL Instance:
  - Database: claudine       # v0 (legacy, read-only after migration)
  - Database: claudine_v1    # v1 (active development)
```

### Migration Strategy
**Phase 1 (Development):** Separate databases
**Phase 2 (Cutover):** Data migration script
```sql
-- Migrate users, settings, critical data
INSERT INTO claudine_v1.users
SELECT * FROM claudine.users;

-- Archive transaction logs in v0
-- Users re-authenticate (fresh OAuth tokens)
```

### Consequences

**Positive:**
- Safe development (no v0 impact)
- Can drop/recreate v1 DB freely
- Different schemas allowed
- Alembic migrations for v1

**Negative:**
- Data not shared during dev
- Migration script needed later
- Temporarily higher DB resource usage

**Mitigation:**
- Document migration plan
- Test migration script early
- Users re-auth in v1 (fresh OAuth)

---

## ADR-012: Folder Structure for v1

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
Need to decide folder naming for v1 server to avoid conflicts with v0.

Options:
- `/home/frank/claudine/server-v1/`
- `/home/frank/claudine/claudine-server-v1/`

### Decision
Use **`/home/frank/claudine/claudine-server-v1/`**

### Rationale
- More explicit naming (claudine-server-v1)
- Matches repository name (Claudine-Server-v1)
- Future-proof for other v1 modules:
  - `/home/frank/claudine/claudine-server-v1/`
  - `/mnt/d/dev/Claudine/Claudine-Assistent/` (client v1)
- Consistent with capital-C Claudine naming
- Clear what it is when listed in directory

### File Locations
```bash
# v0 (Maintenance Mode)
/home/frank/claudine/server/               # v0 server
/mnt/d/dev/Claudine/Claudine-Voice/        # v0 client

# v1 (Active Development)
/home/frank/claudine/claudine-server-v1/   # v1 server
/mnt/d/dev/Claudine/Claudine-Assistent/    # v1 client (later)

# Shared
/home/frank/claudine/claudine-notes/       # Notes service
```

### Consequences

**Positive:**
- Clear naming convention
- No confusion about versions
- Matches GitHub repo names
- Scales to multiple v1 modules

**Negative:**
- Longer path names
- More typing

**Accepted:** Clarity over brevity

---

## ADR-013: Parallel Development Strategy (Server v1 + Client v1)

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
Rebuilding both Server and Client. Need to decide development order:
- Sequential: Server first, then Client
- Parallel: Both at same time
- Client first: UI-driven

### Decision
**Parallel development with Server foundation first**

### Strategy
```
Week 1-2: Server Foundation + Client Planning
├─ Server: Identity service, Event bus, Clean arch setup
└─ Client: Architecture design, Riverpod setup

Week 3-4: Server Auth + Client Foundation
├─ Server: Auth module complete (OAuth, JWT, etc.)
└─ Client: Identity/Auth UI, state management

Week 5-6: Server Calendar + Client Voice
├─ Server: Calendar use cases
└─ Client: Voice interface, calendar integration

Week 7-8: Testing + Integration
├─ Both: Integration testing
└─ Both: Bug fixes

Week 9+: Extended Features
├─ Notes, Scan, etc.
```

### API Contract First
Before implementing:
1. Define API contracts (OpenAPI/Swagger)
2. Mock server responses
3. Client can develop against mocks
4. Server implements against contract

### Consequences

**Positive:**
- Faster overall delivery
- Early integration testing
- API contract prevents drift
- Both teams can work independently

**Negative:**
- Coordination overhead
- Need API contract discipline
- Integration issues may surface later

**Mitigation:**
- Weekly sync on API contracts
- Mock server for client dev
- Integration tests from Week 3

---

## ADR-014: Development Ports Strategy

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
v0 server runs on port 8001. v1 needs different port during development.

### Decision
**Port allocation:**
```
v0 (Production):
- claudine-server: 8001

v1 (Development):
- claudine-server-v1: 8002

After migration:
- claudine-server-v1: 8001 (rename container, reconfigure)
- claudine-server: STOPPED
```

### Docker Compose Setup
```yaml
# v0: /home/frank/claudine/server/docker-compose.yml
services:
  claudine-server:
    container_name: claudine-server-v0
    ports:
      - "8001:8000"

# v1: /home/frank/claudine/claudine-server-v1/docker-compose.yml
services:
  claudine-server-v1:
    container_name: claudine-server-v1
    ports:
      - "8002:8000"  # Dev port
```

### Client Configuration
```dart
// lib/core/config/api_config.dart
class ApiConfig {
  static const bool useV1 = true;  // Toggle during development

  static String get baseUrl => useV1
    ? 'http://10.0.2.2:8002'  // v1 dev
    : 'http://10.0.2.2:8001'; // v0 prod
}
```

### Consequences

**Positive:**
- Both servers can run simultaneously
- Easy A/B testing
- Safe fallback to v0
- Client can toggle versions

**Negative:**
- Must remember to update port after migration
- Two containers during dev (resource usage)

**Migration Plan:**
1. v1 stable → stop v0
2. Update v1 docker-compose: 8002 → 8001
3. Update client: remove toggle, hardcode 8001
4. Archive v0

---

## ADR-015: Alembic for v1 Database Migrations

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
v0 uses manual SQL migration scripts. v1 needs proper migration framework.

### Decision
Use **Alembic** for database migrations in v1.

### Setup
```bash
claudine-server-v1/
├── alembic/
│   ├── versions/
│   │   ├── 001_initial_schema.py
│   │   ├── 002_add_user_settings.py
│   │   └── ...
│   ├── env.py
│   └── script.py.mako
├── alembic.ini
```

### Workflow
```bash
# Create migration
alembic revision -m "add calendar events table"

# Auto-generate from SQLAlchemy models
alembic revision --autogenerate -m "update"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

### Consequences

**Positive:**
- Version controlled migrations
- Rollback capability
- Auto-generate from models
- Consistent schema evolution
- Multiple environments (dev/test/prod)

**Negative:**
- Learning curve
- More complex than manual SQL

**Accepted:** Proper migrations essential for production

---

## ADR-016: FastAPI Dependency Injection via depends()

**Date:** 2025-11-12
**Status:** ✅ Accepted
**Deciders:** Frank, Claude Code

### Context
v0 imports services directly. v1 needs proper DI for testability.

### Decision
Use **FastAPI's Depends() system** for dependency injection.

### Implementation
```python
# app/core/dependencies.py
def get_db() -> Generator:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: Session = Depends(get_db)
) -> User:
    # Decode JWT, get user from DB
    return user

def get_auth_service() -> AuthService:
    return AuthService()

# app/features/calendar/routers/calendar_router.py
@router.post("/events")
async def create_event(
    request: CreateEventRequest,
    user: User = Depends(get_current_user),
    calendar_service: CalendarService = Depends(get_calendar_service)
):
    # user and service auto-injected
    return calendar_service.create_event(user.id, request)
```

### Consequences

**Positive:**
- Automatic dependency resolution
- Easy to mock in tests
- Type-safe
- No manual DI container
- FastAPI native pattern

**Negative:**
- Slight performance overhead
- Magic (less explicit than manual DI)

**Why not separate DI framework:**
- FastAPI Depends() is sufficient
- One less dependency
- Standard pattern

---

## Template for Future ADRs

```markdown
## ADR-XXX: [Title]

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Deprecated | Superseded
**Deciders:** [Names]

### Context
[What is the issue we're facing?]

### Decision
[What are we going to do?]

### Consequences
**Positive:**
- [Good consequence]

**Negative:**
- [Bad consequence]

**Mitigation:**
- [How we address negatives]
```

---

**Last Updated:** 2025-11-12 22:15 CET
**Next Review:** Ongoing (add new ADRs as decisions are made)
