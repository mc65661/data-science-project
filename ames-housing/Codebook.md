# Ames Housing project codebook

Train contains 79 predictors, Id and SalePrice. Test has the same predictors and Id. See the supplied [data dictionary on Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) for source category codes and structural NA definitions. This field index follows the actual CSV header order. Some fields stored as numbers are category codes.

## Raw fields

Types reflect the archived training CSV as read by pandas. Ratings stored as numbers remain numeric by this convention. MSSubClass and MoSold are promoted to categorical predictors by the feature builder.

| Field | Role | Raw type |
|---|---|---|
| `Id` | Identifier | Numeric |
| `MSSubClass` | Predictor | Numeric |
| `MSZoning` | Predictor | Categorical |
| `LotFrontage` | Predictor | Numeric |
| `LotArea` | Predictor | Numeric |
| `Street` | Predictor | Categorical |
| `Alley` | Predictor | Categorical |
| `LotShape` | Predictor | Categorical |
| `LandContour` | Predictor | Categorical |
| `Utilities` | Predictor | Categorical |
| `LotConfig` | Predictor | Categorical |
| `LandSlope` | Predictor | Categorical |
| `Neighborhood` | Predictor | Categorical |
| `Condition1` | Predictor | Categorical |
| `Condition2` | Predictor | Categorical |
| `BldgType` | Predictor | Categorical |
| `HouseStyle` | Predictor | Categorical |
| `OverallQual` | Predictor | Numeric |
| `OverallCond` | Predictor | Numeric |
| `YearBuilt` | Predictor | Numeric |
| `YearRemodAdd` | Predictor | Numeric |
| `RoofStyle` | Predictor | Categorical |
| `RoofMatl` | Predictor | Categorical |
| `Exterior1st` | Predictor | Categorical |
| `Exterior2nd` | Predictor | Categorical |
| `MasVnrType` | Predictor | Categorical |
| `MasVnrArea` | Predictor | Numeric |
| `ExterQual` | Predictor | Categorical |
| `ExterCond` | Predictor | Categorical |
| `Foundation` | Predictor | Categorical |
| `BsmtQual` | Predictor | Categorical |
| `BsmtCond` | Predictor | Categorical |
| `BsmtExposure` | Predictor | Categorical |
| `BsmtFinType1` | Predictor | Categorical |
| `BsmtFinSF1` | Predictor | Numeric |
| `BsmtFinType2` | Predictor | Categorical |
| `BsmtFinSF2` | Predictor | Numeric |
| `BsmtUnfSF` | Predictor | Numeric |
| `TotalBsmtSF` | Predictor | Numeric |
| `Heating` | Predictor | Categorical |
| `HeatingQC` | Predictor | Categorical |
| `CentralAir` | Predictor | Categorical |
| `Electrical` | Predictor | Categorical |
| `1stFlrSF` | Predictor | Numeric |
| `2ndFlrSF` | Predictor | Numeric |
| `LowQualFinSF` | Predictor | Numeric |
| `GrLivArea` | Predictor | Numeric |
| `BsmtFullBath` | Predictor | Numeric |
| `BsmtHalfBath` | Predictor | Numeric |
| `FullBath` | Predictor | Numeric |
| `HalfBath` | Predictor | Numeric |
| `BedroomAbvGr` | Predictor | Numeric |
| `KitchenAbvGr` | Predictor | Numeric |
| `KitchenQual` | Predictor | Categorical |
| `TotRmsAbvGrd` | Predictor | Numeric |
| `Functional` | Predictor | Categorical |
| `Fireplaces` | Predictor | Numeric |
| `FireplaceQu` | Predictor | Categorical |
| `GarageType` | Predictor | Categorical |
| `GarageYrBlt` | Predictor | Numeric |
| `GarageFinish` | Predictor | Categorical |
| `GarageCars` | Predictor | Numeric |
| `GarageArea` | Predictor | Numeric |
| `GarageQual` | Predictor | Categorical |
| `GarageCond` | Predictor | Categorical |
| `PavedDrive` | Predictor | Categorical |
| `WoodDeckSF` | Predictor | Numeric |
| `OpenPorchSF` | Predictor | Numeric |
| `EnclosedPorch` | Predictor | Numeric |
| `3SsnPorch` | Predictor | Numeric |
| `ScreenPorch` | Predictor | Numeric |
| `PoolArea` | Predictor | Numeric |
| `PoolQC` | Predictor | Categorical |
| `Fence` | Predictor | Categorical |
| `MiscFeature` | Predictor | Categorical |
| `MiscVal` | Predictor | Numeric |
| `MoSold` | Predictor | Numeric |
| `YrSold` | Predictor | Numeric |
| `SaleType` | Predictor | Categorical |
| `SaleCondition` | Predictor | Categorical |
| `SalePrice` | Target | Numeric |

