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
- Feature branch: `pavel-shubin/ai-mastery-system:mvp/bootstrap`; latest commit at this checkpoint: `3fa0a024c07a063c8bc1932a1e32ffaf8d3feaa7`.


## 2026-12-19 — AMS repository moved to shubinlabs
- Confirmed the canonical AMS repository is `https://github.com/shubinlabs/ai-mastery-system` (public; default branch `main`).
- Updated AMS continuity references from `pavel-shubin/ai-mastery-system` to `shubinlabs/ai-mastery-system`.
- Verified that PR #1 (`Restore the complete AMS MVP history on main`) remains open and targets `main` from `mvp/bootstrap`.
- Verified that the current `main` tree contains only `README.md`; the MVP implementation has not yet been merged into `main`.
- This is a repository-location update only; it does not change the approved architecture, stage order, or deployment constraints.
