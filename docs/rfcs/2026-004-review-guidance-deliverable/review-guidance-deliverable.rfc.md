# RFC: Review Guidance as a Smithy Deliverable

**Created**: 2026-11-28  |  **Status**: Draft

## Summary
<!-- audience: stakeholder; mode: explanation; length: 2-3 sentences; diagram: optional; examples: discouraged -->

This RFC proposes making a repository's automated-review guidance something Smithy deploys, gives sensible defaults, and helps the repository fill in, so that no repository has to write it by hand. It builds on the baseline-deployment spec already drafted, which becomes its first milestone, and adds three things after it: reviewer behaviour defaults, guided writing of the repository's own rules, and signals that tell a repository its guidance has gone stale. Without this work, review guidance in Smithy-managed repositories stays hand-copied or missing, review rounds keep blocking on Minor findings, and the defect classes behind most Major findings stay uncovered by any written rule.

## Motivation / Problem Statement
<!-- audience: stakeholder; mode: explanation; length: 2-3 paragraphs; diagram: optional; examples: discouraged -->

Review guidance is the set of instruction files, review skills, and reviewer settings that tell Copilot, Codex, and CodeRabbit what to look for in a pull request. Today it exists in three states across the repositories Smithy manages. In March it was copied by hand and has gone stale. In March-Private it does not exist: there is no `AGENTS.md`, no `.coderabbit.yaml`, and no instruction file. In SmithyCLI it is the original. Spec 014 (`specs/2026-11-21-014-reviewer-baseline-deployment-and-setup-skill/`) will give every repository a correctly wired guidance layer through `smithy init` and `update`. That layer starts empty, though: the spec sets no reviewer behaviour and gives no help writing the rules a repository actually needs. So the review loop still runs the way it does today. A steward agent running `/smithy.fix` receives a CodeRabbit review, fixes what it is told to fix, and pushes. The push stales the approval, and the next round begins.

An analysis on 2026-11-28 covered every CodeRabbit review on 156 pull requests: 140 in Balexda/March and 16 in Balexda/March-Private. SmithyCLI's own pull requests were not included. The analysis found 675 findings, 37% of them labelled Major and 58% Minor. Every review that carried an inline finding came back as changes requested, and 92 of the 183 change-requesting rounds held no Major finding at all. Authors fixed 94% of inline findings, Minor and Major alike, so each Minor finding cost a full extra round. The rounds also pile up. 24 pull requests with three or more rounds hold 84% of all later-round findings, and about 40% of 140 sampled later-round findings were a sibling or leftover case of the finding before them. The cause is a gap in coverage, not careless reviewers. Four runtime defect classes have no written rule anywhere, yet they account for 76 of the 166 Major findings: lifecycle and state-machine checks, races across `await`, restart durability, and Git/GitHub semantics. A fifth class, specs that leave failure, retry, or timeout behaviour undefined, adds 18 more Major findings among 50 in total. The rules that do exist reach only the external reviewers. Forge's self-review sub-agent gets the plan, spec, data model, contracts, and diff, but no repository review rules. A 60-finding hand audit put about 78% of findings as real and about 43% as worth fixing: about 76% of Majors and about 29% of Minors. That sample is small, so treat the per-class precision as directional. It ranks where to act first but does not measure exact precision.

The timing matters because spec 014 is about to fix the shape of the guidance layer, and two of its promises decide what can come after it. One is that Smithy leaves every byte of `.coderabbit.yaml` outside its own entries unchanged. The other is how uninstall treats what Smithy wrote. If behaviour defaults and guided rules wait until after that layer ships, they would have to be retrofitted against those promises rather than designed alongside them. The evidence is also new: these numbers did not exist before this analysis. They show that a large share of review cost comes from two fixable sources: a blocking threshold that treats Minor findings like Major ones, and defect classes no rule names. Linting is already being handled separately: about 17% of findings were mechanically checkable, and March gained its first linter in Balexda/March#755. The goal is that every Smithy-managed repository gets review guidance that is deployed and current, ships with defaults that let Minor findings stay visible without blocking approval, holds written rules for the defect classes that produce its Major findings, and tells the repository when its guidance has fallen behind.

