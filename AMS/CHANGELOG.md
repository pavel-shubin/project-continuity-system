# AMS — Changelog

## 2026-12-17 — Initial PCS register creation
- Created initial project continuity registers from confirmed prior context.
- Marked reconstructed or incomplete information explicitly.
- No project stage or artifact was declared complete by this initialization.

## 2026-12-18 — A2 Prompt Engineering added to AI Academy (feature branch)
- Added ten bilingual lessons for Prompt Engineering.
- Authored independent practical Stack A and deep Stack B lesson content.
- Added A/B/AB/BA mode selection with AB as the recommended sequence.
- Integrated A2 into the existing Academy course catalogue and lesson-version progress flow without a database schema migration.
- Added structural unit tests for lesson count, localization, track completeness, and acceptance sections.
- Recorded that the current MVP represents A2 as a dedicated course entry because a separate LearningModule entity is not yet implemented.
- Static content checks passed. Automated tests and local runtime verification remain pending.
- Feature branch: shubinlabs/ai-mastery-system:mvp/bootstrap; latest commit at this checkpoint: 3fa0a024c07a063c8bc1932a1e32ffaf8d3feaa7.

## 2026-12-19 — AMS repository moved to shubinlabs
- Confirmed the canonical AMS repository is https://github.com/shubinlabs/ai-mastery-system (public; default branch main).
- Updated AMS continuity references from pavel-shubin/ai-mastery-system to shubinlabs/ai-mastery-system.
- Verified that PR #1 (Restore the complete AMS MVP history on main) remains open and targets main from mvp/bootstrap.
- Verified that the current main tree contains only README.md; the MVP implementation has not yet been merged into main.
- This is a repository-location update only; it does not change the approved architecture, stage order, or deployment constraints.

## 2026-12-19 — AMS repository and MVP branch review
- Updated the AMS main README and the mvp/bootstrap README to point to shubinlabs/project-continuity-system.
- Inspected PR #1 and confirmed the latest branch head is 3eec778bdbbba2a62f3e85bd8c0ce8e408784bbd; PR remains open and unmerged.
- Confirmed main currently contains only README.md; application files and tests remain on mvp/bootstrap.
- Confirmed the observed GitHub Actions checks are Pages/Jekyll build and deployment, not application unit tests. Python unit tests and local Docker/runtime verification remain pending.
- No merge, database operation, or change to the approved architecture/stage order was performed.

## 2026-12-19 — Local synchronization and MVP acceptance package prepared
- Inspected the user's local Mac output: clean working tree, mvp/bootstrap at a7dae05, correct origin, fetch completed, 83 commits behind, and no local-only commits.
- Independently compared the local commit with GitHub's mvp/bootstrap: strict fast-forward confirmed (83 ahead, 0 behind; identical merge base).
- Prepared the safe local synchronization step: git pull --ff-only origin mvp/bootstrap. No reset, rebase, merge commit, force push, or change to main.
- Reconfirmed PR #1 remains open/unmerged; defer merge until app tests and runtime acceptance are complete.
- Test execution and local runtime verification were pending at this checkpoint; no acceptance claim made.

## 2026-12-19 — Parallel execution packages and browser smoke test
- User confirmed the Docker-launched application opens and works in the browser; recorded as a basic browser smoke test only.
- Inspected canonical AMS and PCS repository trees. PCS currently contains continuity registers under AMS/ but no individual ADR/original architecture source files. The inspected AMS feature-branch tree contains README.md, docs/CONTENT_EXPERIENCE.md, and test files, but no canonical architecture specification package.
- Created five large GitHub execution packages in shubinlabs/ai-mastery-system: #3 source requirements/traceability; #4 API/data/storage/reliability; #5 agent security/secrets/infrastructure; #6 integrated consistency and final audits (depends on #3–#5); #7 automated tests, functional acceptance, and ordered PR integration.
- Inspected PR state: PR #1 is open and mergeable/clean; PR #2 is open and currently dirty/not mergeable, and explicitly depends on PR #1.
- GitHub Pages workflow checks at feature-branch HEAD passed, but they are not application unit tests. Python unittest execution remains unverified.
- No architecture gap was closed, no PR was merged, and Stage 01 remains IN_PROGRESS / NOT COMPLETE.


## 2026-12-19 — Parallel Stage 01 execution and first CI gate

- Created large parallel execution issues #3–#7 in the canonical AMS repository, with Package D explicitly gated on Packages A–C and the MVP quality/release workstream independent.
- Confirmed from prior project context that the user had explicitly authorized reconstruction of missing FR/NFR, AC-01–AC-13, and ADR-001–ADR-010 from approved architecture decisions, with clear labels and historical fidelity.
- Added docs/architecture/README.md, REQUIREMENTS_BASELINE.md, API_DATA_RELIABILITY.md, and SECURITY_INFRASTRUCTURE.md to mvp/bootstrap. The requirements/acceptance baseline is RECONSTRUCTED; API/data/reliability and security/infrastructure artifacts are DERIVED / PROPOSED. None is approved and no gap is closed.
- Added .github/workflows/application-tests.yml. Initial test execution ran 18 tests and exposed two stale assertions expecting old static reader identifiers/functions. Updated tests to assert the actual dynamic TOC and locale/lesson/version-scoped readingStorageKey behavior.
- Python unittest suite passed on the updated test commit and again on the latest branch head via push-triggered CI. A separate PR-triggered run remained in progress at the last inspection.
- User confirmed browser app works; recorded only as basic smoke evidence.
- PR #1 remains open/unmerged and PR #2 remains dirty/not mergeable pending PR #1. No merge or Stage 01 acceptance was performed.


