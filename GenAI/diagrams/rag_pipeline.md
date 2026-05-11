# RAG Pipeline

```mermaid
flowchart LR
    A[User Query] --> B[Retriever]
    B --> C[Top-k Chunks]
    C --> D[Prompt Builder]
    D --> E[LLM]
    E --> F[Answer]
```
