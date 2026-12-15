
# SWYNEX - Prepare Time Series

## Project
Demand Forecasting - Time Series Preparation

## Input Dataset
practice-data.csv

The dataset contains 160 records and 4 columns:
- date
- sku
- units
- promotion

## Tools Used
- Python
- Google Colab
- Pandas

## Steps Performed
1. Read the original CSV dataset.
2. Converted the date column into datetime format.
3. Sorted the records by SKU and date.
4. Checked for missing dates within each SKU's recorded date range.
5. Saved the cleaned data as clean-series.csv.
6. Performed three validation tests.

## Assumptions
- Each SKU is checked separately.
- Dates are checked daily within the recorded date range.
- Original input data is preserved.
- No future values are used.
- Missing dates are detected but not automatically filled.

## Validation
- T01: Normal input
- T02: Empty input
- T03: Negative units

## Limitations
- The dataset is a practice dataset.
- Missing dates outside a SKU's recorded date range cannot be identified
  without an expected start and end date.
- No future demand values are predicted in this task.

## Output
clean-series.csv
validation-results.csv
