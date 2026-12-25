# 🛡️ QuantGuard — Non-Repainting Crypto Regime Filter & Risk HUD (TradingView Pine Script v6)

[![Pine Script v6](https://img.shields.io/badge/TradingView-Pine%20Script%20v6-2962FF?style=flat-square)](https://www.tradingview.com)
[![Non-Repainting](https://img.shields.io/badge/Non--Repainting-100%25%20Verified-10b981?style=flat-square)](#-3-year-binance-4h-ablation-audit-19728-candles)
[![v1.1 Ablation Upgrade](https://img.shields.io/badge/Release-v1.1%20CHOP--Only%20Mode-38bdf8?style=flat-square)](#-whats-new-in-v11)
[![USDT Auto-Delivery](https://img.shields.io/badge/QuantGuard%20PRO-$29%20USDT%20Instant-26A17B?style=flat-square)](#-upgrade-to-quantguard-pro-v10)

> **Stop getting chopped up in sideways crypto markets — backed by an open 3-year (19,728-bar) ablation audit.**  
> This repository includes **QuantGuard LITE v1.1 (Free MIT Pine Script v6)** — a non-repainting **Choppiness Index + ADX** regime filter & EMA trend cloud that works on **FREE TradingView accounts**.

---

## 🆕 What's New in v1.1 (From Community Peer Review!)

After community reviewers challenged our initial 1,000-bar test to run a **full multi-year ablation (`ADX-Only` vs `CHOP-Only` vs `Dual`)**, we tested **19,728 real Binance Spot 4H candles (Dec 2023 – Dec 2026)** across `ETHUSDT`, `BTCUSDT`, and `SOLUSDT` with identical universal parameters:

- **Key Discovery**: On a 20-bar Donchian breakout engine over 3 full years, **`ADX(14) >= 20` actually hurt return on all 3 pairs** because Wilder's double-RMA smoothing lags early breakout ignition (blocking fresh `+8.7R` trend starts while ADX is still `< 20`).
- **What Survived**: **`CHOP-Only` (`<= 50–55`)** beat Unfiltered Base, ADX-Only, and Dual Both on **Net Return and Profit Factor across ALL 3 PAIRS** over 3 years (`127–145` closed trades per pair), because Choppiness Index measures instantaneous range expansion with zero recursive lag.
- **v1.1 / v1.1.1 Code Upgrade**: `QuantGuard_Lite_Free_v6.pine` now includes a **`Regime Filter Mode`** dropdown (`CHOP-Only (Breakout)` [default], `Dual (ADX + CHOP)`, or `ADX-Only`) plus a `confirmOnClose` toggle (`true` by default) that strictly latches background shading on confirmed bar close. Per follow-up community peer review, the default `Max Choppiness Index` stays at the unbiased prior **`55.0`** (beats unfiltered baseline in **7/9** independent rolling pair-years vs **6/9** for `52.0` and **3/9** for `ADX >= 20`), with `50.0–52.0` documented as a tighter range-cut preset.

---

## 📊 3-Year Binance 4H Ablation Audit (19,728 Candles)

Every test uses **6,576 closed Binance Spot 4H candles per pair** (`2023-12-25` to `2026-12-25`, zero gaps), strict **next-bar open fills (`process_orders_on_close=false`)**, **0.05% per-side taker fee + 0.02% slippage**, and **identical universal parameters**:

| Pair (3Y 4H) | Buy & Hold | Unfiltered Base (`n`) | ADX-Only `>=20` (`n`) | **CHOP-Only `<=55`** (`n`) | **CHOP-Only `<=52`** (`n`) | Dual `ADX>=20 & CHOP<=55` (`n`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ETHUSDT** | `-31.14%` | `+8.04%` · DD `16.1%` (`148`) | `+7.67%` · DD `14.5%` (`113`) | **`+18.36%`** · DD `14.6%` (`140`) | **`+25.11%`** · DD **`13.7%`** (`133`) | `+12.96%` · DD **`12.3%`** (`109`) |
| **BTCUSDT** | `+13.40%` | `+31.66%` · DD `10.3%` (`137`) | `+20.88%` · DD `16.1%` (`114`) | **`+34.58%`** · DD `10.5%` (`132`) | **`+33.29%`** · DD `10.7%` (`129`) | `+25.37%` · DD `15.3%` (`110`) |
| **SOLUSDT** | `-50.48%` | `-3.32%` · DD `19.8%` (`148`) | `-7.50%` · DD `19.6%` (`120`) | **`-1.87%`** · DD `19.6%` (`145`) | **`+1.10%`** · DD **`16.5%`** (`137`) | `-7.28%` · DD `19.2%` (`118`) |

- **Robustness & Concentration Audit (v1.1.1 Addendum)**: `CHOP-Only <= 50` also outperformed Unfiltered Base on all 3 pairs (`ETH +20.16%`, `BTC +32.63%`, `SOL +3.11%` with Max DD cut to `14.65%`), confirming a genuine neighboring-cell plateau across `50–55`. Year-by-year rolling splits (independent `$10k` resets) show the unbiased prior `CHOP <= 55` beats baseline in **7/9** pair-years (vs `6/9` for `52` and `3/9` for `ADX >= 20`). Full **Live-Only Freed-Slot Entry** decomposition (including ETH concentration caveats) and **3×3 Sensitivity Grids** are published in [audit/ablation_3y_report.md](audit/ablation_3y_report.md).

![3-Year Binance 4H Ablation](audit/chart_01_ablation_3y.png)

---

## 🔥 Upgrade to QuantGuard PRO v1.0 (Unlocked Source Code — One-Time $29 USDT)

No monthly subscriptions. No waiting for invite-only manual approvals. Own the complete **unlocked Pine Script v6 source code** forever and paste it straight into any free TradingView account:

| Feature | 🆓 QuantGuard LITE (Free) | 🛡️ QuantGuard PRO ($29 USDT) |
| :--- | :---: | :---: |
| Non-Repainting Chop Shield (`CHOP-Only` / `Dual` / `ADX-Only`) & EMA Cloud | ✅ | ✅ |
| **100% Non-Repainting Confirmed Signals** (`Donchian Breakout` + `Supertrend Regime Flip`) | ❌ | ✅ |
| **Dynamic ATR Stop-Loss + Partial 40% TP1 + Breakeven + Chandelier Trailing Stop** | ❌ | ✅ |
| **Live Quant Position Sizing HUD** (Auto-calculates exact coin Qty, Risk $, Effective Leverage) | ❌ | ✅ |
| **Matching Pine v6 Strategy Backtester** (0.05% taker fee + slippage + live stats table) | ❌ | ✅ |
| **Dynamic JSON Webhook Alerts + Free n8n → Telegram Signal Bot Workflow** | ❌ | ✅ |

### 👉 Instant 24/7 Automated Delivery (Pay Directly with USDT-TRC20)
- 🇬🇧 **Get QuantGuard PRO v1.0 ($29 USDT — Unlocked Source Pack)**: https://leadradar-store.onrender.com/?product=quantguard-pro&lang=en
- 🇪🇸 **Español**: https://leadradar-store.onrender.com/?product=quantguard-pro&lang=es
- 🇷🇺 **Русский**: https://leadradar-store.onrender.com/?product=quantguard-pro&lang=ru

---

## 🎥 Full Live Backtest Video Demos (YouTube)
- 🇬🇧 **English Walkthrough (QuantGuard Lab)**: https://youtu.be/tZZ1beESIFQ · [Shorts #1](https://youtube.com/shorts/8xcwRvYr3aM) · [3Y Ablation Shorts](https://youtube.com/shorts/0rTcKb_NHZs)
- 🇪🇸 **Demo en Español (TradingView + Bot n8n Telegram)**: https://youtu.be/VCoO43c09nU · [3Y Ablation Shorts](https://youtube.com/shorts/I4IP-soVsgs)
- 🇷🇺 **Видеоурок на русском (TradingView + Бот n8n Telegram)**: https://youtu.be/lMf20dMCa8I · [3Y Ablation Shorts](https://youtube.com/shorts/PPcGOj5kARc)

---

## 📣 Free Templates & Updates (Telegram)
- 🇷🇺 **Новые бесплатные шаблоны n8n, Ollama и TradingView (Telegram)**: https://t.me/n8n_autoflow_ru

---

## ⚡ Quick Start (Free Lite Script — 60 Seconds)
1. Open `QuantGuard_Lite_Free_v6.pine` in this repo and copy the code.
2. Open [TradingView](https://www.tradingview.com/) -> **Pine Editor** -> paste -> **Add to chart**.
3. Switch to `ETHUSDT`, `BTCUSDT`, or `SOLUSDT` on `4H` or `1H` — gray shaded zones indicate **CHOP SHIELD ACTIVE** (sideways whipsaw danger). Keep `confirmOnClose = true` to strictly latch background shading on bar close.

---

## ⚠️ Disclaimer
QuantGuard LITE and QuantGuard PRO are quantitative analysis, backtesting, and risk-management tools for educational and research purposes only. Nothing in this repository constitutes financial or investment advice. Past performance does not guarantee future results.