## 2026-12-19 — CI gate completed successfully

- Confirmed both push-triggered and PR-triggered application test workflows passed all 18 unit tests on mvp/bootstrap HEAD 2ae3eb3639d03374e2f647c7957a960630bcf6d5.
- PR #1 now reports mergeable_state=clean but remains open and unmerged pending full functional/API acceptance.
- PR #2 remains open and dirty/not mergeable, dependent on PR #1.
- No Stage 01 gap was closed and no architecture approval was inferred from CI success.


## 2026-12-19 — Architecture traceability and expanded quality gate

- Recovered ADR-011–ADR-027 titles and known decision anchors from prior project continuity. Original ADR files/text/statuses remain unverified and are explicitly labelled.
- Added ADR_REGISTRY.md, COMPONENT_TRACEABILITY.md and AUDIT_03_5_FINAL_TRACEABILITY.md. AUDIT-03.5 result is BLOCKED / NOT PASSED; no gap closed.
- Added MODULE_API_CONTRACTS.md and DATA_OWNERSHIP_MATRIX.md for detailed GAP-033/034 coverage.
- Added SECURITY_CONTROL_MATRIX.md and INFRASTRUCTURE_PROFILES.md for GAP-037–039. Security controls absent from MVP and proposed resource envelopes are explicitly identified.
- Added ARCHITECTURE_1.0.0_CANDIDATE.md (0.9.0-candidate), consolidating the architecture without claiming final approval.
- Added tests/smoke_api.py and expanded application-tests.yml to run Docker-backed API acceptance. CI push run 50404711297 and PR run 50404716884 passed all steps.
- Added Playwright browser acceptance tests. Initial browser run found an asynchronous UI timing issue in the test assertion, not yet confirmed as an application defect; explicit waits were added. Latest browser-enabled runs are still pending.
- Added MVP_ACCEPTANCE_MATRIX.md to distinguish CI evidence, user-confirmed smoke testing, and unverified UI behavior.
- PR #1 remains open/unmerged pending the expanded browser gate and final functional review. PR #2 remains dirty/not mergeable until PR #1 integration and re-evaluation.



## 2026-12-19 — Academy source recovery and Platform decision precedence

- Found and read the user's 25-page Library document "AI Academy 1.0 — Детальная архитектура и план реализации" (version 1.0.0, Architecture Proposal).
- Added AI_ACADEMY_ARCHITECTURE_TRACEABILITY.md; aligned M1 API and data ownership contracts with Academy's detailed API groups and entity model.
- Confirmed via prior conversation retrieval that the user explicitly approved Platform Architecture Package 3 on 2026-12-16, including React + Next.js + TypeScript. No ADR ID was present. No later Vanilla approval/superseding decision was found.
- The Academy proposal's Vanilla stack note is superseded for the target platform. Current Vanilla MVP is a legacy implementation baseline; migration planning belongs to Stage 05/implementation.
- Updated AUDIT-04/06 and candidate architecture; platform stack ambiguity is resolved. Independent UI/content language selection remains unverified in MVP.


## 2026-12-19 — Academy source integration and final-gate preparation

- Located the 25-page Library AI Academy 1.0 Architecture Proposal and mapped its hierarchy, bilingual independent language settings, AI Mentor modes, data entities, API families, security and acceptance criteria in AI_ACADEMY_ARCHITECTURE_TRACEABILITY.md.
- Updated M1 API contracts and data ownership to reflect the Academy source.
- Confirmed prior user approval of Platform Architecture Package 3 on 2026-12-16: React + Next.js + TypeScript. The Academy proposal's Vanilla recommendation is superseded for target platform architecture; the current Vanilla MVP is a legacy baseline for later migration.
- Added preliminary AUDIT-04/05/06 reports and a single Stage 01 execution dashboard.
- Expanded link audit to 18 architecture Markdown files; zero broken relative links.
- API + Playwright push/PR runs passed on c91bf7e; latest documentation-only head checks on 0fc57f8 pending.
- PR #1 remains open/unmerged pending latest-head checks; PR #2 remains dirty and dependent on PR #1.


## 2026-12-19 — Full browser smoke gate expanded and passed

- Added Playwright coverage for real callout and interactive SVG diagram rendering through AMSContent.
- Confirmed both push and PR browser gates passed on ababdc14 (50406759970 and 50406766757).
- API, Docker Compose, Python and JS checks also passed in those runs.
- Updated MVP acceptance matrix and Stage 01 dashboard. Independent UI/content locale selection, full content corpus, full reload-and-restore, and WCAG 2.2 AA remain open.
- Latest docs-only head 4cfb2a5 checks still pending at last inspection. PR #1 remains open; PR #2 remains dirty.



## 2026-12-19 — MVP and public site integrated

