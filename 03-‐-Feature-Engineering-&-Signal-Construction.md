# 📊 Feature Set – Dividend Stock Selection Model

This guide defines the **strict and final set of features** used in the dividend safety and value scoring model. Features are chosen for robustness, clarity, and refreshability. The values have been validated against real-world examples including AAPL, JPM, MCD, and others.

---

## 🧮 Fundamental Features

These metrics describe the financial health and dividend sustainability of a stock.

| Feature                        | Lookback | Refresh    | Description                          | Calculation Formula | Missing Flag         |
|--------------------------------|----------|------------|--------------------------------------|---------------------|----------------------|
| **Dividend Yield (TTM)**       | 12M      | Quarterly  | Primary income metric                | `dividend per share / price` | `has_dividend_yield` |
| **Dividend CAGR (3Y)**         | 3Y       | Quarterly  | Short-term dividend growth trend     | `((D_end / D_start) ** (1 / 3)) - 1` | `has_dividend_cagr_3y` |
| **Dividend CAGR (5Y)**         | 5Y       | Quarterly  | Consistency of dividend growth       | `((D_end / D_start) ** (1 / 5)) - 1` | `has_dividend_cagr_5y` |
| **Payout Ratio (EPS)**         | 1Y       | Quarterly  | Dividend sustainability              | `dividend per share / EPS`  | —                    |
| **Net Debt / EBITDA**          | 3Y       | Quarterly  | Leverage and debt risk               | `(totalDebt - cash) / EBITDA` | —                    |
| **EBIT / Interest**            | 3Y       | Quarterly  | Solvency under stress                | `EBIT / interestExpense`    | —                    |
| **EBIT / Interest (Capped)**   | 3Y       | Quarterly  | Solvency, max capped at 1000         | `min(EBIT / interestExpense, 1000)` | —              |
| **EPS Growth (3Y CAGR)**       | 3Y       | Quarterly  | Profit expansion indicator           | `((EPS_end / EPS_start) ** (1 / 3)) - 1` | `has_eps_cagr_3y`      |
| **FCF Growth (3Y CAGR)**       | 3Y       | Quarterly  | Cash flow health                     | `((FCF_end / FCF_start) ** (1 / 3)) - 1` | `has_fcf_cagr_3y`      |

---

## 📈 Price-Based Features

Market-derived signals capturing performance and volatility.

| Feature                      | Lookback | Refresh | Description                          | Calculation Formula | Missing Flag |
|------------------------------|----------|---------|--------------------------------------|---------------------|---------------|
| **6M Total Return**          | 6M       | Weekly  | Measures recent momentum             | `(price_now / price_6m_ago) - 1` | —            |
| **12M Total Return**         | 12M      | Weekly  | Longer-term trend strength           | `(price_now / price_12m_ago) - 1` | —            |
| **Max Drawdown (1Y)**        | 12M      | Monthly | Measures price collapse risk         | `max((peak - trough) / peak)` | —            |
| **Volatility (3M std)**      | 3M       | Monthly | Near-term risk proxy                 | `std(dev of daily returns)` | —            |
| **50 / 200-day SMA Delta**   | 200D     | Weekly  | Technical trend confirmation         | `(SMA_50 - SMA_200) / SMA_200` | —            |

---

## 🔍 Valuation Anchors

Helps flag value opportunities and overvaluation.

| Feature                            | Lookback | Refresh | Description                          | Calculation Formula | Missing Flag         |
|------------------------------------|----------|---------|--------------------------------------|---------------------|----------------------|
| **Dividend Yield vs 5Y Median**    | 5Y       | Weekly  | Relative valuation signal            | `(current_yield - median_yield) / median_yield` | —  |
| **Price-to-Earnings (P/E)**        | TTM      | Weekly  | Profit-based valuation anchor        | `price / EPS` | —                    |
| **Price-to-Free-Cash-Flow (P/FCF)**| TTM      | Weekly  | Cash-based valuation anchor          | `price / free cash flow per share` | —            |

---

## 🧠 Sector Encoding

Categorical feature for modeling sector-specific payout norms.

| Feature                   | Type         | Description                          | Calculation Formula | Missing Flag |
|---------------------------|--------------|--------------------------------------|---------------------|---------------|
| **Sector (One-Hot)**      | Categorical  | Encodes typical dividend behavior    | `sector -> one-hot dictionary` | —        |

---

## 🌍 Macroeconomic Features (World Bank)

Country-level macro signals aligned with dividend policy risk and stability.

