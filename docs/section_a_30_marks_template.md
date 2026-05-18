# Section A Draft Framework (30 Marks) - Akeju Oluwafemi

## 1) Executive Summary (10 marks)

### Business context
As COO of KK Leasing, fleet uptime and maintenance cost control directly determine route reliability and margin protection. The company manages a mixed vehicle portfolio where cost pressure differs by make, age, and utilization profile.

### Research question
Which factors most strongly drive maintenance cost in the fleet, and what control actions can reduce avoidable spend without reducing service quality?

### Key findings template (replace brackets with your final numbers)
1. [Vehicle cohort finding with numeric evidence]
2. [Workshop/client pattern finding with numeric evidence]
3. [Regression or correlation driver finding with numeric evidence]

### Recommendation template
[Action] should be implemented for [vehicle/workshop/client segment], with an expected [X%] reduction in maintenance cost per km over [time horizon].

## 2) Professional Disclosure (10 marks)

**Job title:** Chief Operating Officer (COO), KK Leasing Limited
**Organisation sector:** Fleet management, vehicle leasing, and third-party logistics (3PL) — Nigerian market

### Technique 1 — Exploratory Data Analysis
As COO, my first step when reviewing fleet performance each month is to understand the shape of maintenance spend across the entire vehicle portfolio. The maintenance records contain 6,986 transactions covering multiple vehicle makes, cost categories, workshops, and clients. Before fitting any model, I need to determine whether cost overruns are driven by a small number of catastrophic repair events (outliers) or whether the elevated spend reflects a structural distribution problem across the fleet. EDA — including summary statistics, missing-value checks, distribution plots, and outlier detection — directly mirrors the monthly fleet cost review I conduct with the operations and accounts teams. Without this baseline, any downstream statistical test or prediction model rests on unverified assumptions.

**Alternative considered:** Proceeding directly to regression without baseline profiling. This was rejected because uninspected outliers in `Approved Amount` or implausible values in `Distance Covered (km)` would distort every subsequent analysis without warning.

**Limitation:** EDA is descriptive and cannot establish whether any observed pattern is statistically reliable or operationally significant on its own.

### Technique 2 — Data Visualization
Fleet cost communication at KK Leasing spans workshop managers, client account teams, and the finance function. None of these audiences read raw transaction tables — they need charts that immediately reveal which vehicle makes accumulate maintenance cost fastest, which cost categories dominate the spend profile, and how `Cost/Km` trends across the fleet age range. The visualization work in this analysis will directly produce the decision-support charts I use in quarterly board briefings and client performance reports.

**Alternative considered:** Presenting findings purely as summary tables. This was rejected because tables obscure temporal trends and cross-group comparisons that are immediately visible in a well-designed chart.

**Limitation:** Visual patterns can appear more decisive than they are. All visual findings in this analysis are followed by formal hypothesis tests before drawing conclusions.

### Technique 3 — Hypothesis Testing
A critical operational question I face repeatedly is whether observed differences in maintenance cost across vehicle makes, client assignments, or cost categories are statistically real or the result of unequal utilization patterns. For example, if one vehicle make incurs higher aggregate maintenance costs, I need a formal test (t-test or ANOVA) to confirm whether this reflects a structural vehicle-quality difference or simply a higher-mileage deployment before adjusting the procurement strategy. Statistical significance is the threshold I require before recommending a supplier or vehicle-make policy change to the board.

**Alternative considered:** Reporting only descriptive differences without formal testing. This was rejected because management decisions based on chance fluctuations waste resources and damage credibility.

**Limitation:** Parametric tests assume approximate normality within groups. Maintenance cost data often exhibits right-skew; Kruskal-Wallis or Welch corrections will be applied where normality is violated.

### Technique 4 — Correlation Analysis
Fleet budgeting depends on knowing which variables co-move most strongly with maintenance cost. My working hypotheses before the analysis are: vehicle age correlates positively with maintenance cost; distance covered drives cost-per-km; and certain workshops produce systematically higher approved amounts. Correlation analysis tests these relationships formally and produces a ranked dependency map that guides which variables to include as predictors in the regression model. This prevents multicollinearity from entering the regression unchecked.

