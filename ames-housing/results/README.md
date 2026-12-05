# Archived research outputs

This folder contains the publishable saved outputs of the final CISC7204 Class E, Team 04 Project Archive. The files are copied from the course archive's `6-output/` directory without recomputing their values. They are a historical snapshot: running either notebook writes its new outputs to the separate, ignored `6-output/` directory, not to `results/`.

The four established portfolio figures and the full five-fold comparison table retain their original public paths. In total, the public snapshot contains 26 figures (10 exploratory and 16 modelling), 11 model/group-level CSV files, the experiment summary JSON and the English detailed conclusion.

## Model evaluation and conclusions

| Archived file | Content |
|---|---|
| [Final_Analysis_and_Conclusion.md](Final_Analysis_and_Conclusion.md) | English analysis, final findings and limitations |
| [lightgbm_experiment_summary.json](lightgbm_experiment_summary.json) | Parameters, rankings, fold/holdout summaries and library versions |
| [full_cv_final_model_comparison.csv](full_cv_final_model_comparison.csv) | All 24 full-data five-fold candidates |
| [lightgbm_full_data_audit.csv](lightgbm_full_data_audit.csv) | Full-data fold means and fold standard deviations |
| [all_model_comparison.csv](all_model_comparison.csv) | Development model comparison |
| [holdout_comparison.csv](holdout_comparison.csv) | Model-level diagnostics on the reused 20% split |
| [price_group_errors.csv](price_group_errors.csv) | Development OOF error by actual-price quartile |
| [lightgbm_parameter_search.csv](lightgbm_parameter_search.csv) | Parameter search results |
| [lightgbm_linear_leaf_search.csv](lightgbm_linear_leaf_search.csv) | Linear-leaf trial summaries |
| [lightgbm_only_ensemble_comparison.csv](lightgbm_only_ensemble_comparison.csv) | LightGBM-only blend comparison |
| [lightgbm_gain_importance.csv](lightgbm_gain_importance.csv) | Gain-based model feature importance |
| [lightgbm_permutation_importance.csv](lightgbm_permutation_importance.csv) | Permutation feature importance |
| [final_lightgbm_treeshap_importance.csv](final_lightgbm_treeshap_importance.csv) | Mean absolute TreeSHAP feature contributions |

