# ![trophy](https://api.iconify.design/lucide/trophy.svg?color=%23EAB308&height=30) Mayor X Xtreme Protocol

**A precision-engineered XAUUSD hyper-scalper for MetaTrader 5 — M1 execution, built-in recovery logic, zero-spread broker ready.**

![Platform](https://img.shields.io/badge/Platform-MetaTrader%205-blue)
![Language](https://img.shields.io/badge/Language-MQL5-orange)
![Version](https://img.shields.io/badge/Version-1.0-green)
![License](https://img.shields.io/badge/License-Free%20Personal%20Use-brightgreen)
![Instrument](https://img.shields.io/badge/Instrument-XAUUSD-yellow)
![Timeframe](https://img.shields.io/badge/Timeframe-M1-red)

![target](https://api.iconify.design/lucide/target.svg?color=%23EAB308&height=16) Follow updates and get more free bots: [github.com/amkabin](https://github.com/amkabin)

---

## ![list](https://api.iconify.design/lucide/list.svg?color=%23EAB308&height=20) Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Key Features](#key-features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Default Preset — Gold M1 Safe Set](#default-preset--gold-m1-safe-set)
- [Strategy Tester Optimization Ranges](#strategy-tester-optimization-ranges)
- [Backtest Results](#backtest-results)
- [Recommended Usage Tips](#recommended-usage-tips)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Risk Disclaimer](#risk-disclaimer)
- [License](#license)
- [Support & Community](#support--community)
- [Credits](#credits)

---

## ![book-open](https://api.iconify.design/lucide/book-open.svg?color=%23EAB308&height=20) Overview

**Mayor X Xtreme Protocol** is a high-frequency scalping Expert Advisor (EA) built exclusively for **XAUUSD (Gold)** on the **M1 timeframe**. It combines rapid trade turnover with an intelligent recovery mechanism to manage adverse price movements, while enforcing strict controls on spread, stop-loss, and lot sizing.

| | |
|---|---|
| ![medal](https://api.iconify.design/lucide/medal.svg?color=%23EAB308&height=16) **Instrument** | XAUUSD (Gold) only |
| ![timer](https://api.iconify.design/lucide/timer.svg?color=%23EAB308&height=16) **Timeframe** | M1 |
| ![crosshair](https://api.iconify.design/lucide/crosshair.svg?color=%23EAB308&height=16) **Style** | Micro-scalping with recovery |
| ![wallet](https://api.iconify.design/lucide/wallet.svg?color=%23EAB308&height=16) **Minimum deposit** | $50 USD |
| ![landmark](https://api.iconify.design/lucide/landmark.svg?color=%23EAB308&height=16) **Broker type** | Zero-spread / raw-spread, hedging |
| ![gift](https://api.iconify.design/lucide/gift.svg?color=%23EAB308&height=16) **Price** | 100% free for personal use |

![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Gold optimized &nbsp;•&nbsp; ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Scalping + recovery &nbsp;•&nbsp; ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Zero-spread broker ready &nbsp;•&nbsp; ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Low minimum deposit &nbsp;•&nbsp; ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) 100% free

---

## ![microscope](https://api.iconify.design/lucide/microscope.svg?color=%23EAB308&height=20) How It Works

The EA runs a simple loop, on every tick and on a fixed refresh timer:

1. **Check conditions** — confirms the spread is below `MaxSpreadPoints` and that price has moved at least `Gap_USD` away from the last entry.
2. **Enter** — opens a position with `Lots`, a tight `StopLoss_USD` stop, and a `FlashTP_USD` take-profit sized to capture micro-movements.
3. **Recover** — if the trade goes against the position, the recovery engine re-evaluates every `RefreshSeconds` seconds and re-enters at defined `Gap_USD` intervals, spacing entries so exposure builds gradually instead of all at once.
4. **Turn over** — the $1-style take-profit closes trades fast, keeping holding time short and freeing margin for the next setup.

> ![triangle-alert](https://api.iconify.design/lucide/triangle-alert.svg?color=%23EAB308&height=18) The recovery engine is what makes this EA profitable in ranging markets — and what makes it risky in strong trends. Understand it before increasing lot size.

---

## ![zap](https://api.iconify.design/lucide/zap.svg?color=%23EAB308&height=20) Key Features

- ![target](https://api.iconify.design/lucide/target.svg?color=%23EAB308&height=16) **Flash Take-Profit System** — captures micro-movements with a $1 default TP for rapid turnover
- ![shield-check](https://api.iconify.design/lucide/shield-check.svg?color=%23EAB308&height=16) **Tight Safety Stop-Loss** — $6 default SL keeps risk contained per trade
- ![refresh-cw](https://api.iconify.design/lucide/refresh-cw.svg?color=%23EAB308&height=16) **Aggressive Recovery Engine** — re-entry logic refreshes every 5 seconds to manage drawdown
- ![ruler](https://api.iconify.design/lucide/ruler.svg?color=%23EAB308&height=16) **Dynamic Gap Filter** — $15 spacing between entries prevents overexposure
- ![traffic-cone](https://api.iconify.design/lucide/traffic-cone.svg?color=%23EAB308&height=16) **Spread Protection** — blocks trades when spread exceeds the threshold (default 3000 points / $0.30)
- ![hash](https://api.iconify.design/lucide/hash.svg?color=%23EAB308&height=16) **Magic Number Isolation** — runs safely alongside other EAs (`880022`)
- ![sliders-horizontal](https://api.iconify.design/lucide/sliders-horizontal.svg?color=%23EAB308&height=16) **Fully Optimizable** — all key inputs exposed for the MT5 Strategy Tester

---

## ![monitor](https://api.iconify.design/lucide/monitor.svg?color=%23EAB308&height=20) Requirements

| Requirement | Recommendation |
|---|---|
| **Platform** | MetaTrader 5 (latest build) |
| **Instrument** | **XAUUSD (Gold) ONLY** |
| **Timeframe** | **M1** |
| **Broker type** | **Zero-spread / raw-spread** (required) |
| **Minimum deposit** | **$50 USD** |
| **Leverage** | **1:400 or higher** |
| **Account type** | Hedging |
| **VPS** | Recommended for 24/5 operation |
| **MT5 settings** | `Enable Algo Trading` ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) |

![triangle-alert](https://api.iconify.design/lucide/triangle-alert.svg?color=%23EAB308&height=18) **This EA is designed for Gold only.** Do not run it on forex pairs, indices, or crypto — results are not guaranteed and behavior is untested.

---

## ![package](https://api.iconify.design/lucide/package.svg?color=%23EAB308&height=20) Installation

1. Download the package: **`Hyper-Scalper for MT5 by amkabin + sets`**
2. Open MT5 → `File` → `Open Data Folder`
3. Copy `Mayor X Xtreme Protocol.ex5` into `MQL5/Experts/`
4. Copy `Gold M1 Safe Set.set` into `MQL5/Presets/`
5. Restart MT5, or right-click the **Navigator** panel and choose **Refresh**
6. Open an **XAUUSD M1** chart
7. Drag **Mayor X Xtreme Protocol** onto the chart
8. In the **Inputs** tab → click **Load** → select `Gold M1 Safe Set.set`
9. Enable **AutoTrading** in the top toolbar — confirm the ![smile](https://api.iconify.design/lucide/smile.svg?color=%2322C55E&height=16) smiley face appears in the chart's top-right corner

### Package contents

```text
Mayor X Xtreme Protocol.ex5      # Compiled Expert Advisor
Gold M1 Safe Set.set             # Default safe preset
ReportTester-201833983.html      # Full backtest report
ReportTester-201833983.png       # Summary charts
ReportTester-201833983-holding.png
ReportTester-201833983-hst.png
ReportTester-201833983-mfemae.png
TesterGraphReport2026.07.27.png  # Equity graph
```

---

## ![settings-2](https://api.iconify.design/lucide/settings-2.svg?color=%23EAB308&height=20) Default Preset — Gold M1 Safe Set

| Parameter | Default | Unit | Description |
|---|---|---|---|
| `Lots` | `0.01` | lots | Base lot size per trade |
| `Gap_USD` | `15.0` | USD | Minimum distance between trade entries |
| `StopLoss_USD` | `6.0` | USD | Stop-loss distance |
| `FlashTP_USD` | `1.0` | USD | Take-profit target for fast turnover |
| `RefreshSeconds` | `5` | seconds | Recovery cycle refresh rate |
| `MaxSpreadPoints` | `3000` | points | Max allowed spread — trades are skipped above this |
| `MagicNumber` | `880022` | — | Unique trade identifier for this EA |

![folder](https://api.iconify.design/lucide/folder.svg?color=%23EAB308&height=16) Preset file: **`Gold M1 Safe Set.set`** (included in the package)

---

## ![flask-conical](https://api.iconify.design/lucide/flask-conical.svg?color=%23EAB308&height=20) Strategy Tester Optimization Ranges

Tested ranges for tuning the EA to your broker's conditions:

| Parameter | What it controls | Start | Step | Stop |
|---|---|---|---|---|
| `Lots` | Position size | 0.01 | 0.001 | 0.1 |
| `Gap_USD` | Tighter gap = more trades | 0.15 | 0.015 | 1.5 |
| `StopLoss_USD` | Tight safety | 0.5 | 0.05 | 5.0 |
| `FlashTP_USD` | $1 target for fast turnover | 1.0 | 0.1 | 10.0 |
| `RefreshSeconds` | Aggressive recovery | 5 | 1 | 50 |
| `MaxSpreadPoints` | ~$0.20 max spread | 200 | 1 | 2000 |
| `MagicNumber` | Trade identifier | 880022 | 1 | 8800220 |

> ![info](https://api.iconify.design/lucide/info.svg?color=%233B82F6&height=18) **Note:** the optimization ranges are wider and more aggressive than the shipped preset (e.g. `Gap_USD` 0.15–1.5 vs. default 15.0; `StopLoss_USD` 0.5–5.0 vs. default 6.0). The ranges are effectively sweep bounds for exploration — always re-validate any optimized set on out-of-sample data before going live, and treat the preset as the safer starting point.

---

## ![chart-line](https://api.iconify.design/lucide/chart-line.svg?color=%23EAB308&height=20) Backtest Results

Full MT5 Strategy Tester output is included in the package:

- ![file-text](https://api.iconify.design/lucide/file-text.svg?color=%2364748B&height=16) **Full HTML report:** `ReportTester-201833983.html`
- ![trending-up](https://api.iconify.design/lucide/trending-up.svg?color=%2322C55E&height=16) **Equity graph:** `TesterGraphReport2026.07.27.png`
- ![chart-line](https://api.iconify.design/lucide/chart-line.svg?color=%23EAB308&height=20) **Summary charts:** `ReportTester-201833983.png`, `-holding.png`, `-hst.png`, `-mfemae.png`

Open the HTML report in your browser for the complete breakdown — profit factor, drawdown, win rate, holding time, and trade distribution.

![triangle-alert](https://api.iconify.design/lucide/triangle-alert.svg?color=%23EAB308&height=18) *Past performance is not indicative of future results. Always run your own backtests on your broker's data before going live.*

---

## ![lightbulb](https://api.iconify.design/lucide/lightbulb.svg?color=%23EAB308&height=20) Recommended Usage Tips

- ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Start with the **default preset** on a **demo account** for at least 1 week
- ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Use a **VPS** with low latency to your broker (< 20 ms ideal)
- ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Confirm your broker offers **true zero-spread** conditions on XAUUSD
- ![yes](https://api.iconify.design/lucide/circle-check.svg?color=%2322C55E&height=16) Monitor your first live trades closely
- ![no](https://api.iconify.design/lucide/circle-x.svg?color=%23EF4444&height=16) Do **not** increase lot size until you fully understand the recovery behavior
- ![no](https://api.iconify.design/lucide/circle-x.svg?color=%23EF4444&height=16) Do **not** run during major news events (NFP, FOMC, CPI) unless you accept the risk
- ![no](https://api.iconify.design/lucide/circle-x.svg?color=%23EF4444&height=16) Do **not** use on standard / wide-spread accounts

---

## ![wrench](https://api.iconify.design/lucide/wrench.svg?color=%23EAB308&height=20) Troubleshooting

| Problem | Likely cause & fix |
|---|---|
| Smiley face is a sad face ![frown](https://api.iconify.design/lucide/frown.svg?color=%23EF4444&height=16) / no trades | AutoTrading is off. Enable the toolbar button and check *Tools → Options → Expert Advisors → Allow Algo Trading*. |
| "Invalid stops" or instant stop-out | Broker's minimum stop distance is larger than `StopLoss_USD` / `FlashTP_USD`. Increase the USD values or switch to a raw-spread account. |
| EA never opens trades | Spread is above `MaxSpreadPoints`, or price hasn't moved `Gap_USD` since the last entry. Check the **Experts** tab log. |
| Trades open but no TP/SL set | Broker requires stops at order time or uses different point sizing. Verify symbol digits and test on demo first. |
| EA interferes with another EA | Confirm `MagicNumber` is unique per EA instance. |
| Nothing happens on a forex pair | Expected — this EA is calibrated for XAUUSD only. |

---

## ![circle-help](https://api.iconify.design/lucide/circle-help.svg?color=%23EAB308&height=20) FAQ

**Is this really free?**
Yes — it's free for personal trading use. See [License](#license) for what that does and doesn't permit.

**Can I run it on multiple charts?**
Yes, but give each instance a different `MagicNumber` so positions don't get confused.

**Does it work on cent or micro accounts?**
It can run, but the $50 minimum and the USD-denominated distance settings assume a standard USD account. Test on demo first.

**Can I use it on a prop-firm account?**
Not recommended without changes — recovery-style scaling can breach daily-drawdown limits.

**Will you optimize it for my broker?**
Run the Strategy Tester yourself using the ranges above; broker conditions vary too much for a single universal set.

---

## ![octagon-alert](https://api.iconify.design/lucide/octagon-alert.svg?color=%23EF4444&height=20) Risk Disclaimer

Trading gold, forex, and other leveraged instruments carries a **high level of risk** and may not be suitable for all investors. **Mayor X Xtreme Protocol** is provided **free of charge** for educational and testing purposes.

- Past backtest and live performance is **not indicative** of future results
- Recovery-based strategies carry **inherent drawdown risk**, especially during sustained trending markets
- The developer and distributor accept **no liability** for financial losses
- Always trade with capital you can **afford to lose**
- Consult a **licensed financial advisor** before deploying automated strategies live

**By using this EA, you accept full responsibility for all trading outcomes.**

---

## ![scale](https://api.iconify.design/lucide/scale.svg?color=%23EAB308&height=20) License

Copyright © 2026 **amkabin**. **All Rights Reserved.**

This Expert Advisor is provided **free of charge** for personal trading use only. All intellectual property rights remain exclusively with the author.

**Redistribution, resale, rebranding, reverse engineering, decompilation, or commercial repackaging of this software is strictly prohibited** without prior written permission from **amkabin**.

---

## ![mail](https://api.iconify.design/lucide/mail.svg?color=%23EAB308&height=20) Support & Community

- ![github](https://api.iconify.design/lucide/github.svg?color=%2364748B&height=16) **Author:** [github.com/amkabin](https://github.com/amkabin)
- ![bug](https://api.iconify.design/lucide/bug.svg?color=%2364748B&height=16) **Bug reports:** open a [GitHub Issue](../../issues)
- ![lightbulb](https://api.iconify.design/lucide/lightbulb.svg?color=%2364748B&height=16) **Feature requests:** open an issue with the `enhancement` label

---

## ![heart-handshake](https://api.iconify.design/lucide/heart-handshake.svg?color=%23EAB308&height=20) Credits

Developed and distributed by **amkabin**
Built with ![heart](https://api.iconify.design/lucide/heart.svg?color=%23EF4444&height=16) using **MQL5** for **MetaTrader 5**

![star](https://api.iconify.design/lucide/star.svg?color=%23EAB308&height=18) **If this EA helps you, please star this repository and share it with fellow traders!**

---

**Last updated:** 2026-07-27
© 2026 **amkabin** — All rights reserved.
