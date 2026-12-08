<!-- Generated from docs/workflow.html. Tick the deliverables in your PR when this phase closes. -->
# Phase 01 — Use Case Definition & Scoping

*Phase 01 · Discovery — Universal for all domains*

Before a single line of code: define the problem, align stakeholders, validate data, and get a signed Go/No-Go. Every hour here saves 40 hours in Phase 4.

## Steps

> This phase prevents the most expensive mistake in AI/ML: building the wrong thing. The output is a signed Use Case Brief — the project contract between team and stakeholders.

**Universal steps — all domains follow these exactly**

1. **Write the problem statement** — One clear paragraph: the pain being solved, who experiences it, what happens today without AI, what success looks like. No technical language. Must be readable by a business stakeholder.
   - *Why:* A vague problem statement causes scope creep and misaligned success metrics. Precise language forces real alignment before work begins.

2. **Map all stakeholders and their goals** — Sponsor (budget), business owner (success definition), data owners (access control), end-users (daily use), compliance/legal (constraints), ops/infra (runs it in prod). Document what each cares about and what each can block.
   - *Why:* Discovering a compliance blocker in Phase 6 has killed real projects. Find all blockers now — stakeholder mapping is cheap insurance.

3. **Define 3-tier success metrics** — Business KPI (e.g. "reduce churn by 15%") → Product metric (e.g. "90% of flagged accounts reviewed by analyst") → Technical metric (e.g. "F1 ≥ 0.82 on holdout"). All three must trace to each other. Document together, get stakeholder agreement on all three.
   - *Why:* Technical metrics that don't trace back to a business KPI are theatre. Teams optimise the wrong thing and don't discover it until launch.

4. **Audit data availability — with the actual data owner present** — For each source: confirm access is granted (not assumed), document volume and date range, flag PII/GDPR exposure, note freshness cadence. Pull a sample on the call. If you cannot pull a sample, you do not have the data yet.
   - *Why:* "We assumed we had the data" is a top-3 project killer. Run this audit before any Go/No-Go — in the presence of the data owner.

5. **Determine AI approach and Build vs Buy** — Classic ML (tabular, interpretability needed) vs CV (image/video) vs Gen AI (language, unstructured). Then: custom model vs fine-tuned vs prompt-only vs managed API vs no-AI rule-based. Document the decision as an ADR with rationale and alternatives considered.
   - *Why:* Choosing Gen AI for a problem a simple classifier solves wastes months and money. The simplest solution that meets the bar wins.

6. **Write the explicit Out-of-Scope list** — List every adjacent use case, edge case, future phase, and discussed-but-not-included functionality. Read it aloud at the sign-off meeting. Get written acknowledgment from every stakeholder.
   - *Why:* Scope creep causes 60%+ of project delays. An explicit exclusion list with written acknowledgment is the only reliable defense.

7. **Build the risk register** — Identify risks: data (availability, quality, drift), technical (novel architecture, SLA feasibility), ethical (bias, fairness, explainability), regulatory (GDPR, HIPAA, EU AI Act). Rate impact × likelihood. Assign owner and mitigation per high-risk item.
   - *Why:* Risks documented in Phase 1 can be mitigated. Risks discovered in Phase 7 abort launches.

8. **Formal Go/No-Go decision — written sign-off required** — Present Use Case Brief to stakeholders. Hard No-Go criteria: data unavailable, no clear success metric, unresolvable compliance issue, no business champion, infeasible timeline. Document decision and conditions for re-evaluation.
   - *Why:* Skipping sign-off means goalposts will move. Written decisions create accountability — "we agreed" stops being arguable months later.

## Domain Split

> All 8 universal steps apply. Domain-specific items below are additional questions and constraints to address per problem type. Add them as a "Domain-Specific Considerations" section in the Use Case Brief.

#### PLANNING & SCHEDULING

- **Name the decision, horizon and frequency** — Is this planning (what and how much, weeks to months) or scheduling (which machine, what order, what time: hours to days)? How often is it re-run? Who publishes the result to the shop floor?
- **Define the objective and its trade-offs** — On-time delivery, makespan, changeover time, inventory, energy or cost? Rank them and agree what the planner gives up for what. 'Optimise everything' is not an objective.
- **List hard and soft constraints** — Hard: never violated (capacity, sequence, shelf life, safety, qualified operator). Soft: may be violated at a stated penalty (due date, preferred line, campaign length). Every constraint has a named owner.
- **Record how the planner works today** — Spreadsheet, ERP/APS module, or experience? Capture 3 to 5 real past schedules and the reasons behind manual changes. This is the baseline to beat.
- **Choose the solution approach** — Dispatch rule, heuristic or metaheuristic, constraint programming (CP-SAT), MILP, simulation, or a hybrid with ML forecasts. Start with the simplest that respects every hard constraint.

## Mistakes

**Most common Phase 01 mistakes**

- **Assuming data exists without confirming access** — "The data is in the warehouse" — then legal blocks access for 3 months. Fix: sit with the data owner and pull a sample before Go/No-Go. If you cannot pull a sample, you do not have the data.
- **No explicit out-of-scope list** — Every stakeholder adds "one small thing" until scope doubles. Fix: write the out-of-scope list, read it aloud at the sign-off meeting, get written acknowledgment from every stakeholder present.
- **Missing compliance reviewer until Phase 6** — GDPR, HIPAA, EU AI Act blockers discovered late mean complete redesign. Fix: include legal/compliance at Go/No-Go. Discuss data handling, explainability, and decision accountability in that meeting.
- **Optimising before the constraints are known [Planning]** — The first schedule looks excellent and cannot be run on the floor. Fix: collect hard and soft constraints with planners and operators, and get them signed.

## Claude Code

**UNIVERSAL — PARSE PRD/BRD → USE CASE BRIEF**

```text
# Paste PRD, BRD, or stakeholder email below

Read the documents and produce a complete Use Case Brief:

PROBLEM STATEMENT — one paragraph, business language only
DOMAIN — Classical ML / Computer Vision / Gen AI + sub-type
THREE-TIER METRICS — Business KPI → Product metric → Technical metric
DATA AUDIT — source, volume, access status, PII, freshness per dataset
APPROACH — build vs buy + architecture recommendation + rationale
RISK REGISTER — top 5 risks, impact x likelihood (H/M/L), owner, mitigation
OUT OF SCOPE — explicit exclusions with justification
GO/NO-GO CHECKLIST — 10 criteria each: Pass / Fail / Unknown + note

Flag any critical domain-specific concerns (labelling budget, token cost, compliance).
```

**PLANNING — CONSTRAINT & OBJECTIVE CAPTURE**

```text
# Share: planner interview notes, sample schedules, order and routing data

Produce docs/constraint_register.md:
1. DECISION: what is scheduled, horizon, time bucket, re-run frequency
2. OBJECTIVES: ranked, each with a unit and today's value
3. HARD CONSTRAINTS: id, rule in plain words, owner, data needed
4. SOFT CONSTRAINTS: id, rule, penalty, owner
5. OPEN QUESTIONS: rules that look implied by the sample schedules but nobody stated
```

## Deliverables

**Required before moving to Phase 02**

- [ ] 📄 Use Case Brief (signed)
- [ ] 👥 Stakeholder Map
- [ ] 📊 3-Tier Success Metrics
- [ ] 🗃️ Data Availability Matrix
- [ ] ⚖️ Risk Register
- [ ] 🚫 Out-of-Scope List
- [ ] ✅ Go/No-Go Sign-off (written)
- [ ] 🟣 Planning: Constraint Register (signed)
- [ ] 🟣 Planning: Baseline: Today's Schedule KPIs