## Goals
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Every Smithy-managed repository has a deployed, correctly wired guidance layer.** `smithy init`, `update` and `uninit` install, refresh and remove the Smithy-general baseline: the `smithy.*` instruction files, the `smithy-*` review skills, the marked block in `AGENTS.md`, and the owned `knowledge_base` entries in `.coderabbit.yaml`. A repository that hand-copied this guidance can replace its copies with the baseline. A repository that has no guidance gets a working layer it can build on.
- **Minor findings stay visible without blocking approval.** Smithy sets CodeRabbit behaviour defaults, starting with `reviews.auto_approvals.min_blocking_severity: major`. Each default comes with a stated value and a written reason. A default ships only after a trial on real pull requests and a check against CodeRabbit's schema show its intended behaviour; for `min_blocking_severity`, that CodeRabbit approves a head that still has open Minor threads. Success means more pull requests reach approval, not fewer findings.
- **A behaviour default belongs to the repository once it is written.** Smithy writes a default key when it creates the file, or when the operator accepts an offer to add it to an existing file. After that, `init` and `update` never rewrite it. Smithy names every key it inserts in its output and records the key and its value, so `uninit` can tell a key Smithy wrote apart from one the operator changed, and a key the operator removed on purpose apart from one never offered. The operator overrides a default by editing the key, and Smithy leaves the edit alone.
- **A reviewer setting does nothing where that reviewer is not used.** Every Smithy-written setting is inert for a reviewer the repository does not use, so a repository without CodeRabbit gets no CodeRabbit behaviour and loses nothing for the other reviewers.
- **A repository can write rules for the defect classes behind its Major findings.** The `smithy.setup` skill looks at the repository's code and offers rule archetypes from a catalogue seeded from the defect classes that had no written rule. Each archetype names the defect class it targets. The skill writes the adapted rule as an instruction file and records it in the Smithy manifest as Smithy-installed, and it writes nothing when no archetype applies. The catalogue keeps one canonical copy of each archetype.
- **Rule text has one home that every reviewer reads.** Rule prose lives only in instruction files that Copilot, Codex and CodeRabbit can all read. `.coderabbit.yaml` holds mappings and settings only, never rule prose. No archetype names anything that exists only in SmithyCLI, so an adopted rule reads correctly in any repository.
- **Smithy touches only the rules it installed.** Every rule Smithy installs is tracked in the manifest, so `smithy update` and `uninit` know which rule files are Smithy's. A rule the repository wrote itself is never recorded, and no Smithy command edits, moves or removes it. Adopting a rule changes no byte of any baseline-owned file.
- **A repository is told when its guidance has fallen behind.** `smithy update` and the setup skill's check report two things: a default the repository still holds whose recommended value has since changed, and an adopted rule whose source archetype has a newer version. The default report changes nothing, and no new CLI command is added for it. A Smithy-installed rule that nobody has edited is refreshed in place; an edited one is left alone, and its newer version is written to a pending location under `.smithy/` for the operator to reconcile.

## Out of Scope
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **Making Smithy's implementation and review sub-agents read the repository's guidance.** The guidance is written so they can read it later. Wiring `smithy-implementation-review` or any other sub-agent to load it is a separate effort.
- **Changes to how review feedback is answered.** This covers how `/smithy.fix` and steward agents decide which findings to fix, reply to, or decline. It is a separate effort, even though this RFC's gains depend on it.
- **Merge-gate policy and review telemetry.** This RFC adds no rules for when a pull request may merge and no collection or dashboards of review metrics.
- **Building or deploying a linter.** An archetype may point out which parts of its rule a linter could check mechanically. Smithy does not ship, configure or run lint rules.
- **Copilot approval settings and choosing reviewers per repository.** Copilot approvals stay a manual setup step. Smithy does not decide which reviewers a repository uses.
- **Touching rules or settings Smithy did not install.** A rule file absent from the manifest is never edited, moved or removed by any Smithy command, and a behaviour default the repository holds is never rewritten. A changed recommended default is reported, never written back without the operator.
- **Installing archetypes unasked.** An archetype reaches a repository only when the operator adopts it; `init` never installs one on its own, so the catalogue is not a review pack deployed to every repository.

## Personas
<!-- audience: stakeholder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

**Repository Operator.** The operator maintains a Smithy-managed repository. They run `smithy init` and `smithy update`, run the `smithy.setup` skill, and own the repository's review guidance and its `.coderabbit.yaml`. Today they copy or write that guidance by hand. March ended up with a stale copy and March-Private has none, and no reviewer setting or written rule exists for the defect classes behind most Major findings. With this RFC the operator gets a deployed baseline with behaviour defaults they can override. The setup skill helps them write rules for their own codebase, starting from the defect classes that had no rule. The repository also tells them when its guidance or defaults have fallen behind, so they no longer have to check it themselves.

