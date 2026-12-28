# FinGuardAI — Technical specification

**Document status:** proposed implementation specification; current-state findings are labeled explicitly.  
**Scope:** a reproducible fraud-risk research and analyst decision-support system using authorized synthetic or licensed data.  
**Baseline:** repository implementation audited 28 December 2026. No benchmark was executed for this documentation update.

## 1. Problem and product boundaries

Transaction analysts need to identify exceptional events without overwhelming the review queue or silently treating incomplete data as safe. FinGuardAI aims to combine explainable ML-assisted triage with reliable ingestion, stable scoring, traceable evidence and human review. A suspicious score is an investigation signal, not evidence of fraud or a payment decision.

### Goals

- Accept validated transaction data, preserving schema and provenance information.
- Produce repeatable, interpretable risk assessments tied to a specific model, data snapshot and policy version.
- Demonstrate measured performance under transparent offline and synthetic workloads.
- Provide an authorized analyst workflow that records assignments, evidence, disposition and corrections.
- Distinguish model scores, rule annotations, human decisions and demonstration data.

### Non-goals

- Autonomous blocking, financial advice, regulatory compliance certification or real customer deployment.
- Fraud prevention savings, live traffic volume or accuracy claims without independent evidence.
- Collecting raw payment card numbers, passwords, bank credentials or identity documents.
- Publishing sensitive datasets, internal decision thresholds, exploitable evaluation details, or customer attributes.
- Building distributed streaming before correctness, auditability and basic persistence are established.

## 2. Current implementation and gaps

| Area | Current code or observation | Required change |
|---|---|---|
| Input | CSV loader; JSON rows as arbitrary dictionaries; browser CSV parsing | Enforce versioned typed schema and limits, quarantine invalid rows |
| Features | Temporal fields and per-user aggregates computed from supplied rows | Point-in-time features and stable train/serve contract |
| Training | Random Forest with class weighting and Isolation Forest; local joblib artifacts | Reproducible training job, train-only transforms, calibrated evaluation |
| Evaluation | Stratified random holdout, ROC-AUC and classification report for labeled data | Time-aware and entity-aware validation, PR-AUC, operating-point and uncertainty reporting |
| Scoring | Synchronous FastAPI batch endpoint with combined score and tags | Stable score semantics, explicit missingness/error states, model version |
| State | Local model files; no durable transaction or case storage | Model registry, batch status and audit journal |
| Frontend | CSV scoring results; other pages use illustrative content | Configurable backend and actual persisted data, with visible demo/live distinction |
| Security | Local-development assumptions, no established authentication/authorization | Authentication, role checks, trusted input/artifact allowlists, safe logging |
| Delivery | Runtime dependencies and Vite build scripts; no tracked regression or benchmark suite | Locked dependencies, CI, reproducible test/benchmark entry points |

Current evidence:

- [HTTP service](../backend/main.py)
- [Features and split](../backend/data_processing.py)
- [Training and inference](../backend/fraud_model.py)
- [CSV dashboard](../frontend/src/components/CSVUploader.jsx)
- [Illustrative monitoring UI](../frontend/src/pages/LiveMonitoring.jsx)

### Critical correctness issues (P0)

- Preprocessing is fitted to the entire labeled dataset before the train/test split; reported holdout scores therefore cannot be relied on as independent estimates.
- User-level aggregate features are computed from the entire supplied frame, including unrelated or later records; this introduces point-in-time leakage in evaluation and a train/serve mismatch.
- The unsupervised score is rescaled within the request batch, so the same record can obtain a different combined risk score with different batch composition.
- Missing outputs and malformed input can be coerced to default numeric values rather than being explicitly represented as unavailable.
- Model artifacts are overwritten in place; there is no atomic version promotion or validated compatibility manifest.
- Static dashboard and monitoring figures must never be interpreted as measured business or model results.

The first milestone must resolve these issues before optimizing a model or presenting a performance claim.

## 3. Target architecture (not implemented)

