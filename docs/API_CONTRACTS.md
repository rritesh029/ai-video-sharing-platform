# Api Contracts

Baseline v0.2 — proposed; no implementation or tests executed.

Base `/api/v1`. JSON except SSE; cursor pagination for lists; errors use code/message/requestId, no secrets. 400 invalid, 401 unauthenticated, 403 forbidden, 404 missing or concealed private resource, 409 conflict, 429 limit, 503 unavailable.

| ID | Endpoint | Status |
|---|---|---|
| API-001 | POST /auth/register | Contract pending |
| API-002 | POST /auth/login | Contract pending |
| API-003 | POST /auth/refresh | Contract pending |
| API-004 | POST /auth/logout | Contract pending |
| API-005 | POST /auth/verify-email | Contract pending |
| API-006 | POST /auth/forgot-password | Contract pending |
| API-007 | POST /auth/reset-password | Contract pending |
| API-008 | GET /users/me | Contract pending |
| API-009 | PATCH /users/me | Contract pending |
| API-010 | POST /channels | Contract pending |
| API-011 | GET /channels/{id} | Contract pending |
| API-012 | PATCH /channels/{id} | Contract pending |
| API-013 | GET /channels/{id}/videos | Contract pending |
| API-014 | POST /videos | Contract pending |
| API-015 | GET /videos/{id} | Contract pending |
| API-016 | PATCH /videos/{id} | Contract pending |
| API-017 | DELETE /videos/{id} | Contract pending |
| API-018 | POST /videos/{id}/publish | Contract pending |
| API-019 | POST /videos/{id}/unpublish | Contract pending |
| API-020 | GET /videos/{id}/playback | Contract pending |
| API-021 | POST /videos/{id}/uploads | Contract pending |
| API-022 | POST /uploads/{id}/parts | Contract pending |
| API-023 | GET /uploads/{id}/parts | Contract pending |
| API-024 | POST /uploads/{id}/complete | Contract pending |
| API-025 | DELETE /uploads/{id} | Contract pending |
| API-026 | GET /videos/{id}/processing-status | Contract pending |
| API-027 | POST /videos/{id}/processing-retry | Contract pending |
| API-028 | PUT /videos/{id}/reaction | Contract pending |
| API-029 | DELETE /videos/{id}/reaction | Contract pending |
| API-030 | GET /videos/{id}/comments | Contract pending |
| API-031 | POST /videos/{id}/comments | Contract pending |
| API-032 | PATCH /comments/{id} | Contract pending |
| API-033 | DELETE /comments/{id} | Contract pending |
| API-034 | GET /comments/{id}/replies | Contract pending |
| API-035 | PUT /channels/{id}/subscription | Contract pending |
| API-036 | DELETE /channels/{id}/subscription | Contract pending |
| API-037 | GET /feed/home | Contract pending |
| API-038 | GET /feed/trending | Contract pending |
| API-039 | GET /feed/subscriptions | Contract pending |
| API-040 | GET /search | Contract pending |
| API-041 | GET /videos/{id}/recommendations | Contract pending |
| API-042 | POST /playlists | Contract pending |
| API-043 | GET /playlists/{id} | Contract pending |
| API-044 | PATCH /playlists/{id} | Contract pending |
| API-045 | DELETE /playlists/{id} | Contract pending |
| API-046 | POST /playlists/{id}/items | Contract pending |
| API-047 | DELETE /playlists/{id}/items/{itemId} | Contract pending |
| API-048 | PUT /playlists/{id}/items/order | Contract pending |
| API-049 | GET /history | Contract pending |
| API-050 | PUT /history/{videoId} | Contract pending |
| API-051 | DELETE /history/{videoId} | Contract pending |
| API-052 | POST /events/playback | Contract pending |
| API-053 | GET /notifications | Contract pending |
| API-054 | PATCH /notifications/{id}/read | Contract pending |
| API-055 | GET /notifications/stream | Contract pending |
| API-056 | GET /studio/analytics | Contract pending |
| API-057 | GET /studio/videos | Contract pending |
| API-058 | POST /reports | Contract pending |
| API-059 | GET /admin/reports | Contract pending |
| API-060 | PATCH /admin/reports/{id} | Contract pending |
| API-061 | PATCH /admin/users/{id}/status | Contract pending |
| API-062 | POST /payments/orders | Contract pending |
| API-063 | GET /payments/orders/{id} | Contract pending |
| API-064 | POST /payments/webhooks | Contract pending |

Proposed key contracts: register {email,username,password} → 201 user summary; login {email,password} → access token + secure refresh cookie; create video {channelId,title,description,visibility} → 201 draft ID; initiate upload {sizeBytes,contentType} → upload ID and part size; parts {partNumbers} → signed URLs; complete {parts:[{partNumber,etag}]} → 202 processing state; playback → authorized manifest URL/cookie; reaction {type} → 200 own reaction; history {positionSeconds} → 200; payment order {videoId} → server-priced order; webhook raw signed payload → 2xx only after durable handling. Owner checks on all mutations; public reads filtered by visibility; moderator/admin scoped roles. Full per-endpoint schemas and authorization matrix not finalized.

## AI endpoints (proposed)
| ID | Endpoint | Permission | Request | Response |
|---|---|---|---|---|
| API-AI-001 | POST /videos/{id}/ai/jobs | Owner | task, modelVersion, idempotencyKey | 202 jobId,status |
| API-AI-002 | GET /ai/jobs/{id} | Owner or authorized admin | none | 200 status,progress,errorCode |
| API-AI-003 | GET /videos/{id}/ai/results | Authorized viewer/owner per artifact | task,cursor | 200 results |
| API-AI-004 | POST /ai/results/{id}/approve | Owner or moderator per task | revision | 200 reviewStatus |
| API-AI-005 | POST /videos/{id}/assistant | Authorized viewer | question | 200 answer,citations,modelVersion |
| API-AI-006 | POST /search/voice | Authenticated user | bounded audio | 200 query,results |
| API-AI-007 | GET /search/semantic | Authorized viewer | q,cursor | 200 ranked results,timestamps |
| API-AI-008 | POST /ai/results/{id}/feedback | Authorized viewer | rating,reason | 201 feedbackId |
| API-AI-009 | GET /studio/ai/insights | Creator | date range | 200 insights,evidence |
| API-AI-010 | GET /admin/ai/risks | Moderator | cursor,status | 200 risk records |
| API-AI-011 | GET /admin/ai/ops | Admin | date range | 200 recommendations,evidence |
| API-AI-012 | POST /support/assistant | Authenticated user | question | 200 answer,citations |
| API-AI-013 | POST /admin/ai/analytics | Admin | question | 200 answer,aggregate evidence |
Common 400/401/403/404/409/429/503 semantics; 202 for queued jobs. Private worker interface POST /internal/inference accepts jobId, task, artifactRef, modelVersion and lease; authenticated service only. Exact JSON schemas pending.
