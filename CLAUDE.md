# Trainvoc Monorepo - Claude AI Development Guide

## Project Overview

**Trainvoc** is a multi-platform vocabulary learning ecosystem designed to help users master English-Turkish vocabulary through engaging, gamified learning experiences.

| Component | Technology | Purpose |
|-----------|------------|---------|
| **TrainvocClient** | Kotlin/Android | Mobile app for vocabulary learning |
| **TrainvocWeb** | React/TypeScript | Web platform for multiplayer games |
| **TrainvocBackend** | Java/Spring Boot | REST API and WebSocket game server |

---

## Quick Start for Claude

### Understanding the Codebase

```
Trainvoc/
├── TrainvocClient/          # Android app (Kotlin, Jetpack Compose, Room v19)
│   ├── CLAUDE.md            # Detailed Android development guide
│   ├── app/src/main/java/   # 344 Kotlin files (39 test files)
│   └── docs/                # 63 Android-specific docs (largely historical)
├── TrainvocWeb/             # Web frontend (React 19, TypeScript 6, Vite 8)
│   ├── CLAUDE.md            # Web development guide
│   └── src/                 # 119 TS/TSX files (7 test files)
├── TrainvocBackend/         # Server (Spring Boot 4.1, Java 21 LTS)
│   ├── CLAUDE.md            # Backend development guide
│   └── src/                 # 148 Java files (26 test files)
├── tools/dictgen/           # Seed/manifest generator + word-id ledger (ids.lock.json)
├── docs/                    # INDEX.md, design/, adr/, diagrams/, history/
├── TODO.md / ROADMAP.md     # TODO is a stub; ROADMAP holds a dated snapshot → GitHub is the system of record
├── README.md / ARCHITECTURE.md / CHANGELOG.md / CONTRIBUTING.md / BRANDING.md
└── LICENSE                  # MIT License
```

### Component-Specific Guides

Each module has its own `CLAUDE.md` with detailed information:

1. **TrainvocClient/CLAUDE.md** - Android development, 344 Kotlin files, MVVM architecture
2. **TrainvocWeb/CLAUDE.md** - React/TypeScript, 119 TS/TSX files, multiplayer game platform
3. **TrainvocBackend/CLAUDE.md** - Spring Boot, 148 Java files, REST/WebSocket APIs

---

## Issue Tracking Workflow (GitHub-native)

Work is tracked **GitHub-natively** — in Issues, Milestones, Labels, and the
Project board — **not** in markdown tracking docs. The old `TODO.md` "single
source of truth" workflow was retired when the tracking docs were migrated to
GitHub (2026-06-23); `TODO.md` and `ROADMAP.md` are now stubs that point here.

**Where things live:**
- **Issues:** https://github.com/ahmetabdullahgultekin/Trainvoc/issues (migrated
  items carry the `from:md-migration` label)
- **Milestones:** https://github.com/ahmetabdullahgultekin/Trainvoc/milestones
- **Project board:** https://github.com/users/ahmetabdullahgultekin/projects/7

**When you find an issue:** open a GitHub Issue (`gh issue create -R
ahmetabdullahgultekin/Trainvoc`). Apply the right labels — priority
(`priority:P0`…`P3`), type (`type:bug`/`type:feature`/`type:chore`), and area
(`client`/`web`/`backend`/`area:infra`) — and attach a milestone when it belongs
to a planned phase.

**When you fix an issue:** reference it from the PR so it auto-closes on merge —
put `Fixes #N` (or `Part of #N` for partial work) in the PR body. Do not track
status back in markdown.

**Reference docs** (evergreen guides like this file, `ARCHITECTURE.md`,
`CONTRIBUTING.md`, `BRANDING.md`) stay in the repo. Point-in-time analyses and
reports live under `docs/history/`. Inline `TODO`/`FIXME` code markers stay in
the code.

---

## Architecture Overview

### System Diagram

