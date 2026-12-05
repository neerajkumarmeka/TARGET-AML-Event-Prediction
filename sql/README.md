# SQL data preparation

## Script and authorship

`TARGET_AML_model_table_analysis.sql` was authored by Shivani Goel, Neeraj Kumar Meka, Srujini Dantuluri.

## Purpose

The script explores and combines five TARGET AML clinical spreadsheet
tables, standardizes missing values, resolves overlapping records,
checks outcomes against GDC follow-up data, and constructs
`aml_model_table`.

The final table contains 1,882 eligible children. Of these, 1,817 have
known two-year outcomes and 65 were censored before day 730.

## Requirements

Run this script in the university MySQL/MariaDB environment through
phpMyAdmin. Import and normalize the source tables expected by the
script before execution. Review its opening comments for table and
column requirements.

Source data access links are provided in the repository's main README.

## Important execution note

The script contains `DROP TABLE IF EXISTS aml_model_table`.
Running it replaces an existing model table. Review the script and
back up any existing table before execution.

Uploading this script to GitHub does not execute it.

## Verification scope

The model-table dimensions, unique child identifiers, age eligibility,
two-year outcome labels, and cohort counts were checked.

Fresh university MySQL and supplementary CSV executions reproduced
all six reference result files within relative and absolute numeric
tolerances of 1e-12.