**Alternative considered:** Entering all variables into a regression without a prior screening step. This was rejected because `Vehicle Make`, `Age`, and `Distance Covered` are likely correlated with each other, and an unscreened regression would produce unstable coefficients.

**Limitation:** Correlation measures linear association only. Non-linear relationships between vehicle age and maintenance cost (e.g., a threshold effect after a certain mileage) will not be fully captured.

### Technique 5 — Multiple Regression
The commercial purpose of this analysis is to build a maintenance cost prediction model that supports two operational decisions: (1) contract pricing — given a client's vehicle specification, what maintenance budget cap should be set? and (2) fleet rotation — at what age or mileage threshold does a vehicle's expected maintenance cost exceed its residual revenue contribution? A regression equation with `Approved Amount` as outcome and `Vehicle Make`, `Age (Years)`, `Distance Covered (km)`, and `Cost Category` as predictors produces defensible, coefficient-level answers that I can take into client pricing reviews.

**Alternative considered:** Random forest regression for non-linear interactions. While potentially more accurate, random forest outputs are not interpretable at the coefficient level and would not support the pricing conversation with clients.

**Limitation:** The regression assumes linear relationships and no severe multicollinearity between predictors. Interaction effects (e.g., old vehicles in high-mileage deployment) may require interaction terms if the base model shows poor fit.

---

## 3) Data Collection & Sampling (10 marks)

- **Source system:** KK Leasing Limited's internal ERP system, maintained by the operations and accounts departments
- **Primary datasets used:**
  - `kk_leasing_mainteance_record.csv` — 6,986 maintenance transaction records; 11 variables: Posted Date, Month, Cost Category, Vehicle Make, Vehicle Reg No, Maintenance Category, Client, Workshop, Item Description, Quantity, Approved Amount
  - `kk_leasing_vehicle_details.csv` — 153 active vehicle records; 7 variables: Vehicle Reg No, Vehicle Make, Age (Years), Budget (₦), Distance Covered (km), Maintenance Cost, Cost/Km
- **Collection method:** Direct export from the company's ERP maintenance approval workflow. Records represent all maintenance transactions that passed through the internal authorization process. Vehicle details were extracted from the asset register maintained by the fleet management team. The export was conducted by the student in their capacity as COO with full system access.
- **Period covered:** 1 February 2023 – 31 October 2023 (9 calendar months; 276 unique activity dates)
- **Sample frame:** All maintenance transactions processed through the ERP during the period, covering the entire active fleet. No manual filtering was applied — the 6,986 records represent the complete maintenance transaction log for the period. The 153 vehicle records represent all vehicles registered in the asset register at the time of extraction.
- **Sample size justification:** 6,986 maintenance transactions provide very high statistical power for all five techniques. For hypothesis testing across vehicle makes or cost categories (groups of ≥4), even the smallest subgroup exceeds the 30-observations-per-group minimum comfortably. For regression with up to 6 predictors, the 10-per-predictor rule is exceeded by more than 100×. The 153-vehicle profile dataset provides the cross-sectional view needed for cost-per-km and age-threshold analysis.
- **Statistical rationale for period selection:** The 9-month window was selected to capture a full maintenance cycle, including routine periodic servicing (oil changes, tyre replacements) and at least one scheduled major service event per vehicle. Extending beyond October 2023 would risk including a period where fleet composition changed significantly.
- **Ethical notes and confidentiality:** The dataset was exported from internal company systems under the authority of the COO (the student), who holds operational responsibility for the fleet management function. The dataset is used exclusively for this academic exercise at Lagos Business School. Client account names appear in the `Client` field at an aggregated reporting level — no individual client's contract pricing or financial arrangements are included. Workshop names are internal identifiers. No employee payroll or personal data is present. Anonymization of client or workshop labels can be applied prior to RPubs publication if required by the data governance policy.
