# Feature Specification: State and Concurrency Review

**Spec Folder**: `2026-11-30-017-state-and-concurrency-review`
**Branch**: `2026-11-30-017-state-and-concurrency-review`
**Created**: 2026-11-30
**Status**: Draft
**Input**: Built-in implementation review checks from the Repo Review Guidance RFC, Milestone 1
**Source Feature Map**: `docs/rfcs/2026-004-repo-review-guidance/01-built-in-failure-mode-categories.features.md` — Feature 1: State and Concurrency Review

## Clarifications
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Session 2026-11-30

- The built-in category applies whether or not the repository supplies review guidance.
- Each predicate applies independently when the reviewed change exhibits the relevant behavior.

## Artifact Hierarchy
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

RFC → Milestone 1 → Feature 1 → US1

## User Scenarios & Testing *(mandatory)*
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: optional -->

### User Story 1: Catch State and Concurrency Defects (Priority: P1)

As a steward running forge, I want the dispatched reviewer and Gemini's inline review to check for the same state and concurrency defects so that the review can catch them before the pull request opens.

**Why this priority** — The checks and their parity across review paths are the feature's user-facing value.

**Independent Test** — Render the dispatched implementation reviewer and Gemini forge. Verify that both contain the same category with all four predicates and that the template-portability lint passes.

**Acceptance Scenarios**

1. **Given** a change that permits a terminal state to transition again, separates a check and its dependent action across an `await`, lets an in-flight result overwrite a newer one, or fails to rebuild required in-memory state after a restart, **when** either path reviews the change, **then** the category directs it to check the applicable predicate and report any supported defect through the existing review protocol.
2. **Given** a diff with none of the behaviors addressed by the category, **when** either path reviews it, **then** the category produces no finding.
3. **Given** a repository without review guidance, **when** either path reviews a change that exhibits one of the four behaviors, **then** the corresponding built-in check still applies.
4. **Given** the category's shared definition, **when** the template test renders Gemini forge, **then** the rendered inline review contains that category and its four predicates.

### Edge Cases

- A later action revalidates the checked condition after an `await`. The reviewer checks whether the revalidation protects the action before flagging check-then-act.
- An older result completes late and a freshness guard discards it. The completion order alone does not establish an overwrite defect.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| US1 | Catch State and Concurrency Defects | — | specs/2026-11-30-017-state-and-concurrency-review/01-catch-state-and-concurrency-defects.tasks.md |

## Requirements *(mandatory)*
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: recommended -->

### Functional Requirements

- **FR-001** — The implementation-review category **State and Concurrency** MUST check exactly the four predicates below, applying each only where the reviewed code exhibits the relevant behavior.

  | Predicate | Defect to check |
  |-----------|-----------------|
  | Terminal state | A transition out of a terminal state is possible. |
  | Check-then-act across an `await` | State can change between the check and the dependent action, invalidating the checked condition. |
  | In-flight result ordering | An in-flight result can overwrite a newer result. |
  | Restart recovery | In-memory state required after restart is not rebuilt. |

- **FR-002** — The dispatched implementation reviewer and Gemini forge's inline reviewer MUST compose the same canonical category definition. The checks MUST work independently of repository guidance.
- **FR-003** — The category MUST use wording portable to any repository and name no specific repository, programming language, or framework.
- **FR-004** — A template test MUST verify that rendered Gemini forge output contains the shared category and its four predicates.

## Assumptions
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Findings use the existing implementation-review result and routing rules.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Out of Scope
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Failure and retry coverage in plan review and the cut refine checklist, which belongs to Feature 2.
- Repository guidance resolution and consumption, and discovery of repository check commands.

## Success Criteria *(mandatory)*
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Measurable Outcomes

- **SC-001** — Both rendered review paths contain the same category with exactly four conditional predicates from FR-001.
- **SC-002** — The Gemini forge render passes the category template test, and the category passes the existing template-portability lint.
