# Data contracts

The events makeyourbank publishes and the guarantees it makes about them.

In an event-driven system the event schema is the API. Changing it without a contract breaks consumers nobody remembered existed.

| Event | Producer | Version | Compatibility |
|---|---|---|---|

!!! info "Still empty"
    No events published yet. This section is born when the ledger starts emitting entry events and there is more than one consumer.

## Guarantees

| # | Guarantee | What it means in practice |
|---|---|---|
| C1 | **Backward compatible by default** | A new field is optional; an existing field never changes type or disappears without an announced deprecation |
| C2 | **Stable partition key** | Order per account is preserved; across accounts there is no ordering guarantee |
| C3 | **At-least-once delivery** | The consumer must be idempotent. Exactly-once is not offered, and the reason is documented |
| C4 | **An event is a fact, not a command** | Named in the past tense, with no instruction to the consumer about what to do |

## How a schema changes

<Steps to evolve an event without breaking consumers: add, migrate consumers, deprecate, remove. How long each phase lasts and who confirms nobody reads the old field any more.>
