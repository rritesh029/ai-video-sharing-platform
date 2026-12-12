# Ai Requirements

Draft v0.2 — proposed; not implemented.

| ID | Area | Feature | Input | Output | Candidate approach | Verification |
|---|---|---|---|---|---|---|
| AI-001 | Video | Speech recognition and language detection | Audio | Timestamped transcript and language | Whisper/faster-whisper | Word error rate on labeled multilingual clips |
| AI-002 | Video | Automatic captions | Transcript | WebVTT captions | Whisper + deterministic formatter | Timestamp alignment and caption review |
| AI-003 | Video | Scene detection | Frames | Scene boundaries | TransNetV2 candidate | Boundary F1 on labeled clips |
| AI-004 | Video | Object recognition | Frames | Object labels | Lightweight vision detector | Precision/recall on labeled frames |
| AI-005 | Video | OCR | Frames | Timestamped text | PaddleOCR candidate | Character error rate |
| AI-006 | Video | Summaries | Transcript | Grounded summary | Quantized LLM | Human factuality review |
| AI-007 | Video | Chapters | Transcript and scenes | Ordered timestamps and titles | LLM + scene model | Valid timestamps and relevance |
| AI-008 | Video | Thumbnail selection | Frames and transcript | Ranked frames | CLIP | Human relevance ranking |
| AI-009 | Video | Subtitle translation | Captions | Translated captions | MarianMT candidate | Bilingual review and alignment |
| AI-010 | Video | Category classification | Transcript and frames | Category probabilities | Embedding classifier | Macro F1 |
| AI-011 | Creator | Title suggestions | Transcript | Suggested titles | LLM | Grounding and creator approval |
| AI-012 | Creator | Description generation | Transcript | Suggested description | LLM | Grounding and creator approval |
| AI-013 | Creator | Tags and SEO | Transcript and metadata | Suggested tags | Embeddings + LLM | Precision and relevance |
| AI-014 | Creator | Audience analysis | Aggregated watch events | Audience interest clusters | scikit-learn | Cluster stability and privacy |
| AI-015 | Creator | Retention analysis | Watch events | Drop-off insights | ML anomaly model | Compare against held-out events |
| AI-016 | Creator | Content suggestions | Audience aggregates | Suggested topics | LLM + embeddings | Grounded suggestions |
| AI-017 | Creator | Upload timing | Historical engagement | Suggested time window | Forecast model | Time-split backtest |
| AI-018 | Creator | Comment summary | Authorized comments | Summary | LLM | Factuality and abuse filtering |
| AI-019 | Creator | Sentiment analysis | Comments | Sentiment scores | Text classifier | Macro F1 across languages |
| AI-020 | Creator | Performance prediction | Historical metrics | Prediction interval | Regression model | MAE against baseline |
| AI-021 | Creator | Short clip suggestions | Transcript and scenes | Clip ranges | Ranking model | Human relevance and valid ranges |
| AI-022 | Discovery | Personalized recommendations | Watch history and content | Ranked video IDs | LightFM candidate + embeddings | Recall@K and NDCG@K |
| AI-023 | Discovery | Cold-start recommendations | Content and optional interests | Ranked video IDs | Content embeddings | Relevance without user history |
| AI-024 | Discovery | Trending ranking | Aggregated activity | Ranked video IDs | Learned ranker | Time-split ranking evaluation |
| AI-025 | Discovery | Semantic and multilingual search | Query and content embeddings | Ranked videos | Multilingual sentence transformer | Recall@K by language |
| AI-026 | Discovery | Timestamp and visual search | Query and transcript/OCR/frame embeddings | Video and timestamp | pgvector + CLIP/text embeddings | Timestamp relevance |
| AI-027 | Discovery | Smart autocomplete | Query prefix and permitted query history | Suggestions | Lightweight ranker | MRR and privacy |
| AI-028 | Discovery | Voice search | User audio | Search query | Whisper | WER and search relevance |
| AI-029 | Assistant | Video Q&A | Question and authorized transcript chunks | Answer with timestamps | RAG + LLM | Grounding and abstention |
| AI-030 | Assistant | Study notes and explanation | Authorized transcript | Notes and explanations | RAG + LLM | Factuality review |
| AI-031 | Assistant | Quiz generation | Authorized transcript | Questions and answers | RAG + LLM | Answer correctness |
| AI-032 | Moderation | Multimodal safety classification | Text audio frames | Risk and evidence | Text and vision classifiers | Recall/precision and human review |
| AI-033 | Moderation | Abuse and spam detection | Comments and metadata | Risk score | Text classifier | False positive rate |
| AI-034 | Moderation | Duplicate and copyright similarity | Authorized reference media | Similarity candidates | CLIP/audio fingerprint | Precision; no copyright verdict |
| AI-035 | Streaming | Bandwidth and buffering prediction | Playback telemetry | Forecast and risk | Regression model | MAE and rebuffer rate |
| AI-036 | Streaming | Quality selection and prefetch | Forecast and buffer | Suggested rendition/prefetch | Learned policy | QoE vs standard HLS |
| AI-037 | Streaming | Content-aware encoding | Frame complexity | Suggested bitrate | Regression model | Quality vs bitrate benchmark |
| AI-038 | Streaming | Predictive caching | Demand history | Cache candidates | Forecast model | Hit rate vs baseline |
| AI-039 | Security | Bot and fake engagement detection | Aggregated behavior | Risk score | Isolation Forest/classifier | Precision/recall |
| AI-040 | Security | Login and credential abuse detection | Login telemetry | Risk score | Anomaly model | False positives and recall |
| AI-041 | Security | Payment fraud detection | Permitted transaction features | Risk score | Classifier | Precision/recall; no payment authority |
| AI-042 | Security | API abuse detection | Request metrics | Risk score | Anomaly model | Detection delay |
| AI-043 | AIOps | Anomaly detection | Metrics and logs | Anomaly alert | Isolation Forest | Injected failure recall |
| AI-044 | AIOps | Traffic forecasting | Time series | Load forecast | Regression/forecast model | Time-split MAE |
| AI-045 | AIOps | Failure prediction | Metrics and incidents | Risk estimate | Classifier | Recall and lead time |
| AI-046 | AIOps | Scaling recommendations | Forecast and budget | Bounded recommendation | Forecast model | Cost and latency replay |
| AI-047 | AIOps | Database optimization suggestions | Sanitized plans and metrics | Suggested changes | LLM | EXPLAIN review; no automatic DDL |
| AI-048 | AIOps | Cost forecasting | Usage and billing history | Cost estimate | Forecast model | Backtest MAE |
| AI-049 | Admin | Support assistant | Approved product docs | Grounded answer | RAG + LLM | Grounding and escalation |
| AI-050 | Admin | Ticket classification and priority | Support tickets | Category and priority | Text classifier | Macro F1 and urgent recall |
| AI-051 | Admin | Report summarization | Authorized reports | Summary | LLM | Factuality review |
| AI-052 | Admin | Business and natural language analytics | Authorized aggregate views | Answer and evidence | LLM + allowlisted queries | Correctness and access isolation |
| AI-053 | Admin | Root cause assistance | Sanitized logs metrics traces | Hypotheses with evidence | RAG + LLM | Incident replay and human review |

All entries are proposed scope, not delivered. Data-dependent models must demonstrate genuine learned behavior; insufficient data is a blocker, not a completed feature. Creator approves generated metadata; moderation and high-risk actions require review. Full Shorts publishing and live streaming remain unresolved; clip suggestions are included.
