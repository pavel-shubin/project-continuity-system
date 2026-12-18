# ChatGPT ↔ GitHub Workflow 1.0.0

**Status:** FINAL REVIEW — PENDING USER APPROVAL  
**Version:** 1.0.0  
**Date:** 2026-12-17  
**Applies to:** Project Continuity System (PCS), AI Mastery System (AMS), and ECQS  
**Canonical repository:** `shubinlabs/project-continuity-system`

> This is the final review candidate for Workflow 1.0.0. Operational tests provide evidence for the workflow but do not constitute user approval. The document remains unapproved until the user explicitly approves this exact revision.

## 1. Purpose

This workflow minimizes manual copying between ChatGPT, GitHub, and the user's local Mac. ChatGPT is the working interface for discussion, analysis, drafting, and project reasoning. GitHub is the canonical versioned store for project records and artifacts. Local repositories are working copies used through VS Code and Git.

The baseline uses the available GitHub integration for explicit, tool-mediated reads and writes. It does not require a separate synchronization server, MCP tunnel, Docker service, or database.

## 2. Operating model

### 2.1 Sources of truth

Use the following precedence, consistent with PCS:

1. Explicitly approved project decisions.
2. Approved specifications and standards.
3. Verified implementation artifacts and their evidence.
4. Project registers in the PCS repository.
5. Chat handoff and changelog records.
6. Conversation context and memory.
7. Reconstruction or inference.

A chat transcript is not automatically a canonical specification. When project-relevant information is extracted from a conversation, preserve its provenance and lifecycle status.

### 2.2 Repositories and project boundaries

- `shubinlabs/project-continuity-system`: PCS protocol, templates, and the eight continuity registers for AMS and ECQS.
- `shubinlabs/ai-mastery-system`: AMS source code and technical artifacts.
- ECQS source artifacts remain in their designated canonical locations until an explicit repository decision is made. PCS ECQS registers do not replace source specifications.

The eight registers under `/AMS` belong to AMS; the eight registers under `/ECQS` belong to ECQS. They are not a global set of PCS registers.

Do not mix project records or use one project's documents as evidence for another. If the canonical location of an artifact is unknown, record the uncertainty and resolve it before writing.

## 3. Capture policy

During project work, ChatGPT should proactively identify and record materially useful information, including:

- requirements, constraints, assumptions, and their provenance;
- proposals, alternatives, rationale, and rejected options;
- decisions and explicit approvals;
- specifications, code, document changes, and artifact references;
- verification results and acceptance evidence;
- open questions, defects, risks, blockers, and next actions;
- changes to project state and handoff context.

Do not indiscriminately store greetings, casual conversation, duplicated text, credentials, access tokens, passwords, recovery codes, private keys, or unrelated personal information.

Capture durable project outcomes during the session when practical. In addition, after **every completed user request**, send a concise completion summary to the relevant PCS record. The summary should state what was completed, the affected artifacts and exact commit/PR references, verification performed and its result, decisions or approvals, remaining issues, and the next action when relevant. Update the project registers when the request changes durable project state. For a request with no durable project impact, do not manufacture a project-state change or unnecessary commit; use the appropriate session/chat continuity record if one exists. Always verify the PCS write and report accurately if it could not be completed.

At a meaningful checkpoint or session end, reconcile the project registers and handoff. Do not create commits for every conversational message; capture meaningful state changes.

**Capability boundary:** The standard ChatGPT conversation does not automatically stream every message to GitHub in the background. This workflow captures project-relevant results that ChatGPT explicitly sends through the available GitHub integration. It does not provide complete transcript archival, continuous background capture, or guaranteed capture of every relevant statement.

## 4. Lifecycle status and provenance

Lifecycle status and confidence/provenance are separate dimensions. Do not use one as a substitute for the other.

### 4.1 Lifecycle status

- `PROPOSED` — suggested, not accepted.
- `CONFIRMED` — fact or information confirmed.
- `APPROVED` — explicitly approved by the user or authorized governance process.
- `IMPLEMENTED` — implemented in an artifact or system.
- `VERIFIED` — checked against stated criteria with recorded evidence.
- `REJECTED` — explicitly rejected.
- `SUPERSEDED` — replaced by a later approved item.
- `OPEN` — unresolved item requiring work.

### 4.2 Confidence / provenance

Use the PCS confidence labels:

- `CONFIRMED`
- `RECONSTRUCTED`
- `DERIVED`
- `PROPOSED`
- `UNKNOWN`
- `SUPERSEDED`

Never promote a proposal to `APPROVED` merely because it was discussed, drafted, or written to GitHub. Never mark an implementation `VERIFIED` without recorded evidence. A confirmed fact is not necessarily an approved decision.

## 5. Session start and context recovery

When the user identifies a project or asks to continue work:

