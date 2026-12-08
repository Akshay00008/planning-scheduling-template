<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 03 — Data Preparation, EDA & Validation

*Phase 03 · Data — domain divergence begins here*

Build the foundation your model stands on. Bad data cannot be fixed by a better algorithm. Critical: build the eval harness in THIS phase — not Phase 6.

## Steps

> Critical rule: Build your evaluation harness and golden eval set in this phase — before any modelling. Teams that build eval in Phase 6 produce biased results because they've already seen the data. Evals built here are clean, independent, and trustworthy.

**Universal data steps**

1. **Build and stress-test the ingestion pipeline on full data** — End-to-end: source → raw storage → processed → model-ready. Test on a sample first, then on the full dataset. Measure: total load time, error rate, data completeness, row counts per source. Set up automated daily/weekly pipeline runs before Phase 4 begins.
   - *Why:* A pipeline that "works on my laptop" failing on full data is discovered in Phase 7. Run the full pipeline in Phase 3 — fail fast while changes are cheap.

2. **Define and implement the split strategy — then lock the test set** — Separate train / validation / test sets. The test set is locked immediately after creation — never touched until final Phase 6 evaluation. Prevent leakage: time-series data must split on time (never random). Stratify on the target variable for classification tasks. Document: split ratios, date boundaries, stratification logic.
   - *Why:* Data leakage produces metrics that look great in development and collapse in production. The split strategy is the first line of defense against this.

3. **Write the data validation suite** — Using Pandera, Great Expectations, or custom assertions: validate schema, types, null rates, value ranges, referential integrity. Run validation automatically in the ingestion pipeline. Fail loudly with actionable error messages on violations. Log all violations to a data quality dashboard.
   - *Why:* Silent data quality issues are the hardest production bugs to diagnose. Explicit validation converts them into loud, actionable errors caught at the ingestion boundary.

4. **Build the evaluation harness — the most critical step in this phase** — Create src/evals/eval.py that scores every model/prompt against the locked test set. For ML/CV: load test set → run model → compute all metrics → generate HTML report. For Gen AI: load golden Q&A pairs → run full pipeline → compute RAGAS + LLM-judge + BERTScore → output report. Run it now with a naive baseline — confirm it works before Phase 4 starts.
   - *Why:* Eval built before modelling is honest. Eval built after modelling may have been unconsciously shaped by what the model learned to do well.

5. **Write the data quality and lineage report** — Document: every data source (system, owner, access method, SLA), quality issues found (nulls, outliers, duplicates, inconsistencies), cleaning decisions made (imputation choices, rows removed and why), assumptions made, open questions with owners. This is the permanent audit trail for the dataset version used in this project.
   - *Why:* 6 months later: "where does this feature come from?" Without lineage documentation, nobody knows — including the engineer who built it.

## Domain Split

#### PLANNING & SCHEDULING: Master Data & Scenarios

- **Master data audit** — Routings, cycle times, changeover matrix, capacities, shift calendars, BOM. Compare standard times against actuals from the shop floor; ERP standards are often stale.
- **Demand and order data quality** — Check missing due dates, duplicate orders, impossible quantities and unit mismatches.
- **Uncaptured constraints** — Sit with planners and operators for a full planning cycle. Write down each rule they apply by instinct.
- **Build the scenario library** — Frozen input snapshots: normal week, peak demand, machine breakdown, rush order, material shortage, planned shutdown. Keep some locked as the test set.
- **Baseline schedule run** — Reproduce what the planner did, or run a simple rule (EDD, FIFO, SPT), on every scenario and store the KPIs.

## Mistakes

- **Building eval set AFTER modelling [all domains]** — You've unconsciously built toward the eval data. Results look better than reality will be. Fix: eval set is built and locked in Phase 3. It is never modified or expanded after this point.
- **Trusting ERP standard times [Planning]** — Schedules drift from reality within the first shift. Fix: validate cycle and changeover times against actuals before modelling.

## Claude Code

**PLANNING — MASTER DATA AUDIT + SCENARIO LIBRARY**

```text
# Share: orders, routings, changeover matrix, calendars, actual production log

1. VALIDATION (src/data/validation.py): missing routings, zero or negative times,
   unit mismatches, orders with no due date
2. ACTUALS CHECK: standard vs actual cycle/changeover time, flag gaps over 15%
3. SCENARIOS (src/data/scenarios.py): normal, peak, breakdown, rush order, shortage
4. REPORT: docs/data_quality_report.md
```

## Deliverables

- [ ] 🔄 Ingestion Pipeline (full-data tested)
- [ ] ✂️ Train/Val/Test Split (test set LOCKED)
- [ ] 🛡️ Data Validation Suite (running in pipeline)
- [ ] 📊 Data Quality & Lineage Report
- [ ] 🧪 Eval Harness (built, baseline run confirmed)
- [ ] 🟣 Planning: Master Data Audit
- [ ] 🟣 Planning: Scenario Library (test scenarios LOCKED)
