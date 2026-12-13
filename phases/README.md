# Project 01 — AI-Powered Video Sharing Platform: Master Roadmap

30 days / 300 planned hours / cloud-only. Roadmap supplement to design baseline v0.2. All work is pending; dates are targets, not promises.

## Phase sequence

| Phase | Days | Hours | Document | Status |
|---|---|---|---|---|
| 01 | 1–3 | 30 | [Cloud & Backend Foundations](Phase1/PHASE_01.md) | Pending |
| 02 | 4–7 | 40 | [Database & Core Backend](PHASE_02.md) | Pending |
| 03 | 8–11 | 40 | [Video Processing & Streaming](PHASE_03.md) | Pending |
| 04 | 12–16 | 50 | [AI Video Intelligence & Search](PHASE_04.md) | Pending |
| 05 | 17–21 | 50 | [Personalization & Advanced AI](PHASE_05.md) | Pending |
| 06 | 22–25 | 40 | [Distributed Systems & Scaling](PHASE_06.md) | Pending |
| 07 | 26–28 | 30 | [Security, AIOps & Reliability](PHASE_07.md) | Pending |
| 08 | 29–30 | 20 | [Testing & Commercial Delivery](PHASE_08.md) | Pending |

```mermaid
flowchart TD
 P1[Phase 01: Foundations] --> P2[Phase 02: Core backend]
 P2 --> P3[Phase 03: Video streaming]
 P3 --> P4[Phase 04: AI intelligence]
 P4 --> P5[Phase 05: Advanced AI]
 P5 --> P6[Phase 06: Distributed systems]
 P6 --> P7[Phase 07: Security and AIOps]
 P7 --> P8[Phase 08: Delivery]
 P8 --> G{All acceptance gates pass?}
 G -->|Yes| Done[Project 01 complete]
 G -->|No| Fix[Fix affected phase and retest]
 Fix --> G
```

Every phase has its own test gate; the diagram is a summary, not permission to skip failed tests.

## Operating rules

- Daily allocation: 2h concepts, 5h implementation, 1.5h integration/testing, 1h debugging, 0.5h documentation; flexible.
- Learner writes Java backend after explanation; assistant supplies complete frontend. Python AI work is integrated with Java. No local infrastructure, new card verification or personal spending.
- AWS credit balance of $165.54 is historical, not verified current. Proposed allocation: 25% core, 25% AI, 15% media, 15% experiments, 20% reserve. Verify actual prices and balance before provisioning; stop temporary resources.
- All 19 core and 53 AI requirement IDs are mapped in phase files. Original learning trackers remain authoritative; update evidence rather than assuming coverage from a topic mention.
- Models are candidates until license, quality, cost and data sufficiency are verified. A fallback or synthetic-data result alone is not production AI validation.
- Proposed targets: 10k registered, 1k DAU, 100 concurrent, metadata p95 below 300 ms, 500 MB upload and 1080p. Not measured. Final DDL, API contracts, licensing, sizing, payment provider eligibility and post-credit hosting remain unresolved.
- WebRTC full implementation is planned for later appropriate projects; do not mark it complete here without evidence. No unapproved scope removal.
- Before release, verify all approved acceptance criteria, including commercial-compatible licenses, backup/restore, public HTTPS and customer deployment guide. Do not start Project 02 with unresolved approved requirements.

## Repository integration

Copy `docs/roadmap/` into the existing v0.2 repository. The relative links assume that baseline layout. Update SESSION_STATE.md to record roadmap authorization and next action; retain prior history. No GitHub upload has been performed.

## Visual overview

![Master roadmap](MASTER_ROADMAP.png)
