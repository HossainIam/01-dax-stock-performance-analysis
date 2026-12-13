# 01-dax-stock-performance-analysis.
## Data & Methodology
- **Source:** Yahoo Finance via `yfinance`, daily data Dec 2021 – Dec 2026.
- **Adjusted prices:** Prices are adjusted for dividends and stock splits
  (`auto_adjust=True`), so returns are total returns. No splits occurred in
  this period; all adjustments come from dividends (e.g. Allianz €17.10, May 2026).
- **Benchmark:** DAX (`^GDAXI`), a performance index including reinvested dividends.
- Details: [Why adjusted prices?](docs/adjusted_prices.md)

# DAX Stock Performance Analysis: Returns, Trends & Risk (Python)
 
How did three of Germany's largest companies (SAP, Siemens and Allianz) perform against the DAX over five years? This project downloads real market data, cleans it, and compares total returns, annual growth and risk.
 
![Cumulative growth](images/cumulative_growth.png)
 
## Key Findings (Dec 2021 – Nov 2026)
 
| Company | Growth factor | Total return | Annual return (CAGR) | Annual volatility | Worst day | Best day |
|---|---|---|---|---|---|---|
| **Allianz** | 2.99 | +199.5% | 24.3% | 19.3% | −6.1% | +7.3% |
| **Siemens** | 1.94 | +94.4% | 14.1% | 30.5% | −9.4% | +10.6% |
| **SAP** | 1.78 | +78.4% | 12.1% | 29.1% | −16.1% | +10.6% |
| **DAX Index** | 1.64 | +64.0% | 10.3% | 17.1% | −5.0% | +7.9% |
 
- **All three stocks beat the DAX.** €100 invested in the DAX grew to €164; in Allianz it grew to €299.
- **Allianz was the clear winner on a risk-adjusted basis:** more than twice the DAX's annual return (24.3% vs 10.3%) with only slightly higher volatility (19.3% vs 17.1%).
- **Siemens and SAP beat the DAX on return, but not per unit of risk.** Their volatility (about 30%) was 1.7× the DAX's. Return per unit of volatility: Allianz 1.25, DAX 0.60, Siemens 0.46, SAP 0.42.
- **SAP had the most extreme single day** (−16.1%), a reminder that single-stock risk is much higher than index risk.
- **Allianz's dividends matter:** with a dividend yield of around 4–5% a year, a large part of its total return came from dividends, which is why adjusted prices are used.
 
![Risk vs return](images/risk_vs_return.png)
 
## Data & Methodology
 
- **Source:** Yahoo Finance via `yfinance`, daily data from 1 Dec 2021 to 30 Nov 2026.
- **Tickers:** `^GDAXI` (DAX), `SAP.DE`, `SIE.DE`, `ALV.DE` (Xetra listings).
- **Adjusted prices:** Prices are adjusted for dividends and stock splits (`auto_adjust=True`), so all returns are total returns (before taxes and fees). No splits occurred in this period; all adjustments come from dividends.
- **Benchmark:** The DAX is a performance index, so it already includes reinvested dividends and the comparison is like-for-like.
- **Missing values:** Non-trading days are forward-filled with the last available price.
- **Metrics:**
  - Daily return: $r_t = P_t / P_{t-1} - 1$
  - Growth factor: $\prod (1 + r_t)$
  - CAGR: $\text{Growth factor}^{1/\text{years}} - 1$
  - Annual volatility: $\sigma_{\text{daily}} \times \sqrt{252}$
 
More detail on dividend and split adjustment: [docs/adjusted_prices.md](docs/adjusted_prices.md)
 
## Project Structure
 
```
01-dax-stock-performance-analysis/
├── data/                  # downloaded CSVs (not committed, re-created by the notebook)
├── docs/
│   └── adjusted_prices.md # theory and math of price adjustment
├── images/                # charts used in this README
├── notebooks/
│   └── 01_dax_analysis.ipynb
├── requirements.txt
└── README.md
```
 
## How to Run
 
```bash
git clone https://github.com/HossainIam/01-dax-stock-performance-analysis.git
cd 01-dax-stock-performance-analysis
pip install -r requirements.txt
jupyter notebook notebooks/01_dax_analysis.ipynb
```
 
## Tools
 
Python · pandas · NumPy · yfinance · Matplotlib · Jupyter
 
## Limitations & Next Steps
 
- Past performance does not predict future returns; results depend on the chosen period.
- Returns are gross (before taxes, fees and currency effects).
- Siemens plans to spin off part of Siemens Healthineers, effective 30 April 2027; future data will need to account for this.
- Next projects: financial ratio analysis of DAX companies, and portfolio risk metrics (Sharpe ratio, beta, maximum drawdown).
 
## Author
 
**Md Farhad Hossain**, MSc AI & Data Analytics (HNU), BBA Finance
GitHub: [HossainIam](https://github.com/HossainIam)
 