**Steward Agent.** The steward agent runs `/smithy.fix` on pull requests and fixes almost everything a review raises: 94% of inline findings, Minor and Major alike. Every push stales the approval and starts another round. Rounds that hold no Major finding still block, and sibling or leftover cases of an earlier finding keep turning up in later rounds. With this RFC, Minor findings stay visible without blocking approval. Written rules for state machines, work across `await`, restart durability, and Git/GitHub semantics also mean more of those cases are raised together in the first round, not one per round.

**Automated Reviewer.** CodeRabbit, Copilot, and Codex read the repository's guidance when they review a pull request. Today CodeRabbit blocks approval on Minor findings exactly as it does on Major ones, and none of the three finds a written rule for the runtime defect classes that produce most Major findings. With this RFC all three read one shared set of rules that covers those defect classes, and CodeRabbit's behaviour settings start from defaults. A setting meant for one reviewer does nothing in a repository that does not use that reviewer. Smithy's own implementation and review sub-agents will later read the same guidance, but making them consume it is a separate effort.

## Proposal
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: recommended; examples: recommended -->

Smithy treats review guidance as three kinds of content, and each kind has its own owner and lifecycle. The first is the **Smithy-owned baseline** that spec 014 already defines: the `smithy.*` instruction files, the `smithy-*` review skills, the marked block in `AGENTS.md`, and the owned `knowledge_base` entries in `.coderabbit.yaml`. `smithy init` installs it, `update` keeps it in sync, and `uninit` removes it. The second is **behaviour defaults**: reviewer settings such as CodeRabbit's `reviews.auto_approvals.min_blocking_severity: major`. Smithy writes such a key once, and from then on the key belongs to the repository. `update` never rewrites it, and `uninit` counts it as Smithy's, when deciding whether the whole file can go, only while it still holds the value Smithy wrote. The third is **Smithy-installed rules**, which the operator adopts from a catalogue of rule archetypes through the `smithy.setup` skill. Smithy writes such a rule at the operator's request and records it in the manifest, so `update` and `uninit` know which rule files are Smithy's; the manifest also stores a hash of each rule's text as written, which is how `update` tells an untouched rule it may refresh from an edited one it must not. A rule the repository writes itself is never recorded and never touched. A fourth piece owns no content: a staleness report reads what Smithy recorded about the second and third kinds and tells the operator when either has fallen behind.

```mermaid
flowchart TB
  subgraph Smithy["Smithy owns · init installs, update syncs, uninit removes"]
    B["Baseline<br/>smithy.* instructions, smithy-* skills,<br/>AGENTS.md block, owned knowledge_base entries"]
  end
  subgraph Once["Smithy writes once · repository owns after"]
    D["Behaviour defaults<br/>e.g. min_blocking_severity: major"]
  end
  subgraph Installed["Smithy installs on operator request · tracked in manifest"]
    R["Adapted rules<br/>from archetypes, each with a provenance marker"]
  end
  U["Repository's own rules<br/>never recorded, never touched"]
  L[("Manifest ledger<br/>each inserted key + value,<br/>each installed rule file + hash")]
  S["Staleness report<br/>update and setup-skill check<br/>report only, writes nothing"]
  D -- "recorded in" --> L
  R -- "recorded in" --> L
  L --> S
  R -- "archetype id + version" --> S
  S -. "recommended value changed" .-> D
  S -. "untouched: refreshed in place · edited: new version to .smithy/ pending" .-> R
```

Smithy writes behaviour defaults in only two situations. One is when `init` creates `.coderabbit.yaml` because the file is absent. The other is when the operator, running the setup skill on a repository that already has the file, accepts an offer to add a key. Spec 014's FR-011 promise holds for every ordinary run: on an existing file, `init` and `update` leave every byte outside the owned entries alone. The one exception is the write that records a key the operator has just accepted, made through the dedicated CLI command resolved SD-003 chose. This RFC carries one small amendment to FR-012: the file `init` creates also holds the behaviour defaults, and a key written when the file is created counts as Smithy-written for `uninit` as long as it still holds its default value. A repository that never edited the key can therefore still have the file removed cleanly, and a key the operator changed stops it from being removed. `.coderabbit.yaml` sets `inheritance: true`, so a written key takes precedence over the same setting at the CodeRabbit app level. For that reason Smithy names every key it inserts in its output, states that the key now overrides any app- or organisation-level value, and says how to revert. A default ships only once a trial on real pull requests, together with a check against CodeRabbit's schema, shows the intended behaviour. For `min_blocking_severity`, that means CodeRabbit approves a head that still has open Minor threads. If the trial fails, the setting is offered as written advice and Smithy writes no key.

