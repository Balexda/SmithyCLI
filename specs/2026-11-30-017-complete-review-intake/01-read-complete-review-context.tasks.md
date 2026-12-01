# Tasks: Read Complete Review Context

**Source**: `specs/2026-11-30-017-complete-review-intake/complete-review-intake.spec.md` — User Story 1
**Data Model**: `specs/2026-11-30-017-complete-review-intake/complete-review-intake.data-model.md`
**Contracts**: `specs/2026-11-30-017-complete-review-intake/complete-review-intake.contracts.md`
**Story Number**: 01

---

## Slice 1: Return Complete Review Intake
<!-- audience: builder; mode: how-to; length: 5-15 steps; diagram: optional; examples: forbidden -->

**Goal**: Return complete feedback and approval context through the existing List PR Comments operation.

**Justification**: Maintainers can act on a complete read as soon as the operation ships. Collecting the pages, evaluating approval, and updating the caller together keeps the operation usable through the result shape change.

**Addresses**: FR-001, FR-002, AS 1.1–1.3, SC-001.

### Tasks

- [ ] **Complete the paginated script read**

  Extend `src/templates/agent-skills/skills/smithy.pr-review/scripts/get-comments.sh` to meet AS 1.1 and the List PR Comments contract. Extend `src/pr-review-scripts.test.ts` with the paginated coverage in SC-001.

  _Acceptance criteria:_
  - The fixture exercises multiple pages in all four collections and verifies that filtering happens after collection completes.
  - Returned inline items preserve source identity, root reply target, chronological chain, and outdated status.
  - Submitted reviews preserve IDs, states, submitted commits, and summary bodies, including reviews with blank bodies.

- [ ] **Expose approval for the observed head**

  Build the intake result in `get-comments.sh` using the Review Intake and Submitted Review entities. Cover AS 1.2 and the approval cases in SC-001.

  _Acceptance criteria:_
  - A successful read exposes the observed head, an approval boolean, all submitted reviews, and the item collection.
  - A current approval counts even when its body is blank. Older, dismissed, and commitless approvals cannot approve the observed head.
  - A complete read with zero unhandled items still returns head and review metadata.

- [ ] **Enforce the same read contract on every route**

  Update List PR Comments in `src/templates/agent-skills/skills/smithy.pr-review/SKILL.prompt` and its script fallback for AS 1.3. Adapt the review intake in `src/templates/agent-skills/commands/smithy.fix.prompt` to the extended result.

  _Acceptance criteria:_
  - Each agent uses connector results only when it can establish complete pagination and obtain required metadata, including the authenticated viewer and nested reply chains. An incomplete connector path falls back to the supported script route.
  - A failed page, unusable cursor, or missing required data produces an explicit read failure identifying the affected collection or operation when recovery fails. Partial results cannot become a successful empty read.
  - `smithy.fix` consumes the item collection and distinguishes read failure from successful intake with no items. Existing inline and conversation reply targets remain usable.

- [ ] **Match response markers against the answered item**

  Update marker handling in the review skill and `get-comments.sh` for FR-001 and the Integration Boundaries contract. Make the summary marker predicate available to US2 normalization and exercise it with finding identities and evidence from the contract.

  _Acceptance criteria:_
  - Existing inline resolution and reopening rules and conversation filtering remain in effect. The conversation matcher compares the full marker identity, so a summary key sharing a numeric prefix cannot hide a conversation item.
  - A summary marker suppresses a finding only when a later conversation comment by the authenticated viewer names the exact finding identity and carries the contract digest of its current text.
  - Identity-only markers, changed text that reuses a key, and replies by other authors leave the summary finding unhandled. Matching uses the review and conversation data from intake without durable state.

- [ ] **Write digest-bound markers for summary replies**

  Extend `src/templates/agent-skills/skills/smithy.pr-review/scripts/add-comment.sh` and the skill's conversation-reply instructions for FR-001. Use the digest definition in the Integration Boundaries contract for both connector and script replies.

  _Acceptance criteria:_
  - A summary reply appends the exact finding identity and the first 12 hex characters of the SHA-256 digest of its whitespace-normalized evidence.
  - A reply written through either route matches the reader for the same finding text and ceases to match when the normalized evidence changes.
  - Ordinary conversation replies retain their existing marker format and invocation.

**PR Outcome**: List PR Comments and its caller receive the full review context, with a distinct failure outcome when the read is incomplete.

---

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Open Implementation Questions
<!-- audience: builder; mode: reference; length: one table row per question; diagram: optional; examples: discouraged -->

| ID | Question | Slice | Settled By | Origin |
|----|----------|-------|------------|--------|
| IQ-001 | Which connector paths can demonstrate complete nested reply pagination and supply all required review metadata? | S1 | testing | local |

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: recommended; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| S1 | Return Complete Review Intake | — | — |

### Cross-Story Dependencies

| Dependency | Direction | Notes |
|------------|-----------|-------|
| User Story 2: Surface Summary Findings and Normalize Severity | depended upon by | US2 derives finding IDs and evidence from collected review bodies and applies the summary marker predicate to those findings. |
