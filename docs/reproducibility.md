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

### Option A: University MySQL database

1. Open notebooks/AML_Project.ipynb on the university Jupyter server.
2. Set DATA_SOURCE = "mysql" in the first code cell.
3. Confirm the database name and that aml_model_table exists.
4. Select a Python environment containing mysqlclient and the
   analysis dependencies.
5. Restart the kernel and run all cells in order.
6. Enter your own database credentials when prompted.

The localhost connection refers to the machine running the notebook.
It does not automatically connect Codespaces to the university server.

### Option B: Local CSV export

1. Place the final export at local_data/aml_model_table.csv.
2. Use Python 3.12.3 with the analysis dependencies and ipykernel.
3. Select that environment as the notebook kernel.
4. Set DATA_SOURCE = "csv" in the first code cell.
5. Restart the kernel and run all cells in order.

The local_data folder is ignored by Git.
Patient-level files are not included in public commits.

Export cells save results in results/ and figures in figures/.
Existing files may be overwritten.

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

## Saved notebook outputs and validation

The repository notebook contains a completed execution on the
university Jupyter server, reading aml_model_table directly from MySQL.

The notebook was restarted and all analysis cells were run in order.
Six regenerated result files matched the saved originals within
relative and absolute numeric tolerances of 1e-12.

A separate CSV-mode execution in Codespaces also reproduced those
six result files. This was supplementary verification, not a
replacement for the course-required database workflow.

The original environment record is results/software_versions.csv.
The supplementary CSV environment is recorded separately in
results/reproduction_software_versions.csv.

See [the validation record](validation.md) for details.

The raw-source SQL workflow was not rebuilt during these checks.
Successful execution against an existing model table does not
verify reconstruction from the original source files.

## Public repository contents

The repository contains analysis code, SQL, aggregate results,
Python figures, and documentation.

Keep database credentials, local patient-level exports, and split
files containing patient identifiers outside public commits.

## Attribution

The project team is Neeraj Kumar Meka, Shivani Goel, and Srujini Dantuluri.