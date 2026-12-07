# RBAC-to-ABAC Miner

**Supervised Learning-Based Approach for Mining ABAC Rules from Existing RBAC-Enabled Systems**

An end-to-end access-control migration prototype that learns human-readable Attribute-Based Access Control (ABAC) policies from existing Role-Based Access Control (RBAC) configurations. The platform combines a FastAPI ML pipeline, a standalone policy optimisation & validation engine, strict Pydantic v2 API contracts, and a React + Vite studio for interactive review and policy export.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Running the End-to-End Demo](#running-the-end-to-end-demo)
- [API Reference](#api-reference)
- [Sample Datasets](#sample-datasets)
- [Testing & Governance](#testing--governance)
- [Scope & Limitations](#scope--limitations)
- [Documentation](#documentation)
- [Team & Ownership](#team--ownership)

---

## Problem Statement

As organisations grow, Role-Based Access Control (RBAC) suffers from role explosion and becomes difficult to audit and maintain. Attribute-Based Access Control (ABAC) provides fine-grained, scalable authorisation based on user and resource attributes, but authoring ABAC policies manually from legacy RBAC state is slow and error-prone.

**RBAC-to-ABAC Miner** automates this transition by reconstructing the RBAC authorisation matrix, training supervised classifiers on attribute-joined access tuples, extracting interpretable permit rules from a Decision Tree, optimising those rules, and validating them against the full RBAC matrix before administrator sign-off.

---

## Key Features

- **RBAC Ingestion & Validation**: Imports six relational CSV tables (`users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `resources`), validates schemas and referential integrity, and computes the RBAC authorisation relation.
- **Leakage-Free ML Pipeline**: Builds positive ($S^+$) and sampled negative ($S^-$) authorisation datasets, performs stratified train/test splits with train-only encoding, and trains **Decision Tree**, **Random Forest**, and **Gradient Boosting** models with cross-validation.
- **Interpretable Rule Extraction**: Converts Decision Tree permit paths into structured `ABACRule` predicates (`user.*` and `resource.*` conditions) filtered by support and confidence thresholds.
- **Policy Optimisation Engine**: Merges overlapping rules, generalises conditions, and prunes redundant rules via `policy_engine` while preserving fidelity.
- **Vectorised Full-Matrix Validation**: Evaluates candidate and optimised policies across the complete RBAC access matrix using **Precision**, **Recall**, **F1**, **Over-Privilege Rate (OPR)**, **Under-Privilege Rate (UPR)**, **Rule Count**, and **Weighted Structural Complexity (WSC)**.
- **Human-in-the-Loop Governance & Export**: Tracks rule lifecycle (`candidate` -> `optimised` -> `approved` / `rejected` / `edited`) and exports **JSON** or **XACML-style** policies exclusively for approved rules (returning HTTP `409` if zero rules are approved).
- **Interactive Web Studio**: 8-page React interface (`Upload`, `Dataset`, `Training`, `Models`, `Rules`, `Metrics`, `Review`, `Export`) with Recharts visualisations and support for both live API and mock modes.

---

## System Architecture

```text
+-----------------------------------+
|   Frontend Studio (React + Vite)  |   frontend/
+-----------------+-----------------+
                  |  REST JSON (/api/v1, Pydantic contracts)
+-----------------v-----------------+
|     FastAPI Backend & Services    |   backend/api/ -> backend/services/
+---+-------------+-------------+---+
    |             |             |
    v             v             v
data_pipeline   ml_engine   policy_engine
(backend/)      (backend/)  (policy_engine/)
    |
    v
data_engineering.data_validation (data_engineering/)

Shared Source of Truth: shared/schemas/contracts.py
```

### Module Boundaries

- `frontend` consumes `backend/api` (or `shared/sample_responses/` in mock mode).
- `backend/api` -> `backend/services` -> `data_pipeline`, `ml_engine`, `policy_engine`.
- `policy_engine` and `data_engineering` depend only on `shared` (never on `backend`).

For full architectural details, see [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md).

---

## Repository Structure

```text
rbac-to-abac-miner/
├── backend/                  # FastAPI app, REST routers, services, data_pipeline, ml_engine
├── frontend/                 # React 19 + Vite + Tailwind CSS + Recharts web studio
├── policy_engine/            # Rule merger, generalizer, pruner, vectorised validator, exporter
├── data_engineering/         # Sample datasets, data validation checks, test scenarios
├── shared/                   # Canonical Pydantic v2 contracts, API specs, sample JSON responses
├── tests/                    # Cross-module API, dataset, and end-to-end integration tests
├── config/                   # Model hyperparameters, thresholds, and random seeds
├── docs/                     # Architecture, module specs, team guides, presentation guide
├── scripts/                  # Demo runners, dataset generators, governance validator
├── PROJECT_RULES.json        # Machine-readable governance, ownership, and API standards
├── PROJECT_ARCHITECTURE.md   # Seven-layer pipeline and module dependency specification
├── DEVELOPMENT.md            # Branching, commit conventions, PR, and release workflow
└── ROADMAP.md                # 12-milestone delivery plan and progress tracker
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Backend & API** | Python 3.9+, FastAPI, Uvicorn, Pydantic v2, Joblib |
| **Data & Machine Learning** | Pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn, SHAP |
| **Visualisation & Reporting** | Matplotlib, Seaborn, Graphviz |
| **Frontend Studio** | React 19, React Router 7, Vite 7, Tailwind CSS 4, Recharts 3 |
| **Testing & Quality** | Pytest, HTTPX, Vitest, Testing Library, GitHub Actions CI |

---

## Getting Started

### Prerequisites

- **Python** 3.9+ (CI runs on Python 3.11)
- **Node.js** 20+ and **npm**

### 1. Clone the Repository

```bash
git clone https://github.com/Jayedshaikh/Final_year_project_2026.git
cd Final_year_project_2026/rbac-to-abac-miner
```

### 2. Set Up the Python Environment

```bash
# Create and activate a virtual environment
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# Install backend + ML + test dependencies
pip install -r backend/requirements.txt
```

> **Minimal environments:** If you only need governance validation and shared contracts, install `requirements-base.txt`. For `policy_engine` only, install `policy_engine/requirements.txt`.

### 3. Set Up the Frontend

```bash
cd frontend
npm install
cd ..
```

### 4. Run the Application Locally

Start the FastAPI backend (from `rbac-to-abac-miner/`):

```bash
uvicorn backend.app.main:app --reload --port 8000
```

- Interactive Swagger API docs: `http://localhost:8000/docs`
- ReDoc API reference: `http://localhost:8000/redoc`
- Health check: `http://localhost:8000/health`
- Optional stub mode (serves `shared/sample_responses/`): set `BACKEND_STUBS=true`

Start the React frontend in a second terminal:

```bash
cd frontend
npm run dev
```

- Web Studio URL: `http://localhost:5173`

---

## Running the End-to-End Demo

Run the complete 9-step pipeline (upload -> authorisation matrix -> model training -> comparison -> rule extraction -> optimisation -> validation -> approval -> JSON export) without starting an external server:

```bash
python scripts/run_demo.py --inline
```

To run against a live backend on `http://localhost:8000`:

```bash
python scripts/run_demo.py
```

To benchmark the full pipeline inline across all available datasets (`small`, `hospital`, `university`, `fintech`):

```bash
python scripts/test_pipeline.py
```

---

## API Reference

All application endpoints are versioned under `/api/v1` and strictly conform to `shared/schemas/contracts.py`:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Service health check |
| `POST` | `/api/v1/datasets/upload` | Upload & validate 6 RBAC CSV files |
| `GET` | `/api/v1/datasets/{dataset_id}/authorisation` | Compute RBAC authorisation matrix & density |
| `POST` | `/api/v1/training/run` | Train & evaluate DT, RF, and GB models |
| `GET` | `/api/v1/training/{run_id}/comparison` | Retrieve model comparison metrics |
| `GET` | `/api/v1/training/{run_id}/rules` | Retrieve extracted Decision Tree ABAC rules |
| `POST` | `/api/v1/policies/optimise/{run_id}` | Merge, generalise, and prune extracted rules |
| `GET` | `/api/v1/policies/{policy_id}/validation` | Validate policy against full RBAC matrix |
| `POST` | `/api/v1/policies/{policy_id}/review` | Approve, reject, or edit candidate/optimised rules |
| `POST` | `/api/v1/policies/{policy_id}/export` | Export approved rules as JSON or XACML-style policy |

---

## Sample Datasets

Synthetic, reproducible datasets (generated with `seed=42`) live under `data_engineering/sample_datasets/`:

- `small/` & `seed_hospital/` — Compact datasets for quick tests, CI, and demos
- `hospital/` — Healthcare domain dataset
- `university/` — Academic domain dataset
- `fintech/` — Financial services domain dataset

Regenerate synthetic datasets with custom seeds using:

```bash
python scripts/generate_datasets.py
```

---

## Testing & Governance

Run governance and contract validation (verified in CI):

```bash
python scripts/validate_governance.py
```

Run Python test suites:

```bash
# Full test suite
python -m pytest -q

# Backend & shared contract tests (CI target)
python -m pytest backend/tests shared/tests -q --tb=short

# Policy engine tests only
python -m pytest policy_engine/tests -q
```

Run frontend tests and production build:

```bash
cd frontend
npm test
npm run build
```

---

## Scope & Limitations

This project is an academic prototype built for reproducible offline policy mining and evaluation. The following are intentionally out of scope:

- Integration with a live Policy Decision Point (PDP) or production IAM provider
- Environmental or contextual attributes (e.g., time of day, geolocation, device posture)
- Deny-rule mining (default decision on export is deny; only permit rules are mined)
- GPU-accelerated or deep-learning training

---

## Documentation

- [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md) — System diagram, data/ML/policy flows, and module dependencies
- [`DEVELOPMENT.md`](DEVELOPMENT.md) — Git branching strategy, commit format, PR rules, and release process
- [`ROADMAP.md`](ROADMAP.md) — Milestone breakdown (M1–M12) and status
- [`docs/modules/`](docs/modules/) — Module-level specifications (`API.md`, `DATA_CONTRACTS.md`, `DATA_PIPELINE.md`, `ML_ENGINE.md`, `POLICY_ENGINE.md`, `FRONTEND.md`, `VALIDATION.md`)
- [`docs/PROJECT_PRESENTATION_GUIDE.md`](docs/PROJECT_PRESENTATION_GUIDE.md) — Presentation walkthrough and demonstration guide

---

## Team & Ownership

| Member | Role | Primary Module(s) |
|---|---|---|
| **Jayed Altaf Shaikh** | ML Engineer, Backend & Integration Lead | `backend/`, `config/` |
| **Naeem Julfekar Shaikh** | Frontend Engineer | `frontend/` |
| **Shweta Suresh Kidile** | Data Engineering & QA Engineer | `data_engineering/`, `tests/` |
| **Granthali Sandesh Mahajan** | Security Logic & ABAC Policy Engineer | `policy_engine/` |

Shared schemas and contracts in `shared/` and project-level decisions are governed collaboratively across all four members (see [`PROJECT_RULES.json`](PROJECT_RULES.json)).
