# Cases

A case is one makeyourbank engineering problem followed to the end: what broke, what could not be changed, which options were weighed, which one won, and what the choice cost.

Every case ends with a measurement taken inside the project itself. Until that measurement exists, the case stays marked as a draft.

## By area

### Money and data

| # | Case | Tags |
|---|---|---|
| 001 | [Balance is not a column](001-balance-is-not-a-column.md) | `data-modeling` `concurrency` `consistency` |

### Concurrency and consistency

*Next up: lost updates under concurrent transfers, pessimistic vs optimistic locking, isolation levels.*

### Event-driven

*Planned: transactional outbox, saga for interbank transfers, exactly-once as a lie.*

### AI in a regulated domain

*Planned: fraud triage with an LLM in the request path, auditability, cost per decision as a non-functional requirement.*

### Observability and reliability

*Planned: SLOs for a payment API, what to alert on, postmortems.*

---

## The shape of every case

Every case follows the same template, on purpose. A fixed structure removes the blank page and keeps the sections that usually get skipped, such as constraints and rejected alternatives.

[See the template](case-template.md)
