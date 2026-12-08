<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 04 — Build, Modelling & Experimentation

*Phase 04 · Build — maximum domain divergence*

Log everything. Start with the dumbest baseline. Build complexity only when simpler approaches fail. Register the champion model before Phase 5.

## Steps

> Build in one branch per phase per experiment. Use the eval harness built in Phase 3 to score every experiment — not intuition. The champion model is the one with the best validated metric on the validation set. Never evaluate on the test set during this phase.

**Universal build steps**

1. **Log every experiment from the first one** — Every training run, prompt test, or architecture experiment gets logged: code commit hash, data version, hyperparameters, all metrics, training time, model size. No exceptions. Name experiments descriptively: "lgbm-v1-no-leakage-fix" not "experiment_47".
   - *Why:* The best model is often experiment #12. Without tracking you cannot reproduce it, compare it, or explain it to stakeholders.

2. **Start with the naive baseline — always** — For ML: DummyClassifier first. For CV: pre-trained model with no fine-tuning (zero-shot). For Gen AI: simplest possible prompt with no examples. Score it against the eval harness. This is experiment #1. Every subsequent experiment must beat it or be discarded.
   - *Why:* Starting with complexity means you'll never know if the complexity was necessary. The baseline sets the floor every experiment must beat.

3. **Optimise for business-aligned metrics only** — Use the business metric from Phase 1 as the primary optimisation target. If accuracy alone doesn't capture business value (e.g. false negatives cost 10× more than false positives), build a custom loss or decision threshold. Never optimise for a metric stakeholders can't explain.
   - *Why:* Optimising the wrong metric is the most common way to build a technically impressive model that fails in production.

4. **Register the champion model with all artifacts** — When a model/prompt beats the current best on the validation set, register it immediately: model weights, preprocessing config, feature list, eval scores, experiment metadata, training data version. The champion is what moves to Phase 5 — not "the latest version".
   - *Why:* Without a registered champion, Phase 5 testing is done on an ambiguous target. "Which version did we test?" is a question that should never arise.

## Domain Split

#### PLANNING & SCHEDULING: Modelling Ladder

- **Follow the complexity ladder** — 1: dispatch rule baseline. 2: greedy construction with local search. 3: CP-SAT or MILP for one line. 4: full plant. 5: decomposition or rolling horizon if too slow. Move up only when the current step falls short.
- **Add constraints one at a time** — After each new constraint, run all development scenarios and the feasibility checker. This isolates what made the model infeasible or slow.
- **Independent feasibility checker** — Written separately from the solver model. It re-checks every hard constraint on the output schedule. A solver cannot find mistakes in its own formulation.
- **Explainable output** — For late or unscheduled orders, report the binding reason (no capacity, no material, calendar). Planners reject schedules they cannot question.
- **Warm start and re-scheduling** — Start from the current schedule, keep frozen jobs fixed, and penalise unnecessary moves so the plan stays stable.

## Mistakes

- **Skipping the naive baseline [all domains]** — Teams jump to XGBoost or fine-tuning without establishing a floor. Fix: experiment #1 is always the simplest possible approach. Every subsequent experiment must beat it. This creates discipline and prevents premature complexity.
- **Evaluating on the test set during experimentation [all domains]** — Once the test set is "peeked" at, it can no longer serve as an honest final evaluation. Fix: the test set is touched exactly once — in Phase 6 final evaluation. All experimentation uses the validation set only.
- **Adding every constraint at once [Planning]** — The model becomes infeasible and nobody knows why. Fix: add one at a time and run the scenario library after each.

## Claude Code

**PLANNING — CP-SAT MODEL + BASELINE + FEASIBILITY CHECKER**

```text
# Share: constraint register, scenario snapshots, solve-time budget

1. BASELINE (src/models/heuristics.py): earliest-due-date dispatch rule
2. MODEL (src/models/formulation.py): OR-Tools CP-SAT with interval variables,
   NoOverlap per machine, precedence, calendars, changeovers; weights from configs/
3. CHECKER (src/evals/feasibility_check.py): independent re-check of every hard constraint
4. RUNNER (src/models/solve.py): time limit, seed, log objective, gap, solve time, KPIs
5. OUTPUT: Gantt chart + list of late orders with the binding reason
```

## Deliverables

- [ ] 📊 Experiment Log (all experiments tracked)
- [ ] 🏆 Champion Model/Prompt Registered
- [ ] 📈 Validation Metrics (val set only, test set untouched)
- [ ] 📋 Experiment Summary Report
- [ ] 🟣 Planning: Baseline Heuristic Results
- [ ] 🟣 Planning: Optimisation Model + Feasibility Checker
