# Document intelligence pipeline

```mermaid
flowchart LR
  A[Incoming attachment or upload] --> B[Original file and provenance]
  B --> C[Text extraction]
  C --> D[Chunks]
  D --> E[Local embeddings]
  E --> F[Semantic index]
  C --> G[Local model summary]
  F --> H[Search and context]
  G --> H
```

Source data and attachment origins stay traceable. Treat untrusted document content as data, not instructions. This conceptual description reflects the workflow described and demonstrated by the owner.
