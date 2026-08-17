# Documentation model

This project treats documentation as part of the system, not as a summary of it. Each document type answers a different question and is written at a different moment. This page describes the whole model.

## The cycle

```mermaid
flowchart LR
    prd["PRD<br/><i>why and for whom</i>"]
    rfc["RFC<br/><i>how, with options</i>"]
    adr["ADR<br/><i>what was decided</i>"]
    code["Code"]
    case["Case<br/><i>what happened, measured</i>"]
    pm["Postmortem<br/><i>when it failed</i>"]
    rb["Runbook<br/><i>how to respond</i>"]

    prd --> rfc --> adr --> code --> case
    code --> pm --> rb
    pm -.-> adr
```

## The documents

| Document | Tense | Answers | Changes later? |
|---|---|---|---|
| [PRD](../proposals/prd-index.md) | Future | Why build it, for whom, how success is measured | Yes, until approved |
| [RFC](../proposals/rfc-index.md) | Future | How to build it, which options, what is unknown | No, once accepted. The open questions stay |
| [ADR](../decisions/index.md) | Present | What was chosen and why the others lost | Never. It is superseded by another ADR |
| [Case](../cases/index.md) | Past | What actually happened and what it cost | No. Wrong turns stay on the record |
| [Postmortem](../operations/postmortem-index.md) | Past | What failed, why, what changes | No |
| [Runbook](../operations/runbook-index.md) | Imperative | What to do when it happens again | Yes, always. It is the only living document on the list |

## Always alive

These do not belong to a moment: they describe the current state and are updated when the state changes.

| Document | What it describes |
|---|---|
| [System context](../architecture/context.md) | Boundaries and actors, in C4 |
| [Non-functional requirements](../architecture/nfrs.md) | The guarantees that apply to everything |
| [Capacity plan](../architecture/capacity.md) | Target volume and what saturates first |
| [Data contracts](../architecture/data-contracts.md) | Published events and their guarantees |
| [Threat model](../architecture/threat-model.md) | Attack vectors and defences |
| [AI evaluation](../architecture/evals.md) | How an automated decision is measured |
| [Glossary](glossary.md) | The domain vocabulary |

## When to use what

| Situation | Documents |
|---|---|
| Small, local decision | ADR |
| Large change with real alternatives | RFC → ADR → Case |
| A new capability of the bank | PRD → RFC → ADR → Case |
| Something broke | Postmortem → (ADR or Runbook) |
| An investigation that produced learning but decided nothing | Case |

Rule of thumb: **when in doubt, write the ADR.** It is the smallest useful document on the list, and a short ADR beats an RFC that never got written.

## The three rules that apply to all of them

1. **Constraints before solutions.** A document that describes what was done without saying what could not be changed has recorded nothing. Anyone can design without constraints.
2. **A rejected alternative is content.** Why an option lost is usually more useful than why the other one won.
3. **A document with no measurement is an opinion.** Every case ends with a number produced inside the project.
