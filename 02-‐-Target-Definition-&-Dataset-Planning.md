## Prediction Target

Binary classification: 1 = dividend cut in next 12 months, 0 = no cut

## Why Not Use a "Safety Score"?

- Cuts are clear, objective events
- Enables accurate backtesting
- Model probabilities serve as continuous safety indicator

## Dataset Scope

- Global stocks (U.S., EU, Asia, etc.)
- Minimum 10–15 years of historical data
- Quarterly alignment, with real-world lag simulation

## Labeling Method

- At each quarter-end (T), label 1 if a cut occurred between T and T+12M
- Freeze all input data as of T (no leakage!)

## Train/Val/Test Approach

- Walk-forward validation (train on Q1–Qn, test on Qn+1)
- Optionally train multiple models on different windows (e.g. 2008–18 vs. 2010–20)
- Compare model outputs across time for consistency and robustness
- Final model = trained on full history after robustness proven
