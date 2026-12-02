# Competition architecture decisions

Proposed for the runnable release. The owner-specified P0 capabilities stand. The delivery choices below are subject to the scope approvals.

| Problem | Selected approach and rationale | Alternatives, cost and reconsideration trigger |
|---|---|---|
| Deliver a coherent developer workflow | React/TypeScript/Vite SPA served at the API origin. Tailwind for layout; use shadcn/ui selectively for accessible interactions. | Server-rendered pages reduce tooling but lose SPA continuity. A full component library adds upkeep. Revisit if UI setup consumes the integration budget. |
| Keep rule changes testable | ASP.NET Core modular monolith. Domain owns transitions; application coordinates use cases; infrastructure implements stores and providers; API handles transport. Separate trusted runner process. | A single process exposes host authority to the web tier. Per-module services multiply deployments. Split only on demonstrated scaling or isolation need. |
| Atomic durable dispatch | EF Core/PostgreSQL; create submission and queued execution row in one transaction. Trusted controller leases rows through a narrowly scoped role. | Hangfire plus storage and outbox adds recovery surfaces. In-memory work disappears on restart. Revisit scheduler at sustained backlog or periodic job needs. |
| Show progress | Poll status with revision and backoff; stop on terminal status. | SignalR adds reconnect and group authorization work. Consider if measured polling or latency hurts use. |
| Authenticate and authorize sources | GitHub OAuth session for identity. Demo uses a server-owned public sample registry. GitHub App selected-repository read permissions for future private integration. | PAT entry exposes broad secrets. Full installation flow costs setup and revocation tests. Revisit for individual forks after isolation approval. |
| Code-specific defence | Provider-neutral interface, deterministic evidence-bound questions and human review available locally. OpenAI adapter optional with consent and cap. | Mandatory hosted inference blocks offline operation and introduces per-turn cost. Fixed generic questions miss implementation detail. Revisit after human calibration. |
| Share evidence | P0 private report plus user-initiated standalone, escaped HTML Passport with minimal fields. | Hosted publication requires visibility, deletion, revocation and uptime. Offline copies cannot be recalled. Revisit if owner requires a URL. |
| Run code | Separate local controller handles approved samples. Public deployment may serve control plane only after separate review. | Managed sandbox reduces operations but needs paid capacity and capability validation. Hardened runtime adds compatibility and host hardening work. Per-run VM improves separation but needs image maintenance, networking and lifecycle controls. See deployment gates. |
| Verify and deliver | xUnit for rules and real DB/HTTP integration; Playwright for one complete browser journey; GitHub Actions for trusted release checks. | Browser-only tests make races hard to diagnose; isolated mocks miss database behavior. Expand browser matrix after core release. |

[Compatibility evidence](../evidence/02-plan/TECHNOLOGY_TRADEOFFS.md) · [Owner decisions](../evidence/02-plan/SCOPE_DECISIONS.md)
