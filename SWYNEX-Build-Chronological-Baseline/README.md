
# SWYNEX Task 2 – Build Chronological Baseline

## 1. Project Objective
To compare two simple demand forecasting baseline models:
- Last-Value Baseline
- Moving-Average Baseline

## 2. Input Dataset
File: practice-data.csv

Columns:
- date: Date of observation
- sku: Synthetic product identifier
- units: Fictional demand values
- promotion: Fictional promotion indicator

## 3. Tools Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

## 4. Methodology
1. Loaded and inspected the supplied dataset.
2. Converted dates into date format.
3. Sorted the records chronologically.
4. Split the data using unique dates:
   80% for training and 20% for testing.
5. Built a Last-Value baseline using the last training value for each SKU.
6. Built a Moving-Average baseline using the last 3 training values for each SKU.
7. Compared both models using MAE and RMSE.

## 5. Model Results

         Model      MAE     RMSE
    Last-Value 4.709677 5.808781
Moving-Average 4.301075 5.151469

Best model by MAE: Moving-Average

Best model by RMSE: Moving-Average

## 6. Assumptions
- The dataset contains simulated demand values.
- SKU is treated as a product identifier.
- Forecasts are calculated separately for each SKU.
- The moving-average window is 3 observations.
- Predictions remain fixed throughout the test period.
- Promotion is retained in the dataset but is not used by these baseline models.

## 7. Limitations
- The dataset is simulated.
- These are simple baseline models.
- Promotion effects, seasonality and other external factors are not modelled.
- Results may differ on real-world demand data.

## 8. Validation
Three validation cases are included:
- Normal input
- Empty input
- Invalid date input

See validation-results.csv for the validation results.
