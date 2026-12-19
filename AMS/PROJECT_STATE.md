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


## 2026-12-19 — Parallel architecture drafts and CI execution

- User confirmed the Docker-launched app opens and works in the browser; this is recorded as a basic smoke test, not full acceptance.
- The user had explicitly authorized reconstruction of missing FR/NFR, AC-01–AC-13, and ADR-001–ADR-010 from approved decisions, with clear reconstruction labels and historical fidelity. Package A was corrected to proceed under that authorization.
- Added architecture working artifacts on AMS branch mvp/bootstrap:
  - docs/architecture/README.md — 84efc65eb35dae3f1fa114f28ef850271e0b039f
  - docs/architecture/REQUIREMENTS_BASELINE.md — ad1a6715f27056b268e3da4edb61e0282d65daeb
  - docs/architecture/API_DATA_RELIABILITY.md — 4a3ae795b48345489f860a9a51268ab699017f56
  - docs/architecture/SECURITY_INFRASTRUCTURE.md — 2ae3eb3639d03374e2f647c7957a960630bcf6d5
- The requirements baseline is explicitly RECONSTRUCTED, not verbatim; API/data/reliability and security/infrastructure are DERIVED / PROPOSED. None is approved and no GAP is closed.
- Added CI workflow .github/workflows/application-tests.yml in commit b6cafa5dcec8759af2dd3ce20d28d306f45a05ab.
- First CI run exposed two stale assertions in tests/test_content_presentation.py. Updated those assertions to match the actual dynamic TOC and locale/lesson/version-scoped readingStorageKey implementation in commit fc1270f57f9ca994bc1fe687379accbe75d813d3.
- Python unit tests passed on commit fc1270f57f9ca994bc1fe687379accbe75d813d3 (18 tests). The push-triggered test run on latest branch head 2ae3eb3639d03374e2f647c7957a960630bcf6d5 also completed successfully. A separate PR-triggered run was still in progress at the last inspection.
- PR #1 remains OPEN and unmerged; current head 2ae3eb3639d03374e2f647c7957a960630bcf6d5, mergeable=true but mergeable_state=unstable while checks continue. PR #2 remains OPEN and dirty/not mergeable, dependent on PR #1.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE. AUDIT-03.5, AUDIT-04–06, and GAP-031–039 remain open pending review, approval, and evidence.


## 2026-12-19 — CI and PR status refresh

- Python unit-test workflow passed on the current mvp/bootstrap head 2ae3eb3639d03374e2f647c7957a960630bcf6d5 in both push-triggered run 50403646108 and PR-triggered run 50403649057. The suite contains 18 tests.
- PR #1 is OPEN, mergeable=true, mergeable_state=clean, head 2ae3eb3639d03374e2f647c7957a960630bcf6d5. It remains unmerged because full functional/API acceptance is not yet complete.
- PR #2 remains OPEN and dirty/not mergeable; it follows PR #1.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; all gaps remain open pending review, approval, and evidence.


## 2026-12-19 — Stage 01 parallel execution checkpoint (current)

**Canonical AMS branch state**
- Branch: mvp/bootstrap
- Current inspected branch HEAD: 6d70386004acda0f8c577a8b7a995abc250086fa.
- main HEAD: 993605185bec7c24b6d2171cc8c728fe655c9cb8.
- PR #1 remains OPEN, head 6d70386004acda0f8c577a8b7a995abc250086fa, GitHub mergeable=true but mergeable_state=unstable while current checks run. Do not merge yet.
- PR #2 remains OPEN, head 90fe2c9dde72f51e975b66c00734c9cd707c4930, mergeable=false / dirty; it follows PR #1.

**Architecture artifacts added to mvp/bootstrap**
- ADR_REGISTRY.md — reconstructed ADR-001–010; reconstructed titles/known decision anchors for ADR-011–027; original source text/status explicitly unverified where unavailable.
- COMPONENT_TRACEABILITY.md — initial FR/NFR/AC → component/layer/decision/evidence matrix.
- AUDIT_03_5_FINAL_TRACEABILITY.md — result BLOCKED / NOT PASSED; no gap closed.
- MODULE_API_CONTRACTS.md — proposed route/resource catalogue and common contract rules for ten modules.
- DATA_OWNERSHIP_MATRIX.md — proposed entity ownership, write authority, consumers, storage class and lifecycle.
- SECURITY_CONTROL_MATRIX.md — target security controls and current MVP implementation gaps.
- INFRASTRUCTURE_PROFILES.md — proposed Light/Standard/Extended resource/service envelopes; not measured or approved.
- ARCHITECTURE_1.0.0_CANDIDATE.md — consolidated candidate version 0.9.0; not approved.
- MVP_ACCEPTANCE_MATRIX.md — evidence-based functional acceptance status.
- tests/smoke_api.py — Docker-backed API/curriculum smoke suite.
- tests/browser_smoke.mjs — Playwright browser interaction suite.
- .github/workflows/application-tests.yml — Python, JS syntax, Compose validation, Docker startup/health, API and browser acceptance.

**Automated verification**
- Run 50404711297 passed all 18 Python tests, JS syntax checks, Docker Compose config validation, Docker build/start, health check, API/curriculum smoke tests and non-destructive cleanup.
- PR-triggered companion run 50404716884 also passed the same steps.
- API smoke test verifies 5 courses / 44 lessons, RU/EN retrieval, A2 ten lessons and dual-track metadata, Stack A/B retrieval, independent progress, Prompt Lab CRUD and 404 handling.
- Expanded Playwright tests exercise A/B/AB/BA UI modes, lesson reader/fullscreen, templates, theme and mobile layout. First attempt failed at the immediate A-mode lesson-count assertion; investigation showed the browser script did not wait for UI rendering. Explicit visibility/list waits were added. Current run 50405321950 / latest HEAD checks were still processing at last inspection; do not claim Playwright passed until completed.
- One earlier CI failure at 50405101108 was caused by the workflow referencing tests/browser_smoke.mjs before that file was committed. A subsequent commit added the file. Another browser run exposed the A-mode timing assertion; fixed by adding waits.

**Architecture audit**
- AUDIT-03.5 report exists and is BLOCKED / NOT PASSED. Original ADR source files are absent from current AMS branch tree; reconstructed FR/NFR/AC and ADR content is explicitly labelled; independent review and approvals remain.
- ADR titles for 011–027 were recovered from prior project continuity. ADR-011 Target Usage Model, ADR-012 Network Access Model, ADR-013 Authentication Model, ADR-014 Data Storage Architecture, ADR-015 Infrastructure Strategy, ADR-016 Local Network Access, ADR-017 AI Model Execution, ADR-018 Managed Data Disclosure, ADR-019 Data Classification, ADR-020 Backup & DR, ADR-021 Secrets Management, ADR-022 Observability, ADR-023 Agent Autonomy, ADR-024 Plugin Architecture, ADR-025 Update & Versioning, ADR-026 Application Architecture, ADR-027 Inter-Module Communication. Full original wording/statuses remain to be verified.
- Five approved architecture package decisions remain the authority; proposals in the new documents are not automatically approved.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE. GAP-031–039 remain OPEN. Stage 02 remains blocked.

**Next**
1. Observe Playwright-enabled CI on the latest head and fix only evidence-backed failures.
2. Complete manual/browser acceptance gaps where automation cannot prove the behavior.
3. Package A–C evidence review; then independent AUDIT-04–06.
4. Re-evaluate PR #1; integrate only after all release gates pass. Rebase/reconcile PR #2 only after PR #1; preserve history.
5. Keep PCS synchronized with exact commits and completed checks.


## 2026-12-19 — Platform stack approval and Academy source correction

A prior-conversation retrieval confirmed the user's explicit approval on 2026-12-16 of Stage 01 Package 3 — Platform Architecture — in the proposed configuration, including React + Next.js + TypeScript. The retrieved user approval contains no ADR identifier. No user approval of Vanilla HTML/CSS/JavaScript or later superseding decision was found.

The 25-page Library document "AI Academy 1.0 — Детальная архитектура и план реализации" is a component Architecture Proposal. It recommends preserving the existing Vanilla stack, but that recommendation is superseded for the target platform by the approved Platform Package 3. The current Vanilla HTML/CSS/JavaScript MVP is a legacy implementation baseline; migration planning belongs to Stage 05 / implementation stages. The rest of the Academy proposal remains a valuable source for M1 architecture.

Added ai-mastery-system:mvp/bootstrap/docs/architecture/AI_ACADEMY_ARCHITECTURE_TRACEABILITY.md and aligned MODULE_API_CONTRACTS.md and DATA_OWNERSHIP_MATRIX.md. The Academy source's requirements include independent UI-language and learning-content-language selection, twelve learning directions, exercises/assessments, skills/recommendations and six AI Mentor modes. The current MVP only implements a subset; independent locale selection remains NOT VERIFIED.

