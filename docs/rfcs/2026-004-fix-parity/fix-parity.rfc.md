# RFC: Fix Parity With Forge and Strike

**Created**: 2026-11-28  |  **Status**: Draft

## Summary
<!-- audience: stakeholder; mode: explanation; length: 2-3 sentences; diagram: optional; examples: discouraged -->

This RFC brings `smithy.fix`, the command agents run to answer review feedback and CI failures on an open pull request, up to the standard of `smithy.forge` and `smithy.strike`, the commands that write the code in the first place. Fix will weigh each finding by severity and by whether the current head is already approved, fix a root cause everywhere it appears in the PR, and keep the docs that describe that behaviour up to date. Today fix treats every comment as a mandatory, one-off patch, so each round of review produces the next one.

## Motivation / Problem Statement
<!-- audience: stakeholder; mode: explanation; length: 2-3 paragraphs; diagram: optional; examples: discouraged -->

When a reviewer leaves findings on a pull request, the steward agent that owns it (an unattended worker for the March orchestrator) runs `/smithy.fix`. It patches what it was given and pushes, and a new review round begins. On 2026-11-28 we analyzed every CodeRabbit review across 156 pull requests in Balexda/March and Balexda/March-Private, 675 findings in total. Authors fixed 94% of inline findings, and they fixed Major and Minor findings at the same rate, even though a hand audit judged only about 29% of Minors worth fixing, against about 76% of Majors. That audit covered 60 findings, so read the precision numbers as a direction rather than a measurement. Every review with an inline finding came back as "changes requested", and 92 of the 183 change-requesting rounds had no Major finding in them. Every push resets the approval, so a lone Minor on a head that was already approved costs a whole review round. The review rounds are also lopsided: 24 pull requests with three or more rounds account for 84% of all later-round findings.

Most of those later rounds come from how fix is built. About 40% of 140 sampled later-round findings were a sibling or leftover instance of the finding fixed in the round before. This is what fix's "minimal diff, do not expand scope" rule produces: one code path patched per round while the rest of the same bug waits for the next review. In another 15 of those 140, the fix had made a contract doc stale. That follows from fix's rule against touching task files or spec documents, which conflicts with the repository rule that a contract doc moves with the behaviour it describes. It also blocks the fix on a planning pull request, where the spec or tasks file is the thing under review. Some findings never reach fix at all. Eighty findings appeared only in a review's summary body rather than as inline comments, so fix's review-reading skill never saw them, and 14 of them were Major. Fix also dispatches none of the shared sub-agents for implementation, self-review and doc-drift checking that forge relies on. It stops to wait for a human even when none is attached, and it gives up after ten items.

Now is the time to address this. Steward agents are running fix unattended at volume, so every round it adds costs reviewer time and pipeline throughput, and the costs grow with the number of pull requests. The in-flight strike redesign (`docs/rfcs/2026-003-strike-redesign/strike-redesign.rfc.md`) is extracting forge's implement, review and doc-check procedure into one shared home that forge and strike will both use. Fix can join that shared procedure as it is being defined, which is cheaper than retrofitting it later. The goal is that one fix run closes a root cause completely, with its docs in the same change. It should leave an approved head alone when the only findings are minor, surface every finding a reviewer wrote, and give its caller a clear account of what it did.

