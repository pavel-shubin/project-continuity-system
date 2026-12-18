# AMS — Decisions Register

| ID / Topic | Decision | Status | Evidence / Notes |
|---|---|---|---|
| Architecture baseline | Six layers and ten functional modules, fixed names and order | APPROVED | Confirmed user approval |
| Deployment | Local-first on Mac; Docker Compose; localhost-only; cloud deferred; portability retained | APPROVED | ADR-015/016 context |
| Data & API | PostgreSQL, pgvector, Object Storage, REST/OpenAPI, Pydantic | APPROVED | Data & API package |
| Security | Central identity, RBAC, workload identities, sandbox, approval gates, audit | APPROVED | Security package |
| Platform | React, Next.js, TypeScript; responsive; RU/EN; WCAG 2.2 AA | APPROVED | Platform package |
| Engineering | Contract-first, test layers, quality gates, SemVer, controlled CI/CD | APPROVED | Engineering package |
| Operations | Local observability, backup/DR, controlled updates, resource profiles | APPROVED | Operations package |

| AI Academy — A2 Prompt Engineering | Ten bilingual lessons; Stack A practical, Stack B deep; selectable modes A/B/AB/BA; recommended sequence AB | APPROVED | Confirmed dual-track curriculum decision and explicit user request to create A2 in AMS; implementation remains subject to runtime verification |

## Governance rule
Proposals are not decisions. Only explicit user approval changes a decision to APPROVED.



## 2026-12-19 — Reconstructed ADR registry (not new approvals)

The user explicitly authorized reconstruction of ADR-001–ADR-010 from confirmed AMS decisions on 2026-12-16, with reconstructed text clearly labelled and original history preserved. The reconstructed registry is stored at ai-mastery-system:mvp/bootstrap/docs/architecture/ADR_REGISTRY.md. It does not invent original rationale, alternatives, dates or exact text.

Known ADR-001–ADR-010 directions:
- 001 Modular Monolith; 002 Cloud-First/Portable (SUPERSEDED by 015); 003 Python + TypeScript; 004 PostgreSQL; 005 Model Gateway; 006 AI Evaluation; 007 Human Approval; 008 Markdown/Git Documentation; 009 Gradual RAG/Knowledge Graph (PROPOSED/OPEN); 010 n8n Automation (PROPOSED/OPTIONAL).

Recovered ADR-011–ADR-027 titles from prior continuity:
- 011 Target Usage Model; 012 Network Access Model; 013 Authentication Model; 014 Data Storage Architecture; 015 Infrastructure Strategy; 016 Local Network Access; 017 AI Model Execution; 018 Managed Data Disclosure; 019 Data Classification; 020 Backup & DR; 021 Secrets Management; 022 Observability; 023 Agent Autonomy; 024 Plugin Architecture; 025 Update & Versioning; 026 Application Architecture; 027 Inter-Module Communication.

Approval anchors exist for ADR-011/012 and the later local-first/network constraints; related directions are reflected in the approved five architecture packages. However, original individual ADR source files and complete status transitions are absent from the current AMS branch tree. Do not treat a recovered title as proof of approval. Unknown statuses remain UNKNOWN until source evidence or explicit user disposition is obtained.

No new architecture decision was approved by creating the reconstructed registry or candidate architecture.


## Platform Architecture Package 3 — approval provenance recovered

- Date: 2026-12-16.
- User explicitly approved the proposed Platform Architecture package "в предложенной конфигурации".
- Confirmed target frontend stack: React + Next.js + TypeScript.
- The retrieved approval record did not contain an ADR identifier; do not invent one.
- No later user approval of Vanilla HTML/CSS/JavaScript or superseding decision was found.
- The AI Academy 1.0 Architecture Proposal's Vanilla stack recommendation is superseded for target platform architecture. The current Vanilla MVP is a legacy implementation baseline; migration planning belongs to Stage 05 / implementation stages.
- This approval is authoritative for target platform stack; no additional user decision is required.


## Source-precedence clarification — AI Academy proposal

The user's Library AI Academy 1.0 Architecture Proposal recommends preserving the existing Vanilla HTML/CSS/JavaScript stack. This recommendation is superseded for the target platform by the user's explicit approval of Platform Architecture Package 3 on 2026-12-16 (React + Next.js + TypeScript). No later user decision reversing Package 3 was found. The current Vanilla MVP remains a legacy implementation baseline; migration planning belongs to Stage 05 / implementation stages. The rest of the Academy proposal remains a component-level architecture reference.