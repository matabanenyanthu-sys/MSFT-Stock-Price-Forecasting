MSFT STOCK PRICE TREND ANALYSIS AND FORECASTING

1. Introduction

Stock market prices change over time due to various factors, including market conditions, company performance, economic events and investor behaviour. Analysing historical stock prices can help identify trends, understand volatility and investigate whether time-series forecasting models can estimate future prices.

This project focuses on analysing and forecasting Microsoft Corporation (MSFT) stock prices using time-series analysis techniques in Python.

The project uses historical daily stock price data obtained from Yahoo Finance. It explores the behaviour of closing prices, examines stationarity, applies forecasting models and evaluates their performance against a naive forecasting benchmark.

This project is for educational purposes and is not intended to provide investment advice.

2. Project Objectives

The main objectives are to:

- Obtain and analyse historical Microsoft stock price data.
- Identify trends and patterns in historical closing prices.
- Calculate moving averages and rolling volatility.
- Investigate stationarity using the Augmented Dickey-Fuller (ADF) test.
- Apply differencing to address non-stationarity.
- Explore exponential smoothing and ARIMA forecasting methods.
- Compare ARIMA forecasting performance with a naive benchmark.
- Generate a forecast for the next 10 trading observations.

3. Dataset Description

The dataset contains historical daily stock price information for Microsoft Corporation (MSFT).

Data source: Yahoo Finance  
Company: Microsoft Corporation  
Ticker symbol: MSFT  
Frequency: Daily trading observations  
Target variable: Adjusted closing price (Close)

3.1 Dataset Variables

| Variable | Description |
|---|---|
| Date | Date of the trading observation |
| Open | Opening stock price |
| High | Highest price during the trading day |
| Low | Lowest price during the trading day |
| Close | Adjusted closing price used in this analysis |
| Volume | Number of shares traded |

3.2 Dataset Summary

| Description | Value |
|---|---:|
| Total observations | 1,254 |
| Training observations | 1,224 |
| Testing observations | 30 |
| Frequency | Daily trading observations |

The last 30 observations were reserved for testing. The earlier observations were used to train the forecasting models.

Only trading observations were retained. Weekends and market holidays were not treated as missing trading days.

4. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was conducted to understand the behaviour of Microsoft's historical stock prices before applying forecasting models.

4.1 Historical Closing Prices

The historical closing-price series was plotted to examine the general movement of Microsoft's stock price over the observation period.

The analysis focuses on identifying:

- Long-term upward or downward trends.
- Periods of price increases and decreases.
- Changes in price variability.
- Possible unusual movements.

Figure 1: Historical MSFT Closing Prices

[Insert the historical closing-price plot from the notebook here.]

4.2 Moving Averages

Moving averages were calculated to smooth short-term price fluctuations and make the underlying trend easier to observe.

The analysis used:

- 20-day moving average.
- 50-day moving average.

The moving averages help compare shorter-term price movements with longer-term trends.

Figure 2: MSFT Closing Prices with Moving Averages

[Insert the moving-average plot from the notebook here.]

4.3 Rolling Volatility

Rolling standard deviation was used to investigate how the variability of closing prices changed over time.

Periods with higher rolling standard deviation indicate greater price variability, while lower values indicate relatively stable price movements.

Figure 3: Rolling Volatility

[Insert the rolling-volatility plot from the notebook here.]

4.4 Time-Series Decomposition

Time-series decomposition was explored to examine the different components of the stock-price series.

These components include:

- Trend: The long-term direction of the series.
- Seasonal: Repeating patterns, if present.
- Residual: Variation not explained by the trend and seasonal components.

Figure 4: Time-Series Decomposition

[Insert the decomposition plot from the notebook here.]

5. Data Preprocessing

Before fitting the forecasting models, the dataset was prepared for analysis.

The preprocessing activities included:

1. Converting the date column into a datetime index.
2. Selecting the closing-price series.
3. Checking for missing observations.
4. Checking for duplicate dates.
5. Splitting the dataset chronologically into training and testing sets.

The dataset contained 1,254 observations. A chronological split was used, with 1,224 observations for training and the final 30 observations for testing.

The chronological approach ensures that future observations are not used to train models that are evaluated on earlier observations.

5.1 Outlier Investigation

The first differences of the closing-price series were examined using the Interquartile Range (IQR) method.

The analysis identified 38 potential outliers in the first differences.

These observations were flagged for investigation rather than automatically removed. Large stock-price movements may represent genuine market events, and removing them without justification could distort the time series.

6. Stationarity Analysis

Stationarity is an important assumption in many time-series forecasting methods, particularly ARIMA.

A stationary time series has statistical properties, such as its mean and variance, that remain reasonably stable over time.

6.1 Original Closing Prices

The Augmented Dickey-Fuller (ADF) test was applied to the original closing-price series.

ADF Test Results:

| Statistic | Value |
|---|---:|
| ADF statistic | -1.1388 |
| p-value | 0.6994 |
| Significance level | 0.05 |
| Conclusion | Non-stationary |

The p-value is greater than the 0.05 significance level. Therefore, the null hypothesis of a unit root cannot be rejected.

This suggests that the original closing-price series is non-stationary.

6.2 First Differencing

First differencing was applied to reduce the trend in the original series.

The first difference is calculated as:

ΔY(t) = Y(t) - Y(t-1)

Where:

- Y(t) represents the closing price at time t.
- Y(t-1) represents the previous closing price.
- ΔY(t) represents the change between consecutive observations.

The ADF test was then applied to the differenced series.

ADF Test Results After First Differencing:

| Statistic | Value |
|---|---:|
| ADF statistic | -25.8790 |
| p-value | 0.0000 |
| Significance level | 0.05 |
| Conclusion | Stationary |

The p-value is below the 0.05 significance level. Therefore, the null hypothesis of a unit root is rejected.

The first-differenced series provides strong evidence of stationarity.

This supports using a differencing order of d = 1 in the ARIMA models.

Figure 5: Original and Differenced Closing Prices

[Insert the original and first-differenced series plots from the notebook here.]

7. Forecasting Models

Several forecasting approaches were explored to understand how different methods perform on the MSFT stock-price series.

7.1 Moving Average

Moving averages were used as a smoothing technique to identify the underlying price trend.

The 20-day and 50-day moving averages were calculated and compared with the original closing prices.

7.2 Exponential Smoothing

Exponential smoothing methods were explored to produce forecasts by assigning greater importance to more recent observations.

The following approaches were considered:

- Simple Exponential Smoothing (SES).
- Holt's Linear Trend Method.
- Holt-Winters Exponential Smoothing.

These methods provide alternative approaches for modelling time-series behaviour.

7.3 ARIMA Model

The Autoregressive Integrated Moving Average (ARIMA) model was used as the main forecasting approach.

ARIMA is represented as:

ARIMA(p, d, q)

Where:

- p represents the autoregressive order.
- d represents the differencing order.
- q represents the moving-average order.

Since the original closing-price series was found to be non-stationary, a differencing order of d = 1 was used.

Several candidate ARIMA configurations were evaluated:

- ARIMA(1,1,0)
- ARIMA(0,1,1)
- ARIMA(1,1,1)
- ARIMA(2,1,1)

The Akaike Information Criterion (AIC) was used to compare the candidate models. The model with the lowest AIC was selected.

7.4 SARIMA Model

A Seasonal ARIMA model was also explored using the SARIMAX implementation.

The configuration used was:

SARIMA(1,1,1)(1,0,1,5)

The seasonal component was included as an additional modelling experiment. Its performance should be interpreted cautiously because a seasonal period of five observations is a modelling assumption and does not establish that the stock-price series has a genuine five-day seasonal pattern.

8. Model Evaluation

The forecasting models were evaluated using the final 30 observations reserved for testing.

The following evaluation metrics were considered.

8.1 Mean Absolute Error (MAE)

MAE measures the average absolute difference between actual and predicted values.

MAE = (1 / n) × Σ |Actual − Predicted|

8.2 Mean Squared Error (MSE)

MSE calculates the average squared prediction error.

MSE = (1 / n) × Σ (Actual − Predicted)²

8.3 Root Mean Squared Error (RMSE)

RMSE is the square root of MSE and expresses prediction error in the original price units.

RMSE = √MSE

8.4 Mean Absolute Percentage Error (MAPE)

MAPE measures the average absolute percentage error.

MAPE = (100 / n) × Σ |(Actual − Predicted) / Actual|

8.5 ARIMA versus Naive Forecasting

A naive forecasting approach was used as a baseline for comparison.

The naive approach assumes that the next price will be equal to the most recently observed price.

The ARIMA model was compared with this baseline to determine whether the more complex forecasting approach provided an improvement.

8.6 Model Performance Comparison

The following results were obtained from the earlier ARIMA(1,1,1) model evaluation.

| Evaluation Metric | ARIMA (1,1,1) | Naive Model |
|---|---:|---:|
| Mean Absolute Error (MAE) | 19.38 | 19.57 |
| Mean Squared Error (MSE) | 667.74 | 678.19 |
| Root Mean Squared Error (RMSE) | 25.84 | 26.04 |
| Mean Absolute Percentage Error (MAPE) | 3.89% | 3.93% |

The ARIMA(1,1,1) model achieved lower error values across all four evaluation metrics.

This indicates that ARIMA performed slightly better than the naive benchmark on the earlier evaluation run.

These results should be checked against the final notebook execution if the automatically selected AIC model differs from ARIMA(1,1,1).

Figure 6: ARIMA versus Naive Forecasting

[Insert the actual-versus-predicted comparison plot from the notebook here, if available.]