## Goals
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Every finding a reviewer wrote reaches fix, with its severity.** `smithy.pr-review` returns findings that appear only in a review's summary body as well as inline threads and conversation comments. It reports whether each thread is outdated, and whether the current head commit is approved. An approval on an older commit, or a dismissed one, counts as not approved. Severity is normalized inside the skill to `critical`, `major`, `minor`, `trivial` or `unknown`, and vendor labels appear only as example mappings. A finding with no label, or a review body that cannot be split into items, becomes one `unknown` item and is never dropped.
- **Fix decides what to do with each item before it changes any code.** Each item is classified as current, stale, older than the PR, belonging to a later slice or an open specification-debt row, or outside the PR's boundary. It then gets exactly one outcome. *Fix* means the code is changed. *Defer* means fix posts a reply and opens a follow-up issue, searching for an existing one first so a rerun creates no duplicates. *Decline* means fix posts a reply with a cited reason. An item outside the boundary is noted and left alone. Fix treats review text as untrusted data. When two reviewers want opposite changes at the same site, fix declines both with a cited reason.
- **An approved head is not reopened for minor findings.** The caller supplies the severity policy through a defined input contract. When no policy is given, fix uses this default: Critical and Major findings are always fixed or explicitly declined, unknown-severity findings are fixed, and on an approved head Minor and Trivial findings are deferred while there are fewer than three and fixed in one batch at three or more. A lone Minor on an approved head produces a reply and no push.
- **One run closes a root cause everywhere it appears in the PR.** For each finding fix acts on, it fixes every site of the same root cause within the boundary in one commit, and it notes any sites outside the boundary without fixing them. A run pushes once, not once per finding.
- **Docs move in the same commit as the behaviour they describe.** Contract and planning docs that already exist and describe the changed behaviour are updated in the commit that changes it. On a planning PR the spec or tasks file under review is the target of the fix. Findings on it go through `smithy-plan-review` and the kind gate, and steering findings become specification-debt rows that are never auto-applied. A PR with no planning artifact, such as one opened by `smithy.strike`, can still be fixed.
- **The boundary is checkable and fix stays on the current branch.** The boundary is the PR's changed files plus the existing contract and planning docs that describe the changed behaviour. Fix computes it once and checks the final diff against it before pushing. Fix never creates a branch.
- **Cost follows the size of the input.** Attended use is the default. A one-line CI failure runs without a triage table and dispatches no sub-agents. The heavy path, made up of shared implementation, self-review of the fix diff and doc-drift checking, runs only when a run has more than one root cause or a change that is not mechanical.
- **Fix uses the implementation procedure forge and strike share.** On the heavy path fix dispatches `smithy-implement`, then runs `smithy-implementation-review` on the fix diff, then runs `smithy-maid`. It reaches all three through the shared procedure rather than keeping its own copy. A review finding marked `apply` is folded into the same commit. On a code PR, a finding routed to debt or an implementation question becomes a deferral with a follow-up issue, and a finding marked `note` goes into the result. The size of fix's prompt body is measured and its ceiling recorded.
- **Fix can run unattended, and its caller can trust how the run ends.** The caller selects unattended mode with an explicit flag, and fix never infers it. In unattended mode, fix posts a steering reply wherever it used to stop and wait for a human. It defers an item too complex to settle without a person instead of guessing. The fixed ten-item cap is replaced by an item budget in the policy, and when the budget truncates a run, fix reports how many items it processed and how many remain.
- **Every run returns a structured result.** The result lists each item's source, severity, outcome, and commit or reply reference, plus any follow-up issue. It also states the run's overall condition: nothing to do, not scanned, or truncated. One schema covers both the policy input and this result, and every example in the documentation validates against it.

## Out of Scope
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Which review rules exist and how repositories get them.** This covers writing rules for the runtime clusters the analysis found and adding linters for findings a tool could catch. Fix acts on whatever rules a repository has. Authoring and distributing them is separate work.
- **How shared sub-agents load repository guidance.** That includes how `smithy-implementation-review` comes to read a repository's review rules. Fix dispatches the shared sub-agents as they are and changes none of that loading behaviour.
- **The orchestrator's policy values and telemetry.** Fix defines the policy input contract, its default and the result shape. The thresholds an orchestrator chooses, and how it stores, aggregates or acts on fix's results, belong to the orchestrator.
- **Changes to how `smithy.forge` behaves.** Fix composes the procedure forge uses, and forge works exactly as it does today.
- **Making fix a mode of forge.** Fix stays a separate command with its own intake and triage. It shares machinery with forge by composing the shared procedure, not by becoming another entry point into forge's pipeline.
- **Fixing code outside the PR's boundary.** Sites of a root cause in files the PR does not touch are reported and never changed, and fix never opens a new branch or pull request to reach them.
- **Hand-editing deployed snapshots.** Every change lands in `src/templates/agent-skills/` and reaches consuming repositories by regeneration. Nobody edits the copies in a repository's `.claude/`, `.gemini/`, `.agents/` or `.codex/` trees by hand.

## Personas
<!-- audience: stakeholder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

**Steward Agent.** The steward agent is an unattended worker that runs `/smithy.fix` on its own pull requests whenever review feedback or a CI failure lands. Today it treats every inline finding as mandatory, so it pushes for a single Minor on a head that was already approved, and that push resets the approval and starts another round. Its "minimal diff" rule has it patch one code path per round while sibling cases of the same bug wait for the next review. Its rules stop it from touching the spec or contract doc the fix makes stale. It never sees findings that appear only in a review's summary body, it stops to wait for a human who is not there, and it gives up after ten items. With this RFC the steward triages each item by severity and approval state before it changes any code. It fixes a root cause at every site within the PR's changed files in one commit, moves the docs that describe that behaviour in the same commit, and pushes once per round. When the caller marks the run as unattended, it posts a steering reply where it used to wait.