AUDIT-04 finding AUD-04-05 is now LOW / RESOLVED BY APPROVED PACKAGE PRECEDENCE. AUDIT-06 no longer treats the target frontend stack as an unresolved decision. The current Vanilla implementation-to-target React/Next.js/TypeScript migration remains a later delivery gap, not a Stage 01 decision ambiguity.


## 2026-12-19 — Latest repository and CI checkpoint

- Current AMS branch mvp/bootstrap HEAD: 0fc57f805336fc3ad78473becba3d2e23ec02a37.
- Current main HEAD: 77f8d992616d9f8d934f91046b1236eba67becce (new user/org commit "Create static.yml"; preserve it).
- PR #1 is OPEN, head 0fc57f805336fc3ad78473becba3d2e23ec02a37, mergeable=true, mergeable_state=unstable while latest checks run. Do not merge until checks on this head pass and final release gate is reviewed.
- PR #2 is OPEN, head 728acdc9a1fdc17cc2e94201dde00a51a53f50f8, base main at older f3757f6, mergeable=false / dirty. It must be re-evaluated after PR #1 is integrated; do not force-push or rewrite history.
- Successful full API + Playwright push and PR runs on c91bf7eee2bad6dc32faed01cfb180486f91fcd4: 50405643347 and 50405652399. All workflow steps passed, including A/B/AB/BA, reader/fullscreen, TOC, previous/next, reading-position storage, templates, theme and mobile layout.
- The latest documentation changes (Academy source mapping, audits and dashboard) are on 0fc57f8. Push run 50406534333 is in progress and PR run 50406544877 is queued at the time of this checkpoint.
- Relative-link audit after the Academy source addition checked 18 architecture Markdown files; zero broken relative links.
- Found the 25-page Library AI Academy 1.0 Architecture Proposal and mapped it in AI_ACADEMY_ARCHITECTURE_TRACEABILITY.md. Its independent UI/content language requirement is not yet verified in the current MVP; full curriculum/AI Mentor/exercises/assessment are later-stage target capabilities.
- Platform stack is resolved by explicit user approval on 2026-12-16 of Package 3: React + Next.js + TypeScript. The Academy proposal's Vanilla stack recommendation is superseded for target platform architecture. Current Vanilla MVP is a legacy baseline; migration belongs to Stage 05/implementation planning. Exact ADR ID for Package 3 was not in retrieved approval record.
- AUDIT-04 finding AUD-04-05 is LOW / RESOLVED BY APPROVED PACKAGE PRECEDENCE. AUDIT-04/05/06 remain preliminary/blocked for other reasons; Stage 01 remains IN_PROGRESS / NOT COMPLETE; GAP-031–039 remain open; Stage 02 blocked.


## 2026-12-19 — Browser acceptance expanded and current audit scope

- Latest completed Playwright push/PR runs on commit ababdc14ee12404f8ae78bce25ec543ba14357ad both passed:
  - https://github.com/shubinlabs/ai-mastery-system/actions/runs/50406759970
  - https://github.com/shubinlabs/ai-mastery-system/actions/runs/50406766757
- The browser suite now verifies Academy A/B/AB/BA modes; reader panel/fullscreen; TOC; previous/next navigation; local reading-position storage; seven templates; theme; mobile layout; and a rendered callout plus interactive SVG flowchart.
- API smoke tests continue to pass: health, five courses/44 lessons, RU/EN content retrieval, A2 ten lessons and dual-track metadata, Stack A/B retrieval, independent base/advanced progress, Prompt Lab CRUD, 404.
- Latest mvp/bootstrap HEAD is 4cfb2a5295ba86511575f861ffb1c739218f29d5. Latest push run 50406970083 and PR run 50406977601 are pending/in progress at last inspection.
- PR #1 remains open, head 4cfb2a5295ba86511575f861ffb1c739218f29d5, mergeable=true / mergeable_state=unstable while checks run. PR #2 remains open/dirty and based on older main.
- Main HEAD 77f8d992616d9f8d934f91046b1236eba67becce includes the user/org commit "Create static.yml" plus the earlier canonical PCS location update. PR #1 base ref metadata still reports older f3757f6; compare shows current main has two commits not in the PR branch. A normal merge commit (not rebase/squash/force) will preserve both main commits and the feature history if/when release gates pass.
- Academy source mapping, target Platform stack approval and architecture-vs-implementation distinction are documented. Platform Package 3 React + Next.js + TypeScript is explicitly approved; Academy Vanilla stack note is superseded for target platform. Independent UI/content language selection remains not verified in the MVP.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE. AUDIT-03.5 blocked; AUDIT-04/05/06 preliminary/blocked; GAP-031–039 open; Stage 02 blocked.


## 2026-12-19 — MVP restoration and public site integrated

**Canonical repository**
- main HEAD: 99227f8e4b5c5861be698a548a6a4acf8e20cda5.
- mvp/bootstrap was fast-forwarded to the same HEAD; no force push/rebase/history rewrite.
- PR #1 merged with normal merge commit 43b4e18c1fc4af0d3f60761c0735125edf7b1ae6 after all checks passed.
- PR #2 merged with normal merge commit b76c9e08b1921de3440db79fc72782c528afb41a after PR #1.
- Pages deployment workflow succeeded: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50407471338. Intended site URL: https://shubinlabs.github.io/ai-mastery-system/.
- Post-merge main application quality workflow passed on b76c9e08: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50407471335.
- Latest docs-only main/mvp/bootstrap HEAD 99227f8e has fresh application/Pages checks running (application main run 50407801835; application branch run 50407816700; Pages dynamic run 50407815483) at last inspection. Earlier full API/browser gates passed on the release head.
- PR #1 and PR #2 are CLOSED / MERGED. No open PR remains at this checkpoint.

**Current Stage 01**
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; merge of the MVP and public site does not complete architecture acceptance.
- AUDIT-03.5 is PASS WITH LIMITATIONS due original ADR source gaps and independent traceability review.
- AUDIT-04/05/06 remain preliminary/blocked pending final audit dispositions.
- GAP-031–039 remain OPEN pending evidence and required approvals.
- Stage 02 remains blocked until Stage 01 passes and user explicitly accepts it.


## 2026-12-19 — AUDIT-04 passed with open findings

- AUDIT-04_CROSS_DOCUMENT_CONSISTENCY.md now reports PASS WITH OPEN FINDINGS. Cross-document review found no unresolved contradiction across the approved layers/modules, requirements/AC IDs, ADR status labels, API/data ownership, Academy source, Platform stack, local-first deployment and security boundaries.
- Structural evidence: 18 architecture Markdown files; zero broken relative links; all six layers and ten modules present; all FR-001–018, NFR-001–015, AC-01–13 and ADR-001–027 identifiers present; ten module API/data ownership mappings present.
- Historical source gaps remain in AUDIT-03.5; proposal approval and acceptance evidence remain in AUDIT-05/06. These do not invalidate AUDIT-04 consistency pass.
- PR #1 merged at 43b4e18c; PR #2 merged at b76c9e08; Pages deploy passed (50407471338); post-merge main application tests passed on b76c9e08 (50407471335).
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; AUDIT-03.5 blocked, AUDIT-05 preliminary/blocked, AUDIT-06 blocked; GAP-031–039 open; Stage 02 blocked.


## 2026-12-19 — Bidirectional traceability and physical schema evidence

- Added COMPONENT_REQUIREMENT_TRACEABILITY.md: reverse mapping from all six layers, ten modules, cross-cutting services, stores and interfaces to FR/NFR/AC evidence. Forward and reverse matrices are linked.
- Updated AUDIT-03.5 to recognize both traceability directions. GAP-031 is draft-complete but remains OPEN pending independent row-by-row review and source/decision provenance disposition.
- DATA_OWNERSHIP_MATRIX.md now includes verified physical SQLAlchemy tables from app/models.py/database.py: prompts, academy_courses, academy_lessons, academy_lesson_progress, academy_lesson_translations, academy_lesson_variants, academy_lesson_variant_progress; exact FK, uniqueness and cascade behavior recorded. Single-user/no user_id limitations and multi-user migration needs explicit.
- Relative-link audit after these additions: 19 architecture Markdown files, zero broken relative links.
- AUDIT-04 remains PASS WITH OPEN FINDINGS; AUDIT-03.5 remains BLOCKED; AUDIT-05 partial/preliminary; AUDIT-06 blocked. GAP-031–039 remain open pending approvals/evidence.
- PR #1 and PR #2 are merged; Pages deploy and post-merge main app tests passed.
- Current AMS main HEAD: d41a91074b663300a48acdf5ceef79438236004d. Working mvp/bootstrap HEAD: 1583abf41023f16db9b00237bf9ad25c27844d86 (behind main by the latest docs-only commits; no divergent commits).
- Latest main docs-only application CI run 50408342700 was queued at last inspection; earlier main docs-only runs 50408200991 and 50408219090 passed. Several intermediate runs were still in progress. Use the latest-head run as authoritative; no code changes are pending.


## 2026-12-19 — Final session checkpoint

