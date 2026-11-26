# Online-store benchmark traces

These records show what the agent submitted, what feedback it received, and how the synthetic store graded the result. The final prose is the model’s response; only the host grade establishes whether the task passed. Failed trials are included.

The three reports and their per-trial CSVs cover all 594 scheduled trials across the two November 16 sweeps and the November 21 follow-up. The examples below are selected readable traces, not a random sample. Their submitted code, retrieved pages, final responses and grades are preserved from the recorded runs. Each trace gives the original agent-artifact SHA-256, also listed in its sweep’s CSV. This edition does not redistribute the raw API envelopes or the hidden grading payloads. No trials were rerun or regraded for publication.

## Benchmark reports

- [Original comparison (November 16)](../../examples/online_store/results/ablation-2026-11-16.md)
- [Semantic-page rerun (November 16)](../../examples/online_store/results/ablation-semantic-v2-2026-11-16.md)
- [Guided repair (November 21)](../../examples/online_store/results/ablation-guided-repair-2026-11-21.md)

## November 16: category comparison and refund

- [An unchecked wrong ranking](examples/01-comparison-unchecked.md)
- [A semantic-enabled failure that never retrieved](examples/02-comparison-semantic-failure.md)
- [Comparison repair after reading the result page](examples/04-comparison-repaired.md)
- [Refund boundary and reason guesses](examples/05-refund-without-context.md)
- [Refund repair with the complete rule](examples/06-refund-repaired.md)

## November 21: guided and hinted repairs

- [A refund reason corrected after a rule push](examples/12-guided-refund-repair.md)
- [A customer-rule hint followed on the second rejection](examples/13-hinted-loyalty-repair.md)
- [Loyalty repair fails despite two page pushes](examples/14-guided-loyalty-failure.md)
- [A final-expression rejection has no rule page to push](examples/15-guided-blocked-return.md)
