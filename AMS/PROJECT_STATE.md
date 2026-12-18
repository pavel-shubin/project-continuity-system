# AMS — Project State

**Last updated:** 2026-12-19  
**Confidence:** RECONSTRUCTED from confirmed prior project decisions and current working context.

## Repository location

- Canonical source repository: `https://github.com/shubinlabs/ai-mastery-system`.
- Default branch: `main`; latest inspected commit after the README correction: `993605185bec7c24b6d2171cc8c728fe655c9cb8`.
- The repository is public and hosted under the `shubinlabs` organization.
- PR #1, `Restore the complete AMS MVP history on main`, remains OPEN; its source branch is `mvp/bootstrap`. GitHub currently reports the PR as mergeable but `mergeable_state=unstable` while checks are pending. The current `main` tree contains only `README.md`; implementation files remain in the PR branch and are not yet part of `main`.
- Latest inspected `mvp/bootstrap` head after the repository-link correction: `3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd`.
- The Pages workflow on the prior PR head completed successfully, but its jobs were Jekyll build/deploy only. On the latest head, the Pages `build` job passed; `report-build-status` and `deploy` were queued at the last check. These jobs do not run application unit tests; no application unit-test check is configured or evidenced.

## Current stage

**Stage 01 — AI Mastery System Architecture 1.0.0**  
Status: IN_PROGRESS — NOT COMPLETE.

## Approved architecture baseline

- Six layers and ten functional modules are approved; names and order are fixed. See the AMS repository README.
- Five architecture packages have been approved: Data & API, Security, Platform, Engineering, Operations.
- ADR-011 through ADR-027 are recorded in prior project context; individual source ADR files still need to be collected and verified in the AMS repository.

## Current audit position

- AUDIT-03.1 Layer & Module Baseline: APPROVED.
- AUDIT-03.2 Module Boundary & Dependency Review: PARTIALLY PASSED.
- AUDIT-03.3 API and Data Architecture Review: DRAFT REVIEWED.
- AUDIT-03.4 Integration and Infrastructure Review: DRAFT REVIEWED.
- AUDIT-03.5 Final Architecture Traceability: IN PROGRESS.
- AUDIT-04 Cross-Document Consistency: OPEN.
- AUDIT-05 Acceptance Criteria: OPEN.
- AUDIT-06 Final Architecture Review: OPEN.

## Open gaps

GAP-031 through GAP-039 remain open:
- GAP-031 full FR/NFR to Component matrix missing.
- GAP-032 exact AC-01–AC-13 source texts unavailable.
- GAP-033 full Module API Contracts matrix missing.
- GAP-034 Database Ownership Matrix not approved.
- GAP-035 Storage Service Protocol unresolved.
- GAP-036 Background Job/Event Reliability Protocol unresolved.
- GAP-037 Agent Security Specification incomplete.
- GAP-038 Secrets Delivery Specification incomplete.
- GAP-039 exact Infrastructure Profiles not defined.

## Deployment constraints

Local-first on MacBook Air M1; Docker Compose; localhost-only; no LAN/public exposure by default; cloud deferred; portability retained. Recheck available disk space before installation.

## Next action

Recover and verify canonical AMS source documents and exact FR/NFR requirements; then complete traceability and resolve GAP-031–039. Do not proceed to Stage 02 before Stage 01 acceptance and explicit approval.

## Confidence notes

This register is a reconstructed starting point, not a substitute for original specifications, ADR files, or verification evidence. Unknown exact texts and stage details must remain marked UNKNOWN until sourced.


## AI Academy — A2 Prompt Engineering (2026-12-18)

**Status:** CONTENT IMPLEMENTED IN FEATURE BRANCH — RUNTIME VERIFICATION PENDING.

- Added ten bilingual lessons for A2 Prompt Engineering.
- Stack A is the practical track; Stack B is separately authored deep content.
- The Academy exposes learning modes A, B, AB, and BA. Recommended sequence: AB (A → B).
- Each practical lesson contains practice, an assignment or capstone, common mistakes, a knowledge check, and completion criteria. Deep lessons contain a lab or capstone, knowledge checks, and completion criteria.
- The module is integrated into the existing Academy course catalogue and uses the existing lesson-version progress mechanism.
- Implementation branch: `shubinlabs/ai-mastery-system:mvp/bootstrap`.
- Latest feature-branch commit at this checkpoint: `3fa0a024c07a063c8bc1932a1e32ffaf8d3feaa7`.
- Main content file: `app/prompt_engineering_content.py`; integration in `app/main.py`, `app/academy_content.py`, and `app/static/index.html`; structural tests in `tests/test_prompt_engineering_curriculum.py`.

### Implementation boundary

The current Academy persistence model has Course and Lesson entities but no separate LearningModule entity. To avoid a schema migration and keep the work content-first, A2 is currently surfaced as a dedicated Academy course entry with A2.1–A2.10 lesson codes. This is a documented MVP representation, not a claim that the formal module-level data model is complete.

### Verification state

- Static curriculum checks: PASSED (10 lesson records; English/Russian content for both tracks; practice/lab, knowledge-check, and acceptance sections; A/B/AB/BA sequence mapping).
- Automated unittest files: `tests/test_prompt_engineering_curriculum.py` and `tests/test_content_presentation.py` are present; NOT YET EXECUTED.
- GitHub Actions checks observed so far validate GitHub Pages/Jekyll publication, not the Python application tests.
- Local Docker/database seeding, API responses, UI behavior, locale switching, mode selection, and persisted progress: NOT YET VERIFIED.

Do not mark A2 as accepted until the automated tests and local runtime checks pass.

### Governance

This is a user-authorized AI Academy content slice. It does not change the approved architecture baseline, the eight-stage AMS roadmap, or the current Stage 01 status. Stage 01 remains IN_PROGRESS and NOT COMPLETE; no later stage is declared complete by this work.


## 2026-12-19 — Local branch synchronization checkpoint

- The user inspected the local Mac clone on branch `mvp/bootstrap`: working tree clean; local HEAD `a7dae0582a894ecf45b879fe132d8d007ee341dd`; remote `origin` points to `https://github.com/shubinlabs/ai-mastery-system.git`.
- `git fetch origin` completed. Local `mvp/bootstrap` is behind `origin/mvp/bootstrap` by 83 commits; the local-only commit list is empty.
- Independently verified through GitHub compare: base `a7dae05`, head `mvp/bootstrap`, status `ahead`, `ahead_by=83`, `behind_by=0`, and merge base equals the local HEAD. This is a strict fast-forward; no rebase, merge commit, reset, or force push is needed.
- Current remote feature-branch HEAD: `3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd`.
- Immediate local action: run `git pull --ff-only origin mvp/bootstrap`, then verify `git status --short --branch` and `git rev-parse HEAD`. Keep `main` unchanged.
- PR #1 (`Restore the complete AMS MVP history on main`) remains OPEN and unmerged; GitHub reports it mergeable with `mergeable_state=clean`. Do not merge until application tests and local runtime/acceptance checks are complete.
- Application tests and local Docker/runtime verification have NOT YET BEEN RUN in this checkpoint. After fast-forward, run `python3 -m unittest discover -s tests -v`, validate Compose configuration, rebuild/start without deleting volumes, and verify health/API/UI.
- The canonical PCS registers are maintained in the separate repository `shubinlabs/project-continuity-system`, under `AMS/`; they are not files in the AMS application repository.
