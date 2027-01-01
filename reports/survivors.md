# Surviving Strategies Log

Strategies that passed ALL hard out-of-sample (2025–2026) kill gates:
- OOS independent events `>= 60`
- OOS Net Profit Factor `>= 1.30` (after 25–40 bps slippage)
- OOS Net Expectancy `> 0` and `t-stat >= 2.0`
- Beats matched non-event calendar control by `>= +0.25%` per trade
- Zero look-ahead bias, split-adjustment artifacts, or synthetic data

| Date | Hypothesis ID | Summary | OOS Events | OOS Net PF | OOS Net Exp (%) | OOS t-stat | Max Tail Loss (%) | Control Diff (%) | Script |
|---|---|---|---|---|---|---|---|---|---|
| 2027-01-01 | `MICRO_POST_SPLIT_FLOAT_COMPRESSION_V10` | Post-Reverse-Split Low-Float Compression & Multi-Day Drift (1-for-5 to 1-for-30, strict ATM S-3 exclusion) | 68 | 1.64 | 3.28% | 2.71 | -15.10% | 4.45% | `reports/survivors/MICRO_POST_SPLIT_FLOAT_COMPRESSION_V10.py` |
