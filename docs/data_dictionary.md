# Data dictionary

## Cohort and outcome

The derived table contains 1,882 eligible children.
The modeling cohort includes 1,817 children with known two-year
outcomes: 944 events and 873 non-events.

The 65 children censored before day 730 remain in the model table
but are excluded from binary classification.

## Modeling variables

| Variable | Meaning | Use |
|---|---|---|
| age_days | Age at diagnosis, in days | Clinical predictor |
| gender | Recorded Male/Female category | Clinical predictor |
| wbc_10e3_per_ul | White blood cell count, thousands of cells per microliter | Clinical predictor |
| marrow_blast_pct | Bone marrow blasts, percentage | Clinical predictor |
| pb_blast_pct | Peripheral blood blasts, percentage | Clinical predictor |
| flt3_itd | FLT3 internal tandem duplication status | Genetic predictor |
| npm1_mutation | NPM1 mutation status | Genetic predictor |
| cebpa_mutation | CEBPA mutation status | Genetic predictor |
| t8_21 | t(8;21) status | Genetic predictor |
| inv16 | inv(16) status | Genetic predictor |
| event_730 | Recorded event by day 730: 1 = event, 0 = no event, missing = unknown | SQL outcome |
| event_2y | Python reconstruction of event_730 | Modeling target |

Genetic markers use 1 for positive, 0 for negative, and missing
for unknown. Unknown results are not treated as negative.

## Identification and descriptive fields

| Variable | Meaning |
|---|---|
| patient_id | TARGET research identifier; excluded from predictors |
| clinical_trial | Source trial; used for summaries and exploratory cross-trial evaluation |
| age_years | Age in years, rounded in SQL; age_days is used for eligibility and modeling |
| race | Recorded race; descriptive only |
| ethnicity | Recorded ethnicity; descriptive only |
| cns_disease | Recorded CNS disease indicator; excluded because coding differs across sources |

## Endpoint and provenance fields

| Variable | Meaning |
|---|---|
| efs_time_days | Recorded time to first event or censoring, in days |
| first_event | Recorded first-event type or Censored |
| efs_event | 1 = event at any recorded time; 0 = censored |
| source_files | Source spreadsheets contributing to the merged record |
| marrow_blast_source | Source spreadsheet supplying marrow blast percentage |
| pb_blast_source | Source spreadsheet supplying peripheral blood blast percentage |
| exclusion_reason | Early-censoring flag in the final eligible table |
| in_model_cohort | 1 = known two-year outcome; 0 = unknown two-year outcome |

Outcome, follow-up, identification, trial, and provenance fields
are excluded from the predictor matrices.

## Preparation

Numeric missing values are replaced using training medians.
Categorical missing values form a separate category.
Categories and numeric scaling values are learned from training
data only, separately within each cross-validation fold.