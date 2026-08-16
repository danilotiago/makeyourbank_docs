# Non-functional requirements

Every case has to respect these, or explicitly say which one it is trading away and why.

| # | Requirement | Target | Why |
|---|---|---|---|
| N1 | **Money is conserved** | The sum of all ledger entries is always zero | Nothing else matters if this fails |
| N2 | **Every balance change is auditable** | Any balance reconstructible from immutable entries at any point in time | Regulatory, and it is what makes incidents survivable |
| N3 | **Duplicate requests do not move money twice** | Same idempotency key returns the original result | Network retries are not exceptional, they are normal |
| N4 | **Read latency** | p99 under 200 ms for balance and statement | TODO: justify with a real upstream timeout budget |
| N5 | **Correctness beats availability for writes** | Refuse the transfer rather than guess | A declined payment is an annoyance, a wrong balance is an incident |

!!! warning "These are claims until they are tested"
    An NFR with no test that fails when it is violated is a wish. As each one gets a test, link it here.
