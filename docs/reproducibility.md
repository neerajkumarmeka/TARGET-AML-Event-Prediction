# Running and reproducing the analysis

## Execution environment

The analysis was developed on the university Jupyter server using
Python and a MySQL/MariaDB database managed through phpMyAdmin.

GitHub Codespaces is used to organize and version the submission.
It does not automatically have access to the university database.

The course-server notebook recorded Python 3.12.3.
Reported package versions are listed in requirements.txt and
results/software_versions.csv. These records do not establish that
a fresh installation has been independently verified.

## Required data

Obtain the TARGET AML clinical source files through the official
links in the main README.

Import and normalize the source tables expected by
sql/TARGET_AML_model_table_analysis.sql. Read the script's opening
comments for the required table and column names.

The SQL script replaces aml_model_table if it already exists.
Review it and back up existing work before running it.

The expected derived table contains:

- 1,882 eligible children.
- 1,817 children with known two-year outcomes.
- 944 events and 873 non-events.
- 65 children censored before day 730.

Patient-level data are not bundled in this repository.

## Run the notebook

1. Place the repository on the university Jupyter server.
2. Confirm that the required source database and aml_model_table exist.
3. Open notebooks/AML_Project.ipynb.
4. Check the database name in the connection cell.
5. Enter your own MySQL username and password when prompted.
6. Run the cells in order.

The notebook uses localhost for MySQL. This refers to the machine
running the notebook, so the same connection will not work in
Codespaces unless a suitable local database is separately configured.

The final export cells save aggregate results in results/ and
figures in figures/. Existing output files may be overwritten.

## Reproduction settings

- Patient-level stratified 80/20 split.
- Random seed 501.
- 1,453 training patients and 364 test patients.
- Five-fold stratified cross-validation within training.
- Training-only preprocessing and feature selection.
- Fixed model configurations.
- 1,000 paired, outcome-stratified bootstrap resamples.

Reproduction checks should retain these settings rather than change
the seed or model configuration to obtain more favorable results.

## Saved notebook outputs

Saved model outputs originate from the course-server analysis.
Historical error outputs were removed from the connection cell
during repository preparation.

Removing saved errors does not repair the original environment.
A fresh ordered run is needed to verify execution on another system.
Do not change shared university packages without checking the cause
of any installation or compatibility error.

## Public repository contents

The repository contains analysis code, SQL, aggregate results,
Python figures, and documentation.

Keep database credentials, local patient-level exports, and split
files containing patient identifiers outside public commits.

## Attribution

The project team is Neeraj Kumar Meka, Shivani Goel, and Srujini Dantuluri.