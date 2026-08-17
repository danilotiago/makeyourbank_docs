# Migration plans

How to change the data structure of a bank that cannot stop and cannot lose a cent.

Every migration here follows the same requirement: at any instant of the process, the sum of ledger entries balances to zero. There is no window in which money "is being moved".

| Migration | From → To | Strategy | Status |
|---|---|---|---|

!!! info "Still empty"
    The first documented migration will be the one replacing the column balance with the derived ledger, from [case 001](../cases/001-balance-is-not-a-column.md). Changing the balance model with existing data is harder than being born with the right model, which is exactly why it is worth documenting.

## The pattern adopted

<Expand and contract, dual write with shadow reads, backfill with verification. Describe the chosen pattern and why, once, here. Each migration then references the pattern instead of re-explaining it.>

## Requirements for every migration

| # | Requirement |
|---|---|
| M1 | Reversible up to the point of no return, which must be identified in writing |
| M2 | Verifiable during, not only at the end: a consistency check runs at every step |
| M3 | No write downtime for money movement |
| M4 | The plan is written before and the real execution is recorded after, including the differences |
