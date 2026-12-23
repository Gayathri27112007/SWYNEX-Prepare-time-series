
# SWYNEX Machine Learning Internship
## Task 4: Package Reproducible Forecast

### Project
Demand Forecasting (Simulated)

### Objective
To create a reproducible demand forecasting package
using the supplied practice dataset.

### Input Dataset
practice-data.csv

Columns:
- date: Date of observation
- sku: Product identifier
- units: Demand quantity
- promotion: Promotion indicator

### Model
7-Day Moving Average

### Configuration
- Window size: 7 days
- Forecast horizon: 7 days
- Products: SKU-01, SKU-02, SKU-03

### Workflow
1. Load the supplied dataset.
2. Prepare and sort the data.
3. Save model configuration.
4. Generate forecasts.
5. Save forecast output.
6. Perform validation tests.

### Validation
Three tests:
- T01: Normal input
- T02: Empty input
- T03: Missing required column

### Assumptions
- Historical demand is used for forecasting.
- The average of the latest 7 observations
  is used as the prediction.
- Forecasts remain constant for 7 future days.

### Limitations
- This is a simulated project.
- The simple model does not capture seasonality.
- Promotion effects are not separately modelled.
- Forecast accuracy depends on historical data.

### Reproducibility
Use the saved model_config.json and
practice-data.csv to regenerate the forecast.

### Tools
Python, Pandas, Google Colab
