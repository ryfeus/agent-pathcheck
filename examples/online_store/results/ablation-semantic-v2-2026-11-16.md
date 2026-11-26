# Online-store semantic-page and lookup-budget rerun

## Observed findings — November 16, 2026

The full rerun completed **162/162 trials with zero infrastructure failures**. Validation plus semantic access reached **52/54 correct completed tasks (96.3%)**, compared with **41/54 (75.9%)** for validation alone: **+20.4 percentage points**, with **11 paired wins, zero losses and 43 ties**. All failures are retained; none were selectively rerun.

| Mode | Original run | This rerun | Change |
| --- | ---: | ---: | ---: |
| `tools_only` | 35/54 (64.8%) | 33/54 (61.1%) | −3.7 pp |
| `validation_only` | 41/54 (75.9%) | 41/54 (75.9%) | 0.0 pp |
| `validation_semantic` | 39/54 (72.2%) | 52/54 (96.3%) | +24.1 pp |

Relative to the [original comparison](ablation-2026-11-16.md), semantic mode gained 13 successes and lost none when paired by scenario and repeat. These are independent model runs, not a deterministic replay. The unchanged controls also varied: tools-only had four wins and six losses across runs; validation-only had two wins and two losses.

## Changes and controls

The generated rule, query and output pages now include exact comparison and customer ordering, refund decision precedence and canonical reasons, restock eligibility, promotion joins and abstention requirements. Relevant host helper implementations and their hashes accompany the prose. Active configuration values are included; fixture data, expected answers and hidden grades are excluded. Generated-content checks detect stale helper source and preserve authored page tails.

Semantic mode now receives **eight workflow/final-reply turns plus eight lookup-only turns**. The six-workflow-submission and eight-lookup-call limits remain. Mixed responses use a workflow turn. Exhausting retrieval withdraws that tool while preserving remaining workflow turns. The shared loop retains its original behavior for callers that do not opt into this separate allowance.

The model (`gpt-6-luna`), low reasoning effort, 2,500 output tokens per request, three planning attempts, 18 scenarios, three repeats, scheduling seed (`20261116`) and concurrency (two) are unchanged. Preflight hashes confirm identical fixtures, canonical contracts, common callable descriptions and the semantic index across all 54 scenario/mode combinations. No-context instructions are unchanged. Semantic-mode instructions change only to explain the new turn accounting. Lookup remains optional named-page retrieval, without embeddings or preloaded relevant pages.

## What the traces show

- **15/54 semantic trials used lookup**, with one successful read each. All 15 reads happened during repair, and all 15 trials ultimately passed. The first workflow after lookup passed in 14/15; one refund trial needed another repair.
- Refund improved from **0/3 to 3/3**, and 60-day churn from **0/3 to 3/3**. Every new success in these two scenarios read the corresponding revised page. Category comparison improved from **0/3 to 2/3**; both successful repeats read the result page with the exact signed-change ordering.
- Ten of the 11 semantic wins over validation-only used lookup. The other win, planner-comparison repeat 3, did not. Optional lookup is self-selected, so the 15/15 lookup subset is not an unbiased estimate of retrieval effectiveness.
- The two remaining semantic failures were **category-comparison repeat 1** and **planner-comparison repeat 1**. Both repeatedly failed the final result contract and made **zero lookups**. Neither published an incorrect checked answer; their final prose is unverified.
- First-workflow accuracy was **25/54 in both validation modes**. Semantic mode repaired 27 tasks versus 16 with validation alone; its observed advantage emerged during repair.
- **No semantic trial needed more than six total model responses**, including its final reply. The new budget removes the old coupling and is covered by tests that exceed eight total responses, but this sweep did not exercise that additional capacity. The data therefore do **not** establish an accuracy gain from extra turns alone. Successful repairs after reading complete rules support the usefulness of the richer pages, while a separate factorial experiment would be needed to isolate each change causally.

## Cost and verification

Semantic mode used **1,206,549 total tokens**, **29.3% more** than validation-only. Because it completed more tasks correctly, tokens per correct task were **23,202.9 versus 22,752.3**, a **2.0% increase**. Median live latency was **9.550 versus 8.244 seconds**; p90 was **18.592 versus 19.576 seconds**. Compared with the original semantic run, tokens per correct task fell **18.9%** despite total token usage rising 8.1%.

All **324 raw-agent and graded-trial artifacts** passed SHA-256 verification. Recorded API usage reconciles exactly to **2,562,200 input tokens and 83,046 output tokens**. All 27 independently generated plans matched their expected normalized plans. The run source hash remained `cac88cdc8dcc6d980477f03faed2844a1d3399b99f93cbdcbac5f3911db4a7fe` throughout. The sweep took 1,028.95 seconds including interleaved offline grading and excluding preflight; per-trial live latency excludes its offline grading.

Verification passed **82 core tests**, **65 online-store tests**, **21 offline acceptance checks with replays**, and **54 benchmark preflight checks**. The core/store suites cover separate turn accounting, unchanged default behavior, lookup-call exhaustion, mixed responses, generated-page freshness, exact rule boundaries and absence of fixture data in generated details. Documentation checks passed.

The [per-trial outcomes](ablation-semantic-v2-2026-11-16-trials.csv) include the scenario, mode, repeat, grade, token usage and original agent-artifact hash for every trial. See the [readable trace examples](../../../traces/online_store/README.md) for selected tool sequences. Raw API payloads are not included in this edition.

