# 🚀 Scalper Hyper One

![MT5](https://img.shields.io/badge/Platform-MetaTrader%205-blue)
![MQL5](https://img.shields.io/badge/Language-MQL5-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> High-frequency scalper Expert Advisor for MetaTrader 5. Engineered for low-latency execution, tight-spread environments, and rapid trade management on M1/M5 timeframes.

---

## 📖 Overview

**Scalper Hyper One** is a tick-optimized scalping EA designed to capture small, high-probability price movements with strict risk controls. It features dynamic spread filtering, session-aware execution, smart trailing logic, and built-in protection against slippage and high-impact news.

✅ No Martingale | ✅ No Grid | ✅ Strict SL/TP | ✅ ECN Optimized

---

## ⚡ Key Features

- **Tick-Level Execution:** Optimized order routing for sub-second entries/exits
- **Dynamic Spread & Slippage Filter:** Skips trades when conditions exceed thresholds
- **Advanced Risk Management:** Fixed lot, % risk per trade, max daily drawdown limit
- **Smart Exit Logic:** Trailing stop, breakeven trigger, partial close options
- **Session & Volatility Filters:** Trades only during optimal liquidity windows
- **News Filter (Optional):** Blocks trading around high-impact events via WebRequest
- **VPS Ready:** Designed for ≤5ms latency environments
- **Fully Configurable:** All parameters exposed via MT5 inputs + preset `.set` files

---

## 🖥️ Requirements & Setup

| Requirement              | Recommendation                          |
|--------------------------|------------------------------------------|
| **Platform**             | MetaTrader 5 (Build 3800+)              |
| **Broker Type**          | ECN / RAW / Zero Spread                 |
| **Max Spread**           | ≤ 1.0 pip (major pairs)                 |
| **Leverage**             | 1:100 or higher                         |
| **Account Type**         | Hedging or Netting (select in inputs)   |
| **VPS**                  | Recommended (≤5ms to broker server)     |
| **MT5 Settings**         | `Enable Algo Trading` ✅<br>`Allow DLL imports` (if used) ✅<br>`Allow WebRequest` (for news filter) ✅ |

---

## 📦 Installation

1. Download `ScalperHyperOne.ex5` (or `.mq5` if compiling)
2. Open MT5 → `File` → `Open Data Folder`
3. Navigate to `MQL5/Experts/` and paste the file
4. Open **MetaEditor**, compile (if using `.mq5`), and close
5. Restart MT5 or refresh the Navigator panel
6. Drag `Scalper Hyper One` onto your chart (M1 or M5 recommended)
7. Load the appropriate `.set` file via the `Inputs` tab
8. Enable `AutoTrading` and verify the smiley icon appears

📁 Preset files are included in the `/Presets` folder. Always test on a demo account first.

---

## ⚙️ Input Parameters (Core)

| Parameter                | Default   | Description                                  |
|--------------------------|-----------|----------------------------------------------|
| `LotType`                | Fixed     | `Fixed` or `PercentRisk`                     |
| `LotSize`                | 0.01      | Fixed lot size per trade                     |
| `RiskPercent`            | 1.0       | % of balance risked per trade (if % mode)    |
| `MaxSpreadPoints`        | 10        | Max allowed spread to open trades            |
| `MaxSlippagePoints`      | 3         | Max slippage tolerated on execution          |
| `TakeProfitPoints`       | 80        | TP distance in points                        |
| `StopLossPoints`         | 60        | SL distance in points                        |
| `TrailingStopPoints`     | 30        | Distance to trail stop                       |
| `BreakevenTriggerPoints` | 40        | Profit in points to move SL to entry         |
| `TradeSessions`          | London+NY | Active sessions (comma-separated)            |
| `UseNewsFilter`          | false     | Enable WebRequest news blocking              |
| `MaxDailyDrawdownPct`    | 3.0       | Stops trading if daily DD exceeds this %     |

🔹 *Full parameter list available in the EA inputs. Recommended presets override defaults for specific pairs.*

---

## 📊 Performance & Testing

| Pair      | Timeframe | Test Period     | Initial Deposit | Max DD | Profit Factor | Win Rate |
|-----------|-----------|-----------------|-----------------|--------|---------------|----------|
| EURUSD    | M1        | [YYYY.MM-DD]    | $1,000          | [x]%   | [x.xx]        | [xx]%    |
| GBPUSD    | M1        | [YYYY.MM-DD]    | $1,000          | [x]%   | [x.xx]        | [xx]%    |
| XAUUSD    | M5        | [YYYY.MM-DD]    | $1,000          | [x]%   | [x.xx]        | [xx]%    |

📈 Live/Forward Test: [Myfxbook/FXBlue Link]  
📉 Backtest Reports: `/Backtests` folder (99.9% tick quality, variable spread, commission & slippage modeled)

⚠️ *Results vary by broker, latency, spread, and market conditions. Always forward-test before live deployment.*

---

## ⚠️ Important Notes & Limitations

- Requires a true ECN/RAW broker with fast execution & low commissions
- Not designed for high-spread, market-maker, or dealing-desk brokers
- Avoid running during major news releases unless `UseNewsFilter` is enabled
- Performance degrades significantly with >5ms VPS latency or wide spreads
- This EA does **not** use martingale, grid, or averaging logic
- Always start with minimum lots on a demo account

---

## 📜 License

This project is licensed under the **[MIT License](LICENSE)** (or specify your own).  
You are free to use, modify, and distribute this EA for personal or commercial purposes, provided the original license and disclaimer are retained.

---

## ⚖️ Risk Disclaimer

Trading foreign exchange, CFDs, and other leveraged instruments carries a high level of risk and may not be suitable for all investors. Past performance is not indicative of future results. **Scalper Hyper One** is provided for educational and testing purposes only. The developers assume no responsibility for financial losses, platform errors, broker execution issues, or misuse of this software. Always trade with capital you can afford to lose and consult a licensed financial advisor before deploying automated strategies live.

---

## 🛠️ Support & Contributing

- 🐛 Report bugs or request features via [GitHub Issues](../../issues)
- 💬 Community & Updates: [Telegram/Discord/Email Placeholder]
- 📖 Documentation & Presets: `/Docs` & `/Presets` folders
- 🤝 Pull requests welcome. Please follow MQL5 coding standards and include test notes.

---

© [Year] [Your Name/Company]. All rights reserved.  
Built with ❤️ using MQL5 for MetaTrader 5.
