# Contracts: Complete Review Intake
<!-- applicability: code-shaped features only -->

## Interfaces
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: required -->

### List PR Comments

**Provider**: `smithy.pr-review`
**Consumers**: Maintainers and callers such as `smithy.fix`

`listReviewIntake(repository, prNumber) → ReviewIntake or ReadFailure`

| Input | Required | Description |
|-------|----------|-------------|
| Repository | Yes | PR repository in owner/name form |
| PR number | Yes | Number within that repository |

| Output | Description |
|--------|-------------|
| Head and approval | Observed commit and derived approval boolean |
| Submitted reviews | Review IDs, states, submitted commits and summary bodies across all pages |
| Review items | Normalized findings with their source and evidence, including outdated flags and chronological inline reply chains. For example, an unsplittable non-empty summary yields one summary item with `unknown` severity and the original summary as evidence. |

| Condition | Response |
|-----------|----------|
| No unhandled findings after a complete read | Success with an empty item collection and the observed head and review metadata |
| Provider path cannot supply full pagination or required metadata | Use a supported path that supplies the required data. Return a read failure if none succeeds. |
| Read fails partway with no recovery | Read failure with the affected collection or operation identified |
| Invalid PR locator | Input error |

## Integration Boundaries
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: required -->

| Boundary | Contract |
|----------|----------|
| PR provider | Read the head, submitted review states and commit IDs, and all pages of reviews, conversation comments, inline threads and nested replies. Connector and script paths meet the same skill-level read contract. |
| Existing callers | Keep the List PR Comments entry point and the existing inline and conversation handled rules. Preserve root comment targets and source metadata. Expose the extended intake to `smithy.fix` wherever a changed return shape requires adapting the caller. |
| Severity reference | The deployed skill links to bundled example mapping rows and identifies severity normalization as the trigger for reading them. |
| Deployment | Include existing review scripts and the mapping reference on Claude, Gemini and Codex. Run the reads using existing init grants wherever permissions are deployed. |