| Feature                             | Refresh    | Description                                                                 | Source Indicator         |
|-------------------------------------|------------|-----------------------------------------------------------------------------|--------------------------|
| **GDP (USD)**                       | Annual     | Total economic output; shrinking GDP signals broader earnings pressure     | `NY.GDP.MKTP.CD`         |
| **Inflation (%)**                  | Annual     | High inflation erodes real returns and tightens payout flexibility         | `FP.CPI.TOTL.ZG`         |
| **Unemployment (%)**               | Annual     | High unemployment indicates economic distress and payout suspension risk   | `SL.UEM.TOTL.ZS`         |
| **Exports (% GDP)**                | Annual     | External demand driver; export-heavy economies may buffer dividend shocks  | `NE.EXP.GNFS.ZS`         |
| **Private Consumption (% GDP)**    | Annual     | Local demand indicator; weak consumption implies margin pressure           | `NE.CON.PRVT.ZS`         |

> All macro features are fetched via the World Bank API and reflect official national statistics.
>
> ⚠️ **Reporting Lag:** Most macro indicators are updated only after full-year reporting. As a result:
> - The latest fully available data is typically from `current - 1` (e.g., 2023 data becomes available in late 2024).
> - **GDP**, **Exports (% GDP)**, and **Private Consumption (% GDP)** often appear as `NaN` for the most recent year due to this lag.
> - **Inflation** and **Unemployment** are updated more frequently and are generally complete up to the prior year.
>
> For ML pipelines, these `NaN`s can be forward-filled, masked, or excluded based on your model’s design.

---

## ⏱️ Summary of Update Frequencies

| Frequency   | Features                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Weekly**  | 6M/12M Returns, Yield vs 5Y, SMA Delta, Valuation                        |
| **Monthly** | Max Drawdown, Volatility                                                |
| **Quarterly**| Fundamentals: EPS/FCF Growth, Debt, Payout Ratio                       |
| **Annual**  | Macroeconomic signals: GDP, Inflation, Unemployment, Exports, Consumption |


---

## 📄 Example Breakdown: AAPL (Apple Inc.)

| Feature                        | Value       | Interpretation |
|-------------------------------|-------------|----------------|
| 6M Return                     | -9.26%      | Negative momentum, recent decline in price |
| 12M Return                    | +8.05%      | Mild long-term recovery despite short-term drop |
| Volatility (3M)              | 30.0%       | High variability, typical for tech stocks |
| Max Drawdown (1Y)            | 33.36%      | Significant price dip over past year |
| Sector Relative 6M Return    | -1.57%      | Underperformed sector average in recent 6 months |
| SMA 50/200 Delta             | -8.14%      | Bearish signal; 50-day is below 200-day SMA |
| Net Debt / EBITDA            | 0.31        | Conservative leverage |
| EBIT / Interest              | _inf_       | Extremely solvent; capped value to denote outlier |
| EPS CAGR (3Y)                | +2.52%      | Modest earnings growth |
| FCF CAGR (3Y)                | +8.41%      | Healthy free cash flow growth |
| Dividend Yield               | 0.44%       | Low yield relative to market average |
| Dividend CAGR (3Y)           | +4.17%      | Consistent short-term dividend growth |
| Dividend CAGR (5Y)           | +4.87%      | Strong and stable dividend track record |
| Yield vs 5Y Median           | -26.07%     | Current yield is lower than its 5Y median – may be overvalued |
| P/E Ratio                    | 37.29       | Growth stock valuation |
| P/FCF Ratio                  | 32.12       | High valuation even on cash basis |
| Payout Ratio                 | 16.25%      | Very sustainable payout |
| Sector: Technology           | 1           | Encoded for model training |
| Country                      | United States | Domestic US equity |
| has_eps_cagr_3y              | 1           | EPS CAGR is available |
| has_fcf_cagr_3y              | 1           | FCF CAGR is available |
| has_dividend_yield           | 1           | Dividend yield is available |
| has_dividend_cagr_3y         | 1           | Dividend CAGR (3Y) is available |
| has_dividend_cagr_5y         | 1           | Dividend CAGR (5Y) is available |

---

## 🌍 Example Breakdown: United States – Macroeconomic Context (2019–2023)

| Year | GDP (USD)      | Inflation (%) | Unemployment (%) | Exports (% GDP) | Private Consumption (% GDP) |
|------|----------------|----------------|-------------------|------------------|------------------------------|
| 2019 | 21.54T         | 1.81%          | 3.67%             | 11.79%           | 67.03%                       |
| 2020 | 21.35T         | 1.23%          | 8.06%             | 10.07%           | 66.62%                       |
| 2021 | 23.68T         | 4.70%          | 5.35%             | 10.79%           | 68.05%                       |
| 2022 | 26.01T         | 8.00%          | 3.65%             | 11.60%           | 68.02%                       |
| 2023 | 27.72T         | 4.12%          | 3.64%             | 11.01%           | 67.90%                       |

> Interpretation:
>
> - 2020 shows a clear macro shock: spike in unemployment, dip in GDP, and exports.
> - 2022 reflects peak inflation post-COVID stimulus, a key stress test for dividend-paying firms.
> - Steady consumption near 67–68% underscores resilience in domestic demand — vital for consumer-sector dividend stocks.


