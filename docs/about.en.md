---
hide:
  - navigation
---

# About the project

## What makeyourbank is

A fictional retail bank, built to serve as an engineering lab.

The system does the minimum a bank does: accounts, deposits, transfers between customers, withdrawals. From there it grows, and every increase in demand ends up breaking something that works today. Each of those breaks becomes a case documented here.

## Why it exists

Financial systems are the best place to study concurrency, consistency, idempotency and auditability, and the worst place to experiment. Other people's money is not a test environment.

A fictional bank removes the constraint without removing the problem. Here you can force a race condition, break the conservation of money or kill a node in the middle of a transfer, and then take your time looking at what happened.

## Scope

**In:** accounts and balances, money movement, idempotency, write and read scale, observability and incident response.

**Out:** credit, FX and investment products; real regulatory compliance (the constraints here are simulated, not certified); a complete customer-facing interface; any real person's data.

## House rules

- **The company is invented. The problems are not.** Every case starts from a real failure mode of payment systems, reproduced here to be observed.
- **Nothing is published without a measurement.** A case that does not end with a number produced by this project is not finished.
- **Reversed decisions stay on the record.** A history where everything is still right after a year means nothing was risked.
- **No real organisation is described.** No architecture, metric or incident from any company appears on this site.

## The repositories

| Repository | What it is |
|---|---|
| [makeyourbank_docs](https://github.com/danilotiago/makeyourbank_docs) | This site |
| [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) | The system |
| [makeyourbank_frontend](https://github.com/danilotiago/makeyourbank_frontend) | Interface |

---

*Maintained by [Danilo Tiago](https://www.linkedin.com/in/danilo-tiago-933254108/).*