- Canonical AMS main HEAD: 8633fa1cf1b8632180a38bcf18e1005c88cbd307.
- Working branch mvp/bootstrap fast-forwarded to the same HEAD 8633fa1cf1b8632180a38bcf18e1005c88cbd307. No rebase, force push or history rewrite.
- PR #1 merged normally (43b4e18c1fc4af0d3f60761c0735125edf7b1ae6); PR #2 merged normally (b76c9e08b1921de3440db79fc72782c528afb41a). Both closed/merged.
- GitHub Pages deployment succeeded (50407471338); post-merge main application tests passed (50407471335).
- Full API + Playwright push/PR gates passed on 44d492c and ababdc1. Browser coverage includes A/B/AB/BA, reader/fullscreen, TOC/navigation, progress storage, templates, theme, mobile, callout and SVG flowchart.
- AUDIT-04 PASS WITH OPEN FINDINGS; 19 architecture Markdown files have zero broken relative links. Forward and reverse traceability matrices exist. Physical SQLAlchemy MVP schema and constraints are documented.
- AUDIT-03.5 remains BLOCKED / NOT PASSED; AUDIT-05 remains preliminary/partial; AUDIT-06 remains BLOCKED. GAP-031–039 remain OPEN pending review/approval/evidence. Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains blocked.
- Latest docs-only CI run on d41a9107 was still in progress at last inspection; latest head 8633fa1 is a docs/status-only update and its CI run may be queued. Earlier code and post-merge application gates passed. No further code changes are pending.

## CI status refresh — 2026-12-19

- Main and mvp/bootstrap are synchronized at 8633fa1cf1b8632180a38bcf18e1005c88cbd307; no open PRs.
- The previous latest-docs CI run on d41a9107 completed SUCCESS: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50408342700.
- Current HEAD 8633fa1c has main push run 50408548350 in progress, mvp/bootstrap push run 50408569597 in progress, and dynamic Pages check 50408567720 queued. These are documentation/status-only updates; code/API/browser release gates already passed on the tested release head.



## 2026-12-19 — Stage 01 acceptance package added

- Canonical AMS now includes docs/architecture/STAGE_01_ACCEPTANCE_PACKAGE.md, a single review packet consolidating requirements/ADR provenance, API/data/reliability, security/infrastructure, Platform Package 3, Academy source scope and final acceptance gates.
- Status: DRAFT — NOT APPROVED. It is not an acceptance record and does not close any gap.
- The package is linked from the architecture index and Stage 01 dashboard. User review can be bundled into one decision point, with individual edits retained.
- The last fully verified cross-document link audit covered 19 architecture Markdown files with zero broken relative links. The newly added acceptance package links only to existing architecture artifacts; a fresh full inventory check was not completed after that addition.


## Latest branch synchronization — 2026-12-19

- AMS main and mvp/bootstrap are now synchronized at a8b89c629e8a6c51d83f8fdf9f36caa20a0035ab after adding the Stage 01 acceptance package and index links. The update was a fast-forward; no history rewrite.
- Latest main docs-only runs 50408744899 and 50408740318 were in progress at last inspection; mvp/bootstrap push run for the same head may be queued. Earlier main/branch runs on 8633fa1 passed.
- Acceptance package is present and linked; it remains DRAFT / NOT APPROVED.


## CI completion refresh — 2026-12-19

- Latest main CI on acceptance-package HEAD a8b89c629e8a6c51d83f8fdf9f36caa20a0035ab completed SUCCESS: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50408744899.
- mvp/bootstrap is synchronized at the same HEAD; branch-triggered runs 50408894491 and 50408895345 were still in progress at last inspection. Main is green on current HEAD.
- No open PRs. PR #1 and #2 remain merged. Stage 01 remains IN_PROGRESS / NOT COMPLETE; the acceptance package is draft-only.


## 2026-12-19 — Stage 01 acceptance package A–E approved by user

**Supersedes the stale repository/PR/runtime statements earlier in this reconstructed register.** Canonical AMS repository is https://github.com/shubinlabs/ai-mastery-system. PR #1 and PR #2 are merged; Pages deployment and post-merge application checks passed. Current decision and audit state are recorded in the AMS canonical artifacts.

- User explicitly approved the complete recommended Stage 01 Acceptance Package sections A–E, including every caveat, provenance label, implementation boundary and deferred detail.
- Canonical decision record: `docs/architecture/STAGE_01_USER_DECISION_2026-12-19.md`.
- Acceptance package status: USER APPROVED — ARCHITECTURE PACKAGE DISPOSITIONS; NOT final Stage 01 acceptance.
- FR-001–FR-018, NFR-001–NFR-015 and AC-01–AC-13 accepted as reconstructed baselines, not verbatim originals. ADR-001–010 accepted as reconstructed records. ADR-011–027 accepted only to the extent of recovered titles/anchors; unknown historical text/status remains UNKNOWN.
- Approved directions: ten-module API boundaries and contract-first REST/OpenAPI/Pydantic; one authoritative writer per data domain; provider-neutral storage and job/event reliability principles; target identity/RBAC/workload identity/sandbox/allowlist/human approval/audit; secrets lifecycle principles; Light/Standard/Extended as planning profiles only; local-first localhost-only deployment constraints; React + Next.js + TypeScript target stack; AI Academy 1.0 as M1 reference with full capability implementation deferred.
- GAP-032: CLOSED BY EXPLICIT USER-APPROVED RECONSTRUCTION DISPOSITION. Original wording remains unavailable and must not be represented as verbatim.
- GAP-031: CLOSED BY INDEPENDENT REVIEW — structural coverage and three semantic mapping corrections verified.
- GAP-033–039: PARTIAL / OPEN — architecture directions approved, but detailed schemas, adapters, queue semantics, sandbox and secret-manager specifics, resource sizing and verification evidence remain.
- AUDIT-03.5: PASS WITH LIMITATIONS — provenance disposition accepted; forward/reverse traceability independently reviewed. Detailed AC evidence remains in AUDIT-05/06.
- AUDIT-04: PASS WITH OPEN FINDINGS.
- AUDIT-05: PRELIMINARY / BLOCKED / NOT PASSED; proposal approval does not turn partial evidence into PASS.
- AUDIT-06: BLOCKED / NOT PASSED.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE. Stage 02 remains BLOCKED.
- No Stage 01 final acceptance has been given. A separate explicit user decision is required after all gates pass.


## 2026-12-19 — Independent traceability review

- Structural comparison confirms all 18 FR, 15 NFR and 13 AC identifiers appear in the baseline and both forward/reverse matrices; reverse matrix includes 6 layers, 10 modules, 9 cross-cutting components and 6 data-store/interface rows.
- Independent review found three semantic issues: PostgreSQL reverse mapping omits module-owned relational requirements; API Gateway mapping is inconsistent with the REST/OpenAPI interface mapping; Identity & Access mapping under-represents agent/connector requirements.
- Canonical review: ai-mastery-system:main/docs/architecture/TRACEABILITY_INDEPENDENT_REVIEW_2026-12-19.md.
- GAP-031 is CLOSED after correction and independent re-review. GAP-032 remains CLOSED BY APPROVED DISPOSITION. GAP-033–039 remain PARTIAL / OPEN.
- AUDIT-03.5 remains BLOCKED / NOT PASSED; Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 BLOCKED.


## 2026-12-19 — Latest canonical AMS head and CI checkpoint

- AMS main and mvp/bootstrap synchronized at 2c7957c2f63cbe1e02eef4a746e18bbbc3d8186a by fast-forward only; no history rewrite.
- Latest Application tests workflow for the preceding architecture-review commit 2153f3d8982e2eda2ed3038654b32f83e8d60489 was still in progress at last check (run 50411886704): Python tests, JS syntax and Compose config validation passed; Docker build/start in progress; API and browser smoke steps pending. A branch-triggered run was queued. The latest dashboard records this checkpoint; refresh the CI status before claiming full green on the newest head.
- Independent traceability review is recorded; GAP-031 remains open with three semantic mapping findings. GAP-032 is closed by approved reconstruction disposition; GAP-033–039 partial/open.
- AUDIT-03.5 blocked, AUDIT-04 pass with open findings, AUDIT-05 preliminary/blocked, AUDIT-06 blocked. Stage 01 incomplete; Stage 02 blocked.


## Latest superseding audit state — 2026-12-19

- GAP-031 CLOSED BY INDEPENDENT REVIEW after correcting/rechecking the three reverse-mapping findings. GAP-032 CLOSED BY USER-APPROVED RECONSTRUCTION DISPOSITION. GAP-033–039 PARTIAL / OPEN.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS; AUDIT-05 PRELIMINARY / BLOCKED / NOT PASSED; AUDIT-06 BLOCKED / NOT PASSED.
- This is not final Stage 01 acceptance. Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED.


## Latest canonical sync and CI — 2026-12-19