- PR #1 merged normally into main at 43b4e18c1fc4af0d3f60761c0735125edf7b1ae6 after all application, API, browser and Pages checks passed.
- PR #2 merged normally into main at b76c9e08b1921de3440db79fc72782c528afb41a, adding the bilingual public website and Pages deployment workflow.
- GitHub Pages deployment succeeded (run 50407471338); post-merge main application test workflow passed (run 50407471335).
- mvp/bootstrap was fast-forwarded to main at 99227f8e; no history rewrite or force push.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; merge integration is complete but architecture audits/gaps and explicit user acceptance remain open.


## 2026-12-19 — AUDIT-04 passed

- Completed cross-document consistency review and upgraded AUDIT-04 to PASS WITH OPEN FINDINGS.
- Verified 18 architecture Markdown files with zero broken relative links; all approved layers/modules and FR/NFR/AC/ADR identifiers are present; ten module API and data ownership mappings are represented.
- Historical source provenance, proposal approval and acceptance gaps remain open under AUDIT-03.5, AUDIT-05 and AUDIT-06.
- PR #1 and PR #2 merged; GitHub Pages deploy and post-merge main application CI passed.



## 2026-12-19 — Reverse traceability and physical data model verified

- Added COMPONENT_REQUIREMENT_TRACEABILITY.md, complementing the forward requirement-to-component matrix.
- Updated DATA_OWNERSHIP_MATRIX.md with the physical MVP SQLAlchemy schema and key constraints, including single-user progress semantics.
- Updated AUDIT-03.5 and the Stage 01 dashboard. GAP-031 remains open pending independent review/provenance.
- Link audit covers 19 architecture Markdown files with zero broken relative links. AUDIT-04 remains PASS WITH OPEN FINDINGS.
- PR #1 and PR #2 remain merged; Pages deploy and post-merge app CI passed.



## 2026-12-19 — Session close checkpoint

- PR #1 and PR #2 merged; Pages deployment and post-merge app CI passed.
- main and mvp/bootstrap synchronized at 8633fa1cf1b8632180a38bcf18e1005c88cbd307.
- AUDIT-04 PASS WITH OPEN FINDINGS; reverse traceability and physical MVP schema documentation added.
- Stage 01 remains incomplete pending AUDIT-03.5/05/06, gap review/approval and explicit user acceptance.


## 2026-12-19 — Consolidated Stage 01 acceptance packet

- Added STAGE_01_ACCEPTANCE_PACKAGE.md and linked it from the architecture index/dashboard.
- The packet consolidates all remaining human review/approval items; it is explicitly DRAFT / NOT APPROVED and does not close any gap.

## 2026-12-19 — Stage 01 acceptance package A–E approved

- User explicitly approved all recommended dispositions in Stage 01 Acceptance Package sections A–E, with all caveats, provenance labels, implementation boundaries and deferred technical details retained.
- Added canonical decision record: `docs/architecture/STAGE_01_USER_DECISION_2026-12-19.md`.
- Updated the acceptance package, Stage 01 dashboard, AUDIT-03.5, AUDIT-05 and AUDIT-06 with the approval and its limits.
- GAP-032 is closed by explicit approval to use reconstructed requirements/acceptance baselines without claiming verbatim historical fidelity.
- GAP-031 remains open for independent row-by-row traceability review. GAP-033–039 are partial/open because detailed schemas, adapters, policies, resource sizing and verification evidence remain.
- AUDIT-03.5 remains blocked; AUDIT-04 remains pass with open findings; AUDIT-05 remains preliminary/blocked; AUDIT-06 remains blocked/not passed.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED. No final Stage 01 acceptance has been given.


## 2026-12-19 — Independent traceability review

- Compared the reconstructed requirements baseline with forward and reverse matrices. All 18 FR, 15 NFR and 13 AC identifiers appear in both directions; reverse matrix contains all 6 layers, 10 modules, 9 cross-cutting components and 6 data-store/interface rows.
- Recorded three semantic findings in TRACEABILITY_INDEPENDENT_REVIEW_2026-12-19.md: incomplete PostgreSQL reverse mapping; API Gateway vs REST/OpenAPI mapping inconsistency; Identity & Access reverse mapping under-represents agent/connector requirements.
- GAP-031 remains OPEN pending corrections and re-review. GAP-032 remains CLOSED BY APPROVED DISPOSITION. GAP-033–039 remain PARTIAL / OPEN.
- AUDIT-03.5 remains BLOCKED / NOT PASSED; Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 BLOCKED.


## 2026-12-19 — GAP-031 closed; AUDIT-03.5 passed with limitations

- Corrected reverse PostgreSQL, API Gateway and Identity & Access mappings after independent review.
- Re-ran structural coverage: 18 FR, 15 NFR and 13 AC IDs in baseline/forward/reverse matrices; 6 layer, 10 module, 9 cross-cutting and 6 store/interface rows.
- GAP-031 CLOSED BY INDEPENDENT REVIEW. GAP-032 CLOSED BY USER-APPROVED RECONSTRUCTION DISPOSITION.
- AUDIT-03.5 upgraded to PASS WITH LIMITATIONS. AUDIT-04 remains PASS WITH OPEN FINDINGS; AUDIT-05 remains PRELIMINARY / BLOCKED; AUDIT-06 remains BLOCKED / NOT PASSED.
- GAP-033–039 remain PARTIAL / OPEN. Stage 01 IN_PROGRESS / NOT COMPLETE; Stage 02 BLOCKED.


