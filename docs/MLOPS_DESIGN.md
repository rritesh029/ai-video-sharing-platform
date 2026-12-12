# Mlops Design

Draft v0.2 — proposed; not implemented.

Version datasets and model artifacts with checksums; record training configuration, evaluation and license. Run offline CPU training in bounded cloud jobs. Promote only evaluated models with explicit approval; keep previous version for rollback. Monitor latency, errors, queue depth, resource usage and drift. No automatic retraining or deployment without approval. Use model-specific quotas and stop jobs on budget guardrails; AWS budget alerts are not hard spending caps. No local compute.
