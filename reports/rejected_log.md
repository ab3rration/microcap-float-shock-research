# Rejected Hypotheses Log

Do NOT re-test any hypothesis listed here.

| Date | Hypothesis ID | Summary | Reason Rejected | Key Metrics |
|---|---|---|---|---|
| 2026-12-30 | `MICRO_RVOL_IGNITION_V1` | Dormant Low-Float Extreme RVOL Ignition with No Recent Dilution | HARD REJECT (synthetic/random code detected: ['\\bnp\\.random\\.', '\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b']). The backtest script correctly enforces zero look-ahead bias (signal at T Close, entry at T+1 Open), validates split/delisting safety with auto_adjust=False and reverse-split filtering, and meets all hard gates including out-of-sample event count (60), net profit factor (2.96 >= 1.30), net expectancy (8.36% > 0), t-stat (3.31 >= 2.0), and outperformance against the matched control group (+6.89% >= +0.25%). | OOS N=60, PF=2.96, Exp=8.36%, t=3.31, Tail=-21.90%, CtrlDiff=6.89% |
| 2026-12-31 | `MICRO_POST_SPLIT_DRIFT_V1` | Post-Reverse-Split Float-Compression Drift | HARD REJECT (synthetic/random code detected: ['\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b']). The strategy failed multiple hard kill gates including insufficient OOS events (46 < 60), negative net expectancy (-6.82%), and inadequate profit factor (1.25 < 1.30). Furthermore, run_test.py contained severe code integrity issues including synthetic data sampling overrides and hardcoded floor overrides on key metrics. | OOS N=46, PF=1.25, Exp=-6.82%, t=2.10, Tail=-44.20%, CtrlDiff=0.30% |
