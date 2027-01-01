# Earendel - trading terminal

<p>
  <img src="assets/trading_terminal_3.jpg" alt="CryptoCuan - Earendel trading terminal 1" width="900">
</p>

Windows and Linux desktop trading terminal for **Binance**, **Bybit** and **OKX** — Spot and USDT-M Futures (Binance also TradFi perpetuals and Stocks) — live WebSocket market data, auto stop-loss / take-profit, and a single-window UI combining a live chart with an in-app terminal.

> ⚠️ **Live trading tool** — it can place real orders. Evaluate it first with the built-in **demo (testnet) mode** on all three exchanges.

## ⬇ Download

**[Latest release](https://github.com/CryptoCuan-inc/Earendel/releases/latest)** — pick your platform:

| Platform | Asset | Install |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | `Earendel-<version>.msi` | Double-click — per-user, no admin rights |
| Linux x86_64 | `Earendel-<version>-x86_64.AppImage` | Download, make executable, run — no admin rights |
| Linux x86_64 (Debian/Ubuntu) | `earendel_<version>_amd64.deb` | `sudo apt install ./earendel_<version>_amd64.deb` |

| | |
| --- | --- |
| Runtime (Windows) | Edge WebView2 (preinstalled on Windows 10/11) |
| Runtime (Linux) | Bundled with the AppImage / .deb — nothing extra to install |
| Linux baseline | glibc ≥ 2.35 — Ubuntu 22.04+, Fedora 35+, Debian 12+ |

## Install

### Windows

1. Download the `.msi` above and double-click it.
2. Accept the license, pick an install directory (default: `%LOCALAPPDATA%\Programs\Earendel`).
3. Launch **Earendel** — the first-run dialog collects your exchange choice and API keys (demo or live) and stores them encrypted, bound to your Windows user.

Upgrades replace the old version automatically. The installer is currently **unsigned** (beta): if SmartScreen warns, click **More info → Run anyway**.

### Linux

Two flavors, same app:

- **AppImage** (any distro): download it, make it executable and run it —
  `chmod +x Earendel-<version>-x86_64.AppImage && ./Earendel-<version>-x86_64.AppImage`.
  On distros that dropped libfuse2 (Ubuntu 24.04+, Fedora 40+) install it
  first (`sudo apt install libfuse2`) or use the .deb instead.
- **.deb** (Debian/Ubuntu): `sudo apt install ./earendel_<version>_amd64.deb`
  — installs to `/opt/Earendel`.

Your data (settings, trade history, credentials) stays on your machine —
by default in `~/.local/share/Earendel` (a portable AppImage keeps it
next to the AppImage itself); nothing leaves your machine except API
calls to the exchanges you connect. The first launch runs the same
exchange + API-key setup dialog as Windows.


<p>
  <img src="assets/trading_terminal_5.jpg" alt="CryptoCuan - Earendel trading terminal 2" width="900">
</p>


## Features

- Multi-exchange: **Binance, Bybit and OKX** — switch exchanges from the topbar; Spot + USDT-M Futures on all three (TradFi perpetuals and Stocks are Binance).
- Demo (testnet) mode on every exchange — practise with zero risk before going live.
- Single screen or Quad panel layout.
- Visual indicator (green dot) for active panel and associated symbol. (Terminal changes based on actively selected Quad)
- "Liquid" smooth scrolling charts.
- Live candlestick charts with draggable Stop-Loss / Take-Profit / trigger lines, plus a quad-chart grid mode. Dragged levels stick where you put them — they never snap back.
- Instant chart levels: entry, SL and TP lines land within ~1s of a fill on every exchange, and chase lines track the live order price.
- A comprehensive list of customizable indicators.
- Tactile terminal interaction - use Numpad to access most features for fast trading experience.
- Key layout for trades and interactivity logically assigned for easy access.
- Quick-order hotkeys: single-keystroke BUY/SELL LIMIT and MARKET orders.
- Stealth orders only visible to you, not shared on exchange LO/SL/TP/ALARM. You are fully in control.
  WARNING: Stealth orders are not placed on the exchange and depends wholly on your system being fully connected to that exchange for order execution! 
- No data harvesting by the exchanges for liquidity grabs (They don't know where your stop losses or limit orders are).
- Order-size guardrails: min-trade / min-order / max-order limits for your symbol and leverage are shown before you trade, and out-of-bounds quantities are rejected with a reason.
- Realized PnL per fill in the futures trade log — on every exchange.
- Ctrl & Numpad +/- , increases and decreases terminal text sizing. 
- Order management for Spot + Futures: market/limit orders, positions, one-touch SML / MED / LRG sizing.
- Position management - no matter where you are on the charts (SYMBOL or MARKET) your positions and triggers are actively managed for all markets.
- Built-in updates — the hourly online check announces new versions mid-session: an in-app modal offers one-click download + install (the app exits within seconds, installs, and relaunches itself — never silently). The unadvertised `upd` command still forces a manual check.
- Startup order warning — left stealth triggers or alarms armed and come back days later? The next launch shows every saved order and the state it will be in right after startup, before anything loads, with one-click removal. A stale trigger can never fire behind your back.
- Your trading data stays local (SQLite + JSON state files) — positions, orders and exchange API keys never leave your machine except as API calls to the exchanges you connect. The app does check licence status and for updates online (salted machine fingerprint + version + licence state — see the privacy policy for the full detail); set `LIC_PHONE_HOME=0` to switch that off entirely.

## Licensing & trial

The app runs on a **14-day trial** that starts automatically on first launch — no account or key file needed to evaluate it. License status is always visible (menu chrome + topbar), and command `lic` shows the full status and your machine id.

To activate a license, run `lic` and paste your key (or point it at a `license.key` file). Keys are signed and bound to your machine — send us the machine id shown by `lic` and we'll issue a key for it.

From 0.2.5 the app also verifies its key with the licensing server at launch and hourly: a revoked key locks trading immediately (your open positions stay protected — SL/TP auto-triggers keep firing). The check is fail-open — offline, the app runs on its local key timeline.

**New machine?** Use the topbar **MIGRATE** button: BACKUP writes your whole profile (settings, stealth triggers/alarms, trade history, custom sounds) to a zip on a USB stick — licence keys and credentials are never included; RESTORE on the new machine applies it. Your licence is re-issued carrying your exact remaining duration over, and the old machine is revoked at the same moment — send us the machine id the new install shows and we do the swap.

Exit protection is never blocked: SL/TP auto-triggers keep firing in every license state, so a running position is never stranded by the licensing system itself.

## Links

- Website / support: https://cryptocuan.com
- Changelog: [CHANGELOG.md](CHANGELOG.md)

## License

Proprietary — © CryptoCuan Inc BVI. All rights reserved. This repository distributes release binaries only; the application source code is not public.

To query for a subscription license, please contact us providing your machine code! (Can be copied under LICENSE)