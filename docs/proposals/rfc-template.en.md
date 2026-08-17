---
tags:
  - template
---

# RFC-NNN: <title, written as the proposed change>

| | |
|---|---|
| **Status** | Draft / In review / Accepted / Rejected |
| **Date** | YYYY-MM-DD |
| **Source PRD** | [PRD-NNN](prd-index.md) |
| **Becomes ADR** | [ADR-NNNN](../decisions/index.md) once accepted |

## Summary

<Three sentences: what changes, why, and the biggest risk. Someone who reads only this must be able to decide whether to keep reading.>

## Context

<How the system works today in the affected area. Facts, not intentions. Point at the [context diagram](../architecture/context.md) and the [NFRs](../architecture/nfrs.md) involved.>

## What forces the change

<The concrete trigger: a limit reached, a failure mode observed, a new capability from the [PRD](prd-index.md). If there is no trigger, there is probably no RFC.>

## Constraints

<What cannot change. Compatibility, latency budget, money guarantees, migration window.>

## Options

### Option A: <name>

<How it works. What it costs. What it breaks.>

### Option B: <name>

### Option C: do nothing

<Always present. What it costs to live with the problem for another six months.>

## Proposal

<Which option and why. State explicitly what is being traded away.>

## Migration plan

<How to leave the current state without stopping the system. Steps, order, point of no return, and how to roll back if it goes wrong. If rollback is impossible, say so out loud.>

## How this will be verified

<Which measurement will prove it worked, and what result would prove the opposite. Defining this before implementing is what stops the result from being interpreted afterwards.>

## Open questions

<The most important section of this document. What is still unknown at the time it was written. **Do not delete it later.**>

- 

## Expected consequences

<What gets harder after this change, and which new problem it creates.>