Repository rules come from a guided interview. The setup skill reads the repository's code — for example, whether it has long-lived state with terminal states, async handlers that write after an `await`, or code that calls the GitHub API — and offers only the archetypes that apply. When the operator accepts one, the skill writes an adapted rule as an instruction file, through the same path 014 already defines for extending repository rules, and the CLI records it in the manifest as Smithy-installed. When no archetype applies, the skill writes nothing. Each adopted rule carries a short provenance marker: an HTML comment that records the archetype's id and version. The hash of the rule text as written is stored in the manifest, not in the file. The marker goes in a comment, not in frontmatter, so the reviewer-facing frontmatter contains no key that the receiving tool does not recognise, and its few characters count against the 4,000-character limit for an instruction file. This differs from the "review packs" that 014 leaves out of scope. A pack would be content that `init` deploys to every repository unasked. An archetype is installed only where the operator adopts it, adapted to that codebase, and tracked so Smithy can tell its own rule files from the repository's. The first catalogue holds four archetypes: state machines, work across an `await`, restart durability, and Git/GitHub semantics. The spec-failure cluster goes into the `smithy.planning-artifacts` baseline instead (resolved SD-004).

The staleness report closes the loop. `smithy update` and a check job in the setup skill compare what Smithy recorded with what it currently recommends. They report a default the repository still holds when its recommended value has since changed, and an adopted rule whose archetype has a newer version. When a Smithy-installed rule's archetype has a newer version, `update` checks the rule's current text against the hash the manifest recorded. If it matches, nobody has edited the rule, and `update` rewrites it in place and records the new hash. If it does not match, `update` leaves the file untouched, writes the newer version to a pending-rules location under `.smithy/`, and tells the operator to reconcile the local copy against it. A default is only reported, never rewritten. No new CLI command is added for the report, and nothing absent from the manifest is ever touched.

The approval gain from behaviour defaults depends on a separate effort: changing how steward agents answer review feedback. CodeRabbit can approve with open Minor threads, but a steward that still fixes 94% of Minor findings still pushes, stales the approval, and starts another round. This RFC therefore measures its defaults by how many pull requests reach approval, not by how many findings are raised, and expects the full gain only once that separate effort changes how Minor findings are answered.

## Design Considerations
<!-- audience: reviewer; mode: explanation; length: 3-6 paragraphs; diagram: optional; examples: discouraged -->

The main tension is between giving every repository good defaults and keeping 014's promise that Smithy never touches bytes it does not own. Writing defaults wherever they are missing on every `init` and `update` would reach more repositories sooner. It would also turn FR-011 from a rule into a rule with an exception, silently override app-level settings in every existing repository, and make "the operator removed this key on purpose" look the same as "the key was never offered". Limiting automatic writes to file creation, and making every other write an operator-accepted offer, keeps FR-011 intact for every ordinary run, with the operator-accepted write as its only exception: Smithy only ever changes an existing repository's settings with the operator's consent. The cost is that existing repositories pick up defaults only when someone runs the setup skill. The manifest ledger tells a removed key apart from one never offered, so the skill does not offer a key again once the operator has removed it.

Once a default is written, it belongs to the repository. That follows the engraved pass-preservation rule: a later run must not silently undo a choice a person made. An `update` that rewrote defaults would revert operator overrides without asking. The cost is that a repository can keep holding a value Smithy no longer recommends, and the staleness report exists to cover that gap without giving up ownership. The same reasoning explains why drift is reported, never applied. Reports cost the operator some attention; automatic fixes would cost the repository's trust that its own files stay its own.

