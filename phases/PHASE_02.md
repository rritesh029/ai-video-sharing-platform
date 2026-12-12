# Phase 02 — Database & Core Backend

Days 4–7 · 40 planned hours · Status: Not started

[Master roadmap](README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Phase 01 evidence reviewed; blocking dependencies resolved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 04 — Relational database

**Internal working to explain:** Keys, constraints, normalization, joins, JDBC. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Design user/profile/channel tables.
- [ ] write Flyway migrations and repository queries.
- [ ] implement profile and channel CRUD.

**Test and verify:** Test constraints, ownership, migration and persistence after restart.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-02, F-03.

- [ ] Learner explains the design and verifies the result.

### Day 05 — Identity and access

**Internal working to explain:** Hashing, tokens, sessions, OAuth/OIDC, ACL, encryption. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Implement registration/login/logout/reset/verification.
- [ ] protect endpoints and secrets.
- [ ] configure email provider only if eligible.

**Test and verify:** Test expired tokens, unauthorized access, reset reuse and email delivery.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-01, F-17.

- [ ] Learner explains the design and verifies the result.

### Day 06 — SQL internals

**Internal working to explain:** B-tree, indexes, query planner, CTE, pooling. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Implement metadata queries.
- [ ] compare indexes and query plans.
- [ ] measure connection pool behavior.

**Test and verify:** Save EXPLAIN ANALYZE and latency before/after; test pagination.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-07, F-10.

- [ ] Learner explains the design and verifies the result.

### Day 07 — Transactions and social features

**Internal working to explain:** ACID, MVCC, locks, isolation, deadlocks, hashing. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Implement likes, comments, replies, subscriptions and playlist reorder.
- [ ] enforce unique constraints and ownership.

**Test and verify:** Run concurrent duplicate-like and reorder tests; verify rollback.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-08, F-09, F-12.

- [ ] Learner explains the design and verifies the result.

## Requirement traceability

| ID | Requirement | Evaluation / status |
|---|---|---|
| F-01 | Accounts: registration, login, logout, email verification, reset | See baseline test plan; pending |
| F-02 | Profile: avatar, name, description | See baseline test plan; pending |
| F-03 | Channels: create, customize, manage | See baseline test plan; pending |
| F-07 | Video management: edit, delete, publish, unpublish, visibility | See baseline test plan; pending |
| F-08 | Engagement: likes, dislikes, comments, replies | See baseline test plan; pending |
| F-09 | Subscriptions and feed | See baseline test plan; pending |
| F-10 | Search: videos, channels, filters, sorting | See baseline test plan; pending |
| F-12 | Playlists: CRUD, reorder | See baseline test plan; pending |
| F-17 | Security and abuse prevention | See baseline test plan; pending |

## Exit gate

- [ ] All daily outputs integrated in the actual product.
- [ ] Positive, negative and relevant failure tests recorded in TEST_REPORT.md.
- [ ] Update PROGRESS.md and applicable SYLLABUS, DSA, SQL and AI_ML trackers with evidence.
- [ ] Record actual cloud costs, model versions/licenses where applicable, defects and decisions.
- [ ] Commit changes and update SESSION_STATE.md with next exact task.
- [ ] Learner confirms completion; unresolved requirements remain pending.
