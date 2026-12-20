# Conversational application control

```mermaid
flowchart LR
  A[Natural-language request] --> B[Resolve intent and entity]
  B --> C[Select scoped tool]
  C --> D[Update original application record]
  D --> E[Read back and report]
```

The documented example adds a product to an existing task rather than creating another task or merely generating a list. Validate permissions, ambiguity handling and retry behavior before sensitive operations.
