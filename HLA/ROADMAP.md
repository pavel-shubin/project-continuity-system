# HLA — Stage 3 consolidated execution roadmap

**Date:** 2026-12-19  
**Status:** Proposed operational consolidation based on the current HLA canonical roadmap, PROJECT_STATE and P-07 evidence register.  
**Authority:** This document is a PCS continuity/planning aid. It does not replace or silently amend HLA normative specifications, owner decisions, or the canonical HLA roadmap.

## 1. Stage position and baseline

HLA is at **Stage 3 — Data Model**. Stage 1 and Stage 2 were explicitly accepted on 2026-12-17. The logical data model 0.3.0 is accepted. The physical model remains Draft; PostgreSQL is only a candidate. The physical audit is NOT PASSED. Production implementation has not started.

The original Stage 3 design decomposition 3A–3G (P-01..P-05) is accepted at design level. Do not repeat those broad design packages or re-inventory all 104 tables without a source change. The remaining effort is concentrated on P-06 residual normalization, P-07.5 independent evidence, integrated audit and physical-model acceptance.

Latest verified P-07 evidence snapshot:
- P07-G08 Mermaid rendering/ER coverage Passed at documentation/render scope: 9/9 diagrams; 63/63 diagram entities mapped to the 104-table registry; 56 relationship lines reconciled. This is not database validation.
- ADR-005: bounded synthetic checks recorded (15/15 round-trips / 51 assertions; 420/420 component assertions; 29/29 parser/security; 87/87 serializer-linked); format remains unselected; F-01 excluded pending provenance/permission.
- Typed references: 100/100 test-double assertions for 8/31 fields; boundary probe 88/88 for those same eight approved policies; 23 fields remain blocked; no production owner resolvers.
- IAM: 35/35 pure-function checks pass; complete permission matrix and runtime enforcement remain open.
- Events: 31 candidate event families / 141 candidate producer-consumer assignments inventoried; EVT-OPEN-001..008 remain open; no event schemas/edges are approved by the inventory.
- Workload/ACL: 19/19 synthetic correctness assertions; no approved representative workload, EXPLAIN or p50/p95/p99 performance baseline.
- DB: SQLite synthetic probes 8/8 + 6/6 pass; no complete HLA schema validation, PostgreSQL validation or cross-engine comparison.
- LDM-OPEN-011 privacy/legal remains deferred/open; no approved retention/erasure policy or qualified legal review.
- The latest P-07 evidence register is 0.6.3; the canonical project-state document has some stale embedded version references. Reconcile only these version/status references as part of the initial synchronization; do not restart completed inventories.

## 2. Consolidated packages

### Package 0 — Baseline synchronization and execution setup
**Purpose:** Establish one accurate working baseline without repeating completed work.

Tasks:
1. Read back the current HLA canonical PROJECT_STATE, HANDOFF, ROADMAP, P-07 register, unified execution package and checkpoint 003.
2. Reconcile stale version/status references (notably the project-state references to older P-07 package/register versions) against the current canonical files.
3. Confirm active branch, latest commit, open PRs and current CI workflows; verify the branch used for each workstream.
4. Pin test environments and dependencies; identify external prerequisites for PostgreSQL, legal review and owner decisions.
5. Create one execution board/checklist linking each task to its gate, owner, dependency, evidence artifact and acceptance criterion.

Exit: a read-back-verified baseline and an executable work queue. No new architecture or technology choices.

### Package 1 — Content format and safe canonical content
**Gates:** P07-G01 / ADR-005; related PM-AUD-011.

Tasks:
1. Continue only with synthetic F-02..F-06; do not use F-01 until provenance and permission are confirmed.
2. Extend property/fuzz testing across nested Markdown, metadata, malformed input, serialization stability and semantic preservation.
3. Run end-to-end candidate serializer → sanitizer → renderer checks, including hostile HTML/URL cases and safe output assertions.
4. Test schema evolution, migration chains, backward compatibility, import/export and rollback on synthetic versions.
5. Compare editorial diff/merge ergonomics with representative editing scenarios.
6. Produce an evidence-based comparison and a compact owner decision record for the canonical format; do not select A/B/C by inference.

