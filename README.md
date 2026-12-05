# Yu Yishan’s Data Science Projects

University of Macau · Master of Data Science – Marketing Analytics

[Personal portfolio](https://mc65661.github.io/data-science-portfolio/)

## Featured semester project

**LightGBM-Based House Price Prediction in Ames, Iowa** is a CISC7204 Team 04 project on historical residential sale prices. It asks how a LightGBM model with engineered housing features compares with regression baselines on the same five folds, and which price groups have the largest prediction errors. I served as Team Scribe, preparing planning and meeting records, organizing references and versions, editing English notebook explanations, and helping communicate the team's results. With AI assistance, I led the assembly of the final archive, report and presentation; I also recorded the team demo. The modelling pipeline and research results are the team's work.

**Project status:** the semester project and final archive are complete, and the public technical materials are synchronized with the archive. Independent external validation and a verified Kaggle leaderboard score remain future work.

| Selected model | Mean five-fold log RMSE | Pooled OOF log RMSE |
|---|---:|---:|
| Rich features + Extra Trees LightGBM | 0.12473 | 0.12568 |

The scores support model selection on the 1,460 labelled sales. The mean fold error is 7.97% lower than the ordinal LightGBM baseline and 10.49% lower than the linear model. The study uses 2006–2010 records from one city and leaves independent validation open.

![Distribution of training sale prices before and after log1p transformation](ames-housing/results/figures/eda_02_target_distribution.png)

The raw prices are right-skewed. The log scale reduces skewness and is the scale used for model selection.

![Development errors by actual price quartile for the baseline and selected LightGBM models](ames-housing/results/figures/lgbm_09_price_group_errors.png)

The highest-priced quartile has the largest dollar MAE. The lowest-priced quartile has the largest log RMSE. These group results come from the development split.

![Five-fold comparison of the selected model and reference configurations](ames-housing/results/figures/lgbm_16_full_data_audit.png)

The full-data audit compares fold means and shows how scores vary across identical folds. The result supports selecting a model within this dataset.

![TreeSHAP feature importance and signed contributions for 300 unlabelled test records](ames-housing/results/figures/lgbm_21_final_treeshap_summary.png)

`QualityTotalSF` had the largest mean absolute model contribution in the selected test subset. The chart explains fitted predictions and has no causal interpretation.

## Data, methods and reproducibility

The data come from Kaggle's [House Prices – Advanced Regression Techniques competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data?select=train.csv): 1,460 labelled training sales, 1,459 unlabelled prediction rows and 79 predictors. The metadata lists MIT, but access to the competition files requires agreeing to the [competition rules](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/rules). Raw inputs, the original dictionary and individual-record prediction/error files are not redistributed here; obtain the data through the official source.

The team modelled `log1p(SalePrice)`, engineered housing features, fitted learned preprocessing inside the validation folds, compared candidate models and refitted the selected LightGBM on the labelled data. The scores above supported model selection rather than independent testing.

To reproduce the analysis locally, place the two CSV files in `ames-housing/2-Data sets/` and use Python 3.10 or newer. From the cloned repository:

```bash
cd ames-housing
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Run Notebook 01, then Notebook 02, keeping the kernel working directory at `ames-housing/`. New outputs are generated locally under `6-output/`; the original public figures and model-level tables under `results/` remain the saved course evidence. The detailed guide below includes Windows instructions, checks and limitations.

- [Project README: objectives, methods, results and reproducibility](ames-housing/README.md)
- [Official data access and local setup](ames-housing/2-Data%20sets/README.md)
- [Notebook 01 – Data Visualization and Feature Analysis](ames-housing/3-01_Data_Visualization_and_Feature_Analysis.ipynb)
- [Notebook 02 – LightGBM Model Comparison and Final Conclusion](ames-housing/3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb)
- [Project Codebook](ames-housing/Codebook.md) · [Dependencies](ames-housing/requirements.txt)
- [Archived results, 26 figures and four-figure evidence map](ames-housing/results/README.md)
- [Semester project materials and where to find them](ames-housing/MATERIALS.md)
- [My individual contributions](ames-housing/CONTRIBUTIONS.md)
- [Full 24-configuration comparison](ames-housing/results/full_cv_final_model_comparison.csv)

The [personal portfolio and reflection](https://mc65661.github.io/data-science-portfolio/#learning) explain the skills demonstrated, individual work, and specific next improvements. The public notebooks retain the team's archived source and Markdown with saved outputs cleared to avoid exposing embedded records.

## Earlier project

[Iris Petal Measurements](IRIS.md) explores how petal length and width differ among three species. The original [notebook](iris_analysis.ipynb), [box plot](petal_length_boxplot.png), [scatter plot](petal_scatter.png) and [Iris dependencies](requirements.txt) remain in this repository.
