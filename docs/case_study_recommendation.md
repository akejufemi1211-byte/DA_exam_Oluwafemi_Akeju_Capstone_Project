# Case Study Recommendation - Akeju Oluwafemi

## Recommended path
- Best-fit case: `CS1 - Exploratory & Inferential Analytics`
- Fit score: `9/10`

## CSV evidence used
- `kk_leasing_mainteance_record.csv` (6,986 rows, 11 columns)
- `kk_leasing_vehicle_details.csv` (153 rows, 7 columns)
- Strong numeric + categorical structure with date fields and cost metrics.

## Requirement fitness
- Minimum row depth: `Met`
- Numeric variables: `Met`
- Categorical variables: `Met`
- Date/time coverage: `Met`
- Real business linkage: `Strong`

## Why CS1 is the best scoring option here
- Your core business question is explanatory and operational: cost drivers and controllability.
- CS1 lets you move from descriptive patterns to inferential evidence and model-backed recommendations.
- In defence, this is easier to justify than forcing clustering-first logic.

## Best outcome/target to pursue
- Primary target: identify controllable maintenance cost drivers by vehicle make, age, client, workshop, and cost category.
- Most-mark-ready outputs:
  - Cost/Km variation by make and age segments
  - Hypothesis test: whether key groups differ significantly
  - Correlation and regression for maintenance spend prediction
  - One business action on budget control and replacement planning

## Additional inputs still needed
- Confirm whether all 6,986 rows are in-scope for one period policy cycle.
- Confirm whether labor and parts are separately represented in `Cost Category`.
