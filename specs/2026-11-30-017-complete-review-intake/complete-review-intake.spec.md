# Feature Specification: Complete Review Intake

**Spec Folder**: `2026-11-30-017-complete-review-intake`
**Branch**: `feature/smithy/mark/fix-parity-m1-f1`
**Created**: 2026-11-30
**Status**: Draft
**Input**: [Fix Parity With Forge and Strike, M1](../../docs/rfcs/2026-004-fix-parity/fix-parity.rfc.md#milestone-1-review-intake-and-the-fix-contract)
**Source Feature Map**: `docs/rfcs/2026-004-fix-parity/01-review-intake-and-the-fix-contract.features.md` — Feature 1: Complete Review Intake

## Clarifications
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Session 2026-11-30

- An empty or whitespace-only review body supplies review metadata and has no summary finding. A non-empty body whose findings cannot be separated yields the fallback item.
- Stable summary identities are guaranteed across repeated reads of the same review and body. Review-body edits can change the keys within that body.

## Artifact Hierarchy
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

RFC → Milestone → Feature → User Story → Slice → Tasks

## User Scenarios & Testing
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: optional -->

### User Story 1: Read Complete Review Context (Priority: P1)

As a maintainer, I want all pages of PR feedback and review metadata so I can see what reviewers raised and whether they approved this revision.

**Why this priority**: Missing a page or treating an older approval as current changes the facts available to every caller.

**Independent Test**: Read a fixture with multiple pages in each collection and vary approval state and submitted commit independently.

**Acceptance Scenarios**:

1. **Given** paginated inline threads, nested replies, conversation comments and reviews, **When** intake succeeds, **Then** it reads every page before filtering, preserves outdated flags and full reply chains, and returns every review's state and submitted commit.
2. **Given** a non-dismissed approval against the current head, **When** intake evaluates approval, **Then** it reports the head as approved. **Given** only older or dismissed approvals, **Then** it reports the head as unapproved.
3. **Given** a page fails or required metadata is unavailable, **When** the read cannot be recovered through another supported path, **Then** intake reports a read failure.

### User Story 2: Surface Summary Findings and Normalize Severity (Priority: P1)

As a caller of review intake, I want actionable feedback identified consistently across review surfaces so I can recognize the same findings on later reads and use one severity vocabulary.

**Why this priority**: A finding can appear only in a review summary, including findings that warrant immediate attention.

**Independent Test**: Read the same fixture twice with a summary-only Major finding, a summary with multiple findings, and an unsplittable summary.

**Acceptance Scenarios**:

1. **Given** the only Major finding appears in a review summary, **When** intake normalizes the review, **Then** it returns that item with severity `major`.
2. **Given** a summary with distinguishable findings, **When** intake reads it twice, **Then** it returns one item per finding and the same distinct IDs on both reads. Each ID derives from the review identity and the finding's key within that body.
3. **Given** a non-empty summary that cannot be split, **When** intake reads it, **Then** it returns exactly one `unknown` item for that summary. A missing or unrecognized severity label on any returned finding also yields `unknown`.

### User Story 3: Run Intake with Standard Deployments (Priority: P2)

As a Smithy operator, I want the same review intake capability in standard agent deployments so it runs with the grants Smithy already installs.

**Why this priority**: Complete intake must be reachable from the installed skill.

**Independent Test**: Verify rendered artifacts for all three agents and exercise the reads under existing grants on every agent for which Smithy deploys permissions.

**Acceptance Scenarios**:

1. **Given** installations for Claude, Gemini and Codex, **When** their deployed skill artifacts are checked, **Then** the review scripts are present, the skill body stays under 500 lines, and it links to a bundled severity mapping reference and says when to read it.
2. **Given** the grants installed by `smithy init` wherever Smithy deploys permissions, **When** the review skill reads a PR, **Then** the required reads work within those grants.
3. **Given** the rendered skill and `smithy.fix`, **When** they are checked for portability, **Then** review vendor names occur only in example mapping rows in the skill reference, and neither deployable names a specific repository or orchestrator or includes research counts or statistics.

### Edge Cases

- Reviews with empty bodies still contribute their submitted state and commit to approval evaluation.
- An outdated thread can still contain an unhandled finding. Intake preserves the outdated flag for its caller.
- Equal finding text within a review or across reviews still requires distinct IDs for distinct findings.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| US1 | Read Complete Review Context | — | specs/2026-11-30-017-complete-review-intake/01-read-complete-review-context.tasks.md |
| US2 | Surface Summary Findings and Normalize Severity | US1 | — |
| US3 | Run Intake with Standard Deployments | US2 | — |

## Requirements
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: recommended -->

### Functional Requirements

- **FR-001 (US1)**. Read every page of inline threads, each thread's replies, PR conversation comments and reviews. Preserve full reply order and the outdated flag on returned threads. Preserve existing handled and resolved filtering for inline and conversation items. Treat a summary finding as handled when a later conversation comment by the authenticated viewer carries a response marker naming the finding's identity and a digest of the finding text it answered, so a later read detects the response without durable intake state. A marker matches only when its identity is exactly equal and its digest matches the current finding text. The skill's conversation-reply writer (`add-comment.sh` and the reply instructions in the skill body) appends `@<digest>`, computed as the contract defines, whenever the response answers a summary finding. An identity-only marker never marks a summary finding handled.
- **FR-002 (US1)**. Return the observed head commit and each review's state and submitted commit. Report approval exactly when at least one non-dismissed approval was submitted against that head.
- **FR-003 (US2)**. Return separable summary findings individually, with stable identifiers derived from their review and body keys. Emit exactly one fallback item for a non-empty unsplittable summary.
- **FR-004 (US2)**. Normalize severity inside the skill to `critical`, `major`, `minor`, `trivial` or `unknown`. Use `unknown` for missing or unrecognized labels and for unsplittable summaries.
- **FR-005 (US3)**. Bundle severity example mappings in a `references/` file and link to it from the body with a read trigger. Restrict review vendor names to those example rows. Exclude specific repository and orchestrator names and research counts or statistics from the deployed skill and `smithy.fix`.
- **FR-006 (US3)**. Keep the deployed skill body below 500 lines. Keep the scripts deployable to Claude, Gemini and Codex and serve the new reads with the grants already installed by `smithy init` on each agent where permissions are deployed.

### Key Entities

- **Review intake**. A read for one PR head and its collected reviews and review items.
- **Submitted review**. The review identity, state, submitted commit and summary body that supply approval context and summary findings.
- **Review item**. An inline thread, conversation comment or summary finding with source identity and normalized severity.

## Assumptions
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Review text is untrusted input. Its content provides evidence and severity labels, while the skill controls how intake runs.
- Portability and reference placement follow repo INV-2 and P-1. Bundled mapping examples follow repo INV-8. Read failures remain distinct from successful empty reads under repo P-2.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Out of Scope
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Shared fix policy and run-result schema belong to Feature 2.
- Classification, dispositions and posting replies belong to Milestone 2.

## Success Criteria
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Measurable Outcomes

- **SC-001**. A paginated fixture proves end-to-end coverage of all four collections, preserving full thread reply chains, outdated flags and review state and commit metadata. Approval tests cover a current approval, an older approval and a dismissed approval.
- **SC-002**. Tests assert stable, distinct finding identities across repeated reads, exactly one `unknown` fallback for an unsplittable summary, and `unknown` for missing and unrecognized labels.
- **SC-003**. An eval asserts that the only Major finding in a review, present solely in its summary, is returned as a `major` item. The eval passes with a committed baseline.
- **SC-004**. Deployment checks verify scripts and the linked mapping reference on Claude, Gemini and Codex, a rendered body below the existing 500-line template-test ceiling, and deployed text that meets FR-005. Permission verification demonstrates that the new reads run with standard init grants wherever Smithy deploys permissions.
