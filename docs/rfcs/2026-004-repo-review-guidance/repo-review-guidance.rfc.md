# RFC: Repository Review Guidance for Smithy Facets

**Created**: 2026-11-28  |  **Status**: Draft

## Summary
<!-- audience: stakeholder; mode: explanation; length: 2-3 sentences; diagram: optional; examples: discouraged -->

This RFC has the Smithy facets that implement and self-review code read the review rules a repository has already written down, so a rule written once is followed when the code is written, not only flagged afterwards by an external reviewer. It also gives Smithy's own review the failure modes that external reviewers keep catching but that no repository has written a rule for. Without both, every pull request goes through review rounds that the author's own checks could have prevented, and each extra round costs the operator another push, another wait and another approval.

## Motivation / Problem Statement
<!-- audience: stakeholder; mode: explanation; length: 2-3 paragraphs; diagram: optional; examples: discouraged -->

A repository tells its reviewers what to enforce: a review-rules section in its agent guide, instruction files scoped to particular paths, and review skills. Only the external reviewer reads them. Smithy's sub-agents write and self-review the code before any reviewer sees it, and they get the plan, the spec and the diff but none of those rules. Forge already runs its own implementation review before opening a pull request, and its pull requests still average 4.0 external review findings each, 36% of them Major. Rules the repository wrote about timeouts, failure masking, contract drift, test tags and telemetry are caught after the pull request opens rather than prevented while the code is written. Every catch is a round trip that the author's own checks could have avoided.

The rounds cost more than the findings themselves. Across 156 CodeRabbit-reviewed pull requests in two repositories, every review that left an inline finding came back as "changes requested". That includes 92 of 183 change-requesting rounds that had no Major finding at all. The steward agents running `/smithy.fix` fixed 94% of inline findings, and each fix pushed new commits that invalidated the approval and started another round. 24 pull requests needed three or more rounds and hold 84% of all later-round findings. About 40% of the sampled later-round findings were a sibling or leftover of the finding just fixed. Some of the gap is not about reading rules at all. Four runtime failure clusters hold 76 of the 166 Major findings: state-machine transitions, races across an `await`, durability across restarts, and Git/GitHub semantics. No repository has a written rule for any of the four, and Smithy's built-in review categories do not cover them either. Plans that never define what happens on failure, retry or timeout account for 18 more Majors. Treat these figures as directional rather than precise: the quality estimates come from a hand audit of 60 findings, which judged about 78% to be real and about 43% worth fixing.

This matters now because the steward agents that drive these review loops already run unattended. Every avoidable round is paid for directly in operator time, merge latency and tokens. Repositories that write review guidance get nothing back from Smithy's own facets. The goal: Smithy's own implementation and self-review apply a repository's written rules, and catch the recurring failure modes nobody has written down yet, before the first external review. Repositories with no guidance see no guidance-related change.

