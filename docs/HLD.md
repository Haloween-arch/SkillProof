# System design

One same-origin application serves the browser experience. The submission record binds the actor, stage, source and suite. The worker owns execution, while the control plane owns authorization, stage advancement and publication. A database transaction commits accepted observations and unlocks the next action.

~~~mermaid
flowchart LR
 Browser --> API[ASP.NET Core + SPA]
 API --> Domain[Attempt and assessment rules]
 Domain --> Store[(Control PostgreSQL)]
 API --> GitHub[GitHub identity]
 Store --> Worker[Leased job controller]
 Worker --> Registry[Approved source manifest]
 Worker --> Eval[Independent evaluator]
 Eval --> App[Disposable order API]
 App --> DB[(Synthetic orders)]
 Eval --> DB
 API --> Defence[Question provider]
 Defence -. consented excerpts .-> Model[Optional OpenAI]
 API --> Passport[Owner export]
~~~

## Submission sequence

~~~mermaid
sequenceDiagram
 actor Developer
 participant API
 participant Store
 participant Controller
 participant Evaluator
 Developer->>API: Submit stage, repo ID, full SHA, request key
 API->>API: Verify attempt owner and sample entitlement
 API->>Controller: Resolve immutable approved source and digest
 Controller-->>API: Verified source reference
 API->>Store: Atomic admission and queued row
 Controller->>Store: Claim lease with fence
 Controller->>Controller: Recheck digest, provision, restore and build
 Controller->>Evaluator: Probe live app and synthetic DB
 Evaluator-->>Controller: Typed independent observations
 Controller->>Controller: Tear down and verify cleanup
 Controller->>Store: Finalize if current fence, unlock if eligible
 Developer->>API: Poll owner-authorized status and results
~~~

## Trust boundaries

~~~mermaid
flowchart TB
 subgraph External
 U[Browser and submitted identifiers]
 M[Optional model response]
 end
 subgraph Control
 A[Authenticated API]
 P[(Private assessment data)]
 end
 subgraph TrustedExecution
 W[Controller and evaluator]
 S[Approved immutable sample archive]
 end
 subgraph Disposable
 C[Build and app]
 D[(Run-local synthetic DB)]
 end
 U --> A
 M --> A
 A --> P
 W -->|restricted job operations| P
 S --> W
 W -->|approved source only| C
 C --> D
 W -->|read observations| D
~~~

The browser and model cannot submit authoritative assertions. Candidate build and runtime receive only synthetic run-scoped data. Read the [execution contract](SRS.md) and [mode gates](DEPLOYMENT_PLAN.md) before enabling dispatch.