```mermaid
flowchart LR
    I[Authorized CSV or typed batch] --> V[Validation and provenance]
    V --> J[Batch/job state]
    V --> F[Point-in-time feature pipeline]
    F --> S[Versioned scoring service]
    R[(Model registry)] --> S
    S --> P[Scores and review context]
    P --> D[(Durable results and audit)]
    J --> D
    D --> U[Authorized analyst UI]
    U --> A[Review and disposition]
    A --> D
    H[Offline training/evaluation] --> R
```

Logical components can start in a modular FastAPI application and PostgreSQL instance rather than separate distributed services. Split the training worker, queue, and stream ingestion only when measured workload constraints justify it. The architecture favors explicit data flow and isolated failure handling over premature scale.

### Proposed data model

| Entity | Required fields / invariants |
|---|---|
| Dataset snapshot | immutable digest, origin, license/permission, creation timestamp, schema version, label definition, retention policy; unacceptable or unknown data is quarantined |
| Transaction event | opaque event_id, source_id, event_time, ingestion_time, typed amount/currency metadata, pseudonymous subject token; unique (source_id, event_id) |
| Feature snapshot | event_id, feature_schema_version, as_of time, missing/quality flags, snapshot digest; no future information |
| Model version | immutable artifact digest, preprocessor digest, dataset digest, split ID, evaluation report, fixed transform/calibration metadata, status; only approved artifacts active |
| Scoring job | job ID, idempotency key, tenant, model version, counts accepted/rejected/scored, state, timestamps; terminal state explicit |
| Risk assessment | event_id, score_version, model/version IDs, availability, component scores, decision-policy version, reason provenance, scored_at; immutable historical record |
| Review case | assessment reference, assignee, state, human disposition, reason, revision; optimistic concurrency |
| Audit event | timestamp, actor, action, object ID, outcome, correlation ID, version references; append-only, restricted access |

Use database uniqueness constraints and transactions rather than relying on client-side duplicate checks. Preserve event and model history; apply retention and deletion requirements to eligible data without logging sensitive payloads.

## 4. Data quality, privacy and evaluation contract

### 4.1 Dataset governance

Every training and benchmark dataset must have a manifest stating: source, license or explicit authorization, synthetic designation where applicable, generation or acquisition procedure, row count, schema, missingness summary, class distribution, time coverage, duplicates, label meaning and delay, known biases, digest and retention. Do not infer provenance solely from a bundled CSV. Do not include real personal or financial identifiers in repository artifacts.

Input features are allowlisted. Normalize currency and timestamp conventions; distinguish missing, malformed, unseen and valid values. Define an explicit cold-start representation for unknown subjects. Opaque identifiers are join keys rather than model features unless robust evidence justifies inclusion.

### 4.2 Leakage-resistant validation

1. Validate the snapshot and deduplicate before partitioning.
2. Establish an untouched test interval, an earlier validation interval and an earlier training interval. Record exact boundaries and label maturity requirements; if timestamps are unsuitable, mark the dataset limited and use a documented entity-grouped split.
3. Use grouped or purged evaluations where repeated subject observations, delayed labels or overlapping histories may inflate performance. Report held-out/new-entity and recurring-entity behavior separately if possible.
4. Derive entity summaries using only observations available strictly before the prediction timestamp. Do not derive per-user aggregates from future rows or the current batch.
5. Fit preprocessing, imputers, encoders and estimators on training only. Select models, transform parameters, calibration and policy operating points using validation only. Evaluate the chosen candidate on the untouched test set once.
6. Compare with documented simple baselines under identical splits; retain the baseline when a more complex model does not demonstrate value.
7. Publish aggregate metrics and cohort uncertainty only; avoid revealing sensitive decision parameters or raw transaction examples.

### 4.3 Metrics and interpretation

Report class prevalence, PR-AUC (average precision), ROC-AUC as secondary, precision, recall, F1, false-positive rate, false-negative rate, calibration diagnostics (Brier score and reliability plot), confusion matrix and alerts per 1,000 transactions. Use bootstrapped confidence intervals appropriate to the grouping structure. Report support counts and uncertainty for relevant, non-sensitive cohorts; do not overinterpret small populations.

