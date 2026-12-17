# ChatGPT ↔ GitHub Workflow 1.0.0

**Status:** DRAFT — initial operational workflow  
**Version:** 1.0.0  
**Date:** 2026-12-17  
**Applies to:** Project Continuity System (PCS), AI Mastery System (AMS), and ECQS  
**Canonical repository:** `pavel-shubin/project-continuity-system`

## 1. Purpose

This workflow minimizes manual copying between ChatGPT, GitHub, and the user's local Mac. ChatGPT is the working interface for discussion, analysis, drafting, and project reasoning. GitHub is the canonical versioned store for project records and artifacts. Local repositories are working copies used through VS Code and Git.

The workflow uses the GitHub integration's available read and write operations directly. It does not require a separate synchronization server, MCP tunnel, Docker service, or database for the baseline workflow.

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

A chat transcript is not automatically a canonical specification. When project-relevant information is extracted from a conversation, preserve its provenance and status.

### 2.2 Repositories

- `pavel-shubin/project-continuity-system`: PCS protocol, templates, and the eight continuity registers for AMS and ECQS.
- `pavel-shubin/ai-mastery-system`: AMS source code and technical artifacts.
- ECQS source artifacts remain in their designated canonical locations until an explicit repository decision is made. PCS ECQS registers do not replace source specifications.

Do not mix project records or use one project's documents as evidence for another.

## 3. Automatic capture policy

During project work, ChatGPT should proactively identify and record materially useful information, including:

- requirements, constraints, assumptions, and their provenance;
- proposals, alternatives, rationale, and rejected options;
- decisions and explicit approvals;
- specifications, code, document changes, and artifact references;
- verification results and acceptance evidence;
- open questions, defects, risks, blockers, and next actions;
- changes to project state and handoff context.

Do not indiscriminately store greetings, casual conversation, duplicated text, credentials, access tokens, passwords, recovery codes, private keys, or unrelated personal information.

Where practical, capture a project-relevant result during the session rather than waiting until the end. At a meaningful checkpoint or session end, reconcile the project registers and handoff.

**Limitation:** The standard ChatGPT conversation does not automatically stream every message to GitHub in the background. This workflow captures project-relevant results that ChatGPT explicitly sends through the available GitHub tools. It must not claim complete transcript archival or background synchronization unless a separate, verified integration is implemented.

## 4. Status and provenance

Keep lifecycle status separate from confidence/provenance.

### 4.1 Lifecycle status

- `PROPOSED` — suggested, not accepted.
- `CONFIRMED` — fact or information confirmed.
- `APPROVED` — explicitly approved by the user or authorized governance process.
- `IMPLEMENTED` — implemented in an artifact or system.
- `VERIFIED` — checked against stated criteria with evidence.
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

Never promote a proposal to `APPROVED` merely because it was discussed, drafted, or written to GitHub. Never mark an implementation `VERIFIED` without recorded evidence.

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
5. State any material uncertainty; do not infer missing approvals or mark reconstructed information as confirmed.

A new chat must explicitly initiate this recovery. Do not claim that registers are automatically loaded into every new chat without an actual read operation.

## 6. Work and capture during a session

For each material project outcome:

1. Identify the affected project and artifact(s).
2. Classify the information and assign lifecycle status and confidence/provenance.
3. Preserve the origin: conversation decision, source document, test output, commit, or other evidence.
4. Identify impacted registers and specifications.
5. Draft the smallest coherent update.
6. Check for conflicts with approved decisions, requirements, and existing artifacts.
7. Write the update to the correct GitHub repository using the available GitHub integration.
8. Verify the write by reading the updated file or otherwise checking the returned commit and content.
9. Report exactly what changed, where it was saved, and what remains unverified.

For an explicit user approval, record the approval and its scope. Approval of one item does not imply approval of adjacent proposals.

## 7. GitHub write and version-control rules

- Read the current file before updating it and use its current blob SHA for the update.
- Do not run concurrent writes to the same file.
- Use descriptive commit messages.
- Prefer small, coherent commits and preserve the existing document's structure and versioning conventions.
- Do not overwrite a newer version or silently discard concurrent changes. If the file SHA has changed or a conflict is reported, fetch the latest version, compare, reconcile, and retry only after understanding the difference.
- Create new files only after checking that the target path does not already exist.
- After writing, verify the resulting content and commit reference.
- Do not claim a local working copy has been updated merely because GitHub was updated.

The current GitHub contents write integration creates a commit for each file creation/update. A multi-file logical change may therefore produce multiple commits. Atomic multi-file commits and automatic branch/PR workflows are not assumed by this baseline.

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

Do not rewrite all eight registers mechanically after every message. Avoid unnecessary commits and preserve meaningful history.

## 9. Session close

At the end of a substantial work session:

1. Reconcile captured outcomes against the actual work performed.
2. Update the affected registers and handoff.
3. Ensure proposals remain proposals and approvals are explicitly evidenced.
4. Verify every GitHub write.
5. Summarize saved files, commit references, unresolved issues, and the next step.
6. If no durable project change occurred, do not create artificial commits.

## 10. Local Mac synchronization

GitHub is the canonical remote store. The local repositories are working copies.

- Before local work: run `git pull` (or `git fetch` and review) to obtain remote changes.
- After local work: inspect `git diff`, run relevant checks, commit, and push.
- If ChatGPT has updated GitHub directly, the local clone remains unchanged until the user runs `git pull`.
- If local and remote changes overlap, stop and reconcile; do not force-push or discard work.

The baseline workflow does not silently execute commands on the user's Mac. Local synchronization remains an explicit local Git operation unless a separately authorized and verified desktop workflow is introduced.

## 11. Safety and governance

- Never request or write passwords, tokens, private keys, recovery codes, or other secrets into Git.
- Follow each project's security classification and access restrictions.
- Do not change repository visibility, permissions, branch protections, or security settings under this workflow.
- Do not perform destructive or irreversible actions without explicit user approval.
- Preserve approved architectural baselines and project stage order.
- Do not mark a stage complete without checking its acceptance criteria and evidence.
- Do not start a subsequent gated stage before the current stage passes its acceptance criteria and receives required approval.

## 12. Known limitations and non-goals

This workflow provides direct, tool-mediated GitHub reading and writing during ChatGPT work. It does not, by itself, provide:

- background capture of every ChatGPT message;
- automatic loading of project context in every new chat without a recovery action;
- automatic synchronization of the local Mac clone after a remote write;
- atomic multi-file commits through the basic per-file contents operations;
- continuous monitoring or scheduled synchronization.

These capabilities must not be represented as available until separately implemented and tested. The baseline deliberately avoids a separate synchronization product.

## 13. Acceptance checks

The workflow is considered operational only after the following are demonstrated:

1. ChatGPT reads a canonical PCS register from GitHub.
2. ChatGPT creates or updates a designated test/document file using the GitHub integration.
3. The resulting commit is returned and the file is read back to verify the exact content.
4. A subsequent session explicitly reloads the relevant registers and identifies the saved change.
5. The local clone is updated using `git pull`, and the user verifies the change in VS Code.
6. A simulated stale-SHA or concurrent-edit condition is handled without overwriting newer content.

**Current status:** The GitHub read and write capabilities are available. The end-to-end acceptance checks, including new-session recovery and local pull verification, are not yet completed.
