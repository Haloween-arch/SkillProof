# Developer experience

Use a compact navigation bar with Challenges and My attempts. Keep one primary action per page. Show version, stage and abbreviated SHA together, with full SHA accessible for copying. Use tables for observed behavior; use text labels alongside color. Keep the consent decision at the moment of data transfer or export.

| Page / purpose | Components and API dependency | Loading / empty / failure | Small screens and accessibility |
|---|---|---|---|
| Landing / explain task | Example workflow, conditions, browse CTA; static | Immediate render; link to catalog; fallback text if assets fail | Single column, meaningful heading |
| Authentication / identify user | GitHub login, consent text; auth flow and users/me | Pending redirect; signed-out CTA; callback error with retry | Focus error summary; named button |
| Dashboard / resume work | Owned attempt list; GET attempts | Loading rows; start first challenge; retry list | Stack cards, semantic links |
| Catalog / choose | One SP001 card; GET challenges | Loading title; no published challenges; retry | Reading order matches visual order |
| Details / decide | Requirements, starter link, disclosed workload; GET challenge, POST start | Loading; unavailable version; preserve page on start failure | Wrap code and place CTA after requirements |
| Workspace / submit | Stage contract, repo selector, full SHA, history; attempt, repository, submissions | Restore pinned attempt; empty history; inline validation or quota wait | Labeled inputs, paste-friendly SHA |
| Progress / track | Current state, cancel, timestamp; GET submission, POST cancel | Initial fetch; queued state; backoff with manual refresh on disconnect | Announce state transitions once; no focus stealing |
| Results / diagnose | Expected/observed rows, suite version; GET results | Pending; no verdict on infra failure; retry or return to workspace | Stack rows with labels; distinguish outcome in words |
| Defence / explain code | Referenced excerpt, question, answer; interview and answers | Loading/resume; first question; preserve draft on error; indicate human review | Associated labels and character count; keyboard submit |
| Report / interpret | Execution, progression, defence and feedback sections; assessment and review request | Generating; incomplete prerequisites link; error with safe trace ID | Descriptive headings; linear reading order |
| Passport / share | Preview exact fields, conditions, confirmation, export; assessment and passport | Preview loading; private until deliberate export; retry failed download | Explain copy persistence before button; accessible standalone HTML |

Test at narrow and wide widths, 200% zoom, keyboard-only navigation and screen-reader announcements. Use predictable focus on route changes, visible focus rings, high contrast, readable tables and reduced-motion preferences. Avoid implied rankings and dashboard metrics without observations.