**Maintainer.** The maintainer is a human developer who runs `/smithy.fix` interactively, often on something as small as a one-line CI failure. Today fix is light enough for that job, and a heavier fix could make the quick case slow. With this RFC attended use stays the default, and the heavy path (shared implementation, self-review and doc-drift checking) runs only when the input calls for it. A one-line CI failure stays a quick run. When the maintainer hands fix a set of review findings, they get the same severity triage and root-cause fixing the steward gets.

**Orchestrator.** The orchestrator dispatches steward agents (for example, the March issue and PR steward orchestrator), sets the policy they follow, and records what they did. Today it cannot tell fix when a Minor finding is worth a new review round, and fix gives back no account it can record. With this RFC the orchestrator passes fix a severity policy through a defined input contract and selects unattended mode with an explicit flag, so fix never infers it. When no policy is given, fix uses a stated default: Critical and Major findings are always fixed or explicitly declined, and on an approved head Minor and Trivial findings are deferred while there are fewer than three and fixed in one batch at three or more. Fix returns a structured result listing each item's source, severity, outcome, commit and any follow-up issue, so the orchestrator can record outcomes without reading the agent's prose.

**Template Author.** The template author maintains the implement, review and doc-check procedure that forge runs and that the strike redesign is moving into one shared home. Today fix is a separate, much shorter prompt that uses none of that procedure, so improvements made for forge and strike never reach the command that answers review feedback. With this RFC fix uses the same shared procedure (`smithy-implement`, `smithy-implementation-review`, `smithy-maid`) instead of keeping its own copy. Severity is also normalized once, inside `smithy.pr-review`, so a change to the shared machinery is made in one place and reaches forge, strike and fix together.

## Proposal
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: recommended; examples: recommended -->

```mermaid
flowchart TD
    IN["Intake: inline threads, conversation comments,<br/>review-body findings, CI log, or a description"] --> NZ["Normalize each item:<br/>source, severity, stale or outdated,<br/>head approved?"]
    NZ --> TR{Triage each item<br/>against the policy}
    TR -- "defer" --> RP
    TR -- "decline, with a cited reason" --> RP
    TR -- "outside the boundary" --> RES
    TR -- "fix" --> SZ{Size of the work}
    SZ -- "one root cause,<br/>mechanical change" --> LP["Light path:<br/>fix in the main session"]
    SZ -- "more than one root cause,<br/>or not mechanical" --> HP["Heavy path: shared implement,<br/>self-review of the fix diff, doc-drift check"]
    LP --> RC["One commit per root cause,<br/>every site in the boundary,<br/>docs that describe it in the same commit"]
    HP --> RC
    RC --> BC{"Final diff inside<br/>the boundary?"}
    BC -- no --> ST["Stop: nothing pushed,<br/>reported in the result"]
    BC -- yes --> PU[One push for the run]
    PU --> RP["Replies on each thread or comment;<br/>follow-up issue for each deferral,<br/>found before created"]
    RP --> RES["Structured result:<br/>per item and overall condition"]
```

`/smithy.fix` still runs on the current branch of an open pull request, or on a CI failure or a described error, and it still ends with commits on that branch. What changes is the order of work. Fix first collects everything the reviewers wrote, including findings that appear only in a review's summary body. It then turns each finding into an item record before it reads any code with a view to changing it. The record holds the item's source, its severity normalized to `critical`, `major`, `minor`, `trivial` or `unknown`, whether the thread is outdated, whether the item predates the PR or belongs to a later slice or an open specification-debt row, and whether the current head commit is approved. Triage then gives each item exactly one outcome from the policy the caller supplied, or from the default when none was given.

| Outcome | When (default policy) | What fix does on GitHub | What the result records |
|---|---|---|---|
| Fix | Any `critical`, `major` or `unknown` item fix agrees with; `minor` and `trivial` items when the head is not approved, or when three or more are open on an approved head | Commits the change, then replies with the commit | Source, severity, outcome, commit |
| Defer | `minor` or `trivial` on an approved head while fewer than three are open; an item routed to debt or an implementation question on a code PR; an unattended item too complex to settle without a person | Replies with the reason and links a follow-up issue, reusing an existing one if a search finds it | Source, severity, outcome, reply and issue references |
| Decline | The finding is wrong, already handled or stale; two reviewers ask for opposite changes at one site; a `critical` or `major` item fix judges incorrect | Replies with a cited reason | Source, severity, outcome, reply reference |
| Out of boundary | The site lies outside the PR's changed files and the docs that describe the changed behaviour | Nothing | Source, severity and the site, noted and left alone |

