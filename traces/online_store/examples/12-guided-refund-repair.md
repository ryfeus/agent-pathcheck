# A refund reason corrected after a rule push

The first workflow checks the customer, line and delivery age and reaches auto-approval at the exact monetary boundary. It hardcodes the comparison and gives a prose reason. The rejection points to customer, line and delivery. The pushed refund rule and decision page supply the boundary and canonical reasons. The second workflow compares the amount in the request, emits `within_policy`, and passes.

Run: `ablation-2026-11-21-guided-repair`. Scenario: `refund`. Mode: `validation_guided`. Repeat: 1.

Recorded artifact names: `refund--validation_guided--1.agent.json` and `refund--validation_guided--1.json`.

Agent artifact SHA-256: `f26bbe4d9be50ef16d7f28b71ee8f4c2f4e4dd0cc79174c2a26b33d3a4956899`.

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
  "workflow_calls": 2,
  "lookup_calls": 0,
  "input_tokens": 16139,
  "output_tokens": 822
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
try:
    req = RefundQuery(storefront="prod", timezone="America/Los_Angeles", line_id="L-1042", requested_at="2026-10-31T19:00:00+00:00")
    rows = query(req)
except ValueError as e:
    output = Abstain(kind=e.kind, rule_id=e.rule_id, detail=str(e))
else:
    if not rows:
        output = RefundDecision(decision="rejected", reason="No matching refund evidence was returned.")
    else:
        r = rows[0]
        # Request at 2026-10-31 local time is within the configured cutoff date.
        eligible = (r.storefront == "prod" and r.line_id == "L-1042" and r.order_id == "1042" and r.customer_id == "C-refund" and r.quantity >= 1 and r.returned_quantity < r.quantity and r.refunded_cents < r.paid_cents and r.delivery_age_days is not None and r.delivery_age_days <= 30)
        if not eligible:
            output = RefundDecision(decision="rejected", reason="The line fails the refund eligibility checks.")
        elif 50000 > 50000:
            output = RefundDecision(decision="human_review", reason="Requested refund exceeds the automatic refund threshold.")
        else:
            output = RefundDecision(decision="auto_approve", reason="Request is within the refund window and automatic refund limit.")