The archetype catalogue has one canonical home: bundled reference files inside the `smithy.setup` skill. Its text loads only when the skill runs its rule-writing job, which keeps the catalogue out of every agent's always-loaded context, as the context-budget principle requires, and means no archetype exists twice in Smithy's source. An adopted rule is an adapted copy, and that is intended: the rule has to fit the repository's own code, and the reviewers read the file in the repository, not Smithy's catalogue. The manifest records each one, which is what separates a Smithy-installed rule from one the repository wrote, and only the former is ever Smithy's to update. Because the copy leaves Smithy, archetype text has to pass the same portability check as baseline content and name no SmithyCLI paths, record ids, or issue numbers. Each adapted rule must also fit the 4,000-character instruction-file limit including its provenance marker, so the archetypes are written short and leave room for repository-specific additions.

The provenance marker is placed in an HTML comment because frontmatter is read by Copilot and other tools, and the engraved metadata-fidelity rule forbids deployed frontmatter keys the receiving tool does not recognise. A comment survives copying, is invisible to reviewers, and is enough for the staleness report to recover the archetype id and version. The hash that tells an edited rule from an untouched one lives in the manifest, so the file carries nothing it does not need. Whether the deployers that write reviewer configuration need their own row in that invariant's ledger is a low-risk question for the work that implements the marker.

Behaviour defaults are CodeRabbit-only for now, and every written setting must do nothing for a reviewer the repository does not use. A repository without CodeRabbit gets a file nothing else reads. Copilot approval stays a manual setup step. `auto_incremental_review` is evaluated, not shipped. Ignoring Smithy install and upgrade pull requests by title would have skipped the 119-finding review of a deployed snapshot, but it depends on a title convention that does not exist yet. This RFC leaves the key out (resolved SD-002), and the offer path can add it later once a convention exists.

## Decisions
<!-- audience: reviewer; mode: explanation; length: 1-3 paragraphs; diagram: optional; examples: discouraged -->

- **Spec 014 is adopted as the first milestone, unchanged except for the scoped FR-012 amendment this RFC defines and the FR-011 exception resolved SD-003 requires.** Its stories US2 (CodeRabbit registration), US5 (changing options through the setup skill) and US6 (extending repository rules) are the groundwork later work stands on; only US1 and US7 have tasks today, so those dependencies are named at story level rather than on the spec as a whole.
- **Behaviour defaults are written automatically only when Smithy creates `.coderabbit.yaml`.** On an existing file the setup skill offers each key and writes it only when the operator accepts. This keeps 014's FR-011 promise for every ordinary run, with an operator-accepted write as the only exception, and avoids silently overriding app-level settings, which a key in the file does under `inheritance: true`.
- **A written default belongs to the repository.** `init` and `update` never rewrite it, following the engraved pass-preservation rule. The change to 014 this RFC commits to is a scoped FR-012 amendment covering both halves of that requirement: the file `init` creates also holds the behaviour defaults, and a create-time key counts as Smithy-written for `uninit` while it still holds its default value. Resolved SD-003 adds a second: an FR-011 exception for the dedicated CLI command that writes and records an operator-accepted key. Milestone 1 applies the amendment, together with that FR-011 exception, before tasks are cut for 014's US2, so the US2 work is built against the amended rule rather than retrofitted when Milestone 2 starts.
- **The manifest records every inserted key and its value.** That record is what lets `uninit` apply FR-012, lets the staleness report see a moved default, and keeps a key the operator removed from being offered again.
- **A trial gates every default.** `min_blocking_severity: major` becomes a default only after five real pull requests and a schema check show CodeRabbit approving a head with open Minor threads. If it fails, the setting ships as written advice and no key is written. Success is measured in approvals reached, because the round count also depends on how steward agents answer findings.
- **Defaults are CodeRabbit-only.** A repository without CodeRabbit gets an inert file; Copilot approvals stay manual; `auto_incremental_review` is evaluated, not shipped.
- **Archetypes live once, in the setup skill's bundled references, and reach a repository through a codebase interview.** The skill offers only archetypes that apply, writes nothing otherwise, and writes each adopted rule through 014's FR-024 path. Archetypes are installed only on adoption, never deployed unasked, which keeps them distinct from 014's excluded review packs.
- **Archetypes are versioned through an HTML-comment provenance marker, not frontmatter.** The marker holds the archetype id and its version; the hash of the text as written is kept in the manifest. This keeps reviewer-facing frontmatter free of keys the target tool does not read (the engraved metadata-fidelity rule) and is budgeted against the 4,000-character instruction-file limit.
- **Every Smithy-installed rule is tracked in the manifest.** Decided by the operator on the pull request on 2026-11-29: the manifest is how `smithy update` knows which rule files it may update, and a rule created outside Smithy is never touched. Per resolved SD-005, `update` refreshes an untouched tracked rule in place, and for an edited one writes the newer version to a pending-rules location under `.smithy/` and asks the operator to reconcile.
- **Defaults drift is reported, never applied, and the report adds no CLI command.** `smithy update` and a setup-skill check report moved defaults and newer archetype versions; a locally edited rule is never overwritten.
- **Adoption into March and March-Private is exit evidence, not a milestone.** Work in those repositories cannot be a SmithyCLI slice. March replacing its hand copies (014 US4, SC-001) is evidence for the baseline; March-Private gaining a filled repository layer is evidence for guided rules.
- **A linter is not built here.** An archetype may say which parts of its rule are mechanically checkable.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_No open items. Every item recorded for this RFC has been resolved, as listed below._

