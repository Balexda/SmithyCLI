# Ignite handoff 3 of 4 — Shared implementation and review facets consume repository review guidance (repo: Balexda/SmithyCLI)

Use: `/smithy.ignite <path to this file>` in SmithyCLI.

## The idea

A repository writes down what its reviewers should enforce. Smithy's own sub-agents, which write and self-review the code before any external reviewer sees it, do not read those rules. Make the repository's review guidance a first-class input to every Smithy facet that implements, reviews or plans, so a rule written once is applied by the author as well as by the reviewer.

## What exists today

- `agents/smithy.implementation-review.prompt` takes eleven inputs: base SHA, slice goal, tasks, reference document paths, changed files, raw diff, target artifact, review note surface, apply scope, and two optional UI items. Repository rules are not among them. Its categories live in `snippets/implementation-review-categories.md` (30 lines).
- `agents/smithy.implement.prompt`, `agents/smithy.plan-review.prompt`, `agents/smithy.maid.prompt`, `agents/smithy.scout.prompt` and `agents/smithy.refine.prompt` likewise take no repository guidance.
- Repository guidance lives in `AGENTS.md` (a `## Code Review Rules` section addressed to reviewers), path-scoped `.github/instructions/*.instructions.md` files with `applyTo` globs, and `.github/skills/*/SKILL.md` review skills. Some instruction files carry `excludeAgent: "coding-agent"`, so the authoring agent is told to skip them.
- `smithy.cut`'s refine checklist has no category for failure, retry or timeout coverage.

## Why now

An analysis on 2026-11-28 of every CodeRabbit (CR) review across 156 pull requests (140 in Balexda/March, 16 in Balexda/March-Private; SmithyCLI's own PRs were not included) found:

- 675 findings. By CR's own label: 37% Major, 58% Minor. In a 60-finding hand audit about 78% were real and about 43% worth fixing (Major about 76% worth fixing, Minor about 29%). The sample is small; treat per-cluster precision as directional.
- Every review with an inline finding came back CHANGES_REQUESTED. 92 of 183 change-requesting rounds contained no Major finding.
- Authors (steward agents running `/smithy.fix`) fixed 94% of inline findings, Major and Minor alike. Each push stales the approval and starts another round.
- 24 PRs with three or more finding rounds hold 84% of later-round findings. About 40% of 140 sampled later-round findings were a sibling or leftover case of the previous finding.
- Four runtime clusters with no written rule anywhere hold 76 of 166 Majors: lifecycle/state-machine predicates, races across `await`, restart durability, Git/GitHub semantics. A fifth, specs that leave failure/retry/timeout behaviour undefined, adds 18 Majors (50 findings).
- Rules that do exist (timeouts, failure masking, contract drift, test tags, telemetry) are read by reviewers only. Forge's self-review sub-agent receives the plan, spec, data model, contracts and diff, and no repository review rules.
- About 17% of findings were mechanically checkable; none of the three repos had a linter (March gained one in Balexda/March#755).

Specific to this handoff: forge already runs `smithy-implementation-review` before opening a PR, and forge PRs still average 4.0 CodeRabbit findings, 36% of them Major. The sub-agent is not weak; it is reviewing without the rules.

## Proposed milestone shape (for ignite to challenge)

1. **A guidance resolver.** One shared, documented way to answer "which repository rules apply to these changed files": the `AGENTS.md` review section, each instruction file whose `applyTo` matches, and the review skills those files point to. Define what the `excludeAgent` values mean for Smithy's sub-agents, what happens when a repository has no guidance, and how much text is passed versus referenced (token cost matters; see the token-savings RFC).
2. **Review facets apply it.** `smithy-implementation-review` receives the resolved rules as an input and gains two categories: *repository rule violations* (quote the rule and its file; at least Important) and *state and concurrency* (transition from a terminal state, check-then-act across an `await`, in-flight result overwriting a newer one, in-memory state with no rebuild after restart). `smithy-plan-review` and the cut refine checklist gain *failure and retry coverage*: for each slice that adds a request, write, wait or state change, is behaviour defined when it fails, times out, is retried or is seen twice; is there a transition table when a slice defines a state machine.
3. **Implementation facets apply it.** `smithy-implement` reads the same resolved rules before writing, so the first draft follows them. `smithy-maid` and `smithy-scout` use them for doc and pattern drift. Callers (forge, strike, and fix per handoff 2) pass the resolver output through.
4. **Deterministic checks alongside.** Where a repository exposes a lint or taxonomy command, forge's validation step runs it; define how a facet discovers such commands instead of hard-coding them. Also fix the generator defect that makes `.codex/agents/smithy-plan-review.toml` fail to parse in every consuming repository, and add a parse check so it cannot recur.

## Constraints

- One source of rule text. Facets reference or load the repository's files; Smithy does not copy rule prose into prompts.
- Works unchanged in a repository with no guidance at all.
- Read-only facets stay read-only.
- Cost: resolved guidance is scoped to the changed paths, not loaded wholesale.

## Out of scope

- Deploying the baseline and helping repositories write rules (handoff 1). This handoff consumes whatever is there.
- The fix command's own redesign (handoff 2), except that it becomes a caller.

## Open questions

- Should the resolver be a snippet every command inlines, a sub-agent, or a CLI subcommand (`smithy` printing the applicable rule files for a diff) that prompts call?
- How should a facet treat a rule the repository marks as reviewer-only?
- Is there a measurable target, for example first-round Major findings per forge PR, that this RFC should commit to?

## References

- `src/templates/agent-skills/agents/`, `snippets/implementation-review-categories.md`, `snippets/review-protocol.md`, `commands/smithy.forge.prompt` (review step around lines 227–272), `commands/smithy.cut.prompt` (refine table).
- Example guidance to resolve against: March's `.github/instructions/` and `.github/skills/march-review-runtime/`.
