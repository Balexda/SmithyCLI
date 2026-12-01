# Data Model: Complete Review Intake
<!-- applicability: code-shaped features only -->

## Entities
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: recommended -->

### Review Intake

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| PR locator | Repository and PR number | Yes | PR under review |
| Head commit | Commit ID | Yes | Head observed for this read |
| Head approved | Boolean | Yes | A non-dismissed approval targets the observed head |
| Submitted reviews | Collection of submitted reviews | Yes | All submitted review metadata |
| Review items | Collection of review items | Yes | Normalized findings from the three review surfaces |

### Submitted Review

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| Review ID | Source ID | Yes | Stable upstream review identity |
| State | Source review state | Yes | Preserves approval and dismissal state |
| Submitted commit | Commit ID or null | Yes | Commit the review targets. A review without a commit cannot match the head |
| Summary body | Text or null | Yes | Reviewer-supplied text from which summary findings are drawn |

### Review Item

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| Source kind | Inline thread, conversation comment or summary finding | Yes | Origin of the finding |
| Source identity | Kind-specific ID | Yes | Thread, conversation comment or derived summary finding identity |
| Evidence | Kind-specific text and metadata | Yes | Full thread and its outdated flag, individual conversation comment or summary finding text |
| Review ID and body key | Source ID and key | For summary findings | Provenance and identity inputs |
| Severity | `critical`, `major`, `minor`, `trivial` or `unknown` | Yes | Normalized label |

## Relationships
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| Parent | Child | Cardinality |
|--------|-------|-------------|
| Review intake | Submitted review | Zero or more |
| Review intake | Review item | Zero or more |
| Submitted review | Summary finding | Zero or more |
| Inline thread item | Root comment and chronological replies | One or more |

## State Transitions
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| State | Event | Next state |
|-------|-------|------------|
| Reading | All pages and required metadata obtained | Complete read with zero or more items |
| Reading | Required data cannot be obtained | Read failure |

Approval is computed from the observed head and current review states on each read. Intake writes no durable state.

## Identity & Uniqueness
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: recommended -->

| Source | Identity rule |
|--------|---------------|
| Inline thread | Upstream thread ID. Preserve the root comment ID as a separate field. |
| Conversation comment | Upstream comment ID |
| Summary finding | Review ID plus a deterministic key unique to the finding within that body. The unsplittable-body fallback has one deterministic key. |

Include the source kind in item identity comparisons. A response marker binds to a summary finding by its identity plus a digest of its text, so an edit that gives a key to different text leaves the new finding unhandled. Repeated reads of the same review body produce the same summary finding identities.
