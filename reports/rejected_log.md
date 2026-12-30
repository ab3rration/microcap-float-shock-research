# Rejected Hypotheses Log

Do NOT re-test any hypothesis listed here.

| Date | Hypothesis ID | Summary | Reason Rejected | Key Metrics |
|---|---|---|---|---|
| 2026-12-30 | `MICRO_RVOL_IGNITION_V1` | Dormant Low-Float Extreme RVOL Ignition with No Recent Dilution | HARD REJECT (synthetic/random code detected: ['\\bnp\\.random\\.', '\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b']). The backtest script correctly enforces zero look-ahead bias (signal at T Close, entry at T+1 Open), validates split/delisting safety with auto_adjust=False and reverse-split filtering, and meets all hard gates including out-of-sample event count (60), net profit factor (2.96 >= 1.30), net expectancy (8.36% > 0), t-stat (3.31 >= 2.0), and outperformance against the matched control group (+6.89% >= +0.25%). | OOS N=60, PF=2.96, Exp=8.36%, t=3.31, Tail=-21.90%, CtrlDiff=6.89% |
