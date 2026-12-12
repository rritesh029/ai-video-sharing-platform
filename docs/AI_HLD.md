# Ai Hld

Draft v0.2 — proposed; not implemented.

```mermaid
flowchart TD
 B[Browser] --> N[Nginx HTTPS]
 N --> J[Java Spring Boot API]
 J --> P[(PostgreSQL + pgvector)]
 J --> R[(Redis)]
 J --> Q[RabbitMQ jobs]
 J --> K[Kafka events]
 K --> M[(MongoDB activity)]
 Q --> W[Java FFmpeg worker]
 Q --> A[Python AI worker]
 J --> I[Private FastAPI inference]
 A --> I
 A --> S[(Private S3 artifacts)]
 W --> S
 B -->|authorized upload| S
 S --> C[CloudFront]
 C --> B
 I --> V[Versioned CPU models]
 I --> P
 A --> J
 K --> T[Offline training and evaluation]
 T --> V
 O[Metrics logs traces] --> I
 J --> O
 A --> O
```
Java owns authorization, business state and durable job scheduling. AI workers process audio, frames and transcripts asynchronously; search and recommendation use bounded online inference with cached results. Python is private, not a public API. Training reads consented, minimized data; promotion requires evaluation and approval. No automatic cloud provisioning by AI. CPU-first; separate heavy jobs from playback. Standard HLS and keyword search remain labeled degraded modes. Private media and embeddings share access restrictions. Single EC2 deployment is not high availability; model worker isolation and temporary cloud experiments are proposed.