Evaluate review workload and false-positive burden at an approved operating point, explicitly incorporating analyst capacity, the relative costs of missed fraud and unnecessary review, and label uncertainty. A proposed cost model is:

```text
review_cost = false_positive_count × cost_per_unnecessary_review
              + false_negative_count × estimated_missed_event_cost
              + review_count × operational_review_cost
```

Cost assumptions are scenario inputs, not realized savings or verified loss estimates. When validated labels are absent, use unsupervised stability and review sampling; do not claim classification performance. Proposed acceptance is superiority to a documented baseline on a primary agreed metric without violating the predeclared review-capacity or false-positive constraints. No numeric ML performance promise is made before evidence.

### 4.4 Score and explanation semantics

Keep the calibrated supervised probability, unsupervised anomaly evidence and policy decision separate. Anomaly transforms are fixed at model publication, not recomputed relative to incoming batch peers. Scores must be invariant to row order and batch membership given the same features, model and policy. A score unavailable due to invalid input or a model failure must be visibly unavailable, never silently rendered as low risk.

Explanation metadata records source (model attribution, descriptive heuristic, or human note), feature version, supported reason code and uncertainty. Do not claim causal explanations from static tags. Unsupported explanations are omitted or labeled; sensitive policy details remain appropriately access-controlled.

## 5. Proposed service contracts and reliability

The following contract sketch is a migration target, not the present API.

| Endpoint | Contract |
|---|---|
| GET /health/live | process liveness only |
| GET /health/ready | compatible approved model and required dependencies available |
| POST /v1/score | authenticated schema-validated bounded synchronous scoring; explicit per-record outcomes |
| POST /v1/batches | submit bounded asynchronous job, return job ID and accepted/rejected counts |
| GET /v1/batches/{id} | authorized progress/error/terminal state |
| GET /v1/batches/{id}/results | stable cursor pagination and safe filters |
| GET /v1/cases | authorized paginated review queue |
| PATCH /v1/cases/{id} | permitted transition with version precondition, actor and reason |
| GET /v1/models/active | safe version and evidence metadata |
| POST /v1/admin/model-promotions | privileged approved artifact promotion and audit record |

Use OpenAPI/Pydantic contracts with versioned enums for input and statuses. Separate infrastructure errors (retryable) from invalid records (not retryable without changes). Rate/size limits, timeouts and authentication must be explicit; return a request/correlation ID. Training is an offline operator/worker action, not public arbitrary-path execution.

### Batch lifecycle

```text
accepted -> validating -> queued -> scoring -> completed
                                      |       or completed_with_rejections
                                      +-----> failed (retryable or terminal reason)
```

A duplicate submission with the same tenant-scoped idempotency key and content digest returns the original job; mismatched content is a conflict. Worker retries must not duplicate durable outcomes or review cases. Partial failure preserves successfully committed, traceable results. A failed inference is not a financial approval. When a dependency is unavailable, readiness fails and the review workflow records the unavailable state.

### Model lifecycle

- Training writes a new artifact set and manifest to a temporary location.
- Validate version/schema checksums and evaluation acceptance before approval.
- Promote atomically to active; scoring requests capture a consistent model reference for their duration.
- Maintain a prior approved version for rollback; historical assessments keep original context.
- Never deserialize externally supplied untrusted model files. Use controlled artifacts, least-privilege storage and reproducible dependency versions.

## 6. Analyst experience and observability

Implement role-aware review views backed by durable results: batch progress, invalid-row summaries, score availability, filter/pagination, case assignment, review evidence, comments and dispositions. Display model/data provenance and timestamps prominently. Mock mode must carry a persistent banner and must not mix with verified operational metrics.

The first UI slice should be upload -> status -> scored results -> case review -> audit trace, not a large set of decorative tabs. Replace illustrative dashboard cards with computed aggregates that include time range, dataset, model version and label availability. Status labels clearly distinguish simulation from persisted data. Provide keyboard access, loading/error/empty states and constrained table rendering; no secrets in browser storage.

Structured service telemetry should include aggregate request count, error class, latency percentiles, accepted/rejected records, queue age, model version, unknown feature rate and data drift indicator. Protect labels and identifiers; never log transaction contents, payment credentials, or raw personal data. Monitor model drift and outcome quality only when labels are mature; alert operators to investigate rather than silently changing policy.

