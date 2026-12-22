# Changelog

All notable changes to Earendel are documented here. Versions follow semantic
versioning; per-release detail lives in the [release notes](https://github.com/CryptoCuan-inc/Earendel/releases).

## [0.1.16] - 2026-12-22

- Timeframe buttons no longer wrap to a second row: on narrow windows
  (or quad panes) 12h / 1d / 3d / 1w fold into a ▾ dropdown right
  after 4h. Picking from the dropdown switches the timeframe exactly
  like a direct click, and the ▾ label shows which overflow timeframe
  is active.
- Terminal font size is remembered across app restarts - set it once,
  it stays.
- The EXCHANGE (API) and LICENSE popups now sit on the top layer: the
  indicator-params popup can no longer poke through them.
- Indicator parameters roll up: a ▴/▾ chevron on the settings popup
  header folds it to its title bar, and a stationary toggle under the
  chart legend (clear of the drawing tools) hides / restores the
  indicator rows without the legend ever jumping around.

## [0.1.15] - 2026-12-22

- New built-in indicators in the INDICATORS menu: Bollinger Bands, SMA,
  EMA, MACD, RSI and StochRSI - drawn in stacked panes under the
  candles, coloured with the candle palette (blue up / orange down),
  with reference levels and live legend values.
- Per-indicator settings: the cog button opens a parameter popup
  (periods, lengths, signal widths); SMA and EMA support MULTIPLE
  periods with removable rows.
- Indicator picks, their parameters and the volume toggle are now
  remembered across app restarts AND quad view switches / maximize.
- Volume pane: drag its top edge to resize; the band is remembered.
- Price-scale right-click menu: invert-chart toggle.
- Fix: timeframe switches (notably 3d/1w on volatile symbols like ZEC)
  kept a stale viewport instead of anchoring to the right edge.
- Fix: the terminal hung forever after exit - the app now closes down
  cleanly every time.
- Fix: long-period moving averages (e.g. EMA-200) showed a skewed last
  value in trends, and indicator legends froze on passive quad panes -
  all legends now update live on every pane.
- Fix: price-axis ticks no longer bleed into indicator/volume panes;
  chart drawing and drag interactions hardened against stray JS errors.

## [0.1.14] - 2026-12-21

- CryptoCuan footer watermark in the terminal panel: the company logo +
  "CryptoCuan Inc" float over the bottom-right corner at full opacity -
  takes no layout space, the terminal scrolls under it. Clicking it opens
  https://cryptocuan.com in the system browser.

## [0.1.13] - 2026-12-21

- Hotfix: symbol-change popup restored (0.1.12 regression) - typing a
  symbol and pressing Enter switches the chart again, Escape closes the
  search box. The 0.1.12 popup-paste keyboard guard was too broad and
  swallowed the search box's own commit keys; Ctrl+V / right-click Paste
  / clipboard-icon pasting in the licence and API fields still works.

## [0.1.12] - 2026-12-21

- Licence activation paste fixed: Ctrl+V in the licence/API popup fields no
  longer opens the symbol search dialog (the chart library's type-to-search
  stole keys aimed at text fields).
- Right-click "Paste" menu on every popup text field - the WebView2 backend
  disables the native context menu in release builds.
- Clipboard icon buttons inside the licence-activation and API key/secret
  fields - one click to paste.

## [0.1.11] - 2026-12-20

- Update notices are now visible: the announcement is rendered inside the
  first menu redraw instead of before it (it used to be wiped by the menu's
  initial screen clear).

## [0.1.10] - 2026-12-20

- Guest Mode: launch the app without API keys (Cancel/Esc on the credentials
  dialog) - charts fully functional on public data, reduced menu, orange
  GUEST flag in the topbar.
- INDICATORS dropdown in the topbar with a volume toggle.
- Drawing toolbox: more styles and HiDPI support.
- Momentum (TradingView-style) chart wheel zoom with right-edge anchoring.
- Styled terminal menu header (bold, orange symbol) with ANSI support and a
  plain-text fallback.
- Uppercase exchange names and wider spacing in the topbar and menu header.
- Installer: custom finish dialog and same-version reinstall support.

## [0.1.9] - 2026-12-20

- SPOT market support: fill tracking, dust residue handling, SPOT-adapted
  menus.
- Chart price-axis scale modes and a right-click context menu.
- Transaction display and menu structure improvements.

## [0.1.8] - 2026-12-18

- Update check fetches fresh on every launch - the 24 h cache could mask
  newly published releases.

## [0.1.7] - 2026-12-18

- Installer finish screen: "Open Earendel app" checkbox (pre-ticked; never
  fails a committed install).
- Hotkey limit-order formatting improvements.

## [0.1.6] - 2026-12-18

- In-app update check against GitHub Releases (phase 1): newer versions are
  announced once at startup; 'upd' opens the release page.
- Quad feed resilience: per-panel contract type handling and a feed
  watchdog.
- Manual terminal font control: keyboard shortcuts with localStorage
  persistence.

## [0.1.5] - 2026-12-17

- Initial public release.
- Windows MSI installer: per-user install, no admin rights, automatic upgrades.
- Single-window UI: live chart + in-app terminal, quad-chart grid mode.
- Strategy engine: Fibonacci analysis, ATR-driven auto SL/TP levels, local
  limit-order triggers, price alarms.
- First-run encrypted credentials dialog (DPAPI, bound to the Windows user).