# Verification strategy

SP001 models a client retrying order creation after an uncertain response. Publish the contract in PRD §7. Starter layout: src/Orders.Api, migrations, fixtures, tests/PublicSmoke, README and dependency lock. Seed two customers and two products with documented fixed UUIDs. Publish the observation schema orders(order_id, customer_id, product_id, quantity, idempotency_key). IDs are UUIDs except quantity (integer) and key (text). Use a fresh DB per group and verify complete rows via evaluator read-only access.

Starter app validates input but inserts a new row on each equivalent replay. Positive control uses a durable unique customer/key constraint and atomic insert-or-read with payload comparison. Preserve freedom to implement an equivalent contract. Keep full reference and restricted suite outside public starter and release history. Public smoke checks health, valid creation and invalid quantity. Public demo evaluator discloses representative cases for every group; restricted evaluator varies synthetic inputs within the same published requirements. Label suite type and digest on every result.

| Control | Expected discriminating observation |
|---|---|
| Always-insert starter | First request creates one row; replay violates stable ID or row count |
| Correct sequential but memory-only replay | Restart loses replay identity |
| Check-then-insert race variant | Coordinated contention reveals inconsistent responses or rows; instrument a controlled test fixture to reproduce the vulnerable interleaving if necessary |
| Reference | All mandatory groups pass, including stage 1 on final SHA |

For each S2 run release 20 prepared clients from a common barrier, await all responses in deadline, observe one 201 plus nineteen 200s, identical ID and one row. Restart only the service; verify original row, ID and payload on replay. Repeat controls on ten clean databases, retain all outcomes including intermittent failures. Ten successes are evidence under these conditions only. A non-discriminating or flaky case blocks publishing that suite.

Build tickets use xUnit rule and HTTP/DB tests. Run integration against real PostgreSQL, check migration from an empty DB, simultaneous admissions, worker interruption, stale result rejection, cancellation/finalization ordering and deletion. Adapter tests cover OAuth state/expiry, unapproved source, provider timeout and invalid evidence refs. Browser test covers login via controlled test identity at test time, full two-stage flow, keyboard defence, report, export and cross-owner denial. Release rehearsal also uses real GitHub login. Inspect exported bytes for private fields and active content. CI cannot receive private assessment fixtures on untrusted PRs. Record exact commands, versions, exits and actual observations; proposed outcomes here are test oracles.