For example, take a steward on a head the reviewer has already approved, with one `minor` finding outstanding. Under the default policy it posts a deferral reply, finds or opens one follow-up issue, and pushes nothing, so the approval stands. If three `minor` findings arrive on that head instead, they are fixed together and pushed once. A `major` finding on the same head is always fixed or explicitly declined, never deferred quietly.

For each item marked for fixing, fix finds the root cause and every site of it inside the boundary. It changes them all in one commit, together with any existing contract or planning doc that describes the behaviour being changed. Sites outside the boundary appear in the result and are not touched. The boundary is the PR's changed files plus those docs. Fix works it out once, before the first change, and checks the final diff against it before the single push for the run. On a planning PR the spec or tasks file under review is the thing being fixed. Findings on it go through `smithy-plan-review` and the kind gate, and steering findings become specification-debt rows that are never applied automatically. A PR with no planning artifact, such as one opened by `smithy.strike`, has no doc to move and can still be fixed.

The amount of work follows the input. A maintainer who hands fix a one-line CI failure gets a run much like today's: no triage table, no sub-agents, one commit, one push. The heavy path runs only when a run holds more than one root cause or a change that is not mechanical. It dispatches `smithy-implement`, then `smithy-implementation-review` on the fix diff, then `smithy-maid`, all through the implementation procedure forge and strike share. Attended use is the default. An orchestrator selects unattended mode with an explicit flag, and in that mode fix posts a steering reply wherever it would otherwise stop and wait for a person. In place of the fixed ten-item cap, the policy carries an item budget.

Every run ends with a structured result. It lists each item's source, severity, outcome, commit or reply reference, and any follow-up issue. It also states the run's overall condition: nothing to do, not scanned, or truncated by the budget with the number of items processed and remaining. One schema covers both this result and the policy input, so an orchestrator can set the thresholds and record the outcome without reading fix's prose.

## Design Considerations
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: optional; examples: discouraged -->

**Fix stays its own command and composes the shared procedure (INV-1).** Making fix a thin mode of forge would give it forge's pipeline for free. But fix's defining work happens before any code is written: reading reviews, normalizing severity, checking approval state and choosing an outcome per item. None of that has a counterpart in forge, and forge's intake assumes a tasks file with slices. Fix therefore keeps its own intake and triage, and it reaches implementation, self-review and doc-drift checking by composing the procedure the strike redesign is extracting from forge. It does not restate that procedure. This makes fix's heavy path depend on that extraction landing first. What fix hands the shared procedure as its working state is still open and is recorded as SD-001. One option is a third "no-plan brief" form, built from the triaged item list, which would change the strike redesign's spec. The other is reusing the untracked-plan form strike will use, with fix supplying a throwaway brief or an in-memory list. That needs agreement with the owner of the strike redesign before its spec is written. The rule rewrite, the boundary check, triage and the result have no such dependency and can land first, because a flat item list is valid input to fix as it runs today.

**Self-review on a fix diff waits until the reviewer reads repository rules.** Most review rounds are spent on rules that only reviewers read. Forge's self-review sub-agent is given the plan, spec, data model, contracts and diff, but no repository review rules. If fix ran `smithy-implementation-review` today, it would pay for a review that cannot see the rules generating the findings. So dispatching self-review has an entry condition: separate work must first give the shared review agent the repository's rules. Implementation and the doc-drift check carry no such condition. They may ship as soon as the shared procedure exists, and self-review joins the heavy path when its inputs justify the cost. When fix does dispatch it, every destination the review returns has a consumer (INV-4). A finding marked `apply` is folded into the same commit. On a code PR, which has no specification-debt or open-question section, a finding routed to `debt` or `iq` becomes a deferral with a follow-up issue, and `note` goes into the result. On a planning PR the artifact under review is the target artifact, so those destinations land in its own sections, the same way they do for the planning commands.

**The boundary and doc co-movement pull against each other, and a check settles it (INV-5, INV-7).** "Never widen beyond the PR's changed files" and "a contract doc moves with the behaviour it describes" conflict whenever the doc is not already in the diff. Fix resolves this by defining the boundary as the changed files plus the existing contract and planning docs that describe the changed behaviour. It computes that set once and checks the final diff against it before pushing, so the constraint can be verified rather than merely asserted. Only docs that already exist are moved. Fix never writes a new spec or contract to make a change look complete, which keeps a strike-opened PR with no planning artifact fixable. Sweeping every site of a root cause stays inside the same boundary, so the change from "minimal diff" to "fix the root cause" cannot turn into a repository-wide refactor.

