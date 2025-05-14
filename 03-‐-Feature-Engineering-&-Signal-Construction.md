# 📊 Feature Set – Dividend Stock Selection Model

This guide defines the **strict and final set of features** used in the dividend safety and value scoring model. Features are chosen for robustness, clarity, and refreshability.

---

## 🧮 Fundamental Features

These metrics describe the financial health and dividend sustainability of a stock.

| Feature                   | Lookback | Refresh    | Description                          |
|---------------------------|----------|------------|--------------------------------------|
| **Dividend Yield (TTM)**  | 12M      | Quarterly  | Primary income metric                |
| **Dividend CAGR (5Y)**    | 5Y       | Quarterly  | Consistency of dividend growth       |
| **Payout Ratio (EPS)**    | 1Y       | Quarterly  | Dividend sustainability              |
| **Net Debt / EBITDA**     | 3Y       | Quarterly  | Leverage and debt risk               |
| **EBIT / Interest**       | 3Y       | Quarterly  | Solvency under stress                |
| **EPS Growth (3Y CAGR)**  | 3Y       | Quarterly  | Profit expansion indicator           |
| **FCF Growth (3Y CAGR)**  | 3Y       | Quarterly  | Cash flow health                     |

---

## 📈 Price-Based Features

Market-derived signals capturing performance and volatility.

| Feature                      | Lookback | Refresh | Description                          |
|------------------------------|----------|---------|--------------------------------------|
| **6M Total Return**          | 6M       | Weekly  | Measures recent momentum             |
| **12M Total Return**         | 12M      | Weekly  | Longer-term trend strength           |
| **Max Drawdown**             | 12M      | Monthly | Measures price collapse risk         |
| **Volatility (std, 3M)**     | 3M       | Monthly | Near-term risk proxy                 |
| **50 / 200-day SMA Delta**   | 200D     | Weekly  | Technical trend confirmation         |

---

## 🧭 Valuation Anchors

Helps flag value opportunities and overvaluation.

| Feature                            | Lookback | Refresh | Description                          |
|------------------------------------|----------|---------|--------------------------------------|
| **Dividend Yield vs 5Y Median**    | 5Y       | Weekly  | Relative valuation signal            |
| **Price-to-Earnings (P/E)**        | TTM      | Weekly  | Profit-based valuation anchor        |
| **Price-to-Free-Cash-Flow (P/FCF)**| TTM      | Weekly  | Cash-based valuation anchor          |

---

## 🧠 Sector Encoding

Categorical feature for modeling sector-specific payout norms.

| Feature                   | Type         | Description                          |
|---------------------------|--------------|--------------------------------------|
| **Sector (One-Hot)**      | Categorical  | Encodes typical dividend behavior    |

---

## ❌ Excluded Features (Not Used)

These were evaluated but excluded due to sparsity, noise, or redundancy:

- Dividend Increase Streak
- Sector-relative Return
- Macro (GDP, PMI, Recession)
- Analyst Forecast Deltas
- ETF Crowding or Ownership

---

## ⏱️ Summary of Update Frequencies

| Frequency   | Features                                             |
|-------------|------------------------------------------------------|
| **Weekly**  | 6M/12M Returns, Yield vs 5Y, SMA Delta, Valuation    |
| **Monthly** | Max Drawdown, Volatility                            |
| **Quarterly**| Fundamentals: EPS/FCF Growth, Debt, Payout Ratio   |

---

