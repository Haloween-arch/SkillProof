# Security and privacy requirements

The control plane holds identity and private evidence. The controller can create disposable runtimes. A solution under test may emit arbitrary bytes. Only independent evaluator observations may set test outcomes. The three release modes and prerequisites are defined in [deployment gates](DEPLOYMENT_PLAN.md).

| Boundary | Required control | Verification before restricted release |
|---|---|---|
| Visitor to account | GitHub OAuth state bound to browser, short expiry, fixed callback; rotate secure HttpOnly SameSite session, validate CSRF, revoke on logout/deletion. Use HTTPS loopback configuration. | Incorrect/replayed state rejected; expired session refused |
| Owner to object | Resolve ownership on every lookup and mutation including nested IDs and exports; private/no-store responses | Two-user negative tests and mismatched parent/child IDs |
| Source to runner | Operator-owned reviewed (repo ID,SHA,digest) allowlist, rechecked immediately before build. Refuse mutable refs, arbitrary URLs, unsafe archives, dependency scripts outside reviewed input. | Reject unregistered tuple and altered cache before restore |
| Candidate to infrastructure | Separate app/build and DB per run; no host mounts, socket, privileged containers, control DB, cloud metadata or broad egress. Trusted runner controls entrypoint, cache, image, limits and termination. | Check effective network/resource configuration, cancel and verify all run artifacts destroyed |
| Output to assessment | Authenticated worker, current job fence, expected digests, typed manifest and bounded sanitized observations | Reject stale, conflicting and incomplete results; keep provider prose out of evaluator |
| Defence and sharing | Minimize code excerpts, consent before external transfer, disable model tools, validate citations; escape text and export allowlist only | Check malicious-looking text remains inert, unsupported claims lead to human review, exported bytes exclude private fields |
| Distribution | Separate public starter, open demonstration fixtures and restricted evaluator/reference; release from explicit allowlist | Inspect archive, source history and CI artifacts; withhold release on disclosure |

Local Compose assumes trusted samples. Any future arbitrary-code mode requires an independently reviewed stronger execution boundary and operator sign-off. Keep the trusted endpoint unreachable from browser clients. Use a private, least-privilege worker DB role. Stop dispatch, invalidate outstanding fences, quarantine unconfirmed cleanup and reconcile orphan resources on recovery. Rotate exposed credentials and document incident evidence privately.

Proposed retention maxima: source cache for private submissions seven days, redacted operational logs 30 days, minimal audit events 90 days, backups expire within 30 days. Public curated fixtures follow release version retention. Private assessments and answers persist until owner deletion. Immediately revoke sessions and access on deletion, terminate active jobs, purge artifacts and owned rows, expire backups and reapply deletion records after restoration. Document external model retention before enabling that adapter. Exported files remain with recipients. Owner must approve retention and provider terms before collecting external participant data. No confidential employer material.

Status: design gates only. Provisioning, isolation verification, penetration review, retention enforcement and release sign-off remain pending.
