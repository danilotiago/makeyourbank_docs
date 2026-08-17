---
hide:
  - navigation
---

# About the project

## What makeyourbank is

A fictional retail bank, built to serve as an engineering lab.

The system implements what a bank does at its core: a double-entry ledger, accounts, money movement between them, settlement with external systems, and identity verification. Every new capability arrives the same way: a concrete problem, the options weighed, a recorded decision, and a measurement that backs it up.

## Why it exists

Financial systems are the best place to study concurrency, consistency, idempotency and auditability, and the worst place to experiment. Other people's money is not a test environment.

A fictional bank removes the constraint without removing the problem. Here you can force a race condition, break the conservation of money, kill a node in the middle of a transfer, and watch exactly what happens. What would be an incident in a real system is a chapter here.

## Scope

**In:**

- Double-entry ledger, accounts and balances
- Money movement between accounts, with idempotency and reprocessing
- Settlement with external payment schemes
- Fraud prevention across the account lifecycle
- Observability, SLOs and incident response

**Out:**

- Credit, FX and investment products
- Real regulatory compliance: the regulatory constraints here are simulated, not certified
- A complete customer-facing interface
- Any real person's data

## How the documentation works

| Artifact | When it is written | What it answers |
|---|---|---|
| [PRD](proposals/prd-index.md) | Before any design | Why build it, for whom, how success is measured |
| [RFC](proposals/rfc-index.md) | Before deciding | How to build it, which options, what is still unknown |
| [ADR](decisions/index.md) | At the moment of the decision | What was chosen and why the alternatives lost |
| [Case](cases/index.md) | Afterwards, with the result measured | What broke, what was decided, and what it cost |
| [Postmortem](operations/postmortem-index.md) | After an incident | What failed, why, and what changes |
| [Runbook](operations/runbook-index.md) | After the first postmortem | How to respond when it happens again |
| [Architecture](architecture/index.md) | Continuously | How the system is designed and under which constraints |

Not every piece of work goes through all seven. The criteria for when to use each are in the [documentation model](reference/documentation-model.md).

## House rules

- **The company is invented. The problems are not.** Every case starts from a real failure mode of payment systems, reproduced here to be observed.
- **Nothing is published without a measurement.** A case that does not end with a number produced by this project is not finished.
- **Reversed decisions stay in the log.** A record where everything is still accepted after a year means nothing was risked.
- **No real organisation is described.** No architecture, metric or incident from any company appears on this site.

## The repositories

| Repository | What it is |
|---|---|
| [makeyourbank_docs](https://github.com/danilotiago/makeyourbank_docs) | This site: cases, ADRs, architecture, requirements |
| [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) | The system: ledger, accounts, transfers |
| [makeyourbank_frontend](https://github.com/danilotiago/makeyourbank_frontend) | Interface |

Every case links to the commit or module in the backend that backs up what is written. A document with no code behind it is an opinion.

---

*Maintained by [Danilo Tiago](https://www.linkedin.com/in/danilo-tiago-933254108/).*
