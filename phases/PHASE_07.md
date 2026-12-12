# Phase 07 — Security, AIOps & Reliability

Days 26–28 · 30 planned hours · Status: Not started

[Master roadmap](README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Phase 06 evidence reviewed; blocking dependencies resolved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 26 — AI moderation and fraud

**Internal working to explain:** Multimodal classifiers, anomaly detection, false positives. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Implement moderation queue, authorized similarity checks, bot/login/payment/API risk scores.
- [ ] add admin review and appeal.

**Test and verify:** Measure precision/recall and detection delay; test review and access isolation.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-16, F-17, AI-032, AI-033, AI-034, AI-039, AI-040, AI-041, AI-042.

- [ ] Learner explains the design and verifies the result.

### Day 27 — Observability and AIOps

**Internal working to explain:** Metrics, logs, traces, forecasting, anomaly detection. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Instrument services.
- [ ] build traffic/failure/cost forecasts and bounded scaling/database recommendations.

**Test and verify:** Replay incidents; evaluate forecast error, lead time and cost; verify no autonomous spending.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** AI-043, AI-044, AI-045, AI-046, AI-047, AI-048.

- [ ] Learner explains the design and verifies the result.

### Day 28 — AI administration and MLOps

**Internal working to explain:** Model registry, drift, versioning, rollback, restricted tools. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Build support RAG, ticket classification, report summaries, allowlisted analytics and diagnosis.
- [ ] version models.

**Test and verify:** Test grounding, urgent recall, access isolation, incident replay and rollback.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-16, AI-049, AI-050, AI-051, AI-052, AI-053.

- [ ] Learner explains the design and verifies the result.

## Requirement traceability

| ID | Requirement | Evaluation / status |
|---|---|---|
| AI-032 | Multimodal safety classification | Recall/precision and human review; pending |
| AI-033 | Abuse and spam detection | False positive rate; pending |
| AI-034 | Duplicate and copyright similarity | Precision; no copyright verdict; pending |
| AI-039 | Bot and fake engagement detection | Precision/recall; pending |
| AI-040 | Login and credential abuse detection | False positives and recall; pending |
| AI-041 | Payment fraud detection | Precision/recall; no payment authority; pending |
| AI-042 | API abuse detection | Detection delay; pending |
| AI-043 | Anomaly detection | Injected failure recall; pending |
| AI-044 | Traffic forecasting | Time-split MAE; pending |
| AI-045 | Failure prediction | Recall and lead time; pending |
| AI-046 | Scaling recommendations | Cost and latency replay; pending |
| AI-047 | Database optimization suggestions | EXPLAIN review; no automatic DDL; pending |
| AI-048 | Cost forecasting | Backtest MAE; pending |
| AI-049 | Support assistant | Grounding and escalation; pending |
| AI-050 | Ticket classification and priority | Macro F1 and urgent recall; pending |
| AI-051 | Report summarization | Factuality review; pending |
| AI-052 | Business and natural language analytics | Correctness and access isolation; pending |
| AI-053 | Root cause assistance | Incident replay and human review; pending |
| F-16 | Admin: users, reports, moderation | See baseline test plan; pending |
| F-17 | Security and abuse prevention | See baseline test plan; pending |

## Exit gate

- [ ] All daily outputs integrated in the actual product.
- [ ] Positive, negative and relevant failure tests recorded in TEST_REPORT.md.
- [ ] Update PROGRESS.md and applicable SYLLABUS, DSA, SQL and AI_ML trackers with evidence.
- [ ] Record actual cloud costs, model versions/licenses where applicable, defects and decisions.
- [ ] Commit changes and update SESSION_STATE.md with next exact task.
- [ ] Learner confirms completion; unresolved requirements remain pending.
