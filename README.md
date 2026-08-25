# Analytical Case Portfolio: NYKAA Stock Price Analysis

Course assignment (DA8105 — Programming with Python): an analysis of NYKAA
(FSN E-Commerce Ventures Ltd., NSE) daily stock price data from May 2026 to
August 2026.

## Contents
- `NYKAA_Analytical_Case_Portfolio.ipynb` — the full notebook: business
  objective, data acquisition/cleaning, descriptive statistics, time series
  analysis, visualizations, and limitations/suggestions.
- `NYKAA.csv` — raw OHLCV price data (INR) used in the analysis.
- `chart1_price_ma.png`, `chart2_return_distribution.png`,
  `chart3_rolling_volatility.png` — exported chart images.

## How to run
```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook NYKAA_Analytical_Case_Portfolio.ipynb
```

## Note on the dataset
Nykaa listed on the NSE in November 2021, so unlike a mature stock like
Apple or Amazon it does not have decades of price history. A ~4-month
window (May–Aug 2026) was used, and the notebook uses shorter rolling
windows (10-day/20-day moving averages) accordingly — this is discussed
explicitly in the notebook's Limitations section.

## Summary
The notebook examines NYKAA's price trend (including a sharp mid-June
breakout), daily return distribution, and rolling volatility over the
sample period, and discusses the limitations of a short, single-stock,
price-only dataset.
