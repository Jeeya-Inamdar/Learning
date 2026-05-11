# GAN Workflow

```mermaid
flowchart LR
    A[Noise] --> G[Generator]
    G --> F[Fake Sample]
    R[Real Sample] --> D[Discriminator]
    F --> D
```