These are descriptive results on synthetic fixtures with only three repeats per scenario. Model randomness, independent planning, prompt caching and optional lookup limit generalization. Both page contents and budget instructions changed together. This run demonstrates improved observed completion with semantic access; it does not establish statistical significance, production reliability or an isolated turn-budget effect.

## Complete rerun metrics

Model: `gpt-6-luna`. Completed trials: 162/162. Scheduling seed: 20261116. Repeats: 3.

All modes retain typed queries and intermediate tool checks. Only final correctness enforcement and access to semantic pages vary. Semantic lookup is optional. Planning is independent per trial. Contract audits and replays run afterward and never guide model repairs.

| Mode | Correct / all | Evaluable accuracy | First-workflow accuracy | Repairs | Incorrect answers | Infra errors | Lookups |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| tools_only | 33/54 | 61.1% | 48.1% | 7 | 17 | 0 | 0 |
| validation_only | 41/54 | 75.9% | 46.3% | 16 | 0 | 0 | 0 |
| validation_semantic | 52/54 | 96.3% | 46.3% | 27 | 0 | 0 | 15 |

| Mode | Workflow calls | Planning attempts | Input tokens | Output tokens | Tokens / correct task | Median s | p90 s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| tools_only | 69 | 13 | 486,153 | 19,700 | 15328.9 | 7.525 | 11.17 |
| validation_only | 103 | 10 | 901,218 | 31,626 | 22752.3 | 8.244 | 19.576 |
| validation_semantic | 105 | 10 | 1,174,829 | 31,720 | 23202.9 | 9.55 | 18.592 |

## Paired comparisons

- `validation_only − tools_only`: 14.815 percentage points; 9 wins, 1 losses, 44 ties. 0 pairs excluded for infrastructure errors.
- `validation_semantic − validation_only`: 20.37 percentage points; 11 wins, 0 losses, 43 ties. 0 pairs excluded for infrastructure errors.

## Scenario results

Correct completed tasks / trials:

| Scenario | tools_only | validation_only | validation_semantic |
| --- | ---: | ---: | ---: |
| category-comparison | 0/3 | 0/3 | 2/3 |
| churn | 3/3 | 3/3 | 3/3 |
| churn-active-60 | 0/3 | 0/3 | 3/3 |
| composed | 3/3 | 3/3 | 3/3 |
| loyalty | 3/3 | 3/3 | 3/3 |
| loyalty-active-60 | 0/3 | 3/3 | 3/3 |
| planner-comparison | 1/3 | 0/3 | 2/3 |
| planner-customers | 3/3 | 3/3 | 3/3 |
| planner-suppliers | 3/3 | 3/3 | 3/3 |
| product-margin | 2/3 | 3/3 | 3/3 |
| promotion-review | 3/3 | 3/3 | 3/3 |
| refund | 0/3 | 0/3 | 3/3 |
| restock | 2/3 | 3/3 | 3/3 |
| restock-corrected | 1/3 | 3/3 | 3/3 |
| return-rate | 3/3 | 3/3 | 3/3 |
| returns-blocked | 0/3 | 2/3 | 3/3 |
| revenue | 3/3 | 3/3 | 3/3 |
| shipments | 3/3 | 3/3 | 3/3 |

## Fixed-policy and planner scenarios

- fixed_policy: tools_only: 26/45 correct; validation_only: 35/45 correct; validation_semantic: 44/45 correct.
- planner: tools_only: 7/9 correct; validation_only: 6/9 correct; validation_semantic: 8/9 correct.

## Repeat results

- Repeat 1: tools_only: 12/18 correct; validation_only: 14/18 correct; validation_semantic: 16/18 correct.
- Repeat 2: tools_only: 10/18 correct; validation_only: 14/18 correct; validation_semantic: 18/18 correct.
- Repeat 3: tools_only: 11/18 correct; validation_only: 13/18 correct; validation_semantic: 18/18 correct.

## Retrieval and offline checks

- tools_only: lookup adoption 0/54; 0/0 successful reads; phases {}. Offline contract passes 31/54; replay robustness 6/12; justified abstentions 2; exact plans 9/9.
- validation_only: lookup adoption 0/54; 0/0 successful reads; phases {}. Offline contract passes 41/54; replay robustness 9/12; justified abstentions 5; exact plans 9/9.
- validation_semantic: lookup adoption 15/54; 15/15 successful reads; phases {'during_repair': 15}. Offline contract passes 52/54; replay robustness 11/12; justified abstentions 6; exact plans 9/9.

The semantic mode has eight workflow/final-reply turns and eight additional lookup-only turns, with six workflow submissions and eight lookup calls. Mixed responses consume a workflow turn; exhausting lookup budget withdraws that tool while leaving remaining workflow turns available.

- tools_only: 123 workflow/final-reply turns and 0 lookup-only turns.
- validation_only: 157 workflow/final-reply turns and 0 lookup-only turns.
- validation_semantic: 159 workflow/final-reply turns and 15 lookup-only turns.

## Interpretation and artifacts

Answer accuracy uses the retained fixture projections; offline contract audits additionally check complete output and evidence requirements. Correct abstentions require an exact justified block. Free-form final prose is unverified. Tokens per correct task include all trial usage, including failures. Live latency includes planning and workflow execution but excludes offline grading.

This is a descriptive comparison on 18 synthetic scenarios with three repeats by default. Independent planning, model randomness, optional lookup adoption and prompt caching limit causal interpretation. A semantic-mode difference measures access to the index and lookup together; zero lookups cannot demonstrate a retrieval benefit. There is no claim of statistical significance or production reliability.

The tables above summarize the original sweep. The accompanying CSV records the individual trial outcomes, including failures.
