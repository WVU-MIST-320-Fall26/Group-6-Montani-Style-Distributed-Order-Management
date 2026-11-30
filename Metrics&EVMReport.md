# Velocity & Burn-Up Performance Analysis

## 1.1 Sprint Velocity

| Sprint | Dates | Issues Completed | Story Points Completed | Carryover |
|---|---|---|---|---|
| Sprint 1 | Oct 12 – Oct 25 | 5 | 32 | 0 |
| Sprint 2 | Oct 26 – Nov 08 | 6 | 29 | 0 |
| **Total / Average** | | **11** | **61 / 30.5 avg** | **0** |

## 1.2 Trend Analysis

Velocity decreased from 32 points in Sprint 1 to 29 points in Sprint 2, a drop of 3 points (about 9.4%). The team's average velocity through Sprint 2 is 30.5 points per sprint. The decline is small and does not indicate a performance problem, because both sprints finished 100% of their committed scope with no carryover.

Three factors likely explain the difference:

- **Change in work type:** Sprint 1 was entirely backend and integration work (`epic:doms`). Sprint 2 moved to customer-facing BOPIS features (`epic:bopis`) plus the start of the mobile app (`epic:mobile-app`), which required coordination across checkout, associate, and customer notification flows.
- **Story size:** Sprint 2 included two 8-point items (#11 Automate Order Allocation and #15 Real-Time Inventory Audit), which concentrated effort and review time into a few large tasks.
- **Dependencies:** The notification and hand-off items (#12, #13, #14) depended on order allocation and store pickup selection (#11, #10) being finished first.

Because the team met its commitment in both sprints, velocity is stable and predictable. This supports the Sprint 3 commitment of 28 points, which is below the 30.5-point average and therefore achievable.

## 1.3 Burn-Up Chart

Story Points
90 |-------------------------------------- Total Scope (89)
80 |
70 |
60 |                         ● Sprint 2 (61)
50 |
40 |
30 |           ● Sprint 1 (32)
20 |
10 |
 0 |● Start (0)
    ----------------------------------------------------
       Start       Sprint 1      Sprint 2      Sprint 3



Completed story points against total project scope through the end of Sprint 2

What the chart shows:

- Completed work reached 61 of 89 total story points (68.5%) by the end of Sprint 2.
- Planned progress at the end of Sprint 2 is 2/3 of total scope (about 59 points), so the team finished roughly 2 points ahead of plan.
- Completed work rose in a stepwise pattern in each sprint with no carryover, and the 28 points remaining match the Sprint 3 commitment.
- Total scope stayed flat at 89 points. The deferred curbside geo-arrival items were excluded per the CCB decision, so scope creep did not affect the burn-up.
- At the current average velocity of 30.5 points per sprint, the remaining 28 points can be completed within Sprint 3 (Nov 09 – Nov 22), well ahead of the December 4, 2026 deadline.


## 2. Earned Value Management (EVM)

### 2.1 Assumptions

- **Budget at Completion (BAC):** $1,150,000, the approved budget in the Project Scope Statement.
- **Total scope:** 89 story points (Sprint 1: 32, Sprint 2: 29, Sprint 3: 28). The deferred Curbside Geo-Arrival Tracking items are excluded per the CCB decision.
- **Project length:** The project is 3 sprints long, so through the end of Sprint 2, 2/3 of the budget is the Planned Value (PV) and 2/3 of the budget is the Actual Cost (AC), per the assignment instructions.
- **Earned Value (EV):** Completed story points ÷ total story points × BAC. Through Sprint 2, 61 of 89 points are complete (68.5%).
- Because PV and AC are set to the same value under these assumptions, SPI and CPI are numerically identical. This is expected and not a calculation error.

### 2.2 Baseline Metrics Through Sprint 2

| Metric | Formula | Calculation | Result |
|---|---|---|---|
| **Planned Value (PV)** | 2/3 × BAC | 2/3 × $1,150,000 | **$766,667** |
| **Earned Value (EV)** | (Points done ÷ Total points) × BAC | (61 ÷ 89) × $1,150,000 | **$788,202** |
| **Actual Cost (AC)** | 2/3 × BAC | 2/3 × $1,150,000 | **$766,667** |
| **Schedule Variance (SV)** | EV − PV | $788,202 − $766,667 | **+$21,535** |
| **Cost Variance (CV)** | EV − AC | $788,202 − $766,667 | **+$21,535** |
| **Schedule Performance Index (SPI)** | EV ÷ PV | $788,202 ÷ $766,667 | **1.03** |
| **Cost Performance Index (CPI)** | EV ÷ AC | $788,202 ÷ $766,667 | **1.03** |

### 2.3 Interpretation

- **SPI = 1.03:** The project is about 3% ahead of schedule. The team completed 61 points against a planned 59.3 points (2/3 of 89), which is roughly 1.7 points ahead.
- **CPI = 1.03:** The project is about 3% more cost-efficient than planned. Each dollar spent has produced about $1.03 of planned value.
- **Variances:** Both SV and CV are positive ($21,535), so the project is ahead of schedule and under budget.
- **Health:** Green. Both indices are above 1.0, and all committed work in Sprints 1 and 2 was completed with no carryover.

### 2.4 Sprint 3 Forecast

| Metric | Formula | Calculation | Result |
|---|---|---|---|
| **Estimate at Completion (EAC)** | BAC ÷ CPI | $1,150,000 ÷ 1.0281 | **$1,118,580** |
| **Estimate to Complete (ETC)** | EAC − AC | $1,118,580 − $766,667 | **$351,913** |
| **Variance at Completion (VAC)** | BAC − EAC | $1,150,000 − $1,118,580 | **+$31,420** |

**Forecast narrative:** If the team keeps its current cost efficiency (CPI of 1.03), the project is forecast to finish at about $1.119M, roughly $31,420 (2.7%) under the approved budget. The remaining 28 story points sit in Sprint 3 (Nov 09 to Nov 22), which is below the 30.5-point average velocity, so the team is on track to finish before the December 4, 2026 deadline.

**Risks to the forecast:**
- Sprint 3 includes UAT (#23) and pilot store onboarding (#22), which depend on stakeholder availability and store feedback that may require rework.
- Training work (16 of the 28 points) relies on store managers scheduling sessions without overtime, which is a scope statement assumption.
- If CPI fell to 0.95 in Sprint 3, EAC would rise to about $1.21M, so the project would exceed the $1,150,000 budget. Monitor cost closely during Sprint 3.
