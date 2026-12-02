# Working on SkillProof

Help developers explain observed AI-assisted engineering work. Deliver SP001 end to end before adding challenges. Read the current ticket in docs/ROADMAP.md, its acceptance criteria, the relevant contracts in docs/, and existing code and tests before editing. Stage 1 is discovery evidence. Stage 2 scope governs the competition release. Flag significant conflicts for the owner.

- Work one ticket at a time. Keep domain rules independent of HTTP, persistence and providers. Keep execution outside the web process. Use C# PascalCase for types, camelCase for locals and JSON, snake_case for database names. Match established frontend conventions.
- Prefer small changes and existing components. Keep lock files, SDK pins and image digests reviewable. Explain dependencies, check support, license and compatibility, and run a locked restore before accepting an upgrade.
- Authorize each resource server-side. Use synthetic data, reviewed fixtures and deny-by-default admission. Never pass host credentials into the challenge or put private evaluators or reference solutions in public artifacts. Candidate output and model text cannot set verdicts.
- Run relevant builds, unit and integration tests. For behavior changes exercise the normal API/UI entry point. Use real PostgreSQL for locking, migrations and persistence. Keep fixtures, demo runs and restricted assessment results identifiable.
- Update the affected contract and evidence index as behavior changes. Record observed session settings, commands, exits, failures and commit references. Leave unavailable metadata blank. Never fabricate results.
- Use focused commits such as “feat(SP-01): verify sequential replay”. Review staged contents for secrets and unrelated files. Done means acceptance checks observed, findings resolved or explicitly recorded, docs current and reproducible evidence linked. Report blockers before calling a ticket complete.
