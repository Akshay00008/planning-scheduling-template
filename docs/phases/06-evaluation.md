<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 06 — Final Evaluation & Production Gate

*Phase 06 · Evaluation ★ — the gate before production*

Evaluate the champion on the locked test set exactly once. Every metric below documents whether the system meets the bar defined in Phase 1. Failing here means back to Phase 4 — not a deployment waiver.

## Steps

> One-time rule: The test set is evaluated exactly once in this phase. If results don't meet the bar, return to Phase 4 — you do not get to adjust the test set, cherry-pick a better model, or lower the threshold retroactively. Any of those actions invalidate the evaluation.

**Evaluation process steps**

1. **Run the evaluation harness on the locked test set** — Use src/evals/eval.py built in Phase 3. Load the registered champion from Phase 4. Run against test set. Compute all metrics — automated and human. Do not modify the eval code for this run. Log everything: code commit, data version, model version, timestamp, all metric values.
   - *Why:* Reproducibility matters. If you need to re-run this evaluation 6 months later, you must get the same numbers from the same inputs.

2. **Compare against Phase 1 thresholds** — For each metric: actual score vs threshold from Phase 1 Use Case Brief. Create a table: metric, threshold, actual, status (Pass/Fail). Every threshold must Pass. One Fail = return to Phase 4 with a diagnosis of why it failed.
   - *Why:* Thresholds were defined before data was seen. They represent real business requirements. They cannot be negotiated retroactively based on what the model achieved.

3. **Conduct human evaluation sessions** — Domain experts review a random sample of model outputs: 50–200 records for ML/CV, 100–300 outputs for Gen AI. Use Label Studio or Argilla for structured review. Score: correctness, quality, business appropriateness. Compute inter-annotator agreement among reviewers.
   - *Why:* Automated metrics can pass while human reviewers find the outputs unusable. Both must pass for production sign-off.

4. **Business impact validation** — Run the model on a retrospective dataset (real historical data with known outcomes). Simulate the business impact: how many additional cases would have been caught? What is the false positive cost? What is the net ROI? Present to the business owner for validation.
   - *Why:* Proving business impact with real historical data is far more compelling than abstract metrics. It also reveals whether the Phase 1 KPIs were realistic.

5. **Final go/no-go for production** — All automated metrics: Pass. Human evaluation scores: Pass. Business impact validated. Model Card reviewed. Testing sign-off from Phase 5 confirmed. Stakeholder sign-off collected. Deploy to staging first — not directly to production. Document the decision with names and date.
   - *Why:* The final go/no-go with named approvers creates accountability. If a production incident occurs, the accountability trail exists.

## Metric Tables


**🤖 Automated Metrics**

- **Hard-constraint violations** — Count from the independent feasibility checker across all test scenarios. *0. Any violation fails the gate.*
- **On-time in full (OTIF)** — Share of orders completed in full by the due date. *Target agreed in Phase 1; must beat the planner/rule baseline.*
- **Makespan / throughput** — Time to complete the order set, or units per period. *Not worse than baseline; improvement target from Phase 1.*
- **Changeover time** — Total setup hours in the schedule. *Reduction target from Phase 1.*
- **Optimality gap** — Distance between best solution found and the solver bound. *Starting point: 5% or less within the time budget.*
- **Solve time** — Wall-clock time for full schedule and re-schedule on production hardware. *Within the TRD budget on every scenario.*

**👤 Human Review Metrics**

- **Planner acceptance** — Planners review schedules blind against their own. *Starting point: 80% or more runnable without edits.*
- **Manual edits required** — Number and type of changes needed before publishing. *All reasons recorded; none is an unmodelled hard constraint.*
- **Explanation quality** — Can the planner see why an order is late? *Average 4/5 or higher.*
- **Schedule stability** — How much the plan moves after a small disruption. *Frozen window never changes.*

## Production Gate

> Production gate checklist: All items below must be checked before deployment to production. Any unchecked item requires written justification and named approval from the business owner and technical lead.

**Universal gate — all domains**

- [ ] All automated metrics meet or exceed Phase 1 thresholds on the locked test set
- [ ] Human evaluation completed with ≥100 samples reviewed by domain experts
- [ ] Business impact validated on retrospective historical data
- [ ] Phase 5 test suite passing (unit, integration, load, safety)
- [ ] Model Card written and reviewed by business owner and compliance
- [ ] Staging deployment tested — not deploying directly to production

**Planning & Scheduling gate**

- [ ] Zero hard-constraint violations on all locked test scenarios
- [ ] Beats the baseline on the primary KPI agreed in Phase 1
- [ ] Solve time within budget on production hardware
- [ ] Shadow run completed and planner sign-off recorded

## Claude Code

**PLANNING — SCENARIO EVALUATION REPORT**

```text
# Share: champion model config, locked test scenarios, KPI thresholds, baseline results

Build src/evals/final_eval.py:
1. Run champion and baseline on every locked scenario with the same time limit
2. Report per scenario: violations, on-time %, makespan, changeover hours, gap, solve time
3. Gate table: metric | threshold | actual | Pass/Fail
4. Output docs/evaluation_report.html
```

## Deliverables

- [ ] 📊 Evaluation Report HTML (all metrics)
- [ ] 📋 Gate Checklist (all items checked)
- [ ] 👤 Human Evaluation Results
- [ ] 💼 Business Impact Validation
- [ ] ✅ Production Go/No-Go (named sign-off)
- [ ] 🟣 Planning: Scenario Evaluation Report
- [ ] 🟣 Planning: Shadow-Run Plan
