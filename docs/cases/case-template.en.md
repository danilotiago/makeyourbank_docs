---
tags:
  - template
---

# Case NNN: <short title, written as a claim>

!!! abstract "In one line"
    <The problem and the decision, in a single sentence. This line is the summary of the case and is what appears in the index on the home page.>

| | |
|---|---|
| **Date** | YYYY-MM-DD |
| **Area** | Data / Concurrency / Event-driven / AI / Observability / Security |
| **Related ADRs** | [ADR-000X](../decisions/index.md) |
| **Code** | link to the commit or module in [makeyourbank_backend](https://github.com/danilotiago/makeyourbank_backend) that proves it |

## Context

<The situation inside makeyourbank. Two or three paragraphs, no more. Who are the actors, what is the volume, what already exists. Keep it concrete: numbers, not adjectives.>

## The problem

<What actually breaks. Not "we might have a race condition" but "under N concurrent requests, X happened, here is the log line". If the problem has not been observed, it needs to be reproduced before this section is written.>

## Constraints and NFRs

<What you are not allowed to change. This section is where seniority shows: anyone can design without constraints.>

| Constraint | Why it exists |
|---|---|
| e.g. correctness over availability for money movement | regulatory and trust |
| e.g. p99 under 200 ms | upstream timeout budget |

## Options considered

| Option | How it works | Pros | Cons | Cost |
|---|---|---|---|---|
| A | | | | |
| B | | | | |
| C (do nothing) | | | | |

<Always include the "do nothing" option. Sometimes it wins, and recording that matters as much as recording a change.>

## Decision

<What you chose and, more importantly, **why the others lost**. One paragraph. Then state explicitly what you are giving up.>

## How I proved it

<The mandatory section. A load test, a benchmark, a p99 before and after, a count of lost updates. Include the command, the raw output, and the chart if there is one. Without this section the case is just an opinion.>

```
paste the actual command and output here
```

| Metric | Before | After |
|---|---|---|
| | | |

## Consequences

**Good**

- 

**Bad, and accepted**

- 

**What breaks next**

- <Every decision creates the next problem. Naming it in advance is the whole game.>

## What I would do differently

<What was found out too late. Wrong turns belong here: they are the part of the document that cannot be reconstructed afterwards.>

## References

- 
