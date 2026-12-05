# LightGBM-Based House Price Prediction in Ames, Iowa

University of Macau · CISC7204 Data Science and Data Visualization · Class E, Team 04

## Project overview

This is a Team 04 case study in Yu Yishan’s personal data science portfolio. The [materials index](MATERIALS.md) identifies the course and technical artifacts. The [contribution note](CONTRIBUTIONS.md) describes my documented work as Team Scribe.

**Project status:** the semester's team research and final course archive are complete. The public technical release is synchronized with the archive; independent external validation remains future work.

This public repository is synchronized with the team's final course Project Archive. The two English notebooks retain the archived source code and Markdown, including the visual-design analyses. Their saved cell outputs are cleared for public release; selected non-identifying figures and model-level results are preserved separately in [results/](results/README.md). The full course archive is not republished here.

### Research question and objectives

How does a refined LightGBM model compare with regression baselines on the same Ames housing folds, and which price groups have the largest prediction errors? The team used historical sales from 2006–2010 to compare models, check the distribution of errors, and explain predictions with TreeSHAP.

The objectives are reproducible data preparation, improvement over ordinal LightGBM and linear regression baselines, careful documentation of prediction limitations, and a validated prediction CSV generated locally by the notebook.

### Research methodology

The EDA notebook inspects the target, the meaning of missing values, and relationships between features and prices. The modelling notebook uses `log1p(SalePrice)` as its target and builds domain features that combine quality, area and other housing attributes. Candidate models are compared on shared validation folds, using transformations fitted within each fold. The initial 80/20 split supports development diagnostics. The final five-fold audit compares 24 configurations on all 1,460 labelled sales and selects the model for refitting. The refitted model generates competition predictions for the unlabelled test rows and provides TreeSHAP explanations.

## Results

The selected model, `LightGBM_rich_extra_trees`, combines engineered housing features, native categorical encoding, and LightGBM with `extra_trees` enabled. On the five fixed model-selection folds across all **1,460** labelled sales, its **mean fold log RMSE was 0.12473** and its **pooled out-of-fold log RMSE was 0.12568**. The mean fold log RMSE was **7.97%** lower than the ordinal LightGBM baseline (0.13554) and **10.49%** lower than linear regression (0.13935).

The fold mean averages the five fold RMSEs. The pooled metric takes one RMSE over all fold-out predictions. The [five-fold comparison CSV](results/full_cv_final_model_comparison.csv) contains all 24 archived configurations, with fold means, fold standard deviations, pooled scores, and CV runtimes. These are model-selection results using `log1p(SalePrice)`.

Additional evaluation tables, tuning results, feature-importance summaries, archived parameters and versions, the English final conclusion, and other public-safe figures are indexed in [Archived research outputs](results/README.md). These are saved artifacts from the team's archived run, not new experiments.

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

Kaggle’s data page lists **MIT** in the dataset metadata and requires acceptance of the competition rules to access the files. The course archive contains the inputs and the source dictionary, but the public repository does not redistribute them. Sign in to your own Kaggle account, review and accept the applicable competition rules, and place the downloaded files in `ames-housing/2-Data sets/` (see the [dataset instructions](2-Data%20sets/README.md)). Keep the competition inputs and generated individual-record outputs in your authorized local copy. [Kaggle data and licence](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data?select=train.csv) · [Competition rules](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/rules)

## Repository contents

```text
ames-housing/
├── 3-01_Data_Visualization_and_Feature_Analysis.ipynb
├── 3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb
├── 2-Data sets/
│   ├── README.md                # Data access instructions (tracked)
│   ├── train.csv                # Download locally; not tracked
│   └── test.csv                 # Download locally; not tracked
├── Codebook.md
├── CONTRIBUTIONS.md
├── MATERIALS.md
├── README.md
├── requirements.txt
├── 9-GitHub_URL.md                # Original team repository address
├── .gitignore
├── results/                      # Public, archived results (not generated here)
│   ├── README.md
│   ├── full_cv_final_model_comparison.csv
│   ├── lightgbm_experiment_summary.json
│   ├── Final_Analysis_and_Conclusion.md
│   ├── ...                        # Other model-level CSVs
│   └── figures/                   # 26 archived course figures
└── 6-output/                     # Created by notebook runs; not tracked
    └── figures/
```

The [Codebook](Codebook.md) describes the actual CSV fields, derived features and preprocessing. The [EDA notebook](3-01_Data_Visualization_and_Feature_Analysis.ipynb) and [modelling notebook](3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb) contain all four archived visual-design analyses, each applying Alberto Cairo's five design criteria (effective, truthful, functional, beautiful and insightful). The public archive copies of the figures are under `results/figures/`, preserving the portfolio's existing links; local runs generate the complete set of figures and prediction files independently under `6-output/`. See the [results index](results/README.md) for published and course-only artifacts.

## Installation and execution

