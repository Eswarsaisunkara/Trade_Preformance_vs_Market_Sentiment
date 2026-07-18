# Primetrade.ai Data Science Assignment

## Setup & How to Run
1. **Environment**: This project is built to run on Google Colab or any standard Jupyter environment.
2. **Datasets**: Ensure `bitcoin_sentiment.csv` and `hyperliquid_trader_data.csv` are in the same directory as the notebook.
3. **Execution**: Open the `analysis.ipynb` notebook and run all cells sequentially to reproduce the analysis.
4. **Dependencies**: Required libraries include `pandas`, `seaborn`, `matplotlib`, and `numpy`.

## Methodology
- Data cleaning was performed to handle missing values and verify duplicate records.
- Timestamps were normalized to a daily frequency to align market sentiment with trader activity.
- Key metrics (PnL, win rate, leverage distribution) were engineered to evaluate trader behavior under different sentiment regimes.

## Insights & Strategy Recommendations
- **Insight 1**: [Insert your chart finding here, e.g., Traders exhibit higher leverage during Greed sentiment, leading to increased PnL volatility.][cite: 1]
- **Insight 2**: [Insert your chart finding here, e.g., 'Consistent Winners' demonstrate lower leverage usage regardless of sentiment.][cite: 1]
- **Strategy 1**: During 'Fear' days, enforce a maximum leverage cap for identified 'Inconsistent' traders to mitigate drawdown[cite: 1].
- **Strategy 2**: During 'Greed' days, trigger alerts for high-frequency accounts showing signs of over-exposure[cite: 1].# Trade_Preformance_vs_Market_Sentiment
