<p align="center">
  <a href="https://quantshield-multcore.donega-link.workers.dev" target="_blank">
    <img src="./quantshield-banner.svg" alt="QuantShield MultCore 8P — Institutional Multi-Asset Quantitative Portfolio" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://quantshield-multcore.donega-link.workers.dev"><img src="https://img.shields.io/badge/LIVE_WEBSITE-Visit_Landing_Page-10B981?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Live Website" /></a>
  <a href="./QuantShield_MultCore_Audit_Pack.pdf"><img src="https://img.shields.io/badge/5--YEAR_AUDIT-Download_PDF-D97706?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="5-Year Audit PDF" /></a>
  <a href="./QuantShield_MultCore_4285_Trades_Sanitized.csv"><img src="https://img.shields.io/badge/OPEN_DATASET-4%2C285_Trades_CSV-0284C7?style=for-the-badge&logo=googlesheets&logoColor=white" alt="4,285 Trades CSV" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/t--stat-7.79-0F172A?style=flat-square&labelColor=10B981&color=0F172A" alt="t-stat 7.79" />
  <img src="https://img.shields.io/badge/Quarterly_Sharpe-3.55-0F172A?style=flat-square&labelColor=D97706&color=0F172A" alt="Quarterly Sharpe 3.55" />
  <img src="https://img.shields.io/badge/Positive_Quarters-20%2F20_(100%25)-0F172A?style=flat-square&labelColor=10B981&color=0F172A" alt="20/20 Positive Quarters" />
  <img src="https://img.shields.io/badge/Hard_Stop_Loss-1.50%25_Base-0F172A?style=flat-square&labelColor=10B981&color=0F172A" alt="Hard 1.50% Stop Loss" />
  <img src="https://img.shields.io/badge/Martingale_%2F_Grid-ZERO-0F172A?style=flat-square&labelColor=059669&color=0F172A" alt="Zero Martingale or Grid" />
  <img src="https://img.shields.io/badge/Overnight_Swap-%240.00-0F172A?style=flat-square&labelColor=D97706&color=0F172A" alt="Zero Overnight Swap" />
</p>

---

### Institutional Multi-Asset Quantitative Portfolio (`8P`)

**QuantShield MultCore 8P** is a 100% automated, rule-based intraday trading ecosystem engineered for disciplined capital growth and strict tail-risk protection on **MetaTrader 5**. Built on timeless price mechanics across **8 uncorrelated engines**, **7 global instruments**, and **5 asset classes** — zero black-box gimmicks, zero Martingale, zero Grid, and zero overnight gap exposure (`$0.00` swap across all `4,285` audited trades).

---

### Core Architecture · 8 Uncorrelated Engines

| Engine | Market (Vantage RAW ECN) | TF | Regime & Risk Safeguards | Audited Net (R) | Linear % | Win % | PF | Trades |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **QS-01 · Nasdaq Impulse** | `NAS100` | `M5` | Session Breakout + Asymmetric Scaling (Winning Trends Only) | **`+126.06R`** | `+189.1%` | `50.5%` | `1.42` | `930` |
| **QS-02 · DAX Momentum** | `GER40` | `M5` | European Session Breakout + Asymmetric Scaling (Intraday) | **`+119.90R`** | `+179.9%` | `44.4%` | `1.31` | `1,071` |
| **QS-03 · Gold Session** | `XAUUSD+` | `M5` | Session Breakout + Automated Capital-Protection Trailing | **`+68.60R`** | `+102.9%` | `47.6%` | `1.34` | `616` |
| **QS-04 · Crypto Continuation** | `BTCUSD` | `M5` | Intraday Session Momentum Continuation (Mon–Fri Only) | **`+67.89R`** | `+101.8%` | `45.4%` | `1.23` | `626` |
| **QS-05 · FX Equilibrium** | `USDCAD+` | `M15` | Low-Volatility Regime Mean Reversion (Sideways Shield) | **`+33.81R`** | `+50.7%` | `46.4%` | `1.21` | `278` |
| **QS-06 · Nasdaq Liquidity** | `NAS100` | `M5` | Asymmetric Intraday Liquidity Reversal (Uncorrelated vs. QS-01) | **`+98.01R`** | `+147.0%` | `28.3%` | `1.47` | `290` |
| **QS-07 · JPY Session Impulse** | `GBPJPY+` | `M15` | Non-USD Session Momentum + Dynamic Volatility Cap & Streak Brake | **`+49.40R`** | `+74.1%` | `46.3%` | `1.44` | `257` |
| **QS-08 · Euro Liquidity** | `EURUSD+` | `M15` | Asymmetric Intraday Liquidity Reversal + Dynamic Macro Shock Cap | **`+90.77R`** | `+136.2%` | `44.7%` | `1.75` | `217` |
| **CONSOLIDATED 8P PORTFOLIO** | **7 Global Markets** | **M5/M15** | **Near-Zero Daily Corr. (`+0.003` avg across 28 pairs)** | **`+654.45R`** | **`+981.7%`** | **`45.5%`** | **`1.37`** | **`4,285`** |

