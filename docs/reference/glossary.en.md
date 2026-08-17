# Glossary

The domain vocabulary used in this project. Terms enter here when they first appear in a case or a decision.

A glossary is not decoration: in banking, "balance", "entry" and "settlement" have precise meanings, and an architecture discussion where two people use the same word for different things ends in a bug.

## A

**ACID**
: The set of guarantees a transaction offers: atomicity, consistency, isolation and durability. What each letter actually guarantees depends on the configured isolation level, and that gap is a constant source of error.

## C

**Chargeback**
: Reversal of a payment initiated by a dispute from the account holder. From the ledger's point of view it is a new operation, not an edit of the original one.

## D

**Double-entry**
: The accounting technique where every movement produces at least two entries of opposite sign summing to zero. The guarantee that money is conserved becomes a verifiable property of the data.

## E

**Entry**
: An immutable record of movement on an account. Never edited, never deleted; a correction is made with a new entry in the opposite direction.

## I

**Idempotency**
: The property of an operation that, repeated with the same input, produces the same result with no additional effect. In payments this is not an optimisation: network retries are normal, and without idempotency they become double debits.

## L

**Ledger**
: The book of record. The source of truth about money movement, made of immutable entries.

**Lost update**
: The loss of a write when two transactions read the same value, compute on it, and write it back. On an account balance it means money disappearing with no error logged.

## R

**Reconciliation**
: The process of checking that two independent records of the same fact agree. In a bank it is the daily check that the sum of entries matches what external systems say they settled.

## S

**Settlement**
: The moment money actually changes hands between institutions. It does not coincide with the moment a transfer is authorised, and that gap is the origin of much of the complexity in payments.

**Balance**
: In this project, a value derived from the sum of an account's entries, not a stored figure. The reason is in [case 001](../cases/001-balance-is-not-a-column.md).

!!! tip "How this glossary grows"
    A term enters when it is first used in another document, with the definition that document assumes. A definition written before its first use tends to be generic and useless.
