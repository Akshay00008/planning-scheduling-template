# Process Planning & Scheduling — project template

For **production planning · scheduling · optimisation** projects.

> **Draft content:** the Planning & Scheduling steps, metrics and thresholds were written for this template; the shared source workflow covered ML, CV and Gen AI only. Have a planning expert review them.

## Start a new project
1. Copy this repository (on GitHub: **Use this template**).
2. Do the three planning steps in [`docs/discovery/`](docs/discovery/) before writing code.
3. Fill in [`CLAUDE.md`](CLAUDE.md) and [`configs/`](configs/).
4. Install: `pip install -e ".[dev]"`, then run `pytest`.
5. Work through the 8 phases below.

## Read first
| Document | What it gives you |
|---|---|
| [docs/discovery/framework.html](docs/discovery/framework.html) | The 3 steps before building: problem, data check, data gaps |
| [docs/discovery/Data Assessment Template.xlsx](docs/discovery/Data%20Assessment%20Template.xlsx) | Scores every data source and sets its status |
| [docs/workflow.html](docs/workflow.html) | The full 8-phase workflow as one interactive page |

GitHub shows HTML files as source code. Download or clone, then open them in a browser. The same workflow is readable on GitHub in the phase files:

## The 8 phases
| Phase | Guide |
|---|---|
| 01 | [Use Case Definition & Scoping](docs/phases/01-use-case.md) |
| 02 | [Technical Requirements & Architecture](docs/phases/02-architecture.md) |
| 03 | [Data Preparation, EDA & Validation](docs/phases/03-data.md) |
| 04 | [Build, Modelling & Experimentation](docs/phases/04-build.md) |
| 05 | [Testing, Bias Audit & Sign-off](docs/phases/05-testing.md) |
| 06 | [Final Evaluation & Production Gate](docs/phases/06-evaluation.md) |
| 07 | [Deployment & Rollout](docs/phases/07-deployment.md) |
| 08 | [Monitoring, Drift Detection & Retraining](docs/phases/08-monitoring.md) |

## Code map
Every file under `src/` is a stub that says what to build.

| File | Phase | Purpose |
|---|---|---|
| `src/data/ingest.py` | 03 | Take a versioned snapshot of orders, routings, calendars and stock. |
| `src/data/scenarios.py` | 03 | Scenario library: normal, peak, breakdown, rush order, shortage. |
| `src/data/validation.py` | 03 | Check master data before it reaches the solver. |
| `src/evals/eval.py` | 03 | Evaluation harness. Build it BEFORE modelling and use it for every experiment. |
| `src/evals/feasibility_check.py` | 04 | Independent check of every hard constraint. Do not reuse solver code. |
| `src/models/formulation.py` | 04 | CP-SAT / MILP model: variables, constraints, objective. |
| `src/models/heuristics.py` | 04 | Baseline dispatch rules (EDD, FIFO, SPT). Experiment #1. |
| `src/models/reschedule.py` | 04 | Re-plan after a disruption, keeping the freeze window. |
| `src/models/solve.py` | 04 | Run the solver with a time limit and log the result. |
| `src/evals/final_eval.py` | 06 | One-time evaluation on the locked test set, then the production gate. |
| `src/api/main.py` | 07 | Service with /predict, /health and /metrics endpoints. |
| `src/monitoring/adherence.py` | 08 | Plan versus actual, override reasons, parameter drift. |
| `src/monitoring/alerts.py` | 08 | Send alerts when thresholds in configs/monitoring.yaml are crossed. |
| `src/monitoring/health_report.py` | 08 | Monthly health report for stakeholders. |

## Folders
| Folder | Contents |
|---|---|
| `data/raw/` | Original data, never edited. Not committed to git. |
| `data/processed/` | Model-ready data and the train/val/test splits. Not committed. |
| `data/evals/` | Golden examples / locked scenarios used for evaluation. |
| `docs/decisions/` | Architecture Decision Records: ADR-001-<topic>.md. Copy ADR-000-template.md. |
| `notebooks/` | Exploration only. Production code goes in src/. |
| `scripts/` | One-off and operational scripts. |
| `tests/unit/` | Fast tests for individual functions. |
| `infra/k8s/` | Deployment manifests (Phase 7). |
| `infra/grafana/` | Dashboard definitions (Phase 8). |
| `configs/` | Settings, pass/fail thresholds, alert limits |
