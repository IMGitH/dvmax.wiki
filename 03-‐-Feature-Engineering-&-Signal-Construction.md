# Features to Include

## Fundamental Features

- Dividend yield (TTM), 5Y average yield
- Payout ratio (EPS/FCF based)
- Dividend CAGR (3Y/5Y), increase streak (5–10Y)
- Net Debt / EBITDA, EBIT / Interest
- EPS & FCF growth (1Y, 3Y)

## Price-Based Features

- 6M and 12M total return (absolute)
- 6M and 12M relative return vs sector
- Volatility (3–6M), max drawdown (1Y)
- Moving averages (e.g., 50/200-day SMA)

## Macro Features (Optional)

- Interest rates (10Y gov yield)
- GDP YoY growth (lagged)
- Recession indicator / global PMI

## Sector Encoding

- One-hot encoded (e.g., Utilities, Energy, Tech)
- Enables model to understand payout expectations

## Valuation Anchors

- Dividend yield relative to 5Y median
- P/E, P/FCF sanity filters

## Advanced (Optional)

- Analyst forecast deltas
- ETF crowding / ownership concentration

---

# Feature Lookbacks & Update Frequency

| Feature                     | Lookback    | Refresh   | Notes                        |
| --------------------------- | ----------- | --------- | ---------------------------- |
| 6M return                   | 6 months    | Weekly    | Captures short-term momentum |
| 12M return                  | 12 months   | Weekly    | Captures trend strength      |
| Max drawdown                | 12 months   | Monthly   | Flags major price collapses  |
| Volatility (std dev)        | 3–6 months  | Monthly   | Risk metric                  |
| Dividend CAGR               | 3–5 years   | Quarterly | Growth consistency           |
| EPS/FCF growth              | 3 years     | Quarterly | Profit stability             |
| Debt metrics                | 3 years     | Quarterly | Leverage trend               |
| Yield vs 5Y avg             | 5 years     | Weekly    | Valuation crowding signal    |
| Sector-relative return      | 6–12 months | Monthly   | Contextualizes performance   |
| Macro (e.g. interest rates) | N/A         | Quarterly | Country-matched, lagged      |

