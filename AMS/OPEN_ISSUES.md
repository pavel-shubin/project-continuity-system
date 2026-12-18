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

| ACADEMY-A2-VERIFY | A2 Prompt Engineering and shared content presentation are in `mvp/bootstrap`; Python unit tests and local AMS runtime have not been verified. Existing GitHub Actions checks are Pages/Jekyll build and deployment only, not app tests. | A2 cannot be accepted yet | Run `python3 -m unittest discover -s tests -v`, rebuild Docker Compose, verify RU/EN content, A/B/AB/BA modes, lesson rendering, API behavior, and persisted progress; record evidence. Add/enable an app-test CI gate only after its workflow is reviewed. | OPEN |
| ACADEMY-MODULE-MODEL | Current Academy persistence model has Course and Lesson entities but no separate LearningModule entity; A2 is represented as a dedicated course entry | Formal curriculum hierarchy is not yet represented in the database | Revisit when the planned curriculum data-model slice is implemented; do not expand LMS scope just to complete A2 content | DEFERRED |

## Rule
Do not close an issue merely because a correction was proposed. Record verification evidence and approval where required.


| AMS-LOCAL-SYNC | Local `mvp/bootstrap` is clean but 83 commits behind canonical remote | Current local checkout cannot yet run the latest implementation | Execute `git pull --ff-only origin mvp/bootstrap`; verify HEAD and clean status; then run tests and runtime acceptance package | OPEN |
