# Understand decision brief

2 December 2026 · Desk research and proposed scope · Owner approval pending

## Problem and audience

Start with backend developers familiar with C# and SQL who recently completed a take-home or are preparing to discuss a work sample. Their proposed job is to show what an AI-assisted change actually survives and explain a decision to another engineer. The immediate beneficiary is the developer preparing that discussion. A reviewer is a secondary reader. Employer purchasing, trust in a portable credential, and the frequency of this problem are open questions.

A timed algorithm problem can reveal reasoning about an algorithm while leaving persistence and changing requirements unobserved. A take-home captures a work product, but a reviewer who sees only a green test screenshot cannot reconstruct which revision ran or what the tests observed. A live interviewer can probe trade-offs but requires synchronous reviewer time. A portfolio plus a competent code review may already solve the problem. These are measurement and workflow trade-offs inferred from the formats. Their prevalence and importance need interviews.

## Competitive evidence

Verified here means documented by the vendor. This review did not independently operate or benchmark these products.

| Source | Documented capability | Implication for SkillProof |
|---|---|---|
| [HackerRank October release notes](https://support.hackerrank.com/articles/9093711123-october-2026-release-notes) and [product walkthrough](https://www.hackerrank.com/blog/how-hackerrank-is-rebuilding-developer-hiring-for-the-agentic-era/) | Candidates use AI on production-style repositories, implement changes and explain their approach in review. | Strong direct overlap, including the explanation step. Realistic tasks plus AI permission are insufficient differentiation. |
| [CodeSignal documentation](https://support.codesignal.com/hc/en-us/articles/16957386089879-Evaluate-test-takers-AI-skills-with-Cosmo) | Assessment owners configure AI assistance. Reviewers can inspect the conversation in the coding report. | AI-visible assessment already exists. Test whether developers value evidence they can produce with their own tools without providing chat history. |

Proposed distinction is the combination of developer control, a rerunnable behavioral check at a named revision, and a defence tied to an observed failure or fix. Neither source establishes exclusivity, demand, hiring validity or competitor feature absence. A repository with a good README and CI is the lowest-cost substitute. Ask what the report adds over that pair before expanding.

## Assessment of the preliminary plans

| Input under docs/ | Competition decision proposed and rationale |
|---|---|
| PRD.md and SRS.md | Keep the SP001 public behavior contract. Treat the 60–120 minute estimate as a recruitment hypothesis. A mandatory pass gate makes a final numeric execution score uninformative. Show individual observations including failures. |
| HLD.md and LLD.md | Keep the evaluator separate from the solution. A single operator can run sequential attempts locally, so network job dispatch, API status streams and a separate web application add little evidence for the initial question. |
| DATABASE_DESIGN.md and ADR.md | Keep PostgreSQL for durable order observations. Use a local report per run for the prototype. Defer the product database, identity, outbox and worker claims until multiple users or asynchronous execution justify them. |
| SECURITY.md and ROADMAP.md | Retain the trusted-local boundary. Split the reference harness out of the scaffold-heavy first sprint. A distributable demonstration using maintainer-owned fixtures can ship before a service can safely accept external submissions. |

## Competition MVP and feasibility

Propose a downloadable, single-operator CLI demo. Developer works in a local IDE with their choice of AI tool. For the competition demonstration the maintainer operates only reviewed, maintainer-owned revisions and synthetic data.

1. Select an exact local commit and run the independently maintained evaluator against a fresh disposable order database. Show the broken starter failing on a repeated order. Check HTTP status, stable order ID, conflicts, validation and row count from outside the application.
2. After sequential checks pass, reveal one fixed change request. Repeat the baseline and issue 20 concurrent equivalent requests. Restart the app against the same database and replay. Expect one creation, one durable row and the original ID. This is an authored progression, with identical requirements across attempts.
3. Write a private local report with commit, suite version, runtime version, each expected and observed result, and infrastructure failures distinguished from application failures. Ask three written questions anchored to the run about the observed behavior, persistence decision and remaining failure mode. Preserve answers for human discussion.
4. Demonstrate a flawed revision and a repaired revision from a clean checkout. Publish setup, a tagged package and reproducible CI checks on trusted fixtures. Record real outputs when those steps happen.

Planning estimate in focused developer-days: one for contract and fixtures, three for evaluator and repeatability, one for report and defence, two for review, clean setup, release and CI. Reserve two more for rework. Actual remaining hours and submission deadline need owner confirmation. If capacity is under nine focused days, first cut packaging polish and use a tagged source release. If the core cannot fit, renegotiate scope before building.

Defer GitHub App/OAuth, public submissions, catalog, recruiter portal and passport. Each adds a separate trust or adoption problem. Reject AI authorship detection and automated defence grading for this entry because the available evidence cannot validate either inference. Fixed requirements reduce authoring and fairness risk compared with generated follow-ups. Public fixture checks support reproducibility but make rehearsal possible.

## Risks and decision triggers

| Risk or assumption | Test or containment | Consequence |
|---|---|---|
| Developers already have adequate evidence, or the task costs more time than it saves | Interview about a specific assessment, existing workarounds and actual time spent. Offer a time-boxed follow-up. | Narrow audience or pivot to a practice exercise if evidence of pain is weak. |
| Reviewer reads a passing run as a hiring endorsement; written fluency affects impressions | Ask a reviewer to interpret a sample report. Separate observed outcomes, self-reported explanations and untested conditions. | Remove ambiguous claims; defer ranking and hiring use. |
| Concurrency checks give false confidence or vary by machine | Plan synchronized starts, repeat on clean databases, compare known faulty and reference revisions, record intermittent outcomes. | Withhold affected verdict until repeatability is demonstrated. |
| Local source/build scripts can access host data; a local report can be edited | Run only maintainer-controlled code in the demo, exclude credentials and personal repositories, provide replay instructions. | External submissions require separately verified isolation. Reports carry no third-party attestation. |
| Learning curve or setup overwhelms signal | Observe a later clean setup and time first meaningful result. Seek C#/SQL users first. | Simplify setup before adding languages or more tasks. |

## Decisions requiring owner approval

Approve or amend the developer-practice audience, trusted local CLI release, single C#/PostgreSQL challenge, and human-reviewed unscored defence. Confirm hours and deadline before committing to scope. The earlier architecture remains preliminary. Stage 2 can plan the contract, validation and cut line once those decisions are recorded. Product demand remains unvalidated.
