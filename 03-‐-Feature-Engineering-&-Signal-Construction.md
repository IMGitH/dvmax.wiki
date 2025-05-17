# 📊 Feature Set – Dividend Stock Selection Model

This guide defines the **strict and final set of features** used in the dividend safety and value scoring model. Features are chosen for robustness, clarity, and refreshability.

---

## 🧮 Fundamental Features

These metrics describe the financial health and dividend sustainability of a stock.

| Feature                   | Lookback | Refresh    | Description                          | Calculation Formula |
|---------------------------|----------|------------|--------------------------------------|---------------------|
| **Dividend Yield (TTM)**  | 12M      | Quarterly  | Primary income metric                | `dividend per share (TTM) / price` |
| **Dividend CAGR (5Y)**    | 5Y       | Quarterly  | Consistency of dividend growth       | `((D_end / D_start) ** (1 / years)) - 1` |
| **Payout Ratio (EPS)**    | 1Y       | Quarterly  | Dividend sustainability              | `dividend per share / earnings per share` |
| **Net Debt / EBITDA**     | 3Y       | Quarterly  | Leverage and debt risk               | `(totalDebt - cashAndShortTermInvestments) / EBITDA`<br>EBITDA = `incomeBeforeTax + interestExpense + depreciationAndAmortization` |
| **EBIT / Interest**       | 3Y       | Quarterly  | Solvency under stress                | `incomeBeforeTax / interestExpense`<br>(assumes EBIT ≈ income before tax) |
| **EPS Growth (3Y CAGR)**  | 3Y       | Quarterly  | Profit expansion indicator           | `((EPS_end / EPS_start) ** (1 / 3)) - 1` |
| **FCF Growth (3Y CAGR)**  | 3Y       | Quarterly  | Cash flow health                     | `((FCF_end / FCF_start) ** (1 / 3)) - 1` |

---

## 📈 Price-Based Features

Market-derived signals capturing performance and volatility.

| Feature                      | Lookback | Refresh | Description                          | Calculation Formula |
|------------------------------|----------|---------|--------------------------------------|---------------------|
| **6M Total Return**          | 6M       | Weekly  | Measures recent momentum             | `(price_now / price_6m_ago) - 1` |
| **12M Total Return**         | 12M      | Weekly  | Longer-term trend strength           | `(price_now / price_12m_ago) - 1` |
| **Max Drawdown**             | 12M      | Monthly | Measures price collapse risk         | `max((peak - trough) / peak)` where peak precedes trough |
| **Volatility (std, 3M)**     | 3M       | Monthly | Near-term risk proxy                 | `standard deviation of daily returns over 3 months` |
| **50 / 200-day SMA Delta**   | 200D     | Weekly  | Technical trend confirmation         | `(SMA_50 - SMA_200) / SMA_200` |

---

## 🧭 Valuation Anchors

Helps flag value opportunities and overvaluation.

| Feature                            | Lookback | Refresh | Description                          | Calculation Formula |
|------------------------------------|----------|---------|--------------------------------------|---------------------|
| **Dividend Yield vs 5Y Median**    | 5Y       | Weekly  | Relative valuation signal            | `(current_yield - median_yield) / median_yield` |
| **Price-to-Earnings (P/E)**        | TTM      | Weekly  | Profit-based valuation anchor        | `price / EPS` |
| **Price-to-Free-Cash-Flow (P/FCF)**| TTM      | Weekly  | Cash-based valuation anchor          | `price / free cash flow per share` |

---

## 🧠 Sector Encoding

Categorical feature for modeling sector-specific payout norms.

| Feature                   | Type         | Description                          | Calculation Formula |
|---------------------------|--------------|--------------------------------------|---------------------|
| **Sector (One-Hot)**      | Categorical  | Encodes typical dividend behavior    | `sector -> one-hot dictionary, e.g., {'sector_utilities': 1}` |

---

## ⏱️ Summary of Update Frequencies

| Frequency   | Features                                             |
|-------------|------------------------------------------------------|
| **Weekly**  | 6M/12M Returns, Yield vs 5Y, SMA Delta, Valuation    |
| **Monthly** | Max Drawdown, Volatility                            |
| **Quarterly**| Fundamentals: EPS/FCF Growth, Debt, Payout Ratio   |

---