## Goals
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Fewer Major findings in the first external review.** First-round Major findings per forge pull request fall from a baseline of about 1.44 to 0.72 or fewer, measured over at least 20 forge pull requests. The target is directional: it is reported, not used as a gate. A secondary measure is the share of pull requests that need three or more review rounds.
- **Repositories with no guidance see no guidance-related change.** In a repository with no review guidance, nothing guidance-related changes in any facet: no rule is read, no rule-violation finding is produced, and the facet reports that it checked and found no rules that apply. If the guidance lookup is missing, outdated or fails, the facet carries on without guidance and says so. A required test locks this in. The built-in failure-mode checks below apply in every repository, guidance or not.
- **One shared answer to "which rules apply to these files".** Every caller uses the same documented lookup. It covers the agent guide's review-rules section and each path-scoped instruction file whose `applyTo` matches. It works for the files a diff changed and for the files a plan intends to change. It returns file paths and section anchors, each with its match reason, audience and size, and never the rule text. It reads the guidance as it stands at the base commit, so a branch cannot weaken the rules it is checked against. It reports a malformed or unrecognised entry as a warning and keeps going.
- **The author applies the rules while writing.** Before it changes code, the implementation facet reads the repository rules that match the files it plans to touch. It applies the rules that are about code and ignores the instructions about how to review.
- **Self-review enforces the rules before the pull request opens.** The implementation-review facet checks the diff against the matching rules and reports each violation with the rule quoted and its file named. It skips instruction files that the repository has excluded from code review.
- **Callers pass the guidance through.** Forge resolves guidance twice per slice: in planned-paths mode before implementation and in diff mode before self-review, and hands each result to the matching facet. Strike and fix pass guidance through the same way.
- **Smithy reviews for failure modes no one has written a rule for.** Implementation review checks state and concurrency against four concrete predicates: a transition out of a terminal state, check-then-act across an `await`, an in-flight result overwriting a newer one, and in-memory state that is not rebuilt after a restart. Plan review and the cut refine checklist both check failure and retry coverage from one shared definition. For every slice that adds a request, write, wait or state change, they confirm that behaviour is defined on failure, timeout, retry and duplicate delivery, and that a slice defining a state machine includes a transition table.
- **Forge runs the repository's own checks.** When a repository declares a lint or check command, forge validation runs it. The command is found through documented discovery rather than hard-coded.
- **The repository stays the only source of its rules.** Facets load rule text from the repository's own files and are scoped to the paths a change touches. Smithy prompts hold no copy of any repository's rules, and read-only facets stay read-only.

## Out of Scope
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Deploying baseline review guidance into repositories, or helping a repository write its rules. This RFC uses whatever guidance a repository already has.
- Redesigning the fix command. Fix only becomes a caller that passes resolved guidance through.
- Following pointers from instruction files to review skills (for example `.github/skills/*/SKILL.md`). Those skills are not read as guidance sources.
- Using `.coderabbit.yaml` inline `path_instructions`, `CLAUDE.md`, or `.claude/rules/` as guidance sources.
- Letting the planning facets (plan, slice, clarify) or plan review consume repository guidance. Plan review gains only the built-in failure and retry coverage check.
- Engineering work on the Codex agent TOML generator. The escaping defect is already fixed and parse-tested in source. Consuming repositories fix it by upgrading, so only an upgrade note remains.
- A guidance graph keyed by rule ID, or a loop that feeds review findings back into rules.
- Copying repository rule text into Smithy prompts, snippets or categories.

## Personas
<!-- audience: stakeholder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Operator or steward agent running forge, strike or fix (primary)**: This is whoever drives a change from slice to merge and pays for every extra review round: another push, another wait for the external reviewer, another approval after the last one went stale. Today forge's own implementation review never sees the repository's rules, so its pull requests still average 4.0 external findings each, 36% of them Major, and the steward fixes nearly all of them one round at a time. With this RFC, Smithy's implementation and self-review apply the repository's written rules and catch the recurring state, concurrency and failure-handling mistakes before the first external review, so fewer pull requests need a third round.
- **Repository maintainer who writes review guidance (secondary)**: This maintainer writes the review rules once, in the agent guide, in path-scoped instruction files and in review skills, and expects every reader to follow them. Today only the external reviewer reads them, so each rule is enforced after the pull request opens instead of while the code is written. With this RFC, Smithy reads the agent-guide review section and the matching path-scoped instruction files in place (review skills are not read in this version), choosing only the ones that match the changed paths, without copying the rule text. A rule written once is followed by the author and checked by Smithy's self-review, except rules in files the repository excluded from code review, which self-review skips; and a repository that writes no guidance sees no guidance-related change.
- **Smithy maintainers (tertiary)**: These are the people who own Smithy's commands, sub-agents and shared snippets. They need one documented way to decide which repository rules apply, instead of each facet improvising its own. With this RFC, the rule lookup and the new failure-mode review categories live in one shared place, written generically so they carry to any repository. That gives maintainers one surface to test, including the required check that nothing guidance-related changes when no guidance exists, and one surface to change later.

## Proposal
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: recommended; examples: recommended -->