```
                    ┌──────────────────────────────────────────────┐
                    │              User Devices                     │
                    │  ┌─────────────┐      ┌─────────────────┐   │
                    │  │   Android   │      │   Web Browser   │   │
                    │  │   (Client)  │      │     (Web)       │   │
                    │  └──────┬──────┘      └────────┬────────┘   │
                    └─────────┼──────────────────────┼────────────┘
                              │                      │
                              ▼                      ▼
                    ┌─────────────────────────────────────────────┐
                    │            TrainvocBackend                   │
                    │  ┌─────────────┐      ┌─────────────────┐   │
                    │  │  REST API   │      │   WebSocket     │   │
                    │  │  (CRUD)     │      │  (Multiplayer)  │   │
                    │  └──────┬──────┘      └────────┬────────┘   │
                    │         │                      │            │
                    │         ▼                      ▼            │
                    │  ┌──────────────────────────────────────┐   │
                    │  │        Spring Boot Services          │   │
                    │  └──────────────────────────────────────┘   │
                    │                    │                        │
                    └────────────────────┼────────────────────────┘
                                         │
                    ┌────────────────────┼────────────────────────┐
                    │                    ▼                        │
                    │  ┌─────────────────────────────────────┐    │
                    │  │         PostgreSQL Database          │    │
                    │  │  ┌─────────┐    ┌──────────────┐    │    │
                    │  │  │trainvoc │    │trainvoc-words│    │    │
                    │  │  │(players)│    │ (vocabulary) │    │    │
                    │  │  └─────────┘    └──────────────┘    │    │
                    │  └─────────────────────────────────────┘    │
                    └─────────────────────────────────────────────┘
```

### Data Flow

1. **TrainvocClient (Android)**
   - Local Room database for offline vocabulary learning
   - Optional sync with backend for multiplayer features
   - Google Play Games for achievements and leaderboards

2. **TrainvocWeb (React)**
   - Connects to backend via REST API and WebSocket
   - Real-time multiplayer game sessions
   - No local persistence (server-driven)

3. **TrainvocBackend (Spring Boot)**
   - Dual PostgreSQL databases (gameplay + vocabulary)
   - WebSocket for real-time game state
   - REST API for CRUD operations

---

## Tech Stack Summary

| Layer | TrainvocClient | TrainvocWeb | TrainvocBackend |
|-------|---------------|-------------|-----------------|
| **Language** | Kotlin 2.3.20 | TypeScript 6.0.3 | Java 21 (LTS) |
| **Framework** | Jetpack Compose | React 19.1.0 | Spring Boot 4.1.0 |
| **Build** | Gradle (KTS) | Vite 8.0 | Gradle |
| **Database** | Room/SQLite | N/A | PostgreSQL |
| **State** | ViewModel/StateFlow | React State | Spring Session |
| **DI** | Hilt | N/A | Spring DI |
| **Network** | Retrofit | Axios | RestTemplate |
| **Real-time** | N/A | WebSocket | Spring WebSocket |

---

## Development Commands

### TrainvocClient (Android)
```bash
cd TrainvocClient
./gradlew build          # Build the project
./gradlew test           # Run unit tests
./gradlew assembleDebug  # Create debug APK
./gradlew assembleRelease # Create release APK
```

### TrainvocWeb (React)
```bash
cd TrainvocWeb
npm install              # Install dependencies
npm run dev              # Start development server
npm run build            # Production build
npm run preview          # Preview production build
```

### TrainvocBackend (Spring Boot)
```bash
cd TrainvocBackend
./gradlew bootRun        # Start development server
./gradlew build          # Build the project
./gradlew test           # Run unit tests
```

---

## Critical Information

### Current Project Status (measured 2026-11-29 — see GitHub [Milestones](https://github.com/ahmetabdullahgultekin/Trainvoc/milestones))

