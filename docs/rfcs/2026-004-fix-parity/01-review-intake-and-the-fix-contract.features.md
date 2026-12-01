# Feature Map: Review Intake and the Fix Contract

**Source RFC**: `docs/rfcs/2026-004-fix-parity/fix-parity.rfc.md`
**Milestone**: 1 — Review Intake and the Fix Contract
**Created**: 2026-11-29

## Features
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Feature 1: Complete Review Intake

```yaml
kind: backend
```

**Description**: Extend `smithy.pr-review` to return findings from review summaries alongside inline threads and conversation comments. Include normalized severity, outdated thread flags and approval of the current PR head.

**User-Facing Value**: Maintainers and callers see findings wherever reviewers wrote them and can distinguish approval of the current change from approval of an earlier revision.

**Scope Boundaries**:

- Read every page of threads, nested replies, conversation comments and reviews. Preserve each thread's outdated flag and each review's state and submitted commit. Report the head as approved only when a non-dismissed approval targets that commit. Test current, older and dismissed approvals.
- Split review summaries into findings where possible. Derive each body-only finding's stable identifier from its review and key within the body, and verify repeated reads yield the same identifier. Return exactly one `unknown` item when a summary cannot be split.
- Normalize finding severity in the skill to `critical`, `major`, `minor`, `trivial` or `unknown`. Use `unknown` for any missing or unrecognized label. Verify with an eval and committed passing baseline that a review whose only Major finding is in its summary yields a `major` item.
- Keep vendor names in the deployed skill confined to example mapping rows in a bundled `references/` file. Have the skill body link to the file and say when to read it. Keep repository names, orchestrator names and research counts or statistics out of the skill and `smithy.fix`.
- Keep the deployed skill body under the existing 500-line template test ceiling. Verify the reads work with the grants installed by `smithy init` on each agent where permissions are deployed and that the scripts still deploy to Claude, Gemini and Codex.
- Leave classification, dispositions and posting replies to Milestone 2.

### Feature 2: Shared Fix Policy and Result Schema

```yaml
kind: backend
```

**Description**: Define a single canonical schema for the policy callers pass to `smithy.fix` and the result it returns. Use the intake feature's severity vocabulary for per-item results.

**User-Facing Value**: Callers can validate their policy and tell which findings were handled, carried over or still need a side effect.

**Scope Boundaries**:

- Define severity thresholds, an explicit attended or unattended flag and an item budget, with defaults for each. Default to attended mode. For current, in-boundary items, the default fixes or explicitly declines Critical and Major findings, fixes `unknown` findings and fixes Minor and Trivial findings on an unapproved head, and on an approved head defers them below three open findings and fixes them at three or more. In an unattended run, a current item that needs a person's decision is deferred with a steering reply whatever its severity, and no caller policy can change that.
- Define a result entry for every item read, with its source and severity. Processed items carry one outcome (fix, defer, decline or out of boundary) and applicable commit, reply and follow-up-issue references, with missing markers for failed side effects. Budget carryover is `pending` and gets no reply.
- Define exactly one overall condition: completed, nothing to do, not scanned, truncated, stopped or incomplete. Truncation reports processed and remaining counts. A stopped run reports why it ended before the push and pushes nothing. An incomplete run names every missing reply or follow-up issue, and if it needed a push, that push has landed. Stopped takes precedence over incomplete, and incomplete takes precedence over truncated.
- Bundle schema details under the review skill's `references/` and have the skill body link to them and say when to read them. Automatically validate every deployed contract example against the schema. Apply the same portability and skill body ceiling as F1.
- Leave policy execution to Milestone 2 and unattended operation, budget enforcement and result emission to Milestone 5.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| F1 | Complete Review Intake | — | specs/2026-11-30-017-complete-review-intake/ |
| F2 | Shared Fix Policy and Result Schema | — | specs/2026-12-01-018-shared-fix-policy-and-result-schema/ |

## Cross-Milestone Dependencies
<!-- audience: reviewer; mode: reference; length: tables only; diagram: recommended; examples: discouraged -->

| Dependency | Direction | Notes |
|------------|-----------|-------|
| Milestone 2: Triage and Dispositions | depended upon by | Triage uses normalized severity, head approval, outdated thread flags and the default policy. |
| Milestone 5: Unattended Operation and the Run Result | depended upon by | Fix reads the explicit mode and budget and emits results using the shared schema. |