1. Identify the project explicitly. If ambiguous and material, ask one concise clarification.
2. Read that project's eight PCS registers from the canonical PCS repository:
   - `PROJECT_STATE.md`
   - `ROADMAP.md`
   - `DECISIONS.md`
   - `ARTIFACTS.md`
   - `REQUIREMENTS_TRACEABILITY.md`
   - `OPEN_ISSUES.md`
   - `CHAT_HANDOFF.md`
   - `CHANGELOG.md`
3. Read the specific source artifacts needed for the requested task from their canonical repository or file location.
4. Check versions, status, and evidence. Resolve conflicts using the PCS precedence rules.
5. State material uncertainty; do not infer missing approvals or mark reconstructed information as confirmed.

A new chat must explicitly initiate this recovery. Do not claim that registers are automatically loaded into every new chat without an actual read operation. If a required register or source artifact cannot be accessed, report the gap and do not silently substitute memory or a partial summary.

## 6. Work and capture during a session

For each material project outcome:

1. Identify the affected project and artifact(s).
2. Classify the information and assign lifecycle status and confidence/provenance.
3. Preserve the origin: conversation decision, source document, test output, commit, or other evidence.
4. Identify impacted registers and specifications.
5. Draft the smallest coherent update.
6. Check for conflicts with approved decisions, requirements, and existing artifacts.
7. Write the update to the correct GitHub repository using the available GitHub integration, provided the action is within the user's authorization.
8. Verify the write by reading the updated file and checking the returned commit/content reference.
9. Report exactly what changed, where it was saved, what was verified, and what remains unverified.

For an explicit user approval, record the approval, date/context, and scope. Approval of one item does not imply approval of adjacent proposals. If the user has not approved a proposal, preserve its proposed status.

## 7. GitHub read/write and version-control rules

- Read the current file before updating it and use its current blob SHA for the update.
- Do not run concurrent writes to the same file.
- Use descriptive commit messages.
- Prefer small, coherent commits and preserve the existing document's structure and versioning conventions.
- Do not overwrite a newer version or silently discard concurrent changes.
- If the file SHA has changed or a conflict is reported, fetch the latest version, compare it with the intended change, reconcile the difference, and retry only after understanding the conflict.
- Create new files only after checking that the target path does not already exist.
- After writing, verify the resulting content by reading it back. Record the commit SHA and, where available, the resulting blob SHA.
- Do not claim that a local working copy has been updated merely because GitHub was updated.

The tested GitHub contents write path creates a commit for each file creation/update. A multi-file logical change may therefore produce multiple commits. Atomic multi-file commits and automatic branch/pull-request workflows are not assumed by this baseline.

### 7.1 Conflict handling

A stale-SHA rejection is a protection signal, not permission to force an overwrite. On conflict:

1. Stop the attempted write.
2. Read the latest remote version.
3. Compare the remote change with the intended update.
4. Preserve both contributions where possible.
5. Submit a new update using the latest blob SHA only after reconciliation.
6. Read back and verify the reconciled result.

A sequential stale-SHA simulation was successfully tested. This demonstrates rejection of an update based on an obsolete blob SHA; it is not a test of simultaneous writes from two independent clients or of every possible race condition.

## 8. Register maintenance

At a material checkpoint, update only the registers affected by the work:

- `PROJECT_STATE.md`: current stage, status, progress, blockers, next action.
- `DECISIONS.md`: decisions, lifecycle status, approval and rationale.
- `ARTIFACTS.md`: artifact name, version, canonical location, status, provenance.
- `REQUIREMENTS_TRACEABILITY.md`: requirement-to-component-to-acceptance/evidence links.
- `OPEN_ISSUES.md`: unresolved gaps, defects, risks, and owners/next actions where known.
- `CHAT_HANDOFF.md`: concise context for the next session and exact next step.
- `CHANGELOG.md`: dated, traceable changes.
- `ROADMAP.md`: update only when an authorized roadmap change occurs; never silently reorder approved stages.

Do not rewrite all eight registers mechanically after every message. Avoid unnecessary commits and preserve meaningful history. Do not update a register merely to make it appear active; update it when the project's durable state has actually changed.

## 9. Session close

At the end of a substantial work session:

1. Reconcile captured outcomes against the work actually performed.
2. Update the affected registers and handoff.
3. Ensure proposals remain proposals and approvals are explicitly evidenced.
4. Verify every GitHub write by reading back the relevant content.
5. Summarize saved files, commit references, verification results, unresolved issues, and the next step.
6. If no durable project change occurred, do not create artificial commits.

A session summary is not proof that a GitHub write succeeded. Report tool errors, conflicts, partial updates, or unverified changes explicitly.

## 10. Local Mac synchronization

GitHub is the canonical remote store. Local repositories are working copies.

- Before local work: run `git pull` (or `git fetch` and review) to obtain remote changes.
- After local work: inspect `git diff`, run relevant checks, commit, and push.
- If ChatGPT has updated GitHub directly, the local clone remains unchanged until the user runs `git pull`.
- If local and remote changes overlap, stop and reconcile; do not force-push or discard work.
- After synchronization, verify the expected file/commit locally and inspect `git status`.

