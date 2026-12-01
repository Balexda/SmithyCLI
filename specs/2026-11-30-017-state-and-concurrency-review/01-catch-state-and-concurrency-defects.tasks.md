# Tasks: Catch State and Concurrency Defects

**Source**: `specs/2026-11-30-017-state-and-concurrency-review/state-and-concurrency-review.spec.md` — User Story 1
**Data Model**: `specs/2026-11-30-017-state-and-concurrency-review/state-and-concurrency-review.data-model.md`
**Contracts**: `specs/2026-11-30-017-state-and-concurrency-review/state-and-concurrency-review.contracts.md`
**Story Number**: 01

---

## Slice 1: Add State and Concurrency Checks
<!-- audience: builder; mode: how-to; length: 5-15 steps; diagram: optional; examples: forbidden -->

**Goal**: Give dispatched and inline implementation reviews the same built-in State and Concurrency checks.

**Justification**: Shipping the category with both rendered paths and their coverage preserves review parity at merge.

**Addresses**: FR-001–FR-004, AS 1.1–1.4, SC-001–SC-002.

### Tasks

- [x] **Add the shared State and Concurrency category**

  Extend `implementation-review-categories.md` for AS 1.1–1.3, including the spec's edge cases. Extend `src/templates.test.ts` to cover AS 1.4 and verify parity with the dispatched implementation reviewer.

  _Acceptance criteria:_
  - Both renders contain the same canonical category with exactly the four conditional predicates in FR-001.
  - The checks apply independently of repository guidance and preserve the existing finding shape and routing. The category meets AS 1.1–1.3 and accounts for the revalidation and freshness-guard edge cases.
  - The category uses repository-, language-, and framework-neutral wording and passes the existing template-portability lint.
  - The render test verifies that Gemini forge's inline review includes the category and its four predicates, and that the dispatched reviewer renders the same category.

**PR Outcome**: Both implementation review paths check for the same state and concurrency defects using the existing review protocol.

---

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Open Implementation Questions
<!-- audience: builder; mode: reference; length: one table row per question; diagram: optional; examples: discouraged -->

_None — no open implementation questions._

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: recommended; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| S1 | Add State and Concurrency Checks | — | — |

### Cross-Story Dependencies

None — this story is self-contained.
