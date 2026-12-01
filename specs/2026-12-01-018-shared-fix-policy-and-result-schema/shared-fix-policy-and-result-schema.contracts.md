# Contracts: Shared Fix Policy and Result Schema
<!-- applicability: code-shaped features only -->

## Interfaces
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| Interface | Input | Output | Contract |
|-----------|-------|--------|----------|
| Caller → `smithy.fix` | Optional fix policy | Effective policy or validation error | Apply defaults to omitted policy values. Reject unknown fields, invalid enum values, and nonpositive or nonintegral thresholds and budgets before mutation |
| `smithy.pr-review` → fix triage | Normalized review items and scanned-head approval | Source identity, severity, and approval facts used by the policy and result | Use the [Complete Review Intake contract](../2026-11-30-017-complete-review-intake/complete-review-intake.contracts.md) for intake facts, with no new caller-supplied severity vocabulary |
| Incomplete-run reconciliation → `smithy.fix` | Finding identity, disposition, and known and missing references from prior work | Recovered item context for the result and retry | Recover a deferral whose reply was posted and whose issue failed even when normal intake filters the answered finding. Retain its existing reply and retry only the missing issue. Recovery behavior belongs to Milestone 5 |
| `smithy.fix` → caller | Run facts, findings, outcomes, and side-effect references | One structured fix run result | Validate against the result definition. Preserve a result when there was no review scan, no work, a stop, carryover, or a missing side effect |
| Template verification → deployed documentation | All deployed policy and result examples | Passing check or failure identifying the example | Discover and validate every deployed example against its policy or result definition in the bundled schema. Fail for invalid payloads or examples that cannot be parsed or matched to their definition |

## Integration Boundaries
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| Boundary | Responsibility |
|----------|----------------|
| Canonical schema | One machine-readable artifact bundles separate entry points for policy input and result validation. Use the shapes and invariants in the companion data model. Verify cross-entry rules such as uniqueness, count reconciliation, and missing-action completeness where structural validation alone cannot express them |
| Review skill body | Link to the schema in its bundled `references/` and say to read it when supplying or validating a fix policy, or producing or consuming a fix result |
| Agent deployment | Reference and scripts resolve on Claude, Gemini, and Codex. Required reads fit the grants installed by standard init on agents where it deploys permissions |
| Policy consumption | Milestone 2 executes policy triage and dispositions |
| Result emission | Milestone 5 selects unattended operation from the explicit flag, enforces budgets, and emits the validated result |