## Notebook 02 feature engineering

For sums below, zero-fill applies only where specified. The final pipeline keeps the raw predictors alongside the engineered columns and drops Id and SalePrice.

| Feature | Computation |
|---|---|
| MSSubClass, MoSold | Converted to strings as categorical codes |
| TotalSF | Zero-fill and sum TotalBsmtSF, 1stFlrSF and 2ndFlrSF |
| TotalBath | FullBath + BsmtFullBath + 0.5 × (HalfBath + BsmtHalfBath), all zero-filled |
| HouseAge, RemodelAge, GarageAge | YrSold minus YearBuilt, YearRemodAdd or GarageYrBlt respectively, clipped below at zero. Missing years propagate |
| TotalPorchSF | Zero-fill and sum OpenPorchSF, EnclosedPorch, 3SsnPorch, ScreenPorch and WoodDeckSF |
| Has_GarageArea, Has_TotalBsmtSF, Has_PoolArea, Has_Fireplaces | Integer indicators for the corresponding source value greater than zero, with missing treated as zero |
| Remodeled | Integer indicator that YearRemodAdd differs from YearBuilt |
| QualityArea | OverallQual × GrLivArea |
| ExterQual_score, KitchenQual_score, BsmtQual_score, GarageQual_score, HeatingQC_score | Po=1, Fa=2, TA=3, Gd=4, Ex=5. Missing or unmapped values become 0 |
| OverallQual_squared | OverallQual squared |
| QualityTotalSF | OverallQual × TotalSF |
| QualityCondition | OverallQual × OverallCond |
| ExteriorKitchenScore | ExterQual_score + KitchenQual_score |
| FinishedBasementSF | Zero-fill and sum BsmtFinSF1 and BsmtFinSF2 |
| TotalFinishedSF | GrLivArea + FinishedBasementSF |
| FinishedBasementRatio | FinishedBasementSF / max(zero-filled TotalBsmtSF, 1) |
| LivingAreaPerRoom | GrLivArea / max(TotRmsAbvGrd, 1), preserving a missing denominator |
| BathPerBedroom | TotalBath / max(BedroomAbvGr, 1), preserving a missing denominator |
| GarageAreaPerCar | Zero-filled GarageArea / max(zero-filled GarageCars, 1) |

The first set through QualityArea is defined in HouseFeatures. RichHouseFeatures extends it with the quality scores and the remaining formulas. The final model uses NativeCategories, which learns a vocabulary during fit, maps missing strings to Missing and unseen category levels to categorical NA. Numeric columns are converted to float and numeric NaNs are retained. Linear and SVR references use fold-local median imputation, log1p on selected nonnegative right-skewed numeric features, standardisation and one-hot encoding. Cross-fitted target encoding was explored as a candidate. Structural absence and unknown values can still be conflated by the current implementation.

## Feature meaning

Area sums represent enclosed or outdoor building space, age variables represent elapsed years at sale, facility flags represent presence, quality interactions let an area signal vary with rating, and ratios represent amenities relative to building size or occupancy proxies. Quality score zero combines missing and unmapped values. Native missing handling does not establish which missing values mean absence.

## Target and export

Training target is log1p of SalePrice. The final export uses expm1 and clips predictions to at least USD 1. In `output/lightgbm_final_submission.csv`, `Id` comes directly from the test input and `SalePrice` is a prediction. The file preserves test row order.
