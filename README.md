# FinGuardAI

**Transaction-risk scoring and analyst-review prototype**

FinGuardAI is an experimental full-stack fraud-risk analytics application. It takes tabular transaction data, applies supervised classification and unsupervised anomaly detection, and presents risk scores and review context. The objective is to help analysts prioritize investigation, not to make autonomous payment decisions.

**Status:** functional prototype · research and development only · not production-validated

## What is implemented

| Capability | Implementation today |
|---|---|
| Data preparation | CSV loading, timestamp parsing, numeric and categorical cleanup, temporal and user-level aggregate features |
| Supervised risk scoring | A scikit-learn Random Forest classifier trained on labeled data |
| Anomaly scoring | An Isolation Forest for unusual transaction patterns |
| Inference API | FastAPI health, training, and batch-scoring endpoints |
| Artifact persistence | Local model and preprocessing artifacts using joblib |
| Risk presentation | Combined score, coarse risk label, and descriptive heuristic tags |
| Review experience | React dashboard with CSV upload and scored-results table |

The repository contains a bundled sample CSV with approximately 100,000 data lines. Its provenance, licensing, representativeness, label quality, and independent validation have not been established; dataset size is not an accuracy or production-throughput claim.

The default dashboard cards and the Live Monitoring, Case Management, Insights, Rules Engine, and Settings screens are **demonstration interfaces**. They are not evidence of measured fraud performance, a real event stream, persisted case management, enforced transaction policy, or operational monitoring. Risk tags are heuristic review context, not verified causal explanations. The combined risk score is not a calibrated fraud probability.

## Architecture at a glance

```text
CSV / JSON transaction batch
          |
          v
FastAPI API (backend/main.py)
          |
          v
Feature preparation (data_processing.py)
          |
          +--> Random Forest (when labels available)
          +--> Isolation Forest
          |
          v
Batch scoring + risk labels + review context
          |
          v
React dashboard / results table
```

The present design is a synchronous local prototype. Future designs for asynchronous scoring, durable storage, model governance and event ingestion are documented separately, not described as current infrastructure.

## Repository map

| Path | Purpose |
|---|---|
| [`backend/main.py`](backend/main.py) | FastAPI entry point and current HTTP contract |
| [`backend/data_processing.py`](backend/data_processing.py) | Input loading, feature construction and preprocessing |
| [`backend/fraud_model.py`](backend/fraud_model.py) | Model training, artifact loading and batch inference |
| `backend/sample_data.csv` | Bundled sample transaction dataset; provenance under review |
| `backend/models/` | Serialized prototype artifacts; do not load untrusted artifacts |
| [`frontend/src/components/CSVUploader.jsx`](frontend/src/components/CSVUploader.jsx) | Browser-side CSV parsing and scoring API integration |
| [`frontend/src/pages/Dashboard.jsx`](frontend/src/pages/Dashboard.jsx) | Results view and illustrative dashboard |
| [`docs/SPECIFICATION.md`](docs/SPECIFICATION.md) | Current-state assessment and proposed technical requirements |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Sequenced work, acceptance gates and evidence plan |

## Local development

Use trusted, non-sensitive synthetic or explicitly licensed sample data only. Do not use real customer, payment, card, account, or identity records with this prototype. The current training endpoint and model-artifact lifecycle are not suitable for exposure to an untrusted network.

### Backend

From the repository root:

```bash
cd backend
python -m venv .venv
# Activate the virtual environment for your operating system.
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

- `GET /health` — basic service liveness.
- `POST /train` — prototype training against a trusted local sample CSV; not a secure training-job API.
- `POST /score` — synchronous batch scoring against compatible loaded model artifacts.
- `/docs` — FastAPI's generated interactive API documentation.

The present API assumes compatible inputs and model artifacts. A healthy process does **not** imply model readiness. Running training modifies local model files; use an isolated checkout or disposable working directory when experimenting.

### Frontend

In a separate terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

The CSV uploader currently points to a fixed remote API endpoint in its source. **Before testing uploads**, configure the uploader locally to use your own trusted backend (e.g. `http://127.0.0.1:8000`). Do not send transaction files to the existing remote URL. Making the API base URL configurable is an explicit roadmap item.

Use `npm run build` to check that the frontend bundles. No automated regression suite or reproducible benchmark is currently tracked for this prototype.

## Engineering priorities

1. Establish a defensible evaluation protocol and eliminate train/test leakage and batch-dependent scoring.
2. Make inference validated, reproducible, versioned, auditable and fail-safe.
3. Add durable persistence, authorized analyst review and clear separation of mock vs real results.
4. Benchmark controlled workloads before claiming scalability or adding event-stream infrastructure.

See the [technical specification](docs/SPECIFICATION.md) and [delivery roadmap](docs/ROADMAP.md) for acceptance criteria, proposed metrics, architecture boundaries and implementation sequence.

## Evidence and responsible use

No production transaction volume, deployed customer count, money saved, fraud prevented, validated accuracy, precision, uptime or throughput is claimed. Any future benchmark must state the dataset, split, hardware, model version, commands, observed measurements and limitations. This project is a decision-support research prototype; it is not a substitute for authorized financial controls, investigation, or human judgment.
