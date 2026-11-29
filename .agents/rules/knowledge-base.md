# Project Knowledge Base Enforcement Rule

`docs/kb/` is the canonical engineering memory of this repository, and root `RELEASE_NOTES.md` is the canonical user-facing release log. Keep both accurate on every task.

## Mandatory Lifecycle

1. **Before Planning or Designing:**
   - Read `docs/kb/INDEX.md` and relevant sections of `FEATURES.md`, `DECISIONS.md`, and `BACKLOG.md`.
   - Do not re-propose rejected approaches or duplicate already-built groundwork (e.g., existing DB tables or backlog items).

2. **During Implementation (Every Feature, Fix, or Release Branch):**
   - Update `docs/kb/FEATURES.md` in place when user-facing behavior, UI flows, or data contracts change.
   - Record non-obvious architectural, schema, or dependency choices as a new `ADR-NNN` entry in `docs/kb/DECISIONS.md`.
   - When the user defers a feature, marks scope out of bounds, or postpones work for later, add or update an entry in `docs/kb/BACKLOG.md` immediately; prune items once shipped.
   - Track unreleased engineering changes under `## [Unreleased]` in `docs/kb/CHANGELOG.md`.
   - **On Every Released Version / Version Bump (`app/build.gradle.kts` `versionName` or `versionCode`):**
     - Add a new dated version entry to root `RELEASE_NOTES.md` in plain user language (`New`, `Changes & Improvements`, `Fixes`; zero code symbols, class/method/file names, or PR numbers).
     - Update `Current Version` (`versionName` and Build `versionCode`) in `docs/kb/INDEX.md`.
     - Promote `## [Unreleased]` entries into a dated technical section (`## [<version>] - YYYY-MM-DD (Build <number>)`) in `docs/kb/CHANGELOG.md`.

3. **Before Committing / Opening a PR:**
   - Verify `RELEASE_NOTES.md` and `docs/kb/` updates are included in the same branch/PR as the code changes or version bump.
   - Verify file paths, version numbers (`app/build.gradle.kts` vs `docs/kb/INDEX.md` vs `RELEASE_NOTES.md`), and symbol names cited in `docs/kb/` match the repository state.
   - Do not use em-dashes in KB or release notes files; use hyphens (`-`) or colons (`:`).
