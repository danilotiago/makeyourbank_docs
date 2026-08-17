---
tags:
  - template
---

# Postmortem NNN: <what broke, in one sentence>

| | |
|---|---|
| **Incident date** | YYYY-MM-DD |
| **Duration** | <from first symptom to recovery> |
| **Impact** | <what was unavailable or wrong, in numbers> |
| **Induced by** | <chaos experiment, load test, or observed> |

## Summary

<Three sentences. What happened, what caused it, what changed.>

## Timeline

| Time | What happened |
|---|---|
| | |

<Include both the moment the failure started **and** the moment it was noticed. The gap between the two is usually the most valuable finding in the document.>

## Impact

<How many operations affected, how much money left in an inconsistent state, how long. Numbers, not adjectives. If money still balanced, say so: that validates [N1](../architecture/nfrs.md).>

## Cause

<The full causal chain, not the first culprit found. "The timeout was too high" is a symptom; why it was too high is the cause.>

## What worked

<Mandatory section. Some defence held. Knowing which one prevents removing it by mistake later.>

## What did not work

## Actions

| Action | Type | Becomes |
|---|---|---|
| | Fix / Detection / Mitigation | an ADR, an RFC, or a runbook entry |

<An action with no owner and no date is not an action, it is a wish. Here they turn into documents.>

## Questions left open

- 