* **Strict Capital Protection:** Fixed `1.50%` base mathematical risk per initial trade with a hard server-side Stop Loss on every order, dynamic macro-shock volatility caps, and an automated streak-protection brake (`2.25%` MinLot fallback cap).
* **100% Intraday Discipline:** Every position closes strictly before daily market close (`$0.00` overnight swap across `4,285/4,285` trades, zero weekend gap risk).
* **24/7 Cloud Execution:** Dedicated Windows Server VPS (`100% Algo Trading`, zero manual intervention, perpetual US/EU/UK DST & holiday calendars through `2099+`).

---

### 5-Year Real-Tick Audit Summary (Jan 2022 – Dec 23, 2026)

Validated in the official **MetaTrader 5 Strategy Tester** (*Every Tick Based on Real Ticks*, **Vantage Markets RAW ECN** real tick history, `50 ms` emulated latency, full `$6/lot` FX/Gold commissions, *Optimization: Disabled*):

| Metric | Audited Result (`8P`) |
| :--- | :--- |
| **Total Audited Trades** | `4,285` |
| **Cumulative Return (Linear 1.50% Base Risk)** | **`+981.7%`** (`+654.45R` · Avg `+16.36%/mo` gross) |
| **Statistical Significance (`t-stat`)** | **`7.79`** *(Newey-West HAC robust: `6.82–7.08` · target > `3.0`)* |
| **Sharpe Ratio (Quarterly / Monthly)** | **`3.55`** Quarterly / **`3.23`** Monthly *(target > `2.0`)* |
| **10,000-Year Monte Carlo (Monthly-Block)** | **`99.99%` Positive Years** (`+99.4%` P05 · `+193.8%` Median linear · `+436.3%` Compounded) |
| **Positive Years / Semesters** | **`5 / 5` Years (`100%`)** · **`10 / 10` Semesters (`100%`)** |
| **Positive Quarters / Months** | **`20 / 20` Quarters (`100%`)** · **`50 / 60` Months (`83.3%` · `12/12` in 2026)** |
| **Lowest / Strongest Audited Year** | **`+149.7%`** (2022) / **`+253.2%`** (2026*) |
| **Max Closed-Trade Drawdown** | **`-33.4%`** Compounded / **`-39.6%`** Linear *(Worst Month: `-14.4%` Oct 2022)* |
| **Avg Daily Cross-Engine Correlation (28 pairs)** | **`+0.003`** *(range `-0.048` to `+0.075`)* |
| **Overnight Swap Cost** | **`$0.00`** (`100%` intraday flat) |

---

### Dual Audience Routing (Live Landing Page)

* **Vantage Copy Trading (`$0/mo` · Default):** [`https://quantshield-multcore.donega-link.workers.dev/`](https://quantshield-multcore.donega-link.workers.dev/)
* **MQL5 Signals (`$30/mo` · MetaQuotes Compliant, zero broker/IB links):** [`https://quantshield-multcore.donega-link.workers.dev/?src=mql5`](https://quantshield-multcore.donega-link.workers.dev/?src=mql5)

---

### Repository Contents

* [`index.html`](./index.html) — Official bilingual landing page (`EN` default / `PT-BR` toggle) with zero-flash audience routing (`Vantage Copy` vs. `?src=mql5`), interactive 5-year curves across all 8 engines, 60-month heatmap, capital growth calculator, and AI due-diligence prompt.
* [`QuantShield_MultCore_Audit_Pack.pdf`](./QuantShield_MultCore_Audit_Pack.pdf) — Complete 5-Year Quantitative Audit Pack (`8P`) formatted for independent verification in ChatGPT, Gemini, or Claude.
* [`QuantShield_MultCore_4285_Trades_Sanitized.csv`](./QuantShield_MultCore_4285_Trades_Sanitized.csv) — Open sanitized trade-by-trade dataset (`4,285` trades: `Date`, `Engine`, `Symbol`, `Result_R`, `Return_Pct`) for independent recalculation of every statistical metric.

---

### Risk Disclaimer

> Trading leveraged financial markets (CFDs, Indices, Forex, Cryptocurrencies, and Commodities) carries a high risk of loss and may not be suitable for all investors. Historical backtest simulations (MT5 Strategy Tester on Real Ticks) and past live performance do not guarantee future results. QuantShield MultCore provides automated trading signals solely for informational and copy-trading purposes and does not constitute personalized financial advice or asset management. Trade only with risk capital.