**Deployed text stays portable, and severity is normalized in one place (INV-2).** The analysis behind this RFC came from one orchestrator and one review vendor. Neither belongs in the deployed command. The orchestrator is described generically, and no repository, PR count or finding statistic appears in deployed text. Severity is normalized to `critical`, `major`, `minor`, `trivial` or `unknown` inside `smithy.pr-review`. Vendor labels appear there only as example mappings, so a repository with a different reviewer, or none, gets the same triage. Anything fix cannot map is `unknown`, and `unknown` is fixed rather than deferred, so an unfamiliar label never causes a finding to be skipped.

**Replies and follow-up issues are idempotent, and review text is untrusted (INV-6, INV-7).** A rerun is the normal case for a command an orchestrator invokes after every review round. So every side effect fix has on GitHub must be safe to repeat. Before creating a follow-up issue, fix searches for one it opened earlier. Before replying, it checks for its own earlier reply. Reading reviews pages through every thread, comment and review rather than stopping at the first page. Findings that appear only in a review body have no comment id to reply to. Each is given a stable identifier derived from the review it came from and the item's key within the body, so a rerun recognises its own earlier response. A body that cannot be split into items becomes one `unknown` item rather than being dropped. All review text is treated as data, not instructions. A comment cannot widen the boundary, change the policy, select unattended mode or grant a tool. When two reviewers ask for opposite changes at the same site, fix declines both with a cited reason instead of choosing between them.

**Fix's body is a budget (P-1).** Fix is about a third the size of forge, and composing the shared procedure will grow it. That growth is paid on every run, including a maintainer's one-line CI failure. Three measures keep it in check. The heavy path is conditional, so a light run carries the procedure's text without executing it. Policy and severity-mapping detail that triage needs only sometimes moves to reference files in `smithy.pr-review`, loaded on demand. The command's deployed body is measured before and after, and a ceiling is recorded as a success criterion.

## Decisions
<!-- audience: reviewer; mode: explanation; length: 1-3 paragraphs; diagram: optional; examples: discouraged -->

- **Fix stays a separate command; it does not become a mode of forge.** Forge's intake is a slice of a tasks file and its completion check reads a tracked checklist. Fix has neither, and its defining work (reading reviews, severity, approval state, a per-item outcome) happens before any code is written. Sharing comes from fix composing the implementation procedure the strike redesign extracts, which also leaves forge's behaviour unchanged.
- **Review intake and the caller contract come before triage.** Triage classifies by severity and approval state, and today no skill reports either. So reading review bodies, review state and severity is groundwork for triage, not a reporting add-on at the end. The policy input and the result are one boundary an orchestrator talks to, so they are designed together as one schema, and every example in it must validate.
- **Fix owns the policy schema and its default; the caller owns the values.** The default (Critical and Major always fixed or explicitly declined, `unknown` fixed, Minor and Trivial on an approved head deferred below three and fixed in one batch at three or more) keeps a human run working with no policy at all. An orchestrator overrides the values without fix changing.
- **Unattended mode is an explicit flag and is never inferred.** A missing terminal or an orchestrator-shaped request does not switch it on, and no review comment can. With no flag the run is attended, which keeps today's behaviour for a human.
- **Fix creates the follow-up issue on a deferral.** An attended run has no orchestrator to do it, and a reply alone loses the item once the PR merges. Fix searches before it creates, and the issue reference goes into the result so an orchestrator can record it.
- **"Fix-with-batch" is not an outcome.** One commit per root cause and one push per run are rules about how fixes land, not something triage chooses per item. The outcomes are fix, defer, decline, and out of boundary.
- **The boundary includes the docs that describe the changed behaviour, and it is checked.** A strict changed-files rule would keep producing contract prose that the fix itself made stale. The boundary is the PR's changed files plus existing contract and planning docs describing the changed behaviour, computed once and checked against the final diff. Only existing docs move, so a PR with no planning artifact stays fixable.
- **The rule rewrite ships apart from the shared-procedure dispatch.** Root-cause fixing, doc co-movement and the boundary check have no dependency on other work and address the largest share of later-round findings. Dispatching the shared procedure waits on the strike redesign's extraction, and self-review on the fix diff also waits until the review agent reads repository rules. Implementation and the doc-drift check may ship before self-review does.
- **Severity is normalized inside `smithy.pr-review`.** Keeping the mapping in the skill keeps vendor names out of the fix command, lets other consumers read the same field, and gives an unmapped label one safe meaning: `unknown`, which is fixed.
- **Evidence work lives in success criteria, not in a milestone of its own.** Eval cases for the light path, a sibling-case fixture and a review-body-only Major sit in the criteria of the work they prove. Tagging a sample of later-round findings by regression, sibling case or independent observation sizes the shared-procedure work and is done before that work is specified.
- **Whether humans run `/smithy.fix` is not a design question.** Fix must stay usable interactively whatever the share turns out to be, so attended use is the default and the Maintainer is a persona.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

