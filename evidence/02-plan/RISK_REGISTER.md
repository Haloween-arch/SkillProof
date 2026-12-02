# Risk register

The solo maintainer owns each follow-up.

| Risk | Likelihood / impact estimate | Trigger and response |
|---|---|---|
| Schedule or recruitment overrun | High / high | Recruit during Build; review capacity on days 2 and 9. Drop P1 immediately; disclose missing feedback. |
| Arbitrary source reaches runner | Medium / critical | Enforce manifest checks at admission and fetch; stop dispatch on mismatch or missing cleanup proof. External mode closed. |
| False success from a weak oracle | Medium / high | Fail on missing independent DB observation; compare defective controls and repeat concurrent checks before shipping. |
| Identity or Passport exposes private evidence | Medium / high | Cross-user and field allowlist tests; disable export on failure, revoke sessions on deletion. |
| Model mistakes, injection or cost | High / moderate | Minimize excerpts, disable tools, validate refs, cap calls and use deterministic prompts with human review when unavailable. |
| Unusable development environment | Medium / high | First ticket checks SDK, container runtime and fixtures. Pin working versions and rehearse clean setup. |
| Report misread as hiring certification | Medium / high | Label assisted conditions and demo revisions; ask a reader to explain the report; revise ambiguous labels. |
| Hosted cost grows with builds | Unknown / high | Local release by default. Require measured build-minutes, storage, egress, model usage and owner spend ceiling before enabling hosting. |
