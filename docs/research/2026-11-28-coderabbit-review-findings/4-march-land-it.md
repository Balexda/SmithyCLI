# Ignite handoff 4 of 4 — Review outcome tracking and configurable landing policy (repo: Balexda/March)

Use: `/smithy.ignite <path to this file>` in March.

## The idea

Expand the legate's "land it" handling from a pass/fail merge gate into something that records what review found and applies a configurable policy to it. Two halves: (1) track defects per PR — count, source, severity, resolution, rounds — so quality-versus-speed decisions are made from data; (2) let a profile configure how findings are handled, for example "on an approved head, one or two Minor findings are filed as follow-up issues; three or more are fixed even though the PR is approved".

## What exists today

- Merge requirements are a per-verb table in `src/herald/profiles/merge-policy.ts` (`approval`, `changesRequested`, `botApproval`, `botApprovers`); forge requires a CodeRabbit approval on the exact head SHA.
- The gate also blocks on review threads owed a response (`needs_response_count`, `src/legate/loop/pure/slice.ts`), independent of the reviewer's verdict. A reply clears it; a fix is not required.
- `src/legate/loop/handlers/babysit.ts` dispatches `/smithy.fix` with `reviewFixMessage` (`src/legate/loop/pure/messages.ts`), which says only "address them and push". There is a per-thread cap of three fix rounds; there is no per-PR cap, so ladders made of new threads never hit it.
- `src/observe/review-bot-comments.ts` and `src/observe/coderabbit-review.ts` observe reviews but do not read a finding's severity.
- Metrics today (`src/observability/loop-metrics.ts`): `march.legate.review.requests`, `.rate_limited`, `.cap_remaining`. Nothing records findings, rounds or resolutions.
- Spec `specs/2026-11-16-014-legate-per-verb-review-requests-and-merge-gates/` is the predecessor work.

## Why now

An analysis on 2026-11-28 of every CodeRabbit (CR) review across 156 pull requests (140 in Balexda/March, 16 in Balexda/March-Private; SmithyCLI's own PRs were not included) found:

- 675 findings. By CR's own label: 37% Major, 58% Minor. In a 60-finding hand audit about 78% were real and about 43% worth fixing (Major about 76% worth fixing, Minor about 29%). The sample is small; treat per-cluster precision as directional.
- Every review with an inline finding came back CHANGES_REQUESTED. 92 of 183 change-requesting rounds contained no Major finding.
- Authors (steward agents running `/smithy.fix`) fixed 94% of inline findings, Major and Minor alike. Each push stales the approval and starts another round.
- 24 PRs with three or more finding rounds hold 84% of later-round findings. About 40% of 140 sampled later-round findings were a sibling or leftover case of the previous finding.
- Four runtime clusters with no written rule anywhere hold 76 of 166 Majors: lifecycle/state-machine predicates, races across `await`, restart durability, Git/GitHub semantics. A fifth, specs that leave failure/retry/timeout behaviour undefined, adds 18 Majors (50 findings).
- Rules that do exist (timeouts, failure masking, contract drift, test tags, telemetry) are read by reviewers only. Forge's self-review sub-agent receives the plan, spec, data model, contracts and diff, and no repository review rules.
- About 17% of findings were mechanically checkable; none of the three repos had a linter (March gained one in Balexda/March#755).

Specific to March: 42 of 91 PRs with inline findings never received a Major finding and still took 61 fix rounds. Of the 94 Minor-only rounds, 62 had one finding and 17 had two; only 9 had more than three. None of this was visible in telemetry — it took a one-off analysis of 156 PRs to find it.

## Proposed milestone shape (for ignite to challenge)

1. **Observe findings.** Herald records each review finding as observation data: reviewer, severity (parsed from the reviewer's own marker, normalised to a small fixed set), round, path class, and whether it was raised on an approved head. Decide how this fits the event-sourced fold: new event types in `src/herald/events.ts` versus enrichment of existing review events, keeping `EventType` low-cardinality.
2. **Track resolution and rounds.** Per PR: rounds, change-requesting rounds, Minor-only rounds, fix pushes, first-review-to-merge time; per finding: fixed, deferred (with issue link), declined, unanswered. Emit at merge as metrics and as attributes on the slice's trace, with a Grafana dashboard. Suggested instruments: histogram `march.legate.pr.review_rounds` (labels `task_type`, `reviewer`, `kind`), counter `march.legate.review.findings` (labels `reviewer`, `severity`, `round` = first|later, `resolution`). Low-cardinality labels only.
3. **Configurable landing policy.** Extend the per-verb merge policy with rules over the tracked data. Minimum set: which severities block; a Minor threshold on an approved head (at or below: reply "deferred", file one follow-up issue, merge; above: one batched fix round); a once-per-PR guard so the sweep's own push cannot restart the ladder; a per-PR cap on change-requesting rounds that escalates to the operator and never auto-merges. Managed through `march profile merge-policy` and the Herald profile registry like the existing rows.
4. **Close the loop with the fix command.** Pass severity, approval state and the chosen policy outcome to the steward in the fix dispatch, and consume the structured per-item result the redesigned `smithy.fix` returns (SmithyCLI handoff 2). Follow-up issues for deferred findings are created with enough context to be forged later in a batch.

## Constraints

- Telemetry stays in lock-step with dispatch: each slice is one trace; new actions emit spans, new failure modes emit errored spans, service-side spans nest as children on the deterministic id.
- The fold is the sole source of state; no side files.
- Reviewer-agnostic: CodeRabbit is the first source, Copilot and Codex must fit the same shape, and a reviewer with no severity marker needs a defined default.
- Policy defaults must reproduce today's behaviour until a profile opts in.
- The reviewer-side half of "Minors do not block" is a CodeRabbit setting (`reviews.auto_approvals.min_blocking_severity: major`), delivered through Smithy's review-guidance setup (SmithyCLI handoff 1). March's policy must behave sensibly with that setting on or off.

## Out of scope

- Writing review rules and reviewer configuration (SmithyCLI handoff 1).
- The fix command's internals (SmithyCLI handoff 2).
- The console's presentation of this data in March-Private, beyond exposing it through existing APIs.

## Open questions

- Is the Minor threshold counted per review round or over all open sub-Major threads on the PR at approval time? The round data above is per round; the gate naturally sees the latter.
- Are deferred findings one issue per PR or pooled per subsystem? Roughly 29% of Minors were judged worth fixing, so they should not be dropped.
- Baseline to beat, from the analysis: forge averages 3.6 CodeRabbit reviews and 1.5 change-requesting rounds per reviewed PR; 50% of change-requesting rounds are Minor-only. What targets should the RFC commit to?
- How is post-merge defect escape measured, so that fewer rounds is not bought with lower quality?

## References

- `src/herald/profiles/merge-policy.ts`, `src/legate/loop/handlers/{babysit,coderabbit-rereview,review-backoff}.ts`, `src/legate/loop/pure/{slice,messages,review-budget}.ts`, `src/observe/{coderabbit-review,review-bot-comments}.ts`, `src/observability/loop-metrics.ts`, `docs/Observability.md`.
- `docs/rfcs/2026-003-issue-triage/` for the existing label and follow-up-issue conventions.
