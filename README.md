# TARGET-AML-Event-Prediction
Predicting two-year event outcomes in pediatric AML and assessing the added value of genetic markers using SQL and Python.
## Data source and access

This project uses clinical data from the National Cancer Institute’s
Therapeutically Applicable Research to Generate Effective Treatments
(TARGET) Acute Myeloid Leukemia project.

Official sources:

- [NCI Childhood Cancer Data Catalog: TARGET-AML](https://datacatalog.ccdi.cancer.gov/dataset/TARGET-AML)
- [GDC TARGET-AML project portal](https://portal.gdc.cancer.gov/projects/TARGET-AML)

The modeling table was constructed from TARGET AML clinical spreadsheets
covering Discovery, Validation, LowDepth, AAML1031, and Additional cohorts.
Merged outcomes were cross-checked against GDC follow-up data.

The final table contains 1,882 eligible children, including 1,817 with
known two-year outcomes. This table is a project-derived dataset,
not a file downloaded directly from the portal.

Patient-level files are not bundled in this repository. Obtain the
source clinical files through the official resources above and follow
the SQL preparation workflow to construct the model table.