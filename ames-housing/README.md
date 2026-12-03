# LightGBM-Based House Price Prediction in Ames, Iowa

University of Macau · CISC7204 Data Science and Data Visualization · Class E, Team 04

## Project overview

This is a Team 04 case study in Yu Yishan’s personal data science portfolio. The [materials index](MATERIALS.md) identifies the course and technical artifacts. The [contribution note](CONTRIBUTIONS.md) describes my documented work as Team Scribe.

### Research question and objectives

How does a refined LightGBM model compare with regression baselines on the same Ames housing folds, and which price groups have the largest prediction errors? The team used historical sales from 2006–2010 to compare models, check the distribution of errors, and explain predictions with TreeSHAP.

### Research methodology

The EDA notebook inspects the target, the meaning of missing values, and relationships between features and prices. The modelling notebook uses `log1p(SalePrice)` as its target and builds domain features that combine quality, area and other housing attributes. Candidate models are compared on shared validation folds, using transformations fitted within each fold. The initial 80/20 split supports development diagnostics. The final five-fold audit compares 24 configurations on all 1,460 labelled sales and selects the model for refitting. The refitted model generates competition predictions for the unlabelled test rows and provides TreeSHAP explanations.

## Results

The selected model, `LightGBM_rich_extra_trees`, combines engineered housing features, native categorical encoding, and LightGBM with `extra_trees` enabled. On the five fixed model-selection folds across all **1,460** labelled sales, its **mean fold log RMSE was 0.12473** and its **pooled out-of-fold log RMSE was 0.12568**. The mean fold log RMSE was **7.97%** lower than the ordinal LightGBM baseline (0.13554) and **10.49%** lower than linear regression (0.13935).

The fold mean averages the five fold RMSEs. The pooled metric takes one RMSE over all fold-out predictions. The [five-fold comparison CSV](results/full_cv_final_model_comparison.csv) contains all 24 archived configurations, with fold means, fold standard deviations, pooled scores, and CV runtimes. These are model-selection results using `log1p(SalePrice)`.

### SalePrice Distribution

![Histograms of sale prices on the original USD and log1p scales](results/figures/eda_02_target_distribution.png)

Both panels use the same 1,460 sales, shown first in USD and then after `log1p` transformation. Skewness fell from 1.883 to 0.121 after the transformation.

### OOF Error by Actual Price Quartile

![Log RMSE and USD mean absolute error by actual price quartile, for the baseline and selected LightGBM models](results/figures/lgbm_09_price_group_errors.png)

In the 1,168-row development split, the selected model had its largest dollar MAE in the most expensive quartile (about $24,995) and its largest log RMSE in the least expensive quartile (0.15754). The two panels show why the choice of units matters when describing where errors concentrate.

### Full Data Five Fold Model Audit

![Mean five-fold log RMSE with fold standard deviations and the individual fold scores for three leading comparisons](results/figures/lgbm_16_full_data_audit.png)

The left panel compares the selected model with reference configurations using fold means. Error bars are fold standard deviations. The right panel shows individual scores on the same five folds for the selected model, the LightGBM baseline, and Histogram Gradient Boosting.

### TreeSHAP Feature Contributions

![Mean absolute TreeSHAP importance and distributions of signed model contributions for 300 unlabelled test records](results/figures/lgbm_21_final_treeshap_summary.png)

`QualityTotalSF` had the largest mean absolute contribution in the first 300 unlabelled test records. The right panel shows anonymous, signed feature contributions in log-price units. TreeSHAP describes the fitted model’s predictions. Causal effects are outside the scope of this analysis.

## Data access

