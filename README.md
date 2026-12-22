# Earendel - trading terminal

<p>
  <img src="assets/trading_terminal_3.jpg" alt="CryptoCuan - Earendel trading terminal 1" width="900">
</p>

Windows desktop trading terminal for Binance **Spot**, **USDT-M Futures** (incl. **TradFi perpetuals**) and **Stocks (EQUITY)** — live WebSocket market data, auto stop-loss / take-profit, and a single-window UI combining a live chart with an in-app terminal.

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


<p>
  <img src="assets/trading_terminal_5.jpg" alt="CryptoCuan - Earendel trading terminal 2" width="900">
</p>


## Features

- Single screen or Quad panel layout.
- Visual indicator (green dot) for active panel and associated symbol. (Terminal changes based on actively selected Quad)
- "Liquid" smooth scrolling charts.
- Live candlestick charts with draggable Stop-Loss / Take-Profit / trigger lines, plus a quad-chart grid mode.
- A comprehensive list of customizable indicators.
- Tactile terminal interaction - use Numpad to access most features for fast trading experience.
- Key layout for trades and interactivity logically assigned for easy access.
- Stealth orders only visible to you, not shared on exchange LO/SL/TP/ALARM. You are fully in control.
  WARNING: Stealth orders are not placed on the exchange and depends wholly on your system being fully connected to that exchange for order execution! 
- No data harvesting by the exchanges for liquidity grabs (They dont know where your stop losses or limited orders are ).
- Ctrl & Numpad +/- , increases and decreases terminal text sizing. 
- Order management for Spot + Futures: market/limit orders, positions, one-touch SML / MED / LRG sizing.
- Position management - no matter where you are on the charts (SYMBOL or MARKET) your positions and triggers are actively managed for all markets.
- All data stays local (SQLite + JSON state files); nothing leaves your machine except to the Binance API

## Links

- Website / support: https://cryptocuan.com
- Changelog: [CHANGELOG.md](CHANGELOG.md)

## License

Proprietary — © CryptoCuan Inc BVI. All rights reserved. This repository distributes release binaries only; the application source code is not public.

To query for a subsciption license please contact us providing your machine code! (Can be copied under LICENSE)