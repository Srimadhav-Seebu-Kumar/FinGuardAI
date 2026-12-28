# FinGuardAI — Delivery roadmap

**Status:** planned work, not implementation evidence.  
**Baseline:** 28 December 2026 repository audit.  
**Companion:** [Technical specification](SPECIFICATION.md)

The priority is a trustworthy, demonstrable risk-scoring system rather than adding feature breadth or claiming inflated statistics. Each milestone is independently reviewable; later phases start only after earlier gates pass. No dates, production performance, deployment, customer impact or fraud savings are promised.

## Milestone overview

| Phase | Outcome | Priority | Status |
|---|---|---|---|
| 0 | Reproducible data and honest baseline | P0 | Planned |
| 1 | Leakage-resistant and stable model pipeline | P0 | Planned |
| 2 | Secure versioned inference contract | P0 | Planned |
| 3 | Durable batch processing and analyst workflow | P1 | Planned |
| 4 | Measured reliability, performance and demo evidence | P1 | Planned |
| 5 | Optional event ingestion and operating controls | P2 | Conditional |
| 6 | Optional deployment assessment | P2 | Conditional |

## Phase 0 — Baseline and repository hygiene

**Problem:** The repository has a sample dataset and local artifacts, but no independently reproducible evidence, established dataset provenance, or CI regression gate.

- [ ] Document dataset schema, rights, origin, label meaning, temporal coverage, missingness and class balance; generate an immutable manifest and digest.
- [ ] If provenance is unknown, create an explicitly synthetic reproducible dataset generator and use it for default validation.
- [ ] Pin supported Python and Node environment/dependencies; document local development, environment configuration and clean rebuild.
- [ ] Add a small synthetic fixture and automated test entry point, with isolated test artifacts and no network reliance.
- [ ] Remove or distinguish hardcoded demonstration metrics in UI; add a clearly visible demo label.
- [ ] Record a baseline run with limitations, not a claim of validated production performance.

**Exit evidence:** clean setup from documented commands; fixture-driven backend test and frontend build in CI; provenance manifest; baseline report explicitly stating the known evaluation limitations. No real customer data.

## Phase 1 — Model correctness and evaluation

**Problem:** Whole-dataset preprocessing, non-point-in-time entity aggregates and per-request score normalization undermine reliability and comparability.

- [ ] Define a typed schema, allowlisted feature contract and explicit unavailable/missing-data semantics.
- [ ] Create a time-aware train/validation/test protocol; assess grouped/new-entity generalization and label maturity.
- [ ] Implement strictly prior-observation features and fit transforms on training data only.
- [ ] Fix score scale at model publication; ensure scoring is stable across request batch composition and order.
- [ ] Establish simple baseline models and compare Random Forest/Isolation Forest under identical splits; do not add complexity without measured evidence.
- [ ] Report PR-AUC, ROC-AUC, confusion matrix, workload/false-positive cost trade-offs, calibration and uncertainty with class prevalence.
- [ ] Clearly separate supervised model probability, anomaly evidence and review annotations; heuristic context is not causal explanation.
- [ ] Define a conservative unavailable/error result for invalid records, incompatible artifacts and inference faults.

**Exit evidence:** unit tests demonstrate leakage boundaries, score invariance and safe failure; repeatable held-out evaluation with documented grouping, split boundaries, metrics and uncertainty. A candidate must satisfy a predeclared review-capacity constraint and improve or justify a trade-off against baseline. No guessed accuracy target.

## Phase 2 — Safe API and model governance

- [ ] Introduce validated, versioned transaction and score contracts through FastAPI/OpenAPI.
- [ ] Separate liveness from readiness; verify active model/schema compatibility.
- [ ] Move training out of the untrusted request path; use an authorized operator workflow with controlled file access.
- [ ] Configure API base URL and allowed origins; restrict service to trusted local development during prototype stage.
- [ ] Add immutable model/transform versions, manifests, checksums, evaluation provenance, atomic promotion and rollback.
- [ ] Enforce bounded request size, timeouts, explicit per-record outcomes, rate limits, safe error messages and correlation IDs.
- [ ] Add authentication and role authorization tests for operator vs analyst actions; redact sensitive fields from logs.

**Exit evidence:** published contract and validation tests, clean isolated artifact training + serving, safe failure tests, version promotion/rollback exercised. Frontend uses environment-controlled trusted endpoint, not a hardcoded remote URL.

## Phase 3 — Persistent workflow and useful UI

Start with a modular service and PostgreSQL; adopt a durable worker queue only where asynchronous batch requirements justify it.

- [ ] Introduce versioned schema migrations for dataset manifests, model metadata, batch jobs, assessments, case records and append-only audit events.
- [ ] Define idempotency and transactional reconciliation; duplicate events and retries cannot duplicate persisted assessment/case outcomes.
- [ ] Implement bounded synchronous scoring and asynchronous batch progress/results with stable pagination.
- [ ] Implement authorized case creation, assignment, review evidence, disposition, concurrency-safe status updates and audit trace.
- [ ] Replace sample case/monitoring/dashboard interfaces with actual persisted metrics and status; always label synthetic/demo data.
- [ ] Add data retention and authorized deletion paths, privacy-minimizing storage, tenant scoping where introduced, and audit protections.
- [ ] Test interrupted processing, invalid rows, unavailable DB, duplicated jobs, model readiness failures and unauthorized access.
- [ ] Provide mobile/desktop accessible tables, filter/pagination, loading/error/empty states and an end-to-end demo path.

