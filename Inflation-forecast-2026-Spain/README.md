# Inflation Forecasting and Stress Testing (Spain)



##### Overview

This project develops a monthly inflation forecasting model using Spanish CPI data

and macroeconomic cost and demand indicators. The model is estimated using dynamic

regression techniques with autocorrelated errors.

The model was first estimated in Gretl to perform the full econometric workflow (stationarity tests, autocorrelation correction via GLS AR(2), seasonal dummies and forecasting).

Afterwards, the same model was replicated in Python using statsmodels.



##### Methodology

\- Logarithmic transformations and first differences to ensure stationarity

\- Diagnostic testing for autocorrelation and seasonality

\- GLS estimation with AR(2) disturbances

\- Monthly seasonal dummy variables

\- Baseline and stress testing inflation forecasts for 2026



##### Tools

\- Python (pandas, numpy, statsmodels, matplotlib)

\- Gretl



##### Data

Data sources include:

\- CPI: INE

\- Industrial Production Index (IPI): INE

\- Employment indicators: SEPE

\- Imports Price (IPRIM): INE



(Data not included in the repository.)



##### Results

Baseline inflation forecast for 2026 is approximately 1.7%, with tail-risk scenarios

reaching values close to 2%. Moderate, placing it close to the European Central Bank's target.



###### Author

Adrian Tanarro.

