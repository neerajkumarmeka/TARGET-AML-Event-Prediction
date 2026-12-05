# Validation record

## Local model-table checks: passed

The local CSV export was checked for:

- 1,882 rows and 25 columns.
- Unique patient identifiers and child codes.
- Age eligibility below 18 years.
- Agreement between endpoint fields, two-year labels, and cohort flags.
- 944 events, 873 non-events, and 65 early-censored children.

These checks confirmed the model-table export’s dimensions,
unique identifiers, eligibility, and two-year outcome coding.

## Fresh notebook execution: passed

The notebook was restarted and all cells were executed in order
in GitHub Codespaces using a Python 3.12.3 virtual environment.

Input was the local aml_model_table.csv export.
The MySQL connector was not required in CSV mode.

The following regenerated files matched the saved originals,
using relative and absolute numeric tolerances of 1e-12:

- test_model_performance.csv
- training_cross_validation.csv
- rfe_cross_validation.csv
- paired_bootstrap_comparison.csv
- paired_bootstrap_samples.csv
- exploratory_held_out_trial_results.csv

The reproduction environment is recorded in
results/reproduction_software_versions.csv.
The original environment record remains in results/software_versions.csv.

## University MySQL execution: passed

The notebook was restarted and all analysis cells were executed
in order on the university Jupyter server, using DATA_SOURCE = "mysql".

Data were read directly from aml_model_table in the university
MySQL database managed through phpMyAdmin.

All six result files listed above matched the saved originals
within relative and absolute numeric tolerances of 1e-12.

The repository notebook contains the completed university MySQL
execution. CSV-mode reproduction is supplementary verification.

## Verification summary

Model-table checks passed. Fresh university MySQL and supplementary
CSV executions reproduced all six reference result files within
relative and absolute numeric tolerances of 1e-12.

No model settings, split seed, or decision thresholds were changed
to obtain agreement.