This RFC adds four things. The first is a `smithy guidance` CLI subcommand that answers one question: which repository rules apply to these files. The second is a shared way for callers to pass that answer to the facets that write and review code. The third is a set of built-in failure-mode review categories that do not depend on the repository having written anything. The fourth is documented discovery for a repository's own lint or check command in forge validation. The parts can ship separately. The built-in categories and lint discovery do not wait on the resolver, and the resolver changes nothing for a repository with no guidance.

`smithy guidance` sits alongside `smithy status`. It takes a base commit and either the paths a diff changed or the paths a plan intends to change, and it reads the guidance files as they stand at that base commit. Every entry it returns points at guidance content as of that base commit. When the branch has edited or deleted a matched file, the resolver supplies a readable copy of the base-commit version outside the working tree, and the entry points there and says so. Facets read only what the entries point at, never the working-tree copy of a guidance file, so a branch's edits never reach the facet that judges it. Version 1 reads two sources: the agent guide's `## Code Review Rules` section, and every path-scoped instruction file whose `applyTo` globs match one of the given paths. The output is a list of file paths and section anchors, never rule text. Each entry carries the reason it matched, an audience tag derived from the file's `excludeAgent` field (`all`, `reviewer-only` for a file excluded from the coding agent, or `author-only` for a file excluded from code review), and its size in bytes. A malformed glob, an unrecognised `excludeAgent` value or a missing anchor appears as a warning entry and does not stop the run. When nothing matches, the output is an empty list plus a summary line that says guidance was checked and none applies.

An illustrative entry, for a hypothetical repository with an API instruction file marked `excludeAgent: "coding-agent"`:

```json
{
  "path": ".github/instructions/api-handlers.instructions.md",
  "anchor": null,
  "match": "applyTo 'src/api/**' matched src/api/orders.ts",
  "audience": "reviewer-only",
  "bytes": 2140
}
```

Callers resolve guidance and pass paths down; facets never call the resolver themselves. Forge, strike and fix compose one new caller-side snippet. It says how to call the subcommand, what an empty result means, and what to do when the CLI is missing, outdated or exits non-zero: carry on without guidance and say so. Forge calls the resolver with the planned paths before implementation and with the diff paths before self-review. The resolved entries reach `smithy-implement` and `smithy-implementation-review` through one new "Repository guidance" bullet in the shared reference-documents input. Each facet then reads the matching files itself. `smithy-implementation-review` gains a repository-rule-violation category, and each finding in it quotes the rule and names its file. The degraded Gemini path composes the same snippets, so guidance reaches it without a sub-agent.

```mermaid
flowchart LR
  C["Caller: forge / strike / fix"] -->|"base commit + paths"| G["smithy guidance"]
  G --> L["Entries: path, anchor,<br/>match reason, audience, bytes"]
  L -->|"planned paths"| I["smithy-implement"]
  L -->|"diff paths"| R["smithy-implementation-review"]
  I --> F["Facet reads the rule files itself"]
  R --> F
  B["Built-in categories:<br/>state & concurrency,<br/>failure & retry"] --> R
  B --> P["plan-review + cut refine checklist"]
```

The built-in categories cover failure modes that no repository has written down. Implementation review gains a state-and-concurrency category limited to four predicates: a transition out of a terminal state, check-then-act across an `await`, an in-flight result overwriting a newer one, and in-memory state that is not rebuilt after a restart. Plan review and the cut refine checklist compose one new failure-and-retry snippet. For each slice that adds a request, write, wait or state change, it asks what happens on failure, timeout, retry and duplicate delivery, and it asks for a transition table when the slice defines a state machine. Forge's existing lint step gets documented discovery: it runs a check command only when it finds one through that discovery, never a hard-coded one.

## Design Considerations
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: optional; examples: discouraged -->

**Why a CLI subcommand.** Deciding which files apply is glob matching against paths, which is a deterministic computation. A snippet every command inlines would ask each model to evaluate `applyTo` globs in prose, with different results from run to run, and would charge every caller's context for the matching rules (P-1). A resolver sub-agent would spend a dispatch on work with one right answer, and it would not exist on the Gemini path, which runs without sub-agents. A subcommand can be unit-tested against fixture repositories, behaves the same for every agent, and leaves the prompt side with one short snippet that says how to call it and what to do when the call fails.