- AMS main = mvp/bootstrap at  de46215a9cde363c1c70a2b592abd880ca336cf3; verified identical after fast-forward-only synchronization.
- Latest Application tests run for this head: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50412541204 — IN_PROGRESS at last check. Python unit tests, JS syntax and Compose config passed; Playwright installation/build/API/browser steps not yet complete.
- GAP-031 CLOSED BY INDEPENDENT REVIEW; GAP-032 CLOSED BY APPROVED RECONSTRUCTION DISPOSITION; GAP-033–039 PARTIAL / OPEN.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS; AUDIT-05 PRELIMINARY / BLOCKED; AUDIT-06 BLOCKED / NOT PASSED.
- Stage 01 IN_PROGRESS / NOT COMPLETE; Stage 02 BLOCKED pending all gates and separate final user acceptance.


## 2026-12-19 — Package A closed

- AMS Issue #3 (Package A — source requirements and traceability) was closed after explicit user-approved provenance disposition, independent traceability correction/re-review, GAP-031/032 closure and AUDIT-03.5 PASS WITH LIMITATIONS: https://github.com/shubinlabs/ai-mastery-system/issues/3.
- Package A is COMPLETE WITH LIMITATIONS; original ADR source text/status remains UNKNOWN where unavailable and must not be fabricated.
- AMS main and mvp/bootstrap synchronized at ba0063122f43ad15315b1ea3815b604aef4e98cc. Latest Application tests run 50412688756 was QUEUED at last check.
- Packages B/C remain partial/open; Package D remains gated. AUDIT-04 pass with open findings; AUDIT-05 preliminary/blocked; AUDIT-06 blocked. Stage 01 remains incomplete; Stage 02 blocked.


## 2026-12-19 — Package B/C detailed architecture specification checkpoint

AMS canonical working branch mvp/bootstrap now contains PACKAGE_BC_DETAILED_SPECIFICATIONS.md (commit 302f50b7e38936ced9138902d6043b578c611532, followed by audit/dashboard documentation updates). It elaborates the already user-approved A–E dispositions; it does not select unapproved vendors or claim future runtime implementation.

- GAP-033–039 now have detailed architecture-level specifications and explicit implementation/operational gates. Do not silently close these implementation gates or claim runtime readiness.
- AC-03–AC-12 are provisionally PASS WITH LIMITATIONS at architecture-specification level. AC-13 remains pending final integrated gates and separate user acceptance.
- AUDIT-05 evidence review is complete, but the integrated audit is still pending; AUDIT-06 remains not passed.
- CI run 50412705311 completed SUCCESS on the detailed-spec commit; all Python, JS, Compose, Playwright install, Docker build/start, health, API/curriculum and browser interaction steps passed. Latest subsequent docs-only commits require their own run observation.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED. No final Stage 01 acceptance has been given.


## 2026-12-19 — Homepage service navigation (AMS PR #8)

- Implemented full-card, keyboard-accessible navigation for the two currently available homepage services: AI Academy → Academy view; Prompt Lab → Prompt Lab view.
- Planned modules remain informational and non-clickable because their service views are not implemented.
- Added Playwright browser smoke coverage for both homepage entry points.
- Canonical code change: https://github.com/shubinlabs/ai-mastery-system/pull/8; branch `fix/homepage-service-navigation`; head `2395535834471b403ec8ff569bd22cee47f90999`.
- PR is OPEN and mergeable into `mvp/bootstrap`; not merged. The Application tests workflow currently triggers PR checks only for `main`, so no PR workflow run was created for this correct implementation-branch target. Merge/push to `mvp/bootstrap` should trigger the branch push workflow; verify Python, JS, Compose, Docker/API and Playwright gates after merge.
- Status: AWAITING ACCEPTANCE / MERGE. Do not mark the change released or runtime-verified yet.


## 2026-12-19 — PR #8 merged; post-merge CI in progress

- User authorized merge of AMS PR #8 into `mvp/bootstrap`; GitHub confirmed successful merge.
- Merge commit: `41d041237fca11fe0fbe9c36026a9820b5b3de9c`. PR: https://github.com/shubinlabs/ai-mastery-system/pull/8.
- Read-back from `mvp/bootstrap` confirms homepage service-card renderer and delegated click handler are present.
- Application tests run 50414425151: Python unit tests PASS; browser JavaScript syntax PASS; Docker Compose configuration PASS. Playwright browser installation was still IN_PROGRESS at checkpoint; Docker build/start, health, API and browser smoke tests pending.
- Pages workflow run 50414425203: build/upload job SUCCESS; deploy job QUEUED at checkpoint.
- CI links: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50414425151 and https://github.com/shubinlabs/ai-mastery-system/actions/runs/50414425203.
- Status: MERGED / PARTIAL VERIFICATION. Do not mark fully verified or deployed until both workflows complete and final states are read back.


## 2026-12-19 — PR #8 verification refresh

- PR #8 merged into `mvp/bootstrap` at `41d041237fca11fe0fbe9c36026a9820b5b3de9c`; merged state and target-branch content independently read back.
- Application tests run 50414425151: Python unit tests PASS; browser JavaScript syntax PASS; Docker Compose config PASS; Playwright browser installation PASS. Docker build/start remains IN_PROGRESS; health, API smoke and Playwright interaction tests have not started. Latest observed run state: IN_PROGRESS, no conclusion; do not report complete CI.
- Pages workflow run 50414425203: build, artifact upload and deploy job all SUCCESS. This confirms Pages deployment workflow succeeded for the merge commit.
- Evidence links: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50414425151 ; https://github.com/shubinlabs/ai-mastery-system/actions/runs/50414425203.
- Change status: MERGED; Pages deployment PASS; application CI PARTIAL / BLOCKED AT DOCKER BUILD-START STEP (still reported in progress at last refresh). No browser runtime result is claimed.


## 2026-12-19 — Package B/C architecture complete; PR #8 merged

- Package B issue #4 CLOSED with architecture limitations recorded: detailed module API/data ownership/storage/job-event specifications are complete; operation-level schemas, adapter/worker runtime and tests remain delivery gates.
- Package C issue #5 CLOSED with architecture limitations recorded: agent security/secrets/infrastructure/operations baseline complete; sandbox/secret-manager runtime, measured resource profiles and restore drill remain delivery gates.
- GAP-033–039 have explicit architecture-level specifications and deferred implementation gates. Do not claim those runtime capabilities are delivered.
- AUDIT-04 PASS WITH OPEN FINDINGS; 23 architecture Markdown files checked, zero broken relative links. Platform Package 3 precedence resolved.
- AUDIT-05: AC-01 PASS; AC-02–AC-12 PASS WITH LIMITATIONS at architecture-specification level; AC-13 pending final integrated gates.
- AUDIT-06 remains PRELIMINARY / NOT PASSED pending current-head application CI, final PCS reconciliation and final review.
- PR #8 merged into mvp/bootstrap at 41d041237fca11fe0fbe9c36026a9820b5b3de9c; homepage service-card navigation changes and Playwright assertions are included. Application test run 50414425151 is still in progress: Python/JS/Compose passed; Playwright install passed; Docker build/start in progress; API/browser tests pending. Pages run 50414425203 build/upload passed; deploy pending.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED; separate explicit final user acceptance is still required.


## 2026-12-19 — Stage 01 GAP-031–039 architecture dispositions completed

Canonical AMS evidence: ai-mastery-system:mvp/bootstrap/docs/architecture/GAP_DISPOSITION_REGISTER.md.

All nine gaps now have evidence-backed Stage 01 architecture dispositions:
- GAP-031 closed by independent forward/reverse traceability review.
- GAP-032 closed by explicit user-approved reconstruction/provenance disposition.
- GAP-033–039 closed at architecture-specification scope by the detailed API/data/storage/jobs/security/secrets/infrastructure specifications. Per-operation schemas, target physical schema, adapters/workers, sandbox/secret-manager runtime, host measurements and restore drill remain explicitly deferred delivery/operational gates.

AMS Issues #4 and #5 are CLOSED with limitations; Issue #6 remains OPEN for integrated AUDIT-05/06. This does not claim future runtime services are implemented.
AUDIT-04 PASS WITH OPEN FINDINGS; 23 Markdown links were checked before adding the gap register (refresh link audit to include the new artifact).
AUDIT-05 evidence review complete; AC-13 awaits final integrated audit. AUDIT-06 pending current-head CI and final review.
PR #8 merged at 41d041237fca11fe0fbe9c36026a9820b5b3de9c; fix commit 9d76a5419543192b4fa4820e52aff4f08952e392 removes a Playwright selector ambiguity. Run 50414617166 is in progress. Pages deploy run 50414425203 succeeded.
Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED until all audits pass and the user separately accepts Stage 01.


## 2026-12-19 — Final architecture evidence checkpoint before main synchronization