Exit: reproducible test suite and machine-readable results, documented trade-offs, known limitations and explicit owner decision or bounded Open disposition.

### Package 2 — Identity, authorization and typed-reference integrity
**Gates:** P07-G03 / ADR-010; P07-G09; PM-AUD-002.

Tasks:
1. Complete the action × resource × scope × subject × state × context permission matrix using only accepted module ownership/contracts.
2. Classify all 31 typed-reference fields: approved policy, executable adapter available, blocked by missing owner contract, or not applicable with reason.
3. Resolve the 23 currently blocked fields by retrieving exact owner contracts or recording named blockers; do not invent allowlists.
4. Implement real owner adapters where the relevant owner contracts exist; keep test doubles clearly distinguished.
5. Test deny-by-default, scope boundaries, SoD/COI, emergency access, visibility, exact-version references, revocation, session expiry, cache races and owner-module enforcement.
6. Persist and verify audit evidence for authorization decisions and failure paths.

Exit: complete traceable permission matrix, exact disposition for 31/31 fields, executable owner-boundary tests wherever contracts permit, and explicit blockers for unavailable runtime/owner modules. Identity provider/MFA/session choices remain owner decisions unless separately approved.

### Package 3 — Lifecycle, event contracts and reconciliation
**Gates:** P07-G05 / EVT-OPEN-001..008; related PM-AUD-005 and PM-AUD-009.

Tasks:
1. Reuse the accepted 50 aggregate kinds, normalized transition profiles and existing lifecycle/crosswalk artifacts; do not re-model all state machines.
2. Reconcile the 31 candidate event families and 141 candidate producer-consumer assignments against exact owner commands, transitions and module contracts.
3. Review the consolidated event owner decision batch as a single package, but retain per-event/per-edge accept, reject, defer dispositions.
4. For approved edges only, define minimal versioned payloads, sync/async semantics, ordering, idempotency, duplicate/replay, retry, poison handling and recovery.
5. Define durable audit/receipt behavior and prove that authorization is synchronous and does not rely on asynchronous invalidation.
6. Test failure, retry, replay, duplicate, out-of-order and partial-outage scenarios in isolated synthetic harnesses.
7. Keep retention/erasure decisions dependent on the privacy/legal package; do not infer event applicability from every transition.

Exit: owner-reviewed event/edge matrix, only explicitly approved schemas/edges, reproducible contract-test results and named deferred dependencies.

### Package 4 — Database engine, physical constraints and ER integrity
**Gates:** P07-G02 / ADR-009; P07-G07; PM-AUD-001/003/006/007/012 as applicable.

Tasks:
1. Prepare an isolated candidate-schema validation harness from the accepted physical model; this is test-only, not production DDL or migration.
2. Validate all candidate local FK/composite constraints, subtype XOR, same-revision parent references, hierarchy root/non-root uniqueness, cycle prevention, delete/update semantics, deferrability and transaction atomicity.
3. Add concurrent-writer and merge/reconciliation cases.
4. Make PostgreSQL available in a disposable CI/test environment and execute the full candidate constraint suite; compare with SQLite only where behavior is meaningfully comparable.
5. Compare viable engines against local-first portability, integrity, concurrency, security/RLS/privileges, operations/backup, migration tooling, performance and licensing.
6. Record engine-specific limitations and an evidence-based recommendation; final engine selection remains an explicit owner decision.
7. Preserve the already passed Mermaid/ER rendering evidence; rerun only if source diagrams or registries change.

Exit: machine-readable DB results with exact versions/commands, full candidate-model constraint coverage, documented cross-engine differences and owner decision or bounded Open disposition.

### Package 5 — Workload, search and ACL performance
**Gates:** P07-G04 / ADR-011; PM-AUD-008.

Tasks:
1. Obtain owner approval for representative dataset sizes, query mix, concurrency, language distribution and access patterns.
2. Generate a deterministic synthetic corpus with known ACL oracle and reproducible seed.
3. Test public/protected search correctness, visibility changes and revocation behavior.
4. Execute query plans/EXPLAIN and measure p50/p95/p99 for read, graph, search and ACL-sensitive workloads.
5. Evaluate candidate search approaches against multilingual relevance, filtering, access control, indexing/rebuild cost and operational complexity.
6. Recommend an approach only after the benchmark; do not set SLO targets or select a search engine from the existing 19/19 correctness smoke.

