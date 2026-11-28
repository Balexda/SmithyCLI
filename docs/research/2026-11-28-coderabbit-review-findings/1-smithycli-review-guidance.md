# Ignite handoff 1 of 4 — Review guidance as a Smithy deliverable (repo: Balexda/SmithyCLI)

Use: `/smithy.ignite <path to this file>` in SmithyCLI.

## The idea

Make a repository's automated-review guidance something Smithy sets up, defaults sensibly, and helps fill in, instead of something each repository hand-writes. Today the guidance exists in three states across our repositories: hand-copied and stale (March), absent (March-Private), and original (SmithyCLI). One spec already covers the first step; this RFC should place that spec as milestone 1 and define what comes after.

## What already exists

`specs/2026-11-21-014-reviewer-baseline-deployment-and-setup-skill/` (Draft; tasks cut for user stories 1 and 7 only). It deploys the Smithy-general baseline (`smithy.*` instruction files, `smithy-*` review skills, a marked block in `AGENTS.md`, owned `knowledge_base` entries in `.coderabbit.yaml`) through `smithy init` / `update` / `uninit`, and adds a `smithy.setup` skill for extending a repository's rules. It gives a repository an empty, correctly wired guidance layer. It does not set any reviewer behaviour, and it does not help write the repository's own rules. Its FR-011/FR-012 promise that Smithy leaves every byte of `.coderabbit.yaml` outside its owned entries unchanged, which a "defaults" milestone has to reconcile with.

## Why now

An analysis on 2026-11-28 of every CodeRabbit (CR) review across 156 pull requests (140 in Balexda/March, 16 in Balexda/March-Private; SmithyCLI's own PRs were not included) found:

- 675 findings. By CR's own label: 37% Major, 58% Minor. In a 60-finding hand audit about 78% were real and about 43% worth fixing (Major about 76% worth fixing, Minor about 29%). The sample is small; treat per-cluster precision as directional.
- Every review with an inline finding came back CHANGES_REQUESTED. 92 of 183 change-requesting rounds contained no Major finding.
- Authors (steward agents running `/smithy.fix`) fixed 94% of inline findings, Major and Minor alike. Each push stales the approval and starts another round.
- 24 PRs with three or more finding rounds hold 84% of later-round findings. About 40% of 140 sampled later-round findings were a sibling or leftover case of the previous finding.
- Four runtime clusters with no written rule anywhere hold 76 of 166 Majors: lifecycle/state-machine predicates, races across `await`, restart durability, Git/GitHub semantics. A fifth, specs that leave failure/retry/timeout behaviour undefined, adds 18 Majors (50 findings).
- Rules that do exist (timeouts, failure masking, contract drift, test tags, telemetry) are read by reviewers only. Forge's self-review sub-agent receives the plan, spec, data model, contracts and diff, and no repository review rules.
- About 17% of findings were mechanically checkable; none of the three repos had a linter (March gained one in Balexda/March#755).

## Proposed milestone shape (for ignite to challenge)

1. **Baseline deployment and setup skill** — the existing spec, adopted as milestone 1 unchanged.
2. **Review behaviour defaults.** The setup command also establishes reviewer *behaviour* settings with opinionated defaults, starting with CodeRabbit's `reviews.auto_approvals.min_blocking_severity: major` so Minor findings stay visible but do not block approval. Candidates to evaluate: `reviews.auto_review.auto_incremental_review`, `ignore_title_keywords` for Smithy install/upgrade PRs (one such PR drew 119 findings on the deployed snapshot). Must define ownership of these keys (owned vs. suggested-once), how they coexist with app-level settings and `inheritance: true`, and how a repository overrides them.
3. **Guided filling of repository guidance.** The setup skill helps a repository write its own rules rather than leaving the repository layer empty: a catalogue of rule archetypes it can offer and adapt, seeded from the defect clusters that had no rule. At minimum: state machines (terminal states accept no transition; equal before/after is not progress), work across an `await` (re-validate identity/generation before writing), restart durability (state is rebuilt on cold start or documented as ephemeral; durable writes are atomic), Git/GitHub semantics (paginate past 100, match head SHA before acting on a review, `-z` plumbing output), failure masking and timeouts, and a UI-async set for console code (generation tokens on async reads, confirmations bind to the displayed target). Decide whether archetypes ship as deployed files, as skill-internal templates, or as an interview the skill runs against the codebase.
4. **Adoption and drift.** Bring March (replace hand copies) and March-Private (no `AGENTS.md`, no `.coderabbit.yaml`, no instruction files today) onto the deployed baseline, and define how a repository learns its guidance is stale or its defaults have moved.

## Constraints

- Single source of rule text: `.coderabbit.yaml` holds mappings and settings, never rule prose. March enforces this with `scripts/reviewer-instructions.test.mjs`; SmithyCLI with `src/reviewer-instructions.test.ts`.
- Smithy never edits repository-owned rules or files outside what it owns.
- Guidance must be readable by Copilot, Codex and CodeRabbit, and (see handoff 3) by Smithy's own sub-agents.
- Reviewer-specific settings must degrade cleanly for a repository that does not use that reviewer.

## Out of scope

- Making Smithy's implementation and review sub-agents consume the guidance (handoff 3).
- Changes to how review feedback is answered (handoff 2).
- Merge-gate policy and review telemetry in March (handoff 4).

## Open questions

- Does CodeRabbit approve a head with open Minor threads under `min_blocking_severity: major`? Verified in its docs, not yet observed. A five-PR trial should precede making it a default.
- Are behaviour defaults Smithy-owned (rewritten on update) or written once and then the repository's?
- Should rule archetypes be versioned so a repository can see that an archetype it adopted has since improved?

## References

- `docs/reviewer-instructions.md` in SmithyCLI and in March.
- Related work elsewhere: Balexda/March#755 (lint baseline).
