# Competition acceptance gates

| Gate | Observable evidence required | Failure disposition |
|---|---|---|
| Trusted verifier | Fresh starter fails named assertions; independent positive control and targeted faulty variants produce predicted outcomes repeatedly | Block stage publication |
| Complete vertical slice | Real login → catalog → pinned attempt → stage 1 failure and repair → changed requirement → final-SHA regression and restart → three referenced answers → report → deliberate Passport export | Record missing P0 as incomplete |
| Security and integrity | Cross-owner requests denied, unapproved SHA refused before build, retries fenced, cleanup confirmed, private files absent from public package, export allowlist checked | Block release of affected mode |
| Usability | Record observed developer and report-reader feedback with permission, including refusals or recruitment gaps | Disclose limits; avoid demand or validity claims |
| Release and automation | Fresh machine/checkout follows tagged instructions, independently reproduces demo, trusted CI run linked, eight lifecycle records audited | Withhold affected completion claims |

See [test strategy](../../docs/TEST_STRATEGY.md) for controls and [deployment](../../docs/DEPLOYMENT_PLAN.md) for mode gates.
