# Cases

A case is one engineering problem, followed all the way through: what broke, what I could not change, what I weighed, what I chose, and what the choice cost.

Cases are published every two weeks. If a cycle slips, the document still ships without the code. The document is the deliverable.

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

*Planned: fraud triage with an LLM in the request path, auditability, cost per decision as an NFR.*

### Observability and reliability

*Planned: SLOs for a payment API, what to alert on, postmortems.*

---

## The shape of every case

Each case follows the same template, on purpose. A fixed structure removes the blank page, and a collection that looks like a system reads better than a collection that looks like a blog.

[See the template](case-template.md)
