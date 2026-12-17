<p align="center">
  <img src="assets/cryptocuan_logo.png" alt="CryptoCuan" width="120">
</p>

# Earendel

Windows desktop trading terminal for Binance **Spot**, **USDT-M Futures** (incl. **TradFi perpetuals**) and **Stocks (EQUITY)** — live WebSocket market data, a technical-analysis strategy engine with ATR-driven auto stop-loss / take-profit, and a single-window UI combining a live chart with an in-app terminal.

> ⚠️ **Live trading tool** — it can place real orders. Evaluate it with the built-in **demo (testnet) mode** first.

## ⬇ Download

**[Latest version for Windows](https://github.com/CryptoCuan-inc/Earendel/releases/latest)** — `Earendel-<version>.msi`

| | |
| --- | --- |
| OS | Windows 10 / 11 (64-bit) |
| Runtime | Edge WebView2 (preinstalled on Windows 10/11) |
| Install | Per-user — no admin rights required |

## Install

1. Download the `.msi` above and double-click it.
2. Accept the license, pick an install directory (default: `%LOCALAPPDATA%\Programs\Earendel`).
3. Launch **Earendel** — the first-run dialog collects your Binance API keys (testnet or live) and stores them encrypted, bound to your Windows user.

Upgrades replace the old version automatically. The installer is currently **unsigned** (beta): if SmartScreen warns, click **More info → Run anyway**.

## Features

- Live candlestick charts with draggable Stop-Loss / Take-Profit / trigger lines, plus a quad-chart grid mode
- Strategy engine: Fibonacci analysis, ATR-based auto levels, automatic SL/TP management, local limit-order triggers, price alarms
- Order management for Spot + Futures: market/limit orders, positions, one-touch SML / MED / LRG sizing
- All data stays local (SQLite + JSON state files); nothing leaves your machine except to the Binance API

## Links

- Website / support: https://cryptocuan.com
- Changelog: [CHANGELOG.md](CHANGELOG.md)

## License

Proprietary — © CryptoCuan Inc BVI. All rights reserved. This repository distributes release binaries only; the application source code is not public.