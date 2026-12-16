# Project Continuity System (PCS) Protocol

**Version:** 1.0.0  
**Status:** APPROVED — PCS 1.0.0  
**Date:** 2026-12-17

## 1. Purpose and authority

PCS prevents loss of project context across conversations. Project Markdown files in version-controlled repositories are the canonical source of project state. Chat history, summaries, and assistant memory are supporting sources only.

## 2. Required project registers

Every governed project maintains exactly these eight registers:

1. `PROJECT_STATE.md` — current stage, status, progress, blockers, next action.
2. `ROADMAP.md` — complete approved plan and stage order.
3. `DECISIONS.md` — decisions, status, rationale, approval evidence.
4. `ARTIFACTS.md` — artifact names, versions, locations, status, provenance.
5. `REQUIREMENTS_TRACEABILITY.md` — requirements through components, decisions, acceptance criteria, and evidence.
6. `OPEN_ISSUES.md` — defects, gaps, risks, unresolved questions.
7. `CHAT_HANDOFF.md` — concise navigation and next-session instructions.
8. `CHANGELOG.md` — dated history of material register changes.

## 3. Evidence confidence labels

Use these labels consistently:
- CONFIRMED — directly verified from an authoritative source.
- RECONSTRUCTED — recovered from prior conversation/context but original source not yet verified.
- DERIVED — logically derived from confirmed facts.
- PROPOSED — recommendation not approved.
- UNKNOWN — not established.
- SUPERSEDED — replaced by a newer approved decision or artifact.

Never present reconstructed or proposed information as confirmed.

## 4. Source precedence

When sources conflict, apply:
1. Explicitly approved decision with recorded evidence.
2. Approved normative specification.
3. Verified implementation or artifact.
4. Project registers.
5. Chat handoff.
6. Conversation summaries and assistant memory.
7. Unverified reconstruction.

A lower-precedence source cannot silently override a higher-precedence source.

## 5. Session start

For the relevant project:
1. Read `PROJECT_STATE.md` and `CHAT_HANDOFF.md`.
2. Read `ROADMAP.md`, `DECISIONS.md`, `ARTIFACTS.md`, `REQUIREMENTS_TRACEABILITY.md`, and `OPEN_ISSUES.md`.
3. Verify referenced source files, versions, and repository state.
4. Identify the next approved action and acceptance criteria.
5. Keep project contexts isolated.

## 6. Work and checkpoint rules

- Preserve approved stage order unless the user explicitly approves a justified change.
- Version specifications and material artifacts.
- Do not mark a stage complete without verified acceptance evidence.
- Do not mark an artifact Stable without its defined gate and required approval.
- Do not convert a proposal into an approved decision.
- At each material checkpoint, update affected registers and the changelog.
- Prepare a handoff that identifies the exact next action, unresolved issues, and source locations.

## 7. Approval and autonomy

Agents may perform permitted read and reversible work autonomously. Sensitive or critical actions require the project's approval policy and, where applicable, explicit user confirmation. No agent may expand its own permissions, bypass quality gates, or self-approve governance decisions.

## 8. Project isolation

AMS and ECQS have independent requirements, decisions, artifacts, evidence, and acceptance criteria. PCS may provide common templates and continuity mechanisms, but one project's documents cannot serve as evidence for another.

## 9. Handoff validation

A handoff is validated only when a fresh session can recover the current stage, approved decisions, open issues, canonical artifact references, and next action from the repository without relying on the previous chat.

## 10. Change control

Changes to this protocol require versioning and explicit approval. This initial baseline does not imply that GitHub synchronization or cross-chat recovery has already passed an end-to-end test.
