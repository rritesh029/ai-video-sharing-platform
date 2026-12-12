# Lld

Baseline v0.2 — proposed; no implementation or tests executed.

| Module | Service methods (logical) |
|---|---|
| auth | register,login,refresh,logout |
| user | getProfile,updateProfile |
| channel | createChannel,updateChannel |
| video | create,get,publish,update,delete |
| upload | initiateUpload,completeUpload,abortUpload |
| processing | process,generateThumbnails |
| comment | add,edit,delete,reply |
| engagement | react,removeReaction |
| subscription | subscribe,unsubscribe |
| search | search |
| recommendation | rank |
| playlist | create,update,reorder,delete |
| history | recordProgress |
| notification | create,deliver |
| analytics | aggregate |
| moderation | report,resolve |
| payment | createOrder,verifyWebhook |
| admin | changeUserStatus |

Package com.videoplatform; each module controller/service/repository/entity/dto/mapper/event/exception as needed. Infrastructure storage/cache/messaging/persistence/monitoring; security/configuration/common. Interfaces StorageService, Transcoder, AuthorizationService, EventPublisher, RateLimiter. Controller validates DTO and delegates; service owns transaction and permission checks; repository persists; worker consumes job IDs, checks lease/state, downloads original, runs FFprobe/FFmpeg in bounded process, uploads versioned assets, atomically marks ready, acknowledges only after durable state.

Video lifecycle DRAFT → UPLOADING → UPLOADED → QUEUED → PROCESSING → READY → PUBLISHED; FAILED retry with bounded attempts; unpublish returns READY; deletion revokes access and schedules cleanup. Visibility PUBLIC/UNLISTED/PRIVATE separate from processing state. Verify upload size, owner, object and parts before enqueue. Idempotency keys for create/upload/payment; unique job identity; exponential backoff and DLQ. HLS 360/480/720/1080p only up to source resolution; captions WebVTT. Learned recommendation ranking supersedes the fixed score; content embeddings handle cold start, with labeled non-ML fallback. Top-K heap remains applicable; cache versioned results. Playback events dedup and aggregate asynchronously. Exact Java signatures, DTO fields, error enums and concurrency contracts pending approval; see API_CONTRACTS.

## AI module contracts
See [AI_LLD](AI_LLD.md). Java owns job lifecycle, authorization and publication; Python owns model execution.
