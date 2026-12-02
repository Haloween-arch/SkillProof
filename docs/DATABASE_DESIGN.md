# Competition relational design

PostgreSQL stores control data. Each run has a separate disposable order database with its own credentials. Keep source and raw logs in access-controlled temporary storage. Use UUID primary keys, UTC timestamps, explicit foreign keys and revision columns on mutable records. All owner checks follow the join to the attempt owner. Deletion uses a deliberate dependent-first transaction after runtime cleanup.

~~~mermaid
erDiagram
 USER ||--o{ SESSION : authenticates
 USER ||--o{ ATTEMPT : owns
 CHALLENGE ||--|{ VERSION : publishes
 VERSION ||--|{ STAGE : defines
 VERSION ||--o{ ATTEMPT : pins
 ATTEMPT ||--o| REPOSITORY_LINK : binds
 INSTALLATION o|--o{ REPOSITORY_LINK : grants
 ATTEMPT ||--o{ SUBMISSION : receives
 STAGE ||--o{ SUBMISSION : evaluates
 SUBMISSION ||--|{ EXECUTION_JOB : retries
 EXECUTION_JOB ||--o{ TEST_RESULT : observes
 ATTEMPT ||--o| INTERVIEW : opens
 INTERVIEW ||--o{ INTERVIEW_MESSAGE : contains
 ATTEMPT ||--o{ ASSESSMENT : versions
 ASSESSMENT ||--o{ PASSPORT_EXPORT : snapshots
~~~

| Entity | Required fields and constraints | Access and indexes |
|---|---|---|
| users, sessions | Unique GitHub subject, display handle, consent version, deletion state; hashed session ID, user FK, expiry, revocation | Own user only; unique token hash and index on expiry |
| github_installations | Unique numeric provider ID, account ID and revocation timestamp; future private integration | Restricted source adapter; installation alone grants no user entitlement |
| challenges, versions, stages | Unique slug, published version FK; unique (challenge,version), starter SHA/runtime/fixture digests; unique (version,stageNumber), requirement text, suite and rubric digests | Public published projection only; freeze published content and pin attempts |
| attempts, repository_links | User/version FK, current stage, status, revision and final submission; unique attempt link, repo ID, optional installation FK, approved manifest version | Index (user,createdAt,id); immutable repo after first submission; installation required for private-source mode |
| submissions | Attempt/stage FK, full SHA, immutable source and suite digests, status, revision; active job FK | Index (attempt,createdAt,id); partial unique active submission per attempt. Composite ownership constraints ensure stage belongs to pinned version and final submission belongs to attempt |
| execution_jobs | Submission FK, ordinal, expected digests, lease owner/expiry/fence, deadline, state, cleanup and result digest | Unique (submission,ordinal); index (status,leaseExpiry); trusted worker role limited to claim/finalize operations |
| test_results | Job FK, assertion ID, group, verdict, bounded expected/actual, optional private artifact digest | Unique (job,assertion); write only at fenced finalization; owner sees sanitized projection |
| interviews, interview_messages | Unique attempt, matching final SHA/submission, rubric/provider mode, revision; session FK, ordinal, kind, content, evidence refs, optional parent question | Unique (session,ordinal), unique answer per parent; enforce same session; immutable accepted messages |
| assessments | Attempt/final submission, revision, execution, stage outcomes, nullable defence, quality notes, provenance and superseded revision | Unique (attempt,revision); append reviewed correction; owner reads |
| passport_exports | User FK, assessment revision FK, timestamp, payload digest; export receipt key | Composite ownership FK; index (user,exportedAt); reproduce same approved payload on replay |
| receipts, reservations, usage | Unique (actor,action,resource,key), request hash and result reference; unique active user and attempt reservation; unique (user,UTC day) usage | Lock usage and attempt on admission; release reservation only at terminal cleanup |
| review_requests, deletion_requests | Owner, target, state, reason code and timestamps; one active deletion per user | Owner or operator; purge sensitive payloads on deletion |

Use challenge and rubric manifests immutable by digest. Store the revision-specific export template alongside its digest. A Passport contains only challenge/version, abbreviated SHA, public group verdicts, stage reached, review status and conditions. Export replay uses the same template version. Never include raw source, private IDs, answers or logs.

Create job and receipt in the same admission transaction; consume using row-level leasing. Commit final observations, release and stage advancement together. Cap global active jobs under a locked policy row. An expired lease requires cleanup reconciliation before retry. Test uniqueness, FK membership, restart recovery, concurrent admission and deletion against real PostgreSQL. Apply migrations as a deployment role. Rehearse fresh migration and backup restore before shared hosting.
