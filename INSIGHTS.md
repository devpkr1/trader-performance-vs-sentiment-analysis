# Trader Performance vs Market Sentiment

## Methodology
- Loaded both datasets directly from the provided Google Drive URLs using `pandas.read_csv`.
- Standardized sentiment to day level and merged it with Hyperliquid trade data by date.
- Used `Timestamp IST` for day-level trade alignment to ensure broad daily coverage.
- Computed key metrics: daily PnL, win rate, trade frequency, average trade size, long ratio, and leverage proxy.
- Built trader segments across leverage, frequency, and consistency (total PnL).

## Part A - Data Preparation
- `fear_greed_index`: 2,644 rows, 4 columns, 0 duplicates, 0 missing cells.
- `historical_data`: 211,224 rows, 16 columns, 0 duplicates, 0 missing cells.

## Part B - Findings
1. **Performance differs between Fear and Greed days**
   - Mean daily PnL: Fear = 39,012.05 vs Greed = 15,847.88
   - Mean win rate: Fear = 0.3289 vs Greed = 0.3848
   - Fear days show higher average daily profitability in this sample, while Greed days show higher average win rate.

2. **Behavior shifts with sentiment**
   - Mean trade count per day: Fear = 792.73 vs Greed = 294.12
   - Mean trade size: Fear = 6,199.96 vs Greed = 5,872.03
   - Long ratio: Fear = 0.5099 vs Greed = 0.4799
   - Median leverage proxy: Fear = 0.2133 vs Greed = 0.6144

3. **Segments reveal clear differences**
   - Strongest segment by average total PnL: `Low Leverage + Frequent + Consistent Winners` (avg total PnL = 995,293.88).
   - High leverage can still perform, but appears more polarized across consistency groups.
   - `Low Leverage + Frequent + Inconsistent` is the only segment with negative average total PnL.

## Part C - Actionable Strategy Ideas
1. **Sentiment-aware leverage rule**  
   On Fear days, prefer lower effective leverage for inconsistent traders; allow higher risk only for consistent winners with stable performance history.

2. **Activity gating by segment**  
   Increase trade frequency primarily for frequent, consistent winners. For infrequent/inconsistent segments, reduce activity and require stricter setup quality, especially during Fear regimes.

## Supporting Outputs
- `outputs/data_quality.csv`
- `outputs/sentiment_comparison.csv`
- `outputs/segment_summary.csv`
- `outputs/pnl_by_sentiment.png`
- `outputs/trade_frequency_timeseries.png`
- `outputs/leverage_by_sentiment.png`
- `outputs/segment_counts.png`