## 2026-12-19 — Traceability audit disposition and branch sync

- Corrected the three independent traceability findings and closed GAP-031; GAP-032 remains closed by approved reconstruction provenance disposition.
- AUDIT-03.5 is PASS WITH LIMITATIONS. AUDIT-04 remains PASS WITH OPEN FINDINGS; AUDIT-05 preliminary/blocked; AUDIT-06 blocked/not passed.
- AMS main and mvp/bootstrap fast-forward synchronized at de46215a9cde363c1c70a2b592abd880ca336cf3. Latest CI 50412541204 in progress; Python/JS/Compose configuration steps passed, later Docker/API/browser steps pending.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 blocked pending all gates and separate user acceptance.


## 2026-12-19 — Package A issue closed

- Closed AMS Issue #3 after user-approved provenance disposition, independent traceability review, closure of GAP-031/032 and AUDIT-03.5 PASS WITH LIMITATIONS.
- Package A is complete with historical source limitations explicitly retained. No original ADR text/status is invented.
- main and mvp/bootstrap synchronized at ba0063122f43ad15315b1ea3815b604aef4e98cc; latest CI run 50412688756 queued at last check.
- Stage 01 remains incomplete; Packages B/C and AUDIT-05/06 remain open; Stage 02 blocked.


## 2026-12-19 — Homepage service cards made navigable (PR pending)

- Implemented clickable, keyboard-accessible homepage cards for the two available services: AI Academy and Prompt Lab; each opens its existing application view.
- Planned modules remain informational until their destinations exist.
- Added Playwright browser smoke assertions for both entry points.
- Submitted as AMS PR #8 to `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/8. Awaiting merge and post-merge CI; no runtime verification claimed.


## 2026-12-19 — Package B/C detailed architecture specification

- Added AMS PACKAGE_BC_DETAILED_SPECIFICATIONS.md to mvp/bootstrap, elaborating the approved API/data/reliability and security/infrastructure directions.
- Specified API envelope/error/version/idempotency/concurrency; data ownership/classification/migration; storage access/integrity/lifecycle/failure; job/event retry/dead-letter/outbox/inbox/recovery; agent identity/sandbox/allowlist/approval/audit; secrets custody/delivery/rotation/revocation/redaction; infrastructure profiles and backup/restore procedure.
- Updated AUDIT-05 to criterion-level AC-03–AC-12 PASS WITH LIMITATIONS, with AC-13 pending; report remains preliminary pending integrated review.
- Updated Stage 01 dashboard and acceptance package; final Stage 01 acceptance remains outstanding.
- Updated PCS Project State, Handoff, Open Issues, Artifacts and Requirements Traceability.
- CI run 50412705311 passed all steps on the detailed-spec commit. Later documentation-only commits require latest-head CI refresh.


## 2026-12-19 — Homepage service navigation merged

- User authorized and PR #8 merged into `mvp/bootstrap` at `41d041237fca11fe0fbe9c36026a9820b5b3de9c`.
- Read-back confirms the homepage cards for AI Academy and Prompt Lab route to their existing views; Playwright coverage added.
- Post-merge CI checkpoint: Python unit tests, JS syntax and Compose validation passed; Playwright installation and subsequent application/browser checks were still running. Pages build/upload passed; deploy queued.
- Full verification and deployment status pending final workflow completion.


## 2026-12-19 — PR #8 merged and Pages deployment completed

- PR #8 merged to `mvp/bootstrap` at `41d041237fca11fe0fbe9c36026a9820b5b3de9c`; target-branch code read-back confirmed the service-card navigation.
- Pages workflow 50414425203 completed successfully, including deployment.
- Application workflow 50414425151: Python tests, JS syntax, Compose config and Playwright installation passed; Docker build/start remained in progress at last refresh. API/browser runtime gates remain unverified.


## 2026-12-19 — Package B/C closed with limitations; PR #8 merged

- Closed AMS Issue #4 (Package B) and Issue #5 (Package C) after detailed architecture specification and integrated cross-document review. Runtime and operational implementation gates remain explicitly deferred.
- GAP-033–039 now have evidence-backed architecture dispositions; do not claim future runtime capabilities as delivered.
- AUDIT-04 refreshed to 23 architecture Markdown files with zero broken relative links and resolved Platform Package 3 stack precedence.
- AUDIT-05 records AC-01 PASS, AC-02–AC-12 PASS WITH LIMITATIONS, AC-13 pending final integrated gates.
- AUDIT-06 remains preliminary pending current-head CI and final review.
- PR #8 merged into mvp/bootstrap at 41d041237fca11fe0fbe9c36026a9820b5b3de9c; CI run 50414425151 in progress; Pages run 50414425203 build passed and deploy queued.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 BLOCKED; separate final user acceptance remains mandatory.


## 2026-12-19 — Stage 01 GAP-031–039 architecture dispositions

- Added GAP_DISPOSITION_REGISTER.md to AMS with evidence-backed architecture-scope closures for all nine Stage 01 gaps.
- GAP-033–039 runtime and operational follow-ups remain explicitly deferred and mandatory before capability activation.
- Closed AMS Package B and C issues #4/#5 with limitations; Package D #6 remains open.
- PCS Project State, Open Issues, Artifacts, Requirements Traceability and Handoff updated.
- PR #8 homepage service navigation merged; app workflow initially exposed a Playwright selector ambiguity. Fixed in commit 9d76a5419543192b4fa4820e52aff4f08952e392; new workflow run 50414617166 is pending.


