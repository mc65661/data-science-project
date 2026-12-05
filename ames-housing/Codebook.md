# Ames Housing project codebook

Train contains 79 predictors, Id and SalePrice. Test has the same predictors and Id. Obtain the source dictionary from Kaggle for source category codes and structural NA definitions, following the [data access and dictionary notes](2-Data%20sets/README.md). This field index follows the actual CSV header order. Some fields stored as numbers are category codes.

## Raw fields

Types reflect the archived training CSV as read by pandas. Ratings stored as numbers remain numeric by this convention. MSSubClass and MoSold are promoted to categorical predictors by the feature builder.

| Field | Role | Raw type | Meaning |
|---|---|---|---|
| `Id` | Identifier | Numeric | Row identifier. Retained in export and excluded from modelling. |
| `MSSubClass` | Predictor | Numeric | Identifies the type of dwelling involved in the sale. |
| `MSZoning` | Predictor | Categorical | Identifies the general zoning classification of the sale. |
| `LotFrontage` | Predictor | Numeric | Linear feet of street connected to property |
| `LotArea` | Predictor | Numeric | Lot size in square feet |
| `Street` | Predictor | Categorical | Type of road access to property |
| `Alley` | Predictor | Categorical | Type of alley access to property |
| `LotShape` | Predictor | Categorical | General shape of property |
| `LandContour` | Predictor | Categorical | Flatness of the property |
| `Utilities` | Predictor | Categorical | Type of utilities available |
| `LotConfig` | Predictor | Categorical | Lot configuration |
| `LandSlope` | Predictor | Categorical | Slope of property |
| `Neighborhood` | Predictor | Categorical | Physical locations within Ames city limits |
| `Condition1` | Predictor | Categorical | Proximity to various conditions |
| `Condition2` | Predictor | Categorical | Proximity to various conditions (if more than one is present) |
| `BldgType` | Predictor | Categorical | Type of dwelling |
| `HouseStyle` | Predictor | Categorical | Style of dwelling |
| `OverallQual` | Predictor | Numeric | Rates the overall material and finish of the house |
| `OverallCond` | Predictor | Numeric | Rates the overall condition of the house |
| `YearBuilt` | Predictor | Numeric | Original construction date |
| `YearRemodAdd` | Predictor | Numeric | Remodel date (same as construction date if no remodeling or additions) |
| `RoofStyle` | Predictor | Categorical | Type of roof |
| `RoofMatl` | Predictor | Categorical | Roof material |
| `Exterior1st` | Predictor | Categorical | Exterior covering on house |
| `Exterior2nd` | Predictor | Categorical | Exterior covering on house (if more than one material) |
| `MasVnrType` | Predictor | Categorical | Masonry veneer type |
| `MasVnrArea` | Predictor | Numeric | Masonry veneer area in square feet |
| `ExterQual` | Predictor | Categorical | Evaluates the quality of the material on the exterior |
| `ExterCond` | Predictor | Categorical | Evaluates the present condition of the material on the exterior |
| `Foundation` | Predictor | Categorical | Type of foundation |
| `BsmtQual` | Predictor | Categorical | Evaluates the height of the basement |
| `BsmtCond` | Predictor | Categorical | Evaluates the general condition of the basement |
| `BsmtExposure` | Predictor | Categorical | Refers to walkout or garden level walls |
| `BsmtFinType1` | Predictor | Categorical | Rating of basement finished area |
| `BsmtFinSF1` | Predictor | Numeric | Type 1 finished square feet |
| `BsmtFinType2` | Predictor | Categorical | Rating of basement finished area (if multiple types) |
| `BsmtFinSF2` | Predictor | Numeric | Type 2 finished square feet |
| `BsmtUnfSF` | Predictor | Numeric | Unfinished square feet of basement area |
| `TotalBsmtSF` | Predictor | Numeric | Total square feet of basement area |
| `Heating` | Predictor | Categorical | Type of heating |
| `HeatingQC` | Predictor | Categorical | Heating quality and condition |
| `CentralAir` | Predictor | Categorical | Central air conditioning |
| `Electrical` | Predictor | Categorical | Electrical system |
| `1stFlrSF` | Predictor | Numeric | First Floor square feet |
| `2ndFlrSF` | Predictor | Numeric | Second floor square feet |
| `LowQualFinSF` | Predictor | Numeric | Low quality finished square feet (all floors) |
| `GrLivArea` | Predictor | Numeric | Above grade (ground) living area square feet |
| `BsmtFullBath` | Predictor | Numeric | Basement full bathrooms |
| `BsmtHalfBath` | Predictor | Numeric | Basement half bathrooms |
| `FullBath` | Predictor | Numeric | Full bathrooms above grade |
| `HalfBath` | Predictor | Numeric | Half baths above grade |
| `BedroomAbvGr` | Predictor | Numeric | Bedrooms above grade. |
| `KitchenAbvGr` | Predictor | Numeric | Kitchens above grade. |
| `KitchenQual` | Predictor | Categorical | Kitchen quality |
| `TotRmsAbvGrd` | Predictor | Numeric | Total rooms above grade (does not include bathrooms) |
| `Functional` | Predictor | Categorical | Home functionality (Assume typical unless deductions are warranted) |
| `Fireplaces` | Predictor | Numeric | Number of fireplaces |
| `FireplaceQu` | Predictor | Categorical | Fireplace quality |
| `GarageType` | Predictor | Categorical | Garage location |
| `GarageYrBlt` | Predictor | Numeric | Year garage was built |
| `GarageFinish` | Predictor | Categorical | Interior finish of the garage |
| `GarageCars` | Predictor | Numeric | Size of garage in car capacity |
| `GarageArea` | Predictor | Numeric | Size of garage in square feet |
| `GarageQual` | Predictor | Categorical | Garage quality |
| `GarageCond` | Predictor | Categorical | Garage condition |
| `PavedDrive` | Predictor | Categorical | Paved driveway |
| `WoodDeckSF` | Predictor | Numeric | Wood deck area in square feet |
| `OpenPorchSF` | Predictor | Numeric | Open porch area in square feet |
| `EnclosedPorch` | Predictor | Numeric | Enclosed porch area in square feet |
| `3SsnPorch` | Predictor | Numeric | Three season porch area in square feet |
| `ScreenPorch` | Predictor | Numeric | Screen porch area in square feet |
| `PoolArea` | Predictor | Numeric | Pool area in square feet |
| `PoolQC` | Predictor | Categorical | Pool quality |
| `Fence` | Predictor | Categorical | Fence quality |
| `MiscFeature` | Predictor | Categorical | Miscellaneous feature not covered in other categories |
| `MiscVal` | Predictor | Numeric | $Value of miscellaneous feature |
| `MoSold` | Predictor | Numeric | Month Sold (MM) |
| `YrSold` | Predictor | Numeric | Year Sold (YYYY) |
| `SaleType` | Predictor | Categorical | Type of sale |
| `SaleCondition` | Predictor | Categorical | Condition of sale |
| `SalePrice` | Target | Numeric | Observed transaction price in USD. Training only. |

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

Training target is log1p of SalePrice. The final export uses expm1 and clips predictions to at least USD 1. In `6-output/lightgbm_final_submission.csv`, `Id` comes directly from the test input and `SalePrice` is a prediction. The file preserves test row order.

