# Software requirements

1. The browser authenticates via GitHub and a same-origin cookie. Catalog and starter are public. Attempts, submissions, answers and full reports belong to one authenticated user. Bind consent to its version.
2. Pin challenge, stage, suite and rubric versions. Link a numeric approved repository ID. Require a full immutable commit SHA, a current stage and request key. In restricted demo mode the operator grants access only to reviewed sample tuples. A private GitHub integration would also need independent user and installation authorization at link and fetch.
3. Resolve source from the operator manifest, check repo, SHA, tree/archive digest and bounded entries before admission. Reject third-party URLs, unsafe archive paths, symlinks, submodules, unapproved dependencies and mismatched or missing objects. Build only a copied, verified snapshot. Cache is read-only to the runtime.
4. Atomically enqueue the job and grant a fenced lease. Provision a disposable app and separate synthetic DB on a run-local network. Restore from approved locked cache. Build using the fixed entrypoint, start app, seed fixture, wait for health and run the evaluator externally. Neither build scripts nor app may access the control plane, evaluator internals, host mounts or provider tokens.
5. Collect expected and actual HTTP responses, durable row observations, timing, suite/runtime/source digests, run ID and cleanup status. Cap/redact logs. Destroy runtime and DB, confirm cleanup, then atomically publish verdict. A cleanup failure quarantines the run and pauses new dispatch until reconciled.
6. Distinguish candidate build failure, failed assertions, candidate timeout, cancellation, infrastructure error and passed. Classify a timeout as infrastructure when the evaluator or environment is at fault; ambiguous cases require review. Retry transient infrastructure once with backoff, fresh environment and a new run ordinal. Do not retry incorrect candidate behavior automatically.
7. Stage 2 unlocks after mandatory S1 pass. Passing S1 and S2 on the same final SHA unlocks written defence. Preserve failed submissions for feedback. Execution, stage progression, defence and code quality occupy distinct report fields. Only deliberate owner action exports a redacted Passport.
8. Account deletion revokes access, blocks new jobs, cancels active work and deletes owned data. Exported copies remain with recipients. Follow SECURITY for retention.
9. Acceptance requires the normal web path plus negative authorization, cancellation/recovery and failed controls. The HTTP surface is defined in API_SPECIFICATION; DB constraints in DATABASE_DESIGN; algorithms, scoring, diagrams and provider schema in LLD. Roadmap IDs govern implementation order.

### 6.3 Provisional resource limits

These are starting design choices, not verified provider capabilities. Benchmark the reference solution, document them in challenge policy, and adjust before inviting users. Reject external submissions until provider supports enforced limits and containment.

| Resource | Proposed alpha default |
|---|---|
| Source archive | 25 MiB compressed; 100 MiB unpacked; 5,000 entries |
| Candidate application sandbox | 2 vCPU, 2 GiB RAM, 2 GiB writable disk, 128 processes (validate build needs) |
| Database | Separate bounded disposable instance, no public endpoint |
| Build deadline | 120 seconds after sandbox ready |
| Readiness deadline | 30 seconds after app start |
| Tests deadline | 120 seconds total, with published per-group timeouts |
| Entire run | 300 seconds excluding queue; terminate then cleanup |
| Cleanup | 30-second target; quarantine if exceeded |
| Captured logs | 256 KiB per stream; truncation marker |
| Active runs | 1 per attempt, 1 per user; global initially 1 |
| Submission budget | 10 user-initiated runs per day; infrastructure retries excluded; operator-configurable |
| Infrastructure retry | At most 1 automatic retry with backoff; further retries operator/user controlled |
| Network | Default deny egress; only specific run-local service and trusted dependency channels where required |

Global queue/budget limits prevent uncontrolled spending. If limits are reached, new jobs return a safe throttling response; existing results remain available. A provider unavailable before execution yields a retryable infrastructure outcome. Never fall back to unisolated host execution.