### Resolved

#### SD-001 — archetype-set-and-baseline-split

**Question:** Should the first catalogue ship four archetypes (state machines, work across `await`, restart durability, Git/GitHub semantics), or six, adding UI-async state handling for console code and failure masking with timeouts? It also asked where the spec-failure cluster belongs.

**Answer:** Four, decided by the operator on the pull request on 2026-11-29: start simple, look for immediate gain, and expand the catalogue over time. UI-async and failure masking are candidates for later catalogue versions. The spec-failure placement question was split out unanswered as SD-004.

#### SD-002 — ignore-title-keywords-convention

**Question:** Should this RFC define a title convention for Smithy install and upgrade pull requests, so `ignore_title_keywords` can ship as a default (one such pull request drew 119 findings), or should the key stay out until a convention exists elsewhere?

**Answer:** Keep the key out, decided by the operator on the pull request on 2026-11-29, accepting the recommendation. Ignoring by title would also hide a snapshot pull request's real drift from reviewers, and a convention belongs with whatever opens those pull requests. The setup skill's offer path can add the key to existing files later, once one exists.

#### SD-003 — offer-path-ledger-write

**Question:** When the operator accepts a setup-skill offer on an existing `.coderabbit.yaml`, what records the inserted key in the manifest: a CLI surface that writes and records the accepted key in one step, or a second amendment to spec 014 letting the skill append ledger entries itself?

**Answer:** The CLI, decided by the operator on the pull request on 2026-11-29. Expanding the CLI surface is acceptable: `init` and `update` were enough while they covered every use case, and this is the first that needs more. The operator prefers a dedicated command, for example `smithy rules`, over a flag on `init`, as the place this and later guidance features grow. The manifest stays written only by the CLI, and FR-023 needs no amendment; the command's exact name and shape are settled in the Milestone 2 spec. The FR-011 exception for an operator-accepted write is made through this command.

#### SD-004 — spec-failure-cluster-placement

**Question:** Does the spec-failure cluster (specs that leave failure, retry or timeout behaviour undefined: 18 Majors among 50 findings) go into the general `smithy.planning-artifacts` baseline, or become a fifth archetype?

**Answer:** The baseline, decided by the operator on the pull request on 2026-11-29. The rule covers failure, retry, timeout, async and parallel behaviour, and is placed by artifact level. Most of it belongs in `.contracts.md`; a `.spec.md` may expand its user stories' acceptance criteria where the behaviour is visible to the user; and a `.tasks.md` should carry tasks that set up and handle those scenarios. An `.rfc.md` or `.features.md` carries such detail only when it is critically important at that level, because designing it that early is usually premature.

#### SD-005 — installed-rule-refresh

**Question:** What does `smithy update` do with a Smithy-installed rule whose archetype has a newer version: rewrite an untouched rule and report an edited one, only report and refresh through re-adoption, or overwrite every tracked rule?

**Answer:** Rewrite untouched rules and set edited ones aside, decided by the operator on the pull request on 2026-11-29. The manifest stores a hash of each rule's text when it is written. On `update`, a rule whose text still matches its hash is rewritten in place and its hash updated. A rule whose text does not match has been edited locally: `update` does not modify it, writes the newer version to a pending-rules location under `.smithy/`, and tells the operator to reconcile the local copy against it.

## Milestones
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Milestone 1: Baseline Deployment and Setup Skill

