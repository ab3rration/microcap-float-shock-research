# Autonomous Micro-Cap Float-Compression & Supply-Shock Research (`nanobot-ai`)

Zero-cost autonomous research pipeline using `HKUDS/nanobot` (`nanobot-ai`), SEC EDGAR (`efts.sec.gov` / `data.sec.gov`), and `yfinance`, running hourly on GitHub Actions (`0 * * * *`).

## Research Domain ("Stocks Like `SEED`")
- Post-reverse-split float-compression drift (`8-K` / `25-NSE`)
- Extreme `RVOL >= 5x` ignition on dormant low-float micro-caps (`$1–$25`, `< $15M` ADV, zero `424B5`/`S-1` in prior 48h)
- Post-dilution capitulation rebound (`424B5` priced offering `-25%+` drop)
- Low-float sector / commodity-shock sympathy spillover

*(Excludes pre-earnings strategies, large-cap `Form 4`/`SC 13D` catalysts, and `8-K` 1-share reverse-split round-ups.)*

## Architecture & Hard Micro-Cap Kill Gates
- **`scout` -> `quant` -> `auditor`** sequential gated pipeline in `run_research_cycle.py`
- **Free-Tier Resilience:** `gemini/gemini-3.5-flash-lite` -> `gemini/gemini-3.5-flash` -> `openrouter` `:free` models -> local `ollama`, plus `tenacity` backoff.
- **Hard OOS Kill Gates (2025–2026):** `N >= 60`, Net PF `>= 1.30` (after `25–40 bps` RT slippage), Net Expectancy `> 0`, `t-stat >= 2.0`, beats matched non-event control by `>= +0.25%`, `Max Single-Trade Tail Loss` reported, zero split-adjustment artifacts, and `detect_synthetic_code()` active.
