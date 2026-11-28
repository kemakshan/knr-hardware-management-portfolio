# Architecture

Conceptual view of the deployed application, not a network topology or configuration guide.

```mermaid
flowchart TD
    U[Authorized shop users] --> W[Browser interface]
    W --> A[PHP application on Apache]
    A --> I[Inventory and product import]
    A --> T[Sales, purchases and returns]
    A --> F[Payments and cash closing]
    A --> R[Reports and administration]
    I --> D[(MariaDB)]
    T --> D
    F --> D
    R --> D
    D --> B[Scheduled database backup]
    B --> V[Isolated restore verification]
```

The application and database support operational workflows; backup and recovery are separate administrative responsibilities. Development source is maintained separately from the deployed application.