The final model-selection scores in the archive are the mean five-fold log RMSE **0.12473** and pooled out-of-fold log RMSE **0.12568** for `LightGBM_rich_extra_trees`. The evaluation is used for model selection, not independent test performance. See the [project methods and limitations](../README.md#validation-scope-and-limitations).

## Figure-to-notebook evidence map

The four figures featured in the portfolio are not new analyses. This map records their archived source sections, data scope and units so a reviewer can connect the visual claims to the notebook and saved outputs.

| Portfolio figure | Notebook and source section | Sample / units | Finding and scope |
|---|---|---|---|
| [SalePrice distribution](figures/eda_02_target_distribution.png) | [Notebook 01](../3-01_Data_Visualization_and_Feature_Analysis.ipynb), Section 3: Target Variable Distribution | 1,460 labelled sales; counts, USD and log1p prices | Skewness 1.883 → 0.121; supports using the transformed training target. |
| [OOF error by actual-price quartile](figures/lgbm_09_price_group_errors.png) | [Notebook 02](../3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb), Section 8: Out-of-Fold Predictions and Residuals | 1,168 development rows; log RMSE and USD MAE | Q1 has the highest selected-model log RMSE (0.15754); Q4 has the largest dollar MAE (about $24,995). These are development diagnostics. |
| [Full-data five-fold audit](figures/lgbm_16_full_data_audit.png) | [Notebook 02](../3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb), Section 12: Review of the Full-Data Five-Fold Results Used for Final Selection | 1,460 labelled sales across five fixed folds; log RMSE, fold standard deviation | Selected mean fold error 0.12473; rankings and fold variation are used for model selection, not independent testing. |
| [Final TreeSHAP summary](figures/lgbm_21_final_treeshap_summary.png) | [Notebook 02](../3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb), Section 16: TreeSHAP Interpretation of the Final LightGBM | First 300 unlabelled test records; absolute and signed contributions in log-price units | `QualityTotalSF` has the largest mean absolute contribution; this describes fitted predictions, not causal effects. |

The full five-criteria visual-design analyses are retained in the corresponding notebook Markdown.

## Figures

The listed PNG files are unchanged copies of the archived research figures. They show summary statistics, model evaluation, feature importance, or non-identifying model contribution/sensitivity visualizations.

### Exploratory data analysis (10)

- [eda_01_missing_values.png](figures/eda_01_missing_values.png) — missing-value proportions
- [eda_02_target_distribution.png](figures/eda_02_target_distribution.png) — sale-price distribution before and after log1p
- [eda_04_quality_boxplots.png](figures/eda_04_quality_boxplots.png) — quality-group price distributions
- [eda_05_neighborhood_prices.png](figures/eda_05_neighborhood_prices.png) — price distributions by larger neighbourhood groups
- [eda_06_correlation_heatmap.png](figures/eda_06_correlation_heatmap.png) — Spearman correlation matrix
- [eda_07_train_test_distribution.png](figures/eda_07_train_test_distribution.png) — train/test feature distributions
- [eda_09_skewness_transform.png](figures/eda_09_skewness_transform.png) — numerical feature transformation
- [eda_10_class_counts.png](figures/eda_10_class_counts.png) — house-class counts
- [eda_11_facility_price.png](figures/eda_11_facility_price.png) — group distributions by amenity presence
- [eda_12_time_coverage.png](figures/eda_12_time_coverage.png) — year/month sale coverage

### LightGBM modelling (16)

- [lgbm_01_all_model_comparison.png](figures/lgbm_01_all_model_comparison.png) — initial development model comparison
- [lgbm_02_accuracy_runtime.png](figures/lgbm_02_accuracy_runtime.png) — error and runtime comparison
- [lgbm_03_configuration_ablation.png](figures/lgbm_03_configuration_ablation.png) — feature/encoding comparison and residual distributions
- [lgbm_05_parameter_search.png](figures/lgbm_05_parameter_search.png) — parameter-search results
- [lgbm_06_hyperparameter_observations.png](figures/lgbm_06_hyperparameter_observations.png) — scores by parameter trial
- [lgbm_07_learning_curve.png](figures/lgbm_07_learning_curve.png) — learning curve
- [lgbm_09_price_group_errors.png](figures/lgbm_09_price_group_errors.png) — OOF error by actual-price quartile
- [lgbm_10_holdout_comparison.png](figures/lgbm_10_holdout_comparison.png) — reused holdout model comparison
- [lgbm_12_gain_importance.png](figures/lgbm_12_gain_importance.png) — gain importance
- [lgbm_13_permutation_importance.png](figures/lgbm_13_permutation_importance.png) — permutation importance
- [lgbm_14_prediction_sensitivity.png](figures/lgbm_14_prediction_sensitivity.png) — prediction sensitivity with anonymous example trajectories and a mean trend
- [lgbm_16_full_data_audit.png](figures/lgbm_16_full_data_audit.png) — full-data five-fold audit
- [lgbm_18_extended_optimization.png](figures/lgbm_18_extended_optimization.png) — extended optimisation
- [lgbm_19_final_development_comparison.png](figures/lgbm_19_final_development_comparison.png) — final development-stage comparison
- [lgbm_20_final_full_cv_selection.png](figures/lgbm_20_final_full_cv_selection.png) — final full-data selection
- [lgbm_21_final_treeshap_summary.png](figures/lgbm_21_final_treeshap_summary.png) — aggregate feature importance and anonymous signed contribution distribution

The archived [EDA notebook](../3-01_Data_Visualization_and_Feature_Analysis.ipynb) and [modelling notebook](../3-02_LightGBM_Model_Comparison_and_Final_Conclusion.ipynb) each contain the applicable Alberto Cairo five-criteria visual-design analyses.

## Course-only and reproducible locally

The following original files are intentionally not redistributed in this public copy:

- Kaggle competition inputs: `2-Data sets/train.csv`, `2-Data sets/test.csv`, and the course copy of `7-data_description.txt`. See [dataset instructions](../2-Data%20sets/README.md) to obtain the source files.
- Individual-record outputs: `6-output/holdout_errors.csv` and `6-output/lightgbm_final_submission.csv`.
- Figures with actual-value scatter points, individual prediction/error records, submission IDs or identified local case analyses: `eda_03_numeric_relationships.png`, `eda_08_engineered_features.png`, `lgbm_04_oof_predictions.png`, `lgbm_08_before_after_oof.png`, `lgbm_11_holdout_diagnostics.png`, `lgbm_15_local_case_sensitivity.png`, `lgbm_17_submission_diagnostics.png`, and `lgbm_22_final_treeshap_case.png`.
- Saved notebook cell outputs, which include raw data previews, row-level diagnostics and predictions. The two public notebooks preserve all source cells and Markdown, with execution outputs cleared.

All 34 archived figures, the complete results, and the executed notebooks are retained in the original course copy. The local notebooks can recreate them after authorized data access, following the [run instructions](../README.md#installation-and-execution). Do not commit generated row-level results or executed notebooks containing competition records.