The Kaggle competition provides `train.csv` (1,460 rows × 81 columns) and `test.csv` (1,459 rows × 80 columns). Both contain the same 79 predictors and an `Id` column. The labelled training file also contains `SalePrice`. Dean De Cock’s Ames Housing article provides background on the dataset. [Ames source article](https://doi.org/10.1080/10691898.2011.11889627)

Kaggle’s data page lists **MIT** as the dataset licence and requires acceptance of the competition rules to access the files. Sign in to your own Kaggle account, review and accept the applicable competition rules, and download `train.csv` and `test.csv` into `ames-housing/` alongside the notebooks. The original data dictionary is available from the same data page. This folder distributes the team’s analysis code, figures and model-level summaries. Keep the competition inputs and generated row-level outputs in your local copy. [Kaggle data and licence](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data?select=train.csv) · [Competition rules](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/rules)

## Repository contents

```text
ames-housing/
├── 01_数据可视化与特征分析.ipynb
├── 02_LightGBM建模对比与最终结论.ipynb
├── Codebook.md
├── CONTRIBUTIONS.md
├── MATERIALS.md
├── README.md
├── requirements.txt
├── .gitignore
└── results/
    ├── full_cv_final_model_comparison.csv
    └── figures/
        ├── eda_02_target_distribution.png
        ├── lgbm_09_price_group_errors.png
        ├── lgbm_16_full_data_audit.png
        └── lgbm_21_final_treeshap_summary.png
```

The [Codebook](Codebook.md) describes the predictors, derived features and preprocessing. The two notebooks contain the Alberto Cairo visual-design analyses. A local run generates additional figures and prediction files under `output/`.

## Installation and execution

From the root of the personal project repository, place both downloaded CSVs alongside the Ames notebooks and open this project’s environment on macOS or Linux.

```bash
cd ames-housing
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On Windows, run the following commands in PowerShell from the personal repository’s root.

```powershell
cd ames-housing
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

Keep Jupyter’s working directory at `ames-housing/`. Each notebook reads both CSVs relative to this folder. If LightGBM cannot load, follow its platform-specific instructions. [LightGBM installation guide](https://lightgbm.readthedocs.io/en/stable/Installation-Guide.html)

1. Run `01_数据可视化与特征分析.ipynb` for exploratory analysis, data checks and feature previews.
2. Run `02_LightGBM建模对比与最终结论.ipynb` for preprocessing, candidate comparison, the five-fold audit, refitting, prediction export and TreeSHAP. The locally generated `output/lightgbm_final_submission.csv` contains dollar predictions in test-ID order.

The archived run recorded LightGBM 4.7.0, scikit-learn 1.9.0, pandas 3.0.3 and NumPy 2.4.6. Dependencies are listed in [requirements.txt](requirements.txt).

## Validation scope and limitations

The reported model scores, figures and predictions come from the archived run. Prior execution checks ran the EDA notebook and exercised the original feature transformations on one development fold and the test input. For this publication package, the figures and CSV were matched to the course archive and repository paths were checked locally.

The five-fold evaluation supported model selection. The reused 20% split serves as a diagnostic. Independent test performance and a verified Kaggle leaderboard score remain unmeasured. The single-city historical sample and different tuning budgets limit generalisation. Structural missingness and errors for rare or expensive homes remain areas for further study.

## Project status and future improvements

The archived exploratory analysis, model comparison, figures and explanations document the team’s completed research. A future study could hold out later sales for temporal validation and investigate the larger dollar errors among expensive homes. The [materials index](MATERIALS.md) records where to review the other course artifacts and which links will be added when available.

## Declaration of AI Use

OpenAI Codex assisted with source comparison, editing the course report and slides, preparing explanatory notebook Markdown, repository documentation and packaging, and checking files and evaluation figures. The original notebooks and archived team analysis supply the model results and figures presented here.

## Team contributions

Team 04 coordinated the project, reviewed the data and analysis, developed the notebooks, documented the work and prepared the course report and presentation.

## My individual contributions

I prepared the first meeting minutes, compiled the APA reference list, maintained the shared folder and version record, and prepared the closing section of the presentation. [Individual contribution and learning note](CONTRIBUTIONS.md)
