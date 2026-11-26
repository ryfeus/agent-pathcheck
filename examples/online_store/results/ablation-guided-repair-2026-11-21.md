# Online-store guided repair experiment, November 21, 2026

## Observed results

Guided push completed **51/54** tasks correctly, compared with **39/54** for validation alone. Hinted lookup completed **53/54**, compared with **52/54** for optional semantic lookup. Across the 216 validated trials there were **0 wrong completed structured answers**. All 270 scheduled trials ran, with 0 infrastructure errors. The four contrasts below pair the same scenario and repeat within this sweep.

| Mode | Correct / scheduled | Correct on first workflow | Correct after repair | Wrong structured answers | No completed answer | Infra errors |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Tools only | 36/54 | 26 | 10 | 18 | 0 | 0 |
| Validation only | 39/54 | 27 | 12 | 0 | 15 | 0 |
| Semantic lookup | 52/54 | 26 | 26 | 0 | 2 | 0 |
| Hinted lookup | 53/54 | 21 | 32 | 0 | 1 | 0 |
| Guided push | 51/54 | 29 | 22 | 0 | 3 | 0 |

## Paired comparisons

| Treatment vs baseline | Accuracy change (pp) | Wins | Losses | Ties | Pairs excluded |
| --- | ---: | ---: | ---: | ---: | ---: |
| Validation only vs Tools only | +5.6 | 7 | 4 | 43 | 0 |
| Semantic lookup vs Validation only | +24.1 | 14 | 1 | 39 | 0 |
| Guided push vs Validation only | +22.2 | 14 | 2 | 38 | 0 |
| Hinted lookup vs Semantic lookup | +1.9 | 2 | 1 | 51 | 0 |

The guided and validation-only groups had 29 and 27 correct first workflows. The hinted and semantic groups had 21 and 26. Hints and page pushes arrive only after a rejection, so the first-workflow gaps cannot be credited to repair feedback. Each trial generated its workflow and, where applicable, its plan independently.

| Treatment vs baseline | Repeat 1 W/L/T | Repeat 2 W/L/T | Repeat 3 W/L/T | Fixed-policy W/L/T | Planner W/L/T |
| --- | ---: | ---: | ---: | ---: | ---: |
| Validation only vs Tools only | 1/0/17 | 3/2/13 | 3/2/13 | 7/2/36 | 0/2/7 |
| Semantic lookup vs Validation only | 5/0/13 | 4/0/14 | 5/1/12 | 11/1/33 | 3/0/6 |
| Guided push vs Validation only | 4/1/13 | 5/1/12 | 5/0/13 | 11/2/32 | 3/0/6 |
| Hinted lookup vs Semantic lookup | 0/0/18 | 1/1/16 | 1/0/17 | 2/1/42 | 0/0/9 |

## What happened after a rejection

| Mode | Rejected trials | Failed submissions | Failures without rule ID | Later submissions | Later submissions per rejected trial | Hints | Page pushes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Tools only | 6 | 8 | 7 | 8 | 1.33 | 0 | 0 |
| Validation only | 27 | 65 | 12 | 50 | 1.85 | 0 | 0 |
| Semantic lookup | 28 | 44 | 11 | 42 | 1.50 | 0 | 0 |
| Hinted lookup | 33 | 55 | 18 | 54 | 1.64 | 37 | 0 |
| Guided push | 25 | 35 | 9 | 32 | 1.28 | 0 | 26 |

Guided push averaged 1.28 subsequent workflows per rejected trial versus 1.85 with validation alone. Hinted lookup averaged 1.64 versus 1.50 with optional semantic access. Each denominator includes trials that stopped immediately after a rejection. The rejected subsets can differ in difficulty.

Of 33 rejected hinted trials, **19 (57.6%)** subsequently read a previously hinted rule page. Among the 26 trials that actually received a hint, the rate was **19/26 (73.1%)**. Each trial counts once. Agents chose whether to retrieve, so this subset cannot isolate the effect of reading a page.

In refund repeat 1, the rejection said “Refund decision must use this request's customer, line and delivery.” The first workflow checked those fields and chose auto-approval at the exact limit, but used a free-text reason. With the refund rule and claim page in hand, the next workflow used the request amount and the required `within_policy` code and passed. The same validator and wording ran in every validated mode. [Guided refund trace](../../../traces/online_store/examples/12-guided-refund-repair.md)

