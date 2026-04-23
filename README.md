# Data Science Intern Assignment: Trader Performance vs Market Sentiment

This project analyzes how Bitcoin market sentiment (Fear/Greed) relates to Hyperliquid trader behavior and performance.

## What this includes
- URL-based data loading (`pandas.read_csv` from the provided Google Drive links)
- Data quality checks (rows, columns, missing values, duplicates)
- Daily alignment and merge by date (using `Timestamp IST`)
- Performance + behavior metrics by sentiment
- Trader segmentation analysis
- Actionable strategy recommendations

## Files
- `Trader_Performance_vs_Sentiment_Assignment.ipynb`: primary submission notebook
- `analysis.py`: script version of the pipeline
- `INSIGHTS.md`: concise write-up (methodology, insights, strategy ideas)
- `outputs/`: generated CSV tables and charts

## Setup
Use Python 3.9+.

Install dependencies:

```bash
pip install pandas numpy matplotlib
```

## Run (Notebook - recommended)

```bash
jupyter notebook Trader_Performance_vs_Sentiment_Assignment.ipynb
```

Run all notebook cells in order.

## Generated Outputs
- `outputs/data_quality.csv`
- `outputs/sentiment_comparison.csv`
- `outputs/segment_summary.csv`
- `outputs/pnl_by_sentiment.png`
- `outputs/trade_frequency_timeseries.png`
- `outputs/leverage_by_sentiment.png`
- `outputs/segment_counts.png`
- `INSIGHTS.md`

## Notes
- The notebook and script both read datasets directly from URLs (no local CSV download required).
- `Timestamp IST` is used for daily alignment because it has richer day-level coverage than the epoch `Timestamp` field in this dataset.
- Since explicit leverage is not present in the trader columns, a leverage proxy is used: `Size USD / abs(Start Position)`.
