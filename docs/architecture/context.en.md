# System context

C4 level 1. Updated whenever a case changes the boundary.

```mermaid
flowchart TB
    customer["Customer<br/><i>person</i>"]
    ops["Operations analyst<br/><i>person</i>"]

    subgraph mkyb["makeyourbank"]
        core["Core banking<br/><i>ledger, accounts, transfers</i>"]
    end

    scheme["Payment scheme<br/><i>external system</i>"]
    bureau["Identity / risk bureau<br/><i>external system</i>"]

    customer -->|"opens account, moves money"| core
    ops -->|"reviews flagged activity"| core
    core -->|"settles interbank transfers"| scheme
    core -->|"verifies identity"| bureau
```

!!! note "Level 2 comes later"
    The container diagram is worth drawing only once there is more than one container. Right now there is one service and one database, and a diagram that says so adds nothing.
