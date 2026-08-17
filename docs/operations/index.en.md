# Operations

What happens after the code is running.

| Type | Answers | When it is written |
|---|---|---|
| [Postmortem](postmortem-index.md) | What failed, why, and what changes because of it | After an incident |
| [Runbook](runbook-index.md) | How to respond when it happens again | After the first postmortem on the subject |

The order matters: a runbook written before the first incident is guesswork. The postmortem is what discovers the things that actually need to be in the runbook.

!!! note "Incidents here are induced"
    makeyourbank has no users, so it has no spontaneous incidents. The failures documented in this section are induced in the lab: a node killed mid-transfer, the database partitioned, latency injected. The point is to practise the response, not to simulate drama.
