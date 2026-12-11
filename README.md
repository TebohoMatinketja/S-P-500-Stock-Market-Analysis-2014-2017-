# S&P 500 Stock Market Analysis (2014–2017)

## Project Overview
This project analyses historical S&P 500 stock market data from 2014 to 2017, exploring stock price movements, trading volumes, historical performance, volatility and investment risk across selected companies.

## Dataset Overview
- **Total records:** 497,472
- **Stock symbols:** 505
- **Trading dates:** 1,007
- **Date range:** 2 January 2014 – 29 December 2017
- **Original fields:** symbol, date, open, high, low, close and volume

## Tools and Technologies
- Python, Pandas and NumPy
- Matplotlib and Seaborn
- Plotly and Streamlit
- Jupyter Notebook
- Excel

## Data Preparation
The preparation process included:
- Loading and inspecting the original dataset.
- Converting dates to datetime format.
- Checking missing values and duplicate records.
- Identifying invalid price relationships and zero-volume records.
- Creating analytical features such as daily returns, daily price changes, daily ranges and 20-day moving averages.

## Selected Stocks
Five companies were selected for deeper comparison: AMD, AVGO, CHK, NVDA and PEP.

## Key Findings
- NVDA recorded the strongest cumulative return among the five selected stocks.
- CHK recorded a substantial negative cumulative return.
- PEP demonstrated comparatively lower volatility.
- CHK and AMD experienced higher annualised volatility than the other selected stocks.
- Historical performance and risk varied considerably between the selected companies.

## Analytical Visualisations
Five interactive visualisations were developed:
1. Closing Price Trends
2. Daily Percentage Returns
3. Trading Volume Trends
4. Moving Average Trends
5. Cumulative Stock Performance

The interactive HTML charts are stored in the `visualisations` folder.

## Interactive Dashboard
A Streamlit dashboard allows users to explore stock performance using stock-selection and date-range filters. It includes KPI cards and charts for closing prices, daily returns, trading volume, moving averages and cumulative performance.

### Run the dashboard
Open a terminal in the `interactive_dashboard` folder and run:

```bash
python -m streamlit run app.py
```

## Data Quality and Validation
Data quality checks covered missing values, duplicate records, invalid price relationships, zero-volume records and trading-history completeness. Validation checks compared selected calculations with independently calculated results.

## Predictive Model Evaluation
A Random Forest model was developed to explore next-day stock return prediction.

- **Mean Absolute Error (MAE):** 1.6335
- **Root Mean Squared Error (RMSE):** 2.5633
- **Directional Accuracy:** 50.32%

The zero-return baseline performed slightly better on MAE and RMSE. The Random Forest model therefore did not improve on this simple baseline.

## Limitations
- The dataset covers 2014–2017 only.
- Adjusted closing prices were not available.
- Dividends and stock splits may not be fully reflected in calculated returns.
- Historical performance does not guarantee future results.
- The prediction model demonstrated limited predictive value.

## Project Deliverables
- Jupyter Notebook containing the analysis
- Python data preparation scripts
- Interactive Streamlit dashboard
- Five interactive analytical visualisations
- KPI definition sheet
- Data quality assessment
- Validation evidence
- Dashboard screenshots
- Executive summary
- Business insights and recommendations

## Conclusion
This project provided practical experience in preparing, analysing and visualising a large historical stock market dataset. It highlighted the importance of data quality, validation and responsible interpretation of analytical and predictive results.