## 2026-12-19 — Stage 01 architecture audits pass with limitations

- Closed GAP-031–039 at Stage 01 architecture scope using the canonical GAP_DISPOSITION_REGISTER.md; implementation/operational follow-ups remain explicit and mandatory.
- Updated AUDIT-04 to cover 24 architecture Markdown files; zero broken relative links.
- AUDIT-05 and AUDIT-06 now PASS WITH LIMITATIONS; AUDIT-03.5 and AUDIT-04 retain their established pass-with-limitations/open-findings statuses.
- Full application tests passed in run 50414617166 on code commit 9d76a54; GitHub Pages deploy succeeded in run 50414425203.
- PCS Project State, Handoff, Open Issues, Artifacts and Requirements Traceability updated.
- Stage 01 remains IN_PROGRESS / NOT COMPLETE until separate explicit user acceptance; Stage 02 remains BLOCKED.


## 2026-12-19 — Static AI Academy web publication

- Opened PR #9 to make the five-course / 44-foundation-lesson bilingual Academy available on GitHub Pages: https://github.com/shubinlabs/ai-mastery-system/pull/9.
- Added a static curriculum exporter based on the existing SQLAlchemy seed data and API serializers; Pages build now packages lesson data for browser-side Academy access.
- Added Pages-only Academy API emulation with browser-local progress persistence; local Docker/API behavior is unchanged. Prompt Lab is marked local-only in the static site.
- Added exporter and Playwright static-site tests and expanded application CI coverage.
- PR #9 remains open; deployment and full verification are pending merge authorization and CI/Pages evidence.


## 2026-12-19 — Final integrated Stage 01 audit and main synchronization

- AUDIT-03.5, AUDIT-04, AUDIT-05 and AUDIT-06 passed with documented limitations; AC-13 remains pending explicit Stage 01 user acceptance.
- GAP-031–039 closed at Stage 01 architecture scope with runtime/operational follow-ups retained.
- Closed AMS Issues #3–#7; no open PRs remain.
- Fast-forward synchronized main and mvp/bootstrap at cef7bc88a04bc3042fb410619ddadc9a2b5677f6; both refs read back identical.
- Application suite run 50414859842 SUCCESS on unchanged code tree; homepage navigation run 50414617166 SUCCESS; Pages deploy run 50414425203 SUCCESS.
- Updated all PCS registers; Stage 01 remains IN_PROGRESS / NOT COMPLETE until separate explicit user acceptance; Stage 02 remains BLOCKED.


## 2026-12-19 — Post-synchronization web Academy change

- After the Stage 01 main/mvp synchronization recorded above, opened PR #9: https://github.com/shubinlabs/ai-mastery-system/pull/9.
- Source branch: `feat/static-academy-github-pages`; target: `mvp/bootstrap`. PR remains OPEN and awaiting explicit merge authorization.
- This later PR adds the GitHub Pages static Academy data export and browser adapter; therefore the earlier “no open PRs remain” statement describes the synchronization checkpoint only, not the current repository state.


## 2026-12-19 — Latest canonical-head CI completion

- Application tests run 50415350679 completed SUCCESS on exact canonical AMS commit cef7bc88a04bc3042fb410619ddadc9a2b5677f6. All steps passed: Python unit tests, JS syntax, Docker Compose config, Playwright Chromium install, Docker build/start, app/DB health, API/curriculum smoke, browser interaction smoke and non-destructive cleanup.
- GitHub Pages deployment run 50414425203 SUCCESS.
- main and mvp/bootstrap remain identical at cef7bc88a04bc3042fb410619ddadc9a2b5677f6.
- AMS Issues #3–#7 are CLOSED; no open PRs remain.
- AUDIT-03.5 PASS WITH LIMITATIONS; AUDIT-04 PASS WITH OPEN FINDINGS; AUDIT-05 PASS WITH LIMITATIONS; AUDIT-06 PASS WITH LIMITATIONS.
- GAP-031–039 closed at Stage 01 architecture scope; implementation/operational follow-ups remain explicit.
- AC-01 PASS; AC-02–AC-12 PASS WITH LIMITATIONS; AC-13 PENDING explicit user acceptance. Stage 01 remains IN_PROGRESS / NOT COMPLETE; Stage 02 remains BLOCKED.

## 2026-12-19 — AI Academy published to GitHub Pages; CI green

- User authorized and PR #9 merged into `mvp/bootstrap` at `e28598489f49b5d9665f83877a0e2834a80878da`.
- Post-merge verification found and fixed duplicate Pages workflow competition and Python exporter import-path failure. Canonical deployment now runs from `.github/workflows/static.yml`; duplicate `.github/workflows/deploy-pages.yml` removed. Application CI installs `requirements.txt` before unit tests.
- Exporter now resolves the repository root before importing the `app` package.
- Latest branch head: `6f8aeb062eb46ea10bd7296333232266a337c314`. Full Application tests run `50417136063` SUCCESS; Pages deployment run `50417135964` SUCCESS.
- Static Academy Playwright verification passed for five courses, A/B/AB learning paths, lesson reading, EN/RU switch, cover assets and local progress persistence.
- Published URL: https://shubinlabs.github.io/ai-mastery-system/. Direct external URL inspection was not possible from this runtime due DNS/network access; deployment status and CI browser verification are confirmed.
- `main` intentionally remains at `cef7bc88a04bc3042fb410619ddadc9a2b5677f6`; no branch synchronization was requested.
- Static Pages progress is local to the browser; Prompt Lab remains local-only; local Docker remains FastAPI-backed.


