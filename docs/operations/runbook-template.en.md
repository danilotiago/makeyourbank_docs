---
tags:
  - template
---

# Runbook: <situation, not component>

<The title is the symptom the person is seeing, not the name of the service. Whoever opens this document knows what is happening, not where they are.>

| | |
|---|---|
| **Use when** | <the observable symptom that triggers this procedure> |
| **Do not use when** | <the similar symptom that needs a different runbook> |
| **Origin** | [Postmortem NNN](postmortem-index.md) |
| **Last reviewed** | YYYY-MM-DD |

## Confirm first

<How to be sure this is the problem before acting. Mandatory step: half of all incidents get worse because someone confidently applied the wrong procedure.>

```
diagnostic command
```

## Contain

<What to do to stop the bleeding, even without understanding the cause. The money guarantee comes first: when in doubt, refusing the operation beats processing it wrong.>

## Diagnose

| Symptom | Likely cause | Where to look |
|---|---|---|
| | | |

## Resolve

<Numbered steps, imperative, with a copyable command in each. Mark the point of no return.>

## Verify

<How to know it is over. Not "the errors stopped", but the specific check: does the money balance? has the queue drained? is p99 back?>

## If nothing works

<Who to escalate to, what to preserve before restarting anything, and which evidence the postmortem will need.>
