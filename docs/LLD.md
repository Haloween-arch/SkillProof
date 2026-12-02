# Verification and assessment mechanics

The API validates and stages the immutable approved artifact through the trusted source adapter before queuing. Content-addressed staging has a short expiry so a failed admission cannot leak durable orphan storage. A transaction locks user usage and attempt, checks stage and repository binding, reserves capacity, inserts the submission and its queued execution job. Unique active attempt/user constraints and idempotency receipts handle races. Poll the job table using row locks with SKIP LOCKED. Claim increments its fence and sets lease expiry. A worker heartbeat renews only its own fence. On expiry reconcile and confirm old runtime teardown before provisioning a fresh run.

Lock user → attempt → submission → job to finalize. Check current fence, cancellation, exact suite/source digests and complete observation manifest. Commit typed rows, score, stage transition and release reservation together. Replayed identical terminal digest is harmless. Quarantine conflicting digests. A lost worker response can retry finalization idempotently. Confirm cleanup before publishing results.

~~~mermaid
stateDiagram-v2
 [*] --> Queued
 Queued --> Preparing
 Preparing --> Building
 Building --> RunningTests
 RunningTests --> Finalizing
 Queued --> Finalizing: cancelled
 Preparing --> Finalizing: failure or cancel
 Building --> Finalizing: failure or cancel
 Finalizing --> Passed
 Finalizing --> FailedTests
 Finalizing --> BuildFailed
 Finalizing --> TimedOut
 Finalizing --> Cancelled
 Finalizing --> InfrastructureError
 InfrastructureError --> Queued: one new run after verified teardown
~~~

Cancellation from RunningTests also enters Finalizing. Accept only before terminal commit, increment fence, terminate entire runtime and release quota after teardown. During Finalizing serialize cancellation against terminal commit. Keep the run ordinal immutable across submission retries.

## Assessment workflow

~~~mermaid
flowchart LR
 S1[Sequential checks] -->|all pass| S2[Concurrency and restart]
 S2 --> R[Final SHA reruns S1 and S2]
 R -->|mandatory pass| D[Code-specific defence]
 D --> H[Human review or provisional rubric]
 R --> E[Execution observations]
 E --> A[Private report]
 H --> A
 A -->|owner confirms| P[Redacted Passport]
~~~

Stage 1 group weights: replay 40, conflict 20, scope 20, invalid input 20. Stage 2 concurrency 60, restart 40. Each group earns full weight only when all its assertions pass. Final execution score on the final SHA is 40% S1 and 60% S2. All mandatory checks must pass; completed work therefore shows 100. Lead with failed/observed groups and stage history. Infra errors have no grade. Show stage reached, number of attempts and final regression separately. Code quality feedback is qualitative, cited and reviewable.

Pin the final SHA, suite, rubric and sanitized source excerpt IDs before defence. Ask three written questions: cite the actual changed symbol and its idempotency decision; connect the concurrency outcome to a specific storage operation; connect the restart observation to persistence or a missing case. Optionally ask up to two follow-ups when an answer conflicts with an observation; name the disputed reference. Provide equivalent deterministic questions using manifest-mapped code spans for every approved sample. Bound each excerpt to relevant lines. Without usable evidence mark NeedsReview. Record provider mode.

Provider input is a bounded data envelope; source/comments and answers are untrusted quoted data. No tools, secrets, hidden fixtures or executable actions. Validate strict output objects (reject extra keys):
- Question: {kind:"question", rubricVersion:string, text:string[1..1200], dimension:"correctness"|"reasoning"|"validation", evidenceRefs:string[1..4]}.
- Evaluation: {kind:"evaluation", rubricVersion:string, dimensions:[{id,level:integer 0..4,rationale:string[1..1000],answerIds:string[],evidenceRefs:string[]}], qualityFeedback:[{comment,evidenceRefs}], needsReview:boolean}. Require each allowed dimension exactly once, nonempty valid refs and answer IDs from this session. Cap feedback at three items. Render text escaped.

Level anchors: 0 contradicted by cited behavior; 1 assertion with material error; 2 partly supported explanation; 3 correct and grounded; 4 also identifies a boundary or testable trade-off. Weight correctness 40%, reasoning 30%, validation 30%; compute sum(weight × level/4). Display provisional only for supported complete evaluation, separately from execution. Unsupported claims go to review; operator corrections append a new report revision. A missing response or unverifiable citation yields null. Never infer unaided competence.

Persist each answer before inference. Allow 20 seconds per call and one retry under the configured cap. On failure use deterministic prompts to complete the defence and mark evaluation awaiting human review. Record inputs by digest, prompts/rubric/model versions, mode and exact accepted output; replay stored evidence for the report. Fresh inference may vary. An owner can request correction; no provider output may mutate a test result.
