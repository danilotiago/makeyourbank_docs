---
hide:
  - navigation
---

# makeyourbank

**A fictional retail bank, documented as if it were real.**

makeyourbank simulates what a bank does at its core: opening accounts, moving money between them, settling transfers with external systems, and defending the platform against fraud. The system is small on purpose. The documentation is not.

This site is the project's engineering record: the decisions taken, the alternatives discarded, the problems that showed up, and what each one cost to solve.

Two rules govern what goes in here:

1. **The document is the deliverable. The code is the evidence.** Every recorded decision points at the commit that implements it.
2. **Nothing is published without a measurement.** A case with no measured number is not finished.

---

## Cases

| # | Problem | Decision | Area | Status |
|---|---|---|---|---|
| [001](cases/001-balance-is-not-a-column.md) | Concurrent transfers on the same account silently lose money under load | Double-entry ledger, balance derived from immutable entries | Data, Concurrency | Draft |

<!-- One row per case, newest first. Keep "Problem" to ONE sentence. -->

[All cases](cases/index.md){ .md-button } [Decision log](decisions/index.md){ .md-button } [Architecture](architecture/index.md){ .md-button }

---

## How to read this site

| Section | What is in it |
|---|---|
| **[Cases](cases/index.md)** | Long form. One engineering problem each: context, constraints, options, decision, measured result, and what we would do differently. |
| **[Decisions](decisions/index.md)** | Short form. Every architectural decision as an ADR, in one chronological log, including the ones that were reversed. |
| **[Architecture](architecture/index.md)** | The system itself: context diagram, bounded contexts, non-functional requirements. |
| **[Tags](tags.md)** | Cuts across everything: concurrency, consistency, event-driven, AI, observability, security. |

!!! note "About the fiction"
    makeyourbank does not exist. The problems documented here do: they come from real payment systems, or they are deliberately reproduced in the lab so they can be observed. The company is invented precisely so the problems can be discussed in the open, with the code public and the numbers published.

---

*Code: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend) · [docs](https://github.com/danilotiago/makeyourbank_docs) · [About the project](about.md)*
