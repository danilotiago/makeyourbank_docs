# AI model evaluation

How to measure whether a decision made by a model is right, and what happens when it is wrong.

A common non-functional requirement says "p99 under 200 ms". The equivalent for an AI feature says "on the evaluation set, at most X% false positives, with average cost per decision under Y". Without that number there is no criterion for shipping the feature and no way to detect that it regressed.

| Feature | Primary metric | Target | Evaluation set |
|---|---|---|---|

!!! info "Still empty"
    No AI feature implemented yet. The first candidate is fraud triage, and the evaluation spec is written **before** the code.

## What every evaluation spec needs

| # | Item | Why |
|---|---|---|
| E1 | A versioned, frozen evaluation set | A metric measured on shifting data compares nothing |
| E2 | Which error is more expensive, and by how much | A false positive blocks a legitimate customer; a false negative lets fraud through. Both have a price, and it is not the same price |
| E3 | Cost and latency as first-class metrics | A model in the request path is a non-functional requirement, not a feature |
| E4 | Behaviour on failure | What the system does when the model is unavailable, slow, or unsafe |
| E5 | An audit trail | Every automated decision has to be explainable afterwards. In a regulated domain that is not optional |

## The boundary

<Where the model does not decide alone. Writing down which range goes to human review is an architectural decision, and it belongs in an [ADR](../decisions/index.md).>
