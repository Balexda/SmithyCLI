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

Example: a complete read of a PR whose head is approved, with one summary finding still open.

```json
{
  "head": { "commit": "9f2c41e", "approved": true },
  "reviews": [
    { "id": 2051, "state": "APPROVED", "commit": "9f2c41e", "body": "Major: the retry loop never backs off." }
  ],
  "items": [
    {
      "kind": "summary-finding",
      "id": "2051#1",
      "reviewId": 2051,
      "bodyKey": "1",
      "severity": "major",
      "evidence": "Major: the retry loop never backs off."
    }
  ]
}
```

## Integration Boundaries
<!-- audience: builder; mode: reference; length: tables only; diagram: optional; examples: required -->

| Boundary | Contract |
|----------|----------|
| PR provider | Read the head, submitted review states and commit IDs, and all pages of reviews, conversation comments, inline threads and nested replies. Connector and script paths meet the same skill-level read contract. |
| Existing callers | Keep the List PR Comments entry point and the existing inline and conversation handled rules. Treat a summary finding as handled when a later conversation comment by the authenticated viewer carries a response marker that names both the finding's identity and the digest of the finding text it answered. A marker whose digest differs from the current finding text does not mark it handled, so a body edit that reassigns a key never hides a finding the marker did not answer. Match a marker's identity exactly: the identity ends at the end of the marker token, so `2051` never matches `2051#1`. The exact-match rule applies to summary findings and conversation comments. The skill's conversation-reply writer, `add-comment.sh` and the reply instructions in the skill body, appends `@<digest>` to the marker whenever the response answers a summary finding. An identity-only marker never marks a summary finding handled. Preserve root comment targets and source metadata. Expose the extended intake to `smithy.fix` wherever a changed return shape requires adapting the caller. |
| Severity reference | The deployed skill links to bundled example mapping rows and identifies severity normalization as the trigger for reading them. |
| Deployment | Include existing review scripts and the mapping reference on Claude, Gemini and Codex. Run the reads using existing init grants wherever permissions are deployed. |

Example: the response that marks the summary finding above handled. The digest is the first 12 hex characters of the SHA-256 of the finding text with surrounding whitespace trimmed and inner whitespace collapsed. A later read finds this marker, recomputes the digest from `2051#1`'s current text and drops the item only when both match.

```text
smithy-pr-review-response-to:2051#1@9956661cdeac
```
