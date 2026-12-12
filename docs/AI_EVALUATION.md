# Ai Evaluation

Draft v0.2 — proposed; not implemented.

| Requirement | Verification | Status |
|---|---|---|
| AI-001 | Word error rate on labeled multilingual clips | Not executed |
| AI-002 | Timestamp alignment and caption review | Not executed |
| AI-003 | Boundary F1 on labeled clips | Not executed |
| AI-004 | Precision/recall on labeled frames | Not executed |
| AI-005 | Character error rate | Not executed |
| AI-006 | Human factuality review | Not executed |
| AI-007 | Valid timestamps and relevance | Not executed |
| AI-008 | Human relevance ranking | Not executed |
| AI-009 | Bilingual review and alignment | Not executed |
| AI-010 | Macro F1 | Not executed |
| AI-011 | Grounding and creator approval | Not executed |
| AI-012 | Grounding and creator approval | Not executed |
| AI-013 | Precision and relevance | Not executed |
| AI-014 | Cluster stability and privacy | Not executed |
| AI-015 | Compare against held-out events | Not executed |
| AI-016 | Grounded suggestions | Not executed |
| AI-017 | Time-split backtest | Not executed |
| AI-018 | Factuality and abuse filtering | Not executed |
| AI-019 | Macro F1 across languages | Not executed |
| AI-020 | MAE against baseline | Not executed |
| AI-021 | Human relevance and valid ranges | Not executed |
| AI-022 | Recall@K and NDCG@K | Not executed |
| AI-023 | Relevance without user history | Not executed |
| AI-024 | Time-split ranking evaluation | Not executed |
| AI-025 | Recall@K by language | Not executed |
| AI-026 | Timestamp relevance | Not executed |
| AI-027 | MRR and privacy | Not executed |
| AI-028 | WER and search relevance | Not executed |
| AI-029 | Grounding and abstention | Not executed |
| AI-030 | Factuality review | Not executed |
| AI-031 | Answer correctness | Not executed |
| AI-032 | Recall/precision and human review | Not executed |
| AI-033 | False positive rate | Not executed |
| AI-034 | Precision; no copyright verdict | Not executed |
| AI-035 | MAE and rebuffer rate | Not executed |
| AI-036 | QoE vs standard HLS | Not executed |
| AI-037 | Quality vs bitrate benchmark | Not executed |
| AI-038 | Hit rate vs baseline | Not executed |
| AI-039 | Precision/recall | Not executed |
| AI-040 | False positives and recall | Not executed |
| AI-041 | Precision/recall; no payment authority | Not executed |
| AI-042 | Detection delay | Not executed |
| AI-043 | Injected failure recall | Not executed |
| AI-044 | Time-split MAE | Not executed |
| AI-045 | Recall and lead time | Not executed |
| AI-046 | Cost and latency replay | Not executed |
| AI-047 | EXPLAIN review; no automatic DDL | Not executed |
| AI-048 | Backtest MAE | Not executed |
| AI-049 | Grounding and escalation | Not executed |
| AI-050 | Macro F1 and urgent recall | Not executed |
| AI-051 | Factuality review | Not executed |
| AI-052 | Correctness and access isolation | Not executed |
| AI-053 | Incident replay and human review | Not executed |

Use held-out authorized data and compare with simple baselines. Record dataset size, language slices, confidence intervals, latency, peak RAM, cost and failure rate. Numeric acceptance thresholds must be approved before testing; no synthetic-data-only claim of real-world accuracy. Security gates: zero unauthorized retrieval in test suite; no automatic privileged actions; abstain when evidence missing. Test outages, malformed outputs, prompt injection, deletion and model rollback.
