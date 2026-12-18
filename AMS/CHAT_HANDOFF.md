# AMS — Chat Handoff

**Updated:** 2026-12-19

## Current state
Stage 01 Architecture 1.0.0 remains IN_PROGRESS and NOT COMPLETE. Five architecture packages are approved; final audits and GAP-031–039 remain open.

Canonical AMS repository: `https://github.com/shubinlabs/ai-mastery-system`. Current `main` HEAD: `993605185bec7c24b6d2171cc8c728fe655c9cb8`; its tree contains only `README.md`. PR #1 (`Restore the complete AMS MVP history on main`) is OPEN, source branch `mvp/bootstrap`, latest head `3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd`; GitHub reports mergeable but unstable while checks are pending. Do not treat the MVP implementation as merged. The implementation remains on `mvp/bootstrap`.

## Next action
Recover and verify canonical AMS source requirements and documents; then complete AUDIT-03.5 and resolve GAP-031–039.

## Must-read files
1. PROJECT_STATE.md
2. ROADMAP.md
3. DECISIONS.md
4. ARTIFACTS.md
5. REQUIREMENTS_TRACEABILITY.md
6. OPEN_ISSUES.md
7. CHANGELOG.md

## Important constraints
- Do not mix this project with another project.
- Verify source artifacts and exact versions before relying on them.
- Do not turn proposals into approved decisions.
- Do not claim completion without acceptance evidence.
- Preserve the approved stage order.

## Confidence
This handoff is a navigation aid. The project registers and canonical source artifacts take precedence.


## Latest work — A2 Prompt Engineering

A2 has been added to the AMS AI Academy in feature branch `mvp/bootstrap` of `shubinlabs/ai-mastery-system`.

- Ten bilingual lessons.
- Stack A (practical) and Stack B (deep).
- Modes A, B, AB, BA; default/recommended sequence AB.
- Structural unit tests added in `tests/test_prompt_engineering_curriculum.py` and `tests/test_content_presentation.py`; not yet run.
- GitHub Actions currently runs Pages/Jekyll build and deployment, not the Python unit tests.
- Runtime verification is pending.
- Current MVP presents A2 as a dedicated course entry because the current data model does not yet have a separate LearningModule entity.

## Next action

Verify the A2 feature branch locally before acceptance:

1. In the local clone, inspect `git status --short --branch` and `git remote -v` before switching branches; preserve all local/untracked files.
2. Ensure VS Code's `code` shell command is available (`which code`); if not, install it through VS Code's Command Palette: **Shell Command: Install 'code' command in PATH**.
3. Fetch `mvp/bootstrap` from `shubinlabs/ai-mastery-system`; inspect PR #1 and its diff. Do not merge until application tests and acceptance review are complete.
4. Run `python3 -m unittest discover -s tests -v`.
5. Recheck free disk space, copy `.env.example` to `.env`, set a local-only password, then rebuild and start with Docker Compose.
6. Verify A2 appears in AI Academy in Russian and English.
7. Verify A/B/AB/BA selection, lesson content, API behavior, and separate progress for Stack A and Stack B.
8. Record test output and defects in the AMS registers.

Do not mark A2 accepted until these checks pass. Do not change the AMS stage order or claim Stage 01 completion.


## 2026-12-19 — Current synchronization checkpoint

The local clone is clean on `mvp/bootstrap` at `a7dae0582a894ecf45b879fe132d8d007ee341dd`; `origin` is the canonical `shubinlabs/ai-mastery-system` repository and fetch has completed. The local branch is 83 commits behind. GitHub compare independently confirms a strict fast-forward: 83 commits ahead on remote, 0 behind, merge base equal to local HEAD, and no local-only commits.

**Next immediate action on the user's Mac:**

```bash
git pull --ff-only origin mvp/bootstrap
git status --short --branch
git rev-parse HEAD
```

Expected new HEAD: `3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd`, provided the remote branch has not advanced again. Do not use reset, rebase, force push, or modify `main`.

Then run application tests (`python3 -m unittest discover -s tests -v`), validate Docker Compose, rebuild/start the local stack without deleting the PostgreSQL volume, and verify health/API/UI, RU/EN content, A/B/AB/BA modes, lesson version selection, reader behavior, and persisted progress. Record actual outputs and defects; do not mark MVP/A2 accepted before evidence.

PR #1 remains OPEN and unmerged. Keep it that way until local verification and acceptance review are complete.
