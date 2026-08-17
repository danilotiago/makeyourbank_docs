# Capacity plan

How much the system needs to take, and what breaks first when that number doubles.

This document exists so architectural decisions are driven by a calculated number rather than instinct. "We will need sharding" is an opinion; "at 5k writes per second the node saturates at 40% CPU" is a constraint.

## Volume assumptions

| Dimension | Today | Exercise target | Where the estimate comes from |
|---|---|---|---|
| Active accounts | | | |
| Transfers per second (peak) | | | |
| Balance reads per second | | | |
| Entries generated per day | | | |
| Required retention | | | |

!!! info "Not calculated yet"
    The estimates land once the ledger exists and there is something to measure. An estimate with no measurement to calibrate it is a guess with decimal places.

## Derivations

<Storage per year, bandwidth, index size, cost per operation. Show the arithmetic, not just the result: the arithmetic is what can be checked.>

## What saturates first

| Resource | Estimated limit | Signal that it is close | Planned response |
|---|---|---|---|

## What this plan decides NOT to do

<Where complexity does not pay for itself at the target volume. Saying "no sharding here, because a read replica solves it and sharding brings operational cost this volume does not justify" is a decision, and it belongs in this document.>
