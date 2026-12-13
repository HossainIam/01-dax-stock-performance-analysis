# 01-dax-stock-performance-analysis.
## Data & Methodology
- **Source:** Yahoo Finance via `yfinance`, daily data Dec 2021 – Dec 2026.
- **Adjusted prices:** Prices are adjusted for dividends and stock splits
  (`auto_adjust=True`), so returns are total returns. No splits occurred in
  this period; all adjustments come from dividends (e.g. Allianz €17.10, May 2026).
- **Benchmark:** DAX (`^GDAXI`), a performance index including reinvested dividends.
- Details: [Why adjusted prices?](docs/adjusted_prices.md)