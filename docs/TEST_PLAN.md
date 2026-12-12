# Test Plan

Baseline v0.2 — proposed; no implementation or tests executed.

| Test ID | Requirement | Scenario | Status |
|---|---|---|---|
| TEST-001 | F-01 | Accounts: registration, login, logout, email verification, reset | Not executed |
| TEST-002 | F-02 | Profile: avatar, name, description | Not executed |
| TEST-003 | F-03 | Channels: create, customize, manage | Not executed |
| TEST-004 | F-04 | Upload: multipart, resume, progress | Not executed |
| TEST-005 | F-05 | Processing: compression, transcoding, thumbnails | Not executed |
| TEST-006 | F-06 | Playback: adaptive quality, seek, speed, fullscreen | Not executed |
| TEST-007 | F-07 | Video management: edit, delete, publish, unpublish, visibility | Not executed |
| TEST-008 | F-08 | Engagement: likes, dislikes, comments, replies | Not executed |
| TEST-009 | F-09 | Subscriptions and feed | Not executed |
| TEST-010 | F-10 | Search: videos, channels, filters, sorting | Not executed |
| TEST-011 | F-11 | Home: trending, recent, personalized | Not executed |
| TEST-012 | F-12 | Playlists: CRUD, reorder | Not executed |
| TEST-013 | F-13 | History and resume | Not executed |
| TEST-014 | F-14 | Notifications: uploads, comments, replies | Not executed |
| TEST-015 | F-15 | Creator dashboard: views, watch time, subscribers, engagement | Not executed |
| TEST-016 | F-16 | Admin: users, reports, moderation | Not executed |
| TEST-017 | F-17 | Security and abuse prevention | Not executed |
| TEST-018 | F-18 | Paid content: test payments, real integration | Not executed |
| TEST-019 | F-19 | Accessibility: captions, keyboard, responsive | Not executed |
| TEST-020 | Cross-cutting | Interrupted multipart resume and orphan cleanup | Not executed |
| TEST-021 | Cross-cutting | Worker crash and duplicate delivery | Not executed |
| TEST-022 | Cross-cutting | Queue outage and outbox replay | Not executed |
| TEST-023 | Cross-cutting | Database outage and safe retries | Not executed |
| TEST-024 | Cross-cutting | Cache outage and fallback protection | Not executed |
| TEST-025 | Cross-cutting | Unauthorized private media including segments | Not executed |
| TEST-026 | Cross-cutting | Concurrent duplicate reaction/subscription | Not executed |
| TEST-027 | Cross-cutting | Duplicate payment webhook and entitlement | Not executed |
| TEST-028 | Cross-cutting | 100 concurrent users and p95 metadata target | Not executed |
| TEST-029 | Cross-cutting | Backup restore and cloud migration | Not executed |
| TEST-030 | Cross-cutting | Server failure and replica lag | Not executed |
| TEST-031 | Cross-cutting | Rate limit and cascading failure | Not executed |
| TEST-032 | Cross-cutting | Security scan and dependency license review | Not executed |
| TEST-033 | Cross-cutting | Public HTTPS and accessibility | Not executed |
| TEST-034 | Cross-cutting | Cloud credit and resource cleanup | Not executed |

JUnit/Mockito unit tests; Testcontainers integration; REST Assured API; Playwright UI; k6 load; Toxiproxy failures; SQL EXPLAIN; JFR. Each test needs inputs, expected outcome, environment, actual evidence and pass/fail. Feature rows are scenario groups, not executable cases yet.

