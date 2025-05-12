## Model Type

- Primary: XGBoost Classifier
- Baseline: Logistic Regression
- Optional: MLP, LSTM (if using sequences)

## Avoiding Lookahead Bias

- Use only data available *at or before* prediction point
- Shift fundamentals to reflect earnings publication delay
- Align trading to post-earnings windows, not calendar ends

## Validation Strategy

- Walk-forward testing (e.g., 2005–2015 train → 2016 test)
- Train on expanding windows, compare prediction consistency
- Prefer models with stable recall of cuts across regimes

## Imbalanced Label Handling

- Use AUC, F1, and recall (especially for "cut" class)
- Oversample cuts / scale_pos_weight in training
- Analyze calibration curve to assess probability confidence

## Buy/Sell Control

- Rebalance quarterly
- Apply minimum holding period (2–3 quarters)
- Replace only if incoming stock has significant edge