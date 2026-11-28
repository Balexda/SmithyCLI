# CodeRabbit Findings and PR Iterations — 2026-11-28

What CodeRabbit (CR) has been finding on pull requests in Balexda/March and
Balexda/March-Private, whether those findings point at gaps in Smithy's
prompts and in the repositories' written rules, and what would reduce the
number of review rounds between opening a PR and merging it.

**Verdict: CodeRabbit is mostly finding real defects, and the iteration cost
comes from every finding blocking regardless of severity.** Half of the
change-requesting rounds contained no Major finding. Three gaps sit behind the
rest: the defect classes that carry the Majors have no written rule, the rules
that exist are read only by reviewers, and `smithy.fix` asks for the narrowest
fix and runs no review.

## Method

A multi-agent run on 2026-11-28. Collectors read every CodeRabbit review,
thread, reply and commit timeline for 156 pull requests (140 in March, 16 in
March-Private) into one record per PR: 675 findings. Two analysts then worked
the records, one on finding kind, severity and validity (including a
60-finding hand audit), one on what later review rounds are made of. A third
mapped each cluster to Smithy's templates, the repositories' rule files and
CodeRabbit's configuration. A final pass re-checked the claims the
recommendations rest on against the records and the source, and wrote the
report below; where it disagrees with an analyst, section 2 says so.

SmithyCLI's own pull requests were not part of the dataset. Its templates were
read from source at 0.5.16.

Tags used below: **[measured]** = recomputed from the records or read in
source; **[sampled]** = an analyst's hand-labelled sample; **[inferred]** =
reasoning, not data.

## What happened next

- March gained a linter with a baseline in Balexda/March#755, and
  March-Private in Balexda/March-Private#48 (recommendation G1, in part).
- The remaining recommendations were grouped into four RFC intakes, kept in
  [`2026-11-28-coderabbit-review-findings/`](2026-11-28-coderabbit-review-findings/)
  as inputs for `smithy.ignite`: review guidance as a Smithy deliverable
  (which absorbs the missing rule text as a later milestone), expanding
  `smithy.fix`, making the shared implementation and review facets read
  repository guidance, and review tracking with a configurable landing policy
  in March.