## 7. Security and resilience acceptance

- Authentication and least-privilege roles: analyst, reviewer and operator/admin; explicit cross-tenant authorization tests where multi-tenancy is introduced.
- Input schema, file-type/content checks, file/batch limits, timeouts and trusted local data/artifact path constraints.
- Configured origins, safe error messages, secret references and no sensitive default values.
- Encryption and retention controls appropriate to any authorized persisted dataset; access and deletion audit trails with minimization.
- Review and model-promotion audit events cannot be silently overwritten.
- Recovery exercises: duplicate batch, interruption/retry, malformed rows, missing artifact, version mismatch, DB/worker outage, stale status, rollback and unauthorized access.
- No production exposure or integration with real payment systems until a separately approved security/privacy assessment and operator review.

## 8. Test and benchmark protocol

### Test layers

- Unit: schema validation, time-aware features, train-only transform boundary, score invariance, invalid/missing inputs, deterministic artifacts where applicable, policy interpretation.
- Integration: trusted sample scoring, artifact manifests/promotion/rollback, auth/tenant boundaries, DB uniqueness, batch retry, audit/case transitions and recovery.
- Contract: API request/response schemas, pagination semantics, backwards compatibility.
- UI: authentic mock/live labels, upload status, failure recovery, pagination and analyst review flow.
- CI: pinned Python and Node dependencies, lint/type checks where adopted, focused tests, integration tests with isolated fixtures, frontend build, documented reproducible commands. No network or production dependency required for default tests.

### Performance protocol and proposed engineering targets

All figures below are **proposed goals to measure and revisit after baseline**, not demonstrated capacity. Run in a documented local VM/container on fixed hardware; use authorized synthetic datasets of 1k, 10k and 100k rows and disclose class prevalence, concurrency and payload sizes. Record cold and warm start separately. Use fixed seeds, warm-up, repeated runs (at least three), CPU/memory sampling and a stable model artifact. Compare identical contracts/model versions; report failures as well as successful calls.

| Scenario | Proposed measurement / acceptance |
|---|---|
| 100 single-row requests | p95 response under 500 ms on documented local hardware, zero unexpected errors, fixed model |
| 1k-row synchronous benchmark | throughput, p50/p95 and peak resident memory; no record loss or duplicate outcomes; bounded configured request size |
| 10k/100k asynchronous batch | throughput and completion time, bounded memory, exact accepted/rejected/scored reconciliation |
| 25 concurrent synthetic clients | report latency, throughput and errors; all acknowledged jobs reconciled, no silent data loss |
| Retry & restart mid-batch | no duplicate persisted results/cases, successful recovery or explicit terminal error |
| Stable scoring | same valid input and feature snapshot yields same assessment within declared numeric tolerance across batch sizes/order |

A failed target requires investigation and a recorded decision (optimize, adjust an evidence-based limit, or defer); do not quietly exclude errors. For each run store commit, environment versions, machine specs, data generator/digest and config, command, raw aggregate result JSON/CSV, summary and limitations. Review benchmarks before any portfolio claim. A comparison must report baseline and candidate results with denominator and test conditions. Separate research metric validation from software throughput and end-user business impact.

## 9. Delivery gates

1. **Correctness gate:** data manifest, leakage-resistant split and features, stable scoring, testable failure states; honest baseline report.
2. **Contract gate:** versioned artifacts, typed API, access controls, bounded requests and CI.
3. **Workflow gate:** persisted batch results, review cases, audit events, real non-mock UI and recovery tests.
4. **Evidence gate:** reproducible load + ML evaluation, regression reports, reviewed limitations, demonstration recording or sandbox instructions.
5. **Optional streaming:** only if batch evidence demonstrates need; use durable event IDs, bounded queues, checkpoint/retry semantics and replay tests. No live payment integration by default.

See [ROADMAP.md](ROADMAP.md) for sequencing. Each milestone remains planned until merged code and reproducible evidence satisfy its gate.