## 2026-12-19 — AMS Stage 01 explicitly accepted

- User gave separate, explicit final acceptance of Architecture 1.0.0 with all limitations, reconstructed-provenance caveats and deferred implementation/operational gates preserved.
- Recorded AC-13 ACCEPTED and Stage 01 COMPLETE at architecture scope in AMS `main` documentation commit `3d81778b9cceea4418a14b6bedf9546020ab11e0`; read-back verified.
- Stage 02 remains BLOCKED until separately authorized. No deferred implementation or operational gate is waived.
- PR #9 was already merged into `mvp/bootstrap` before this acceptance task; no PR #9 merge was performed here. Branches intentionally remain separate: `main` 3d81778, `mvp/bootstrap` 6f8aeb0.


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

## 2026-12-19 — Continue learning scroll-to-module change proposed

- Added smooth scroll to `#academy-detail` when a user clicks `Continue learning` in AI Academy. Existing lesson selection and reader behavior remain intact; background course refreshes do not scroll.
- Added static Academy Playwright assertion for viewport positioning.
- PR #10 opened against `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/10. Branch head `e461d73c5a66089622a4a996923300a1ff791b1e`.
- CI run `50418037524` was pending/in progress at checkpoint; change not yet merged or deployed.


## 2026-12-19 — Continue learning scroll-to-module merged

- Merged PR #10 into `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/10.
- Merge commit: `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`.
- Pre-merge Application CI run `50418037524` SUCCESS, including the static Academy Playwright scroll-to-module regression assertion.
- Post-merge Application CI `50418684459` and GitHub Pages deployment `50418684472` started on the merge commit and were still IN_PROGRESS at this checkpoint; final outcomes to be appended after verification.
- The change preserves first-incomplete-lesson selection and suppresses unsolicited scroll on background course refresh.


## 2026-12-19 — Continue learning scroll-to-module published

- GitHub Pages deployment run `50418684472` SUCCESS on merge commit `bdbb85d90fc96b5222e834e18a7a96bf58ad53fd`; build and deploy jobs passed.
- Published URL: https://shubinlabs.github.io/ai-mastery-system/.
- Direct live-site fetch was inaccessible from this environment; no direct human-browser inspection is claimed.
- Pre-merge Application CI run `50418037524` passed the static Academy Playwright test on the exact content tree merged by PR #10; it asserts module content enters the viewport after Continue learning.
- Post-merge Application CI run `50418684459` remained IN_PROGRESS at this checkpoint; full API/browser/static artifact gates not yet confirmed.


## 2026-12-19 — AI Academy article reader UX improvements proposed

- PR #11 opened: https://github.com/shubinlabs/ai-mastery-system/pull/11, targeting `mvp/bootstrap`.
- Reading progress bar moved into normal document flow and wired to the correct scroll container, preventing it from covering article text. Reading positions are stored independently for embedded and fullscreen modes.
- Article body text increased to 18.5px desktop and 17px mobile, with more generous line-height.
- Added localized next-lesson controls at the beginning and end of articles in both reader modes; disabled on the last lesson. Fullscreen previous-lesson control retained.
- Added Playwright smoke coverage for progress layout, typography, and navigation.
- Branch `fix/academy-reader-progress-navigation`, head `8841bec25fb74fa94ed07df4fd7de11127d61e2f`. Application CI run `50419458911` was IN_PROGRESS at this checkpoint. PR remains unmerged; no Pages deployment yet.


## 2026-12-19 — Reader progress overlay root cause corrected

- Identified and removed sticky positioning from `.lesson-reading-progress` in shared `app/static/content-presentation.css`; the progress bar now occupies normal document flow and cannot cover article text.
- Progress calculation follows the actual scroll container for desktop embedded reader and fullscreen modal, and page scrolling for mobile embedded reader. Saved positions are mode-specific.
- Increased article typography to 18.5px desktop / 17px mobile, with more generous line spacing in both reader modes.
- Top and bottom next-lesson buttons are present in embedded and fullscreen readers; disabled at the final lesson. Fullscreen previous-lesson navigation remains.
- Updated unit and Playwright regression tests. Earlier CI attempts exposed stale unit-test assumptions; corrected on latest branch head `6052135a977dfeff263269c5d52c5c7fc5a984e6`.
- PR #11 remains OPEN / UNMERGED. Latest-head Application CI run `50419743972` is IN PROGRESS at checkpoint; no deployment triggered.


## 2026-12-19 — PR #11 browser smoke test label correction