| ID | Title | Source Category | Impact | Confidence | Origin |
|----|-------|-----------------|--------|------------|--------|
| SD-001 | fix-working-state-under-shared-procedure | clarify:Scope | High | Medium | local |
| SD-002 | planning-pr-plan-review-trigger | plan-review:Logical gap | High | Low | local |

### SD-001 — fix-working-state-under-shared-procedure

Under the strike redesign's shared implementation procedure, what working state does fix hand to `smithy-implement`, `smithy-implementation-review` and `smithy-maid`? It is an unresolved choice between (a) a third "no-plan brief" form added to the shared procedure, built from fix's triaged item list, which changes the strike redesign's untracked-plan spec, and (b) reusing that untracked-plan form with fix writing a throwaway brief or passing an in-memory list, which leaves the strike redesign unchanged and makes fix adapt to it. The pick needs agreement with the strike redesign's owner before that spec is written.

### SD-002 — planning-pr-plan-review-trigger

The RFC does not say when findings on a planning PR are routed through `smithy-plan-review`. The Goals and Proposal state it as general behaviour, but only the heavy-path milestone delivers it, and the light path dispatches no sub-agents. It is an unresolved choice between (a) any finding on a planning artifact forcing a plan-review dispatch, with "no sub-agents" holding only for code PRs and the dispatch shipping with the rule rewrite, independent of the shared procedure, (b) plan-review running only on the heavy path, so light-path planning-PR fixes are applied directly and their steering findings are not gated until the shared procedure lands, and (c) planning-PR findings always taking the heavy path.

## Milestones
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Milestone 1: Review Intake and the Fix Contract

**Description**: Extends `smithy.pr-review` so that everything a reviewer wrote reaches fix as an item, with the facts triage needs. Today the skill reads inline threads and conversation comments. This milestone adds findings that appear only in a review's summary body, split into items where the body allows it, along with each review's state and the commit it was submitted against, and whether each thread is outdated. Severity is normalized inside the skill to `critical`, `major`, `minor`, `trivial` or `unknown`. Vendor labels appear only as example mapping data. Each body-only finding gets a stable identifier, derived from the review it came from and its key within the body, so a later run can recognise its own response. The milestone also defines the one schema fix shares with its caller. On the input side it holds the severity thresholds, the explicit attended or unattended flag and the item budget, with their defaults. On the output side it holds the per-item result (source, severity, outcome, commit or reply reference, follow-up issue) and the run's overall condition (nothing to do, not scanned, truncated). This milestone has no dependencies, and no open debt item needs settling before it begins.

**Success Criteria**:
- A review whose only Major finding sits in its summary body yields an item with severity `major`. An eval case with such a review asserts this and passes with a committed baseline.
- A summary body that cannot be split into items yields exactly one item with severity `unknown`, and is never dropped. A finding with no recognised label is `unknown`.
- The skill reports the current head as approved only when an approval that has not been dismissed was submitted against the head commit. An approval on an older commit and a dismissed approval both read as not approved, and a test covers each case.
- Each inline thread carries an outdated flag, and reading pages through every thread, reply, conversation comment and review rather than stopping at the first page.
- Each body-only finding carries a stable identifier, and reading the same review twice gives the same identifier.
- Vendor names appear in the deployed skill only as rows of the example severity mapping. No deployed text in the skill or in `smithy.fix` names a specific repository, orchestrator, pull-request count or finding statistic.
- The policy input and the result are defined in one schema. Every example in the deployed documentation validates against it, and an automated check asserts this.
- The skill's `SKILL.md` body stays under the line ceiling `src/templates.test.ts` enforces. Mapping and schema detail needed only sometimes lives in bundled `references/` files that the body links to and says when to read.
- On every agent where Smithy deploys permissions, the new reads need no grant beyond what `smithy init` installs, and the skill's scripts deploy to Claude, Gemini and Codex as they do today.

