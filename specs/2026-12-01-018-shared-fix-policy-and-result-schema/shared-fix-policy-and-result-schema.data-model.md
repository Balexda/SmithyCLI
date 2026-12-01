# Data Model: Shared Fix Policy and Result Schema
<!-- applicability: code-shaped features only -->

## Entities
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

### Fix Policy

| Field | Type | Default | Validation |
|-------|------|---------|------------|
| Mode | `attended` or `unattended` | `attended` | Only the caller's explicit `unattended` value selects unattended operation |
| Item budget | Positive integer | 10 | Measured in findings, including findings processed together in one root-cause batch |
| Severity thresholds | Positive integer by head approval state and severity group | See table below | Individual thresholds may be omitted and default independently |

| Severity group | Unapproved head | Approved head | Count used for the threshold |
|----------------|-----------------|---------------|------------------------------|
| `critical` | 1 | 1 | Open Critical findings |
| `major` | 1 | 1 | Open Major findings |
| `unknown` | 1 | 1 | Open unknown-severity findings |
| `minor`, `trivial` | 1 | 3 | Combined open Minor and Trivial findings |

| Decision order | Rule |
|----------------|------|
| Classification | Resolve classification outcomes first. Thresholds apply to current, in-boundary items only |
| Unattended steering | Defer any current item that needs a person's decision, irrespective of thresholds. Require a steering reply and follow-up issue |
| Threshold | A qualifying group is eligible for fixing. An explicit, cited decline remains available for a finding judged incorrect. Defer below threshold |
| Budget | Apply after triage. Process the first root-cause batch whole even if it exceeds the budget. Carry over subsequent batches that do not fit, preserving each whole batch |

### Fix Item Result

| Field | Type | Validation |
|-------|------|------------|
| Source | Intake source kind and stable identity | Inline thread, conversation comment, or summary finding. Reuse the corresponding intake ID |
| Severity | Intake severity | One of `critical`, `major`, `minor`, `trivial`, or `unknown` |
| Item state | Processed, `pending`, or stopped before disposition | Processed requires exactly one outcome. Pending denotes budget carryover. Stopped before disposition is allowed only in a stopped run |
| Outcome | Fix, defer, decline, or out of boundary | Required for processed entries only |
| Commit, reply, follow-up issue | Typed reference or explicit missing marker | Include each applicable field. A missing marker represents a failed applicable action. Omit fields for inapplicable actions and actions prevented by a pre-push stop |
| Site | Location | Record the site for an out-of-boundary finding |

| Outcome or item state | Applicable references |
|-----------------------|-----------------------|
| Fix | Commit and reply |
| Defer | Reply and follow-up issue, including reused issues |
| Decline | Reply, including an existing response when already handled |
| Out of boundary | None |
| Pending or stopped before disposition | None |

### Fix Run Result

| Field | Type | Validation |
|-------|------|------------|
| Items | Collection of fix item results | One entry per finding read, unique by intake source kind and identity |
| Overall condition | Discriminated condition | Exactly one of the six conditions below |
| Push state | None needed, landed, or stopped before push | A local commit reference alone never establishes that a push landed |

## State Transitions
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: discouraged -->

| Overall condition | Selection and required detail |
|-------------------|-------------------------------|
| Stopped | The run ended before pushing. Require a reason and no push. Preserve available item results, including any local commit references |
| Incomplete | At least one required reply or follow-up issue failed and the run did not stop. Require the identity and action type for every missing side effect, matching the item markers. Any required push has landed |
| Truncated | The budget left findings pending and neither higher-priority condition applies. Require processed and remaining counts. Counts match processed and pending entries, respectively, with at least one remaining |
| Not scanned | No higher-priority condition applies and review intake did not run or produced no usable scan. The item list is empty. Successful work on a CI failure without review intake still reports not scanned. A read aborted after yielding findings ends as stopped and preserves those findings |
| Nothing to do | A successful review scan found no work to perform, including side effects to retry, and no higher-priority condition applies. Preserve any read findings already handled |
| Completed | A successful review scan led to work that the run finished. Any required push landed, and no findings or required side effects remain pending |

| Coexisting facts | Rule |
|------------------|------|
| Stop, missing side effects, or budget carryover | Select stopped before incomplete before truncated |
| Incomplete with budget carryover | Preserve pending entries in the incomplete result |
| Multiple findings share a root cause | Preserve each item's identity and allow entries to reference the same commit |