The baseline workflow does not silently execute commands on the user's Mac. Local synchronization remains an explicit local Git operation unless a separately authorized and verified desktop workflow is introduced.

## 11. Safety and governance

- Never request or write passwords, tokens, private keys, recovery codes, or other secrets into Git.
- Follow each project's security classification and access restrictions.
- Do not change repository visibility, permissions, branch protections, or security settings under this workflow.
- Do not perform destructive or irreversible actions without explicit user approval.
- Preserve approved architectural baselines and project stage order.
- Do not mark a stage complete without checking its acceptance criteria and evidence.
- Do not start a subsequent gated stage before the current stage passes its acceptance criteria and receives required approval.
- Before deleting files, branches, tags, or other project resources, identify the exact target and obtain explicit user approval.
- Never represent an operation as completed until its result has been checked.

## 12. Known limitations and non-goals

This workflow provides direct, tool-mediated GitHub reading and writing during ChatGPT work. It does not, by itself, provide:

- background capture of every ChatGPT message;
- automatic loading of project context in every new chat without a recovery action;
- automatic synchronization of the local Mac clone after a remote write;
- atomic multi-file commits through the basic per-file contents operations;
- guaranteed automatic pull-request creation or branch lifecycle management;
- continuous monitoring or scheduled synchronization;
- proof that two independent clients cannot race when writing at the same time.

These capabilities must not be represented as available until separately implemented and tested. The baseline deliberately avoids a separate synchronization product.

## 13. Acceptance checks and evidence

The following checks were performed on 2026-12-17. Status applies only to the specific test scope described; it must not be generalized beyond the evidence.

| # | Acceptance check | Result | Evidence / scope |
|---|---|---|---|
| 1 | ChatGPT reads a canonical PCS register from GitHub. | **PASS** | The eight AMS registers and the PCS protocol/workflow documents were read from the canonical GitHub repository. The new-session recovery also read the AMS registers. |
| 2 | ChatGPT creates or updates a designated test/document file using the GitHub integration. | **PASS** | A temporary acceptance-test file was created in the PCS repository on `main`. Creation commit: `92e4702c472127b03e1a95a7ca24e4264a58efbd`. |
| 3 | The resulting commit is returned and the file is read back to verify the exact content. | **PASS** | The file was fetched after creation; exact content comparison returned `readback_exact_match: true`. The file was subsequently deleted with explicit user approval and its absence was verified by a not-found response. |
| 4 | A subsequent session explicitly reloads the relevant registers and identifies saved project information. | **PASS — scoped** | A subsequent chat explicitly read the eight AMS registers, PCS Protocol 1.0.0, Workflow 1.0.0, and repository README. This confirms explicit context recovery for AMS and recognition of the saved workflow documentation. It does not establish automatic context loading. |
| 5 | The local clone is updated using `git pull`, and the user verifies the change locally. | **PASS** | User reported `Already up to date`, a clean working tree, the test file present locally, and matching local `HEAD` / `origin/main` at the acceptance-test commit. |
| 6 | A simulated stale-SHA or concurrent-edit condition is handled without overwriting newer content. | **PASS — stale-SHA simulation** | On a temporary test branch, a newer file version was committed. An update using the older blob SHA was rejected with `409 CONFLICT`. A subsequent read confirmed that `State: NEWER_VERSION` and its newer blob SHA remained intact. This was a sequential stale-SHA simulation, not simultaneous independent-client concurrency testing. |

### 13.1 Test cleanup and remaining scope

- Both temporary test files were deleted after explicit user approval; each deletion was followed by a read confirming that the file was no longer found.
- The temporary stale-SHA test branch `test/pcs-stale-sha-2026-12-17` was not deleted by the GitHub integration. Its deletion was left as a local Git operation for the user; do not claim branch cleanup is complete unless its absence is verified.
- No test changed the main PCS protocol, AMS architecture baseline, or ECQS project artifacts.
- The tests establish the baseline read/write, read-back, local-pull, new-session recovery, and stale-SHA handling behaviors within the stated scope. They do not establish background capture, automatic local synchronization, atomic multi-file writes, or simultaneous-client race safety.

**Operational assessment:** The baseline workflow has passed the six acceptance checks within the scopes stated above. The remaining temporary-branch cleanup is an administrative cleanup item, not evidence of a failed acceptance check.

## 14. Approval and change control

This document is a final review candidate. Its status remains **PENDING USER APPROVAL** until the user explicitly approves this exact revision.

After approval:

1. Change the status line to `APPROVED` and record the approval date.
2. Preserve this version as the approved 1.0.0 baseline.
3. Record the approval in the appropriate PCS decision/change records.
4. Any subsequent substantive change must be reviewed and versioned; do not silently rewrite the approved baseline.

