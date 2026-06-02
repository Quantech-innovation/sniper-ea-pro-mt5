# 🎯 SniperEA Pro — MT5 Expert Advisor

<div align="center">

[![MQL5](https://img.shields.io/badge/MQL5-MT5-1A1A2E?style=flat-square)](https://www.mql5.com)
[![Version](https://img.shields.io/badge/Version-3.00-blue?style=flat-square)]()
[![Multi-Symbol](https://img.shields.io/badge/Mode-Multi--Symbol-orange?style=flat-square)]()
[![Indicators](https://img.shields.io/badge/Indicators-EMA%20%7C%20RSI%20%7C%20MACD%20%7C%20Stoch%20%7C%20PA-informational?style=flat-square)]()
[![Lines](https://img.shields.io/badge/Codebase-1%2C295%20lines-brightgreen?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**A professional 1,295-line multi-indicator, multi-symbol MT5 Expert Advisor combining EMA trend, RSI, MACD, Stochastic, and Price Action confluence — with ATR-based SL/TP, trailing stop, partial close, session filter, spread filter, CSV logging, and a 2/3 or 3/3 confirmation requirement.**

</div>

---

> 🔒 **Source code is proprietary.** Contact us for licensing or custom development.
> [github.com/Quantech-innovation](https://github.com/Quantech-innovation)

---

## 🧭 Overview

SniperEA Pro v3.00 is a production-grade Expert Advisor designed for professional discretionary-style automation on MetaTrader 5. It runs a multi-indicator confluence system — requiring 2 out of 3 (or strict 3 of 3) confirmations across RSI, MACD, and Stochastic before entering. Trend is validated by EMA 50/200 alignment on both H1 (trend) and M5 (entry) timeframes. Price action patterns (engulfing, pin bars) are used for final entry timing.

Trades multiple symbols concurrently (XAUUSD, EURUSD, GBPJPY, GBPUSD by default) with per-symbol ATR-scaled SL/TP, daily P&L limits, spread filter, and London/NY session control.

---

## ✨ Features

- 📊 **5-Indicator Confluence** — EMA 50/200 trend, RSI filter, MACD signal, Stochastic overbought/oversold, Price Action (Engulfing + Pin Bar)
- ⚙️ **Flexible Confirmation Mode** — `2 of 3` (momentum indicators) or strict `3 of 3` confirmation required
- 📐 **ATR-Based SL/TP** — Stop and target auto-scaled to current ATR for adaptive volatility handling
- 💹 **Multi-Symbol Portfolio** — Trades a configurable comma-separated symbol list simultaneously
- ⏰ **Session Filter** — Restricts entries to London (07:00–11:00) and New York (13:00–17:00) sessions
- 🛡️ **Daily P&L Guard** — Stops trading for the day on configurable profit target or loss limit (% or fixed)
- 📊 **Spread Filter** — Skips entries when spread exceeds ATR-derived maximum
- 🔧 **Partial Close** — Closes a configurable portion of the position at first target
- 🔁 **Trailing Stop** — Activates after configurable profit threshold; trails by ATR multiple
- 📈 **Breakeven Move** — Moves SL to entry after configurable R-multiple is reached
- 📝 **CSV Logger** — Every trade entry, modification, and close logged with timestamp, symbol, and reasoning
- 🏠 **Portfolio Risk Cap** — Hard cap on total concurrent open positions across all symbols

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph TrendFilter["Trend Filter - H1"]
        E1[EMA 50] --> TR[Trend Direction\nBullish / Bearish]
        E2[EMA 200] --> TR
    end

    subgraph EntrySignals["Entry Signals - M5"]
        R[RSI\nLevel filter] --> CONF
        M[MACD\nSignal cross] --> CONF
        S[Stochastic\nOB / OS] --> CONF
        PA[Price Action\nEngulfing / Pin Bar] --> TIMING[Entry Timing]
        CONF{2of3 or 3of3\nConfirmation} --> TIMING
    end

    TR --> TIMING

    subgraph Filters["Pre-Entry Filters"]
        SF[Session Filter\nLondon + NY]
        SPR[Spread Filter\nATR-scaled max]
        DLY[Daily Limit Guard\nProfit + Loss]
    end

    TIMING --> Filters
    Filters -->|Pass| OM[Order Manager\nATR SL/TP - Risk sizing]

    subgraph Management["Trade Management"]
        BE[Breakeven Module]
        TS[Trailing Stop]
        PC[Partial Close]
        CSV[CSV Logger]
    end

    OM --> Management
```

---

## 🗂️ Files

```
sniper-ea-pro-mt5/
├── SniperEA_Pro.mq5     # Full EA source — 1,295 lines
├── screenshots/
└── README.md
```

---

## ⚙️ Key Input Parameters

| Group | Parameter | Default | Description |
|-------|-----------|---------|-------------|
| Symbols | `SymbolsList` | `XAUUSD,EURUSD,GBPJPY,GBPUSD` | Comma-separated trading symbols |
| Timeframes | `TF_TREND` | `H1` | Higher TF for EMA trend |
| Timeframes | `TF_ENTRY` | `M5` | Lower TF for entry signals |
| Confirmation | `Use2of3Confirmations` | `true` | 2/3 or strict 3/3 mode |
| Risk | `RiskPercent` | `1.0%` | % of balance risked per trade |
| ATR | `ATRMultiplier` | `1.2` | ATR multiplier for SL distance |
| Session | `LondonStartHour` | `7` | London session open (server time) |
| Session | `NYStartHour` | `13` | New York session open (server time) |
| Daily Limits | `DailyProfitPercent` | `5.0%` | Daily profit target |
| Daily Limits | `DailyLossPercent` | `-1.5%` | Daily loss limit |

---

## 📸 Screenshots

<div align="center">

| Multi-Symbol Overview | Trade Entry Detail | Daily P&L Guard |
|:-:|:-:|:-:|
| ![Overview](screenshots/multi_symbol.png) | ![Entry](screenshots/trade_entry.png) | ![PnL](screenshots/daily_limit.png) |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
