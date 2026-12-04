# Two-Year Event Prediction in Pediatric AML

Neeraj Kumar Meka, Shivani Goel, and Srujini Dantuluri  
INFO I501, Fall 2026

## Research question

Does adding selected genetic markers improve prediction of recorded
two-year events beyond baseline clinical predictors?

## Data and cohort

TARGET AML clinical spreadsheets were merged and checked against
GDC follow-up data using the SQL preparation workflow.

After patient deduplication and exclusion of APL/FAB M3 and patients
aged 18 or older, the derived table contained 1,882 children.
Excluding 65 children censored before day 730 left 1,817 labeled
children: 944 events and 873 non-events.

Class 1 represents a first event on or before day 730.
Class 0 represents a later event or documented event-free follow-up
through day 730. This composite outcome is not relapse alone.

## Methods

Clinical predictors were age, recorded sex, white blood cell count,
bone marrow blast percentage, and peripheral blood blast percentage.
The combined set added FLT3-ITD, NPM1, CEBPA, t(8;21), and inv(16).

An outcome-stratified 80/20 split with seed 501 produced 1,453 training
patients and 364 test patients. Five-fold stratified cross-validation
was performed within training data.

Imputation, categorical encoding, numeric scaling, and feature selection
were learned from training data only. Unknown genetic results remained
distinct from negative results.

The primary decision tree used maximum depth 3 and at least 20 patients
per leaf. Logistic regression and random forest were secondary models.
Decision-tree RFE examined smaller encoded feature sets.
Model configurations were fixed; no hyperparameter search was performed.

Balanced accuracy was the primary metric. A majority benchmark,
AUROC, sensitivity, specificity, and other classification metrics
supported interpretation.

## Held-out test results

| Algorithm | Clinical balanced accuracy | Clinical + genetics balanced accuracy | Combined AUROC |
|---|---:|---:|---:|
| Decision tree | 0.549 | 0.603 | 0.599 |
| Logistic regression | 0.539 | 0.623 | 0.654 |
| Random forest | 0.539 | 0.582 | 0.628 |
| Majority benchmark | 0.500 | 0.500 | 0.500 |

The primary tree improved by 5.44 percentage points in balanced accuracy.
Its 95% paired bootstrap interval was −0.40 to 11.07 percentage points,
leaving the improvement uncertain.

The secondary logistic regression improvement was 8.39 percentage
points, with an interval from 2.37 to 14.36 percentage points.
The random forest interval included zero.

Intervals used 1,000 paired, outcome-stratified bootstrap samples
and describe uncertainty conditional on the fitted models.
Secondary comparisons were exploratory.

## Error trade-offs and supporting analyses

Adding genetics increased tree sensitivity from 34.9% to 84.7%,
but reduced specificity from 74.9% to 36.0%. The combined tree
identified 160 of 189 events while incorrectly classifying
112 of 175 non-events as events.

Five-column RFE trees retained similar performance to the corresponding
full trees. Selected encoded columns do not establish a validated
minimal biomarker panel or causal importance.

Combined-tree balanced accuracy ranged from approximately 0.501 to
0.611 across held-out trials. This exploratory analysis assesses
variation within TARGET, not independent external validation.

## Limitations

The analysis uses historical observational data, a single internal
split, and a modest test sample. Excluding early-censored children
may introduce bias. Genetic test availability at the intended
prediction time was not individually verified.

RFE rankings may be unstable, particularly with shallow trees and
redundant encoded columns. Numeric thresholds in the final tree
diagrams are standardized values, not raw measurements.

Calibration and independent external validation remain future work.
Raw-source SQL preparation counts were supplied by the team;
the raw workflow was not independently rebuilt during repository review.

## Conclusion

Selected genetic markers added predictive information in some
comparisons, with stronger exploratory evidence for logistic regression
than for the primary decision tree. Overall discrimination remained
modest and cross-trial performance varied.

The hypothesis of accurate prediction was not convincingly established
for the primary clinical model. The project contributes a reproducible
clinical-versus-genetic comparison, not a new biological discovery
or a model ready for clinical deployment.

## Supporting files

- [Analysis notebook](../notebooks/AML_Project.ipynb)
- [SQL preparation guide](../sql/README.md)
- [Data dictionary](data_dictionary.md)
- [Full-precision results](../results/)
- [Python figures](../figures/)