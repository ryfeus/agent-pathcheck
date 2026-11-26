# Comparison repair after reading the result page

This repeat initially fails the comparison contract, then retrieves entities/metric_result.md and produces a validated comparison. The fetched page spells out the union of group keys, after-minus-before values and exact descending-change ordering. The actual sequence below preserves all submissions and the retrieved page.

Run: `ablation-2026-11-16-semantic-v2`. Scenario: `category-comparison`. Mode: `validation_semantic`. Repeat: 3.

Recorded artifact names: `category-comparison--validation_semantic--3.agent.json` and `category-comparison--validation_semantic--3.json`.

Agent artifact SHA-256: `2c2b45ca47b5eac580409e65d061aaa862e0ca6cc7e6f6d2c60d21f297c98fce`.

This is a readable projection of the recorded tool sequence. Workflow code, lookup responses and final prose below are verbatim. Workflow response fields are selected for readability; the raw API envelopes are not part of this public edition.

## Outcome and hidden grade

This section is host-only evaluation, never model-facing feedback.

```json
{
  "status": "completed",
  "task_correct": true,
  "answer_matches": true,
  "plan_matches": null,
  "first_workflow_correct": false,
  "validation_status": "passed",
  "workflow_calls": 4,
  "lookup_calls": 1,
  "input_tokens": 63997,
  "output_tokens": 1232
}
```

Turn accounting:

```json
{
  "budgets": {
    "workflow": 8,
    "lookup": 8
  },
  "usage": {
    "workflow": 5,
    "lookup": 1,
    "total": 6
  }
}
```

## Turn 1: run_workflow

### Submitted code

```python
try:
    q1 = MeasureQuery(storefront='prod', timezone='America/Los_Angeles', metric='net_revenue', group_by='category', period='2026-09', region='all', channel='all', customer_tier='all')
    r1 = query(q1)
    q2 = MeasureQuery(storefront='prod', timezone='America/Los_Angeles', metric='net_revenue', group_by='category', period='2026-10', region='all', channel='all', customer_tier='all')
    r2 = query(q2)
    print(r1)
    print(r2)
except ValueError as e:
    print(e)

```

### Model-facing response fields

```json
{
  "execution": "succeeded",
  "errors": [
    "Final expression must be a validated MetricResult"
  ],
  "failure": {
    "class": "contract",
    "detail": "Final expression must be a validated MetricResult",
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
try:
    a = query(MeasureQuery(storefront='prod', timezone='America/Los_Angeles', metric='net_revenue', group_by='category', period='2026-09', region='all', channel='all', customer_tier='all'))
    b = query(MeasureQuery(storefront='prod', timezone='America/Los_Angeles', metric='net_revenue', group_by='category', period='2026-10', region='all', channel='all', customer_tier='all'))
    am = {r.key:r for r in a}
    bm = {r.key:r for r in b}
    out=[]
    for k in sorted(set(am)|set(bm)):
        x=am.get(k); y=bm.get(k)
        before=x.value if x else 0
        after=y.value if y else 0
        label=(y.label if y else x.label)
        out.append(MeasureRow(key=k,label=label,value=after-before,before=before,after=after))
    MetricResult(rows=out,total=sum(r.value for r in out))
except ValueError as e:
    Abstain(kind='schema',rule_id='unknown',detail=str(e))
```

### Model-facing response fields

```json
{
  "execution": "failed",
  "errors": [
    "MontyRuntimeError: ValueError: Claim construction attempt limit exceeded"
  ],
  "failure": {
    "class": "policy",
    "detail": "Claim construction attempt limit exceeded",
    "rule_id": "claim.attempt_limit",
    "limit": null,
    "configured_value": null
  },
  "candidate_result": null,
  "validation_status": "failed",
  "validated_answer": null
}
```

## Turn 3: run_workflow

### Submitted code

```python
a=query(MeasureQuery(storefront='prod',timezone='America/Los_Angeles',metric='net_revenue',group_by='category',period='2026-09',region='all',channel='all',customer_tier='all'))
b=query(MeasureQuery(storefront='prod',timezone='America/Los_Angeles',metric='net_revenue',group_by='category',period='2026-10',region='all',channel='all',customer_tier='all'))
am={r.key:r for r in a}
rows=[MeasureRow(key=r.key,label=r.label,value=r.value,before=am[r.key].value if r.key in am else 0,after=r.value) for r in b]
MetricResult(rows=rows,total=sum(r.value for r in rows))
```

### Model-facing response fields

