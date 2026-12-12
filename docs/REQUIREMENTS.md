# Requirements

Baseline v0.2 — proposed; no implementation or tests executed.

| ID | Feature | Status |
|---|---|---|
| F-01 | Accounts: registration, login, logout, email verification, reset | Proposed |
| F-02 | Profile: avatar, name, description | Proposed |
| F-03 | Channels: create, customize, manage | Proposed |
| F-04 | Upload: multipart, resume, progress | Proposed |
| F-05 | Processing: compression, transcoding, thumbnails | Proposed |
| F-06 | Playback: adaptive quality, seek, speed, fullscreen | Proposed |
| F-07 | Video management: edit, delete, publish, unpublish, visibility | Proposed |
| F-08 | Engagement: likes, dislikes, comments, replies | Proposed |
| F-09 | Subscriptions and feed | Proposed |
| F-10 | Search: videos, channels, filters, sorting | Proposed |
| F-11 | Home: trending, recent, personalized | Proposed |
| F-12 | Playlists: CRUD, reorder | Proposed |
| F-13 | History and resume | Proposed |
| F-14 | Notifications: uploads, comments, replies | Proposed |
| F-15 | Creator dashboard: views, watch time, subscribers, engagement | Proposed |
| F-16 | Admin: users, reports, moderation | Proposed |
| F-17 | Security and abuse prevention | Proposed |
| F-18 | Paid content: test payments, real integration | Proposed |
| F-19 | Accessibility: captions, keyboard, responsive | Proposed |

Proposed targets: 10,000 registered, 1,000 daily active, 100 concurrent; metadata p95 <300 ms; 500 MB max upload; up to 1080p. Not measured capacity. Availability, recovery and privacy targets need approval. Live streaming, Shorts, automated copyright detection and ad marketplace proposed outside baseline; not approved exclusions. Commercial readiness includes moderation, rights to content, privacy, deletion, deployment guide and license; legal review not performed.

## AI scope
All 53 AI requirements in [AI_REQUIREMENTS](AI_REQUIREMENTS.md) extend F-01–F-19. AI is required across all ten projects; exact later-project designs are not yet defined. Fixed ranking is superseded by learned ranking, with deterministic fallback explicitly labeled. No removal of original features.
