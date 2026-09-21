# Acitretin chemoprevention of keratinocyte carcinoma

Analysis and figure-generation code for the multi-site retrospective study of acitretin for chemoprevention of cutaneous squamous cell carcinoma (SCC) in immunocompetent and immunosuppressed patients.

`main_analysis.ipynb` is the notebook that produced every figure, table and estimate reported in the manuscript. `figures/` holds the figures it generates.

## Data

The patient-level data are not included. The notebook expects two files in the same folder:

- `Final Dataset 9_21_26.xlsx`, the REDCap export with the study team's corrections
- `discontinuation_reason_coding.csv`, the adverse-effect coding of the free-text discontinuation reasons (columns `free_text`, `adverse_effect`, `category`)

## Running

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt
mkdir -p outputs
.venv/bin/jupyter nbconvert --to notebook --execute --output-dir=outputs main_analysis.ipynb
```

The notebook reads the team's exclusions from the workbook's `excluded_20260815` column and checks the resulting cohort against `in_final_cohort`.

The command saves the executed notebook under `outputs/`. Tables and the patient-labelled figure go to `outputs/final_10yearszero/`. Keep that directory private and clear cell outputs before committing notebook edits. The remaining figures go to `figures/`.

## Methods summary

- Cohort: at least one biopsy-proven invasive SCC in the 10 years before the first acitretin dose, on acitretin for the first 3 consecutive months, and a recorded Year-1 pre-treatment SCC count. The patient flow is written to `table_patient_flow.csv`.
- Follow-up is censored at the first month with a zero or missing dose.
- Primary analysis: paired, self-controlled negative binomial GEE of SCC counts on an on-drug indicator, offset by log person-months, clustered by patient, exchangeable working correlation, robust standard errors.
- Mean cumulative function: Nelson-Aalen estimator with the Lawless-Nadeau robust variance.
- Analyses over a multi-year pre-treatment window include only patients with a recorded count in every year of that window.

## Citation

If you use any part of this codebase in your research, please cite our paper. The manuscript is in preparation; the citation will follow here.

---

Code by [@alyakin314](https://github.com/alyakin314), with friend Claude.
