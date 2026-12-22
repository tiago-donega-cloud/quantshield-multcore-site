# QuantShield MultCore — Official Web Presence & Quantitative Audit Pack

Official institutional landing page and downloadable 5-Year Quantitative Audit Pack for **QuantShield MultCore**, a 100% automated, multi-asset intraday algorithmic portfolio executed on MetaTrader 5.

## Core Architecture
- **6 Uncorrelated Engines across 5 Global Markets:** Nasdaq (`USTEC`), DAX (`DE30`/`DE40`), Gold (`XAUUSD`), Bitcoin (`BTCUSD`), and FX (`USDCAD`) combining Trend/Breakout and Mean-Reversion/Liquidity regimes.
- **Strict Risk Governance:** Fixed `1.50%` mathematical risk per initial trade with hard server-side Stop Loss on every order.
- **Zero Tail-Risk Mechanics:** Zero Martingale, Zero Grid, Zero Averaging Down, and `100%` Intraday execution (`$0.00` overnight swap).
- **24/7 Cloud Execution:** Dedicated Windows Server VPS (`100% Algo Trading`, zero manual intervention).

## 5-Year Real-Tick Audit Summary (2022–2026)
Validated in the official MetaTrader 5 Strategy Tester (*Every Tick Based on Real Ticks*, Exness tick feed, `50 ms` emulated latency, *Optimization: Disabled*):

| Metric | Audited Result |
| :--- | :--- |
| **Total Audited Trades** | `3,696` |
| **Statistical Significance (t-stat)** | `6.99` |
| **Quarterly Sharpe Ratio** | `3.09` |
| **Positive Years / Semesters** | `5/5` Years (`100%`) · `10/10` Semesters (`100%`) |
| **Positive Quarters / Months** | `18/20` Quarters (`90%`) · `47/60` Months (`78.3%`) |
| **Cumulative Return (Linear 1.50% Risk)** | `+796.4%` (`+530.91R`) |
| **Overnight Swap Cost** | `$0.00` |
| **Worst Historical Month** | `-20.9%` (Oct 2022 · recovered `+42.4%` in Nov 2022) |

## Repository Contents
- `index.html` — Static bilingual (`EN` default / `PT-BR` toggle) landing page with interactive Chart.js backtest curves, 60-month heatmap, realistic haircut calculator, and AI due-diligence prompt.
- `QuantShield_MultCore_Audit_Pack.pdf` — Downloadable institutional fact sheet formatted for independent investor verification in ChatGPT, Gemini, or Claude.

## Deployment (Cloudflare Pages)
This is a zero-build static site:
- **Framework preset:** `None`
- **Build command:** *(empty)*
- **Build output directory:** `/`

## Risk Disclaimer
Trading leveraged financial markets (CFDs, Indices, Forex, Cryptocurrencies, and Commodities) carries a high level of risk and may not be suitable for all investors. Historical backtest simulations and past live performance do not guarantee future results. Trade only with risk capital.
