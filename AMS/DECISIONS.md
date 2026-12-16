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

## Governance rule
Proposals are not decisions. Only explicit user approval changes a decision to APPROVED.
