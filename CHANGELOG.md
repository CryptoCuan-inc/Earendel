# Changelog

All notable changes to Earendel are documented here. Versions follow semantic
versioning; per-release detail lives in the [release notes](https://github.com/CryptoCuan-inc/Earendel/releases).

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