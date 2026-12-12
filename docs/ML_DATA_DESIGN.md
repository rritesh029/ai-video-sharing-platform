# Ml Data Design

Draft v0.2 — proposed; not implemented.

| Table | Proposed columns and constraints |
|---|---|
| ai_models | id UUID PK, task TEXT, version TEXT, artifact_key TEXT, sha256 TEXT, license TEXT, status TEXT; unique(task,version) |
| ai_jobs | id UUID PK, video_id FK, source_revision BIGINT, model_id FK, task TEXT, config_hash TEXT, status TEXT, attempts INT, lease_until TIMESTAMPTZ, lease_token UUID; unique(video_id,source_revision,model_id,task,config_hash) |
| ai_results | id UUID PK, job_id FK UNIQUE, artifact_key TEXT, payload JSONB, checksum TEXT, review_status TEXT, created_at TIMESTAMPTZ |
| transcript_chunks | id UUID PK, video_id FK, revision BIGINT, start_ms BIGINT, end_ms BIGINT, language TEXT, text TEXT; check end_ms > start_ms >= 0 |
| content_embeddings | id UUID PK, chunk_id FK, model_id FK, embedding VECTOR(dimension fixed per model), unique(chunk_id,model_id) |
| ai_feedback | id UUID PK, result_id FK, actor_id FK, rating SMALLINT, reason TEXT, created_at TIMESTAMPTZ |
| model_evaluations | id UUID PK, model_id FK, dataset_version TEXT, metrics JSONB, approved_by FK nullable |
| risk_assessments | id UUID PK, target_type TEXT, target_id UUID, model_id FK, score REAL, evidence JSONB, review_status TEXT |

S3 stores versioned transcripts, frames, model artifacts and large outputs; PostgreSQL stores authoritative references. MongoDB/Kafka activity events feed training with consent and retention controls. Redis stores versioned disposable results. Vector index HNSW or IVFFlat only after benchmark; exact search baseline. Separate model dimensions; no mixing incompatible embeddings. Index job status/lease, transcript video/revision/start, model version. Delete derived data on source deletion; backups and retention policy still pending. No private data in public GitHub. Train/validation/test split by time and user/video where appropriate; avoid leakage.
