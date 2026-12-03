# Yu Yishan’s Data Science Projects

University of Macau · Master of Data Science – Marketing Analytics

[Personal portfolio](https://mc65661.github.io/data-science-portfolio/)

## Featured semester project

**LightGBM-Based House Price Prediction in Ames, Iowa** is a CISC7204 Team 04 project on historical residential sale prices. It asks how a LightGBM model with engineered housing features compares with regression baselines on the same five folds. I served as Team Scribe, preparing the first meeting minutes, organizing references, maintaining the shared version record and preparing the closing presentation section.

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

- [Project methods, all four figures, data access and run instructions](ames-housing/README.md)
- [Semester project materials and where to find them](ames-housing/MATERIALS.md)
- [My individual contributions](ames-housing/CONTRIBUTIONS.md)
- [Full 24-configuration comparison](ames-housing/results/full_cv_final_model_comparison.csv)

For the Ames notebooks, use the dependencies in [`ames-housing/requirements.txt`](ames-housing/requirements.txt) and follow the [run sequence](ames-housing/README.md#installation-and-execution).

## Earlier project

[Iris Petal Measurements](IRIS.md) explores how petal length and width differ among three species. The original [notebook](iris_analysis.ipynb), [box plot](petal_length_boxplot.png), [scatter plot](petal_scatter.png) and [Iris dependencies](requirements.txt) remain in this repository.