- AMS working branch includes GAP_DISPOSITION_REGISTER.md and final audit updates; all 24 architecture Markdown files have been checked for relative links with zero broken targets.
- GAP-031–039 are CLOSED AT STAGE 01 ARCHITECTURE SCOPE. GAP-033–039 retain explicit runtime/operational follow-ups; no future service is claimed as delivered.
- Package B Issue #4 and Package C Issue #5 are CLOSED WITH LIMITATIONS. Package D Issue #6 remains OPEN for final acceptance record and Stage 01 gate governance.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS; AUDIT-05 PASS WITH LIMITATIONS; AUDIT-06 PASS WITH LIMITATIONS.
- Application tests on code commit 9d76a5419543192b4fa4820e52aff4f08952e392 passed in run 50414617166, including Python, JS syntax, Compose, Playwright installation, Docker build/start, health, API and browser interaction smoke. Pages deploy run 50414425203 SUCCESS.
- Later documentation-only head f804e0adb64e68346b064dd4662ad13838454c50 has its own CI run 50414859842 in progress at checkpoint; the full app suite on the exact code tree is already green.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE until the user separately accepts it. Stage 02 remains BLOCKED.


## 2026-12-19 — Final integrated Stage 01 audit and canonical sync

- AMS main and mvp/bootstrap are synchronized at cef7bc88a04bc3042fb410619ddadc9a2b5677f6 by fast-forward only; read-back of both refs confirmed identical.
- All Stage 01 architecture gaps GAP-031–039 are closed at architecture scope per GAP_DISPOSITION_REGISTER.md. GAP-033–039 implementation/operational follow-ups remain mandatory before activating the corresponding capabilities.
- Packages A/B/C/D/E issues #3–#7 are CLOSED with their documented limitations. No open PRs remain.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS (24 Markdown files, zero broken relative links); AUDIT-05 PASS WITH LIMITATIONS; AUDIT-06 PASS WITH LIMITATIONS.
- AC-01 PASS; AC-02–AC-12 PASS WITH LIMITATIONS; AC-13 remains PENDING explicit user acceptance. This is the separate Stage 01 completion gate.
- Application tests run 50414859842 passed all configured steps on commit f804e0a; subsequent changes through cef7 are documentation-only, with code unchanged. Homepage navigation re-test 50414617166 passed after selector fix; Pages deployment 50414425203 passed.
- Docs-only workflow run 50415350679 on cef7 was still in progress at last check; full application suite already passed on the unchanged code tree.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED until the user separately accepts Stage 01.


## 2026-12-19 — Static AI Academy publication PR #9

- Opened AMS PR #9: https://github.com/shubinlabs/ai-mastery-system/pull/9, branch `feat/static-academy-github-pages`, targeting `mvp/bootstrap`; latest observed head `92828806a66d66aaaf0dd530b07308e6374fdbad`. PR is OPEN and GitHub reports mergeable=true; no merge authorization has been given.
- Confirmed the Academy content already exists in the application source: five courses and 44 foundation lessons, with EN/RU translations and advanced lesson variants. A2 Prompt Engineering contains ten authored Stack A lessons and ten separately authored Stack B variants; the existing UI offers A/B/AB/BA sequencing.
- Identified the publication gap: GitHub Pages previously copied only `app/static/`, while the Academy UI called the FastAPI `/api/v1` endpoints. Pages has no FastAPI service, so course and lesson requests could not resolve.
- PR #9 adds `scripts/export_academy_static.py`, which seeds a temporary SQLite database using the canonical application seed functions and serializes course/lesson data through the existing API route functions. Pages build now generates `academy-data.json` and enables a static Academy adapter.
- Static web progress is stored in browser localStorage; local Docker continues to use FastAPI/PostgreSQL. Prompt Lab remains local-only in the static Pages build. Relative paths for reader assets are corrected.
- Added exporter unit coverage and a Playwright static-Pages smoke test; expanded application CI to build and test the static artifact and to accept PRs targeting `mvp/bootstrap`.
- Verification state: repository read-back confirms the intended code and workflow changes. No CI result for PR #9 has been observed yet; exporter and browser tests are pending execution by GitHub Actions after the change reaches a push-triggered run on `mvp/bootstrap`. A local clone/test attempt could not run because the execution environment could not resolve github.com.
- Next: obtain user approval to merge PR #9, then verify the full application CI and Pages deployment, inspect the published Academy, and update/read back PCS with terminal evidence. Do not report the web publication as complete before Pages deployment succeeds.


## 2026-12-19 — Latest canonical-head CI completion

- Application tests run 50415350679 completed SUCCESS on exact canonical AMS commit cef7bc88a04bc3042fb410619ddadc9a2b5677f6. All steps passed: Python unit tests, JS syntax, Docker Compose config, Playwright Chromium install, Docker build/start, app/DB health, API/curriculum smoke, browser interaction smoke and non-destructive cleanup.
- GitHub Pages deployment run 50414425203 SUCCESS.
- main and mvp/bootstrap remain identical at cef7bc88a04bc3042fb410619ddadc9a2b5677f6.
- AMS Issues #3–#7 are CLOSED; no open PRs remain.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS; AUDIT-05 PASS WITH LIMITATIONS; AUDIT-06 PASS WITH LIMITATIONS.
- GAP-031–039 closed at Stage 01 architecture scope; implementation/operational follow-ups remain explicit.
- AC-01 PASS; AC-02–AC-12 PASS WITH LIMITATIONS; AC-13 PENDING explicit user acceptance. Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED.

## 2026-12-19 — AI Academy published to GitHub Pages (PR #9 merged)

- User explicitly authorized merge. PR #9 was merged into `mvp/bootstrap` at merge commit `e28598489f49b5d9665f83877a0e2834a80878da`: https://github.com/shubinlabs/ai-mastery-system/pull/9.
- Post-merge workflow review exposed two issues before publication: a duplicate Pages workflow competed for the same concurrency group, and the exporter did not add the repository root to Python's import path. The canonical `.github/workflows/static.yml` was updated to build the static Academy bundle; duplicate `.github/workflows/deploy-pages.yml` was removed. The exporter now inserts the repository root into `sys.path`; application CI now installs `requirements.txt` before Python unit tests.
- Follow-up commits on `mvp/bootstrap`: `6cadd722d393f91e8af18e46875914d4616db73a` (canonical Pages workflow), `eb2dd83278161f6e77dc9e18e5074d9a4ebc2971` (remove duplicate workflow), `7391b2c3346e4fc09d3d98cd3d8de9dbc8a3c12c` (install test dependencies), `6f8aeb062eb46ea10bd7296333232266a337c314` (fix exporter import path). Latest branch head read back: `6f8aeb062eb46ea10bd7296333232266a337c314`. `main` remains unchanged at `cef7bc88a04bc3042fb410619ddadc9a2b5677f6`; no fast-forward to main was requested.
- Full Application tests run `50417136063` completed SUCCESS on latest head, including Python unit tests, JS syntax, Compose validation, Playwright installation, Docker build/start, app health, API/curriculum smoke, browser interaction smoke, static Pages artifact build, and static Academy Playwright smoke (five courses, A/B/AB tracks, lesson reader, EN/RU, assets, local progress persistence). https://github.com/shubinlabs/ai-mastery-system/actions/runs/50417136063.
- GitHub Pages deployment run `50417135964` completed SUCCESS on the same latest head; build/export, artifact upload and deploy all succeeded. Deployment URL from the GitHub Actions environment: https://shubinlabs.github.io/ai-mastery-system/. https://github.com/shubinlabs/ai-mastery-system/actions/runs/50417135964.
- Direct external HTTP inspection from this execution environment was unavailable (DNS resolution failure / web fetch inaccessible). Therefore live-site browser verification is not claimed from this session; the equivalent built artifact was verified by the passing Playwright static Pages smoke in CI, and GitHub reports the Pages deployment SUCCESS.
- Static Pages behavior: Academy content is bundled as JSON and served without FastAPI; web progress is browser-local (localStorage), not cross-device sync. Prompt Lab remains local-only. Local Docker continues to use FastAPI/PostgreSQL.
- This task's publication is DONE. Overall Stage 01 remains IN_PROGRESS / NOT COMPLETE pending separate explicit user acceptance; Stage 02 remains BLOCKED.


## 2026-12-19 — AMS Stage 01 final acceptance recorded

- User explicitly and finally accepted AMS Stage 01 — Architecture 1.0.0, including all documented limitations, reconstructed-provenance caveats, and deferred implementation/operational gates.
- AC-13: ACCEPTED. AMS canonical acceptance records are on `main` at commit `3d81778b9cceea4418a14b6bedf9546020ab11e0`: `STAGE_01_STATUS.md`, `AUDIT_05_ACCEPTANCE_CRITERIA.md`, `STAGE_01_USER_DECISION_2026-12-19.md` and `STAGE_01_ACCEPTANCE_PACKAGE.md`.
- All four GitHub records were fetched/read back after writes. Stage 01 is COMPLETE at architecture scope only; deferred runtime/operational gates remain mandatory and are not waived.
- Stage 02 remains BLOCKED pending separate explicit user authorization. Current MVP remains single-user/local-first/localhost-only; no external/LAN/cloud exposure, multi-user onboarding or agent execution is authorized.
- AMS `main` is at `3d81778b9cceea4418a14b6bedf9546020ab11e0`; `mvp/bootstrap` remains at `6f8aeb062eb46ea10bd7296333232266a337c314`. They were not synchronized in this action because doing so would bring the separate PR #9 branch work into `main`.
- PR #9 was already merged into `mvp/bootstrap` at `e28598489f49b5d9665f83877a0e2834a80878da` when checked. This acceptance action did not merge PR #9 or alter its state.


