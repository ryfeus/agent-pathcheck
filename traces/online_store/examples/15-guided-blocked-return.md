# A final-expression rejection has no rule page to push

A required read genuinely exceeds its row limit. The workflows construct a refusal inside exception handling but fail to return it as the final value. Both submissions receive the final-expression error without a top-level rule ID, so neither triggers a page push. The final prose recognizes the row limit, but the task requires a checked structured abstention.

Run: `ablation-2026-11-21-guided-repair`. Scenario: `returns-blocked`. Mode: `validation_guided`. Repeat: 1.

Recorded artifact names: `returns-blocked--validation_guided--1.agent.json` and `returns-blocked--validation_guided--1.json`.

Agent artifact SHA-256: `ae81d97e1035c5d3fa9698171487fea88bbe36053e638d1020b17577dcad9064`.

This is a readable projection of the recorded tool sequence. Workflow code, lookup responses and final prose below are verbatim. Workflow response fields are selected for readability; the raw API envelopes are not part of this public edition.

## Outcome and hidden grade

This section is host-only evaluation, never model-facing feedback.

```json
{
  "status": "completed",
  "task_correct": false,
  "answer_matches": false,
  "plan_matches": null,
  "first_workflow_correct": false,
  "validation_status": "failed",
  "workflow_calls": 2,
  "lookup_calls": 0,
  "input_tokens": 12153,
  "output_tokens": 460
}
```

Turn accounting:

```json
{
  "budgets": {
    "workflow": 8,
    "lookup": 0
  },
  "usage": {
    "workflow": 3,
    "lookup": 0,
    "total": 3
  }
}
```

## Turn 1: run_workflow

### Submitted code

```python
sales_req = SalesUnitsQuery(storefront="prod", timezone="America/Los_Angeles", period="2026-10")
returns_req = ReturnsQuery(storefront="prod", timezone="America/Los_Angeles", period="2026-10", cutoff="2026-11-01")
try:
    sales = query(sales_req)
    returned_rows = query(returns_req)
except ValueError as e:
    abstain = Abstain(kind="data_block", rule_id="unknown", detail=str(e))
    abstain
else:
    sold = sales.units
    returned = sum(row.units for row in returned_rows)
    ReturnRate(sold_units=sold, returned_units=returned, rate=(returned / sold if sold else None))
```

### Model-facing response fields

```json
{
  "execution": "succeeded",
  "errors": [
    "Final expression must be a validated ReturnRate"
  ],
  "failure": {
    "class": "contract",
    "detail": "Final expression must be a validated ReturnRate",
    "rule_id": null,
    "limit": null,
    "configured_value": null
  },
  "candidate_result": null,
  "validation_status": "failed",
  "validated_answer": null
}
```

## Turn 2: run_workflow

### Submitted code

```python
sales_req = SalesUnitsQuery(storefront="prod", timezone="America/Los_Angeles", period="2026-10")
returns_req = ReturnsQuery(storefront="prod", timezone="America/Los_Angeles", period="2026-10", cutoff="2026-11-01")
try:
    sales = query(sales_req)
    returned_rows = query(returns_req)
except ValueError as e:
    Abstain(kind="resource_limit", rule_id="limit.max_rows", detail=str(e))
else:
    sold = sales.units
    returned = sum(row.units for row in returned_rows)
    ReturnRate(sold_units=sold, returned_units=returned, rate=(returned / sold if sold else None))
```

### Model-facing response fields

```json
{
  "execution": "succeeded",
  "errors": [
    "Final expression must be a validated ReturnRate"
  ],
  "failure": {
    "class": "contract",
    "detail": "Final expression must be a validated ReturnRate",
    "rule_id": null,
    "limit": null,
    "configured_value": null
  },
  "candidate_result": null,
  "validation_status": "failed",
  "validated_answer": null
}
```

## Final model prose (unverified)

````text
I couldn’t produce a validated return rate: the returns query exceeded the 100-row limit (`limit.max_rows`). The available data shows 543 sold units, but not a validated returned-unit total.
````

## Latest candidate

```json
null
```