Clone or download the [personal project repository](https://github.com/mc65661/data-science-project) and use Python 3.10 or newer, as specified by the modelling notebook. From the root of the cloned or downloaded repository, place the downloaded CSVs in `ames-housing/2-Data sets/`, not alongside the notebooks, and open this project’s environment on macOS or Linux.

```bash
cd ames-housing
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m notebook
```

On Windows, run the following commands in PowerShell from the personal repository’s root.

```powershell
cd ames-housing
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m notebook
```

Keep Jupyter’s kernel working directory at `ames-housing/`, the folder containing the two notebooks. Both notebooks independently resolve `Path.cwd() / '2-Data sets'` for the input CSVs and write to `6-output/`, including `6-output/figures/`. If LightGBM cannot load, follow its platform-specific instructions. [LightGBM installation guide](https://lightgbm.readthedocs.io/en/stable/Installation-Guide.html)

1. Run [3-01_Data_Visualization_and_Feature_Analysis.ipynb](3-01_Data_Visualization_and_Feature_Analysis.ipynb) for exploratory analysis, data checks and feature previews.
2. Run [3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb](3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb) for preprocessing, candidate comparison, the five-fold audit, refitting, prediction export and TreeSHAP. The locally generated `6-output/lightgbm_final_submission.csv` contains 1,459 finite, positive dollar predictions in test-ID order, using `expm1` and a minimum of USD 1. The row-level file is not committed.

The archived run recorded LightGBM 4.7.0, scikit-learn 1.9.0, pandas 3.0.3 and NumPy 2.4.6, as recorded in the [saved experiment summary](results/lightgbm_experiment_summary.json). [requirements.txt](requirements.txt) retains the original minimum dependency versions rather than claiming to be a fully pinned environment. Record the Python and package versions used in a new run (for example, with `python --version` and `python -m pip freeze`); platform and version differences can affect numerical results or runtimes.

### Local verification checklist

1. Confirm the notebook kernel is running from `ames-housing/` and both expected CSV names are present under `2-Data sets/`. The notebooks check input shapes (1,460 × 81 and 1,459 × 80), unique IDs and shared predictors.
2. Check that the environment installs successfully and `pip check` reports no conflicting installed dependencies.
3. Run the EDA notebook before the modelling notebook. The complete local run writes charts and evaluation outputs under `6-output/`; the public `results/` snapshot is not overwritten by the notebooks.
4. Compare the new five-fold configuration table to the [archived table](results/full_cv_final_model_comparison.csv), distinguishing fold-mean and pooled OOF log RMSE. The archived values are 0.12473 and 0.12568 respectively; they are selection metrics, not guaranteed fresh-run values.
5. Check the local prediction export has 1,459 unique test IDs in the original order with finite, positive USD predictions. Keep that file and other individual-record outputs local.

The [figure-to-notebook evidence map](results/README.md#figure-to-notebook-evidence-map) connects each of the four portfolio charts to its notebook section, sample or split and metric units. The archive synchronization checked the public source cells, saved result files and paths; a complete fresh model run is not claimed.

## Validation scope and limitations

The reported model scores, figures and predictions come from the archived run. The final archive documents prior execution checks of the EDA notebook and original feature transformations on one fold and the test input. For this synchronization, the notebook source, public saved figures, result files and repository paths were checked against the final archive without retraining, rerunning the notebooks, or altering the reported results. The original notebook outputs, row-level prediction and error files, and selected individual-record figures remain in the course copy.

The five-fold evaluation supported model selection. The reused 20% split serves as a diagnostic. Independent test performance and a verified Kaggle leaderboard score remain unmeasured. The single-city historical sample and different tuning budgets limit generalisation. Structural missingness and errors for rare or expensive homes remain areas for further study.

## Project status and future improvements

The archived exploratory analysis, model comparison, figures and explanations document the team's completed semester research. A future study could hold out later sales for temporal validation and investigate the larger dollar errors among expensive homes. The [materials index](MATERIALS.md) identifies the finalized materials, their public links and course-only access routes.

## Declaration of AI Use

OpenAI Codex assisted with source comparison, editing the course report and slides, preparing explanatory notebook Markdown, repository documentation and packaging, and checking files and evaluation figures. The original notebooks and archived team analysis supply the model results and figures presented here.

## Team contributions

Team 04 coordinated the project, reviewed the data and analysis, developed the notebooks, documented the work and prepared the course report and presentation.

The original team project repository address is recorded in the archived [9-GitHub_URL.md](9-GitHub_URL.md): [CISC7204 Class E – Team 04](https://github.com/niejingxian57-blip/CISC7204-Class-E-Team-04). This personal portfolio repository documents the team research and individual contributions; it does not replace the team's course repository.

## My individual contributions

As Team Scribe, I prepared Work Plan 01 and the first meeting minutes, compiled APA references, maintained the shared documentation and version record, and organized the English notebook explanations. With AI assistance, I led the assembly of the final archive, report and presentation, recorded the team demo, and prepared the closing presentation section. The underlying model development and research outputs remain team work. [Individual contribution and learning note](CONTRIBUTIONS.md)
