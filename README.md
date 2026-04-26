### Predicting Short-Term Stock Returns Using Technical Indicators

**Avanthi Boopalan**

#### Executive Summary

In this project, we investigate whether technical price indicators can predict the direction of short-term stock returns for large-cap U.S. equities. We use historical price and volume data from Yahoo Finance, and a calculated set of technical indicators such as momentum, moving averages, volatility, and volume-based features. Next, we train a logistic regression classifier using a chronological train/test data split.

We found that the baseline model achieved an accuracy of approximately 52% and a ROC-AUC of ~ 0.51. The model’s accuracy was comparable to a majority-class baseline, indicating that it does not add to the predictive capability.

Next, we perform additional experiments by incorporating market-level features (S&P 500 returns) and training a nonlinear model (Random Forest). There was only a marginal improvement with ROC-AUC increasing slightly to ~ 0.52. Based on these results, we conclude that technical indicators are not sufficient for predicting short-term stock returns in large-cap stocks, and more features as recommended in the next steps will need to be investigated to improve model performance.

#### Rationale

Small improvements in predicting short-term stock returns should help improve portfolio performance over time. Investors that don’t have access to data or a systematic analysis could be using intuition or be reacting to trends and the news. This project provides a data-driven framework to quantify the probability of stock returns and can help investment allocations, risk mitigation and a systematic approach to trading decisions. If we can glean actionable insights from the model, it should help improve decision-making compared to naive methods. With the increasing role of automation and algorithmic trading, applying machine learning techniques to financial markets is a natural extension of modern investment analysis.

#### Research Question

Can technical price indicators predict whether large-cap U.S. stocks will generate a positive return over the next five trading days?

#### Data Sources

- Yahoo Finance (via `yfinance`)
- Selected large-cap U.S. stocks:
  - AAPL, MSFT, AMZN, NVDA, META, GOOGL
- Market benchmark: SPY
- Time period:
  - January 1, 2015 – April 22, 2026

Note:
getData.ipynb contains the data acquisition workflow using yfinance. The main analysis notebook with model improvements, capstone_final.ipynb, and the initial exploratory data analysis and baseline notebook, capstone_v1.ipynb use the saved datasets for reproducibility. Users can rerun getData.ipynb to refresh the dataset or test alternate date ranges.

#### Methodology

1. Data acquisition using Yahoo Finance
2. Data preparation and restructuring
3. Feature engineering using technical indicators
4. Target variable creation (5-day forward return direction)
5. Exploratory Data Analysis (EDA)
6. Model training using Logistic Regression (baseline)
7. Hyperparameter tuning using time-series cross-validation
8. Model improvement using:
- Market-level features (SPY returns)
- Random Forest classifier
9. Model evaluation using classification metrics and ROC-AUC
10. Interpretation of results and feature relationships

#### Results

Reviewing the magnitudes of the logistic regression coefficients show the presence of weak and competing effects between momentum and mean correction. Indicators such as the moving average ratio (MA5/MA20), price relative to the 20-day moving average, and one-day returns show small positive coefficients, indicating a slight short-term momentum phenomena.

On the other hand, longer-term return measures (5-day and 10-day returns), RSI, intraday price changes, and the market-level feature (S&P 500 5-day return) show negative coefficients, suggesting mild mean reversion or corrections in the market - where recent gains, both at the stock and market level, may be followed by short-term pullbacks.

Since the magnitude of these coefficients is small, and the overall score (ROC-AUC ~ 0.51) is close to random guessing, these relationships appear to be weak and don’t have significant predictive power. 

Across all models tested, predictive performance remained close to random:
Logistic Regression (Tuned): ROC-AUC ≈ 0.51
Logistic Regression + SPY: ROC-AUC ≈ 0.51
Random Forest + SPY: ROC-AUC ≈ 0.52

Adding market-level features did not significantly improve performance either, and while increasing complexity, only resulted in a slight improvement.

Based on the results, we conclude that while technical patterns may exist, they are not sufficiently strong or consistent to predict short-term returns. Therefore, short-term price movements are highly noisy and difficult to forecast accurately with technical indicators alone.


#### Next steps

We recommend looking into the following areas for improving predictive performance of the project: 

- Incorporating additional market-level indicators (e.g., VIX)
- Adding sector or cross-sectional features
- Including macroeconomic or sentiment-based data
- Testing alternative models (e.g., Gradient Boosting)
- Exploring longer prediction horizons
- Evaluating model outputs within a simulated trading framework 


#### Outline of project

- [capstone_final.ipynb](./capstone_final.ipynb) = final analysis and modeling
- [capstone_v1.ipynb](./capstone_v1.ipynb) = initial EDA and baseline model
- [getData.ipynb](./getData.ipynb) = data collection
- [data/stock_data.csv](./data/stock_data.csv) = stock dataset
- [data/spy_data.csv](./data/spy_data.csv) = SPY returns

##### Contact and Further Information

Avanthi Boopalan - [LinkedIn Profile](https://www.linkedin.com/in/avanthib/)

