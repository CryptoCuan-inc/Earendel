# Changelog

All notable changes to Earendel are documented here. Versions follow semantic
versioning; per-release detail lives in the [release notes](https://github.com/CryptoCuan-inc/Earendel/releases).

## [0.2.7] - 2027-01-02

Exchanges in this build: BINANCE + BYBIT + OKX (venue-switch gate,
confirmed by the owner 2027-01-02).

Linux installers (AppImage + .deb, x86_64, glibc >= 2.35) ship with this
release alongside the Windows MSI - built locally on WSL2, attached to
the same release by the publish step.

### Added

- **Update notices while you trade.** A new version now announces itself
  mid-session: a modal asks "Download and install?" (the hourly online
  check rides along with the licence check). YES, INSTALL downloads the
  new installer and updates in one click - the app exits within seconds,
  the installer takes over and Windows/AppImage relaunch into the new
  version (.deb shows the final step). NOT NOW stays quiet for the rest
  of the session; CLI mode keeps the banner announcement.

### Changed

- The hourly online licence check and the update check are now ONE call
  to the licensing server (signed verdict + heartbeat + latest release
  in a single round trip); the GitHub releases feed stays the fallback.
  Same fail-open behaviour, less chatter - `LIC_PHONE_HOME=0` still
  switches both off.
- Updates no longer leave the app lingering as a background process for
  30+ s while the installer runs - it is gone within seconds, so the
  installer never waits on a half-dead process (and task manager stays
  clean).
- The "CHECK FOR UPDATES" menu section is gone - the automatic notice
  replaces it. The unadvertised `upd` command still works in
  credentialed sessions (and is no longer offered in guest mode).
- Fixed a stale-interface bug after upgrades: the app always loads the
  CURRENT version's interface now. Previously a cached copy of the old
  interface could linger after an update, hiding new features (like the
  update modal itself) until the cache expired.

## [0.2.6] - 2027-01-01

Exchanges in this build: BINANCE + BYBIT + OKX (venue-switch gate,
confirmed by the owner 2027-01-01).

Linux installers (AppImage + .deb, x86_64, glibc >= 2.35) ship with this
release alongside the Windows MSI - built locally on WSL2, attached to
the same release by the publish step.

### Added

- **Moving to a new machine? MIGRATE.** New MIGRATE button next to
  LICENSE in the topbar: BACKUP writes your whole profile - strategy
  state, stealth triggers and alarms, trade history, custom sounds -
  into a single zip on a USB stick; RESTORE on the new machine applies
  it. Machine-locked files (licence/trial store, credentials) are never
  in a backup and are refused on restore. Your licence is re-issued
  carrying your EXACT remaining duration over to the new machine - the
  old machine is revoked at the same moment; send us the machine id the
  new install shows and we do the swap.
- **Startup order warning.** Closed the app with stealth triggers or
  alarms armed? The next launch now stops and shows them BEFORE
  anything loads: every saved order with the state it will be in right
  after startup (TRIGGER when the market already moved past it), a
  per-row delete and a DELETE ALL, plus how long you were offline.
  Removals apply before the order monitors arm - a stale order can
  never fire behind your back.
- **1M timeframe** in the timeframe dropdown.

### Changed

- Settings and state files are written atomically: a power cut mid-save
  can no longer leave a half-written settings/strategy file behind.
- Topbar popups use a slightly larger caption font for readability.

## [0.2.5] - 2027-01-01

Exchanges in this build: BINANCE + BYBIT + OKX (venue-switch gate,
confirmed by the owner 2027-01-01).

Linux installers (AppImage + .deb, x86_64, glibc >= 2.35) ship with this
release alongside the Windows MSI - built locally on WSL2, attached to
the same release by the publish step.

### Added

- **Online licence checks — revocation now reaches installed apps.**
  The app verifies its licence with the licensing server at launch and
  hourly while running (verdicts are ED25519-signed; the server can never
  be impersonated by a MITM). A revoked licence locks trading IMMEDIATELY
  — a re-activation with a new key supersedes it. Exit protection is never
  blocked: SL/TP auto-triggers keep firing in every licence state, so a
  running position is never stranded. The check is fail-open — if the
  server is unreachable the app keeps running on its local licence
  timeline, and a signed verdict stays usable offline for up to 72 hours.
- **Updates: detect → download → confirm → install, never silent.** Menu
  `upd` checks for a new release (licence server first, GitHub as
  fallback), downloads the installer for your platform, and — only after
  you confirm — installs and exits. Detection is automatic; the install
  step always asks, because the app may be running live trading sessions.
- **Privacy (new in this release):** the launch/hourly checks send a
  salted machine fingerprint, app version, platform and licence state to
  `lic.cryptocuan.com` — no trading data, no keys, licence tokens are
  never stored server-side, telemetry is pruned after 90 days. Full
  details: https://cryptocuan.com/privacy.html. Opt out entirely with
  `LIC_PHONE_HOME=0` (the app then behaves exactly like 0.2.4).

### Fixed

- **Chart timezone restored on fresh installs** (user report: "timezone
  awareness disappeared again"): every settings file created since the
  first release carried a baked-in `TIMEZONE_OFFSET: 0`, which the loader
  read as an intentional UTC pin — so auto-detection never ran and charts
  silently reverted to raw exchange UTC. Only an explicit NON-ZERO
  `TIMEZONE_OFFSET` now overrides detection; 0/missing/garbage falls
  through to the system timezone. Existing installs keep their saved
  settings; fresh installs (and the 0.2.4 stopgap) detect correctly.

## [0.2.4] - 2027-01-01

Exchanges in this build: BINANCE + BYBIT + OKX (venue-switch gate,
confirmed by the owner 2027-01-01).

Linux installers (AppImage + .deb, x86_64, glibc >= 2.35) ship with this
release alongside the Windows MSI - built locally on WSL2, attached to
the same release by the publish step.

### Fixed

- **Auto SL/TP distance cap — negative stops on wide-ATR assets** (user
  report 2026-12-31, live binance ZEC 3d fire): the ATR volatility tilt is
  unbounded, so on a wide-ATR asset/timeframe the auto distance could exceed
  the entry price itself — ZEC's 3d fill (ATR ≈ 16% of price) produced
  `SL = −349` (undrawable, untriggerable) and TPs 2.3–2.6× off-chart, leaving
  the position with no stop and the chart showing nothing. Every auto
  distance is now capped at `MAX_AUTO_DIST_PCT` (half the reference price) in
  `price_utils.atr_level_distance`, and `stop_level` refuses a non-positive
  level outright. The documented asset table (BTC-class → micro-cap) is
  byte-identical — the cap only binds above ≈ 8.5% ATR% at default
  multipliers. The still-active hotkey fill path now logs its armed levels +
  engine ATR (it was silent; the re-pointed path always logged — the missing
  trace is what made this incident slow to diagnose).

## [0.2.3] - 2026-12-30

Exchanges in this build: BINANCE + BYBIT + OKX (venue-switch gate,
confirmed by the owner 2026-12-30).

Linux installers (AppImage + .deb, x86_64, glibc >= 2.35) ship with this
release alongside the Windows MSI - built locally on WSL2, attached to
the same release by the publish step.

### Added

- **License compliance pass (all distributables)**: a generated
  `THIRD-PARTY-LICENSES.md` (full license texts, de-duplicated, from the
  build venv's dist-info + hand-audited vendored assets) now ships inside
  every artifact - MSI, AppImage and .deb (also as
  `/usr/share/doc/earendel/copyright`) - and every build regenerates it,
  failing loudly if it is missing. The Linux chart backend switched from
  GPL-3 PyQt6 to **LGPL-3 PySide6** (Qt's official binding), so the
  proprietary Linux build is now distributable for free: Qt libraries stay
  dynamically linked and user-replaceable in the install, `QT_API` is
  pinned so the binding can never flip, and no app code changed (pywebview
  resolves the binding through qtpy). TradingView Lightweight Charts:
  attribution link satisfied by the footer credit, plus the NOTICE text
  and the Apache-2.0 §4(b) modification notice for the patched
  `lightweight-charts.js` (axis-clip fix) in the notices file and the JS
  header. Sound assets: sound3/sound4 attributed (CC BY 4.0, heyheytheree,
  Freesound); sound1/sound2 confirmed in-house synthesized sine beeps
  (FFT-verified) - no third-party license.
- **Venue switch (release gate)**: per-exchange enable/disable, so a build
  can ship a venue's full code (registry entry, adapter, creds plumbing)
  while exposing NOTHING of it. Three layers, winner first:
  `settings.json` `VENUES_ENABLED` (`{"bybit": false, ...}`) is the
  per-install runtime override that flips any venue WITHOUT a rebuild;
  `VENUE_SWITCH` at the top of `exchange_core.py` is the per-release
  config - the `master` flag is the one-flag "binance-only build" (expose
  only `keep`, the selective dict ignored while it's on) and the
  selective `venues` dict (`{'okx': False, ...}`) hides individual venues
  without hunting through the registry; `VenueSpec.enabled` remains the
  built-in default (the registry's "built + E2E-verified" state). Only
  known venues + real booleans count at every layer - a mangled config
  can't invent an exchange, and an empty/typo'd `keep` fails loud at boot
  instead of half-starting. `venue_enabled()` is the single gate every
  surface reads: no ccxt instance (`build_exchange` refuses), no topbar
  dropdown entry, no venue switch, no key save/restart into it -
  including crafted payloads. New boot gate `app._boot_venue_switch()`:
  a stale `VENUE` pointing at a switched-off exchange (the release case -
  users still had it active) falls back to the first enabled venue,
  persisted + logged loudly, BEFORE credential resolution; every venue
  switched off is a loud fatal (desktop alert, exit 1) instead of a
  half-start. `tests/test_venue_flags.py` pins the gate, all three
  layers + their precedence, the override persistence and every
  boot-repair path.
- **QUICK order keys**: mainframe-style composite keys collapse the
  `5 -> side -> type` NEW ORDER submenu walk into a single keystroke -
  `511` BUY LIMIT, `512` BUY MARKET, `521` SELL LIMIT, `522` SELL MARKET.
  The order itself goes through the same `trade.trade` path as the submenu
  walk, so the license and account-floor gates apply unchanged. The keys
  are deliberately unadvertised in the menu (like `9`/`0`).
- **Licensing phase 4 (polish + docs)**: README gets a "Licensing &
  trial" section (trial, expiry timeline, REDUCED cleanup, activation,
  record locations, author-side issuance tooling). Two new test suites
  close out the plan's test items: `tests/test_license_e2e.py` (the
  real `gen_keys` -> `issue_license` -> activate pipeline on a clean
  profile -> FULL, the FULL_WARN -> REDUCED -> LOCKED timeline, and
  renewal from LOCKED) and `tests/test_license_longsession.py` (the
  hourly re-check service fires `license_transition` LIVE on every
  boundary crossing and survives an internal licensing error).

### Fixed

- **First-run credentials dialog was binance-only**: after installation
  the exchange selector listed only BINANCE - the dropdown was hardcoded
  ("provisioned for more exchanges later") while the venue switch had
  already made binance + bybit + okx shippable, and the tkinter fallback
  had no selector at all. Both dialogs now offer every ENABLED venue in
  registry order (fail-safe: binance only if the registry is unreadable),
  with an OKX-only passphrase field wired end-to-end (validation, the
  encrypted per-venue store, and the boot session), venue-specific demo
  hints, and a refuse-to-save guard for switched-off venues. The post-
  launch topbar popup was already multi-venue - only the first-run
  surface lagged.
- **Grey chase lines froze at the fire price on okx/bybit** (user report
  2026-12-30, bybit: "chase lo lines dont move on chart ... lo moved to
  BBO on exchange - NOT visible on chart"). The order-side chase worked
  (the amend carried an explicit BBO price), but the CHART mirror never
  saw the new price: okx/bybit amend acks carry no price (bybit's is
  `{orderId, orderLinkId}` - live-verified), the WS amend event is a
  price-only change the stream dedupe swallowed, and the 10s REST refresh
  was the only corrector. The chase loop now STAMPS the price it sent into
  the mirror after every accepted amend (the venue set it exactly), so the
  line tracks the BBO every chase cycle like binance's; the same stamp
  covers the CLOSE-chase requeue, the bybit WS dedupe now keys on
  (status, cumExecQty, price) so genuine amend events reach the mirror,
  and the fire-path note gets the order's price/qty stamped (okx/bybit
  create acks carry neither - the line now lands within one updater cycle
  even with a silent stream). Two bybit-specific bugs fixed alongside:
  UUID orderIds crashed `int()` in `chase()` (-> the fill never removed
  the line, and the order-id-first mirror read silently degraded to the
  symbol mask on EVERY venue) and the race-recovery re-query was dead on
  bybit for the same reason.
- **ENTRY line appeared 10-20s after a fill on okx/bybit** (user report
  2026-12-30, bybit: fill lands, the position entry line shows up only
  after 10-20 seconds). Root cause, verified in `db_bybit.db`: the
  okx/bybit user streams never feed the futures position mirror (PLAN-
  MULTIVENUE decision #4) - every mirror row of the session carried
  `event_reason='REST_SYNC'` from `position_sync`'s 30s heal - and the
  post-fill bookkeeping polled exactly that stale mirror
  (`refresh_entry_after_fill` / `_bg_post_fire_read`), while the
  order-response preference path is gated to hedge mode AND bybit's
  amend ack carries no fill. The post-fire reads now go straight to the
  exchange (`tasks.rest_position` - the same source `position_sync`
  uses) and heal the mirror on the way, so the chart, the SL/TP engine
  and the bucket reconcile all see the fresh position within ~1s of the
  fill; the next `position_sync` cycle finds agreement and writes
  nothing. Binance keeps the stream-fed mirror path byte-identical.
  `tests/test_entry_instant.py` (18 tests) pins the reader's side
  semantics, the heal (stale/agreeing/flat-retirement), both call-site
  routings and the binance no-change guarantee.
- **SL line missing on LO fires (one-way accounts)** (user report
  2026-12-30, bybit: BTC/ETH LOs drew entry + chase + TP1/TP2 but NO
  SL). The `set_solo_levels` auto-SL branch read the side's RAW
  `entry` - blank at fire time: the hotkey path books its entry only
  after the fill (`refresh_entry_after_fill` writes `solo_price`/
  `TOTALPOS`; `load_side` writes the side entry at the END of the same
  call), so `stop_level(None)` returned None while TP1/TP2 (live-price
  based) survived - and the reconcile adopt never healed it (the side
  is already `active` by adoption, so its `newly_open` level fill
  skips). The auto branch now uses the same `entry_ref` chain the
  override branch falls back to (account entry -> side entry -> live
  price): a resting LO gets its ATR default off the fire-time price.
  The binance hedge path (which writes the entry before the call) is
  unchanged. `tests/test_solo_levels_sl.py` (5 tests) pins the new
  default, the entry/solo_price anchors and that an existing SL is
  never overwritten.
- **Market-order ENTRY line 30s-1min after the fill (one-way accounts)**
  (user report 2026-12-30, bybit: DOGE/CC market orders). A one-way
  market fire is NOT booked off the order response - `_book_manual_order`
  defers one-way netting to the reconcile (a reduceOnly close is
  indistinguishable in the response, and bybit's ack carries no fill
  data at all) - so the booking path IS the `sequence()` reconcile
  adopt, and it read the position MIRROR, which on stream-less venues
  heals only on `position_sync`'s 30s cycle. The adopt now reads the
  exchange position directly each cycle on okx/bybit
  (`_read_positions_rest`, symbol-filtered - the same source the
  close-path REST probe uses; a failed read still skips and never
  retires a live side), so the side adopts (and its default levels
  attach) within ~1s of the fill. Binance keeps the stream-fed mirror
  path byte-identical. 3 new tests in `tests/test_entry_instant.py`
  (REST adoption + levels + persist, binance mirror unchanged,
  read-failure skip).
- **Menu 8's pnl column never showed on OKX either** (user report
  2026-12-30): OKX has no per-fill WS - its fill events are synthesised
  from the orders channel (accFillSz deltas) and carry no realized pnl.
  But the REST fills feed DOES: live-verified 2026-12-30
  (`tmp/probe_okx_pnl.py`), `/trade/fills` carries `fillPnl` per fill.
  The okx adapter now answers a new `fill_pnl_for` hook (BaseAdapter
  default None): one cached fills fetch per orderId, the event's fill
  delta matched against the rows' `fillSz` (first unconsumed), a miss
  refetches once and then gives up - blank, never a wrong number. The
  orders loop attaches it to the event as `rp` before the sinks, so
  `static.FUTURES_TRADES` -> `realized_profit` carries it into menu 8.
  SPOT rows stay blank (binance's spot rows are too). Pinned by 8 tests
  (`tests/test_venue_okx.py` OkxFillPnlTests +
  `tests/test_venue_user_data.py` FillPnlEnrichWiringTests).
- **Order-size banner blank on OKX (511/512/521/522)** (user report
  2026-12-30: `MIN TRADE 0 USDT / MIN ORDER SIZE - / MAX ORDER SIZE -
  (no filters)`): two unit/shape gaps compounded. (1) OKX publishes NO
  notional floor - `minSz` is a QUANTITY floor - so `MIN_TOTAL` stayed 0
  and every derived row collapsed to dashes. (2) Swap `lotSz`/`minSz`/
  `maxLmtSz` are in CONTRACT units (`ctVal=0.01` BTC, live-verified via
  `tmp/probe_okx_instruments.py`) while the app contract is base units
  everywhere - the raw normaliser handed the order flow a 100x-too-coarse
  qty grid. The okx normaliser now converts the LOT filter contract->base
  via `ctVal` (SPOT rows untouched), and `trade._print_order_size_limits`
  takes the LOT_SIZE `minQty`/`maxQty` as a quantity floor/cap: MIN ORDER
  SIZE = the floor, MIN TRADE = the notional it represents at the live
  price (`(min sz)`), MAX = the buying power floored to the grid, capped
  by the symbol max. Binance's notional path is byte-for-byte unchanged
  (its LOT minQty is usually 0). Pinned in `tests/test_order_size_limits.py`
  + `tests/test_venue_okx.py`.
- **Menu 8's pnl column never showed on bybit** (user report 2026-12-30):
  the futures trade log's realized-profit column reads `realized_profit`,
  populated from the binance `rp` key - which only the binance stream
  natively carries. Bybit's `norm_fill_events` synthesised the fill event
  without it, so every row's pnl was blank. The v5 WS execution stream
  (the only feed - the REST execution/list does NOT carry it) has `execPnl`
  ("Profit and Loss for each close position execution", bybit docs; `0` on
  open fills): it now maps to `rp` on linear fill events. SPOT ticketInfo
  rows have no PnL field and stay blank (binance's spot rows are blank
  there too). OKX still cannot show per-fill pnl - its order events carry
  no realized-profit field (positions channel only). Pinned by 3 tests in
  `tests/test_venue_user_data.py`.
- **Dragged SL snapped back to its old price** (user report 2026-12-30:
  after the fill, moving the newly created SL "moves .. .then returns to
  the original price it was set at"). The `sequence()` reconcile loop
  snapshots the sides at the top of its cycle, reads the position (a REST
  round-trip on stream-less venues), then writes the SNAPSHOT back
  UNCONDITIONALLY (`_store_side`) every cycle - a drag landing inside
  that ~1s window (`on_side_line_moved` -> `load_side` writes the side
  state) was silently reverted and the chart redraw snapped the line
  back. The store now re-syncs the user-owned fields (SL/TP1/TP2/TPS)
  from the LIVE side state - adopt keeps owning active/qty/entry/
  closed_at (the exchange's truth, read this cycle), a mid-cycle write
  always wins. Repro-pinned both ways in `tests/
  test_solo_levels_sl.py` (the drag-mid-cycle test fails without the
  guard: 46748.2 != 48524.6). `[sl-drag]` activity.log lines trace
  every side-level drag (target, path, price) and every near-miss the
  guard caught.
- **Chase-line "does not display at all" on bybit - runtime diagnostics**
  (user report 2026-12-30): the full fire->mirror->updater chain was
  reproduced offline on the bybit shapes (create/amend acks, UUID
  orderIds, REST seed) and draws correctly in every seed scenario, so
  the failure is runtime-only. One-shot `[chase-line]` diagnostics in
  `tmp/activity.log` make the next live test self-explanatory: the fire
  path logs its mirror note (key/price/qty), the stream sink logs every
  mirror pop with its status (a premature pop shows up as a
  CANCELED/REJECTED before the fill), and the updater logs one compact
  heartbeat per REST-seed cycle - `mirror=N seed=M pruned=P drew=D
  t=Xs` - whenever an order is on the active symbol's book, the seed
  failed, a prune happened or a cycle ran slow (>5s). A new
  integration test (`BybitChaseLineSurvivalTests`) pins the two halves
  of the chain TOGETHER for the first time (fire note -> TTL seed ->
  draw -> amend price -> fill removal), including the empty-seed prune
  hazard.
- **`lic` panel invisible in muted builds**: the license
  status/activation panel printed through `vprint` (muted by default -
  frozen builds have no VERBOSE switch), so a REDUCED/LOCKED user saw a
  blank panel and could not read their machine id to request a key. The
  recovery path now prints via `static.show` like every other license
  banner.

## [0.2.2] - 2026-12-25

### Fixed

- **Watermark stacking**: the 0.2.1 DOM-overlay watermark painted IN FRONT of
  everything (candles, topbar) on both platforms - the overlay div sat above
  the chart canvases with an opaque background (the blanket
  `div{background:#0d1218!important}` rule). The chart canvas background is
  now transparent and the overlay drops to z-index 0 with a forced
  transparent background: the text renders in the background layer, behind
  the grid and candles, on top of the shared app background.

## [0.2.1] - 2026-12-25

### Fixed

- **Chart watermark on Linux**: the lwc canvas watermark plugin renders on
  Windows but silently drops out under QtWebEngine-on-Linux (missing on
  Fedora and Ubuntu builds, present on Windows with identical assets). The
  watermark is now a DOM overlay (`Bridge.setWatermark`, `.wm-overlay`) -
  plain text, renders identically on every platform. The mirror chart's
  creation-time canvas watermark was replaced by the same mechanism.

### Changed

- **Indicator rollup remembers its state**: collapsing the indicator/
  parameter rows (^/v arrow) in a chart now persists across single<->quad
  view switches (keyed by panel tag in localStorage) instead of reopening
  when you come back to quad view.

## [0.2.0] - 2026-12-25

The ccxt migration (PLAN.md steps 1-6): the exchange engine under the
trading terminal is now ccxt / ccxt.pro. Same terminal, same features,
new engine — and the foundation for multi-exchange support.

### Changed

- **Exchange engine: python-binance → ccxt / ccxt.pro.** Every REST
  verb, market-data feed and private user stream rides ccxt's exchange
  abstraction. python-binance is fully removed (Pipfile, every import,
  the packaged venv); `import binance` no longer resolves.
- **Trading verbs** route through an `orders.py` shim that keeps the
  python-binance names/kwargs over ccxt's implicit native API methods —
  endpoints, params and raw responses are unchanged, so every handler
  arm and response parse kept working untouched.
- **Private streams** are ccxt.pro `watch_orders` + `watch_balance`
  watchers (self-healing listenKey). The event-driven `exl_orders`
  mirror, all SQLite schemas and the DF accumulators are unchanged —
  every event carries the raw native payload.
- **Demo mode** is Binance Demo Trading (demo-api / demo-fapi /
  demo-stream hosts) — the exact semantics python-binance's `demo=True`
  had, NOT the legacy testnet hosts.
- **Errors:** `MigrationAPIException` is standalone and reproduces the
  python-binance exception contract itself (`APIError(code=...): ...`
  string shape, `.code`, `.message`) — the ~45 handler arms and the
  string checks (`"Order does not exist" in str(e)` and friends) keep
  matching.
- **Startup:** the ccxt warm-up (`exchange_core.warm`) is now the ONE
  startup connection — bounded, retried, loud (the python-binance
  AsyncClient lifecycle, including its bounded connect block, is gone).

### Added

- **`exchange_core.py` venue registry** — the multi-exchange
  foundation: adding BYBIT / OKX / VALR etc. is a one-entry addition
  (sandbox/demo modes, symbol converters, per-venue notes);
  `static.EXCHANGE` selects the active venue. Full multi-exchange
  wiring (unified DB schema, capability gating, venue loop) is phase 2.
- **`feeds.py`** — public market-data adapters: REST verbs on ccxt
  implicit native methods, the raw combined all-market ticker streams,
  and the multiplexed kline feed (ccxt.pro watch_ohlcv + the raw
  TRADFI-contract fallback), re-emitting the exact envelopes the
  strategy receiver already consumes.
- **`sign_tradfi_perps_agreement.py`** now rides ccxt (ad-hoc signed
  POST — ccxt has no implicit method for `fapi/v1/stock/contract`);
  the `--demo` / `--testnet` / `--recv-window` CLI is unchanged.

### Build

- First frozen build carrying ccxt: the Nuitka build bundles the whole
  ccxt package (`--include-package=ccxt`) — ccxt is pure-python, but
  its exchange classes and aiohttp backend resolve lazily at runtime,
  so static analysis cannot be trusted to find them all.

## [0.1.17] - 2026-12-23

- Trading is fully concurrent now: hotkey trades (33/22 families) on any
  quad, background `lo` trigger entries and SL/TP closes all run in
  parallel as background tasks - the menu stays responsive and one
  symbol's chase never freezes another symbol's fire or the terminal.
- Multiple `lo` triggers activate at the same time - on the same symbol
  or across symbols - instead of queueing behind each other's chases.
- SL/TP closes can NEVER be delayed by a pending entry order: in volatile
  or trending markets an entry limit may chase for seconds or minutes,
  and a position's stop/target now fires on time regardless.
- Auto SL/TP levels are computed from the FIRED symbol's own ATR:
  firing on a passive symbol (or mid symbol-switch) can no longer arm
  levels off whatever chart happens to be displayed.
- Background trades no longer scribble over the terminal - fills, chase
  progress and results stay out of your face (mid-`lo`-dialog included).
  Every outcome is written to `tmp/activity.log` instead: presses,
  exchange rejections, fills, bucket bookkeeping and armed levels.
- TRANSACTIONS view (menu 8) is paged with a stationary header: a chase
  of ~60 partial fills can no longer bury recent closes - page with
  enter/n and p, jump to the end (q quits), and the newest transactions
  always show, even if they stream in while you're paging.
- A trade that outlives a symbol switch (you jump away mid-chase) is
  booked into the FIRED symbol's bucket with its own levels, so jumping
  back restores the position whole.
- Fix: hotkey trades on symbols with tight leverage/position limits now
  report the exchange's rejection reason in the log instead of failing
  silently.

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
