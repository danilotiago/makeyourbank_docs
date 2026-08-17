# Threat model

Who attacks a bank, how, and what the system does about it.

In a bank, security is not a layer added at the end: it is a functional requirement. Most relevant attacks do not break cryptography, they use the system exactly as it was designed.

| # | Threat | Vector | Defence | Status |
|---|---|---|---|---|
| T1 | Account takeover | Leaked credentials, SIM swap, social engineering | | Not addressed |
| T2 | First-party fraud | The legitimate holder disputes an operation they made themselves | | Not addressed |
| T3 | Double debit on retry | Client resends a request with no idempotency key | | Partial |
| T4 | Balance race | Two simultaneous transfers on the same account | | [Case 001](../cases/001-balance-is-not-a-column.md) |
| T5 | Account enumeration | The API response distinguishes a missing account from an empty one | | Not addressed |
| T6 | PII leaking into logs | Sensitive data printed in a log line or trace | | Not addressed |

!!! info "Living table"
    This table is filled in as capabilities appear. A threat listed and not addressed is honest information; a threat not listed is a blind spot.

## Outside the model

<What this project explicitly does not defend against: physical attack, cloud provider compromise, an insider with administrative access. Saying what is out of scope is part of the model.>