See [ROADMAP.md](ROADMAP.md#where-we-are--measured-2026-11-29) for the full snapshot, the open risks and the proposed release plan.

| Component | Build Status | Feature Completeness | Notes |
|-----------|-------------|---------------------|-------|
| **TrainvocClient** | Builds (clean checkout, #221 fixed) | ~85% of v1 | 10 single-player games + 6-screen multiplayer UI; TTS and auth shipped; Room **v19**; FSRS merged but **dark** (`srs_engine_enabled` OFF by default); unit suite **279** green (last run 2026-07-15); released `1.3.2` / versionCode 16, debug-signed |
| **TrainvocWeb** | Builds; Vitest + Playwright wired | ~80% | Multiplayer functional; **50 open Dependabot npm advisories** (22 high, 25 medium, 3 low) — the earlier "0 alerts" claim is no longer true; not deployed |
| **TrainvocBackend** | Builds on JDK 21 LTS (Spring Boot 4.1.0) | ~90% of pre-deployment scope | Dual DB + v18 words mirror + numeric re-key; suite **261** green and blocking in CI; `/api/v1/srs/*` and `/api/words` pagination; **not deployed** (#80); DTO/versioning/auth enforcement open (#81) |

### Known Issues (corrected — prior entries here were stale)

> ⚠️ **Stale-claim corrections (2026-06-05):** the single-player games and multiplayer UI are **present and wired** (the "games UI deleted" note was false on HEAD), and **TTS is connected**. "Story Mode" was renamed to "Learning Path" so it no longer over-promises (#168). The unit-test suite now compiles and runs (#222). See GitHub [Issues](https://github.com/ahmetabdullahgultekin/Trainvoc/issues) for the live issue list.

1. **TrainvocClient**
   - ✅ Clean-checkout build fixed (#221 — google-services plugin conditional).
   - ✅ Auth: Google Sign-In (#192), email-verify UI (#191), session timeout (#193).
   - ✅ Leaderboard: local "Your Progress" + honest "global coming soon" (#194).
   - ⚠️ Cloud/Drive backup still local-only (honestly "coming soon") — #88/#89.
   - ✅ Unit-test suite green: **279** after the FSRS UI work (#120); it was 255 at #223/#104.
   - ⚠️ Every release so far is **debug-signed** until the keystore is wired (#61).

2. **TrainvocWeb**
   - ⚠️ **50 open Dependabot advisories** (22 high, 25 medium, 3 low), all npm — this corrects the earlier "0 alerts" claim. A clean `npm audit` is the check to trust locally; Dependabot is authoritative for the repository.
   - No authentication implementation (by design until backend identity exists).

3. **TrainvocBackend**
   - SSL terminated at Nginx (disabled in-app by design); `TrainvocBackend/src/main/resources/keystore.p12` is currently **tracked in git** — PR #146 removes it, and the key should be rotated regardless.
   - Auth wired (Firebase + JWT) but not yet enforced end-to-end (#81).
   - Rate limiting present (bucket4j); pagination added to `/api/words`; DTO layer and `/api/v1` versioning for the remaining controllers are still open (#81).
   - Not yet deployed (#80) — see the deployment milestone in GitHub [Milestones](https://github.com/ahmetabdullahgultekin/Trainvoc/milestones).

### Important Files to Know

**Root:**
- `README.md` - Public repository information
- `ARCHITECTURE.md` - System architecture details
- `CONTRIBUTING.md` - How to contribute
- `CHANGELOG.md` - Version history
- `docs/history/` - Superseded analyses/reports (incl. the Jan 2026 `INVESTIGATION_REPORT.md`)

**TrainvocClient** (historical Jan 2026 snapshots — many items since resolved):
- `NON_IMPLEMENTED_COMPONENTS_AUDIT.md` - Historical audit (games since restored, TTS wired)
- `GAMES_UI_INVESTIGATION.md` - Historical investigation (games are present, not deleted)
- `RECOMMENDED_HOOKS_GUIDE.md` - Development workflow hooks

---

## Common Tasks

### Adding a New Feature

1. **Identify scope**: Which components need changes?
2. **Read component CLAUDE.md**: Understand patterns and conventions
3. **Check existing code**: Don't duplicate functionality
4. **Follow architecture**: Maintain separation of concerns
5. **Update documentation**: Keep CLAUDE.md files current

### Debugging Issues

1. **Check logs**: Each component has different logging
   - Android: Logcat (`Log.d`, `Log.e`)
   - Web: Browser DevTools console
   - Backend: Spring Boot logs

2. **Verify connectivity**:
   - Backend running on `localhost:8080`?
   - PostgreSQL databases accessible?
   - CORS configured properly?

### Making Database Changes

**TrainvocClient (Room):**
- Update entity classes
- Increment database version
- Add migration in `AppDatabase.kt`

**TrainvocBackend (JPA):**
- Update entity classes
- JPA auto-updates schema (dev mode)
- For production: use Flyway migrations

---

## Git Workflow

### Branch Naming
```
claude/<task-description>-<session-id>
feature/<feature-name>
bugfix/<issue-number>-<description>
```

### Commit Messages
```
type(scope): description

Types: feat, fix, docs, style, refactor, test, chore
Scopes: client, web, backend, root
```

### Before Committing
- [ ] Code compiles in all affected components
- [ ] No new TODOs without tracking
- [ ] Documentation updated if needed
- [ ] Tests pass (where applicable)

---

## Environment Setup

### Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| JDK | 21 (LTS) | TrainvocBackend |
| Node.js | 18+ | TrainvocWeb |
| Android Studio | Latest | TrainvocClient |
| PostgreSQL | 15+ | TrainvocBackend database |

### Database Setup

```bash
# Create databases
createdb trainvoc
createdb trainvoc-words

# Run SQL scripts
psql -d trainvoc -f TrainvocBackend/sql-queries/trainvoc-mp-db-for-postgre.sql
psql -d trainvoc-words -f TrainvocBackend/sql-queries/trainvoc-words-db-for-postgre.sql
```

### Environment Variables

**TrainvocClient:**
- Signing keys in `local.properties` (for release builds)
- Google Play Services config in `google-services.json`

**TrainvocBackend:** see `TrainvocBackend/.env.example` (the root `.env.example` only carries deploy-script values: `DB_USER`, `DB_PASSWORD`, `DOMAIN`, `API_DOMAIN`, `CERTBOT_EMAIL`).
- `DB_PRIMARY_URL` / `DB_PRIMARY_USERNAME` / `DB_PRIMARY_PASSWORD` - game database
- `DB_SECONDARY_URL` / `DB_SECONDARY_USERNAME` / `DB_SECONDARY_PASSWORD` - words database
- `JPA_DDL_AUTO` (`update` in dev), `JPA_SHOW_SQL`
- `SSL_ENABLED`, `SSL_KEYSTORE_PATH`, `SSL_KEYSTORE_PASSWORD`
- `RATE_LIMITING_ENABLED`, `RATE_LIMIT_REQUESTS`
- `JWT_SECRET`, `JWT_EXPIRATION_MS`
- `FIREBASE_ENABLED`, `FIREBASE_PROJECT_ID`, `FIREBASE_CREDENTIALS_PATH`
- `CORS_ALLOWED_ORIGINS`, `SPRING_PROFILES_ACTIVE`, `SERVER_PORT`

**TrainvocWeb:** (see `.env.example`)
- `VITE_API_URL` - Backend API URL

---

## Contact & Resources

### Documentation Priority

1. Start with this file (root `CLAUDE.md`)
2. `docs/INDEX.md` — the map of every document and its authority
3. Read component-specific `CLAUDE.md`
4. Review `ARCHITECTURE.md` for system design and `ROADMAP.md` for where we are
5. Check `docs/history/` for superseded analyses (historical context only)

### Key Documentation

| Document | Location | Purpose |
|----------|----------|---------|
| Docs index | `/docs/INDEX.md` | Map of all documentation |
| Root CLAUDE.md | `/CLAUDE.md` | This file - overview |
| Client CLAUDE.md | `/TrainvocClient/CLAUDE.md` | Android details |
| Web CLAUDE.md | `/TrainvocWeb/CLAUDE.md` | React details |
| Backend CLAUDE.md | `/TrainvocBackend/CLAUDE.md` | Spring Boot details |
| Roadmap | `/ROADMAP.md` | Dated snapshot + proposed release plan |
| Architecture | `/ARCHITECTURE.md` | System design |
| Changelog | `/CHANGELOG.md` | Version history |
| Branding | `/BRANDING.md` | Product and company strings |
| History | `/docs/history/` | Superseded analyses/reports (Jan 2026 snapshots) |

---

## Session Notes

### 2026-11-29 — documentation refresh (branch `docs/refresh-1129`)

No code changed. Every core document was re-checked against git, the GitHub
API and the working tree; stale status/count/version/path/command claims were
corrected with dated notes rather than silent rewrites. Added `docs/INDEX.md`
(document map) and a measured "Where we are" snapshot plus a proposed release
plan in `ROADMAP.md`. Headline corrections: 344 Kotlin / 148 Java / 119 TS-TSX
files (not 257/39/38), suites 279/261/118, Room v19 with FSRS dark, 34 open
issues, 23 open PRs (before this one), **50 open npm advisories** (the "0 alerts"
claim is false),
`keystore.p12` and SQL dumps tracked on `master` (PR #146), default branch
`master` (not `main`), Node 20+ and JDK 21 rather than Node 18 / JDK 17.

### Previous Session: July 15, 2026 — evening (backend v18 mirror + full dependency modernization)

**Shipped (all squash-merged, CI green; open PRs = 0, open Dependabot alerts = 0):**
- **#96 PR-B (#108):** backend words DB mirrors the client v18 relational schema (entities in `words.model` — sibling package per persistence unit, fixing the dual-EMF ghost-table hazard), `WordSeedImporter` boots from the client's `seed_v18.json` (idempotent, absent-manifest-tolerant; Docker-context seeding gap tracked in the PR), words SQL script is DDL-only with real FKs. Backend suite 244 green. **PR-C (primary-DB progress/SRS re-key) remains — see #96 plan.**
- **Majors (planned via 3-agent research, plans on the superseded PRs):** Spring Boot **4.1.0** (#110; Hibernate 7.4.1 + `GameRoomFetchJoinH2Test` guard, suite 245), TypeScript **6.0.3** + react-i18next **16.6.6** (#111; 15.x's `typescript ^5` peer breaks every npm install on TS6 — remember this class of failure), lucide-react **1.24.0** (#112; brand icons removed → Footer inline SVGs + aria-labels; deprecated icon names aliased in imports).
- **Dependabot backlog cleared:** patch/minor batches #107 (web ×8) + #109 (backend ×4 + Gradle wrapper 9.6.1); all 16 Dependabot PRs closed as superseded; alert count 0.
- **#96 CLOSED (night):** PR-C (#114) re-keyed the primary-DB user tables to numeric v18 word ids (progress/statistics/srs_schedule BIGINT; SRS wire contract numeric with [1, 999,999] bounds — custom-word ids ≥1M are per-device and deferred; optional lemma/languageCode hints; SyncService per-item failure for legacy payloads). Suite **248** green. **#113** made the compose deployment actually bootable: prod env names aligned to DB_PRIMARY_*/DB_SECONDARY_* (fail-fast passwords, jdbc-url keys) and the backend image now builds from the monorepo root so the Docker-built jar embeds `seed_v18.json` (verified inside the image; root `.dockerignore` allowlist; compose ×2 + CI docker job updated together).

### Previous Session: July 15, 2026 — afternoon (v1.3.0/v1.3.1 releases + hotfix + backend green baseline)

**Shipped (all via squash-merged PRs, CI green):**
- **v1.3.0 released** via `release.yml` (debug-signed; no keystore secrets yet) — then found to **crash at startup on every device** (#103): CI builds carry no `google-services.json`, so no default `FirebaseApp` exists, and `FirebaseAuthRepository` called `FirebaseAuth.getInstance()` in a field initializer during Hilt graph creation. Verified by `aapt2 dump resources` on the published APK (no `google_app_id`).
- **v1.3.1 released** (versionCode 15) with the guard fix (#104): `FirebaseAuth` handle lazy + nullable; auth degrades gracefully without Firebase config; +9 Robolectric regression tests (suite 255 green). v1.3.0 release notes carry a CAUTION pointing to v1.3.1.
- **HIGH Dependabot alert fixed** (#102): transitive `form-data` 4.0.5→4.0.6 (CVE-2026-12143); `npm audit` = 0.
- **`release.yml`**: optional `GOOGLE_SERVICES_JSON_BASE64` secret restores `google-services.json` for Firebase-enabled release APKs (#105). Release-signing secrets still pending (keystore only on the dev machine — see #100 comment for the exact `gh secret set` commands).
- **Backend test suite green + blocking** (#106): fixed the 20 pre-existing failures (RoomServiceTest EMF/transaction stubs, GameControllerTest missing @MockitoBean's, QuizControllerTest assertion drift); `ci.yml` backend tests no longer `continue-on-error`. This is PR-A of the 3-PR plan on **#96** (backend v18 alignment — full plan + source maps in the issue comments).
- Device/emulator QA impossible on the Hetzner host (no KVM) — v17→v18 upgrade QA remains manual on a real device.

### Previous Session: July 15, 2026 (Onboarding Bug + Relational Multilingual Dictionary v18)

**Branch:** `claude/trainvoc-login-database-l0covn`
**Focus:** Fix the "asks for name every launch" bug; redesign the word database into a relational, multilingual, numeric-id schema.

**Shipped:**
- **Onboarding bug fixed:** username was written to encrypted `secure_user_prefs` but Splash read plain `user_prefs` → always treated as new user. Single source of truth = `PreferencesRepository` + one-time `LegacyPrefsMigrator`; all reader/writer sites unified (Splash/Home/Drawer/Settings/Profile/Importer/Exporter). Avatar had the same split and is fixed too.
- **Room v18 relational schema:** `languages` (en=1, tr=2), `words` with numeric autoincrement PK + `UNIQUE(word, language_id)`, `word_translations` (sense-grouped cross-lingual M:N), id-based `synonyms`, id-keyed exam/word-of-day/quiz-results tables with real FKs. Turkish words are first-class rows (5,074 TR + 5,466 EN). `meaning` column kept as a display cache (drop planned v19).
- **MIGRATION_17_18** rebuilds from the bundled `seed_v18.json` manifest; user progress carried by lemma; custom words get ids ≥ 1,000,000; validated by Robolectric tests (progress carry-over + fresh-install asset validation).
- **tools/dictgen** (Python stdlib): packed-gloss parser (shared fixtures with Kotlin `MeaningParser`), manifest emitter, DB builder that executes Room's exported 18.json DDL verbatim, `ids.lock.json` permanent id ledger.
- **UI:** Word detail shows numbered senses + translation chips + relational synonyms; Settings has a Learning Language section (EN→TR active; AR/DE/PT/ES/FR "coming soon").
- **CI fixed** (was dead: triggered on `[main, develop]`, default branch is `master`); JDK 21; `release.yml` publishes APKs to GitHub Releases on `v*` tags.

**Key invariants for future sessions:**
- Word ids are permanent; regeneration must go through `tools/dictgen` (never renumber; `ids.lock.json` is authoritative).
- Adding a language is data-only (languages row + word rows + translation edges).
- The prepopulated asset DB must be rebuilt with `generate.py build-db --schema .../18.json` whenever entities change (DDL comes from Room's export, never hand-written).

---

### Previous Session: June 6, 2026 (Spaced-Repetition / FSRS Engine — Phase 6)

**Branch:** `feat/srs-engine` (off `master`)
**Focus:** Build the SRS engine's first shippable slices per `docs/design/srs-spaced-repetition-engine.md` + ADR-0001 (FSRS over SM-2), and clear the last held dependency.

**Shipped (all behind `srs_engine_enabled`, default OFF — flag wiring is S2/S3):**
- **S1 — FSRS-5 algorithm (Android, pure Kotlin)**: `TrainvocClient/.../srs/algorithm/` — `FsrsAlgorithm` (two-component stability+difficulty memory model, published universal weights, forgetting curve, interval/retrievability), `FsrsCard`/`FsrsRating`/`FsrsState`, `Sm2ToFsrsMigrator` (SM-2→FSRS seeding for the future Room V18). **22 headless JVM unit tests green** (`:app:testDebugUnitTest`, no emulator needed). No UI yet — Review Queue (S2) + quiz auto-schedule hook (S3) are the next slices; Room V18 migration + `ReviewScheduleDao` are the remaining S1 persistence wiring.
- **S4 — backend cross-device sync (Spring Boot 4 / JDK 21)**: `POST /api/v1/srs/reviews` (batch upsert, last-write-wins on `clientUpdatedAt`) + `GET /api/v1/srs/schedule`. `SrsSchedule` entity (**additive** `srs_schedule` table, primary DB, Hibernate ddl-auto — no existing table touched), `SrsService`, `SrsController`, `dto/srs/` records, auth-gated in `SecurityConfig`. **14 backend tests green**; full suite still 230 tests / 20 pre-existing failures (zero new).
- **Dependabot #16 (Gradle 9.4.1)**: verified the SB4 backend builds + tests **identically** on Gradle 9.4.1 → shipped the wrapper bump on this branch; stale conflicting PR #16 retired.

**Build/test commands used (host JDK 21, `/opt/android-sdk`, no emulator):**
- Backend: `cd TrainvocBackend && ./gradlew test` (JDK 21; wrapper now 9.4.1).
- Android SRS only: `cd TrainvocClient && ./gradlew :app:testDebugUnitTest --tests "com.gultekinahmetabdullah.trainvoc.srs.*"`.

**Boundary noted:** the Android FSRS logic is pure Kotlin and fully unit-tested headless; the Review Queue UI + ViewModel + Room V18 persistence (S2/S3) require Compose/Room wiring that can only be end-to-end-verified on a device/emulator (none available here).

---

### Previous Session: January 25, 2026 (Authentication & Firebase Integration)

**Branch:** `master`
**Focus:** Firebase Authentication Integration + Issue Tracker Completion

**Authentication System Added:**
- [x] Backend: Firebase Auth integration (`FirebaseConfig.java`, `FirebaseTokenProvider.java`)
- [x] Backend: JWT filter updated with Firebase token support
- [x] Backend: AuthController enhanced with Firebase endpoints
- [x] Backend: User model updated with AuthProvider enum
- [x] Android: Firebase Auth repository (`FirebaseAuthRepository.kt`)
- [x] Android: Login/Register screens with Google Sign-In support
- [x] Android: AuthViewModel with Firebase integration
- [x] Android: NetworkModule updated for auth headers

**Issue Tracker Status (TODO.md):**
- **Web: ✅ COMPLETE** - All 15 issues fixed or noted
- **Backend: ✅ COMPLETE** - All 3 issues fixed
- **Database/Infra: ✅ READY** - Docker Compose, SSL docs created
- **Android: 92 issues remaining** (mostly UI polish)

**Infrastructure Completed:**
- [x] `docker-compose.yml` - PostgreSQL + Backend + Nginx
- [x] `docker.env.example` - Environment template
- [x] `SSL_SETUP.md` - Let's Encrypt + Nginx guide
- [x] `.env.example` updates for production URLs
- [x] `application-prod.properties` - CORS env override

**Security:**
- [x] Added `google-services.json` to .gitignore (API keys)
- [x] Added `.claude/settings.local.json` to .gitignore

---

### Previous Session: January 25, 2026 (Android Pre-Deployment Fixes)

**Branch:** `master`
**Focus:** Android App Pre-Deployment Bug Fixes

**Critical Android Fixes Completed (18 issues):**
- [x] #004: Password hashing - Now uses SHA-256 instead of hashCode()
- [x] #005: Play Games achievements - Gracefully skipped when not configured
- [x] #006-007: Cloud backup - UI updated to show "Coming Soon" honestly
- [x] #016-017: DictionaryScreen - Fixed hardcoded color, increased touch targets
- [x] #018: HomeScreen - Now shows actual username from SharedPreferences
- [x] #019: FAQ backup description - Updated to mention local backup
- [x] #021: Leaderboard - Removed fake mock users, shows "Coming Soon"
- [x] #023: ImageService - Now uses Lorem Picsum for reliable images
- [x] #027: ProfileScreen accuracy - Now shows real mastery rate
- [x] #028-033: Hardcoded strings - Replaced with stringResource for i18n

**Build Status:** ✅ Debug build succeeds

**Issue Tracker Progress:**
- Total: 150 issues
- Fixed: 55 issues
- WONTFIX: 3 issues
- Remaining: 92 issues (mostly Android UI polish)

---

### Previous Session: January 25, 2026 (Branding & Play Store)

**Branch:** `master`
**Focus:** Branding Consistency & Play Store Preparation

**Branding Fixes Completed:**
- [x] Unified brand name to "Trainvoc" (fixed "TrainVoc" inconsistencies)
- [x] Updated copyright to "© 2024-2026"
- [x] Updated support email to `rollingcat.help@gmail.com`
- [x] Updated website URL to `trainvoc.rollingcatsoftware.com`
- [x] Created Privacy Policy page (`/privacy`) - bilingual EN/TR
- [x] Created Terms of Service page (`/terms`) - bilingual EN/TR
- [x] Added routes for legal pages in App.tsx
- [x] Removed incomplete translations (ES, DE, FR, AR)
- [x] Updated BRANDING.md with all decisions

**Play Store Preparation:**
- [x] Created `TrainvocClient/store-listing/` folder structure
- [x] Added store listing content (EN/TR) in `store-listing.md`
- [x] Created standalone `privacy-policy.html` for hosting
- [x] Created comprehensive `PLAY_STORE_SUBMISSION_CHECKLIST.md`

---

### Remaining Work

> **Superseded (2026-11-29):** this January-2026 list is kept as history. It
> named GCP, which is decommissioned; JWT/Firebase auth is implemented; and the
> package-id, keystore and Play Console items are open issues. The live list is
> GitHub Issues plus [ROADMAP.md](ROADMAP.md#where-we-are--measured-2026-11-29):
>
> - Release signing / keystore (#61) — blocks any Play upload
> - Secrets out of git and key rotation (PR #146)
> - Dependency debt: 50 npm advisories, Dependabot PRs #135–#141, four
>   long-lived refactor PRs #142–#145
> - Backend deploy (#80) and hardening (#81)
> - Play closed testing (#60) and production access (#65)
> - Package-id decision (#66)

---

### Previous Session: January 25, 2026 (Earlier)

**Branch:** `master`
**Focus:** Fix WebSocket Database Persistence & Manual Testing

**Critical Bug Fixed:**
- WebSocket Room Creation Not Persisting to Database
- Solution: Direct EntityManager management with explicit transaction control

**All WebSocket flows verified working.**

---

### Previous Session: January 22, 2026

**Branch:** `claude/implement-master-fixes-zM4J3`
**Focus:** Implement Master Fix Plan (Phases 1-3)

**Completed:**
- [x] Phase 1: Critical Security & Blockers
- [x] Phase 2: SOLID Principle Fixes
- [x] Phase 3: Design Pattern Implementation

---

*This document should be updated after each significant development session.*
