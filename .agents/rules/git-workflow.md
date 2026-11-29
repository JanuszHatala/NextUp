# Git & Branching Strategy

## Feature Branching & Pull Requests
For all code modifications, enhancements, bugfixes, and CI/tooling updates:

1. **No Direct Commits to `main`**:
   - Never commit or push directly to the `main` branch.
   - All work must be conducted on a dedicated feature/fix branch (e.g., `feat/<feature-name>`, `fix/<issue-name>`, `chore/<task-name>`).

2. **Automated Verification Before Merge**:
   - Ensure local unit tests (`./gradlew testDebugUnitTest`) and build validation (`./gradlew assembleDebug`) pass before pushing.
   - Pull requests trigger GitHub Actions CI workflows to validate changes on GitHub runners before merging.

3. **Identity & Author Enforcement**:
   - Commits for Janusz Hatala projects must strictly use `Janusz Hatala <janusz.hatala@gmail.com>`.
   - Never use the company account or email (`januszhatala-tb` / `janusz.hatala@timebook.net`) for personal repositories.

4. **Pull Request Protocol**:
   - Push the branch to GitHub (`git push -u origin <branch-name>`).
   - Create a Pull Request against `main` using `gh pr create --title "..." --body "..."`.
   - Wait for CI checks or verify workflow trigger status (`gh pr checks` / `gh run list`).
   - Merge the Pull Request into `main` (using squash or merge commit as appropriate: `gh pr merge --merge` or `gh pr merge --squash`).
   - Pull the updated `main` branch locally (`git checkout main && git pull`).

5. **Release & Version Bump Documentation**:
   - Whenever a PR bumps `versionName` or `versionCode` in `app/build.gradle.kts` or prepares a released version, it must update root `RELEASE_NOTES.md`, `docs/kb/INDEX.md`, and `docs/kb/CHANGELOG.md` in the same PR per `.agents/rules/knowledge-base.md`.

5. **Release & Version Bump Sync**:
   - Any PR that bumps `versionName` or `versionCode` in `app/build.gradle.kts` or prepares a release must update `RELEASE_NOTES.md`, `docs/kb/INDEX.md`, and `docs/kb/CHANGELOG.md` in the same PR per `.agents/rules/knowledge-base.md`.

## Local-First & Low-CI-Burn Workflow
To keep CI usage, runner minutes, and Actions storage minimal:

1. **Verify Locally Before Pushing**:
   - Run unit tests and debug builds locally (`./gradlew testDebugUnitTest assembleDebug`) before pushing.
   - Push to `origin` only when a branch is ready for PR review/merge rather than after every intermediate edit.

2. **Share Changes Locally Across AI Threads**:
   - When working across multiple local AI threads on the same machine, transfer commits locally (`git rebase` or `git cherry-pick` between local feature branches) instead of pushing intermediate commits just to sync threads.

3. **Keep `main` Clean**:
   - Follow the feature-branch and PR protocol above; never push directly to `main` or leave unverified commits on remote branches.