**Paths, not text.** The resolver returns locations, and each facet reads the rule files in place. That keeps the repository as the single home of its rule text, and no Smithy prompt, snippet or category holds a copy that could drift (INV-1). The cost is a read step in each facet. Size reporting keeps that cost visible: a file with `applyTo: "**"` matches almost every change, so each entry carries its byte count. Facets can then read large, broad files on demand instead of loading everything up front. The same choice keeps the sub-agent contracts small. Guidance is a new input, not a new return field, so no dispatcher picks up an unread signal (INV-4). The one new output that must be visible is the "checked, none apply" summary line, which reports that the check ran even when it found nothing (P-2).

**What `excludeAgent` means here.** The field names GitHub agent identities (`coding-agent`, `code-review`), not Smithy facets, so Smithy does not apply it literally. The resolver turns it into an audience tag. Review facets skip files tagged `author-only`, the ones the repository excluded from code review. Author facets read every matching file, `reviewer-only` included, and apply the rules that describe code, ignoring instructions about how to review. That is how a reviewer-only file still prevents violations at write time without its review-posture instructions steering the author.

**Base commit and untrusted input.** Guidance is read from the base commit so a branch cannot weaken or delete the rules it is checked against. This is a choice made here, not a consequence of INV-7. INV-7 governs other concerns: read-only facets stay read-only and are verified as such, and edits driven by untrusted text stay within the scope the dispatcher bound. Repository guidance is untrusted input in that sense. It can tell a facet what to check or avoid, but it cannot widen what the implementation facet may edit or make a read-only facet write.

**Portability and version skew.** Deployed snippets and categories must work in any repository. They name guidance conventions generically and conditionally ("if the repository has path-scoped instruction files"), never this repository's files (INV-2). The resolver ships in the same release as the prompts that call it, but a consuming repository can still run an older CLI. For that reason a missing subcommand, an unknown flag or a non-zero exit is treated as "no guidance available": the caller proceeds without guidance and says so. A required test asserts that nothing guidance-related changes when no guidance exists; the built-in failure-mode checks still apply.

**Choices left open.** Four choices change what gets built and are recorded as specification debt rather than settled here. SD-001: whether a repository-rule violation carries a fixed "at least Important" floor, or routes through the existing kind × severity table and is raised only when the rule marks itself blocking. SD-002: whether `smithy-maid` and `smithy-scout` consume guidance in v1. SD-003: whether lint discovery falls back to `package.json` `lint*`/`check*` scripts when no command is declared. SD-004: where a repository declares that command.

## Decisions
<!-- audience: reviewer; mode: explanation; length: 1-3 paragraphs; diagram: optional; examples: discouraged -->

