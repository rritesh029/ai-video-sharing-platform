# Hld

Baseline v0.2 — proposed; no implementation or tests executed.

```mermaid
flowchart TD
 B[Browser React] --> N[Nginx HTTPS]
 N --> A[Java modular monolith]
 A --> P[(PostgreSQL)]
 A --> R[(Redis)]
 A --> Q[RabbitMQ]
 Q --> W[Java FFmpeg worker]
 B -->|signed multipart upload| S[(Private S3)]
 W --> S
 S --> C[CloudFront]
 C --> B
 A --> K[Kafka activity events]
 K --> M[(MongoDB)]
 K --> G[Analytics consumer]
 G --> P
 A --> S
```
API authorizes upload and playback; browser transfers bytes directly. CDN private origin; private media needs signed access covering manifests and segments. PostgreSQL authoritative; Redis disposable; MongoDB event store. Outbox commits business change and event together; relay retries, consumers deduplicate. Worker isolated by CPU/memory and job timeout. Start with bounded EC2 deployment; scale API replicas, workers and SQL read replicas in temporary cloud experiments. No claim of high availability on single server. Use Nginx balancing, health checks, private network, backups. Kafka/Mongo and monitoring may be separate bounded deployments; final resource sizing pending. Payment and identity external integrations optional until eligibility verified. See LLD, security and infrastructure.

## Integrated AI architecture
See [AI_HLD](AI_HLD.md) for the revised end-to-end architecture. It supersedes the earlier diagram where AI is absent.
