# 🥇 Mayor X Xtreme Protocol

![MT5](https://img.shields.io/badge/Platform-MetaTrader%205-blue)
![MQL5](https://img.shields.io/badge/Language-MQL5-orange)
![Version](https://img.shields.io/badge/Version-1.0-green)
![License](https://img.shields.io/badge/License-Free%20Personal%20Use-brightgreen)
![Instrument](https://img.shields.io/badge/Instrument-XAUUSD-yellow)
![Timeframe](https://img.shields.io/badge/Timeframe-M1-red)

> **Hyper-Scalper for MT5** — A precision-engineered gold scalping Expert Advisor with built-in recovery logic. Designed for M1 execution on XAUUSD with zero-spread brokers.

> 📢 Follow updates & get more free bots: [github.com/amkabin](https://github.com/amkabin)

---

## 📖 Overview

**Mayor X Xtreme Protocol** is a high-frequency scalping EA built exclusively for **XAUUSD (Gold)** on the **M1 timeframe**. It combines rapid trade turnover with an intelligent recovery mechanism to manage adverse price movements, all while keeping strict controls on spread, stop-loss, and lot sizing.

✅ Gold Optimized  
✅ Scalping + Recovery  
✅ Zero-Spread Broker Ready  
✅ Low Minimum Deposit ($50)  
✅ 100% Free  

---

## ⚡ Key Features

- 🎯 **Flash Take-Profit System** — Captures micro-movements with $1 default TP for rapid turnover
- 🛡️ **Tight Safety Stop-Loss** — $6 default SL keeps risk contained per trade
- 🔄 **Aggressive Recovery Engine** — Re-entry logic refreshes every 5 seconds to manage drawdown
- 📏 **Dynamic Gap Filter** — $15 spacing between entries prevents overexposure
- 🚦 **Spread Protection** — Blocks trades when spread exceeds threshold (default 3000 points / $0.30)
- 🆔 **Magic Number Isolation** — Runs safely alongside other EAs (`880022`)
- ⚙️ **Fully Optimizable** — All key inputs exposed for MT5 Strategy Tester

---

## 🖥️ Requirements

| Requirement          | Recommendation                          |
|----------------------|------------------------------------------|
| **Platform**         | MetaTrader 5 (latest build)             |
| **Instrument**       | **XAUUSD (Gold) ONLY**                  |
| **Timeframe**        | **M1**                                  |
| **Broker Type**      | **Zero Spread / Raw Spread** (required) |
| **Minimum Deposit**  | **$50 USD**                             |
| **Leverage**         | **1:400 or higher**                     |
| **Account Type**     | Hedging                                 |
| **VPS**              | Recommended for 24/5 operation          |
| **MT5 Settings**     | `Enable Algo Trading` ✅                |

⚠️ **This EA is designed for Gold only.** Do not run on forex pairs, indices, or crypto — results are not guaranteed and behavior is untested.

---

## 📦 Installation

1. Download the package: `Hyper-Scalper for Mt5 by amkabin + sets`
2. Open MT5 → `File` → `Open Data Folder`
3. Copy `Mayor X Xtreme Protocol.ex5` into `MQL5/Experts/`
4. Copy `Gold M1 Safe Set.set` into `MQL5/Presets/`
5. Restart MT5 or refresh the **Navigator** panel
6. Open a **XAUUSD M1 chart**
7. Drag **Mayor X Xtreme Protocol** onto the chart
8. In the **Inputs** tab → click **Load** → select `Gold M1 Safe Set.set`
9. Enable **AutoTrading** (top toolbar) — confirm the smiley face 😊 appears on the chart

---

## ⚙️ Default Preset — `Gold M1 Safe Set`

| Parameter          | Value  | Description                                     |
|--------------------|--------|-------------------------------------------------|
| `Lots`             | 0.01   | Base lot size per trade                         |
| `Gap_USD`          | 15.0   | Minimum $ gap between trade entries             |
| `StopLoss_USD`     | 6.0    | Stop-loss distance in USD                       |
| `FlashTP_USD`      | 1.0    | Take-profit target for fast turnover            |
| `RefreshSeconds`   | 5      | Recovery cycle refresh rate                     |
| `MaxSpreadPoints`  | 3000   | Max allowed spread (points) — skips if higher   |
| `MagicNumber`      | 880022 | Unique trade identifier                         |

📁 Preset file: **`Gold M1 Safe Set.set`** (included in the package)

---

## 🔬 Strategy Tester Optimization Ranges

If you want to optimize the EA for your own broker's conditions, here are the tested ranges:

| Variable                     | Start  | Step   | Stop  |
|------------------------------|--------|--------|-------|
| Lots                         | 0.01   | 0.001  | 0.1   |
| Tighter gap for more trades  | 0.15   | 0.015  | 1.5   |
| Tight safety                 | 0.5    | 0.05   | 5.0   |
| $1.00 Target for fast turnover | 1.0  | 0.1    | 10.0  |
| Aggressive recovery          | 5      | 1      | 50    |
| $0.20 Max Spread             | 200    | 1      | 2000  |
| MagicNumber                  | 880022 | 1      | 8800220|

---

## 📊 Backtest Results

Backtest reports are included in the package:

- 📄 **Full HTML Report:** `ReportTester-201833983html.png`
- 📈 **Equity Graph:** `TesterGraphReport2026.07.27.png`
- 📊 **Summary Charts:** `ReportTester-201833983.png`, `-holding.png`, `-hst.png`, `-mfemae.png`

> Open the HTML report in your browser for the complete performance breakdown including profit factor, drawdown, win rate, and trade distribution.

⚠️ *Past performance is not indicative of future results. Always run your own backtests on your broker's data before going live.*

---

## 💡 Recommended Usage Tips

- ✅ Start with the **default preset** on a demo account for at least 1 week
- ✅ Use a **VPS** with low latency to your broker (< 20ms ideal)
- ✅ Ensure your broker offers **true zero-spread** conditions on XAUUSD
- ✅ Monitor your first live trades closely
- ❌ Do NOT increase lot size until you fully understand the recovery behavior
- ❌ Do NOT run during major news events (NFP, FOMC, CPI) unless you accept the risk
- ❌ Do NOT use on standard/wide-spread accounts

---

## ⚠️ Risk Disclaimer

Trading gold, forex, and other leveraged instruments carries a **high level of risk** and may not be suitable for all investors. The **Mayor X Xtreme Protocol** Expert Advisor is provided **free of charge** and is intended for educational and testing purposes.

- Past backtest and live performance is **not indicative** of future results
- Recovery-based strategies carry **inherent drawdown risk** during trending markets
- The developer and distributor accept **no liability** for financial losses
- Always trade with capital you can **afford to lose**
- Consult a **licensed financial advisor** before deploying automated strategies live

**By using this EA, you accept full responsibility for all trading outcomes.**

---

## 📜 License

Copyright © 2026 **amkabin**. **All Rights Reserved.**

This Expert Advisor is provided **free of charge** for personal trading use only.  
All intellectual property rights remain exclusively with the author. **Redistribution, resale, rebranding, reverse engineering, decompilation, or commercial repackaging of this software is strictly prohibited** without prior written permission from **amkabin**.

---

## 📬 Support & Community

- 👤 **Author GitHub:** [github.com/amkabin](https://github.com/amkabin)
- 🐛 **Bug Reports:** Open a [GitHub Issue](../../issues)

---

## 🙏 Credits

Developed & distributed by **amkabin**  
Built with ❤️ using **MQL5** for **MetaTrader 5**

⭐ **If this EA helps you, please star this repository and share with fellow traders!**

---

**Last Updated:** 2026-07-27  
© 2026 **amkabin** — All rights reserved.