- **The resolver is a CLI subcommand, not a snippet or a sub-agent.** `smithy guidance` matches `applyTo` globs in code, where `npm test` can cover it, and it behaves the same on every agent target, including the Gemini path that has no sub-agents. Callers run it through one shared snippet. A matching protocol written out in a snippet would ask an LLM to match globs, and would cost its size in every command that composes it. A sub-agent would cost a dispatch per run and still match by judgment.
- **The resolver returns paths and anchors, never rule text.** Facets read the matched files themselves. This keeps the repository as the only source of its rules, and the cost grows only with the files a change actually touches.
- **`excludeAgent` is read as an audience tag, not as a Smithy facet name.** Its values name GitHub's own agents. Review facets skip files marked `excludeAgent: "code-review"`. The author facet reads every matching file, including ones marked reviewer-only: it applies the rules they state about the code and ignores their instructions on how to review. Reading the flag literally would hand the author almost nothing. In the repositories surveyed, nearly every path-scoped rule file is marked reviewer-only, and that is exactly the gap this RFC closes.
- **Guidance is read as of the base commit.** A branch that edits its own guidance files is still checked against the rules it started from. That holds through consumption: facets read guidance only through the resolver's entries, which point at base-commit content. Guidance text is untrusted input: it informs a facet's judgement but never widens what a facet may edit. Read-only facets stay under the existing before-and-after verification.
- **The built-in failure-mode categories do not depend on the resolver.** State and concurrency, and failure and retry coverage, target clusters that no repository has written a rule for, so they can ship first. Failure and retry coverage is defined once and shared by plan review and the cut refine checklist.
- **The measurable target is first-round Major findings per forge pull request.** The baseline is about 1.44 (4.0 findings at 36% Major), and the target is 0.72 or fewer over at least 20 forge pull requests. Because many changes land in those repositories at once, the figure is reported, not gated. The gate is an evaluation fixture: a planted instruction file and a planted violation, which implementation review must flag with the rule quoted.
- **The Codex agent TOML item becomes an upgrade note.** The escaping defect was fixed in the generator and is covered by a parse test. A fresh deployment from current source produces agent files that all parse. Only deployments rendered by older versions fail, and `smithy update` repairs them.
- **Skill pointers and other guidance sources wait for a later RFC.** The resolver does not follow prose links from instruction files into review skills, because those links cannot be resolved deterministically. It also does not read `.coderabbit.yaml` inline instructions, `CLAUDE.md` or `.claude/rules/`. The host agent already loads `CLAUDE.md`, and inline reviewer configuration would become a second copy of the rule text.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

| ID | Title | Source Category | Impact | Confidence | Origin |
|----|-------|-----------------|--------|------------|--------|
| SD-001 | rule-violation-severity-floor | clarify:Constraints | High | Medium | local |
| SD-002 | maid-scout-guidance-in-v1 | clarify:Scope | Medium | Medium | local |
| SD-003 | lint-discovery-package-json-fallback | clarify:Risks | Medium | Medium | local |
| SD-004 | check-command-declaration-surface | plan-review:Logical gap | High | Low | local |

### SD-001 — rule-violation-severity-floor

Should a repository-rule violation that implementation review finds carry a fixed floor of at least Important, as the original proposal for this RFC suggested? The alternative routes it through the existing review protocol's kind, severity and confidence table, and raises severity only when the rule marks itself as blocking. A floor guarantees that a written rule blocks the pull request. Routing avoids forking the shared severity scale and avoids adding change-requesting rounds, given that 92 of 183 such rounds held no Major.

**Recommendation:** Route through the existing table, and raise severity only when the rule marks itself as blocking. This keeps one severity scale and does not add the Minor-only change requests the data shows are already the biggest source of extra rounds. Not settled because whether every written rule should block a pull request is a policy call for the repository maintainers whose rules these are.

### SD-002 — maid-scout-guidance-in-v1

Should smithy-maid and smithy-scout also read resolved guidance in this RFC, as the original proposal for this RFC suggested, so they can catch documentation and pattern drift? The alternative limits consumption to the implementation and implementation-review facets and leaves maid, scout and plan review as they are. The analysis offers no evidence for drift findings, but the original framing covers every facet. The pick changes what the consumption work touches and tests.

**Recommendation:** Limit consumption to the implementation and implementation-review facets. The evidence is about forge pull requests, and each added consumer costs context before any value is shown. Not settled because the original proposal explicitly named maid and scout, and weighing the breadth of the RFC's thesis against the narrower evidence is a call for its author.

### SD-003 — lint-discovery-package-json-fallback

When a repository declares no lint or check command, should forge's discovery fall back to the repository's `package.json` `lint*` and `check*` scripts, or run only an explicitly declared command? The fallback catches more of the roughly 17% of mechanically checkable findings in repositories that never declare one. It can also run slow or side-effecting scripts, and it helps only npm repositories. Running only declared commands is predictable, but stays silent until a repository opts in.

**Recommendation:** Run only explicitly declared commands. That behaves the same in every ecosystem and never runs a script the repository did not mark as a check. Not settled because it gives up coverage in repositories that never declare a command, and that trade between coverage and running unvetted scripts is a judgement for the people who own the consuming repositories.

