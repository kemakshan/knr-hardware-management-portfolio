# Data model overview

This conceptual diagram groups business domains. Connections indicate workflow associations, not verified foreign-key constraints or cardinalities.

```mermaid
flowchart LR
    P[Products and categories] --- S[Sales and returns]
    P --- B[Purchases and returns]
    P --- H[Stock history and reconciliation]
    C[Customers] --- S
    C --- CP[Customer payments]
    V[Suppliers] --- B
    V --- SP[Supplier payments]
    S --- F[Daily cash closing]
    CP --- F
    SP --- F
    B --- F
    E[Expenses] --- F
    F --- A[Reopening audit]
```

V1.1 acceptance verified 24 tables and 21 triggers. The actual schema and business records remain private.
