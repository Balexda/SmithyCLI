# Ignite handoff 2 of 4 — Bring `smithy.fix` up to the level of forge and strike (repo: Balexda/SmithyCLI)

Use: `/smithy.ignite <path to this file>` in SmithyCLI.

## The idea

`smithy.fix` is the command agents run to answer review feedback and CI failures on an open PR. It is far simpler than the commands that wrote the code in the first place, and the data says that is where review rounds are being manufactured. Rebuild it on the same shared sub-agents, snippets and rules that `smithy.forge` and `smithy.strike` use, with a triage step that knows about severity and approval state.

## What exists today

`src/templates/agent-skills/commands/smithy.fix.prompt` is 175 lines against forge's 532. It dispatches no sub-agents: no `smithy-implement`, no `smithy-implementation-review`, no `smithy-maid`. Its rules section says: "Minimal diff. Fix the problem, nothing more", "No task files or spec documents. Just fix it", "Do not expand scope", "Keep commits atomic. One logical fix per commit". It caps a run at 10 items and tells the agent to stop and wait for user approval in places where no human is attached. `skills/smithy.pr-review` reads review threads and conversation comments but not findings listed only in a review body, and carries no severity.

## Why now

An analysis on 2026-11-28 of every CodeRabbit (CR) review across 156 pull requests (140 in Balexda/March, 16 in Balexda/March-Private; SmithyCLI's own PRs were not included) found:

- 675 findings. By CR's own label: 37% Major, 58% Minor. In a 60-finding hand audit about 78% were real and about 43% worth fixing (Major about 76% worth fixing, Minor about 29%). The sample is small; treat per-cluster precision as directional.
- Every review with an inline finding came back CHANGES_REQUESTED. 92 of 183 change-requesting rounds contained no Major finding.
- Authors (steward agents running `/smithy.fix`) fixed 94% of inline findings, Major and Minor alike. Each push stales the approval and starts another round.
- 24 PRs with three or more finding rounds hold 84% of later-round findings. About 40% of 140 sampled later-round findings were a sibling or leftover case of the previous finding.
- Four runtime clusters with no written rule anywhere hold 76 of 166 Majors: lifecycle/state-machine predicates, races across `await`, restart durability, Git/GitHub semantics. A fifth, specs that leave failure/retry/timeout behaviour undefined, adds 18 Majors (50 findings).
- Rules that do exist (timeouts, failure masking, contract drift, test tags, telemetry) are read by reviewers only. Forge's self-review sub-agent receives the plan, spec, data model, contracts and diff, and no repository review rules.
- About 17% of findings were mechanically checkable; none of the three repos had a linter (March gained one in Balexda/March#755).

Specific to fix:

- "Minimal diff / do not expand scope" produces fix ladders. Example pattern: a steward-identity check added one code path per round; a launch race rewritten three times.
- "No task files or spec documents" contradicts two things: on a planning PR (cut, mark, render) the tasks or spec file is the thing being fixed, and repository rules require a contract doc to move with the behaviour it describes. 15 of 140 sampled later-round findings were contract prose that the fix itself had made stale.
- Fix treats every finding the same. It has no notion that a reviewer has already approved the head, so it pushes for a single Minor and restarts the review.
- 80 findings appeared only in review bodies and never reached the agent; 14 were Major.

## Proposed milestone shape (for ignite to challenge)

1. **Triage.** Classify each item before touching code: source, reviewer severity (CodeRabbit: Critical/Major/Minor/Trivial), whether the current head is approved, and whether the comment is stale, predates the PR, or belongs to a later slice or an open debt row. Outcomes: fix, fix-with-batch, defer with a reply and a follow-up issue, decline with a cited reason. The *thresholds* (for example "defer one or two Minors on an approved head, fix three or more") are supplied by the caller; fix needs an input contract for that policy and a sensible default when none is given.
2. **Root-cause fixing on shared machinery.** For items to fix: find every site of the same root cause within the PR's changed files and fix them in one commit; move contract and planning docs that describe the changed behaviour in the same commit; dispatch `smithy-implement` for the change and `smithy-implementation-review` on the fix diff before pushing; run `smithy-maid` for doc drift. One push per round, not one per finding.
3. **Unattended operation and reporting.** Replace stop-and-wait with a steering reply when no human is attached; lift or rework the 10-item cap; surface Major and Critical review-body findings; return a structured result (per item: source, severity, outcome, commit) that an orchestrator such as March can record.

## Constraints

- Still works on the current branch and never widens code changes beyond the PR's changed files; outside them it notes and does not fix. One exception: a contract or planning document that describes behaviour the fix changes is updated in the same commit even when the PR had not touched it, because the fix is incomplete without it.
- Must stay usable interactively by a human on a one-line CI failure; the heavier path should scale with the input, not be imposed on every run.
- Self-review on a fix diff is only worth its cost once the review sub-agent reads repository rules (handoff 3). Sequence accordingly or make the dependency explicit.
- Deployed snapshots in consuming repositories are never hand-edited; changes land in `src/templates` and are regenerated.

## Out of scope

- Which rules exist and how repositories get them (handoff 1).
- How shared facets load repository guidance (handoff 3).
- The orchestrator's policy and telemetry (handoff 4), beyond the input and output contracts fix exposes for them.

## Open questions

- Should fix become a thin mode of forge (same pipeline, different intake) rather than a separate command?
- What share of later-round findings are true regressions versus sibling cases versus independent observations on rewritten code? A 50-finding tagging exercise would size milestone 2. Current read: about 10% regressions, 35–45% sibling or residual.
- Do human-driven sessions use `/smithy.fix` at all? 45% of later-round findings came from PRs not driven by stewards.

## References

- `src/templates/agent-skills/commands/smithy.fix.prompt`, `commands/smithy.forge.prompt`, `commands/smithy.strike.prompt`, `skills/smithy.pr-review/`, `snippets/review-protocol.md`.