- One refinement to C1/R1 came out of discussion: CodeRabbit's threshold is by
  severity only, so a count-based rule ("defer one or two Minors on an
  approved head, fix three or more") belongs in March's merge policy. A
  separate recount of inline findings per round found 94 rounds with no Major
  finding (the report's own count is 92): 62 had one finding, 17 had two, and
  9 had more than three.

## 1. Bottom line

1. **Kind and severity.** CR is producing mostly real, specific findings on runtime code: 37% Major, 58% Minor (30% / 64% without the one outlier PR, march-private#33). In a 60-finding hand audit about 78% were real and about 43% worth fixing; Major was 76% worth fixing, Minor 29% [sampled, small n].
2. **Low-quality defects?** No. Noise (wrong, stale, out of scope) is about 14%. The iteration cost comes from low *severity*, not low validity: **nearly every review with an inline finding was a change request, and half of those rounds (92 of 183) contained no Major finding** [measured]. Of the 183, 175 still stand as CHANGES_REQUESTED and 8 were change requests later dismissed; one further review posted an inline finding and approved.
3. **System gaps: yes, three.**
   - Majors cluster where no written rule exists: lifecycle/state predicates, races across `await`, restart durability, Git/GitHub semantics, and spec failure paths. These hold about 57% of Majors and about 70% of later-round Majors [measured on analyst clusters].
   - Rules that do exist (timeouts, failure masking, contract drift, test tags, telemetry) are applied only by reviewers; no author-side step checks them, and March has no linter.
   - The response prompt (`smithy.fix`) mandates the narrowest fix and runs no review, so fixes feed the next round.
4. **Where iterations concentrate.** 24 PRs (19% of reviewed PRs) with three or more finding rounds account for 47% of all CR reviews and 84% of later-round findings [measured]. Two 4.2k-line operator PRs alone hold 25% of later-round findings.
5. **Biggest lever.** Let only Major-and-above findings block CR approval (`reviews.auto_approvals.min_blocking_severity: major`, verified in CR's docs today) and tell the steward not to push for sub-Major threads on an approved head. Replaying the data, that removes 44–58% of change-requesting rounds; on forge PRs 74 → 43 rounds at the cost of one later Major not surfaced [measured counterfactual; CR's behaviour under the key is not yet observed here].
6. **Second lever.** Change `smithy.fix` from "minimal diff" to "fix the root cause at every site in this PR", then add state/concurrency rules and feed repo rules to forge's self-review. Evidence here is weaker (hand-tagged, no A/B).
7. **Unrelated but live:** `.codex/agents/smithy-plan-review.toml` fails to parse in all three repos [measured].

## 2. The data

| Item | Value |
|---|---|
| PRs | 156 (143 merged, 12 closed, 1 open); 128 got a CR review; 101 have findings |
| Findings | 675: march 460, march-private 215 (119 from mp#33, a 34k-line Smithy install merged unanswered). The brief said ~686; the files hold 675. |
| CR review objects | 423: 175 CHANGES_REQUESTED, 124 COMMENTED (mostly thread replies), 115 APPROVED, 9 DISMISSED |
| Finding rounds per reviewed PR | 0 rounds: 27 PRs; 1: 56; 2: 21; 3 or more: 24 (max 7) |
| Reviews per reviewed PR | median 2, p75 4, p90 7, max 16 (march#714) |
| Later-round findings | 202 of 556 (36%, excl. mp#33); 69 are Major (34%) |
| Response | 409 of 437 inline findings on merged PRs fixed (94%): Major 137/146, Minor 271/289. Severity makes no difference to what the steward does. |
| Precision | 60-finding audit: 43% worth fixing, 35% real but trivial, 15% debatable, 3% wrong, 3% duplicate |

**Limits.**
- SmithyCLI PR review data was not collectable; only its source was read.
- Category and outcome labels are a cheaper model's first pass. Severity is CR's own marker and looks reliable. "Unclear" outcomes (182) are almost all review-body items with no thread; several were in fact fixed.
- The validity audit is one LLM judge on 60 findings with 1–5 per cluster. Major "worth fixing" 76% rests on n=21 (roughly 55–90%); Minor 29% on n=31 (roughly 15–47%). Per-cluster precision is directional only.
- All PRs are authored by one account, so steward versus operator is inferred from the title prefix.
- The local March clone is shallow (50 commits); my code spot-checks are against current `main`.

**Where the analyst reports disagree, or overstate, and what I found.**

| Claim | Check | Result |
|---|---|---|
| A: PRs "reached round 15 / 10" | Round = review-object index | Misleading. Max finding rounds is 7; 16 is the max review count. |
| B: 66% of later-round findings are "new problems in the fix commits' own code" | Read all 140 sampled bodies; checked `blame3.json` | The 66% is a **location** fact (lines written after the first pass: 108/140 = 77% including docs). It is not a regression rate. On my read of the truncated bodies only about 10% are clear regressions introduced by a fix (#604 dropped `maxBuffer`, #628 pin ordering, mp#44 polling loop). The rest are residual or sibling cases of the previous finding (B's ~40% tag; my read 35–45%) or independent observations on code the fix rewrote. 23% sit on code present at the first pass, and 5 reviews found new issues on an already-reviewed head: CR is not exhaustive per pass. |
| B: the fix prompt is "the main amplifier" | No A/B exists | Plausible mechanism, not measured. Also only 111 of 202 later-round findings come from steward-driven PRs (forge 78, planning 27, review-spawn 6); operator PRs hold 71 and march-private 20. |
| A: 40% of march findings break an existing rule | Compared A's own tables | Loose regex. A's rule table counts 56 "no timeout / sync I/O" findings; A's cluster for the same thing has 28. The deterministically checkable subset is about 17% (97 findings), with 21 Majors. |
| C: author agents "never receive" the rules | Read `AGENTS.md`, `CLAUDE.md` | Overstated. `AGENTS.md` is in the repo root and `CLAUDE.md` points to it. The real gap: the section is addressed to reviewers, the path-scoped files carry `excludeAgent: "coding-agent"`, and forge's self-review inputs do not include them [measured]. |
| C: self-review of fix diffs is a high-effect change | forge already runs that sub-agent before the PR | Forge PRs still average 4.0 findings (36% Major). The same sub-agent with the same inputs will not catch much more on a fix diff. It needs the new rule inputs first. |
| C: turning off incremental auto-review is high-effect | Natural experiment: "auto reviews disabled" notices stop after 11/22 | Modest. Forge finding rounds per reviewed PR went 1.30 → 1.67 (n=27 vs 18, confounded by PR mix); planning stayed 1.17 → 1.15, but every planning PR now gets reviewed (12/21 → 20/20). march#744 confirms auto-review is on now (8 reviews, no request comments). |
| C: 10-item cap in `smithy.fix` costs a cycle | Counted rounds with >10 inline findings | 5 rounds in the whole dataset. Low priority. |
| C: auto-approval may need a plan upgrade | Review states, notices | Already on: 115 APPROVED reviews, "Automatic approval withheld" notices, "Advanced Tier" labels. |
| A vs B: later-round Major share 34% vs 37% | Recount | Different denominators. 69 of 202 = 34% over all later-round findings. |

## 3. Finding clusters

Counts and shares exclude mp#33 (n=556) unless stated. Cluster assignment is analyst A's (regex plus hand overrides, ±10%). "Late" = raised after the PR's first finding round. Validity is the audit sample; n per cluster is 1–5.

| Cluster | n (share) | Major | Late (late Major) | Validity (sample) | Mostly in | Verdict |
|---|---|---|---|---|---|---|
| Lifecycle / state-machine predicate wrong | 61 (11%) | 30 | 27 (13) | 2 of 5 worth fixing | `src/` teardown, backoff, merge gate; forge | **System gap, no rule** |
| Failure masked or misclassified | 58 (10%) | 24 | 14 (7) | 3 of 5 | `src/`, CLI, install scripts | **Gap: rule exists, not applied by authors** |
| Contract/doc says X, code does Y | 55 (10%) | 1 | 29 (0) | 1 of 5 (4 of 5 real) | `docs/subsystems/*/contract.md` | Real but Minor; should not block |
| Spec leaves failure/retry/edge undefined | 50 (9%) | 18 | 24 (12) | 2 of 5 | cut, mark tasks files | **Gap in cut's refine checklist**; partly reviewer over-reach |
| Console UI stale/wrong state (Kotlin) | 41 (7%) | 2 | 11 (1) | 2 of 3 | march-private | Gap: repo has no rules at all |
| Input parsing / normalization | 40 (7%) | 5 | 11 (2) | 0 of 4 (3 trivial) | `src/` CLI, HTTP | Low value; do not over-invest |
| Race / stale state across `await` | 38 (7%) | 24 | 19 (15) | 3 of 4 | `src/`; forge | **System gap, no rule** |
| Credential / auth boundary | 32 (6%) | 15 | 6 (3) | 2 of 4 | `src/`, compose | Partial gap; some pre-existing-behaviour noise |
| Test hygiene / flake | 31 (6%) | 2 | 10 (0) | 0 of 3 | tests | Gate it deterministically |
| Unbounded or blocking I/O | 28 (5%) | 14 | 12 (5) | 2 of 3 | `src/` | **Gap: rule exists, lintable** |
| Telemetry gap | 28 (5%) | 0 | 11 (0) | 1 of 3 | `src/observability`, Grafana | Rule exists; Minor |
| Template / registry rule not followed | 26 (5%) | 2 | 6 (1) | 1 of 3 | specs, tests, contracts | Gate it deterministically |
| Restart / durability | 23 (4%) | 11 | 6 (3) | 1 of 2 | `src/`, updater | **System gap, no rule** |
| Git / GitHub semantics | 16 (3%) | 11 | 6 (5) | 2 of 2 | `src/`; forge | **System gap, no rule** |
| Plan traceability; vacuous tests; deploy | 29 (5%) | 7 | 10 (2) | thin | mixed | Minor |
| Smithy prompt snapshot (mp#33 only) | 119 (18% of all 675) | 81 + 1 Critical | 0 | 4 of 5 | `.claude`, `.agents`, `.codex` | Real upstream bugs reviewed in the wrong place; no iteration cost |

Reading the table: the four no-rule runtime clusters (lifecycle, races, restart, Git) hold 76 of 166 Majors and 36 of 69 later-round Majors. Adding spec gaps gives 94 of 166 and 48 of 69. The existing-rule and mechanical clusters carry most of the Minor volume.

## 4. What actually drives iterations (ranked)

1. **Every finding blocks, whatever its severity** [measured]. Of 183 change-requesting rounds, 92 (50%) had no Major finding; 81 (44%) were trailing rounds after the PR's last Major. 42 of 91 PRs with inline findings never received a Major at all and still took 61 fix rounds. The steward fixes Minor and Major alike (94%), each push stales the approval, and forge merges only on a CR approval of the exact head (`src/herald/profiles/merge-policy.ts:60,157-168`).
2. **Fix ladders in a small set of PRs** [measured concentration; sampled mechanism]. 24 PRs hold 84% of later-round findings and 74% of reviews above the structural floor (150 of 203). In the 140 sampled later-round comments about 40% are a sibling or residual case of the previous finding (#712: steward identity check added path by path; #702: launch race rewritten three times). `smithy.fix` says "Minimal diff", "Do not expand scope" and dispatches no review [measured, `commands/smithy.fix.prompt:170-172`].
3. **PR size and multi-feature operator PRs.** Mean finding rounds are about 1.0 under 500 changed lines, 2.1 at 500–1499 and 2.9 at 1500 and over [analyst B's figures, not recomputed]. march#652 and #702 (4.2k lines each) hold 50 of 202 later-round findings [measured].
4. **Missing rules for the Major-carrying clusters** [measured on clusters]. See section 3. These are what remain blocking once driver 1 is removed.
5. **Spec ladders on small planning PRs** [measured]. 33 reviewed planning PRs took 90 reviews; #638 (92 lines) took 10 and #744 (86 lines) took 8, although `cut` needs no approval. Each added criterion opened another failure case.
6. **Reviewer is non-exhaustive per pass** [sampled, small]. 23% of sampled later-round findings were on code present at the first pass.
7. **Friction** [measured, minor]. 20 "already reviewed last commit" replies, 12 failed reviews (merged or head changed mid-review), and 80 review-body findings outside mp#33 that never reach the steward (14 of them Major).

## 5. Recommendations

Ranked by expected iteration reduction per unit of effort. **The top 5 are marked.** Smithy template paths are relative to `src/templates/agent-skills/` in this repository; March paths to the root of Balexda/March.

### (c) CodeRabbit settings and rules

**C1 — TOP 1. Only Major and above block approval.**
- Change: add to March's `.coderabbit.yaml` and to a new `.coderabbit.yaml` in March-Private (or set it in the CodeRabbit app, where the other review settings already live; update `docs/reviewer-instructions.md` either way):
  ```yaml
  reviews:
    auto_approvals:
      min_blocking_severity: major
  ```
  March's `scripts/reviewer-instructions.test.mjs` forbids only inline instruction keys, so this passes.
- Evidence: key and semantics confirmed in CR's configuration reference and automatic-approvals page today ("Findings below the threshold stay visible with their original severity, and their discussions can stay open"). 92 of 183 rounds were Minor-only; 89 of those still stand as CHANGES_REQUESTED and the other 3 were change requests later dismissed, so all 92 blocked when posted.
- Expected effect, with R1 below: change-requesting rounds 183 → 76–102 (−44% to −58%). By group, strict replay: forge 74 → 43, planning 38 → 12, operator 39 → 11, march-private 26 → 7.
- Risk: in the replay, 20 Majors on 9 PRs arrived after a Minor-only round and would not have been surfaced (forge 1, operator 9, planning 9, private 1). About 120 Minors would be deferred; roughly 29% of Minors were worth fixing.
- Confidence: medium. The counterfactual is measured; CR's actual behaviour under the key is unobserved. Trial on five forge PRs first.

**C2. One trigger source for re-reviews.** Add `reviews.auto_review.auto_incremental_review: false` so the legate's per-head request (`src/legate/loop/handlers/coderabbit-rereview.ts`) is the only re-review trigger for forge, and planning PRs get one review. Evidence: 20 "already reviewed" replies, 4 "head changed" failures, planning ladders. Effect: small for forge (see the natural experiment), larger for planning (27 later-round findings). Risk: operator and march-private PRs need a manual `@coderabbitai review`; 14 later-round spec Majors would not be raised. Confidence: medium-low. Do after C1 is measured.

**C3. Keep CR off Smithy upgrade PRs; give march-private a rule layer.** In both repos add `reviews.auto_review.ignore_title_keywords: ["Install Smithy", "upgrade Smithy templates"]`. In march-private add `AGENTS.md`, port the `smithy.review-stance`, `smithy.planning-artifacts` and `deployed-snapshot` instruction files, and add `.github/instructions/console-ui.instructions.md`:
  > Async reads carry a generation token; a slower read never replaces a newer one. A confirmation binds to the exact target displayed. An unsent draft is discarded when its question changes. A displayed default is labelled as a default.

  Evidence: 119 findings on mp#33; 41 console findings, 95% fixed. Effect on iterations: small. Confidence: high that it removes the volume.

### (d) Response-side prompt and automation

**R1 — TOP 1 (pairs with C1). Severity- and approval-aware triage.**
- Change: in `commands/smithy.fix.prompt` (Fix Loop Step 1 criteria, about lines 92–103) and `skills/smithy.pr-review/SKILL.prompt`, add:
  > Read the reviewer's severity marker (CodeRabbit: Critical, Major, Minor, Trivial). Always fix Critical and Major. Fix Minor findings in the same push as a Major fix. When the reviewer has approved the current head and every open item is below Major, do not push: reply `Deferred: <reason> — tracked in #<issue>` on each thread and file one follow-up issue listing them. A push would stale the approval and start another round. Decline, citing the rule, a comment that flags behaviour predating this PR, asks for work a later slice or open `SD-` row owns, or was raised against an older commit and no longer applies to the current head. A finding raised on an older commit that still applies is handled like any other.
- Why no legate change is needed: the merge gate counts threads owed a response, not unresolved threads (`src/legate/loop/pure/slice.ts:938-939`, `handlers/babysit.ts:674`), so a reply clears it.
- Owner decision: "defer on any approved head" gives the full effect. A conservative variant ("if this is CR's first review of the PR, fix the Minors once; defer afterwards") keeps most Minor fixes and saves roughly 20% of rounds instead of 44–58%.
- Risk: deferred Minors pile up unless the follow-up issues are forged in batches. CR pushed back on 4 of 15 declines; the per-thread cap of 3 (`babysit.ts:75`) bounds that.
- Confidence: medium.

**R2 — TOP 2. Fix the root cause at every site.**
- Change: replace the three rules at `commands/smithy.fix.prompt:170-172` with:
  > - **Fix the root cause at every site in this pull request.** Before committing a review fix, search the PR's changed files (`git diff --name-only origin/<base>...HEAD`) for the same root cause: the same call without a timeout, the same predicate, the same transition, the same parse. Fix every instance in one commit and list the sites in the reply. Outside the PR's changed files, note and do not fix.
  > - **Minimal diff.** No reformatting or unrelated cleanup.
  > - **Docs that describe the changed behaviour move with it.** If a fix changes what a `contract.md` or `.contracts.md` row states, update that row in the same commit. On a planning-artifact PR, the tasks or spec file is the thing being fixed.
- Evidence: about 40% of sampled later-round findings are sibling or residual cases [sampled, n=140; my read agrees within 35–45%]; 15 of 140 are contract prose the fix rewrote; the current "No task files or spec documents" rule contradicts both planning PRs and CLAUDE.md's contract rule.
- Expected effect: aimed at the 47 later rounds that contained a Major. If a third to a half of chain rounds disappear, 8–15 rounds, concentrated in the worst PRs.
- Risk: larger fix commits give CR more to read. Confidence: medium-low (mechanism not A/B tested; applies automatically only to steward-driven PRs, 55% of later-round findings).

**R3 — TOP 5. Measure rounds and bound the tail.** Emit the metric in section 7. In `src/legate/loop/handlers/babysit.ts` add a per-PR count of change-requesting rounds; at 4, stop redispatching and escalate with the thread chain. Add severity and approval state to `reviewFixMessage` (`src/legate/loop/pure/messages.ts:120-127`). Evidence: the per-thread cap never fires on ladders because each rung is a new thread. Effect: at most 16 rounds trimmed (8 PRs went past 4), converted to operator attention; the main value is that every other change here becomes verifiable. Never auto-merge at the cap. Confidence: high for measurement, low for reduction.

**R4. Smaller items.** Surface review-body findings to the steward only when marked Major or Critical (`skills/smithy.pr-review/scripts/get-comments.sh` queries only `reviewThreads` and `comments`). Replace "STOP and wait for user approval" (`smithy.fix.prompt:112-114`) with a `Steering question:` reply when no human is attached. Raise the 10-item cap (`:38-40`). Each is low effort and low effect.

### (a) Author-side prompts and invariants

**A1 — TOP 3. Write the missing rules, and make forge's self-review read repo rules.**
- New March rules, added to `.github/instructions/runtime-source.instructions.md` and `.github/skills/march-review-runtime/SKILL.md`:
  > - **State machines.** A terminal state accepts no further transition; equal before/after statuses are not progress; every path that completes a spawn checks the same steward identity.
  > - **Across an await.** Re-validate identity or generation after each `await` before writing; settle only the request that completed.
  > - **Restart.** State the diff adds is rebuilt from the fold or registry on cold start, or is documented as ephemeral; durable writes are atomic.
  > - **Git and GitHub.** Paginate past 100 with `pageInfo`; match the head SHA before acting on a review; read plumbing output with `-z`; do not cache `origin/HEAD`.
- Smithy change, `agents/smithy.implementation-review.prompt` Input, new item 12:
  > **Repository review rules** — when present: the `## Code Review Rules` section of `AGENTS.md`, each `.github/instructions/*.instructions.md` whose `applyTo` matches a changed file (skip `excludeAgent: "code-review"`), and any `.github/skills/*/SKILL.md` those files name. Read them before the diff.

  and in `snippets/implementation-review-categories.md`:
  > - **Repository rule violations** — the diff breaks a written repository rule. Quote the rule and its file. Grade at least Important.
  > - **State and concurrency** — a transition accepted from a terminal state; a check-then-act across an `await`; an in-flight result that can overwrite a newer one; in-memory state with no rebuild after restart. For each lifecycle change, list every (state, event) pair the diff touches.
- Then in `commands/smithy.fix.prompt`, before the push: dispatch `smithy-implementation-review` on `git diff <last-reviewed-head>..HEAD` with the same inputs and apply its `apply` findings.
- Evidence: these clusters hold 76 of 166 Majors and no rule file mentions them [grep reported by analyst C; cluster counts measured]. Forge's self-review inputs are the plan, spec, data model, contracts and diff only [measured].
- Expected effect: fewer round-1 Majors, and the same rules reach CR at once, so what it would have raised later arrives in round 1. Size unknown.
- Risk: longer forge runs; false "missing transition" findings. Confidence: low-medium. The self-review step on fix diffs is worth little without the new inputs.

**A2. Plan-side failure coverage.** Add a row to cut's refine table (`commands/smithy.cut.prompt:64-72`):
  > | **Failure and retry coverage** | For each slice that adds a request, write, wait or state change: is behaviour defined when it fails, times out, is retried or is observed twice? If a slice defines a state machine, is there a transition table? |

  Evidence: 50 spec-gap findings, 18 Major, and cut's table has no such category [measured]. Confidence: low-medium (audit sample for this cluster is 5).

**A3. PR size rule for operator sessions.** Add to `AGENTS.md` Working Rules: "A PR over about 1,500 changed lines that bundles several features is split before review." Evidence: driver 3. Cannot be enforced by the loop.

### (b) Deterministic pre-PR gates

**G1 — TOP 4. A lint step, test-runner guards and a TOML check.**
- Add `npm run lint` (ast-grep or ESLint; March has neither today, although forge's Validation step already lists "Lint"). Rules: ban `execFileSync|spawnSync|execSync` under service and loop paths with a checked-in baseline (26 non-test files under `src/` reference them today); `fetch` without `signal`; `rejectUnauthorized: false`; a GraphQL `first: 100` with no `pageInfo`.
- `scripts/test-taxonomy.mjs`: fail an `@l0` file that imports `node:child_process`, `node:net` or `node:http`. `scripts/run-layered-tests.mjs`: for `@ci` layers unset `MARCH_OTEL` and point the OTLP endpoint at a closed port (a rough grep finds at least 10 test files on `main` that call `initOtel` with no `shutdown`).
- CI in all three repos: `python3 -c 'import tomllib,glob;[tomllib.load(open(f,"rb")) for f in glob.glob(".codex/agents/*.toml")]'`. Then regenerate the snapshots: `toCodexAgentToml` already escapes backslashes, but smithycli's own committed snapshot still fails.
- Forge Validation: also run `npm run test:taxonomy` and `npm run docs:contracts:check` locally (advisory, as CLAUDE.md requires).
- Evidence: blocking I/O, test hygiene, template rules and traceability are 97 findings (17%), recurring across PRs (sync exec in 7 PRs, live OTLP in 6, L0/L1 tags in 5).
- Expected effect: removes those classes for good. Iteration effect is modest once C1 is in place, because only 21 of the 97 are Major.
- Confidence: high for the findings removed, medium for rounds.

**G2. Pilot: run CodeRabbit before the PR exists.** CR ships a CLI (`coderabbit review --agent --base <branch>`, API-key login for headless use; verified in CR's CLI docs today). Running it in forge Validation and before a `smithy.fix` push would move rounds out of the PR. Unknowns: usage cost (7 PRs already hit "included reviews used"), key handling in spawn containers, and CR's own statement that CLI and PR reviews differ. Pilot on a few forge slices before deciding.

## 6. What not to do

- **Do not drop forge's `botApproval` gate.** Majors are about 76% worth fixing and later rounds carry as many Majors as first rounds.
- **Do not tell stewards to decline or ignore all Minor findings.** About 77% are real. Defer them only on an approved head, with an issue.
- **Do not `path_filters` away `docs/subsystems/**`, `specs/**` or the Smithy snapshot.** Contract drift is real, specs are where state machines get defined, and the snapshot findings included a live Critical. Use C1 and the title filter instead.
- **Do not switch `reviews.profile`** to cut noise. Nitpicks are review-body items the steward never sees, so rounds would not change.
- **Do not read "66% on fix lines" as "fixes are mostly regressions".** It is location, not cause.
- **Do not add self-review to `smithy.fix` without new rule inputs.** The same sub-agent already runs before the PR and misses these classes.
- **Do not auto-merge at a round cap, and do not lower `REVIEW_FIX_MAX_ROUNDS`.** Escalate instead.
- **Do not make `docs:contracts:check` a CI gate.** CLAUDE.md forbids it.
- **Do not put `path_instructions` or `tone_instructions` in March's `.coderabbit.yaml`.** The repo test fails and the single-source rule design breaks.
- **Do not hand-edit the deployed Smithy snapshot** to fix the mp#33 findings. Fix `smithycli/src/templates` and regenerate.
- **Do not use `@coderabbitai full review` on every push** to catch pre-existing issues; it burns usage and reopens settled points.

## 7. Open questions and what to measure next

1. **Does CR approve with Minor threads open under `min_blocking_severity: major`?** Trial on five forge PRs; check the review state on a Minor-only round.
2. **How good are trailing Minor findings?** Audit 30 Minor findings from Minor-only rounds. If more than about half are worth fixing, use the "fix once, then defer" variant.
3. **Regression, residual or independent?** Tag 50 later-round findings against the fix diff. This decides how much R2 and A1 can deliver.
4. **What changed around 11/22?** "Auto reviews disabled" notices stop there. Run `@coderabbitai configuration` on one PR in each repo and record the app-level settings.
5. **Do operator sessions use `/smithy.fix`?** If not, R1 and R2 miss 45% of later-round findings.
6. **Are deferred Minors ever fixed?** Track closure of the follow-up issues.
7. **SmithyCLI:** collect its PR review data; triage the 91 unique mp#33 items against `src/templates`.

**Suggested telemetry.** Herald already observes reviews per head and the legate owns the merge transition. Record at merge, alongside the existing `march.legate.review.*` instruments in `src/observability/loop-metrics.ts`, with low-cardinality labels only:
- Histogram `march.legate.pr.review_rounds` — labels `task_type`, `reviewer`, `kind` = `changes_requested` | `minor_only` | `approved`.
- Counter `march.legate.review.findings` — labels `reviewer`, `severity`, `round` = `first` | `later`.
- Attributes on the existing `herald.pr.merged` span: `march.review.rounds`, `march.review.minor_only_rounds`, `march.review.fix_pushes`, `march.review.first_review_to_merge_seconds`.

Baseline from this dataset for forge: 3.6 CR reviews and 1.5 change-requesting rounds per reviewed PR (p90 across all PRs is 7 reviews); overall, 50% of change-requesting rounds are Minor-only. Targets after C1 and R1: change-requesting rounds per forge PR at or below 0.9, Minor-only blocking rounds near zero, and no rise in post-merge defects traced to deferred items.

## Appendix: verified in this pass, and provenance

- Nothing was written to the repositories during the analysis.
- Verified in source: `smithy.fix` rule text and 10-item cap; forge self-review inputs; `Any | Minor | Any → note` routing (`snippets/review-protocol.md`); merge policy and head-SHA approval; `REVIEW_FIX_MAX_ROUNDS = 3`; CR daily cap `Infinity` (`src/legate/loop/pure/review-budget.ts:17`); merge gate keyed on threads owed a response; no lint script; march-private has no `AGENTS.md`, `CLAUDE.md`, `.coderabbit.yaml` or `.github/instructions`; TOML parse failure in March (line 192), march-private (line 257) and smithycli (line 192). March is on Smithy 0.5.15; smithycli source is 0.5.16.
- Verified in CR docs on 2026-11-28: `reviews.auto_approvals.min_blocking_severity` (`major` | `critical`), `reviews.auto_review.auto_incremental_review`, `ignore_title_keywords`, `auto_pause_after_reviewed_commits` (default 5), and the `coderabbit review` CLI.
- Spot-checked on `main`: fixes for the #702 monotonic-clock, #652 `__proto__` and #635 review-pagination findings are present, consistent with the "fixed" labels.