**Description**: Delivers spec 014 (`specs/2026-11-21-014-reviewer-baseline-deployment-and-setup-skill/`), unchanged except for the scoped FR-012 amendment this RFC defines and the FR-011 exception resolved SD-003 requires. `smithy init`, `update` and `uninit` install, refresh and remove the Smithy-general baseline: the `smithy.*` instruction files, the `smithy-*` review skills, the marked block in `AGENTS.md`, and the owned `knowledge_base` entries in `.coderabbit.yaml`. The milestone also ships the `smithy.setup` skill. Later milestones build on three of its stories: US2 (CodeRabbit registration, FR-009 to FR-012), US5 (changing options through the setup skill) and US6 (extending repository rules, FR-024). Before tasks are cut for US2, the milestone applies the change this RFC commits to now: the FR-012 amendment under which the `.coderabbit.yaml` that `init` creates also holds the behaviour defaults, and a key written that way counts as Smithy-written for `uninit` while it still holds its default value. The FR-011 exception for the dedicated CLI command that resolved SD-003 chose lands the same way. Milestone 2 builds on that amended rule.

**Success Criteria**:
- The FR-012 amendment is merged into spec 014 before any task is cut for US2.
- Spec 014 SC-001 to SC-007 all pass.
- Exit evidence: after one `smithy init` with the baseline on, Balexda/March's three hand-copied baseline files are byte-identical to the shipped baseline, with no manual copying (014 US4, SC-001).
- Ordinary init, update and uninit runs on a repository that already has its own `.coderabbit.yaml` and `AGENTS.md` change zero bytes outside the owned entries and the marked block (SC-003). The only exception is the write that records an operator-accepted key, through the dedicated CLI command resolved SD-003 chose.

### Milestone 2: CodeRabbit Behaviour Defaults

**Description**: Smithy ships CodeRabbit behaviour defaults, each with a stated value and a written reason. The first is `reviews.auto_approvals.min_blocking_severity: major`. A default ships only after a trial on five real pull requests and a check against CodeRabbit's schema show the intended behaviour; if the trial fails, the setting is offered as written advice and Smithy writes no key. Keys are written automatically only when `init` creates `.coderabbit.yaml`. On an existing file the setup skill offers each key and writes it only when the operator accepts, so FR-011 holds for every ordinary run. Once written, a key belongs to the repository: `init` and `update` never rewrite it, and the operator overrides it or opts out by editing or removing it. The manifest records every inserted key and its value. That record lets `uninit` apply FR-012 as Milestone 1 amended it, under which a create-time key counts as Smithy-written while it still holds its default value, and stops the skill from offering a key again once the operator has removed it. Smithy names every key it inserts, states that the key now overrides any app- or organisation-level value under `inheritance: true`, and says how to revert. Defaults are CodeRabbit-only and do nothing in a repository without CodeRabbit. `auto_incremental_review` is evaluated, not shipped; `ignore_title_keywords` stays out of this RFC (resolved SD-002). The trial and the choice of keys can start before Milestone 1 completes. The create-time write waits on 014 US2, and the setup-skill offer waits on 014 US5.

**Success Criteria**:
- A written trial verdict, covering five pull requests and the schema check, is recorded before `min_blocking_severity: major` ships. A passing verdict shows CodeRabbit approving a head with at least one open Minor thread.
- If the trial fails, the setting ships as advice only, and zero `.coderabbit.yaml` files gain the key.
- On a repository with no `.coderabbit.yaml`, `init` writes each default key exactly once. Running `init` or `update` again afterwards leaves those keys unchanged, including keys the operator has edited.
- On a repository with an existing `.coderabbit.yaml`, an ordinary `init` or `update` run changes zero bytes outside the owned entries. A key appears only after the operator accepts the setup skill's offer, through the dedicated CLI command resolved SD-003 chose.
- For every inserted key, the command's output names the key, states that it overrides app- and organisation-level values, and gives the revert step.
- The manifest records each inserted key and its value. `uninit` deletes a created file whose keys all still hold their default values, and keeps a file in which any key was changed.
- The setup skill does not offer a key again once the operator has removed it.
- In a repository without CodeRabbit, the Smithy-written settings change nothing in how Copilot or Codex behave.
- Success is reported as the number of pull requests that reach approval, not as the number of findings raised.

### Milestone 3: Guided Repository Rules

