# Ames Housing – dataset access

This folder is the local input directory for both Team 04 notebooks. Only this instruction file is tracked. The source CSVs and full competition dictionary remain in the authorized course/local copy.

## Source and permissions

- [Kaggle: House Prices – Advanced Regression Techniques (data)](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data?select=train.csv)
- [Kaggle competition rules](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/rules)
- De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education, 19*(3). [DOI](https://doi.org/10.1080/10691898.2011.11889627)

Kaggle lists MIT in the dataset metadata, but access to the competition files requires accepting its rules. To respect the gated access and the final course archive's public-release distinction, this repository does not copy the competition inputs or original data description. Obtain them directly from Kaggle and observe the applicable rules.

## Local setup

1. Sign in to Kaggle and review and accept the competition rules.
2. Download the official data files and extract `train.csv` and `test.csv` into this folder, keeping their names unchanged. Download `data_description.txt` for reference if needed.
3. Start Jupyter from the parent `ames-housing/` directory and follow the [project run instructions](../README.md#installation-and-execution).

| File | Description | Expected shape / schema |
|---|---|---|
| `train.csv` | Labelled residential sales | 1,460 rows × 81 columns; `Id`, 79 predictors, `SalePrice` |
| `test.csv` | Unlabelled prediction inputs | 1,459 rows × 80 columns; `Id`, the same 79 predictors, no `SalePrice` |
| `data_description.txt` | Original categorical values and missingness definitions (reference only) | Source dictionary from Kaggle |

The input records cover residential sales in Ames, Iowa, during 2006–2010. Sale prices are in USD; the modelling notebook uses `log1p(SalePrice)` and excludes `Id` from the predictors. The original data dictionary uses the headings `Bedroom` and `Kitchen`; the actual CSV field names (and the corrected archive headings) are `BedroomAbvGr` and `KitchenAbvGr`. Use the actual field names in code. The dictionary also distinguishes structural absence from unknown values; a missing entry may indicate that a particular housing amenity does not exist.

See the [project Codebook](../Codebook.md) for the raw field index, feature engineering, and target/export definitions. The notebooks read the two CSV files directly and do not depend on the dictionary file at runtime.

The locally generated files are under the sibling `6-output/` directory. Do not commit the input files, original dictionary, row-level predictions/errors or executed notebooks containing data previews. Public aggregate research artifacts can be browsed in the [archived results index](../results/README.md).
