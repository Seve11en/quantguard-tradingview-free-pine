# QuantGuard Pro v1.0 — 3-Year Real Binance 4H Ablation & Sensitivity Audit

- **Window**: `2023-12-25 16:00 -> 2026-12-25 16:00` (3 full years, ~6,576 closed 4H bars/pair)
- **Execution**: Confirmed bar close signal -> next bar open fill (zero lookahead) | 0.05% per side taker + 0.02% slippage

## ETHUSDT (3Y Buy & Hold: -31.14%, 6576 bars)

### 1. 4-Way Ablation (Full 3 Years)
| Mode | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Δn vs Base | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Unfiltered Base | **+8.04%** | 1.07 | 33.1% | **16.12%** | **148** | +0 | 0 |
| ADX-Only (>=20) | **+7.67%** | 1.09 | 32.7% | **14.47%** | **113** | -35 | 95 |
| CHOP-Only (<=55) | **+18.36%** | 1.16 | 34.3% | **14.64%** | **140** | -8 | 14 |
| Dual Both (ADX>=20 & CHOP<=55) | **+12.96%** | 1.15 | 33.9% | **12.28%** | **109** | -39 | 100 |

### 2. Entry-Level Counterfactual: Filtered Winners vs. Filtered Losers (Unpooled)
| Filter | Kept Trades (`n` / W-L / PnL) | Removed Trades (`n`) | Removed Winners (`n` / PnL) | Removed Losers (`n` / PnL) | Net Filter Value-Add |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ADX-Only | `88` (26W/62L, $-898) | `60` | `23` ($+6103) | `37` ($-4402) | **$-1702** |
| CHOP-Only | `135` (46W/89L, $+473) | `13` | `3` ($+1591) | `10` ($-1260) | **$-331** |
| Dual Both | `83` (25W/58L, $-1415) | `65` | `24` ($+7162) | `41` ($-4943) | **$-2219** |

### 3. ADX vs. CHOP Overlap on Baseline Entries (Are They Two Hats for One Signal?)
- Total baseline trades: `148` | Kept by BOTH: `83` ($-1415) | Blocked by BOTH: `8` (2W/6L, $-187) | Blocked by ADX-only: `52` (21W/31L, $+1888) | Blocked by CHOP-only: `5` (1W/4L, $+517)

### 4. 3×3 Threshold Sensitivity Grid (Return / MaxDD / PF / Exact `n`)
| ADX \ CHOP | CHOP <= 50 | CHOP <= 55 | CHOP <= 60 |
| :--- | :---: | :---: | :---: |
| **ADX >= 18** | +14.76% / DD 15.58% / PF 1.15 (`n=115`) | +13.54% / DD 15.75% / PF 1.13 (`n=120`) | +9.70% / DD 17.86% / PF 1.09 (`n=123`) |
| **ADX >= 20** | +15.29% / DD 12.41% / PF 1.18 (`n=105`) | +12.96% / DD 12.28% / PF 1.15 (`n=109`) | +8.86% / DD 14.47% / PF 1.10 (`n=112`) |
| **ADX >= 22** | +12.55% / DD 14.23% / PF 1.16 (`n=96`) | +9.11% / DD 14.10% / PF 1.11 (`n=100`) | +3.52% / DD 16.24% / PF 1.04 (`n=104`) |
- **Smallest-`n` cell**: `ADX>=22, CHOP<=50` -> `n=96`, Return `+12.55%`, Max DD `14.23%`, PF `1.16`

