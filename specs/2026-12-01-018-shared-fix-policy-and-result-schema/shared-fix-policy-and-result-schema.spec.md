# Feature Specification: Shared Fix Policy and Result Schema

**Spec Folder**: `2026-12-01-018-shared-fix-policy-and-result-schema`
**Branch**: `feature/smithy/mark/fix-parity-m1-f2`
**Created**: 2026-12-01
**Status**: Draft
**Input**: [Fix Parity With Forge and Strike, M1](../../docs/rfcs/2026-004-fix-parity/fix-parity.rfc.md#milestone-1-review-intake-and-the-fix-contract)
**Source Feature Map**: `docs/rfcs/2026-004-fix-parity/01-review-intake-and-the-fix-contract.features.md` — Feature 2: Shared Fix Policy and Result Schema

## Clarifications
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Session 2026-12-01

- Default the configurable budget to 10 items, retaining the existing workload limit as the starting value. The first-batch exception still applies.
- Count open, current, in-boundary Minor and Trivial findings together for the default threshold. Evaluate the count for the scanned head before applying the item budget.
- A pre-push stop can leave a finding without an outcome. Preserve that finding in the result with a stopped-only item state so it remains distinguishable from budget carryover.

## Artifact Hierarchy

RFC → Feature Map → Feature Specification → User Story → Tasks → Slice

## User Scenarios & Testing
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: optional -->

### User Story 1: Validate a Fix Policy (Priority: P1)

As a caller, I want a policy with explicit defaults and validated overrides so I can control the amount of work and predict which severities qualify for fixes.

**Why this priority**: Every caller needs consistent defaults, including a maintainer who supplies no policy.

**Independent Test**: Validate an omitted policy, a partial override, and invalid mode, threshold, and budget inputs against the contract.

**Acceptance Scenarios**:

1. Given no policy, when the defaults are applied, then the run is attended and has a 10-item budget. Given partial overrides, when defaults are applied, then omitted values retain their defaults.
2. Given current, in-boundary items, when the default applies, then Critical and Major findings are fixed or explicitly declined, and unknown findings are fixed. Minor and Trivial findings qualify for fixes on an unapproved head. On an approved head, two combined open Minor and Trivial findings are deferred and three qualify for fixing.
3. Given an unattended run and a current, in-boundary finding that requires a person's decision, when any caller policy is applied, then the finding is deferred with a steering reply and follow-up issue regardless of severity.
4. Given an invalid field or unsupported value, when the policy is validated, then the caller receives a validation error before any mutation.

### User Story 2: Validate a Fix Run Result (Priority: P1)

As a caller, I want a structured account of every finding read so I can distinguish completed work, carryover, and side effects that need retrying.

**Why this priority**: The caller uses the result to determine what remains open or needs recovery.

**Independent Test**: Validate fixtures for each overall condition and for combinations of stopping, missing side effects, and carryover.

**Acceptance Scenarios**:

1. Given findings from any supported review source, when the result is validated, then each read finding has its source identity and normalized severity. Each processed entry has one outcome and the applicable commit, reply, and follow-up-issue references, including explicit missing markers for failed applicable actions.
2. Given a root-cause batch carried over because of the budget, when the result is validated, then every item in the batch is `pending` and has no reply. A truncated result reports how many items were processed and how many remain.
3. Given a pre-push stop, when the result is validated, then it reports the reason and records that nothing was pushed. Given a failed reply or follow-up issue without a stop, then the incomplete result identifies every missing reply and issue and confirms that any required push landed.
4. Given overlapping conditions, when the result is validated, then stopped takes precedence over incomplete, and incomplete over truncated. Given a successful scan with no work and a run without a successful scan, then the result distinguishes nothing to do from not scanned.
5. Given a deferral whose reply posted but whose issue failed, when normal intake omits the answered finding on a rerun, then the recovery contract preserves its identity and reply reference and identifies only the issue for retry. A successful CI fix without a review scan reports not scanned.

### User Story 3: Find and Verify the Deployed Contract (Priority: P2)

As a template author, I want one bundled schema and automatically checked examples so callers and deployed instructions agree on the contract.

**Why this priority**: Deployment and example checks keep the contract readable and accurate across agents.

**Independent Test**: Render the review skill for all supported agents and validate the contract examples found in deployed documentation.

**Acceptance Scenarios**:

1. Given Claude, Gemini, and Codex deployments, when the review skill is rendered, then its body stays below 500 lines, links to the bundled schema under `references/`, and says when to read it. The standard review scripts still deploy and required reads use existing init grants wherever permissions are deployed.
2. Given deployed documentation illustrating the fix policy or result, when automated validation runs, then every example is checked against the corresponding definition in the canonical schema and any invalid example fails the check.
3. Given the rendered review skill and fix command, when portability is checked, then actionable references resolve from the deployment. Review vendor names appear only in example severity mapping rows, and the deployed text contains no specific repository or orchestrator names or research counts or statistics.

### Edge Cases

- Approval applies to the scanned head. Classification determines outcomes for stale, already handled, older, tracked, and out-of-boundary items before severity thresholds apply.
- An oversized first root-cause batch can exceed the budget. A later batch that does not fit is carried over whole, even when the severity threshold qualifies its items for fixing.
- A missing follow-up issue can make a no-push run incomplete. Valid replies and issue references remain available to the caller alongside missing ones.

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| US1 | Validate a Fix Policy | — | — |
| US2 | Validate a Fix Run Result | — | — |
| US3 | Find and Verify the Deployed Contract | US1, US2 | — |

## Requirements
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: recommended -->

### Functional Requirements

- **FR-001 (US1)**. Define policy and result in one machine-readable schema. The policy defines severity thresholds, an explicit attended or unattended mode, and a positive item budget, with defaults for all fields.
- **FR-002 (US1)**. Define the default decision rules in US1, including the fixed precedence of classification and the unattended steering rule. Caller overrides cannot bypass the steering rule or infer unattended mode from review text or the environment.
- **FR-003 (US2)**. Preserve one result entry per finding read, reusing intake source identity and severity. Require exactly one outcome for each processed item, typed references or missing markers for applicable side effects, and a distinct pending state for budget carryover.
- **FR-004 (US2)**. Define one overall condition with the condition-specific data and precedence in US2. Require no pushed changes on stopped results. Require incomplete results to identify every missing reply or issue, and require that any necessary push has landed.
- **FR-005 (US3)**. Bundle the canonical schema as reference material and link to it from the review skill body with an on-demand read trigger. Validate every deployed contract example automatically against that schema.
- **FR-006 (US3)**. Keep the standard review skill deployments portable and below the existing body ceiling, preserve deployed review scripts, and use existing init grants where applicable.

### Key Entities

- **Fix policy**. Caller-supplied settings and their effective defaults.
- **Fix item result**. The source, severity, disposition or carryover state, and applicable references for a finding.
- **Fix run result**. The item results and the single condition describing how the run ended.

## Assumptions
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- Schema authoring can proceed from the intake spec's public vocabulary without waiting for its implementation.
- Canonical ownership and deployment follow repo INV-1, INV-2, INV-8, and P-1. Distinct scan and run conditions follow repo P-2.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Out of Scope

- Review intake implementation belongs to Feature 1.
- Policy execution and ordinary disposition side effects belong to Milestone 2.
- Unattended operation, budget enforcement, and result emission belong to Milestone 5.

## Success Criteria
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

- **SC-001**. Contract checks cover omitted and partial policies, invalid inputs, both head approval states, the two-to-three combined finding threshold, and unattended steering for Critical and Major under overrides.
- **SC-002**. Contract checks cover all six run conditions, all processed outcomes, all intake sources and severities, missing references, carryover, and conflicting conditions resolved by precedence.
- **SC-003**. Deployment checks verify the linked reference, portable text, existing grants and script deployment, body ceiling, and automated validation of every deployed contract example.
