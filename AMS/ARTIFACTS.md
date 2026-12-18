# AMS — Artifacts Register

| Artifact | Version | Status | Canonical location | Confidence / Notes |
|---|---|---|---|---|
| AI Mastery System Architecture | 1.0.0 | Under final audit; not complete | AMS source documents to be recovered into this repository | RECONSTRUCTED context |
| ADR-011–ADR-027 | Individual versions to verify | Decisions approved in project context | Source files not yet committed | Verify original records |
| Architecture audit package | AUDIT-03–06 | Partially complete | Source files not yet committed | See PROJECT_STATE

| AI Academy — A2 Prompt Engineering | 1.0.0 | Implemented in feature branch; runtime verification pending | `shubinlabs/ai-mastery-system:mvp/bootstrap` — `app/prompt_engineering_content.py`, integration in `app/main.py`, `app/academy_content.py`, `app/static/index.html`; tests in `tests/test_prompt_engineering_curriculum.py` | 10 bilingual lessons; Stack A/Stack B; A/B/AB/BA modes; static structure checks passed; unit tests and local runtime not yet executed |

## Registration rule
Record exact version, status, source, and verification evidence. Never infer a file path or claim an artifact is committed without checking GitHub.



| Artifact | Version | Status | Canonical location | Confidence / Notes |
|---|---|---|---|---|
| Requirements Baseline | 0.1.0 | RECONSTRUCTED — REVIEW REQUIRED — NOT APPROVED | ai-mastery-system:mvp/bootstrap/docs/architecture/REQUIREMENTS_BASELINE.md | FR-001–018, NFR-001–015, AC-01–13 reconstructed from approved architecture decisions; original full wording not preserved. |
| API, Data & Reliability Contracts | 0.1.0 | DERIVED / PROPOSED — REVIEW REQUIRED | ai-mastery-system:mvp/bootstrap/docs/architecture/API_DATA_RELIABILITY.md | Working artifacts for GAP-033–036; no gap closed. |
| Security, Secrets & Infrastructure | 0.1.0 | DERIVED / PROPOSED — REVIEW REQUIRED | ai-mastery-system:mvp/bootstrap/docs/architecture/SECURITY_INFRASTRUCTURE.md | Working artifacts for GAP-037–039; no gap closed. |
| Architecture Working Package Index | 0.1.0 | DRAFT | ai-mastery-system:mvp/bootstrap/docs/architecture/README.md | Index of Stage 01 working artifacts and provenance rules. |
| Application Tests Workflow | 1.0.0 | IMPLEMENTED; push-triggered tests PASS | ai-mastery-system:mvp/bootstrap/.github/workflows/application-tests.yml | Python unittest workflow; PR-triggered run still pending at last inspection. |
| Content Presentation Test Corrections | 1.0.1 | IMPLEMENTED; CI PASS | ai-mastery-system:mvp/bootstrap/tests/test_content_presentation.py | Updated stale assertions to match dynamic TOC and readingStorageKey implementation; 18 tests passed. |
