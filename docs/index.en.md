---
hide:
  - navigation
---

# makeyourbank

**A reference payment system, built as a lab.**

I have spent 12 years building payments, credit and fraud systems at Santander, Itaú, MagaluBank (PIX) and Mercado Livre. I cannot publish any of that work.

So I rebuilt the problems somewhere I can. makeyourbank is a fictional bank where I reproduce the failures I have met in production, plus the ones I read about and want to see with my own eyes. For each one I write down the constraints, the options I weighed, what I chose, and what it cost me.

Two rules keep this honest:

1. **The document is the deliverable. The code is only the evidence.**
2. **Every case ends with a number I measured myself.**

---

## Cases

| # | Problem | Decision | Area | Status |
|---|---|---|---|---|
| [001](cases/001-balance-is-not-a-column.md) | Concurrent transfers on the same account silently lose money under load | Double-entry ledger, balance derived from immutable entries | Data, Concurrency | Draft |

<!-- Uma linha por caso, mais novo em cima. Mantenha o "Problem" em UMA frase. -->

[All cases](cases/index.md){ .md-button } [Decision log](decisions/index.md){ .md-button } [Architecture](architecture/index.md){ .md-button }

---

## How to read this site

| Section | What is in it |
|---|---|
| **[Cases](cases/index.md)** | Long form. One engineering problem each: context, constraints, options, decision, measured result, and what I would do differently. |
| **[Decisions](decisions/index.md)** | The short form. Every architectural decision as an ADR, in one chronological log, including the ones I later reversed. |
| **[Architecture](architecture/index.md)** | The system itself: context diagram, bounded contexts, non-functional requirements. |
| **[Tags](tags.md)** | Cuts across everything: concurrency, consistency, event-driven, AI, observability, security. |

!!! note "Why a fictional bank"
    Everything here is invented at the *company* level and real at the *problem* level. No employer of mine appears in these pages, and no system of theirs is described. The failures are real; the bank is not. See [About](about.md).

---

*Danilo Tiago, Senior Software Engineer. [LinkedIn](https://www.linkedin.com/in/danilo-tiago-933254108) · [About this project](about.md) · Code: [backend](https://github.com/danilotiago/makeyourbank_backend) · [frontend](https://github.com/danilotiago/makeyourbank_frontend)*