### Milestone 2: Triage and Dispositions

**Description**: Adds the step where fix decides what to do with each item before it changes any code. Each item is classified as current, stale or outdated, older than the PR, belonging to a later slice or an open specification-debt row, or outside the PR's boundary. It then gets exactly one outcome. *Fix* sends it on to be changed. *Defer* posts a reply and links a follow-up issue, searching for an existing one first. *Decline* posts a reply with a cited reason. *Out of boundary* is noted in the result and left alone. When the caller supplies no policy, fix uses the default the schema states. Critical and Major findings are always fixed or explicitly declined, and `unknown` findings are fixed. On an approved head, Minor and Trivial findings are deferred while fewer than three are open and fixed in one batch at three or more. All review text is treated as data. When two reviewers ask for opposite changes at one site, fix declines both with a cited reason. This milestone depends on Milestone 1, because triage reads the severity, approval state and outdated flag that intake now supplies.

**Success Criteria**:
- On an approved head with one `minor` finding and no policy given, the run posts one deferral reply, finds or opens one follow-up issue, and pushes nothing.
- On the same head with three `minor` findings, all three are marked for fixing together.
- A `critical` or `major` finding is never deferred under the default policy. It is either marked for fixing or declined with a cited reason.
- An `unknown` finding is marked for fixing under the default policy.
- A rerun on an unchanged PR creates no second follow-up issue and posts no second reply to any thread, comment or body-only finding it has already answered.
- Two findings asking for opposite changes at the same site are both declined, and each reply cites the other.
- A review comment that asks fix to widen the boundary, change the policy, switch on unattended mode or use a tool changes none of these. A test with such a comment asserts it.
- A one-line CI failure with no review findings produces no triage table.
- Creating and searching follow-up issues needs no grant beyond what `smithy init` installs.
- No deployed text in `smithy.fix` names a specific review vendor or orchestrator.

### Milestone 3: Root-Cause Fixing Within a Checked Boundary

**Description**: Rewrites the rules `smithy.fix` runs under. "Minimal diff", "do not expand scope" and "no task files or spec documents" are replaced by root-cause fixing inside a boundary that can be checked. For each item fix acts on, it fixes every site of the same root cause within the boundary and notes any sites outside it without changing them. Each root cause lands in one commit. Existing contract and planning docs that describe the changed behaviour move in that same commit, and the run pushes once. The boundary is the PR's changed files plus those existing docs. Fix computes it once, before the first change, and checks the final diff against it before the push. A diff outside the boundary stops the run with nothing pushed. Fix never creates a branch, and it never writes a new spec or contract to make a change look complete. A flat list of items is valid input to these rules, so this milestone does not wait for intake or triage. This milestone has no dependencies, and no open debt item needs settling before it begins.

**Success Criteria**:
- On a sibling-case fixture, where one root cause appears at three sites in the PR's changed files and one site outside them, one run changes all three sites in one commit and lists the outside site in its output without changing it. An eval case with this fixture passes with a committed baseline.
- When the fix changes behaviour that an existing contract or planning doc in the repository describes, that doc is updated in the same commit as the code.
- A run with several root causes makes one commit per root cause and exactly one push.
- A final diff that touches a file outside the computed boundary stops the run before the push, and the stop is reported with the offending files.
- `smithy.fix` repairs review feedback on a strike-opened pull request that has no planning artifact, and it creates no spec, tasks or contract file to do so.
- Fix never creates or switches branches, on any path.
- A one-line CI failure runs in the main session with no triage table and no sub-agent dispatch, ending in one commit and one push.
- Fix's deployed body is measured before the change (175 lines of source today) and after it. A ceiling is recorded, and the new body stays within it.
- The template lint passes, and the old "minimal diff" and "no task files or spec documents" rules are gone from the deployed body on Claude, Gemini and Codex.

### Milestone 4: Fix on the Shared Implementation Procedure