**Exit evidence:** synthetic CSV upload through UI to durable scored rows, review decision and audit trace; exact reconciliation of accepted/rejected/scored records; no duplicates or silent loss on retry; authorization and recovery tests. All cards and case rows read actual traceable data or conspicuously marked fixtures.

## Phase 4 — Benchmark and evidence package

- [ ] Define controlled local machine/container hardware, dependency versions, commit, dataset digest and fixed artifact version.
- [ ] Run synthetic workloads of 1k, 10k and 100k data rows; compare batch sizes and concurrent clients without using sensitive data.
- [ ] Capture request latency percentiles, throughput, peak memory, error count and rejection reasons; report cold/warm start and run-to-run uncertainty.
- [ ] Measure no duplicate/drop outcomes during retry/restart scenarios and record limitations.
- [ ] Rerun ML evaluation on the agreed holdout and compare against a baseline with denominator, prevalence and uncertainty.
- [ ] Build a reproducible demonstration around ingestion, scoring, queue review, model traceability and failure recovery.
- [ ] Store aggregate benchmark logs and README evidence links; no raw identifiable rows or confidential deployment details.

**Exit evidence:** CI and isolated integration tests pass, benchmark artifacts can be reproduced by another engineer, numerical claims are traceable to artifacts and conditions. The specification contains proposed performance goals; replace them with results only after a measured run.

### Evidence template

For every reported result, capture:

| Field | Example of required detail (not a result) |
|---|---|
| Capability | Batch-score durability, classification evaluation, or UI workflow |
| Commit and model | Git SHA, immutable artifact version and configuration |
| Dataset | Manifest, row count, synthetic/authorized designation, digest, split |
| Environment | OS/runtime, CPU/RAM, container config, dependency versions |
| Command | Exact reproducible command or fixture ID |
| Measurement | Numerator/denominator, unit, baselines, latency percentiles or model metrics |
| Outcome | Pass or failure; visible observed error; raw aggregate artifact reference |
| Scope | Test-only versus independently evaluated real deployment; known limitations |

Use this package to demonstrate engineering scope and measured technical outcomes; do not claim actual financial loss prevented, customer adoption, or production accuracy without authorized evidence.

## Phase 5 — Optional controlled stream ingestion

Conditional on Phase 4 showing the need for event-stream processing. Begin with a local synthetic event generator and isolated integration environment, not external transaction feeds.

- [ ] Define typed event schemas, stable source-specific event IDs and ingestion timestamps.
- [ ] Add durable queue/stream adapter, bounded buffering and backpressure.
- [ ] Design checkpointing and idempotent replay, out-of-order/late-event handling and quarantine for invalid data.
- [ ] Test worker failure, replay consistency, duplicate delivery, restart and backlog recovery.
- [ ] Add aggregate health and lag metrics in actual monitoring view.
- [ ] Keep operator-controlled review and audit boundaries; no automated payment decisions.

**Exit evidence:** replay of a reproducible synthetic stream reconciles source events and results with no silent record loss, duplicate case creation or hidden unavailable assessments. Throughput and lag are measured, not marketing figures.

## Phase 6 — Optional deployment readiness

Conditional on explicit project-owner authorization, security/privacy review, dataset rights and approved operating scope.

- [ ] Containerize components; document reproducible independent local/staging deployment and isolated test databases.
- [ ] Establish secrets handling, encrypted persistence, access boundaries, incident/rollback process, backup/restore and retention testing.
- [ ] Assess legal, financial and model-risk obligations with qualified reviewers before any real-data pilot.
- [ ] Run security assessment and operational recovery rehearsal; preserve human decision authority.
- [ ] document deployment health checks, costs and measured service objectives; do not present staging as customer production.

**Exit evidence:** approved staging scope, reproducible release, recovery evidence and reviewed limitations; no production or pilot claim without explicit verified confirmation.

## First implementation PRs

| Sequence | Recommended scope |
|---|---|
| PR 1 | Dataset manifest, reproducible synthetic fixtures, minimal test harness and dependency lock |
| PR 2 | Leakage-safe data split/features, train-only transforms and held-out evaluation harness |
| PR 3 | Fixed score semantics, explicit errors, inference contract and model artifact versioning |
| PR 4 | API access controls, limits, configuration, readiness and audit test suite |
| PR 5 | Durable batches, idempotency, case lifecycle, pagination and UI integration |
| PR 6 | Reproducible benchmark runner, aggregate evidence report, resilience tests, demo guide |

Each PR should update the relevant test suite and evidence, keep secrets and raw sensitive data out of version control and clearly disclose any outstanding limitations. Mark roadmap checkboxes complete only when the corresponding implementation is merged and its exit evidence is available.
