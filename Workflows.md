# Request Response workflow

```mermaid
flowchart LR
    A[/Request/] --> B[Route]
    B --> C[Schema]
    C --> D{Additional Middleware?}
    D --> |Yes| E[Middleware]
    D --> |NO| F[Controller]
    E --> F
    F --> G[/Response/]
```

# Database query workflow

```mermaid
flowchart LR
    A[Controller] --> B[Service] --> C[(Database)]
    C --> B --> A
```
