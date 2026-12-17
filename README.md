# Project Continuity System (PCS)

**Protocol version:** 1.0.0  
**Repository status:** Initial foundation  
**Visibility:** Private

## Purpose

PCS provides reliable continuity across work sessions and ChatGPT conversations. Project Markdown files stored in Git are the canonical source of project state; chats, summaries, and assistant memory are supporting navigation aids only.

## Project boundaries

PCS maintains continuity records for separate projects, initially:

- **AMS** — AI Mastery System
- **ECQS** — Engineering & Quality Control System

Project evidence, decisions, requirements, and artifacts must never be mixed across projects.

## Repository structure

- `protocol/` — normative PCS protocol and working procedures.
- `templates/` — reusable templates for the eight continuity registers.
- `AMS/` — AMS continuity registers.
- `ECQS/` — ECQS continuity registers.

## Operating rule

At the start of a session, read the relevant project's `PROJECT_STATE.md`, `CHAT_HANDOFF.md`, roadmap, decisions, artifacts, traceability, and open issues. Verify referenced artifacts and versions before relying on them.

At each material checkpoint, update the affected registers and `CHANGELOG.md`. Do not mark a decision approved, an artifact stable, or a stage complete without the required approval and evidence.

## Authority

The protocol and project registers are maintained in this private repository. A handoff is a navigation aid, not an independent source of truth.

## Working protocols

- [PCS Protocol 1.0.0](protocol/PROJECT_CONTINUITY_SYSTEM_1.0.0.md)
- [ChatGPT ↔ GitHub Workflow 1.0.0](protocol/CHATGPT_GITHUB_WORKFLOW_1.0.0.md)