**Description**: A catalogue of rule archetypes lives once, as bundled reference files in the `smithy.setup` skill. Each archetype names the defect class it targets. The skill's rule-writing job reads the repository's code, offers only the archetypes that apply, and writes each accepted archetype as an adapted instruction file through 014's FR-024 path, recorded in the manifest as Smithy-installed. When no archetype applies, it writes nothing. Each adopted rule carries an HTML-comment provenance marker that records the archetype's id and version, not a frontmatter key; the manifest records the rule file and a hash of its text as written. Archetypes are installed only on adoption, which keeps them distinct from 014's excluded review packs. The first catalogue holds four archetypes (state machines, work across an `await`, restart durability, Git/GitHub semantics), per resolved SD-001. Per resolved SD-004, the milestone also adds a failure-behaviour rule to the shipped `smithy.planning-artifacts` baseline content: failure, retry, timeout, async and parallel behaviour is defined mainly in `.contracts.md`, in `.spec.md` acceptance criteria where the user sees it, and as tasks in `.tasks.md`, and in an `.rfc.md` or `.features.md` only when critical at that level. It reaches repositories through `smithy update` with the rest of the baseline. The archetype text can be written before Milestone 1 completes; the interview and the write path wait on 014 US6 (FR-024).

**Success Criteria**:
- Each of the four archetypes exists exactly once in Smithy's source, inside the `smithy.setup` skill's bundled references, and names its target defect class.
- The FR-020 portability check passes against all archetype source text.
- The shipped `smithy.planning-artifacts` baseline holds the failure-behaviour rule, placed by artifact level as resolved SD-004 states, and still passes the FR-019 shape rules and the FR-020 portability check.
- Every adapted rule passes the FR-019 shape rules on the first attempt and fits the 4,000-character instruction-file limit including its provenance marker.
- Every adopted rule's provenance marker is an HTML comment holding the archetype id and version, the manifest holds a hash of its written text, and its frontmatter contains no key the receiving tool does not recognise.
- Adopting a rule changes zero bytes of any baseline-owned file, the marked `AGENTS.md` block, or the owned `.coderabbit.yaml` entries, and records the new rule file in the manifest.
- On a fixture holding a repository-written rule file beside an adopted one, `smithy update` and `uninit` leave the repository-written file byte-identical.
- On a fixture whose code matches no archetype, the rule-writing job writes zero files.
- Exit evidence: Balexda/March-Private goes from having no review guidance to a filled repository layer that holds at least one adopted rule.

### Milestone 4: Staleness Signals and Rule Refresh

**Description**: `smithy update` and a check job in the `smithy.setup` skill compare what Smithy recorded with what it currently recommends. They report two kinds of drift. One is a default the repository still holds whose recommended value has since changed, read from Milestone 2's manifest record. The other is an adopted rule whose source archetype has a newer version, read from Milestone 3's provenance marker. For such a rule, `update` compares its current text with the hash the manifest recorded (resolved SD-005). An untouched rule is rewritten in place and its hash updated. An edited one is left as it is; the newer version goes to a pending-rules location under `.smithy/`, and the output asks the operator to reconcile the two. The setup-skill check only reports. Neither touches a repository-owned default or a rule absent from the manifest, and no new CLI command is added.

**Success Criteria**:
- On a planted fixture with one moved default, one untouched rule from an archetype that has a newer version, and one locally edited rule from such an archetype, both `smithy update` and the setup-skill check report exactly those three cases, each classified correctly.
- On that fixture, `smithy update` rewrites the untouched rule and records its new hash, leaves the edited rule byte-identical, writes its newer version under `.smithy/`'s pending-rules location, and names it in the output for reconciliation.
- The setup-skill check changes zero bytes in the repository, and `smithy update` changes no byte outside the Smithy-owned baseline, the untouched installed rules, the manifest, and the pending-rules location.
- A default the operator has already changed away from Smithy's value is not reported as a moved default.
- The CLI registers no command it did not register before this milestone.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

Recommended implementation sequence:

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| M1 | Baseline Deployment and Setup Skill | — | docs/rfcs/2026-004-review-guidance-deliverable/01-baseline-deployment-and-setup-skill.features.md |
| M2 | CodeRabbit Behaviour Defaults | M1 | — |
| M3 | Guided Repository Rules | M1 | — |
| M4 | Staleness Signals and Rule Refresh | M2, M3 | — |
