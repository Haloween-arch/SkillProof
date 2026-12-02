# Runnable release and deployment gates

| Mode | Users and inputs | Minimum operating envelope | Gate |
|---|---|---|---|
| A — trusted local development | Maintainer controls source, images and fixtures | Local Compose on loopback, separate control and run DB, pinned entrypoints | Run SP-01/02 controls and clean up on failures |
| B — restricted competition demo | Authenticated user selects only server-approved repo ID, SHA and source digest | Same runnable web release, dedicated worker, read-only approved sample cache; revalidate tuple before every build. Passport export works across machines. | Fresh release smoke, admission denial, abuse caps, ownership tests, teardown and package audit |
| C — arbitrary repositories | Untrusted builds including dependency hooks | Independently reviewed disposable isolation for build and run, deny egress/metadata, per-run DB, external evaluator, kill switch, provider limits and spend cap | Closed. Require containment, cleanup and recovery tests, cost benchmark, privacy terms, operator response rehearsal and owner sign-off |

Distribute tagged source, lockfiles, checksummed sample bundle, demo verifier and local setup/teardown instructions. Include a reviewed public demonstration fix distinct from the restricted reference. Keep private suites and solutions in an access-controlled location. Verify release contents and history before publishing. CI uses only trusted fixtures and no secrets for fork work.

The operator supplies local container capacity and a GitHub OAuth client registered for the documented loopback callback. Bind browser service to loopback by default; keep database and worker private. Separate secret configuration from examples. Bootstrap applies reviewed migrations, seeds one challenge and verifies sample checksums. On startup failure show unavailable dependency and stop dispatch. No simulated success. For rollback stop admission, drain or cancel jobs, restore a compatible database backup, select the previous verified tag, then run the smoke flow before reopening. Reconcile stale leases and orphan resources on startup.

Managed hosting is optional. Benchmark one app with 2 vCPU/2 GiB initial candidate allowance plus separate DB and control-plane headroom before sizing. Verify HTTPS, backups, secret rotation, deletion and budget alerts before any shared host. Model service is optional. Confirm a reviewer can reproduce the released flow with documented credentials/setup and without private fixtures.