9. Forecasting the Next 10 Trading Observations

The selected ARIMA model was used to forecast the next 10 trading observations beyond the available historical dataset.

The forecast was generated using the fitted model and included confidence intervals to represent uncertainty around the predicted values.

The forecast is intended to demonstrate the application of time-series forecasting techniques rather than predict the exact future movement of Microsoft's stock price.

[Insert the 10-step forecast plot and forecast table from the notebook here.]

The forecast values and confidence intervals should be copied directly from the final notebook output.

10. Discussion and Interpretation

10.1 Why Were the Original Prices Non-Stationary?

The original closing-price series was non-stationary according to the ADF test.

Its ADF p-value was 0.6994, which is greater than the 0.05 significance level.

This suggests that the original series contains a unit root and that its statistical properties are not sufficiently stable for the stationarity assumption used by ARIMA.

10.2 What Did Differencing Change?

First differencing transformed the original price series into a series of consecutive price changes.

After differencing, the ADF p-value was 0.0000.

This provides strong evidence that the differenced series is stationary.

Differencing therefore helped prepare the data for ARIMA modelling.

10.3 Did ARIMA Perform Better Than the Naive Model?

The earlier evaluation showed that ARIMA(1,1,1) performed slightly better than the naive model across all four evaluation metrics.

The ARIMA model achieved an MAE of 19.38 compared with 19.57 for the naive model. Its RMSE was 25.84 compared with 26.04, while its MAPE was 3.89% compared with 3.93%.

Although ARIMA performed better, the difference in forecasting errors was relatively small.

This highlights the importance of comparing complex forecasting models against simple benchmarks. A more sophisticated model does not automatically guarantee substantially better predictions.

10.4 Limitations of Using Historical Prices

This project mainly uses historical stock prices to forecast future prices.

However, stock prices are affected by many factors that are not necessarily reflected in past closing prices, including:

- Company financial performance.
- Economic conditions.
- Interest rates.
- Market sentiment.
- Unexpected company announcements.
- Global events.

A model based only on historical prices cannot fully account for these external influences.

Consequently, its forecasts should not be interpreted as certain predictions of future market behaviour.

11. Limitations and Challenges

The project has several limitations:

1. Historical data: The analysis relies on historical observations, which may not represent future market conditions.
2. Limited variables: The main forecasting analysis focuses on closing prices rather than incorporating a wide range of financial and economic variables.
3. Market volatility: Unexpected events can cause sudden price changes that historical patterns may not capture.
4. Model assumptions: ARIMA relies on assumptions about the underlying time-series structure.
5. Forecast uncertainty: Prediction uncertainty generally increases as the forecasting horizon becomes longer.
6. Evaluation period: The final 30 observations provide only one test period, so the results may differ across other periods.

12. Conclusion

This project investigated Microsoft's historical stock prices using time-series analysis and forecasting techniques in Python.

The analysis involved exploratory data analysis, moving averages, rolling volatility, stationarity testing, differencing, exponential smoothing, ARIMA modelling and SARIMA modelling.

The ADF test showed that the original closing-price series was non-stationary, with a p-value of 0.6994. After first differencing, the p-value decreased to 0.0000, providing strong evidence of stationarity.

The project also established a chronological training and testing approach, using 1,224 observations for training and 30 observations for testing.

The earlier ARIMA(1,1,1) evaluation produced slightly lower forecasting errors than the naive benchmark. This demonstrates that ARIMA can capture useful patterns in the historical data, although its improvement over the simple baseline was relatively small.

Overall, the project demonstrates the importance of understanding time-series data, testing stationarity, selecting suitable forecasting models and evaluating predictions against a simple benchmark.

13. Future Improvements

Possible improvements include:

- Testing additional ARIMA and SARIMA configurations.
- Using rolling-origin cross-validation.
- Investigating the relationship between stock prices and trading volume.
- Incorporating relevant financial and economic variables.
- Comparing ARIMA with additional forecasting approaches.
- Evaluating model performance across different testing periods.

14. References

1. Yahoo Finance. Historical data for Microsoft Corporation (MSFT). https://finance.yahoo.com/quote/MSFT/history/
2. Python Software Foundation. Python Documentation. https://docs.python.org/3/
3. pandas Documentation. https://pandas.pydata.org/docs/
4. statsmodels Documentation. https://www.statsmodels.org/
5. yfinance Documentation. https://ranaroussi.github.io/yfinance/

15. Project Files

- MSFT_Stock_Price_Forecasting.ipynb — Google Colab notebook containing the analysis, modelling and forecasting code.
- Project_Report.md — Written report documenting the methodology, findings and conclusions.

Project: Stock Price Trend Analysis and Forecasting  
Company: Microsoft Corporation  
Ticker: MSFT  
Tools: Python, Google Colab, pandas, matplotlib, yfinance and statsmodels  
Data source: Yahoo Finance