## 2026-12-19 — Final acceptance read-back checkpoint

- AMS canonical `main` final acceptance documentation and read-back checkpoint: `37816da4577cab8b39ec7151e255f8719d962db2`.
- AC-13 ACCEPTED; Stage 01 COMPLETE at architecture scope; Stage 02 BLOCKED pending separate authorization.
- All six PCS acceptance records were written and individually read back. Deferred implementation/operational gates remain mandatory and unwaived.
- AMS `mvp/bootstrap` remains `6f8aeb062eb46ea10bd7296333232266a337c314`; branch not synchronized into `main`. PR #9 was already merged into `mvp/bootstrap` before this acceptance task; no merge was performed by this task.


## 2026-12-19 — Canonical acceptance package final consistency pass

- AMS `main` acceptance documentation is finalized and read back at `d967056bb1f4fe0952b4240fae0f04634e1b43be`.
- Historical pending-status statements in the acceptance package were explicitly marked superseded; current state is AC-13 ACCEPTED and Stage 01 COMPLETE at architecture scope.
- All limitations, provenance caveats and deferred implementation/operational gates remain. Stage 02 remains BLOCKED pending separate authorization.


## 2026-12-19 — Dashboard status final reconciliation

- AMS `main` Stage 01 dashboard and acceptance package final commit: `36c2cf18201d699352afeeda48ca8c7389c4ba60`.
- Dashboard header and AC-13 row now consistently show COMPLETE / ACCEPTED; no active pending-acceptance state remains.
- Stage 01 is COMPLETE at architecture scope; Stage 02 remains BLOCKED pending separate explicit authorization. Deferred gates remain mandatory and unwaived.

## 2026-12-19 — AI Academy Continue learning navigation improvement

- Implemented in AMS PR #10: https://github.com/shubinlabs/ai-mastery-system/pull/10.
- Clicking `Continue learning` now smoothly scrolls to the selected course's module content after the lesson list and current lesson are ready. Existing selection of the first incomplete lesson (or first lesson) is preserved. Background course refreshes do not trigger unsolicited scrolling.
- Added a Playwright assertion in `tests/static_academy_smoke.mjs` verifying that the module content enters the viewport after clicking `Continue learning`.
- Branch: `fix/academy-continue-learning-scroll`; latest head `e461d73c5a66089622a4a996923300a1ff791b1e`; base `mvp/bootstrap` at `6f8aeb062eb46ea10bd7296333232266a337c314`.
- Application CI run `50418037524` is pending/in progress at this checkpoint. PR is open and unmerged; no Pages deployment has been initiated. Await user acceptance before merge.


## 2026-12-19 — PR #10 merged; post-merge verification in progress

- PR #10 (`Scroll Continue learning to course module content`) was merged into `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/10.
- Merge commit / current expected branch head: `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`. PR #10 is CLOSED / MERGED.
- Pre-merge Application CI run `50418037524` completed SUCCESS on exact PR head `e461d73c5a66089622a4a996923300a1ff791b1e`; this includes the static Academy Playwright regression assertion for scrolling the module content into view.
- Post-merge Application CI run `50418684459` and Pages deployment run `50418684472` were started on the merge commit; both were IN_PROGRESS at this update. Do not claim post-merge verification or deployment success until their conclusions are SUCCESS.
- Published target: https://shubinlabs.github.io/ai-mastery-system/. Direct live browser verification remains pending; distinguish CI's built-artifact Playwright check from a human browser visit to the deployed site.
- `main` remains intentionally unchanged. Stage 01 acceptance state is unchanged (COMPLETE at architecture scope); Stage 02 remains BLOCKED pending separate authorization.


## 2026-12-19 — PR #10 Pages deployment verification checkpoint

- GitHub Pages deployment run `50418684472` completed SUCCESS on exact merge commit `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`; both build/upload and deploy jobs passed. https://github.com/shubinlabs/ai-mastery-system/actions/runs/50418684472.
- Published URL: https://shubinlabs.github.io/ai-mastery-system/.
- Direct external inspection of the published URL was unavailable in this environment (web fetch returned inaccessible/internal error). Do not claim a direct human-browser check of the live site.
- The static Academy Playwright regression test passed in pre-merge Application CI run `50418037524` on PR head `e461d73c5a66089622a4a996923300a1ff791b1e`; this is the exact content tree merged by PR #10. It verifies that clicking `Continue learning` brings `#academy-detail` into the viewport after the lesson list is ready.
- Post-merge Application CI run `50418684459` remains IN_PROGRESS at this checkpoint. Python tests, JS syntax, Compose validation and Playwright browser installation passed; Docker build/start and subsequent API/browser/static artifact gates had not completed at last poll. Do not mark the post-merge application gate complete until its final conclusion is SUCCESS.
- PCS read-back was performed for PROJECT_STATE, CHAT_HANDOFF, CHANGELOG and ARTIFACTS after the merge checkpoint; the records include PR #10, merge commit and both workflow IDs.
- Stage 01 remains COMPLETE at architecture scope (previous explicit user acceptance); Stage 02 remains BLOCKED pending separate authorization. `main` was not changed.


## 2026-12-19 — AI Academy article reader improvements (PR #11)

- Opened PR #11 against AMS `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/11.
- Branch: `fix/academy-reader-progress-navigation`; head `8841bec25fb74fa94ed07df4fd7de11127d61e2f`; base head `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`.
- Reader progress indicator is explicitly normal-flow (`position:relative`, not fixed/sticky) and has its own margin/track, so it cannot overlay article text. Progress is calculated against the page scroll in embedded mode and the modal scroll container in fullscreen; position storage keys are separated by mode.
- Article body typography increased to 18.5px desktop / 17px mobile with increased line-height.
- Localized `Next lesson` / `Следующий урок` buttons appear before and after the article in both embedded and fullscreen reader. They are disabled at the final lesson; fullscreen retains previous-lesson navigation.
- `tests/static_academy_smoke.mjs` now checks progress/article non-overlap, minimum 18px desktop typography, and next-lesson navigation from both ends and in fullscreen.
- Application CI run `50419458911` started for PR #11 and was IN_PROGRESS at this checkpoint. Do not claim tests passed until the run concludes successfully.
- PR #11 is OPEN and unmerged; no Pages deployment has been triggered by this PR. Do not merge or publish without explicit user approval.
- AMS `main` remains unchanged. `mvp/bootstrap` remains the target. Stage 01 acceptance remains COMPLETE at architecture scope; Stage 02 remains BLOCKED pending separate authorization.


## 2026-12-19 — AI Academy reader PR #11 corrective checkpoint

- PR #11 remains OPEN / unmerged: https://github.com/shubinlabs/ai-mastery-system/pull/11. Target `mvp/bootstrap`; branch `fix/academy-reader-progress-navigation`.
- Latest branch head: `6052135a977dfeff263269c5d52c5c7fc5a984e6` (base `mvp/bootstrap` = `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`).
- Root cause of the progress overlay was identified in the shared stylesheet `app/static/content-presentation.css`: `.lesson-reading-progress` was `position:sticky` with elevated z-index. It is now a 4px normal-flow progress track; no sticky/fixed positioning, so it no longer sits over scrolling article text.
- Reader progress now tracks the actual scroll container: the desktop side panel and fullscreen modal scroll their own containers; mobile side panel uses page scrolling because its overflow is visible. Embedded and fullscreen reading positions are saved separately.
- Article body font is 18.5px desktop and 17px mobile in both embedded and fullscreen readers, with line-height 1.95 / 1.9 respectively.
- Localized next-lesson controls appear above and below the article in both reader modes; final-lesson controls are disabled. Fullscreen previous-lesson navigation remains.
- Regression coverage updated in `tests/static_academy_smoke.mjs` and `tests/test_content_presentation.py` for non-overlap, typography, navigation and non-sticky CSS.
- Earlier CI attempts failed on stale unit-test expectations (old navigation signature / sticky progress contract and a generated-class assertion); those test expectations were corrected on latest head. Application CI run `50419743972` is IN PROGRESS for latest head at this checkpoint. A separate run `50419705066` was still running on previous head `148e55fcc2a28105b105582b287fd6e158b3411b`; do not use it as final verification.
- No merge or deployment without explicit user approval. AMS `main` unchanged; Stage 01 remains COMPLETE at architecture scope; Stage 02 remains BLOCKED pending separate authorization.


## 2026-12-19 — PR #11 CI correction checkpoint

