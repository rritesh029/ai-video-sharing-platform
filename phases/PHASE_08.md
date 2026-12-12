# Phase 08 — Testing & Commercial Delivery

Days 29–30 · 20 planned hours · Status: Not started

[Master roadmap](README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Phase 07 evidence reviewed; blocking dependencies resolved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 29 — System verification

**Internal working to explain:** Throughput/latency, accuracy/latency, recovery. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Run core and AI test matrix, security, accessibility, load and recovery tests.
- [ ] triage defects.

**Test and verify:** Record actual results against approved targets; no invented passes.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** Foundation / cross-cutting acceptance work.

- [ ] Learner explains the design and verifies the result.

### Day 30 — Commercial release audit

**Internal working to explain:** CI/CD, licensing, backups, release management. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Prepare customer deployment guide, source release, public HTTPS, backup/restore and payment activation instructions.

**Test and verify:** Audit all acceptance criteria; fix/retest or retain blockers; no Project 02 until passed.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** Foundation / cross-cutting acceptance work.

- [ ] Learner explains the design and verifies the result.

## Requirement traceability

| ID | Requirement | Evaluation / status |
|---|---|---|

## Exit gate

- [ ] All daily outputs integrated in the actual product.
- [ ] Positive, negative and relevant failure tests recorded in TEST_REPORT.md.
- [ ] Update PROGRESS.md and applicable SYLLABUS, DSA, SQL and AI_ML trackers with evidence.
- [ ] Record actual cloud costs, model versions/licenses where applicable, defects and decisions.
- [ ] Commit changes and update SESSION_STATE.md with next exact task.
- [ ] Learner confirms completion; unresolved requirements remain pending.
- [ ] Every approved AC-01–AC-18 and AI acceptance gate passes; otherwise fix and retest before Project 02.
