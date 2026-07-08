# Beyond BMI: Metabolically Unhealthy Normal-Weight Individuals

Analysis code accompanying the manuscript *"Central obesity, not BMI, is associated with metabolic dysfunction in normal-weight adults"*, submitted to the *Journal of Emerging Investigators*.

## What this is

This repository contains the full, reproducible analysis pipeline used in the manuscript, using publicly available data from the National Health and Nutrition Examination Survey (NHANES) 2017–March 2020 cycle.

The notebook:
1. Downloads NHANES data directly from CDC servers (no local files needed)
2. Applies inclusion/exclusion criteria to build the analytic sample
3. Constructs the metabolic health outcome variable (harmonized ATP III criteria)
4. Cleans and recodes variables (NHANES special codes, skip-pattern logic)
5. Produces Table 1 (descriptive statistics)
6. Runs multiple imputation and a multivariable logistic regression
7. Trains and evaluates Logistic Regression, Random Forest, and XGBoost models on a held-out test set
8. Computes SHAP feature importance
9. Runs an exploratory clustering analysis (PCA, K-means)
10. Regenerates all manuscript figures

## How to run it

**Option A — Google Colab (recommended, no setup required):**
Open `Beyond_BMI_MUNW_Analysis.ipynb` in [Google Colab](https://colab.research.google.com/) and run all cells top to bottom. Takes approximately 3–5 minutes.

**Option B — Locally:**
```bash
pip install -r requirements.txt
jupyter notebook Beyond_BMI_MUNW_Analysis.ipynb
```

## Data

This notebook downloads data directly from the CDC's public NHANES servers at runtime. No data files are stored in this repository. NHANES data is de-identified and publicly available; see the [NHANES website](https://www.cdc.gov/nchs/nhanes/index.htm) for details.

## Citation

If you use this code, please cite the accompanying manuscript (citation to be added upon publication).

## License

MIT License — see `LICENSE` file.
