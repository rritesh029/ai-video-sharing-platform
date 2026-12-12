# Ai Lld

Draft v0.2 — proposed; not implemented.

| Component | Proposed contract | Responsibility |
|---|---|---|
| AiJobService | submit(videoId, task, modelVersion, idempotencyKey): JobId | Validate owner, quota and source revision; commit job/outbox |
| AiWorker | execute(jobId, leaseToken): Result | Fetch authorized artifact; bounded inference; return versioned output |
| AiResultService | accept(jobId, leaseToken, artifactRef, checksum): void | Verify lease, schema and revision; atomic result commit |
| AiReviewService | approve(resultId, actorId): void | Creator or moderator authorization; audit |
| SemanticSearchService | search(query, actor, cursor): SearchPage | Filter permissions before retrieval and before response |
| RecommendationService | rank(actor, limit): RankedIds | Candidate retrieval, learned scoring, top-K, policy filtering |
| VideoAssistantService | answer(actor, videoId, question): GroundedAnswer | Retrieve authorized chunks, cite timestamps, abstain if unsupported |
| RiskService | assess(event): RiskScore | Score only; deterministic policy or human decides |
| OpsAdvisor | recommend(metrics, budget): Advice | Read-only recommendations, no AWS write permissions |
| ModelRegistry | resolve(task, version): ModelSpec | Approved artifact, checksum, license and resource limits |

Job states: PENDING → RUNNING → SUCCEEDED / FAILED / CANCELLED. Retry only transient failures with bounded exponential backoff; dead-letter permanent failures. Lease expiry allows retry; stale results rejected by source revision and lease. Idempotency unique on source revision/task/model/config hash. Acknowledgment after durable result. Model timeout, memory cap, input size cap and queue backpressure mandatory. Deletion cancels jobs and removes derived artifacts, embeddings and cached results. Model outputs are untrusted data; validate schema, escape UI text, no executable commands. AI assistant never retrieves unauthorized chunks or executes generated SQL. Exact DTO types and signatures remain draft.
