# Feature Map: Built-in Failure-Mode Categories

**Source RFC**: `docs/rfcs/2026-004-repo-review-guidance/repo-review-guidance.rfc.md`
**Milestone**: 1 — Built-in failure-mode categories
**Created**: 2026-11-29

## Features
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Feature 1: State and Concurrency Review

```yaml
kind: backend
```

**Description**: Add a state and concurrency category to implementation review and the inline review that forge runs on Gemini. Both paths compose the same category.

**User-Facing Value**: Teams get the same checks for state and concurrency defects on Gemini and on agents that dispatch an implementation reviewer.

**Scope Boundaries**:
- Covers exactly four predicates: a transition out of a terminal state, check-then-act across an `await`, an in-flight result overwriting a newer one, and in-memory state that is not rebuilt after a restart.
- A template test verifies that rendered Gemini forge output includes the category.
- The category applies conditionally where the reviewed code exhibits the relevant behavior. Its wording names no specific repository, language or framework and passes the existing template-portability lint.

### Feature 2: Failure and Retry Coverage in Planning

```yaml
kind: backend
```

**Description**: Give plan review and the cut refine checklist one shared check for failure and retry coverage.

**User-Facing Value**: Teams can catch missing failure and retry behavior in a slice before implementation.

**Scope Boundaries**:
- For every slice adding a request, write, wait or state change, check that the plan defines behavior on failure, timeout, retry and duplicate delivery. For every slice defining a state machine, check that the plan includes a transition table.
- Define the check in exactly one shared snippet. Plan review and the cut refine checklist both compose it. Lint or a template test verifies both consumers use that definition and neither carries a local copy.
- The snippet names no specific repository, language or framework and passes the existing template-portability lint.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| F1 | State and Concurrency Review | — | specs/2026-11-30-017-state-and-concurrency-review/ |
| F2 | Failure and Retry Coverage in Planning | — | — |

## Cross-Milestone Dependencies
<!-- audience: reviewer; mode: reference; length: tables only; diagram: recommended; examples: discouraged -->

None — this milestone is self-contained.
