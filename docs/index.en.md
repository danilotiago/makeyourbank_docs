---
hide:
  - navigation
---

# makeyourbank

**A fictional retail bank, documented as if it were real.**

makeyourbank is small today: one screen, one service, one database. Customers open accounts, deposit, transfer between themselves, withdraw and check their balance. At the current volume the system copes fine.

This site records the work of making that system grow and what each increase in demand cost. It holds the decisions taken, the alternatives that were discarded, and what broke along the way.

Two rules govern what goes in here:

1. **The document is the deliverable. The code is the evidence.**
2. **Nothing is published without a measurement.**

---

## Cases

| # | Case | What it records |
|---|---|---|
| [001](cases/001-what-breaks-when-this-bank-grows.md) | What breaks when this bank grows | The current architecture, what it can take, and what becomes a problem at scale |

---

!!! note "About the fiction"
    makeyourbank does not exist. The problems documented here do: they come from real payment systems, or they are deliberately reproduced so they can be observed. The company is invented precisely so the problems can be discussed in the open, with the code public and the numbers published.

*[Architecture](architecture.md) · [About the project](about.md) · Code: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend)*