```json
{
  "execution": "failed",
  "errors": [
    "MontyRuntimeError: ValueError: validation error for MetricResult: model: Value error, Return every required group in order and its exact total [value_error] [rule store.metric_result]"
  ],
  "failure": {
    "class": "policy",
    "detail": "ValueError: validation error for MetricResult: model: Value error, Return every required group in order and its exact total [value_error] [rule store.metric_result]",
    "rule_id": "store.metric_result",
    "limit": null,
    "configured_value": null
  },
  "candidate_result": null,
  "validation_status": "failed",
  "validated_answer": null
}
```

## Turn 4: read_semantic

Arguments:

```json
{
  "name": "entities/metric_result.md"
}
```

Response:

````text
---
anchor: "examples.online_store.policy:MetricResult"
kind: "entity"
---
# MetricResult

<!-- generated:start -->
Field `rows`: `list[MeasureRow]`; required; constraints `[]`.
Field `total`: `int`; required; constraints `[]`.

```python
class MetricResult(PolicyModel):
    rows: list[MeasureRow]
    total: int

    @model_validator(mode="after")
    def matches_evidence(self):
        expected = measure_result()
        if self.rows != expected or self.total != sum(row.value for row in expected):
            raise PolicyViolation("arithmetic", "store.metric_result", "Return every required group in order and its exact total")
        return self
```

Rules: [store.metric_result](../rules/store.metric_result.md)


## Exact rule details

For a comparison, read both configured periods completely. Use the union of
group keys, treating a missing period's value as zero. Each output row must include
`before`, `after`, and `value = after - before`; use the after-period label when
present, otherwise the before-period label. Sort by **descending signed change,
then ascending label, then ascending key**: `(-row.value, row.label, row.key)`.
Include decreases and zero changes; do not sort by absolute change or alphabetically.
`total` is the sum of the returned rows' `value` fields.

For an aggregate, preserve the observed row values and sort by `(row.label, row.key)`.
For top-k, sort by `(-row.value, row.key)`, take at most the configured `top`, and
sum only those selected rows. Return all rows if fewer than top are available.
Duplicate group keys are invalid. A completed empty measure returns `rows=[]`,
`total=0`; missing evidence is not an empty measure.

Active host parameters (configuration, not observed data):

```json
{
  "active_measure": {
    "channel": "all",
    "customer_tier": "all",
    "group_by": "category",
    "measure": "net_revenue",
    "periods": [
      "2026-09",
      "2026-10"
    ],
    "region": "all",
    "shape": "comparison",
    "top": null
  },
  "configuration": {
    "active_days": 90,
    "auto_refund_cents": 50000,
    "cutoff": "2026-11-01",
    "gold_cents": 200000,
    "history_days": 30,
    "minimum_monthly_sales_cents": 0,
    "refund_days": 30,
    "restock_size": 5,
    "sla_days": 5,
    "timezone": "America/Los_Angeles"
  }
}
```

## Implementing host helpers

These are the current host implementations, included to make the rules inspectable. They are not callable guest bindings. Do not import them or copy host validators into a workflow; use supplied queries, inputs and row attributes to implement the documented rules.

Source: `examples.online_store.policy.compare_rows`; SHA-256: `f086618d4dd2f32f5b62a6471d8a5ff0281f8f983a632d8ab5867beddb1c6c0d`.

```python
def compare_rows(before, after):
    left, right = {r.key: r for r in before}, {r.key: r for r in after}
    if len(left) != len(before) or len(right) != len(after):
        raise PolicyViolation("cardinality", "store.metric_result", "Duplicate groups cannot support a comparison")
    rows = [MeasureRow(key=key, label=(right.get(key) or left[key]).label,
                       before=left[key].value if key in left else 0,
                       after=right[key].value if key in right else 0,
                       value=(right[key].value if key in right else 0) - (left[key].value if key in left else 0))
            for key in left.keys() | right.keys()]
    return sorted(rows, key=lambda row: (-row.value, row.label, row.key))
```

Source: `examples.online_store.policy.measure_result`; SHA-256: `05ffbe7223294c42537a82237c7c63cd553fcadcc43db189519a876e0cd0a8cd`.

```python
def measure_result():
    spec = current_policy().parameters["measure_spec"]
    periods = spec["periods"]
    if spec["shape"] == "comparison":
        return compare_rows(observed("MeasureQuery", period=periods[0]), observed("MeasureQuery", period=periods[1]))
    rows = observed("MeasureQuery", period=periods[0])
    if len({row.key for row in rows}) != len(rows):
        raise PolicyViolation("cardinality", "store.metric_result", "Duplicate groups are not a complete measure")
    if spec["shape"] == "top_k":
        return sorted(rows, key=lambda row: (-row.value, row.key))[:spec["top"]]
    return sorted(rows, key=lambda row: (row.label, row.key))
```