## AI tests
| Test ID | Requirement | Scenario | Status |
|---|---|---|---|
| TEST-AI-001 | AI-001 | Word error rate on labeled multilingual clips | Not executed |
| TEST-AI-002 | AI-002 | Timestamp alignment and caption review | Not executed |
| TEST-AI-003 | AI-003 | Boundary F1 on labeled clips | Not executed |
| TEST-AI-004 | AI-004 | Precision/recall on labeled frames | Not executed |
| TEST-AI-005 | AI-005 | Character error rate | Not executed |
| TEST-AI-006 | AI-006 | Human factuality review | Not executed |
| TEST-AI-007 | AI-007 | Valid timestamps and relevance | Not executed |
| TEST-AI-008 | AI-008 | Human relevance ranking | Not executed |
| TEST-AI-009 | AI-009 | Bilingual review and alignment | Not executed |
| TEST-AI-010 | AI-010 | Macro F1 | Not executed |
| TEST-AI-011 | AI-011 | Grounding and creator approval | Not executed |
| TEST-AI-012 | AI-012 | Grounding and creator approval | Not executed |
| TEST-AI-013 | AI-013 | Precision and relevance | Not executed |
| TEST-AI-014 | AI-014 | Cluster stability and privacy | Not executed |
| TEST-AI-015 | AI-015 | Compare against held-out events | Not executed |
| TEST-AI-016 | AI-016 | Grounded suggestions | Not executed |
| TEST-AI-017 | AI-017 | Time-split backtest | Not executed |
| TEST-AI-018 | AI-018 | Factuality and abuse filtering | Not executed |
| TEST-AI-019 | AI-019 | Macro F1 across languages | Not executed |
| TEST-AI-020 | AI-020 | MAE against baseline | Not executed |
| TEST-AI-021 | AI-021 | Human relevance and valid ranges | Not executed |
| TEST-AI-022 | AI-022 | Recall@K and NDCG@K | Not executed |
| TEST-AI-023 | AI-023 | Relevance without user history | Not executed |
| TEST-AI-024 | AI-024 | Time-split ranking evaluation | Not executed |
| TEST-AI-025 | AI-025 | Recall@K by language | Not executed |
| TEST-AI-026 | AI-026 | Timestamp relevance | Not executed |
| TEST-AI-027 | AI-027 | MRR and privacy | Not executed |
| TEST-AI-028 | AI-028 | WER and search relevance | Not executed |
| TEST-AI-029 | AI-029 | Grounding and abstention | Not executed |
| TEST-AI-030 | AI-030 | Factuality review | Not executed |
| TEST-AI-031 | AI-031 | Answer correctness | Not executed |
| TEST-AI-032 | AI-032 | Recall/precision and human review | Not executed |
| TEST-AI-033 | AI-033 | False positive rate | Not executed |
| TEST-AI-034 | AI-034 | Precision; no copyright verdict | Not executed |
| TEST-AI-035 | AI-035 | MAE and rebuffer rate | Not executed |
| TEST-AI-036 | AI-036 | QoE vs standard HLS | Not executed |
| TEST-AI-037 | AI-037 | Quality vs bitrate benchmark | Not executed |
| TEST-AI-038 | AI-038 | Hit rate vs baseline | Not executed |
| TEST-AI-039 | AI-039 | Precision/recall | Not executed |
| TEST-AI-040 | AI-040 | False positives and recall | Not executed |
| TEST-AI-041 | AI-041 | Precision/recall; no payment authority | Not executed |
| TEST-AI-042 | AI-042 | Detection delay | Not executed |
| TEST-AI-043 | AI-043 | Injected failure recall | Not executed |
| TEST-AI-044 | AI-044 | Time-split MAE | Not executed |
| TEST-AI-045 | AI-045 | Recall and lead time | Not executed |
| TEST-AI-046 | AI-046 | Cost and latency replay | Not executed |
| TEST-AI-047 | AI-047 | EXPLAIN review; no automatic DDL | Not executed |
| TEST-AI-048 | AI-048 | Backtest MAE | Not executed |
| TEST-AI-049 | AI-049 | Grounding and escalation | Not executed |
| TEST-AI-050 | AI-050 | Macro F1 and urgent recall | Not executed |
| TEST-AI-051 | AI-051 | Factuality review | Not executed |
| TEST-AI-052 | AI-052 | Correctness and access isolation | Not executed |
| TEST-AI-053 | AI-053 | Incident replay and human review | Not executed |
| TEST-AI-X01 | Cross-cutting | Unauthorized retrieval and prompt injection | Not executed |
| TEST-AI-X02 | Cross-cutting | Worker timeout, duplicate job, stale result and rollback | Not executed |
| TEST-AI-X03 | Cross-cutting | Delete source and derived artifacts | Not executed |
| TEST-AI-X04 | Cross-cutting | Resource cap and degraded mode | Not executed |
