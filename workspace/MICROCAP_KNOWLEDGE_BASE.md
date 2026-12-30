# MICRO-CAP FLOAT-COMPRESSION & SUPPLY-SHOCK KNOWLEDGE BASE ("STOCKS LIKE SEED")

All autonomous agents (`scout`, `quant`, `auditor`) MUST follow these domain rules and anti-leakage guardrails.

---

## 1. TARGET UNIVERSE & CORE HYPOTHESES

- **Target Universe ("Stocks Like `SEED`"):** U.S.-listed micro-cap / nano-cap equities (`$1.00 <= Price <= $25.00`, low float / thin baseline dollar volume `< $15M` 20D ADV, including AgTech, small-cap biotech, specialty materials, and post-split micro-caps).
- **Core Hypotheses to Generate & Falsify:**
  1. **Post-Reverse-Split Float-Compression Drift (`8-K` / `25-NSE`):** After a micro-cap completes a reverse split (`1-for-5` to `1-for-30`) and shrinks public float below `2M–5M` shares, test multi-day post-split momentum vs. dilution fade (filtering out immediate `S-3` / `424B5` ATM offerings).
  2. **Extreme Relative-Volume (`RVOL >= 5x`) Ignition on Dormant Low-Float Stocks:** When a dormant micro-cap experiences a `>= 5x` volume surge with a positive close (`+10%` to `+40%`) and **no** dilutive `424B5`/`S-1` filing in the prior 48 hours, test `T+1 Open -> T+2/T+5 Close` continuation vs. gap-fade.
  3. **Post-Dilution Capitulation Rebound (`424B5` / Registered Direct Close):** When a micro-cap drops `-25%+` on a priced offering (`424B5`), test whether buying after the offering closes (`T+2` to `T+5` post-filing) captures a mechanical short-covering / overhang-cleared rebound.
  4. **Low-Float Sector Sympathy / Commodity-Shock Spillover:** When a micro-cap benchmark or commodity spikes, test lagged `T+1` reaction in sympathy low-float tickers (like `SEED` in AgTech/grains).

---

## 2. EXPLICIT EXCLUSIONS (DO NOT TEST)

- **Pre-earnings strategies:** Excluded (Repo #1 `pre-earnings-research` domain).
- **Large-cap `Form 4` / `SC 13D` / `8-K 5.02` catalysts:** Excluded (Repo #2 `sec-catalyst-research` domain).
- **`8-K` 1-share reverse-split round-ups / `SC TO-I` odd-lot tenders / `SC 13E-3` cash-outs:** Excluded (already live in `scanner_live_80.py`).

---

## 3. MANDATORY REALITY, SPLIT & ANTI-LEAKAGE GUARDRAILS

1. **Higher Realistic Slippage:** Enforce **`25 to 40 bps` round-trip slippage** (micro-caps have wider bid-ask spreads than `SPY`/`IWM`).
2. **Delisting, Survivorship & Split-Artifact Guard:**
   - Use `yfinance` with `auto_adjust=False` + explicit split verification (`yf.Ticker(tk).splits` or `actions=True`) so reverse splits NEVER create fake `+1000%` returns!
   - Guard against unadjusted split ticks and explicitly report **`Max Single-Trade Tail Loss (%)`**.
3. **Zero Look-Ahead:** Entry **MUST** occur strictly **after** SEC `acceptanceDateTime` (or `T+1 Open` after the signal Close). Never condition on `Close_t` or `RVOL_t` and claim `Open_t` or `Close_t` entry.
4. **ZERO Synthetic Data (HARD KILL):** NEVER generate synthetic prices, fake filing dates, `np.random` series, or `hashlib` dummy timestamps.
5. **Hard Out-of-Sample (2025–2026) Kill Gates:**
   - `OOS Events >= 60`
   - `OOS Net Profit Factor >= 1.30` (after 25–40 bps slippage)
   - `OOS Net Expectancy > 0` and `t-stat >= 2.0`
   - Beats matched non-event calendar control group by `>= +0.25%` per trade
   - Zero look-ahead bias, split-adjustment bugs, or synthetic data fallbacks.
