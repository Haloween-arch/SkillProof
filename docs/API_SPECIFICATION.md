# Competition HTTP contract

Base /api/v1. Common rules apply to every row. Public endpoints are marked Public. Session means valid HttpOnly cookie. Owner means Session plus a server-side join from resource to current user. Use HTTPS and CSRF token on session mutations. All resource IDs are UUIDs except challenge slug, full lowercase 40-hex sample SHA and numeric GitHub repo ID. Parse JSON with strict types, reject unknown properties and oversized bodies (16 KiB). Lists use an opaque validated cursor and limit 1–100, default 20; return {items,nextCursor}. GET is read-only except the browser OAuth flow. Never trust a caller-supplied user ID.

Errors use {status,code,title,traceId}: 400 invalid syntax/schema, 401 session expired, 403 CSRF/consent/admission policy, 404 missing or inaccessible, 409 conflicting state/key, 422 unknown commit or unsupported semantic input, 429 quota with Retry-After, 503 unavailable provider. Apply these to every affected route. For keyed POSTs require Idempotency-Key (1–128 printable characters); unique by actor, action, resource and key. Replay identical content with original resource, reject changed content with 409. Commit receipt with mutation. Owner reads use private/no-store.

| Method and route | Access | Input / validation | Success response / repeat semantics |
|---|---|---|---|
| GET /auth/github | Public | No return URL; create short-lived state bound to browser | 302 provider |
| GET /auth/github/callback | Public | code, state; single use, expiry, verify provider subject; invalid state 400 | 302 dashboard, rotate session |
| POST /auth/logout | Session | Empty, CSRF | 204 revoke session; expired session 401 |
| GET /users/me | Session | Empty | 200 {id,handle,consentVersion,csrfToken} |
| PATCH /users/me | Session | {consentVersion} must equal current published version | 200 profile; same value harmless |
| DELETE /users/me | Session | Empty; confirm account in UI | 202 {status:Deleting}; revoke session and queue deletion once |
| GET /challenges | Public | cursor,limit | 200 page of {slug,title,difficulty,version} for published versions |
| GET /challenges/{slug} | Public | Published slug | 200 catalog item plus synopsis, requirements, starterUrl, starterSha, sampleChoices and conditions |
| POST /challenges/{slug}/start | Session | Empty, current consent, keyed | 201 {attemptId,version,stage,nextAction} |
| GET /attempts | Session | cursor,limit | 200 page of own attempt summaries with slug, id, stage and status |
| GET /attempts/{id} | Owner | Empty | 200 {id,version,stage,status,requirements,repositoryId,nextAction,revision} |
| PUT /attempts/{id}/repository | Owner | {githubRepositoryId}; must appear in attempt manifest; locked after first submission | 200 {githubRepositoryId}; same binding harmless, conflicting locked binding 409 |
| POST /attempts/{id}/submissions | Owner | {stageNumber,commitSha}; keyed; current stage, allowed tuple, capacity | 202 {submissionId,status,revision,stageNumber,commitSha} and Location; reuse active identical submission, conflicting active run 409 |
| GET /attempts/{id}/submissions | Owner | cursor,limit | 200 page of submission summaries |
| GET /submissions/{id} | Owner | Empty | 200 {id,status,revision,updatedAt,errorClass,cleanupStatus} |
| GET /submissions/{id}/results | Owner | Empty | 200 {status,suiteVersion,commitSha,groups:[{id,verdict,expected,observed}],score}; pending groups empty, unavailable score null |
| POST /submissions/{id}/cancel | Owner | Empty, keyed; final result already committed 409 | 202 {id,status}; accepted cancellation fences late result |
| POST /attempts/{id}/interviews | Owner | Empty, keyed, final mandatory checks passed | 201 {interviewId,status}, 200 for existing active session |
| GET /interviews/{id} | Owner | Empty | 200 {id,status,currentQuestion,priorTurns,mode}; question includes id, text, evidenceRefs |
| POST /interviews/{id}/answers | Owner | {questionId,answer}; current unanswered question, trimmed 1–4000 chars; keyed | 202 {interviewId,turn,status}; conflicting second answer 409 |
| GET /attempts/{id}/assessment | Owner | Empty; 409 until report available | 200 {assessmentId,revision,conditions,commitSha,execution,progression,defence,qualityFeedback,limitations} |
| POST /assessments/{id}/review-requests | Owner | {reason}, trimmed 1–1000 chars, keyed | 202 {requestId,status}; operator may append corrected revision |
| POST /assessments/{id}/passport | Owner | {revision,confirmShare:true}; exact immutable completed revision, keyed | 200 text/html attachment of escaped allowlisted snapshot; replay same bytes; 409 stale revision |

Scope change from preliminary contracts: private installation linking, online visibility mutation, public handle lookup and SignalR have no P0 route. Worker access is internal. For the sample registry, the maintainer owns each repository and authorizes all enrolled demo users to run only the manifest tuples. Login confers no access to personal repositories.
