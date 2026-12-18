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