Exit: approved workload profile, reproducible benchmark artifacts, correctness/security results, query plans and evidence-based owner decision.

### Package 6 — Privacy, retention and erasure policy
**Gate:** P07-G06 / LDM-OPEN-011; dependencies include event, audit, backup and derived-projection behavior.

Tasks:
1. Finalize the data inventory: data classes, purposes, subjects, actors, processing locations, access paths and derived copies.
2. Identify applicable jurisdictions and obtain qualified legal review; no legal basis or retention period is to be invented.
3. Define owner-approved retention triggers, erasure rules, exceptions, legal holds, audit retention, backup expiry and derived projection cleanup.
4. Map each approved rule to the data inventory and lifecycle/event/backup controls.
5. Define executable lifecycle test cases for approved policy decisions.

Exit: documented legal review, explicit owner-approved policy, traceability to affected data/flows and testable lifecycle requirements. Until then, the gate remains Deferred/Open and any dependent design is explicitly bounded.

### Package 7 — Integrated physical audit and acceptance
**Gates:** P07-G10 and P07-G11; PM-AUD-001..012.

Tasks:
1. Synchronize the physical model, dictionary, lifecycle matrix, typed-reference registry, event contracts, integrity matrix, traceability and evidence register.
2. Verify all source versions and references by GitHub read-back.
3. Run the complete available test suite and preserve machine-readable artifacts, versions, commands, exit codes and limitations.
4. Re-audit PM-AUD-001..012. Every finding must be Passed with evidence or have an explicit, owner-approved, non-blocking deferred disposition; no partial result is silently promoted.
5. Confirm no hidden blockers remain in privacy/legal, DB, authorization, events, content and workload.
6. If and only if the audit is Passed, prepare a separate physical-model acceptance package listing exact model version, constraints, exclusions, residual risks and permitted next actions.
7. Obtain explicit owner acceptance and update Stage 3 status. Only then may Stage 4 begin.

Exit: physical audit Passed, separate physical-model acceptance obtained, canonical registers synchronized and Stage 3 formally accepted.

## 3. Parallel execution and critical path

Run in parallel after Package 0:
- Package 1 (content) — independent synthetic harness.
- Package 2 (authorization/resolvers) — depends on accepted module contracts; real adapters only where available.
- Package 3 (events) — owner decisions can proceed in parallel; executable event tests depend on approved edges and authorization semantics.
- Package 4 (DB) — independent isolated engine work; final engine choice remains owner-controlled.
- Package 5 (workload/search) — test design can proceed early, but final ACL/performance interpretation depends on Package 2 and owner-approved workload.
- Package 6 (privacy/legal) — start inventory and legal review immediately; final retention/event/backup semantics constrain Packages 3 and 7.

Then Package 7 integrates all results. Do not wait for one workstream to finish before starting unrelated evidence collection. Batch owner decisions into one review session, while retaining individual decisions and dispositions per item.

## 4. Standard definition of done for every package

Every package follows the same short cycle:
1. Plan against exact gate and source artifacts.
2. Implement isolated tests/evidence or approved documentary corrections.
3. Execute checks and record exact environment, versions, commands, exit status and outputs.
4. Audit against acceptance criteria; separate design evidence from test execution and runtime evidence.
5. Read back changed GitHub files and verify cross-references.
6. Update HLA and PCS records, including decisions, defects, blockers and next action.
7. Move to the next package automatically when its exit criteria are met; do not re-run completed inventories without a source change.

## 5. Non-negotiable boundaries

- No production SQL, DDL, ORM schema, migrations or provisioning before the physical audit is Passed and the owner separately accepts the exact physical model.
- No new tables, columns, event types, producer-consumer edges, roles, permissions, payloads, workload targets, retention periods or legal bases by inference.
- A successful synthetic/test-double check is not production/runtime validation.
- A passing Mermaid render is documentation evidence, not database integrity evidence.
- Keep Stage 3 In Progress until Package 7 exit criteria are satisfied and the owner explicitly accepts the stage.
- Use the existing HLA stage/work-package branch and PR workflow; do not commit working changes directly to main.