- Corrected `tests/browser_smoke.mjs` on `fix/academy-reader-progress-navigation` to expect `Next lesson` / `Previous lesson`, matching the reader UI. Commit: `c928c22d4a5a657b5befb8b464c9e62605dd0f19`.
- Prior run `50419743972` failed at browser interaction smoke due to the stale `Next article` selector; earlier workflow steps including Python tests, JS syntax, Compose validation, Playwright installation, Docker health and API smoke passed.
- New Application CI run `50420126536` on corrected head is IN PROGRESS; merge remains gated on complete SUCCESS, including application browser smoke and static Pages browser smoke.
- PR #11 remains open/unmerged; user authorized merge into `mvp/bootstrap` only after successful CI. No deployment triggered yet.


## 2026-12-19 — PR #11 browser smoke selector scoped to fullscreen reader

- Run `50420126536` failed in `tests/browser_smoke.mjs` because a global Next lesson selector matched four duplicate embedded/fullscreen top/bottom controls.
- Scoped Next/Previous selectors to `#lesson-modal`; commit `59b0a9d99fef879e0a5eddf391705d1b305c2955`.
- Run `50420320035` on this corrected head is QUEUED. No merge until complete CI success; PR #11 remains open/unmerged and no deployment has occurred.


## 2026-12-19 — PR #11 merged and post-merge verification started

- PR #11 merged into mvp/bootstrap at b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5; GitHub confirmed merged=true and merged_at 2026-12-19T00:51:10Z.
- Pre-merge CI run #240 succeeded on exact PR head 59b0a9d99fef879e0a5eddf391705d1b305c2955.
- Post-merge Application CI #241 started on merge commit; Python unit tests, JS syntax and Compose validation passed at checkpoint; Playwright install still running.
- Pages run #7 build succeeded and uploaded artifact; deployment job queued at checkpoint. Await deploy conclusion.
- Direct live URL fetch unavailable in current environment; no manual live-reader verification claimed.
- Reader changes: non-overlapping normal-flow progress bar, mode-specific scroll/progress persistence, 18.5px desktop / 17px mobile typography, localized top/bottom next-lesson controls in embedded/fullscreen modes; browser regression tests added.


## 2026-12-19 — Pages deployment confirmed for PR #11

- GitHub Pages workflow #7 completed SUCCESS on merge commit b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5; both build and deploy jobs succeeded. URL: https://shubinlabs.github.io/ai-mastery-system/.
- Post-merge Application CI #241 is still in progress; Python unit tests, JS syntax, Compose validation and Playwright installation passed; Docker build/start is running. Await API and browser smoke results.
- Direct live URL fetch remains inaccessible from the current environment; no manual live-reader verification claimed.


## 2026-12-19 — Post-merge Academy reader browser verification

- Application CI run #241: all substantive test steps passed, including app browser interaction smoke and static Academy browser smoke against the generated Pages artifact served locally. Docker startup, health, API/curriculum smoke and cleanup also succeeded. GitHub's overall run remained IN_PROGRESS at last poll solely during post-job action cleanup; await final conclusion before calling the overall workflow SUCCESS.
- GitHub Pages deployment run #7 completed SUCCESS for both build and deploy jobs.
- Live URL direct fetch remains inaccessible from this environment; automated local Pages-preview browser smoke is the available reader verification evidence.


## 2026-12-19 — Post-merge CI final success

- Application CI run #241 completed SUCCESS on merge commit b23f7c4ca5e0e2caf781198fa10cf44b9facb6c5. All configured Python, JS, Compose, Docker, health, API, app browser and static Academy browser checks passed. https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103218.
- Pages deployment workflow #7 completed SUCCESS for build and deploy. https://github.com/shubinlabs/ai-mastery-system/actions/runs/50421103267.
- Automated reader verification is complete; direct live-site browser verification remains unavailable in this environment.


## 2026-12-19 — AI Academy reader panel height increased

- Updated `app/static/content-presentation.css`: inline right-hand `.lesson-panel-reader` max-height is now 1.5x the previous viewport-based value (`calc((100vh - 230px) * 1.5)`). Mobile override is unchanged.
- Added a Playwright regression assertion in `tests/static_academy_smoke.mjs` to check the computed 1.5x height.
- PR #12 opened against `mvp/bootstrap`: https://github.com/shubinlabs/ai-mastery-system/pull/12. Head commit `0362cbf4d40081bcb8435fc5c251c365e13c655a`.
- Application Tests run #242 was IN PROGRESS at the last check: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50423773555. No merge or deployment performed; awaiting CI and user acceptance.


## 2026-12-19 — PR #12 merged and published

- PR #12 merged into `mvp/bootstrap` at `f32947f0e1c9bc93a5ca0f79971f06f4d526fce7`: https://github.com/shubinlabs/ai-mastery-system/pull/12.
- PR-head CI #242 completed SUCCESS, including the static Academy Playwright reader height assertion: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50423773555.
- GitHub Pages deployment workflow #8 completed SUCCESS for build and deploy: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50424156532. Published URL: https://shubinlabs.github.io/ai-mastery-system/.
- Post-merge Application Tests #243 still IN PROGRESS at last check; initial unit, JS, Compose and Playwright setup checks passed; Docker build/start underway: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50424156574.
- Direct live-site browser fetch inaccessible from this environment; automated reader browser test passed against generated Pages artifact before merge. No manual live-site check claimed.


## 2026-12-19 — Corrected actual AI Academy reader panel height (PR #13)

