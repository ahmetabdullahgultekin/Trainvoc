# TRAINVOC ROADMAP

> **Status (2026-11-29):** this file carries the *dated snapshot* of where the
> project stands plus a proposed release plan. The **live** plan is GitHub-native
> — Issues, Milestones and Project #7 are the system of record. Anything in this
> file that disagrees with GitHub is stale; the snapshot below is re-measured at
> each documentation refresh.

## Where we are — measured 2026-11-29

Everything in this section was read from git and the GitHub API on 2026-11-29.

| Fact | Value |
|------|-------|
| Default branch | `master` |
| HEAD of `master` | `7ba4b89` — *docs(root): changelog for #120 …*, 2026-07-15 19:18 UTC |
| Commits on `master` | 520 |
| Published releases | `v1.3.2` (2026-07-15 18:59 UTC), `v1.3.1` (14:47 UTC), `v1.3.0` (14:09 UTC) — one debug-signed APK asset each |
| Android version | `versionCode 16` / `versionName 1.3.2` |
| Room schema | **v19** (`review_schedule` + additive `MIGRATION_18_19`); seed asset and `seed_v18.json` stay at v18 |
| SRS engine | FSRS S1–S4 merged, **dark behind `srs_engine_enabled` (default OFF)** |
| Backend | Spring Boot 4.1.0 / Hibernate 7.4.1 on JDK 21; v18 words mirror + numeric re-key merged; **not deployed** |
| Test suites (last recorded run, 2026-07-15) | client 279 green, backend 261 green, web 118 Vitest green + Playwright e2e |
| Open issues | 34 |
| Open pull requests | 23 (before #147, this refresh) |
| Open Dependabot alerts | 50 — **all npm / `TrainvocWeb`** (22 high, 25 medium, 3 low) |
| Milestones | 11 phases open, **0 closed** |
| Last merged PR | #120 (2026-07-15) |

### What is actually done

- **Android**: 10 single-player games (`ui/games/`), 6-screen multiplayer UI,
  TTS, gamification, auth (email/password + Google Sign-In), local leaderboard,
  relational multilingual dictionary (Room v18 → v19), FSRS review queue and
  quiz hook (flag-gated).
- **Backend**: dual PostgreSQL, REST + WebSocket, Firebase/JWT auth wired,
  bucket4j rate limiting, `/api/v1/srs/*`, `/api/words` pagination, compose
  deployment that boots (verified locally — not provisioned anywhere).
- **Web**: multiplayer game flow against the backend, Vitest + Playwright wired,
  `/privacy` and `/terms` pages exist in the router.

### Open risks at this snapshot

1. **Secrets in the repository.** `TrainvocBackend/src/main/resources/keystore.p12`
   and several `*-backup*.sql` dumps are tracked on `master`. PR **#146**
   (2026-11-28) removes them; it is **not merged**. Treat the private key as
   compromised until the keystore is rotated.
2. **Release signing is not wired** (#61): every GitHub Release so far is
   debug-signed and cannot be uploaded to Play.
3. **Dependency debt regrew**: 50 open npm advisories in `TrainvocWeb` and
   Dependabot PRs (#135–#141) unmerged; the backend has pending majors
   (Spring Boot 4.1.1, Gradle wrapper 9.8.0).
4. **Four long-lived PRs** (#143–#145 refactor phases 0–2, #142 architecture
   review) have been open since 2026-10-16 — they will rot against `master`.
5. **Backend deployment** (#80) and Play closed testing (#60/#65) are operator
   actions that gate Phases 0–4.

## Release / version plan — proposed 2026-11-29

This is a *proposal* derived from the open work; it is not owner-approved until
it is reflected in GitHub Milestones. Semver applies to the Android app
(`versionName`); backend and web have no public version yet.

| Version | Theme | Contents | Exit criteria |
|---------|-------|----------|---------------|
| **1.3.3** (patch) | Hygiene | Merge #146 (secrets out, rotate keystore), land the four refactor PRs after rebase, clear the 50 npm advisories + Dependabot PRs | `master` has no tracked keystore/dumps, Dependabot alerts ≤ 0, all three suites green |
| **1.4.0** (minor) | FSRS on | Device QA of the review queue, then flip `srs_engine_enabled`; signed release once #61 lands | Signed APK/AAB in a GitHub Release, upgrade 1.3.2 → 1.4.0 verified on a device |
| **1.5.0** (minor) | Online | Backend deployed (#80) with hardening (#81), web v1 against the live API (#83), global leaderboard (#82) | Public HTTPS + `wss://` smoke test, web e2e green against the deployed API |
| **2.0.0** (major) | Store | Google Play production (Phases 0–2), package-id decision (#66) | Published listing, crash-free rate instrumented |

## Live tracking

- **Issues:** https://github.com/ahmetabdullahgultekin/Trainvoc/issues
- **Milestones:** https://github.com/ahmetabdullahgultekin/Trainvoc/milestones
- **Board:** https://github.com/users/ahmetabdullahgultekin/projects/7

The original markdown roadmap is preserved in git history:

```
git log --follow -- ROADMAP.md
```