### SD-004 — check-command-declaration-surface

Where does a repository declare the lint or check command that forge's discovery runs first? The candidates are a named section or line in the agent guide, found through `smithy guidance`; a frontmatter key on instruction files; or a Smithy-side configuration entry. No convention exists today, and the resolver as proposed returns no command field. The first two would make the check-discovery work depend on the resolver, which the dependency table currently does not show.

**Recommendation:** A named section in the agent guide, reported by `smithy guidance`. That gives one discovery surface that external reviewers can read too, at the cost of making the check-discovery work depend on the resolver. Not settled because it creates a new convention that repositories must adopt, and that convention belongs with the separate work on baseline guidance for repositories.

## Milestones
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Milestone 1: Built-in failure-mode categories

**Description**: Smithy's own review gains the failure modes that external reviewers keep catching and that no repository has written a rule for. This milestone does not depend on any repository guidance. Implementation review gains a state and concurrency category limited to four concrete predicates. Plan review and the cut refine checklist both check failure and retry coverage, taken from one shared definition. Both are written generically and conditionally, so they carry to any repository.

**Success Criteria**:
- The implementation-review categories include a state and concurrency category that names exactly four predicates: a transition out of a terminal state, check-then-act across an `await`, an in-flight result overwriting a newer one, and in-memory state that is not rebuilt after a restart.
- Forge's degraded (Gemini) path composes the same state and concurrency category. A template test confirms that the rendered Gemini forge output contains it.
- Failure and retry coverage is defined in exactly one shared snippet. Plan review and the cut refine checklist both compose that snippet, and neither carries its own copy of the wording. A lint or template test enforces this.
- The failure and retry check states that, for every slice adding a request, write, wait or state change, behaviour is defined on failure, timeout, retry and duplicate delivery, and that a slice defining a state machine includes a transition table.
- The new category and snippet name no specific repository, language or framework. The existing template-portability lint passes.

### Milestone 2: Guidance resolution contract and `smithy guidance` CLI

**Description**: One documented, deterministic answer to "which repository rules apply to these files". A `smithy guidance` subcommand reports the applicable guidance for a set of paths as file paths and section anchors, and never as rule text. Callers learn how to invoke it, and how to read an empty or failed result, from a single caller-side snippet. The v1 sources are the agent guide's `## Code Review Rules` section and the path-scoped instruction files whose `applyTo` matches.

**Success Criteria**:
- `smithy guidance` accepts two input modes: the paths changed since a base commit, and an explicit list of planned paths. Each mode returns the same entry shape.
- Every entry carries a path, an optional section anchor, a match reason, an audience tag derived from `excludeAgent`, and a byte size. A test confirms that the output contains no rule text.
- Instruction files are matched on `applyTo`, including comma-separated glob lists. A fixture test covers a matching file, a non-matching file and a multi-glob file.
- Guidance is read as it stands at the base commit. When the branch has edited or deleted a matched file, the entry points at a readable base-commit copy rather than the working-tree file. A test in which the branch edits or deletes an instruction file shows that the entry's target holds the base-commit content.
- With no guidance present, the command returns an empty list and a "checked, none apply" summary and exits successfully.
- A malformed `applyTo`, an unrecognised `excludeAgent` value or a missing anchor each produce a warning entry, and the command still succeeds. One fixture test covers each of the three cases.
- One caller-side snippet documents how to call the command, what an empty result means, and that a missing, older or failing CLI means carrying on with no guidance and saying so. The degraded Gemini branch composes the same snippet.
- `.github/skills/*` pointers, `.coderabbit.yaml` `path_instructions`, `CLAUDE.md` and `.claude/rules/` are never returned as sources. A fixture test that contains all four confirms this.

### Milestone 3: Facets consume resolved guidance

