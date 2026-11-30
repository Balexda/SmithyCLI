# Feature Map: Baseline Deployment and Setup Skill

**Source RFC**: `docs/rfcs/2026-004-review-guidance-deliverable/review-guidance-deliverable.rfc.md`
**Milestone**: 1 — Baseline Deployment and Setup Skill
**Created**: 2026-11-29

## Features
<!-- audience: reviewer; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Feature 1: Reviewer Baseline Deployment and Setup Skill

```yaml
kind: backend
```

**Description**: Smithy installs, refreshes, and removes the shared reviewer instructions, review skills, marked `AGENTS.md` block, and owned CodeRabbit entries. The setup skill lets operators change installed options, extend repository rules, and manage user-level Smithy state.

**User-Facing Value**: Operators can replace hand-copied guidance with a maintained baseline and keep their repository's own rules and settings.

**Scope Boundaries**:
- Includes: Spec 014, US1–US7, with the FR-011 and FR-012 amendments in place before cutting US2. Ordinary lifecycle runs preserve repository-owned bytes outside the owned CodeRabbit entries and marked `AGENTS.md` block.
- Excludes: Selecting and trialling behaviour defaults, delivering the command for operator-accepted defaults, guided archetype adoption, and staleness reporting.

**Milestone Verification**: Spec 014 SC-001 through SC-007 are the acceptance baseline. March's three hand-copied baseline files must match the shipped files byte for byte after one baseline-enabled `smithy init`, with zero manual copying.

## Specification Debt
<!-- audience: reviewer; mode: reference; length: index table + 1-3 sentences per item; diagram: optional; examples: discouraged -->

_None — no specification debt was recorded._

## Dependency Order
<!-- audience: builder+ai-input; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| ID | Title | Depends On | Artifact |
|----|-------|------------|----------|
| F1 | Reviewer Baseline Deployment and Setup Skill | — | specs/2026-11-21-014-reviewer-baseline-deployment-and-setup-skill |

## Cross-Milestone Dependencies
<!-- audience: reviewer; mode: reference; length: tables only; diagram: recommended; examples: discouraged -->

| Dependency | Direction | Notes |
|------------|-----------|-------|
| Milestone 2: CodeRabbit Behaviour Defaults | depended upon by | Create-time defaults build on US2's amended CodeRabbit lifecycle. Offers on existing files build on the US5 setup skill and use the dedicated CLI write from resolved SD-003. The trial and schema check can proceed independently. |
| Milestone 3: Guided Repository Rules | depended upon by | The interview and rule write use US6's FR-024 extension path. Archetype authoring can proceed independently. |