In 60-day loyalty repeat 2, the hinted agent guessed a list of IDs after its first rejection, received the hint again, then read the rule. Its next workflow passed, although its 31-day-month approximation could misclassify other dates. In repeat 1 the guided agent received both pages, subtracted day-of-month fields across a month boundary, and stopped after another rejection. It claimed in prose that nobody qualified and produced no checked candidate. [Hinted repair](../../../traces/online_store/examples/13-hinted-loyalty-repair.md) · [Guided failure](../../../traces/online_store/examples/14-guided-loyalty-failure.md)

Blocked returns illustrates where guidance cannot trigger. In guided repeat 1 the underlying read hit a real row limit, but the top-level final-expression error had no rule ID. Both submissions failed without a page push. [Blocked-return trace](../../../traces/online_store/examples/15-guided-blocked-return.md)

The guided agent missed one 60-day loyalty trial and two blocked-return trials. It passed all three repeats of category comparison, planner comparison, 60-day churn and refund. Validation alone missed every repeat of those four scenarios. The hinted agent missed one blocked-return trial. Its two paired wins over optional lookup came on category comparison and product margin.

Initial instructions and tool descriptions match each treatment’s baseline. The new snapshots also generate reference pages for engine and claim rule IDs absent from the original store catalogue. The hinted agent can look up those pages. The guided agent sees pages only when its workflow receives a qualifying rejection.

## Work and latency

| Mode | Workflow calls | Planning attempts | Lookup-only turns | Input tokens | Output tokens | Tokens / correct task | Median s | p90 s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Tools only | 67 | 10 | 0 | 453,052 | 19,062 | 13,114.3 | 6.578 | 8.854 |
| Validation only | 104 | 11 | 0 | 953,104 | 32,237 | 25,265.2 | 8.129 | 17.681 |
| Semantic lookup | 96 | 12 | 13 | 1,035,389 | 30,368 | 20,495.3 | 7.966 | 18.197 |
| Hinted lookup | 108 | 12 | 24 | 1,266,866 | 32,927 | 24,524.4 | 8.462 | 17.904 |
| Guided push | 86 | 10 | 0 | 835,508 | 25,691 | 16,886.3 | 7.927 | 11.255 |

Token totals include failures, planning and all model requests. Pushed pages count as ordinary model input on the next request. Live latency includes planning and workflows. The timer stops before host grading and replay.

Guided push used 33.2% fewer tokens per correct task than validation alone. Hinted lookup used 19.7% more than optional semantic access.

## Scenario results

| Scenario | Tools only | Validation only | Semantic lookup | Hinted lookup | Guided push |
| --- | ---: | ---: | ---: | ---: | ---: |
| category-comparison | 0/3 | 0/3 | 2/3 | 3/3 | 3/3 |
| churn | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| churn-active-60 | 0/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| composed | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| loyalty | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| loyalty-active-60 | 0/3 | 2/3 | 3/3 | 3/3 | 2/3 |
| planner-comparison | 2/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| planner-customers | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| planner-suppliers | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| product-margin | 2/3 | 2/3 | 2/3 | 3/3 | 3/3 |
| promotion-review | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| refund | 0/3 | 0/3 | 3/3 | 3/3 | 3/3 |
| restock | 1/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| restock-corrected | 1/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| return-rate | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| returns-blocked | 3/3 | 2/3 | 3/3 | 2/3 | 1/3 |
| revenue | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| shipments | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |

| Subset | Tools only | Validation only | Semantic lookup | Hinted lookup | Guided push |
| --- | ---: | ---: | ---: | ---: | ---: |
| 15 fixed-policy scenarios | 28/45 | 33/45 | 43/45 | 44/45 | 42/45 |
| 3 planner scenarios | 8/9 | 6/9 | 9/9 | 9/9 | 9/9 |
| Repeat 1 | 12/18 | 13/18 | 18/18 | 18/18 | 16/18 |
| Repeat 2 | 12/18 | 13/18 | 17/18 | 17/18 | 17/18 |
| Repeat 3 | 12/18 | 13/18 | 17/18 | 18/18 | 18/18 |

