# Case 001: What breaks when this bank grows

!!! warning "Draft"
    This case is in progress. The tables below are a starting point, to be confirmed against the code.

!!! abstract "In one line"
    <TODO: one sentence. The system works today, and what exactly stops working when it grows.>

## The starting point

makeyourbank is in operation: one Angular screen, one Java API, one Postgres. Five operations and a single instance of each piece. There is no documentation, no diagram and no automated test.

The mission is to grow that system without a single cent going missing along the way.

Before touching anything we needed to know what exists today and what stops working when volume goes up. This case records both answers. The design that came out of it lives in [architecture](../architecture.md), and it is updated with every change from here on.

## What it can take today

<!--
Fill in with real numbers after running the system:
- How many accounts, how many operations per day, what latency was observed.
- What you measured and how. Without that, "it can take" is an opinion.
-->

## What breaks at scale

None of the choices below is wrong at today's volume. All of them were reasonable when they were made, and they stay reasonable while the system is small. The table shows the point at which each one starts charging.

| Current choice | Why it works today | What breaks as it grows |
|---|---|---|
| Balance as a column, read and written by the application | Instant reads, minimal code | Two simultaneous operations on the same account overwrite each other, with no error and no log. Detail below |
| Deposits and withdrawals with no counterparty | One `UPDATE`, no new concept | Money appears from nowhere on deposit and evaporates on withdrawal. With no origin and no destination recorded, there is nothing to check the bank's total against |
| No record of movement, only the balance | Minimal schema | A divergence found later cannot be debugged: there is no way to reconstruct the current value |
| No idempotency key | Less code, less state | A network retry, which is normal client behaviour, becomes a double debit |
| The minimum balance rule lives only in the API code | There is a single service writing to the database, so validating there does the job | The database accepts any balance. Any new write path, a script or a job, walks straight past the rule without hitting anything |
| Synchronous transfer in one transaction | Atomic for free, easy to reason about | Holds a database connection and couples the availability of both accounts |
| Single API and database instance | No coordination, trivial deploys | Single point of failure and no path to horizontal scale |
| Plain text logs, no correlation | Enough for one instance | An incident stops being traceable as soon as there is more than one instance |

<!-- Confirm every row against the code before publishing. Any row you did not verify, remove. -->

### The balance race is the most urgent row in the table

The balance is read from the database, computed in the application and written back. A whole operation fits between the read and the write, and the last write erases the first.

| Two operations at the same time | What happens | Who is out of pocket |
|---|---|---|
| Two deposits of 200 on a balance of 100 | Both read 100, both compute 300, both write 300. Final balance 300 instead of 500 | The customer |
| Two withdrawals of 100 on a balance of 100 | Both see sufficient funds, both authorise, the account ends at zero. 200 went out | The bank |
| Two identical transfers from A to B | Depends on the interleaving: either A is debited once, or B is credited twice | One of the two sides |

The withdrawal is the worst of the three, because it is the only one that can be triggered on purpose. Deposits and transfers go wrong through bad timing luck. Simultaneous withdrawal is the classic double spend, and a customer who notices it can repeat it as often as they like.

**This defect already exists today.** At low traffic the window between the read and the write is almost never hit, so the problem lies dormant. As volume goes up, what is a rare coincidence today starts happening every day.

The third row of the table is what makes this serious: with no record of movement, nobody can prove the balance diverged, nor reconstruct the correct value afterwards.


## What has no test

<!--
The finding that is usually the harshest in a survey: how many of those guarantees
have a test today that fails when they are violated.
A concrete number here. It is this case's measurement.
-->

## Next steps

The steps are ordered by risk to the money, rather than by what is easiest or most annoying to fix.

| # | Step | Why now |
|---|---|---|
| 1 | Stop money vanishing or appearing from nowhere | While the system silently loses money, there is no way to tell whether an improvement worked or the defect merely moved somewhere else |
| 2 | Build the measuring instrument | Without it there is no way to prove a fix actually worked |
| 3 | Make writes safe under concurrency | It is the first thing scale charges for |
| 4 | Idempotency and integrity | Retries and over-limit withdrawals stop doing damage |
| 5 | Read scale, asynchrony, observability | In that order, and only once writing is trustworthy |

**Why not observability first:** instrumenting a system whose correctness is unknown produces a beautiful dashboard of a wrong system.

**Why not scale first:** scaling a system that loses writes only multiplies the loss, and at the current volume the single instance is not yet a bottleneck.

## What I would do differently

<!-- Write this after finishing, honestly. -->
