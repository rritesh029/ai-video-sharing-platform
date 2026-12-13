# Phase 01 — Cloud & Backend Foundations

Days 1–3 · 30 planned hours · Status: Not started

[Master roadmap](../README.md) | [Requirements](../REQUIREMENTS.md) | [AI requirements](../AI_REQUIREMENTS.md) | [Test plan](../TEST_PLAN.md)

## Entry gate

- [ ] Baseline decisions, access and budget reviewed; do not provision until approved.
- [ ] Read project rules, decisions, HLD, LLD and session state.

## Daily execution

### Day 01 — Cloud and baseline

**Internal working to explain:** Processes, IP, DNS, SSH, VPC, serverful/serverless. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Audit credits and existing resources.
- [ ] initialize GitHub and Codespaces.
- [ ] resolve scope, model licensing and budget decisions.
- [ ] document IAM and shutdown policy.

**Test and verify:** Verify access, remaining credits and no paid-plan upgrade; record unresolved decisions as blockers.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** Foundation / cross-cutting acceptance work.

- [ ] Learner explains the design and verifies the result.

### Day 02 — Java HTTP backend

**Internal working to explain:** JVM, threads, memory pages, sockets, TCP/UDP, HTTP, REST. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Initialize Java 21 Maven Spring Boot.
- [ ] implement health endpoint, DTO validation and exception mapping.
- [ ] inspect request lifecycle.

**Test and verify:** Test valid and invalid requests, concurrent calls and health response.

**Evidence:** commit SHA, cloud test command/output, relevant metrics or screenshots, updated tracker IDs.

**Requirements:** Foundation / cross-cutting acceptance work.

- [ ] Learner explains the design and verifies the result.

### Day 03 — Frontend and public gateway

**Internal working to explain:** HTTP versions, TLS, DNS, reverse proxy, CORS, containers. Trace the request/data lifecycle, identify state and failure boundaries, and explain the tradeoffs before coding.

**Implementation checklist**
- [ ] Integrate assistant-provided React shell.
- [ ] containerize application.
- [ ] configure Nginx and verified free HTTPS hostname.

**Test and verify:** Check browser API calls, TLS, CORS and container restart; record hostname blocker if unavailable.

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
