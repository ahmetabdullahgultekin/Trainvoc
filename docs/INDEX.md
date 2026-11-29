# Documentation Index

The map of Trainvoc's documentation: what each document is for, and which ones
are authoritative. Refreshed **2026-11-29**.

## Start here

| Document | Purpose | Authority |
|----------|---------|-----------|
| [README.md](../README.md) | Public overview, features, quick start | Current |
| [ROADMAP.md](../ROADMAP.md) | Where we are (dated snapshot) + proposed release plan | Snapshot, re-measured each refresh |
| [CHANGELOG.md](../CHANGELOG.md) | What shipped, per version/date | Current |
| [ARCHITECTURE.md](../ARCHITECTURE.md) | System design, data flow, schemas, security posture | Current |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Workflow, branch/commit rules, local setup | Current |
| [CLAUDE.md](../CLAUDE.md) | Monorepo guide for AI-assisted work | Current |
| [BRANDING.md](../BRANDING.md) | Product/company identity, contact strings | Current |

## Component guides

| Document | Purpose |
|----------|---------|
| [TrainvocClient/CLAUDE.md](../TrainvocClient/CLAUDE.md) | Android app: architecture, Room schema, build/test commands, session history |
| [TrainvocWeb/CLAUDE.md](../TrainvocWeb/CLAUDE.md) | React app: structure, state, i18n, testing |
| [TrainvocBackend/CLAUDE.md](../TrainvocBackend/CLAUDE.md) | Spring Boot: dual datasource, entities, security, hardening notes |
| [TrainvocClient/docs/ARCHITECTURE.md](../TrainvocClient/docs/ARCHITECTURE.md) | Android-only architecture detail |

## Design and decisions

| Document | Purpose |
|----------|---------|
| [docs/design/srs-spaced-repetition-engine.md](design/srs-spaced-repetition-engine.md) | SRS engine design (FSRS), slices S1–S4 |
| [docs/adr/0001-srs-algorithm-fsrs-vs-sm2.md](adr/0001-srs-algorithm-fsrs-vs-sm2.md) | Why FSRS replaced SM-2 |
| [docs/diagrams/srs-scheduler.mmd](diagrams/srs-scheduler.mmd) | Scheduler flow diagram |

## Operations

| Document | Purpose |
|----------|---------|
| [docs/PLAY_STORE_SUBMISSION_CHECKLIST.md](PLAY_STORE_SUBMISSION_CHECKLIST.md) | Play Console checklist (keystore, listing, data safety) |
| [TrainvocBackend/SSL_SETUP.md](../TrainvocBackend/SSL_SETUP.md) | TLS termination at Nginx |
| [deploy.sh](../deploy.sh), [docker-compose.yml](../docker-compose.yml) | Compose deployment entry points |
| `tools/dictgen/README.md` | Seed/manifest generator — **only** supported way to regenerate word ids |

## History (superseded — do not treat as current)

`docs/history/` holds point-in-time analyses from January 2026 that repeatedly
mis-described the project (e.g. "games deleted"). They are kept for provenance
only:

- `INVESTIGATION_REPORT.md`, `MASTER_FIX_PLAN.md`, `SE_PRINCIPLES_ANALYSIS.md`,
  `SYSTEM_ARCHITECTURE_ANALYSIS.md`, `TEST_REPORT.md`, `SCREEN_TESTING_NOTES.txt`

Similarly, `TrainvocClient/*.md` (35 root-level files such as
`NON_IMPLEMENTED_COMPONENTS_AUDIT.md`, `GAMES_UI_INVESTIGATION.md`,
`*_SUMMARY.md`) are January–June 2026 snapshots. Their status claims are
superseded by the client `CLAUDE.md` "Current State" block; cleanup is tracked
in issue #79.

## Where work is tracked

Markdown no longer tracks work. Use GitHub:

- **Issues:** https://github.com/ahmetabdullahgultekin/Trainvoc/issues
- **Milestones:** https://github.com/ahmetabdullahgultekin/Trainvoc/milestones
- **Board:** https://github.com/users/ahmetabdullahgultekin/projects/7

`TODO.md`, `DOCUMENT_AUDIT_TRACKER.md` and `CODE_AUDIT_TRACKING.md` are stubs
that point to GitHub.

## How to run and test

```bash
# Android (JDK 21, Android SDK; no emulator needed for unit tests)
cd TrainvocClient && ./gradlew :app:testDebugUnitTest

# Web (Node 20+)
cd TrainvocWeb && npm install && npm run dev
cd TrainvocWeb && npm run test:run && npm run test:e2e

# Backend (JDK 21, PostgreSQL 15+)
cd TrainvocBackend && ./gradlew test
cd TrainvocBackend && ./gradlew bootRun
```

Suites as last recorded (2026-07-15): client 279, backend 261, web 118 Vitest.

## Documentation rules

1. A document that states a status, count, version or date must say **when** it
   was measured.
2. Never rewrite history silently — superseded material gets a dated banner and
   moves to `docs/history/` (or is pointed at from this index).
3. Every command and path in a document must exist in the repository.
