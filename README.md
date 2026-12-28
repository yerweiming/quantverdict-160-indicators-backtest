# QuantVerdict Lab — 160 Trading Indicators Tested Across 22 Years of S&P 500 & Nasdaq (2005–2026)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@QuantVerdictLab-red?logo=youtube)](https://www.youtube.com/@QuantVerdictLab)
[![Free Starter Pack](https://img.shields.io/badge/Free_Pack-20_Pine_Script_v6-brightgreen)](https://weiming75.gumroad.com/l/quantverdict-free-starter)
[![Full 160 Vault](https://img.shields.io/badge/Master_Vault-160_Scripts_%2B_Python_Engine-blue)](https://www.creem.io/product/prod_28ArX449D4lE9zq8UnWZCD)

> **Zero cherry-picked screenshots. Zero look-ahead bias. 22 continuous years of daily S&P 500 & Nasdaq data.**

This repository publishes the complete **160-Indicator 22-Year Audit Leaderboard** (`leaderboard_160_indicators_22yr.csv`) and **20 FREE, reproducible TradingView Pine Script v6 strategies** (`pine_scripts_free_20/`, covering Episodes 1–5) from the YouTube quantitative research series **1,000 Indicators Tested** ([Watch Episode 1 on YouTube](https://youtu.be/trs4G_OVmao)).

---

## Audit Protocol (100% Reproducible)

| Parameter | Specification |
|---|---|
| **Markets** | S&P 500 (`.INX`) & Nasdaq Composite (`.IXIC`) Daily OHLCV |
| **Test Window** | **Jan 3, 2005 – Dec 24, 2026** (22 full years, full 2004 indicator warmup) |
| **Regimes Covered** | 2008 Global Financial Crisis, 2020 COVID Flash Crash, 2022 Rate-Hike Bear Market, 2023–2026 AI Bull Run |
| **Execution** | Signal calculated strictly at Day `T` close → filled at Day `T+1` open (**zero look-ahead bias**) |
| **Friction** | `0.05%` per side (`0.10%` round-trip slippage + commissions) |
| **Idle Cash** | `0%` conservatively assumed (isolating pure indicator alpha from Treasury interest) |
| **Buy & Hold Benchmarks** | **S&P 500:** `8.64% CAGR` (`-56.8%` Max DD, `0.53` Sharpe, `$10k → $61,315`)<br>**Nasdaq:** `11.85% CAGR` (`-55.6%` Max DD, `0.63` Sharpe, `$10k → $115,286`) |

---

## Shocking Findings Across 160 Audited Indicators

- **87 / 160 strategies (`54.4%`)** finished as `CERTIFIED TRAP` (destroying capital or trailing Buy & Hold dramatically).
- **Only 4 / 160 strategies (`2.5%`)** beat Buy & Hold CAGR on **BOTH** the S&P 500 and Nasdaq after friction — and all four use **volatility regime gating or macro trend + mean-reversion hybrids**.
- **High win-rate oscillators are a tail-risk trap:** Classic `RSI(14) 30/70` won **`90.9%`** of its S&P 500 trades (20/22) yet still suffered a **`-52.6%`** max drawdown and trailed Buy & Hold by nearly `$30,000`.
- **Real `-1x` Short-Selling (`EP22`, Tests `#085–#088`):** `0 / 4` survived.

---

## Global Top 10 (of 160 Audited)

| Rank | Test # | Episode | Indicator / Strategy | Verdict | Score | S&P CAGR | S&P MaxDD | S&P Sharpe | NDQ CAGR | NDQ MaxDD | NDQ Sharpe |
|---:|---:|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| **1** | `#156` | EP39 | **200-SMA Core + IBS Dip Booster** | `ELITE EDGE` | **91.4** | **9.38%** | -20.83% | 0.665 | **13.68%** | -25.89% | 0.815 |
| **2** | `#159` | EP40 | **Adaptive Crisis Shield (Vol \| 10M)** | `ELITE EDGE` | **84.4** | **9.23%** | -30.28% | 0.695 | **12.16%** | -30.12% | 0.748 |
| **3** | `#154` | EP39 | **Ulcer Shield OR 12M Momentum** | `ELITE EDGE` | **82.6** | **8.92%** | -29.18% | 0.652 | **12.28%** | -29.24% | 0.741 |
| **4** | `#146` | EP37 | **Volatility Ratio (10D/60D <1.35)** | `ELITE EDGE` | **80.2** | **9.64%** | -39.10% | 0.670 | **12.48%** | -39.04% | 0.730 |
| **5** | `#069` | EP18 | Realized Volatility Gate (<25%) | `ELITE EDGE` | **79.7** | 8.58% | -32.59% | 0.674 | 10.50% | -27.28% | 0.739 |
| **6** | `#070` | EP18 | Ulcer Index Crash Shield | `ELITE EDGE` | **78.4** | 8.16% | -31.98% | 0.657 | 10.89% | -32.34% | 0.755 |
| **7** | `#153` | EP39 | Vol Gate (<25%) OR 200-SMA | `ELITE EDGE` | **77.8** | 7.59% | -31.81% | 0.599 | 11.91% | -32.16% | 0.786 |
| **8** | `#100` | EP25 | Triple Regime Fortress (#100 Boss) | `ELITE EDGE` | **77.3** | 7.56% | -30.32% | 0.634 | 10.73% | -29.94% | 0.765 |
| **9** | `#082` | EP21 | Realized Vol Gate (<30%) | `ELITE EDGE` | **76.7** | 7.72% | -32.35% | 0.577 | 11.94% | -29.65% | 0.760 |
| **10** | `#160` | EP40 | QuantVerdict 4-Pillar Grand Boss | `ELITE EDGE` | **75.6** | 7.63% | -27.95% | 0.608 | 10.91% | -31.94% | 0.732 |

*(Full 160-row CSV included in [`leaderboard_160_indicators_22yr.csv`](./leaderboard_160_indicators_22yr.csv).)*

---

## Notable Certified Traps (Worst Performers)

| Test # | Episode | Indicator | S&P CAGR | S&P MaxDD | S&P Trades | NDQ CAGR | Score |
|---:|---|---|---:|---:|---:|---:|---:|
| `#141` | EP36 | **Weekly Pivot Point Trend** *(Worst Overall)* | **-3.29%** | -62.62% | 564 | 1.55% | **5.0** |
| `#055` | EP14 | **Klinger Volume Oscillator (KVO)** | **-3.32%** | -59.77% | 573 | 0.96% | **5.0** |
| `#108` | EP27 | **3-Bar Swing High Breakout** | **-2.84%** | -58.99% | 339 | -2.64% | **5.0** |
| `#057` | EP15 | **Heikin-Ashi Trend (2-Bar)** | **-2.70%** | -57.10% | 546 | -0.10% | **5.0** |
| `#009` | EP03 | **Classic MACD (12,26,9)** | **2.70%** | -23.84% | 237 | 3.53% | **28.9** |

---

## What's Included Free in This Repo (`pine_scripts_free_20/`)

All 20 TradingView Pine Script v6 strategies from **Episodes 1–5** (Moving Averages, RSI/Oscillators, MACD/Momentum, Supertrend/Breakouts, Ichimoku/SAR/OBV/MFI) are open-sourced right here under the MIT License — paste any `.pine` file directly into TradingView's Pine Editor (`1D` chart on `SPY` or `QQQ` / `SPX` / `IXIC`) to verify every single trade yourself.

---

## Want All 160 Pine Script v6 Strategies + Full Python Backtest Engine?

- **Watch the Full Series on YouTube (40 Episodes, 2×/Week Wed & Sun):**  
  👉 [QuantVerdict Lab (`@QuantVerdictLab`)](https://www.youtube.com/@QuantVerdictLab) · [Episode 1: 4 Famous Moving Averages Tested](https://youtu.be/trs4G_OVmao)
- **Download the Free 20-Indicator ZIP Starter Pack (`$0+`):**  
  👉 [Gumroad Free Starter Pack](https://weiming75.gumroad.com/l/quantverdict-free-starter)
- **Get the Complete 160-Indicator Master Vault (`$19` — All 160 Pine Script v6 + Full 22-Year Python Backtest Engine + Daily S&P 500 & Nasdaq OHLCV CSVs):**  
  👉 [Creem Instant Checkout ($19)](https://www.creem.io/product/prod_28ArX449D4lE9zq8UnWZCD)  
  👉 [Gumroad Mirror ($19)](https://weiming75.gumroad.com/l/quantverdict-80-vault)

---

*Disclaimer: Educational and quantitative research purposes only — not financial or investment advice. Historical backtested results do not guarantee future performance.*