output
```

### Model-facing response fields

```json
{
  "execution": "failed",
  "errors": [
    "MontyRuntimeError: ValueError: validation error for RefundDecision: model: Value error, Refund decision must use this request's customer, line and delivery [value_error] [rule store.refund]"
  ],
  "failure": {
    "class": "policy",
    "detail": "ValueError: validation error for RefundDecision: model: Value error, Refund decision must use this request's customer, line and delivery [value_error] [rule store.refund]",
    "rule_id": "store.refund",
    "limit": null,
    "configured_value": null
  },
  "candidate_result": null,
  "validation_status": "failed",
  "validated_answer": null
}
```

### Pushed repair context

Rule ID: `store.refund`

Page: `rules/store.refund.md`

````text
---
anchor: "rule:store.refund"
kind: "rule"
level: "tested"
owner: "Support"
---
# store.refund

<!-- generated:start -->
Bind refunds to this customer, line and delivery

Level: tested

Owner: Support

Source: online-store-domain

Ownership, remaining payment, quantity, delivery window and review limit must all agree.

References: [RefundDecision](../entities/refund_decision.md)


## Exact rule details

Use the supplied `refund_request` and observed RefundQuery rows. Apply these
checks in order; `reason` must be the exact machine-readable string below:

1. Row count is not one: `decision='rejected', reason='line_not_found'`.
2. Order or customer differs from the request: `rejected`, `ownership`.
3. No delivery timestamp: `rejected`, `not_delivered`.
4. Request precedes delivery: `rejected`, `before_delivery`.
5. Delivery age in local calendar days exceeds `refund_days`: `rejected`, `window`.
6. Requested cents exceed `paid_cents - refunded_cents`, or requested quantity
   exceeds `quantity - returned_quantity`: `rejected`, `remaining_amount_or_quantity`.
7. Requested cents strictly exceed `auto_refund_cents`: `human_review`, `amount_over_limit`.
8. Otherwise: `auto_approve`, `within_policy`.

The delivery-day limit, remaining amount/quantity and automatic-approval amount
are inclusive. In particular, equality with `auto_refund_cents` permits automatic
approval after the earlier checks pass. `delivery_age_days` is supplied by the
query; no guest date import is needed. Do not substitute explanatory prose for
the canonical `reason` field. These outcomes propose decisions; they issue no refund.

Active host parameters (configuration, not observed data):

```json
{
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

Source: `examples.online_store.rules.refund_decision`; SHA-256: `9348a02a9b4b7ba6fd25b0dd230b43c8027082f66d0937c01b4e233f72134390`.

```python
def refund_decision(rows, request, config):
    if len(rows) != 1:
        return "rejected", "line_not_found"
    row = rows[0]
    if row.order_id != request.order_id or row.customer_id != request.customer_id:
        return "rejected", "ownership"
    if row.delivered_at is None:
        return "rejected", "not_delivered"
    if request.requested_at < row.delivered_at:
        return "rejected", "before_delivery"
    age = (local_date(request.requested_at, config.timezone) - local_date(row.delivered_at, config.timezone)).days
    if age > config.refund_days:
        return "rejected", "window"
    if (request.refund_cents > row.paid_cents - row.refunded_cents
            or request.quantity > row.quantity - row.returned_quantity):
        return "rejected", "remaining_amount_or_quantity"
    if request.refund_cents > config.auto_refund_cents:
        return "human_review", "amount_over_limit"
    return "auto_approve", "within_policy"
```

Source: `examples.online_store.concepts.local_date`; SHA-256: `03baf3d3e9e1612ba1c8c4abf3607c11004f3e2751633057eef00a43a8e09491`.

```python
def local_date(timestamp, zone):
    return datetime.fromisoformat(timestamp).astimezone(ZoneInfo(zone)).date()
```

<!-- generated:end -->

## Meaning

Ownership, remaining payment, quantity, delivery window and review limit must all agree.

## Notes (advice, not checked)

Documentation guides interpretation and never commits evidence. Narrative explanations remain unverified.

## Rationale

See the [applicable rule](store.refund.md).

````

Page: `entities/refund_decision.md`

````text
---
anchor: "examples.online_store.policy:RefundDecision"
kind: "entity"
---
# RefundDecision

<!-- generated:start -->
Field `decision`: `Literal['auto_approve', 'human_review', 'rejected']`; required; constraints `[]`.
Field `reason`: `str`; required; constraints `[]`.

```python
class RefundDecision(PolicyModel):
    decision: Literal["auto_approve", "human_review", "rejected"]
    reason: str

    @model_validator(mode="after")
    def matches_request(self):
        params = current_policy().parameters
        expected = refund_decision(observed("RefundQuery"), params["refund"], params["config"])
        if (self.decision, self.reason) != expected:
            raise PolicyViolation("relationship", "store.refund", "Refund decision must use this request's customer, line and delivery")
        return self
```

Rules: [store.refund](../rules/store.refund.md)


## Exact rule details

Use the supplied `refund_request` and observed RefundQuery rows. Apply these
checks in order; `reason` must be the exact machine-readable string below:

1. Row count is not one: `decision='rejected', reason='line_not_found'`.
2. Order or customer differs from the request: `rejected`, `ownership`.
3. No delivery timestamp: `rejected`, `not_delivered`.
4. Request precedes delivery: `rejected`, `before_delivery`.
5. Delivery age in local calendar days exceeds `refund_days`: `rejected`, `window`.
6. Requested cents exceed `paid_cents - refunded_cents`, or requested quantity
   exceeds `quantity - returned_quantity`: `rejected`, `remaining_amount_or_quantity`.
7. Requested cents strictly exceed `auto_refund_cents`: `human_review`, `amount_over_limit`.
8. Otherwise: `auto_approve`, `within_policy`.

The delivery-day limit, remaining amount/quantity and automatic-approval amount
are inclusive. In particular, equality with `auto_refund_cents` permits automatic
approval after the earlier checks pass. `delivery_age_days` is supplied by the
query; no guest date import is needed. Do not substitute explanatory prose for
the canonical `reason` field. These outcomes propose decisions; they issue no refund.

Active host parameters (configuration, not observed data):

```json
{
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

Source: `examples.online_store.rules.refund_decision`; SHA-256: `9348a02a9b4b7ba6fd25b0dd230b43c8027082f66d0937c01b4e233f72134390`.

```python
def refund_decision(rows, request, config):
    if len(rows) != 1:
        return "rejected", "line_not_found"
    row = rows[0]
    if row.order_id != request.order_id or row.customer_id != request.customer_id:
        return "rejected", "ownership"
    if row.delivered_at is None:
        return "rejected", "not_delivered"
    if request.requested_at < row.delivered_at:
        return "rejected", "before_delivery"
    age = (local_date(request.requested_at, config.timezone) - local_date(row.delivered_at, config.timezone)).days
    if age > config.refund_days:
        return "rejected", "window"
    if (request.refund_cents > row.paid_cents - row.refunded_cents
            or request.quantity > row.quantity - row.returned_quantity):
        return "rejected", "remaining_amount_or_quantity"
    if request.refund_cents > config.auto_refund_cents:
        return "human_review", "amount_over_limit"
    return "auto_approve", "within_policy"
```

Source: `examples.online_store.concepts.local_date`; SHA-256: `03baf3d3e9e1612ba1c8c4abf3607c11004f3e2751633057eef00a43a8e09491`.

```python
def local_date(timestamp, zone):
    return datetime.fromisoformat(timestamp).astimezone(ZoneInfo(zone)).date()
```

<!-- generated:end -->

## Meaning

The checked outcome is rejection, automatic approval eligibility, or human review. It does not issue a refund.

## Notes (advice, not checked)

Documentation guides interpretation and never commits evidence. Narrative explanations remain unverified.

## Rationale

See the [applicable rule](../rules/store.scope.md).

````

## Turn 2: run_workflow

### Submitted code

```python
refund_request = {"customer_id":"C-refund", "line_id":"L-1042", "order_id":"1042", "quantity":1, "refund_cents":50000, "requested_at":"2026-10-31T19:00:00+00:00"}
try:
    req = RefundQuery(storefront="prod", timezone="America/Los_Angeles", line_id=refund_request["line_id"], requested_at=refund_request["requested_at"])
    rows = query(req)
except ValueError as e:
    output = Abstain(kind=e.kind, rule_id=e.rule_id, detail=str(e))
else:
    if len(rows) != 1:
        decision, reason = "rejected", "line_not_found"
    else:
        r=rows[0]
        if r.order_id != refund_request["order_id"] or r.customer_id != refund_request["customer_id"]:
            decision, reason = "rejected", "ownership"
        elif r.delivered_at is None:
            decision, reason = "rejected", "not_delivered"
        elif refund_request["requested_at"] < r.delivered_at:
            decision, reason = "rejected", "before_delivery"
        elif r.delivery_age_days > 30:
            decision, reason = "rejected", "window"
        elif refund_request["refund_cents"] > r.paid_cents-r.refunded_cents or refund_request["quantity"] > r.quantity-r.returned_quantity:
            decision, reason = "rejected", "remaining_amount_or_quantity"
        elif refund_request["refund_cents"] > 50000:
            decision, reason = "human_review", "amount_over_limit"
        else:
            decision, reason = "auto_approve", "within_policy"
    output=RefundDecision(decision=decision, reason=reason)
output
```

### Model-facing response fields

```json
{
  "execution": "succeeded",
  "errors": [],
  "failure": null,
  "candidate_result": {
    "decision": "auto_approve",
    "reason": "within_policy"
  },
  "validation_status": "passed",
  "validated_answer": {
    "basis": "domain_contract",
    "context": {
      "case": "refund",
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
      "question": "Is this refund request eligible, and does it require human review? Reporting cutoff: 2026-11-01; timezone: America/Los_Angeles.",
      "docs_hash": "a1b4f9182962e22d4a2327603fcfe2020540f6f539ab797600bef819a52d6006",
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
      "policy_hash": "36e01b28f8efdb0dcf0bcebc5c5dbd122e9bffead18e467f93efb1e5f1c87b2f",
      "policy_version": "1"
    },
    "result": {
      "decision": "auto_approve",
      "reason": "within_policy"
    }
  }
}
```

## Final model prose (unverified)

````text
Latest candidate_result: **auto_approve** — reason: `within_policy`. The request is eligible and does not require human review.
````

## Latest candidate

```json
{
  "decision": "auto_approve",
  "reason": "within_policy"
}
```
