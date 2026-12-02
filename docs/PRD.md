# SkillProof product requirements

Primary user: a backend developer preparing to explain an AI-assisted work sample. Secondary reader: an engineer reviewing evidence. A timed exercise, portfolio or ordinary CI report may already satisfy the need. Test the incremental value with the Stage 1 interview guide. Task duration, adoption and credibility are hypotheses.

The competition product is a runnable authenticated web flow for SP001. Browse the catalog, open the starter, start a version-pinned attempt, submit an approved exact commit, inspect independent observations, respond to the changed requirement, defend the final code in writing and export a private-by-default report snapshot. Show demo conditions, suite visibility and AI-permitted, unsupervised conditions wherever a result travels. Display provider-assisted feedback separately from executable findings.

The [scope table](../evidence/02-plan/SCOPE_DECISIONS.md) defines P0/P1/P2. Improved GitHub integration and more challenges follow complete SP001. [Test strategy](TEST_STRATEGY.md) specifies public and restricted test packaging. The mandatory contract below applies to both suite types.

## 7. First challenge specification: SP001

**Title:** Fix duplicate order creation. **Difficulty:** Intermediate. **Runtime:** C# / ASP.NET Core with PostgreSQL. **Estimated effort:** 60–120 minutes (hypothesis, not a time limit). No real payment or customer data.

### Starter application

A deliberately flawed order API with a reproducible local setup, database migrations, seeded synthetic data, example requests, public smoke tests, structured sample logs, and instructions. The repository includes a simple service and persistence layer; it does not prescribe the solution architecture. An independently maintained reference implementation demonstrates that all mandatory scenarios are satisfiable.

### Public API contract (proposed, stable within the challenge version)

- `POST /orders`: header `Idempotency-Key` (required, 1–128 printable ASCII characters without whitespace); JSON body `{ "customerId": "uuid", "productId": "uuid", "quantity": 1 }`; quantity must be a positive integer. IDs are synthetic and seeded.
- The key is scoped to customer ID, which is supplied in the request for this synthetic exercise; production authentication is explicitly not assessed.
- First successful creation: HTTP 201 with `{ "orderId": "uuid", "customerId": "uuid", "productId": "uuid", "quantity": 1 }`.
- Repeated request with the same scope, key and semantically equivalent payload: HTTP 200 and the original order ID and fields. Equivalent JSON property ordering does not change identity.
- Same scope and key with a different valid payload: HTTP 409 and no second order.
- Invalid body, missing/invalid key or invalid quantity: HTTP 400, no order written. The challenge README defines seed validation and response schema in full.
- Separate keys or different customer scopes can create separate orders. No real payment side effects are included.
- `GET /health`: HTTP 200 when ready. Test infrastructure checks persisted order rows independently; candidate-reported counts are not authoritative.

### Authored stages

| Stage | Visible requirements | Evaluation |
|---|---|---|
| 1 — Idempotency | Single application instance; sequential duplicate handling; payload conflict; independent keys and customer scopes; invalid requests must not create orders | Independent black-box API assertions plus trusted database observations |
| 2 — Concurrency and restart | Preserve stage 1 behavior; handle concurrent requests with the same key; protect persistence under contention; replay returns the original order after process restart | Stage 1 regression suite, controlled concurrent workload, database state checks, restart/replay scenario |
| Future stage 3 (P1) | Two application replicas sharing a database; preserve all earlier guarantees | Multi-instance routing and verified database state; not required for alpha |
| Defence | Explain the chosen approach, concurrency failure modes, persistence and trade-offs | 3–5 questions; rubric and evidence; no claim of unaided competence |

For stage 2 the published contract should disclose the concurrent workload (initial target 20 simultaneous equivalent requests, with a documented run timeout). Exactly one durable order is required; the initial successful creation returns 201 and the remaining equivalent requests return 200 with the same ID. The test harness must be validated against both flawed and reference solutions, repeated to check flakiness, before publication. Performance requirements beyond this are out of scope for v0.1.

### Acceptance examples

- Same key + same body twice → one persisted order; response IDs match.
- Same key + different quantity → 409, persisted original unchanged.
- Different keys + same body → distinct orders.
- Different customer + same key → distinct orders for valid seeded IDs.
- Invalid quantity or missing key → 400 and no new order.
- Concurrent equivalent requests → exactly one durable row and one shared order ID.
- Restart application, replay valid request → original order ID, no duplicate.

The challenge author may vary fixtures, ordering and inputs in hidden tests but must not add undisclosed requirements. Private test implementation remains inaccessible to participants.


