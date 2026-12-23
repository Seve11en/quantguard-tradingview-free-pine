# 🛡️ QuantGuard — Non-Repainting Crypto Regime Filter & Risk HUD (TradingView Pine Script v6)

[![Pine Script v6](https://img.shields.io/badge/TradingView-Pine%20Script%20v6-2962FF?style=flat-square)](https://www.tradingview.com)
[![Non-Repainting](https://img.shields.io/badge/Non--Repainting-100%25%20Verified-10b981?style=flat-square)](#-why-most-crypto-indicators-fail)
[![USDT Auto-Delivery](https://img.shields.io/badge/QuantGuard%20PRO-$29%20USDT%20Instant-26A17B?style=flat-square)](#-upgrade-to-quantguard-pro-v10)

> **Stop getting chopped up in sideways crypto markets.**  
> This repository includes **QuantGuard LITE (Free MIT Pine Script v6)** — a dual-layer **ADX + Choppiness Index** regime filter & EMA trend cloud that works on **FREE TradingView accounts**.

---

## 📊 Real Binance 4H Backtest Audit (Fees & Slippage Included, Zero Repainting)

Every test below uses **1,000 real Binance 4H candles** (Aug 2026 – Dec 2026, a brutal bear/chop market), strict **next-bar open fills (`process_orders_on_close=false`)**, **0.05% per-side taker fees + 0.02% slippage**, and **identical universal parameters** (no per-coin curve-fitting):

| Pair (4H) | Buy & Hold | QuantGuard PRO (Chop Shield ON) | Profit Factor | Max Drawdown | Chop Whipsaws Blocked |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **BTCUSDT** | `-26.43%` | **`+14.88%`** *(vs +12.06% OFF)* | **`2.43`** | **`5.47%`** *(cut from 6.97%)* | **5 filtered** |
| **SOLUSDT** | `-20.95%` | **`+5.74%`** *(vs +3.20% OFF)* | **`1.75`** | **`4.65%`** *(cut from 4.93%)* | **12 filtered** |
| **ETHUSDT** | `-18.69%` | **`-1.27%`** *(+17.4% vs B&H)* | `0.88` | **`5.51%`** *(cut from 7.24%)* | **8 filtered** |

*(Also tested with the built-in **Supertrend Regime Flip** engine on BTCUSDT 4H: **+14.87% Net Return**, **Profit Factor 2.44**, **Max Drawdown slashed from 9.45% down to 3.03%** with 10 choppy signals blocked.)*

---

## 🔥 Upgrade to QuantGuard PRO v1.0 (Unlocked Source Code — One-Time $29 USDT)

No monthly subscriptions. No waiting for invite-only manual approvals. Own the complete **unlocked Pine Script v6 source code** forever and paste it straight into any free TradingView account:

| Feature | 🆓 QuantGuard LITE (Free) | 🛡️ QuantGuard PRO ($29 USDT) |
| :--- | :---: | :---: |
| Dual Chop Shield (`ADX` + `Choppiness Index`) & EMA Cloud | ✅ | ✅ |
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
- 🇪🇸 **Demo en Español (TradingView + Bot n8n Telegram)**: https://youtu.be/VCoO43c09nU
- 🇷🇺 **Видеоурок на русском (TradingView + Бот n8n Telegram)**: https://youtu.be/lMf20dMCa8I

---

## 📣 Free Templates & Updates (Telegram)
- 🇷🇺 **Новые бесплатные шаблоны n8n, Ollama и TradingView (Telegram)**: https://t.me/n8n_autoflow_ru

---

## ⚡ Quick Start (Free Lite Script — 60 Seconds)
1. Open `QuantGuard_Lite_Free_v6.pine` in this repo and copy the code.
2. Open [TradingView](https://www.tradingview.com/) -> **Pine Editor** -> paste -> **Add to chart**.
3. Switch to `BTCUSDT` or `SOLUSDT` on `4H` or `1H` — gray shaded zones indicate **CHOP SHIELD ACTIVE** (sideways whipsaw danger).

---

## ⚠️ Disclaimer
QuantGuard LITE and QuantGuard PRO are quantitative analysis, backtesting, and risk-management tools for educational and research purposes only. Nothing in this repository constitutes financial or investment advice. Past performance does not guarantee future results.