- Corrected the previous max-height-only implementation after the user reported no visible difference. The desktop reader panel now receives an explicit actual height of `calc((100vh - 230px) * 1.5)`; mobile uses `height:auto`.
- Replaced the weak CSS max-height assertion with Playwright checks of the rendered bounding-box height and computed height, including diagnostic pixel values.
- PR #13: https://github.com/shubinlabs/ai-mastery-system/pull/13; branch `fix/academy-reader-panel-actual-height`; head `b89c981be134e5df5c767b142554863718df4722`; target `mvp/bootstrap`.
- CI run #244 IN PROGRESS at last check: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50425844140. Initial Python, JS syntax and Compose checks passed; Playwright install was in progress.
- Not merged; no deployment. Await CI completion and user acceptance.


## 2026-12-19 — PR #13 actual reader height CI passed

- Application Tests run #244 completed SUCCESS on PR #13 head `b89c981be134e5df5c767b142554863718df4722`: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50425844140.
- All 18 job steps passed, including the static Academy Playwright browser smoke verifying actual rendered panel geometry (`getBoundingClientRect().height`) and computed CSS height against the 1.5x expected value.
- PR #13 remains open and unmerged by request; no Pages deployment. Await explicit user acceptance/merge authorization.

## 2026-12-19 — Unified AI Academy curriculum (PR #14)

- Replaced separate A/B and foundation/advanced learner-facing paths with one integrated lesson per topic across five bilingual courses / 44 lessons.
- A2 Prompt Engineering: merged ten practical lessons with separately authored conceptual enrichment, labs, deliverables and advanced mastery criteria; removed repeated generic mistakes/knowledge-check sections and duplicate diagrams.
- Other courses: removed repeated auto-generated advanced practice boilerplate while retaining authored bilingual lesson additions and expanded lessons.
- Updated API serialization, static Pages schema v2, course/lesson reader UI, README, content documentation and regression tests.
- Preserved lesson/course IDs and existing progress; legacy completion in either version maps into unified completion. Static browser progress and reading positions read legacy keys.
- Draft PR #14: https://github.com/shubinlabs/ai-mastery-system/pull/14; branch `feat/unified-academy-curriculum`; head `3a44596d9afa571a6bb0c47b03954d93ca049caf`; base `mvp/bootstrap`.
- Application Tests run #247 SUCCESS on exact PR head: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50427840116. Full Python/API/browser/static Academy Playwright pipeline passed.
- PR #14 remains open/draft/unmerged; no Pages deployment. PR #13 remains open/unmerged and unchanged. Await user acceptance and explicit merge authorization.

### Merge confirmation — 2026-12-19

- PR #14 merged into `mvp/bootstrap` with merge commit `e235da6f59781a23876ac2ee7a75472365808e4b`, following explicit user authorization.
- Verified PR CLOSED / MERGED and branch head updated to the merge commit.
- Pre-merge CI run #247 passed all 18 steps on the exact PR head. No post-merge workflow run was observed at verification time.
- PR #13 remains open/unmerged; no Pages deployment triggered.



## 2026-12-19 — AI Academy lesson reader height reduced by 20% (PR #15)

- Changed desktop lesson reader from a 1.5x viewport-derived max-height to an explicit actual height of `calc((100vh - 230px) * 1.2)`, a 20% reduction from the prior 1.5x target.
- Added explicit mobile `height:auto` override to retain natural document flow.
- Updated static Academy Playwright smoke to assert rendered bounding-box height and computed CSS height against the 1.2x target.
- PR #15: https://github.com/shubinlabs/ai-mastery-system/pull/15; branch `fix/academy-reader-panel-height-20-percent`; latest head `c44d5ee2abadcbf95cdb742c1c883a3c7f7a51ad`; base `mvp/bootstrap`.
- Latest-head Application Tests run #250 is pending: https://github.com/shubinlabs/ai-mastery-system/actions/runs/50430166669. No merge or Pages deployment; awaiting CI and user acceptance.


### Merge — AI Academy reader height correction (PR #15)

- PR #15 merged into `mvp/bootstrap` at `8ea3088812fae9c0cf3ea53bbaa0b947f0e7c16a` after explicit user authorization.
- Desktop lesson reader actual height is now `calc((100vh - 230px) * 1.2)`, reducing the previous 1.5x target by 20%; mobile explicitly uses `height:auto`.
- Static Academy Playwright test checks actual rendered and computed height against the 1.2x target.
- CI was not complete at merge time: PR run #250 was still in progress (initial Python/JS/Compose checks passed); post-merge Application Tests #251 and Pages workflow #10 were queued. No deployment success claimed.
- PR #13 remains open/unmerged and separate.


### AI Academy content quality audit (PR #16)

- Reviewed all 44 bilingual Academy lessons across five courses.
- Expanded the nine original starter lessons in English for depth parity; removed obsolete Track A labels from A2; corrected the Russian A2 course description.
- Clarified prompt injection and RAG trust boundaries, added OWASP/NIST/Google/Transformer references, qualified product examples as time-sensitive, and documented the course-specific A2 pass threshold.
- Added `docs/academy/CONTENT_QUALITY_REVIEW.md` as a lesson-by-lesson audit register.
- PR #16 merged to `mvp/bootstrap` at `fc3e00eefde753cb1fd5670e3253b444ad701fbd`.
- PR CI #253: SUCCESS. Post-merge Application Tests #256: SUCCESS. Pages deployment #11: SUCCESS.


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
