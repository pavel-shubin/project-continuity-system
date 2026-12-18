# AMS — Project State

**Last updated:** 2026-12-19  
**Confidence:** RECONSTRUCTED from confirmed prior project decisions and current working context.

## Repository location

- Canonical source repository: https://github.com/shubinlabs/ai-mastery-system.
- Default branch: main; latest inspected main HEAD: 993605185bec7c24b6d2171cc8c728fe655c9cb8.
- PR #1, Restore the complete AMS MVP history on main, remains OPEN; source branch mvp/bootstrap; head 3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd. GitHub reports mergeable=true and mergeable_state=clean. The implementation is not yet merged.
- PR #2, Add bilingual AMS public website and Pages deployment, remains OPEN; source branch pages/ams-public-site; head 90fe2c9dde72f51e975b66c00734c9cd707c4930. It depends on PR #1 and currently reports mergeable=false / mergeable_state=dirty. Do not merge before PR #1 and re-evaluation.
- Latest inspected mvp/bootstrap head: 3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd.
- GitHub Actions checks on the inspected feature-branch head (build, report-build-status, deploy) all completed successfully, but they are Pages/Jekyll checks, not Python application tests. The commit status endpoint reports pending with no application test status. No Python test run has yet been evidenced.
- Local Mac branch synchronization after the previously recommended fast-forward has not been independently confirmed. Do not infer the local HEAD from remote state.

## Current stage

**Stage 01 — AI Mastery System Architecture 1.0.0**  
Status: IN_PROGRESS — NOT COMPLETE.

## Approved architecture baseline

- Six layers and ten functional modules are approved; names and order are fixed. See the AMS repository README.
- Five architecture packages have been approved: Data & API, Security, Platform, Engineering, Operations.
- ADR-011 through ADR-027 are recorded in prior project context; individual source files and versions remain unverified.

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

## 2026-12-19 — Parallel execution packages created

Five large GitHub work packages were created in shubinlabs/ai-mastery-system:
- #3 Stage 01 Package A — source requirements and traceability (AUDIT-03.5, GAP-031–032).
- #4 Stage 01 Package B — API/data/storage/reliability contracts (GAP-033–036).
- #5 Stage 01 Package C — agent security/secrets/infrastructure (GAP-037–039).
- #6 Stage 01 Package D — consistency, acceptance, final audits (AUDIT-04–06); depends on #3–#5.
- #7 MVP quality and release — automated tests, functional acceptance, ordered PR integration; can proceed in parallel with architecture packages.

Initial source inventory: the PCS repository currently contains continuity registers only under AMS/; its inspected tree contains no individual ADR or original architecture specification files. The AMS feature-branch tree contains README.md and docs/CONTENT_EXPERIENCE.md plus tests, but no canonical architecture source package. Exact FR/NFR and AC texts therefore remain UNKNOWN until recovered from an authoritative source.

User confirmed the Docker-launched application opens and works in the browser. Record this as a basic browser smoke test only; full functional acceptance and automated test execution remain pending.

## Next execution

Run Packages A, B, C and #7 concurrently. Package D may perform preparatory review but final AUDIT-04–06 disposition depends on A–C evidence. Do not start Stage 02 before Stage 01 acceptance and explicit user approval.

## Confidence notes

This register is a reconstructed starting point, not a substitute for original specifications, ADR files, or verification evidence. Unknown exact texts and stage details must remain marked UNKNOWN until sourced.

## AI Academy — A2 Prompt Engineering (2026-12-18)

**Status:** CONTENT IMPLEMENTED IN FEATURE BRANCH — RUNTIME VERIFICATION PARTIAL.

- Added ten bilingual lessons for A2 Prompt Engineering.
- Stack A is the practical track; Stack B is separately authored deep content.
- The Academy exposes learning modes A, B, AB, and BA. Recommended sequence: AB (A → B).
- Each practical lesson contains practice, an assignment or capstone, common mistakes, a knowledge check, and completion criteria. Deep lessons contain a lab or capstone, knowledge checks, and completion criteria.
- The module is integrated into the existing Academy course catalogue and uses the existing lesson-version progress mechanism.
- Implementation branch: shubinlabs/ai-mastery-system:mvp/bootstrap.
- Main content file: app/prompt_engineering_content.py; integration in app/main.py, app/academy_content.py, and app/static/index.html; structural tests in tests/test_prompt_engineering_curriculum.py.
- The user confirmed the Docker-launched application opens and works in the browser. This confirms a basic smoke test, not all A2 acceptance criteria.

### Implementation boundary

The current Academy persistence model has Course and Lesson entities but no separate LearningModule entity. To avoid a schema migration and keep the work content-first, A2 is currently surfaced as a dedicated Academy course entry with A2.1–A2.10 lesson codes. This is a documented MVP representation, not a claim that the formal module-level data model is complete.

### Verification state

- Static curriculum checks were previously reported PASSED.
- Automated unittest files are present but have not yet been executed in an evidenced run.
- GitHub Actions checks inspected on the feature-branch head validate Pages/Jekyll publication, not the Python application tests.
- User-confirmed browser smoke test: PASSED at basic application-open level.
- API behavior, RU/EN content, mode selection, lesson-version progress, reader interactions, and persisted progress still require systematic acceptance evidence.

### Governance

This is a user-authorized AI Academy content slice. It does not change the approved architecture baseline, the eight-stage AMS roadmap, or the current Stage 01 status. Stage 01 remains IN_PROGRESS and NOT COMPLETE; no later stage is declared complete by this work.