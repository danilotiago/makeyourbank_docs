# Architecture

The current design of the system. This page is updated by every case that changes something, and the reason for each change is recorded in the matching case.

## What the system does

- A customer opens an account, which starts at a zero balance
- A customer deposits money into their own account
- A customer transfers money to another customer of the same bank
- A customer withdraws money from their own account
- A customer checks their own balance

Withdrawals and transfers refuse the operation when the balance is insufficient. That check happens in the API code, before the write.

Nothing else. There is no settlement with external institutions, no credit product, no identity verification and no fraud prevention.

## The design

```mermaid
flowchart TB
    customer["Customer<br/><i>person</i>"]

    subgraph mkyb["makeyourbank"]
        spa["Web app<br/><i>Angular</i>"]
        api["API<br/><i>Java, Spring Boot</i><br/>single instance"]
        db[("Database<br/><i>PostgreSQL</i><br/>single instance, no replica")]
    end

    customer -->|HTTPS| spa
    spa -->|"REST / JSON"| api
    api -->|JDBC| db
```

One instance of everything. No queue, no cache, no replica, no supporting service.

## The data model

One table that matters:

```
accounts(id, owner_name, balance_cents, created_at)
```

The balance is a column, changed by a read and a write in the application. There is no record of movement, so the system knows how much an account has without knowing how it got there.