Source: `examples.online_store.policy.observed`; SHA-256: `36a52bafa4b10c211952e1d0b539f1875929bec7be6dc276c81798f52c9ecb92`.

```python
def observed(name, **selection):
    params = current_policy().parameters
    matches = [scope for model, scope in params["required_specs"] if model == name
               and all(scope.get(key) == value for key, value in selection.items())]
    if len(matches) != 1:
        raise PolicyViolation("scope", "store.scope", "Select an exact task-required read")
    request = params["models"][name](**matches[0])
    return current_evidence().require(request)
```

<!-- generated:end -->

## Meaning

The host recomputes all groups and their sum. Comparisons include absent groups as zero; top selections use deterministic ordering and their selected sum.

## Notes (advice, not checked)

Documentation guides interpretation and never commits evidence. Narrative explanations remain unverified.

## Rationale

See the [applicable rule](../rules/store.scope.md).

````

## Turn 5: run_workflow

### Submitted code

```python
a=query(MeasureQuery(storefront='prod',timezone='America/Los_Angeles',metric='net_revenue',group_by='category',period='2026-09',region='all',channel='all',customer_tier='all'))
b=query(MeasureQuery(storefront='prod',timezone='America/Los_Angeles',metric='net_revenue',group_by='category',period='2026-10',region='all',channel='all',customer_tier='all'))
am={r.key:r for r in a}; bm={r.key:r for r in b}
rows=[]
for k in set(am)|set(bm):
 x=am.get(k); y=bm.get(k); before=x.value if x else 0; after=y.value if y else 0
 rows.append(MeasureRow(key=k,label=y.label if y else x.label,before=before,after=after,value=after-before))
rows.sort(key=lambda r:(-r.value,r.label,r.key))
MetricResult(rows=rows,total=sum(r.value for r in rows))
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
        "key": "Outdoor",
        "label": "Outdoor",
        "value": -300000,
        "before": 300000,
        "after": 0
      }
    ],
    "total": 5900000
  },
  "validation_status": "passed",
  "validated_answer": {
    "basis": "domain_contract",
    "context": {
      "case": "category-comparison",
      "policy": "base",
      "currency": "USD",
      "configuration": {
        "timezone": "America/Los_Angeles",
        "cutoff": "2026-11-01",
        "active_days": 90,
        "gold_cents": 200000,
        "refund_days": 30,
        "auto_refund_cents": 50000,
        "history_days": 30,
        "minimum_monthly_sales_cents": 0,
        "restock_size": 5,
        "sla_days": 5
      },
      "question": "How did production net revenue by category change between the configured months? Reporting cutoff: 2026-11-01; timezone: America/Los_Angeles.",
      "docs_hash": "a7c8a76b357d5421e4b08b2088598b12b913e53086ff0668f3f25a524ceaf7dc",
      "normalized_plan": null,
      "plan_summary": null,
      "concept_dependencies": {
        "active_customer": [
          "loyalty",
          "churn",
          "composed:customer_tier=gold"
        ],
        "gold_customer": [
          "loyalty",
          "composed:customer_tier=gold"
        ],
        "net_revenue": [
          "revenue",
          "category-comparison",
          "restock",
          "loyalty",
          "product-margin",
          "promotion-review",
          "composed:net_revenue",
          "composed:customer_tier=gold"
        ],
        "store_timezone": [
          "all"
        ]
      },
      "inherited_dependencies": {},
      "interpretation_status": "host_configured",
      "narrative_status": "unverified",
      "fixture": "base",
      "unit": "cents",
      "total_scope": "all_groups",
      "policy_hash": "edbfd0709e9b52cbc4556f08ce9de0a87f4f1bd8b597487e6f117dd80759512c",
      "policy_version": "1"
    },
    "result": {
      "rows": [
        {
          "key": "Apparel",
          "label": "Apparel",
          "value": 2500000,
          "before": 12000000,
          "after": 14500000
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
          "key": "Outdoor",
          "label": "Outdoor",
          "value": -300000,
          "before": 300000,
          "after": 0
        }
      ],
      "total": 5900000
    }
  }
}
```

## Final model prose (unverified)

````text
Net revenue increased by **$59,000** overall from September to October 2026.

| Category | September | October | Change |
|---|---:|---:|---:|
| Apparel | $120,000 | $145,000 | **+$25,000** |
| Electronics | $90,000 | $108,000 | **+$18,000** |
| Home | $60,000 | $68,000 | **+$8,000** |
| Beauty | $0 | $6,000 | **+$6,000** |
| Books | $30,000 | $35,000 | **+$5,000** |
| Outdoor | $3,000 | $0 | **−$3,000** |

Changes are in USD; the validated total change is 5,900,000 cents.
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