### 5. Year-by-Year Breakdown (Base vs Dual)
| Year | B&H | Base Ret (DD / `n`) | ADX-Only Ret (DD / `n`) | CHOP-Only Ret (DD / `n`) | Dual Ret (DD / `n`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 2024 | +51.9% | -3.08% (15.2% / `n=54`) | -0.58% (10.8% / `n=45`) | +3.71% (11.2% / `n=49`) | +2.17% (10.8% / `n=43`) |
| 2025 | -14.7% | +13.00% (7.8% / `n=44`) | +11.91% (8.5% / `n=33`) | +12.25% (7.7% / `n=44`) | +11.39% (8.5% / `n=33`) |
| 2026 | -46.8% | -0.36% (16.1% / `n=49`) | -3.22% (13.7% / `n=35`) | +2.70% (14.6% / `n=46`) | -0.74% (11.5% / `n=33`) |

### 6. CHOP-Only 1D Threshold Robustness Sweep (No ADX Lag, Full 3 Years)
| CHOP Threshold | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| CHOP <= 45 | **+21.54%** | 1.24 | 34.5% | 10.99% | `113` | 86 |
| CHOP <= 50 | **+20.16%** | 1.19 | 32.6% | 15.03% | `132` | 40 |
| CHOP <= 52 | **+25.11%** | 1.23 | 34.6% | 13.67% | `133` | 31 |
| CHOP <= 55 | **+18.36%** | 1.16 | 34.3% | 14.64% | `140` | 14 |
| CHOP <= 58 | **+9.96%** | 1.09 | 33.6% | 16.12% | `146` | 5 |
| CHOP <= 60 | **+9.96%** | 1.09 | 33.6% | 16.12% | `146` | 5 |
| CHOP <= 65 | **+8.04%** | 1.07 | 33.1% | 16.12% | `148` | 0 |

### 7. Part 1 (Aug–Dec 2026, ~1,000 bars) Parity & Exact Removed Trades
- Base: `+4.39%`, DD `10.65%`, `n=17` -> Dual: `-1.29%`, DD `6.99%`, `n=13`
- Counterfactual baseline entries blocked by Dual: `6` (`1` winners $+1288 vs `5` losers $-578)
  - `2026-08-17 16:00` LONG | PnL `$+1287.80` (`+8.72R`) | ADX `17.1` / CHOP `47.1`
  - `2026-09-11 16:00` LONG | PnL `$-154.70` (`-0.94R`) | ADX `18.4` / CHOP `36.1`
  - `2026-09-29 12:00` LONG | PnL `$-138.73` (`-0.85R`) | ADX `13.5` / CHOP `61.0`
  - `2026-11-25 08:00` SHORT | PnL `$-158.73` (`-0.97R`) | ADX `19.7` / CHOP `37.8`
  - `2026-12-03 08:00` SHORT | PnL `$-80.38` (`-0.50R`) | ADX `16.4` / CHOP `43.4`
  - `2026-12-15 00:00` SHORT | PnL `$-45.53` (`-0.29R`) | ADX `14.8` / CHOP `42.4`

## BTCUSDT (3Y Buy & Hold: +13.40%, 6576 bars)

### 1. 4-Way Ablation (Full 3 Years)
| Mode | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Δn vs Base | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Unfiltered Base | **+31.66%** | 1.30 | 38.0% | **10.34%** | **137** | +0 | 0 |
| ADX-Only (>=20) | **+20.88%** | 1.25 | 35.1% | **16.06%** | **114** | -23 | 88 |
| CHOP-Only (<=55) | **+34.58%** | 1.35 | 35.6% | **10.48%** | **132** | -5 | 15 |
| Dual Both (ADX>=20 & CHOP<=55) | **+25.37%** | 1.31 | 34.5% | **15.34%** | **110** | -27 | 97 |

### 2. Entry-Level Counterfactual: Filtered Winners vs. Filtered Losers (Unpooled)
| Filter | Kept Trades (`n` / W-L / PnL) | Removed Trades (`n`) | Removed Winners (`n` / PnL) | Removed Losers (`n` / PnL) | Net Filter Value-Add |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ADX-Only | `88` (30W/58L, $+698) | `49` | `22` ($+5873) | `27` ($-3406) | **$-2468** |
| CHOP-Only | `123` (44W/79L, $+3040) | `14` | `8` ($+1102) | `6` ($-976) | **$-126** |
| Dual Both | `82` (28W/54L, $+1221) | `55` | `24` ($+5930) | `31` ($-3985) | **$-1944** |

### 3. ADX vs. CHOP Overlap on Baseline Entries (Are They Two Hats for One Signal?)
- Total baseline trades: `137` | Kept by BOTH: `82` ($+1221) | Blocked by BOTH: `8` (6W/2L, $+650) | Blocked by ADX-only: `41` (16W/25L, $+1818) | Blocked by CHOP-only: `6` (2W/4L, $-523)

### 4. 3×3 Threshold Sensitivity Grid (Return / MaxDD / PF / Exact `n`)
| ADX \ CHOP | CHOP <= 50 | CHOP <= 55 | CHOP <= 60 |
| :--- | :---: | :---: | :---: |
| **ADX >= 18** | +17.33% / DD 18.00% / PF 1.19 (`n=116`) | +16.34% / DD 19.49% / PF 1.18 (`n=121`) | +11.81% / DD 20.17% / PF 1.12 (`n=125`) |
| **ADX >= 20** | +23.15% / DD 16.71% / PF 1.28 (`n=107`) | +25.37% / DD 15.34% / PF 1.31 (`n=110`) | +20.88% / DD 16.06% / PF 1.25 (`n=114`) |
| **ADX >= 22** | +33.28% / DD 15.32% / PF 1.46 (`n=91`) | +34.65% / DD 15.18% / PF 1.48 (`n=94`) | +33.52% / DD 14.61% / PF 1.46 (`n=95`) |
- **Smallest-`n` cell**: `ADX>=22, CHOP<=50` -> `n=91`, Return `+33.28%`, Max DD `15.32%`, PF `1.46`

### 5. Year-by-Year Breakdown (Base vs Dual)
| Year | B&H | Base Ret (DD / `n`) | ADX-Only Ret (DD / `n`) | CHOP-Only Ret (DD / `n`) | Dual Ret (DD / `n`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 2024 | +125.9% | +21.83% (9.0% / `n=44`) | +19.01% (7.4% / `n=36`) | +20.66% (7.6% / `n=42`) | +22.39% (6.7% / `n=33`) |
| 2025 | -10.3% | -0.84% (7.8% / `n=46`) | -7.13% (10.7% / `n=40`) | +1.23% (6.8% / `n=44`) | -5.90% (9.5% / `n=39`) |
| 2026 | -44.0% | +10.18% (10.3% / `n=46`) | +9.37% (11.3% / `n=38`) | +11.39% (10.4% / `n=45`) | +8.86% (11.7% / `n=38`) |

### 6. CHOP-Only 1D Threshold Robustness Sweep (No ADX Lag, Full 3 Years)
| CHOP Threshold | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| CHOP <= 45 | **+31.13%** | 1.38 | 36.7% | 13.40% | `109` | 96 |
| CHOP <= 50 | **+32.63%** | 1.33 | 35.4% | 10.93% | `127` | 35 |
| CHOP <= 52 | **+33.29%** | 1.33 | 34.9% | 10.68% | `129` | 26 |
| CHOP <= 55 | **+34.58%** | 1.35 | 35.6% | 10.48% | `132` | 15 |
| CHOP <= 58 | **+30.85%** | 1.29 | 36.8% | 10.48% | `136` | 5 |
| CHOP <= 60 | **+30.91%** | 1.29 | 37.2% | 10.34% | `137` | 2 |
| CHOP <= 65 | **+31.66%** | 1.30 | 38.0% | 10.34% | `137` | 0 |

### 7. Part 1 (Aug–Dec 2026, ~1,000 bars) Parity & Exact Removed Trades
- Base: `+12.04%`, DD `8.81%`, `n=16` -> Dual: `+14.88%`, DD `7.33%`, `n=13`
- Counterfactual baseline entries blocked by Dual: `4` (`1` winners $+391 vs `3` losers $-410)
  - `2026-08-05 20:00` LONG | PnL `$-61.80` (`-0.41R`) | ADX `17.8` / CHOP `48.4`
  - `2026-10-13 00:00` SHORT | PnL `$-176.12` (`-1.07R`) | ADX `19.2` / CHOP `45.4`
  - `2026-11-30 20:00` SHORT | PnL `$-171.81` (`-1.03R`) | ADX `19.6` / CHOP `57.1`
  - `2026-12-03 08:00` SHORT | PnL `$+391.10` (`+2.39R`) | ADX `16.9` / CHOP `38.5`

## SOLUSDT (3Y Buy & Hold: -50.48%, 6576 bars)

### 1. 4-Way Ablation (Full 3 Years)
| Mode | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Δn vs Base | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Unfiltered Base | **-3.32%** | 0.97 | 37.2% | **19.78%** | **148** | +0 | 0 |
| ADX-Only (>=20) | **-7.50%** | 0.90 | 35.8% | **19.55%** | **120** | -28 | 107 |
| CHOP-Only (<=55) | **-1.87%** | 0.98 | 37.9% | **19.57%** | **145** | -3 | 10 |
| Dual Both (ADX>=20 & CHOP<=55) | **-7.28%** | 0.91 | 35.6% | **19.23%** | **118** | -30 | 113 |

### 2. Entry-Level Counterfactual: Filtered Winners vs. Filtered Losers (Unpooled)
| Filter | Kept Trades (`n` / W-L / PnL) | Removed Trades (`n`) | Removed Winners (`n` / PnL) | Removed Losers (`n` / PnL) | Net Filter Value-Add |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ADX-Only | `83` (33W/50L, $-14) | `65` | `22` ($+4032) | `43` ($-4349) | **$+318** |
| CHOP-Only | `139` (54W/85L, $+183) | `9` | `1` ($+354) | `8` ($-868) | **$+514** |
| Dual Both | `78` (32W/46L, $+113) | `70` | `23` ($+4386) | `47` ($-4830) | **$+444** |

### 3. ADX vs. CHOP Overlap on Baseline Entries (Are They Two Hats for One Signal?)
- Total baseline trades: `148` | Kept by BOTH: `78` ($+113) | Blocked by BOTH: `4` (0W/4L, $-388) | Blocked by ADX-only: `61` (22W/39L, $+70) | Blocked by CHOP-only: `5` (1W/4L, $-127)

### 4. 3×3 Threshold Sensitivity Grid (Return / MaxDD / PF / Exact `n`)
| ADX \ CHOP | CHOP <= 50 | CHOP <= 55 | CHOP <= 60 |
| :--- | :---: | :---: | :---: |
| **ADX >= 18** | +9.69% / DD 13.37% / PF 1.13 (`n=113`) | +0.75% / DD 20.24% / PF 1.01 (`n=124`) | +0.52% / DD 20.10% / PF 1.01 (`n=126`) |
| **ADX >= 20** | -2.84% / DD 13.62% / PF 0.96 (`n=110`) | -7.28% / DD 19.23% / PF 0.91 (`n=118`) | -7.50% / DD 19.55% / PF 0.90 (`n=120`) |
| **ADX >= 22** | -5.43% / DD 13.71% / PF 0.92 (`n=101`) | -2.97% / DD 14.51% / PF 0.96 (`n=106`) | -3.52% / DD 15.77% / PF 0.95 (`n=108`) |
- **Smallest-`n` cell**: `ADX>=22, CHOP<=50` -> `n=101`, Return `-5.43%`, Max DD `13.71%`, PF `0.92`

### 5. Year-by-Year Breakdown (Base vs Dual)
| Year | B&H | Base Ret (DD / `n`) | ADX-Only Ret (DD / `n`) | CHOP-Only Ret (DD / `n`) | Dual Ret (DD / `n`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 2024 | +61.0% | -1.76% (10.2% / `n=49`) | -0.06% (7.8% / `n=37`) | -1.14% (10.1% / `n=48`) | -0.98% (8.3% / `n=37`) |
| 2025 | -37.6% | +8.21% (7.1% / `n=49`) | -1.65% (7.4% / `n=42`) | +8.33% (7.3% / `n=48`) | -0.33% (6.8% / `n=41`) |
| 2026 | -50.7% | -9.99% (17.7% / `n=50`) | -5.89% (16.7% / `n=41`) | -7.40% (17.0% / `n=48`) | -6.06% (16.8% / `n=40`) |

### 6. CHOP-Only 1D Threshold Robustness Sweep (No ADX Lag, Full 3 Years)
| CHOP Threshold | Net Return | PF | Win Rate | Max DD | Closed Trades `n` | Raw Blocked Bars |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| CHOP <= 45 | **+3.25%** | 1.04 | 37.6% | 14.07% | `109` | 122 |
| CHOP <= 50 | **+3.11%** | 1.04 | 39.2% | 14.65% | `130` | 57 |
| CHOP <= 52 | **+1.10%** | 1.01 | 38.0% | 16.50% | `137` | 34 |
| CHOP <= 55 | **-1.87%** | 0.98 | 37.9% | 19.57% | `145` | 10 |
| CHOP <= 58 | **-4.79%** | 0.95 | 37.2% | 20.51% | `148` | 5 |
| CHOP <= 60 | **-3.32%** | 0.97 | 37.2% | 19.78% | `148` | 0 |
| CHOP <= 65 | **-3.32%** | 0.97 | 37.2% | 19.78% | `148` | 0 |

### 7. Part 1 (Aug–Dec 2026, ~1,000 bars) Parity & Exact Removed Trades
- Base: `+3.19%`, DD `8.12%`, `n=19` -> Dual: `+5.73%`, DD `7.72%`, `n=14`
- Counterfactual baseline entries blocked by Dual: `7` (`1` winners $+15 vs `6` losers $-555)
  - `2026-08-08 12:00` LONG | PnL `$-21.80` (`-0.14R`) | ADX `15.6` / CHOP `46.9`
  - `2026-08-17 00:00` SHORT | PnL `$-158.94` (`-1.06R`) | ADX `25.1` / CHOP `55.6`
  - `2026-09-15 20:00` SHORT | PnL `$-122.16` (`-0.77R`) | ADX `15.8` / CHOP `42.8`
  - `2026-10-24 00:00` SHORT | PnL `$-41.07` (`-0.27R`) | ADX `14.2` / CHOP `41.2`
  - `2026-10-30 00:00` SHORT | PnL `$+15.08` (`+0.10R`) | ADX `17.9` / CHOP `44.2`
  - `2026-11-25 08:00` SHORT | PnL `$-147.58` (`-0.94R`) | ADX `19.7` / CHOP `37.7`
  - `2026-12-03 08:00` SHORT | PnL `$-63.91` (`-0.41R`) | ADX `14.5` / CHOP `39.6`

---

## Community Follow-Up Addendum (v1.1.1): Live-Only Freed-Slot Entries & Year-by-Year Split

Added per Dev.to community peer review to explicitly quantify (a) path-dependent **live-only entries** caught when a skipped baseline trade frees up the single position slot, and (b) **independent rolling-year performance** across `CHOP <= 50 / 52 / 55` vs `ADX >= 20` and `Base`.

### A. Live-Only Entries Decomposition (Full 3-Year Sample, Matched on Exact `(sig_bar, side)`)

| Pair | Filter | Shared Trades (Base → Live) | Base-Only Removed | **Live-Only Entries (n, W/L, Net PnL, Sum R)** |
| :--- | :--- | :--- | :--- | :--- |
| **ETHUSDT** | `CHOP <= 55` | 135 (`+$472.78` → `+$500.64`) | 13 (`+$330.82`) | **5 trades (2W/3L, 40.0% WR), `+$1,335.47` (`+8.55R`)** |
| **BTCUSDT** | `CHOP <= 55` | 123 (`+$3,039.50` → `+$3,059.12`) | 14 (`+$126.16`) | **9 trades (3W/6L, 33.3% WR), `+$398.98` (`+2.91R`)** |
| **SOLUSDT** | `CHOP <= 55` | 139 (`+$182.65` → `+$187.83`) | 9 (`-$514.22`) | **6 trades (1W/5L, 16.7% WR), `-$374.43` (`-2.07R`)** |
| **ETHUSDT** | `CHOP <= 52` | 122 (`+$1,225.21` → `+$1,331.52`) | 26 (`-$421.61`) | **11 trades (4W/7L, 36.4% WR), `+$1,179.16` (`+7.64R`)** |
| **BTCUSDT** | `CHOP <= 52` | 114 (`+$3,391.05` → `+$3,427.57`) | 23 (`-$225.39`) | **15 trades (4W/11L, 26.7% WR), `-$99.06` (`+0.30R`)** |
| **SOLUSDT** | `CHOP <= 52` | 122 (`+$158.50` → `+$159.60`) | 26 (`-$490.07`) | **15 trades (5W/10L, 33.3% WR), `-$49.48` (`+0.08R`)** |

- **Concentration Caveat (ETH)**: Under `CHOP <= 55`, ETH's live reversal (`+$1,032.51` net delta vs `-$330.82` static counterfactual) is heavily driven by **2 of the 5 live-only entries**: `2025-07-09 LONG` (`+$1,076` / `+6.77R`) and `2024-08-01 SHORT` (`+$514` / `+3.26R`), while the other 3 live-only entries lost `-$254` combined.
- **Tighter Preset (`CHOP <= 52`)**: Static removed-trade PnL becomes negative on all 3 pairs (`ETH -$421.61`, `BTC -$225.39`, `SOL -$490.07`), while live-only catches are near breakeven in R on BTC (`+0.30R`) and SOL (`+0.08R`); ETH still receives most of its extra live upside from those same two runners.

### B. Independent Year-by-Year Split (Fresh `$10,000` Reset Each Rolling Year)

| Pair & Rolling Year (B&H) | Base | ADX >= 20 | CHOP <= 50 | CHOP <= 52 | CHOP <= 55 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ETH Y1** (`2023.12–2024.12`, `+51.9%`) | -3.08% (DD 15.2%, `n=54`) | -0.58% (DD 10.8%, `n=45`) | +5.41% (DD 12.1%, `n=46`) | **+7.33%** (DD 10.9%, `n=46`) | +3.71% (DD 11.2%, `n=49`) |
| **ETH Y2** (`2024.12–2025.12`, `-14.7%`) | **+13.00%** (DD 7.8%, `n=44`) | +11.91% (DD 8.5%, `n=33`) | +11.50% (DD 8.8%, `n=42`) | +12.22% (DD 8.8%, `n=42`) | +12.25% (DD 7.7%, `n=44`) |
| **ETH Y3** (`2025.12–2026.12`, `-46.8%`) | -0.36% (DD 16.1%, `n=49`) | -3.22% (DD 13.7%, `n=35`) | +2.24% (DD 15.0%, `n=44`) | **+3.88%** (DD 13.7%, `n=45`) | +2.70% (DD 14.6%, `n=46`) |
| **BTC Y1** (`2023.12–2024.12`, `+125.9%`) | +21.83% (DD 9.0%, `n=44`) | +19.01% (DD 7.4%, `n=36`) | +18.80% (DD 7.9%, `n=41`) | **+22.07%** (DD 7.6%, `n=41`) | +20.66% (DD 7.6%, `n=42`) |
| **BTC Y2** (`2024.12–2025.12`, `-10.3%`) | -0.84% (DD 7.8%, `n=46`) | -7.13% (DD 10.7%, `n=40`) | +0.80% (DD 7.6%, `n=43`) | -0.45% (DD 7.3%, `n=44`) | **+1.23%** (DD 6.8%, `n=44`) |
| **BTC Y3** (`2025.12–2026.12`, `-44.0%`) | +10.18% (DD 10.3%, `n=46`) | +9.37% (DD 11.3%, `n=38`) | +10.74% (DD 10.9%, `n=43`) | +9.68% (DD 10.7%, `n=44`) | **+11.39%** (DD 10.4%, `n=45`) |
| **SOL Y1** (`2023.12–2024.12`, `+61.0%`) | -1.76% (DD 10.2%, `n=49`) | -0.06% (DD 7.8%, `n=37`) | -1.40% (DD 8.5%, `n=45`) | **-1.13%** (DD 8.5%, `n=46`) | -1.14% (DD 10.1%, `n=48`) |
| **SOL Y2** (`2024.12–2025.12`, `-37.6%`) | +8.21% (DD 7.1%, `n=49`) | -1.65% (DD 7.4%, `n=42`) | +6.25% (DD 8.8%, `n=45`) | +7.49% (DD 6.8%, `n=47`) | **+8.33%** (DD 7.3%, `n=48`) |
| **SOL Y3** (`2025.12–2026.12`, `-50.7%`) | -9.99% (DD 17.7%, `n=50`) | -5.89% (DD 16.7%, `n=41`) | **-1.58%** (DD 10.8%, `n=40`) | -4.87% (DD 14.8%, `n=44`) | -7.40% (DD 17.0%, `n=48`) |

- **Pair-Years Beating Base**: `CHOP <= 55` **7 / 9** · `CHOP <= 52` **6 / 9** · `CHOP <= 50` **6 / 9** · `ADX >= 20` **3 / 9**.
- **Default Decision (v1.1.1)**: Reverted `QuantGuard_Lite_Free_v6.pine` default `chopMax` back to the unbiased prior **`55.0`** (avoiding in-sample selection of `52.0` from pooled ETH totals), while keeping `50.0–52.0` documented as the tighter range-cut preset. On SOL, the filter plateau acts primarily as drawdown/damage control (PF `0.98–1.04`) rather than standalone alpha.
