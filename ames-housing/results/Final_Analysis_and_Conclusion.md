
## Detailed final analysis and conclusion

The project title remains **LightGBM-Based House Price Prediction in Ames, Iowa**. The study first compares eight model types, then evaluates LightGBM encoding, interaction features, target encoding, regularisation, early stopping, linear leaves and LightGBM-only ensembles.

**Final model and optimisation.** The selected configuration is **LightGBM_rich_extra_trees**. Its mean log RMSE across the fixed full-data five folds is **0.12473**, below the LightGBM baseline of **0.13554**, a relative reduction of **7.97%**. The pooled out-of-fold log RMSE is **0.12568**. The final configuration ranks **1** among all candidates examined by pooled OOF error. The strongest non-LightGBM reference is **HistGradientBoosting**, with a mean five-fold error of **0.12619**.

**Why the development-leading ensemble was not directly adopted.** The earlier linear-leaf ensemble led on the 80% development set but was less stable across the full-data five folds. After the comparison was expanded, the LightGBM configuration selected by full-data CV was more suitable as the final model. A more complex ensemble is not necessarily better. Selection is based on actual results using the same observations, folds and metric.

**Model interpretation.** Raw features with high permutation importance include **OverallQual, GrLivArea, TotalBsmtSF, Neighborhood, 2ndFlrSF**. Quality, location, floor area and year-related attributes are important sources of information for the model. Gain and input-sensitivity figures describe how the model uses these variables and cannot be interpreted as causal returns from renovating or changing a property attribute.

**Supported conclusions.** The optimised LightGBM ranks first under these fixed full-data five folds, the configurations compared and the specified log-error metric. The final submission file is generated entirely by LightGBM, maintaining the intended research focus.

**Limitations.** Full-data CV has contributed to model selection. Both the earlier development split and the subsequent 20% split were involved in overall development, so they provide diagnostics on reused data and cannot be claimed as independent test results.



## Final analysis and conclusion

The title remains **LightGBM-Based House Price Prediction in Ames, Iowa**. Eight model types were compared, with further LightGBM experiments involving encoding, engineered features, regularisation, early stopping, linear leaves and LightGBM-only ensembles.

The final configuration is **LightGBM_rich_extra_trees**. Its mean log RMSE across the fixed full-data five folds is **0.12473**, compared with **0.13554** for baseline LightGBM, a relative reduction of **7.97%**. Its pooled OOF log RMSE is **0.12568**. It ranks **1** among the configurations examined by pooled OOF error. The strongest non-LightGBM reference is **HistGradientBoosting**, with mean five-fold log RMSE of **0.12619**.

The development-leading linear-leaf ensemble did not retain its advantage on full-data folds. A random-split LightGBM configuration was therefore selected instead. This demonstrates why a more complex ensemble should not automatically be assumed superior. Final predictions are produced exclusively by LightGBM.

Permutation importance highlights **OverallQual, GrLivArea, TotalBsmtSF, Neighborhood, 2ndFlrSF**. Feature importance and sensitivity explain model behaviour, not causal changes in property value.

Full-data CV was used for final selection, so it is not an independent test. Earlier development and 20% split diagnostics also reuse data involved in overall model development. 