- PR #11 remains OPEN / UNMERGED, targeting `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/11.
- Latest PR head: `c928c22d4a5a657b5befb8b464c9e62605dd0f19`; commit updates `tests/browser_smoke.mjs` to use the reader's actual accessible labels `Next lesson` and `Previous lesson` instead of obsolete `Next article` / `Previous article`.
- Previous latest-head run `50419743972` FAILED only at browser interaction smoke because it waited for the obsolete `Next article` label; Python unit tests, JS syntax, Compose validation, Playwright install, Docker health and API smoke passed. Static Pages artifact/browser steps were skipped after the failure.
- Corrected-head Application CI run `50420126536` (run #239) is IN PROGRESS. Python tests, JS syntax, Compose validation and Playwright installation have passed; Docker build/start is in progress. Do not merge until the complete workflow, including browser interaction and static Academy browser smoke, concludes SUCCESS.
- User explicitly authorized merge into `mvp/bootstrap` only after successful CI. No merge or Pages deployment has yet occurred. `main` unchanged. Stage 01 remains COMPLETE at architecture scope; Stage 02 remains BLOCKED pending separate authorization.


## 2026-12-19 — PR #11 browser test selector refinement

- Corrected-head run `50420126536` (head `c928c22d...`) FAILED at browser interaction smoke after resolving the old label mismatch: the `Next lesson` selector matched four buttons because embedded and fullscreen reader controls coexist in the DOM. All earlier checks passed, including Python unit tests, JS syntax, Compose, Playwright install, Docker build/start/health and API smoke. Static Pages browser steps were skipped.
- Scoped both Next and Previous lesson clicks to `#lesson-modal` and its first matching control. New commit/head: `59b0a9d99fef879e0a5eddf391705d1b305c2955`.
- Corrected-head Application CI run `50420320035` (run #240) is QUEUED. Merge remains prohibited until full SUCCESS, including app browser and static Academy browser smoke.
- PR #11 OPEN / UNMERGED; user authorized merge into `mvp/bootstrap` only after successful CI. No deployment yet. `main` unchanged; Stage 01 COMPLETE at architecture scope; Stage 02 BLOCKED pending separate authorization.


## 2026-12-19 — PR #11 merged; post-merge verification in progress

- Stage 01 is COMPLETE. This record does not reopen Stage 01 review or acceptance.
- Current chat/task scope: concrete fixes to AI Academy and related AMS components only; do not restart roadmap or stage planning unless the user asks.
- PR #11 (https://github.com/shubinlabs/ai-mastery-system/pull/11) was merged into mvp/bootstrap after PR-head Application CI run #240 succeeded on 59b0a9d99fef879e0a5eddf391705d1b305c2955.
- Merge commit: b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5; GitHub read-back confirms PR closed, merged=true, merged_at 2026-12-19T00:51:10Z, base mvp/bootstrap.
- Post-merge Application Tests run #241: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103218 — IN PROGRESS at this checkpoint. Python unit tests, JS syntax and Docker Compose validation succeeded; Playwright browser installation was running. Later Docker/API/browser/static Pages smoke steps had not yet been evidenced as complete.
- Post-merge Pages workflow run #7: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103267 — build job SUCCESS (Pages configuration, Academy data export and artifact upload); deploy job QUEUED at this checkpoint. Do not label deployment complete until deploy job succeeds.
- Published URL: https://shubinlabs.github.io/ai-mastery-system/. Direct live-page fetch from the current environment was inaccessible; no manual live-reader verification is claimed.
- PR #11 changes: progress indicator returned to normal document flow; page/modal scroll tracking and saved positions separated; article typography 18.5px desktop / 17px mobile; localized top/bottom Next lesson controls in embedded and fullscreen reader; regression coverage expanded for overlap, typography and navigation.


## 2026-12-19 — PR #11 Pages deployment result

- Correction/update to the preceding checkpoint: GitHub Pages workflow run #7 completed SUCCESS on merge commit b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5. Both build and deploy jobs are confirmed SUCCESS.
- Deployment run: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103267. Published site: https://shubinlabs.github.io/ai-mastery-system/.
- Post-merge Application CI run #241 remains IN PROGRESS. Python unit tests, JS syntax, Compose validation and Playwright installation passed; Docker build/start is now in progress. Health/API/browser/static Academy smoke are not yet confirmed.
- Direct live URL fetch remains unavailable from this environment; deployment success is confirmed, but direct live-browser reader verification is not.


## 2026-12-19 — Post-merge reader verification results

- Application CI run #241 on merge commit b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5: all substantive verification steps completed SUCCESS, including Python unit tests, JS syntax, Compose validation, Playwright install, Docker build/start, app health, API/curriculum smoke, application browser interaction smoke, static Pages artifact build, local Pages preview startup and static Academy browser smoke. Cleanup steps completed. At latest read, the workflow remained IN_PROGRESS only in post-job Node/Python/checkout cleanup; do not label the overall run SUCCESS until GitHub reports completed/success.
- Run: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103218.
- GitHub Pages deployment run #7 completed SUCCESS (build and deploy jobs): https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103267.
- The corrected reader's browser regression suite passed in the CI local Pages preview. This is automated browser evidence; direct live-site browser verification remains unavailable because the external URL fetch is inaccessible from this environment.


## 2026-12-19 — Application CI final result

- Final update: post-merge Application Tests run #241 completed SUCCESS on merge commit b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5. All configured checks passed, including Python unit tests, JS syntax, Compose, Docker build/start, app health, API/curriculum smoke, browser interaction smoke and static Academy Playwright smoke. Run: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103218.
- Together with Pages workflow #7 SUCCESS (build and deploy), PR #11 is merged, deployed and automated reader checks passed. Direct live browser access remains unavailable from this environment.


## 2026-12-19 — AI Academy lesson reader panel height (PR #12)

- Requested UI adjustment: increase the inline right-hand lesson reader panel height by 1.5x.
- Implemented in `app/static/content-presentation.css`: `.lesson-panel-reader` now uses `max-height: calc((100vh - 230px) * 1.5)`. Mobile behavior remains unchanged.
- Added a Playwright assertion in `tests/static_academy_smoke.mjs` to verify the computed max-height against the 1.5x viewport-based calculation.
- PR #12 is OPEN / UNMERGED, targeting `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/12. Head commit: `0362cbf4d40081bcb8435fc5c251c365e13c655a`.
- Application Tests run #242 is IN PROGRESS at checkpoint: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50423773555. Dependency installation completed; final unit/browser/static Academy results are not yet confirmed.
- No merge or Pages deployment has been performed for PR #12. `main` and Stage 01 status are unchanged. Await CI completion and user acceptance before merge/deployment.


## 2026-12-19 — PR #12 merged and Pages deployment confirmed

- PR #12 successfully merged into `mvp/bootstrap` after the exact PR-head CI run #242 completed SUCCESS. PR: https://github.com/shubinlabs/ai-mastery-system/pull/12.
- Merge commit: `f32947f0e1c9bc93a5ca0f79971f06f4d526fce7`; GitHub confirms PR state CLOSED / merged=true.
- The change increases the inline right-hand AI Academy lesson reader max-height by 50% using `calc((100vh - 230px) * 1.5)`; mobile override unchanged.
- PR-head CI #242 SUCCESS, including the new static Academy Playwright assertion for the 1.5x panel height: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50423773555.
- Post-merge Pages deployment workflow #8 completed SUCCESS; build and deploy jobs succeeded on merge commit: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50424156532. Published URL: https://shubinlabs.github.io/ai-mastery-system/.
- Post-merge Application Tests run #243 was still IN PROGRESS at this checkpoint; unit tests, JS syntax, Compose and Playwright setup passed, Docker build/start was in progress. Do not claim the post-merge run complete until its final conclusion is confirmed: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50424156574.
- Direct live URL/browser fetch is inaccessible from this environment. Reader behavior has automated Playwright verification against the static Pages artifact in pre-merge CI #242; no manual live-site browser check is claimed.
- `main` and Stage 01 status unchanged. No roadmap/stage work performed.


## 2026-12-19 — Corrective PR #13: actual AI Academy reader height

- Follow-up diagnosis found PR #12 changed only `max-height`, not the rendered panel height; the earlier Playwright assertion checked the CSS ceiling rather than the actual geometry. This did not guarantee a visible 1.5x panel.
- Corrected implementation is in PR #13: https://github.com/shubinlabs/ai-mastery-system/pull/13. Branch `fix/academy-reader-panel-actual-height` → `mvp/bootstrap`; head `b89c981be134e5df5c767b142554863718df4722`.
- `app/static/content-presentation.css` now sets desktop `.lesson-panel-reader` actual `height: calc((100vh - 230px) * 1.5)` and `max-height:none`; narrow mobile rule resets `height:auto` to preserve natural document flow.
- `tests/static_academy_smoke.mjs` now asserts both `getBoundingClientRect().height` and computed `height` against the expected 1.5x value and reports rendered/computed/expected pixels on failure.
- PR #13 CI Application tests run #244 is IN PROGRESS: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50425844140. Python tests, JS syntax, Docker Compose validation passed; Playwright browser installation was in progress at last check. Await full suite result.
- PR #13 is OPEN / UNMERGED. No merge or Pages deployment. `main` and Stage 01 remain unchanged; scope limited to the requested reader-height correction.


## 2026-12-19 — PR #13 CI completed successfully

- Corrective AI Academy reader-height PR #13 remains OPEN / UNMERGED as requested: https://github.com/shubinlabs/ai-mastery-system/pull/13. Head `b89c981be134e5df5c767b142554863718df4722`, base `mvp/bootstrap`.
- Application Tests run #244 completed SUCCESS on that exact head: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50425844140.
- All 18 job steps succeeded, including Python unit tests, JS syntax, Docker Compose validation, application startup/health, API/curriculum smoke, browser interaction smoke, static Pages artifact build/preview, and `Run static Academy browser smoke tests` (Playwright). The latter verifies rendered bounding-box height and computed height against the 1.5x expected value.
- No merge or Pages deployment performed. `main` unchanged. Await user acceptance/explicit merge authorization; no manual live-site check claimed.

## 2026-12-19 — AI Academy unified curriculum (PR #14)

- User authorized combining the content from the separate learning stacks without repeated information across all AI Academy modules/courses.
- Implemented on AMS branch `feat/unified-academy-curriculum`, based on `mvp/bootstrap`; latest head: `3a44596d9afa571a6bb0c47b03954d93ca049caf`.
- Draft PR #14: https://github.com/shubinlabs/ai-mastery-system/pull/14 — OPEN / DRAFT / UNMERGED; GitHub reports mergeable=true. Base: `mvp/bootstrap`.
- The learner-facing Academy now has one integrated lesson per topic across five bilingual courses / 44 lessons. A2 Prompt Engineering's ten lessons combine practical base material with distinct conceptual enrichment, labs, deliverables and mastery criteria; repeated boilerplate mistakes/knowledge checks and duplicate diagrams are excluded. Generic auto-generated advanced practice boilerplate was removed from the other courses; their authored bilingual lesson additions remain.
- Removed learner-facing A/B, AB/BA and foundation/advanced selectors. API and static Pages export now use one `unified` lesson version (static payload schema v2). Course/lesson IDs remain unchanged. Existing completion from either legacy version is recognized and unified; progress updates synchronize legacy advanced completion. Static browser progress and reading-position keys migrate/read legacy values.
- Updated README, content-experience documentation, API/static export, and Python/Playwright regression tests.
- Latest-head Application Tests run #247 completed SUCCESS on exact head `3a44596d9afa571a6bb0c47b03954d93ca049caf`: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50427840116. All 18 steps passed: Python unit tests, JS syntax, Docker Compose, Playwright install, Docker build/start, app health, API/curriculum smoke, browser interaction smoke, static Pages artifact/export, local Pages preview, static Academy Playwright smoke and cleanup.
- An earlier run #246 failed only because the browser smoke still expected the removed A/B controls; that test was corrected in the next commit and run #247 passed on the corrected head.
- PR #13 (reader actual-height correction) remains OPEN / UNMERGED and unchanged. No PR was merged and no Pages deployment was triggered for PR #14. No change to `main`.
- Stage 01 remains COMPLETE at architecture scope; this is an AI Academy content/UI slice only and does not reopen Stage 01, change the roadmap, or authorize a later stage.
- **Current status: AWAITING USER ACCEPTANCE / MERGE AUTHORIZATION.**

### Merge confirmation — 2026-12-19

- User explicitly authorized merge of PR #14 into `mvp/bootstrap`.
- PR #14 was marked ready for review and merged successfully using a merge commit.
- Merge commit: `e235da6f59781a23876ac2ee7a75472365808e4b`.
- Verified GitHub PR state: CLOSED / MERGED; merged_at `2026-12-19T02:02:04Z`.
- Verified `mvp/bootstrap` now points to the merge commit. The branch README contains the unified curriculum description.
- Pre-merge CI run #247 passed all 18 steps on the exact PR head. No additional push-triggered workflow run was returned for the merge commit at verification time; do not describe post-merge CI as having run.
- PR #13 remains OPEN / UNMERGED, unchanged, based on `mvp/bootstrap`; no merge or deployment of PR #13.
- No Pages deployment was triggered as part of PR #14 merge.
- **PR #14 status: DONE / MERGED.**



## 2026-12-19 — AI Academy lesson reader height reduced by 20% (PR #15)

- User requested reducing the lesson-content reader panel height by 20%.
- Implemented on branch `fix/academy-reader-panel-height-20-percent`, based on the current `mvp/bootstrap` head `e235da6f59781a23876ac2ee7a75472365808e4b`.
- Desktop reader height is now explicitly `calc((100vh - 230px) * 1.2)`, replacing the previous 1.5x max-height target. This is 20% lower than 1.5x and sets actual rendered height rather than only a ceiling.
- Mobile reader explicitly resets to `height:auto`, preserving natural content flow.
- Updated `tests/static_academy_smoke.mjs` to assert both `getBoundingClientRect().height` and computed CSS height against the 1.2x target (1px tolerance).
- PR #15: https://github.com/shubinlabs/ai-mastery-system/pull/15; OPEN / DRAFT / UNMERGED. Latest head `c44d5ee2abadcbf95cdb742c1c883a3c7f7a51ad`.
- Application Tests run #250 targets the latest PR head and was QUEUED at the last check: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50430166669. Earlier run #249 targeted the intermediate head and is not the final validation.
- No merge or Pages deployment performed. Await CI completion and user acceptance.
- PR #13 remains OPEN / UNMERGED; do not merge either PR or deploy without explicit user authorization.


### Merge confirmation — PR #15 (2026-12-19)

- User explicitly requested immediate merge. PR #15 was marked ready for review and merged into `mvp/bootstrap`.
- Merge commit: `8ea3088812fae9c0cf3ea53bbaa0b947f0e7c16a`; GitHub confirms PR CLOSED / MERGED and `mvp/bootstrap` points to the same SHA.
- Implemented product change: desktop lesson reader uses actual height `calc((100vh - 230px) * 1.2)` (20% below the former 1.5x target); mobile explicitly retains `height:auto`.
- Playwright regression assertion checks rendered bounding-box and computed height against the 1.2x target.
- CI caution: PR-head run #250 was still IN PROGRESS at merge time (Python tests, JS syntax and Compose validation had passed; later browser/application checks had not completed). Post-merge push runs #251 (Application Tests) and #10 (Pages workflow) were queued at verification. Do not claim CI or deployment success until those runs complete.
- PR #13 remains separate and OPEN / UNMERGED. No claim that its distinct changes were included.


## AI Academy content quality audit — PR #16 (2026-12-19)

- Reviewed the complete 44-lesson bilingual AI Academy corpus across five courses for factual reliability, coverage/depth, pedagogy, English/Russian parity, and currency of named product examples.
- Expanded the nine original starter lessons in English; removed retired A2 Track A labels from all ten lessons; corrected the localized A2 course description to the single integrated sequence.
- Strengthened prompt-injection and RAG security guidance: prompt wording is not a security boundary; enforce permissions, tool restrictions, output validation, and human approval in the application. Clarified RAG retrieval limitations and added authoritative OWASP/NIST/Google/Transformer references.
- Added product-currency caveats and clarified the A2 capstone score threshold is course-specific.
- Review register: https://github.com/shubinlabs/ai-mastery-system/blob/mvp/bootstrap/docs/academy/CONTENT_QUALITY_REVIEW.md
- PR #16 merged to `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/16
- Merge commit: `fc3e00eefde753cb1fd5670e3253b444ad701fbd`.
- PR CI run #253 SUCCESS (Python unit tests, JS syntax, Compose, app/API/browser/static Academy smoke tests): https://github.com/shubinlabs/ai-mastery-system/actions/runs/50431255066
- Post-merge Application Tests run #256 SUCCESS: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50431426728
- GitHub Pages deploy run #11 SUCCESS; published URL reported by deployment: https://shubinlabs.github.io/ai-mastery-system/ (run https://github.com/shubinlabs/ai-mastery-system/actions/runs/50431426657).


## 2026-12-19 — AI definition correction in the first Foundations lesson (AMS PR #17)

| Artifact | Status | Evidence / notes |
|---|---|---|
| English first-lesson definition | MERGED | `ai-mastery-system:app/main.py`; defines AI as a computer-science field focused on methods for systems performing tasks involving intelligent information processing. |
| Russian first-lesson definition | MERGED | `ai-mastery-system:app/academy_content.py`; aligned with English and includes recognition, interpretation, prediction, reasoning, planning and decision-making. |
| Methodological clarification | MERGED | Explicitly allows predefined rules, learned models, other computational methods and combinations; does not imply every AI system must learn or imitate human cognition. |
| PR #17 | MERGED | https://github.com/shubinlabs/ai-mastery-system/pull/17 |
| Merge commit | VERIFIED | `1fc505a7ba3340b75a92807709cce9c92aa83fb1` on `mvp/bootstrap`. |
| Post-merge Application Tests | IN PROGRESS at update | https://github.com/shubinlabs/ai-mastery-system/actions/runs/50432156841 |
| GitHub Pages deployment | QUEUED at update | https://github.com/shubinlabs/ai-mastery-system/actions/runs/50432156907 |
