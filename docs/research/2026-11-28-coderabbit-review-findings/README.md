# RFC intakes from the CodeRabbit findings research

Inputs for `smithy.ignite`, written from
[`../2026-11-28-coderabbit-review-findings.md`](../2026-11-28-coderabbit-review-findings.md).
Each file stands alone: the idea, what exists today, the evidence, a proposed
milestone shape for ignite to challenge, constraints, what is out of scope and
open questions.

| File | Repository | Subject |
|---|---|---|
| [`1-smithycli-review-guidance.md`](1-smithycli-review-guidance.md) | SmithyCLI | Review guidance as a Smithy deliverable: baseline, behaviour defaults, guided rule writing, adoption |
| [`2-smithycli-fix-expansion.md`](2-smithycli-fix-expansion.md) | SmithyCLI | Bring `smithy.fix` up to the level of forge and strike |
| [`3-smithycli-facets-use-repo-guidance.md`](3-smithycli-facets-use-repo-guidance.md) | SmithyCLI | Shared implementation and review facets read repository review guidance |
| [`4-march-land-it.md`](4-march-land-it.md) | March | Review outcome tracking and configurable landing policy |

Handoffs 2 and 4 name each other's input and output contracts. Handoff 2's
self-review step depends on handoff 3.
