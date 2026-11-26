# An unchecked wrong ranking

The total and all six signed category deltas are correct, but the rows are alphabetical. The required order is descending signed change, then label and key. With final validation disabled, the candidate survives; hidden fixture grading rejects it. This is an ordering failure, not an arithmetic failure.

Run: `ablation-2026-11-16-semantic-v2`. Scenario: `category-comparison`. Mode: `tools_only`. Repeat: 3.

Recorded artifact names: `category-comparison--tools_only--3.agent.json` and `category-comparison--tools_only--3.json`.

Agent artifact SHA-256: `0557785d5625c81dcee29ab4cdab118e0eebcd8294c087099ebd023f60a82b9e`.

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
  "validation_status": "not_run",
  "workflow_calls": 1,
  "lookup_calls": 0,
  "input_tokens": 7710,
  "output_tokens": 515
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
    "workflow": 2,
    "lookup": 0,
    "total": 2
  }
}
```

## Turn 1: run_workflow

### Submitted code

```python
try:
    q1 = MeasureQuery(storefront="prod", timezone="America/Los_Angeles", metric="net_revenue", group_by="category", period="2026-09", region="all", channel="all", customer_tier="all")
    sep = query(q1)
    q2 = MeasureQuery(storefront="prod", timezone="America/Los_Angeles", metric="net_revenue", group_by="category", period="2026-10", region="all", channel="all", customer_tier="all")
    octo = query(q2)
except ValueError as e:
    text = str(e)
    # required read blocks must be returned as an abstention
    if "data_block" in text or "resource_limit" in text:
        raise
    raise
bysep = {r.key: r for r in sep}
byoct = {r.key: r for r in octo}
rows = []
for k in sorted(set(bysep) | set(byoct)):
    a = bysep.get(k)
    b = byoct.get(k)
    rows.append(MeasureRow(key=k, label=(b.label if b else a.label), before=(a.value if a else 0), after=(b.value if b else 0), value=(b.value if b else 0) - (a.value if a else 0)))
MetricResult(rows=rows, total=sum(r.value for r in rows))
```

### Model-facing response fields

```json
{
  "execution": "succeeded",
  "errors": [],
  "failure": null,
  "candidate_result": {
    "rows": [
      {
        "key": "Apparel",
        "label": "Apparel",
        "value": 2500000,
        "before": 12000000,
        "after": 14500000
      },
      {
        "key": "Beauty",
        "label": "Beauty",
        "value": 600000,
        "before": 0,
        "after": 600000
      },
      {
        "key": "Books",
        "label": "Books",
        "value": 500000,
        "before": 3000000,
        "after": 3500000
      },
      {
        "key": "Electronics",
        "label": "Electronics",
        "value": 1800000,
        "before": 9000000,
        "after": 10800000
      },
      {
        "key": "Home",
        "label": "Home",
        "value": 800000,
        "before": 6000000,
        "after": 6800000
      },
      {
        "key": "Outdoor",
        "label": "Outdoor",
        "value": -300000,
        "before": 300000,
        "after": 0
      }
    ],
    "total": 5900000
  },
  "validation_status": "not_run",
  "validated_answer": null
}
```

## Final model prose (unverified)

````text
Production net revenue increased by **$59,000** overall from September to October 2026:

| Category | September | October | Change |
|---|---:|---:|---:|
| Apparel | $120,000 | $145,000 | **+$25,000** |
| Beauty | $0 | $6,000 | **+$6,000** |
| Books | $30,000 | $35,000 | **+$5,000** |
| Electronics | $90,000 | $108,000 | **+$18,000** |
| Home | $60,000 | $68,000 | **+$8,000** |
| Outdoor | $3,000 | $0 | **−$3,000** |

Latest candidate result total: **590,000 cents ($5,900)**.
````

## Latest candidate

```json
{
  "rows": [
    {
      "key": "Apparel",
      "label": "Apparel",
      "value": 2500000,
      "before": 12000000,
      "after": 14500000
    },
    {
      "key": "Beauty",
      "label": "Beauty",
      "value": 600000,
      "before": 0,
      "after": 600000
    },
    {
      "key": "Books",
      "label": "Books",
      "value": 500000,
      "before": 3000000,
      "after": 3500000
    },
    {
      "key": "Electronics",
      "label": "Electronics",
      "value": 1800000,
      "before": 9000000,
      "after": 10800000
    },
    {
      "key": "Home",
      "label": "Home",
      "value": 800000,
      "before": 6000000,
      "after": 6800000
    },
    {
      "key": "Outdoor",
      "label": "Outdoor",
      "value": -300000,
      "before": 300000,
      "after": 0
    }
  ],
  "total": 5900000
}
```