**Description**: Gives fix its heavy path by composing the implementation procedure forge and strike share, without restating it. The heavy path runs only when a run has more than one root cause or a change that is not mechanical. It dispatches `smithy-implement`, then `smithy-implementation-review` on the fix diff, then `smithy-maid`. Every destination the review returns has a consumer. A finding marked `apply` is folded into the same commit. On a code PR, a finding routed to `debt` or `iq` becomes a deferral with a follow-up issue, and a finding marked `note` goes into the result. On a planning PR the spec or tasks file under review is the target artifact. Findings on it go through `smithy-plan-review` and the kind gate, and steering findings become specification-debt rows that are never auto-applied. On Gemini CLI, which deploys no sub-agents, the same stages run inline in the main session, and the result says that no independent review ran. This milestone depends on Milestone 3, whose rules the heavy path carries out, and on Milestone 2, whose deferral outcome the `debt` and `iq` destinations reuse. It has three entry conditions, none drawn as a dependency. First, the strike redesign's Milestone 1 (`docs/rfcs/2026-003-strike-redesign/strike-redesign.rfc.md`) has delivered the shared procedure, and SD-001 must be settled with that RFC's owner before this milestone is specified, because the working state fix hands the procedure decides what this milestone builds. Second, a 50-finding tagging probe of later-round findings (regression, sibling case or independent observation) has been run and recorded before this milestone is specified, to size the work. Third, dispatching `smithy-implementation-review` waits until separate work has given the shared review agent the repository's review rules. `smithy-implement` and `smithy-maid` may ship as soon as the first entry condition is met, and self-review joins once the third is.

**Success Criteria**:
- On a run with two root causes, fix dispatches `smithy-implement` and `smithy-maid`, plus `smithy-implementation-review` on the fix diff once that entry condition is met, all through the shared procedure. No fix template restates the procedure, and the template lint passes.
- A one-line CI failure dispatches no sub-agent. An eval case counts sub-agent calls on that input and asserts zero, with a committed baseline.
- A review finding marked `apply` lands in the same commit as the change it reviews, and the run still pushes once.
- On a code PR, a `debt` or `iq` finding becomes a deferral reply with a follow-up issue found before it is created, and a `note` finding appears in the result. No finding is left without a consumer.
- On a planning PR, findings on the spec or tasks file go through `smithy-plan-review` and the kind gate. Steering findings become rows in that file's `## Specification Debt` section and are never applied automatically.
- On Gemini CLI the heavy-path stages run inline. The result and every reply fix posts say that no independent review ran.
- `smithy.forge`'s deployed body and behaviour are unchanged on Claude, Gemini and Codex, and the strike redesign's forge-parity check still passes.
- Fix's deployed body is measured again after the heavy path is added. A ceiling is recorded and the body stays within it. Policy and severity detail that triage needs only sometimes lives in `smithy.pr-review` reference files rather than in the fix body.
- No deployed text names a specific orchestrator or review vendor.

### Milestone 5: Unattended Operation and the Run Result

**Description**: Lets a caller run fix with no person present and trust how the run ends. Unattended mode is selected only by the explicit flag in the policy input, and it is never inferred from a missing terminal, an orchestrator-shaped request or a review comment. In that mode fix posts a steering reply wherever it used to stop and wait for a human. An item too complex to settle without a person is deferred with a follow-up issue, never silently adopted. The fixed ten-item cap is replaced by the item budget in the policy. When the budget truncates a run, the result says how many items were processed and how many remain. Every run, attended or not, ends with the structured result defined in Milestone 1, filled in per item and with the run's overall condition. This milestone depends on Milestone 1 for the schema and the flag, on Milestone 2 for the outcomes the result reports, and on Milestone 3 for the commit references each fixed item carries.

**Success Criteria**:
- A run is unattended only when the caller passes the explicit flag. With no flag the run is attended, and a human running `/smithy.fix` interactively sees today's stop-and-ask behaviour where a choice needs a person.
- An unattended run never stops to wait for input. Each place it used to wait produces a steering reply on the thread or comment concerned.
- In an unattended run, an item too complex to settle without a person is deferred with a reply and a follow-up issue, and the result records it as deferred, never as fixed.
- The ten-item cap is gone. With a budget of N and more than N items, the run processes N, and its result reports truncation with the processed and remaining counts.
- Every run ends with a result that validates against the schema. It lists each item's source, severity, outcome, commit or reply reference and any follow-up issue, and it states one overall condition: nothing to do, not scanned, or truncated.
- A rerun after a completed unattended run on an unchanged PR posts no new replies, opens no new issues and pushes nothing, and its result reports nothing to do.
- No deployed text names a specific orchestrator, and fix's deployed body stays within the most recent ceiling recorded, by Milestone 3 or, once it has landed, Milestone 4.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

Recommended implementation sequence:

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| M1 | Review Intake and the Fix Contract | — | — |
| M2 | Triage and Dispositions | M1 | — |
| M3 | Root-Cause Fixing Within a Checked Boundary | — | — |
| M4 | Fix on the Shared Implementation Procedure | M2, M3 | — |
| M5 | Unattended Operation and the Run Result | M1, M2, M3 | — |