## Semantic lookup and offline checks

| Mode | Trials with lookup | Successful reads / calls | Before first workflow | During repair | Justified abstentions | Exact plans | Contract passes | Replay passes / applicable |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Tools only | 0 | 0/0 | 0 | 0 | 5 | 9/9 | 36/54 | 5/12 |
| Validation only | 0 | 0/0 | 0 | 0 | 4 | 9/9 | 39/54 | 9/12 |
| Semantic lookup | 13 | 13/13 | 0 | 13 | 5 | 9/9 | 52/54 | 11/12 |
| Hinted lookup | 23 | 23/24 | 0 | 24 | 5 | 9/9 | 53/54 | 12/12 |
| Guided push | 0 | 0/0 | 0 | 0 | 4 | 9/9 | 51/54 | 12/12 |

The primary grade checks the latest candidate against the fixture, including the exact plan for planner tasks and a matching unresolved required-read block for abstentions. The contract and replay columns audit retained code offline. Final model prose is unverified.

## Scope and evidence

This was one pre-registered sweep of 18 synthetic scenarios with three repeats, using `gpt-6-luna`, seed 20261121 and concurrency 2. Earlier runs used the same scenarios. These are descriptive, within-sweep comparisons. The scenarios are not a held-out test, and the three repeats do not establish significance or production reliability.

All 90 scenario/mode preflight checks passed. Verification checked both artifacts for each trial, reconciled usage with recorded model responses and confirmed a stable source hash of `7924d2c3cb0b1fffe85ed74473427a9d36cee6004832b119a2b7c0ab85ba7f01`. The pre-registration was committed before the live run at `2c9a3135027e`. The branch ran the sweep at `0f5c0fdac95c`. [Per-trial outcomes](ablation-guided-repair-2026-11-21-trials.csv) · [Readable traces](../../../traces/online_store/README.md)

## Pre-registration

We expect directing a rejected workflow to its active rule to improve correct completed tasks and reduce subsequent submissions. Hinted agents can choose to read the named rule. Guided agents receive the full rule and its applicable claim entity immediately. We expect similar first-workflow accuracy within each comparison because initial interfaces match. The safety criterion is zero wrong structured answers in every validated mode.

Run all five modes in one sweep of 18 synthetic scenarios × three repeats (54 scheduled trials per mode, 270 total). Use the existing gpt-6-luna configuration, low reasoning effort, 2,500 output tokens, eight workflow/final turns, six workflow submissions, three planning attempts, and eight calls and eight separate lookup turns in lookup-enabled modes. Shuffle scenario/repeat blocks with seed 20261121, rotate mode order, and run two blocks concurrently. Planning runs independently per trial.

The primary outcome is correct completed tasks out of 54 per mode, using the existing hidden grader, exact plans, and justified-block requirement. Compare guided minus validation-only and hinted minus validation-semantic within this sweep. Report percentage-point differences, paired wins/losses/ties by scenario and repeat, raw denominators and infrastructure exclusions. Retain the two original contrasts and the fixed-policy/planner, scenario and repeat breakdowns.

Secondary outcomes include first-workflow correctness, wrong completed structured answers, and workflow submissions strictly after the first failed submission (total and mean per rejected trial, including zero). Count top-level failed submissions, missing rule IDs, hints and pushed contexts. A caught rejection in a successful workflow does not count. Hint adoption counts a trial once when a later successful lookup resolves to a previously hinted page. Report adoption among all rejected hinted trials and among trials receiving hints. Report input/output tokens, tokens per correct task and median/p90 live latency. Pushed text enters ordinary API input accounting. Offline contract audits and replays remain separate from live feedback and latency.

Preflight must pass all 90 scenario/mode combinations before API calls. Stop admitting trials on the fourth infrastructure-failed trial, drain in-flight work, and report partial counts. Keep failures without selective reruns. Record an observed hinted repair, guided repair, and failure after pushed context if available. Report any wrong validated structured answer. Document the existing refund rejection wording and compare it with the failing code. These are descriptive comparisons on previously used scenarios, with three repeats and no held-out evaluation.
