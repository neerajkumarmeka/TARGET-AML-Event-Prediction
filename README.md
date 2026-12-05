# TARGET AML Event Prediction

Predicting recorded two-year events in pediatric acute myeloid
leukemia and assessing the added value of selected genetic markers.

**Course:** INFO I501, Fall 2026  
**Team:** Neeraj Kumar Meka, Shivani Goel, and Srujini Dantuluri

## Research question

Does adding FLT3-ITD, NPM1, CEBPA, t(8;21), and inv(16) improve
prediction beyond age, recorded sex, white blood cell count,
and bone marrow/peripheral blood blast percentages?

## Main findings

The primary decision tree’s held-out balanced accuracy increased
from 0.549 to 0.603 after adding genetics. The improvement was
5.44 percentage points, with a 95% paired bootstrap interval
from −0.40 to 11.07 percentage points. Improvement remains uncertain
for this primary comparison.

The secondary clinical-plus-genetic logistic regression achieved
balanced accuracy 0.623 and AUROC 0.654. Its improvement was
8.39 percentage points, with a 95% interval from 2.37 to 14.36
percentage points.

Performance was modest and varied across trials. This project is
a research analysis, not a clinical decision tool.

![Added predictive value of genetics](figures/genetic_added_value_confidence_intervals.png)

## Cohort and evaluation

| Item | Value |
|---|---:|
| Eligible children | 1,882 |
| Early-censored children excluded from binary modeling | 65 |
| Labeled children | 1,817 |
| Events by day 730 | 944 |
| No event by day 730 | 873 |
| Training patients | 1,453 |
| Test patients | 364 |

The analysis uses an outcome-stratified 80/20 split, seed 501,
and five-fold training cross-validation. Preprocessing and RFE
use training data only.

The decision tree is primary. Logistic regression and random forest
are secondary comparisons, alongside a majority benchmark.
Exploratory leave-one-trial-out evaluation assesses variation
within TARGET.

## Results

| Algorithm | Clinical balanced accuracy | Clinical + genetics balanced accuracy | Combined AUROC |
|---|---:|---:|---:|
| Decision tree | 0.549 | 0.603 | 0.599 |
| Logistic regression | 0.539 | 0.623 | 0.654 |
| Random forest | 0.539 | 0.582 | 0.628 |
| Majority benchmark | 0.500 | 0.500 | 0.500 |

![Held-out ROC curves](figures/test_roc_curves.png)

## Repository guide

| Location | Contents |
|---|---|
| [Analysis notebook](notebooks/AML_Project.ipynb) | Code, saved outputs, and interpretation |
| [SQL workflow](sql/README.md) | Source preparation and model-table construction |
| [Final report](docs/final_report.md) | Methods, findings, and limitations |
| [Data dictionary](docs/data_dictionary.md) | Variables and coding |
| [Reproduction guide](docs/reproducibility.md) | Database requirements and execution instructions |
| [Results](results/) | Aggregate metrics and feature lists |
| [Figures](figures/) | Python-generated visualizations |
| [Requirements](requirements.txt) | Reported analysis package versions |

## Running the project

The primary course workflow uses phpMyAdmin/MySQL for data storage
and preparation, followed by Python analysis on the university
Jupyter server.

The notebook defaults to DATA_SOURCE = "mysql".

A fresh university MySQL execution reproduced six saved result
files within relative and absolute numeric tolerances of 1e-12.
The repository notebook contains that completed execution.

CSV mode is available for supplementary reproduction using a local
model-table export. A separate CSV-mode run also reproduced the results.

Patient-level files and database credentials are not included
in public commits.

See the [reproduction guide](docs/reproducibility.md) and
[validation record](docs/validation.md).

## Attribution

The SQL preparation script was authored by Shivani Goel;
its original credit is retained.

AI assistance supported code drafting, debugging, documentation,
and review. Team members remain responsible for checking the work
and following course disclosure requirements.

## Project status

The analysis and repository preparation are complete.

The university MySQL execution and supplementary CSV reproduction
matched all six reference result files within relative and absolute
numeric tolerances of 1e-12.

SQL preparation scripts, analysis code, results, and execution
instructions are included.

## Data source and access

This project uses open-access clinical data from the National Cancer
Institute’s TARGET Acute Myeloid Leukemia resources.

Official sources:

- [GDC TARGET-AML project](https://portal.gdc.cancer.gov/projects/TARGET-AML)
- [NCI Childhood Cancer Data Catalog: TARGET-AML](https://datacatalog.ccdi.cancer.gov/dataset/TARGET-AML)

The model table combines clinical spreadsheets covering Discovery,
Validation, LowDepth, AAML1031, and Additional cohorts. Outcomes were
cross-checked against GDC follow-up data.

The derived table contains 1,882 eligible children, including 1,817
with known two-year outcomes.

Patient-level files are not bundled in this repository.
Source access links and SQL preparation instructions are provided.