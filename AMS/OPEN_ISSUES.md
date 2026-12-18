# AMS — Open Issues

| ID | Issue | Impact | Required action | Status |
|---|---|---|---|---|
| GAP-031 | Full FR/NFR → Component matrix missing | Traceability incomplete | Recover source requirements and build matrix | OPEN |
| GAP-032 | Exact AC-01–AC-13 texts unavailable | Acceptance cannot be verified | Recover original AC or mark reconstructed | OPEN |
| GAP-033 | Module API Contracts matrix missing | Interface ownership unclear | Build and review contracts | OPEN |
| GAP-034 | Database Ownership Matrix not approved | Data boundaries unresolved | Define and approve ownership | OPEN |
| GAP-035 | Storage Service Protocol unresolved | Storage integration incomplete | Specify and review protocol | OPEN |
| GAP-036 | Background Job/Event Reliability Protocol unresolved | Reliability semantics unclear | Specify retries, idempotency, failure handling | OPEN |
| GAP-037 | Agent Security Specification incomplete | Agent execution risk | Complete security specification | OPEN |
| GAP-038 | Secrets Delivery Specification incomplete | Secret exposure risk | Define secure delivery and lifecycle | OPEN |
| GAP-039 | Exact Infrastructure Profiles not defined | Deployment sizing unclear | Define Light/Standard/Extended profiles | OPEN |

| ACADEMY-A2-VERIFY | A2 Prompt Engineering and shared content presentation are in mvp/bootstrap; Python unit tests and full local AMS runtime acceptance are not yet verified. | A2 cannot be accepted yet | Run the unittest suite; verify RU/EN content, A/B/AB/BA modes, lesson rendering, API behavior, and persisted progress; record evidence. | OPEN |
| ACADEMY-MODULE-MODEL | Current Academy persistence model has Course and Lesson entities but no separate LearningModule entity; A2 is represented as a dedicated course entry | Formal curriculum hierarchy is not yet represented in the database | Revisit when the planned curriculum data-model slice is implemented; do not expand LMS scope just to complete A2 content | DEFERRED |
| AMS-LOCAL-SYNC | Local mvp/bootstrap was previously observed clean but 83 commits behind canonical remote; subsequent local fast-forward has not been independently confirmed | Current local checkout may not yet match the latest implementation | Verify local HEAD/status only if needed for local test execution; preserve local files and use ff-only synchronization | OPEN |

## Execution packages created 2026-12-19

| GitHub issue | Package | Scope | Dependency | Status |
|---|---|---|---|---|
| [#3](https://github.com/shubinlabs/ai-mastery-system/issues/3) | Stage 01 Package A | Source requirements, ADR verification, AUDIT-03.5, GAP-031–032 | None | OPEN / parallel |
| [#4](https://github.com/shubinlabs/ai-mastery-system/issues/4) | Stage 01 Package B | API/data ownership/storage/reliability, GAP-033–036 | None | OPEN / parallel |
| [#5](https://github.com/shubinlabs/ai-mastery-system/issues/5) | Stage 01 Package C | Agent security/secrets/infrastructure, GAP-037–039 | None | OPEN / parallel |
| [#6](https://github.com/shubinlabs/ai-mastery-system/issues/6) | Stage 01 Package D | AUDIT-04–06, integrated acceptance | Depends on #3–#5 | OPEN / gated |
| [#7](https://github.com/shubinlabs/ai-mastery-system/issues/7) | MVP Quality & Release | Automated tests, functional acceptance, ordered PR integration | Independent of architecture packages; PR #2 follows PR #1 | OPEN / parallel |

## Verification notes
- User confirmed the Docker-launched application opens in the browser. This is a basic browser smoke test, not full functional acceptance.
- GitHub Pages checks on feature-branch commit 3eec778 completed successfully; they do not execute the Python unit tests.
- PR #1 is open and currently mergeable/clean; PR #2 is open and currently dirty/not mergeable pending PR #1 integration and re-evaluation.
- No gap is closed by the creation of these execution packages. Close each only after evidence and required approval.

## Rule
Do not close an issue merely because a correction was proposed. Record verification evidence and approval where required.