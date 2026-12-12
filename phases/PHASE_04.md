# Phase 04 — AI Video Intelligence & Search

Days 12–16 · 50 planned hours · Status: Not started

[Master roadmap](README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Phase 03 evidence reviewed; blocking dependencies resolved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 12 — AI service foundation

**Internal working to explain:** Training/inference, tensors, quantization, CPU/GPU. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Build private FastAPI interface and async AI job contract.
- [ ] benchmark candidate models.
- [ ] record version/license and resource caps.

**Test and verify:** Test timeout, malformed output, model load and fallback; reject unapproved models.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** Foundation / cross-cutting acceptance work.

- [ ] Learner explains the design and verifies the result.

### Day 13 — Speech and captions

**Internal working to explain:** ASR, tokenization, timestamp alignment, translation. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Extract audio.
- [ ] run speech model.
- [ ] store transcript and WebVTT.
- [ ] translate captions.
- [ ] integrate caption UI.

**Test and verify:** Measure WER, alignment and bilingual review; test silent audio.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-19, AI-001, AI-002, AI-009.

- [ ] Learner explains the design and verifies the result.

### Day 14 — Computer vision

**Internal working to explain:** Frame sampling, OCR, embeddings, classification. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Run scene, object, OCR and category models.
- [ ] rank thumbnail frames.
- [ ] persist evidence.

**Test and verify:** Evaluate labeled frames, boundary F1, character error and thumbnail relevance.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** AI-003, AI-004, AI-005, AI-008, AI-010.

- [ ] Learner explains the design and verifies the result.

### Day 15 — Generative creator metadata

**Internal working to explain:** LLM context, prompts, structured output, grounding. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Generate summaries, chapters, titles, descriptions and tags.
- [ ] require creator approval.

**Test and verify:** Check factuality, timestamp bounds, invalid output and prompt injection.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** AI-006, AI-007, AI-011, AI-012, AI-013.

- [ ] Learner explains the design and verifies the result.

### Day 16 — Semantic search

**Internal working to explain:** Cosine similarity, HNSW, inverted indexes, ranking. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Store transcript/frame embeddings in pgvector.
- [ ] combine authorized search candidates.
- [ ] implement voice and autocomplete.

**Test and verify:** Measure Recall@K, MRR, WER and timestamp relevance; test private-video isolation.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** F-10, AI-025, AI-026, AI-027, AI-028.

- [ ] Learner explains the design and verifies the result.

## Requirement traceability

| ID | Requirement | Evaluation / status |
|---|---|---|
| AI-001 | Speech recognition and language detection | Word error rate on labeled multilingual clips; pending |
| AI-002 | Automatic captions | Timestamp alignment and caption review; pending |
| AI-003 | Scene detection | Boundary F1 on labeled clips; pending |
| AI-004 | Object recognition | Precision/recall on labeled frames; pending |
| AI-005 | OCR | Character error rate; pending |
| AI-006 | Summaries | Human factuality review; pending |
| AI-007 | Chapters | Valid timestamps and relevance; pending |
| AI-008 | Thumbnail selection | Human relevance ranking; pending |
| AI-009 | Subtitle translation | Bilingual review and alignment; pending |
| AI-010 | Category classification | Macro F1; pending |
| AI-011 | Title suggestions | Grounding and creator approval; pending |
| AI-012 | Description generation | Grounding and creator approval; pending |
| AI-013 | Tags and SEO | Precision and relevance; pending |
| AI-025 | Semantic and multilingual search | Recall@K by language; pending |
| AI-026 | Timestamp and visual search | Timestamp relevance; pending |
| AI-027 | Smart autocomplete | MRR and privacy; pending |
| AI-028 | Voice search | WER and search relevance; pending |
| F-10 | Search: videos, channels, filters, sorting | See baseline test plan; pending |
| F-19 | Accessibility: captions, keyboard, responsive | See baseline test plan; pending |

## Exit gate

- [ ] All daily outputs integrated in the actual product.
- [ ] Positive, negative and relevant failure tests recorded in TEST_REPORT.md.
- [ ] Update PROGRESS.md and applicable SYLLABUS, DSA, SQL and AI_ML trackers with evidence.
- [ ] Record actual cloud costs, model versions/licenses where applicable, defects and decisions.
- [ ] Commit changes and update SESSION_STATE.md with next exact task.
- [ ] Learner confirms completion; unresolved requirements remain pending.