**Description**: The facets that write and self-review code apply the repository's matching rules, and the callers pass the resolved paths through. Implementation reads the matching rules before it writes code. It applies the rules about code and ignores the instructions about how to review. Implementation review checks the diff against the matching rules, skips files excluded from code review, and reports each violation with the rule quoted and its file named. Forge resolves guidance twice per slice: in planned-paths mode before implementation and in diff mode before self-review. Strike and fix pass guidance through the same way. Fix's part is coordinated with the separate fix redesign. Two questions stay open. Whether maid and scout also consume guidance in v1 is SD-002. How rule-violation severity is set, either a fixed minimum or the existing kind × severity table, is SD-001.

**Success Criteria**:
- The shared reference-documents input carries a single "Repository guidance" bullet that lists each resolved entry's path, anchor and audience tag. Both implementation and implementation review receive it, and neither prompt holds repository rule text.
- Implementation review has a repository-rule-violation category whose findings quote the rule and name its source file. Severity routing follows whatever SD-001 decides.
- Facets read guidance only through the entries they are given. A test in which the branch edits a matched instruction file shows that implementation review applies the base-commit rule, not the edited one.
- Implementation review skips entries tagged as excluded from code review. Implementation reads every matching entry. A fixture test covers both audience tags.
- An eval fixture plants an instruction file and a violation of it. Implementation review reports the violation and quotes the planted rule. This eval is the gate for the milestone.
- A required test confirms that in a repository with no guidance, forge, strike and fix show no guidance-related change (no rule read, no rule-violation finding), and the disclosure says "checked, none apply".
- When the CLI is missing or fails, the caller carries on and discloses that guidance was unavailable. A test covers this.
- Forge calls the resolver in planned-paths mode before implementation and in diff mode before self-review, and passes each result to the matching facet; neither facet calls the resolver itself. Strike and fix pass guidance through using the same snippet. Fix's integration point is recorded as coordinated with the separate fix-command redesign.
- The degraded Gemini inline paths for forge, strike and fix compose the caller snippet and the guidance input. A template test confirms this.
- The pre-change baseline of about 1.44 first-round Major findings per forge pull request is recorded alongside its measurement window. After at least 20 forge pull requests have merged since this milestone shipped, the post-change figure is reported against the 0.72 target, together with the share of pull requests that needed three or more rounds. The figure is reported as directional and is not a gate.
- The scope of SD-002 (maid and scout) is settled before this milestone closes. If they are included, each gains the same guidance input and its own no-guidance test.

### Milestone 4: Deterministic check discovery in forge validation

**Description**: Forge validation runs a repository's own lint or check command, found through documented discovery rather than a hard-coded command. Discovery extends forge's existing Lint validation step. It first looks for an explicitly declared command, wherever SD-004 settles that declaration lives, then, only if SD-003 adopts it, falls back to `package.json` `lint*` / `check*` scripts, and runs nothing when no command is found. This milestone also ships the release and upgrade note for the Codex agent TOML parse defect. The generator is already fixed and parse-tested, so consuming repositories resolve the defect by running `smithy update` on 0.5.16 or later.

**Success Criteria**:
- Forge's Lint validation step documents one discovery order. The order begins with an explicitly declared command, on the surface SD-004 chooses, and ends with "nothing found, nothing run", and includes the `package.json` step only if SD-003 adopts it.
- When a check command is declared on the surface SD-004 chooses, forge validation runs it and reports its result. A fixture test that declares the command on that surface confirms this.
- When no command is discovered, forge validation reports that no repository check was found and continues. A test confirms this.
- Discovery names no specific repository, language or toolchain beyond any step SD-003 adopts. The template-portability lint passes.
- The release notes carry an upgrade note telling consuming repositories that `.codex/agents/*.toml` files rendered by 0.5.15 fail to parse, and that `smithy update` on 0.5.16 or later fixes them.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

Recommended implementation sequence:

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| M1 | Built-in failure-mode categories | — | — |
| M2 | Guidance resolution contract and `smithy guidance` CLI | — | — |
| M3 | Facets consume resolved guidance | M2 | — |
| M4 | Deterministic check discovery in forge validation | — | — |
