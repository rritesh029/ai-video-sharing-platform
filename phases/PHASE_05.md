# Phase 05 — Personalization & Advanced AI

Days 17–21 · 50 planned hours · Status: Not started

[Master roadmap](README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Phase 04 evidence reviewed; blocking dependencies resolved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 17 — Video assistant

**Internal working to explain:** RAG, chunking, retrieval, reranking. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Implement authorized transcript retrieval, cited answers, notes and quizzes.
- [ ] abstain without evidence.

**Test and verify:** Check grounding, answer correctness, cross-user leakage and injection.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** AI-029, AI-030, AI-031.

- [ ] Learner explains the design and verifies the result.

### Day 18 — Activity and analytics

**Internal working to explain:** Pub-sub, Kafka partitions, offsets, NoSQL, deduplication. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Emit watch and engagement events.
- [ ] consume into MongoDB analytics.
- [ ] expose authorized dashboard aggregates.

**Test and verify:** Replay events; check duplicate suppression, counts and consumer recovery.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-15.

- [ ] Learner explains the design and verifies the result.

### Day 19 — Recommendations

**Internal working to explain:** Collaborative filtering, embeddings, Top-K heaps, cold start. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Train candidate ranker on permitted events.
- [ ] generate personalized and trending feeds.
- [ ] implement labeled fallback.

**Test and verify:** Measure Recall@K/NDCG on held-out data; verify cold start and visibility.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-09, F-11, AI-022, AI-023, AI-024.

- [ ] Learner explains the design and verifies the result.

### Day 20 — Creator intelligence

**Internal working to explain:** Clustering, sentiment, regression, forecasting. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Build audience/retention insights, topic and timing suggestions, comment analysis, performance intervals and clip suggestions.

**Test and verify:** Evaluate held-out data, privacy, factuality and clip boundaries.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-15, AI-014, AI-015, AI-016, AI-017, AI-018, AI-019, AI-020, AI-021.

- [ ] Learner explains the design and verifies the result.

### Day 21 — Streaming intelligence

**Internal working to explain:** Time series, regression, feedback loops, QoE. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Collect playback telemetry.
- [ ] predict bandwidth/buffering.
- [ ] suggest quality, prefetch, bitrate and cache candidates.

**Test and verify:** Compare rebuffer rate, quality/bitrate and hit rate against standard HLS.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** AI-035, AI-036, AI-037, AI-038.

- [ ] Learner explains the design and verifies the result.

## Requirement traceability

| ID | Requirement | Evaluation / status |
|---|---|---|
| AI-014 | Audience analysis | Cluster stability and privacy; pending |
| AI-015 | Retention analysis | Compare against held-out events; pending |
| AI-016 | Content suggestions | Grounded suggestions; pending |
| AI-017 | Upload timing | Time-split backtest; pending |
| AI-018 | Comment summary | Factuality and abuse filtering; pending |
| AI-019 | Sentiment analysis | Macro F1 across languages; pending |
| AI-020 | Performance prediction | MAE against baseline; pending |
| AI-021 | Short clip suggestions | Human relevance and valid ranges; pending |
| AI-022 | Personalized recommendations | Recall@K and NDCG@K; pending |
| AI-023 | Cold-start recommendations | Relevance without user history; pending |
| AI-024 | Trending ranking | Time-split ranking evaluation; pending |
| AI-029 | Video Q&A | Grounding and abstention; pending |
| AI-030 | Study notes and explanation | Factuality review; pending |
| AI-031 | Quiz generation | Answer correctness; pending |
| AI-035 | Bandwidth and buffering prediction | MAE and rebuffer rate; pending |
| AI-036 | Quality selection and prefetch | QoE vs standard HLS; pending |
| AI-037 | Content-aware encoding | Quality vs bitrate benchmark; pending |
| AI-038 | Predictive caching | Hit rate vs baseline; pending |
| F-09 | Subscriptions and feed | See baseline test plan; pending |
| F-11 | Home: trending, recent, personalized | See baseline test plan; pending |
| F-15 | Creator dashboard: views, watch time, subscribers, engagement | See baseline test plan; pending |

## Exit gate

- [ ] All daily outputs integrated in the actual product.
- [ ] Positive, negative and relevant failure tests recorded in TEST_REPORT.md.
- [ ] Update PROGRESS.md and applicable SYLLABUS, DSA, SQL and AI_ML trackers with evidence.
- [ ] Record actual cloud costs, model versions/licenses where applicable, defects and decisions.
- [ ] Commit changes and update SESSION_STATE.md with next exact task.
- [ ] Learner confirms completion; unresolved requirements remain pending.
