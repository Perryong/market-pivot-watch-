# Four-hour pivot watch

Checked **2026-12-10 23:30:01 +08** / 2026-12-10 15:30:01 UTC.

## BTCUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3ABTCUSDT&interval=240)

Shadow research: **WAIT / WATCHING — WAIT_FOR_NEW_BREAKOUT**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / WATCHING — RANGE_CHANGED**. No order or fill.

Completed-candle state: **neutral**. No new 4H candle since the previous check.

| Market data | Value |
|---|---|
| Latest completed 4H close | 48,240.18 |
| Previous completed close | 48,477.46 |
| Close time | 2026-12-10 20:00:00 +08 / 2026-12-10 12:00:00 UTC |
| Current price | 47,584.09 at 2026-12-10 15:30:02 UTC |
| Range low / high | 47,350.00 / 51,100.24 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 53,637.54, then a later completed retest and hold | 65,275.08 / 76,912.62 |
| Sell/exit long | Completed 4H close below 53,637.54 after a bullish setup | — |
| Short entry | New 4H cross below 42,000.00, then a later completed retest and rejection | 30,362.46 / 18,724.92 |
| Buy/exit short | Completed 4H close above 42,000.00 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous read was mostly right on neutrality but wrong that quote held above the latest 4H close. Bias remains neutral; quote has slipped below the latest 4H close yet is still far inside frozen pivots, so range rotation persists. Key levels: 42000 and 53637.54, with 48240.18 as near-term reference. Risk: a completed 4H close outside either pivot invalidates neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=BTCUSDT)

## ETHUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3AETHUSDT&interval=240)

Shadow research: **WAIT / INVALIDATED — SETUP_INVALIDATED**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / INVALIDATED — SETUP_INVALIDATED**. No order or fill.

Completed-candle state: **neutral**. No new 4H candle since the previous check.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,472.79 |
| Previous completed close | 1,481.61 |
| Close time | 2026-12-10 20:00:00 +08 / 2026-12-10 12:00:00 UTC |
| Current price | 1,456.74 at 2026-12-10 15:30:04 UTC |
| Range low / high | 1,446.35 / 1,541.74 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 1,627.41, then a later completed retest and hold | 1,954.82 / 2,282.23 |
| Sell/exit long | Completed 4H close below 1,627.41 after a bullish setup | — |
| Short entry | New 4H cross below 1,300.00, then a later completed retest and rejection | 972.59 / 645.18 |
| Buy/exit short | Completed 4H close above 1,300.00 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous read was right: neutrality held and price stayed inside the frozen range. Updated read: bias remains neutral; the latest 4H close softened and quote sits below it, but both remain mid-range with no pivot break and 1H still invalidated. Key levels: 1300.0 and 1627.41. Risk: whipsaw; a completed 4H close outside either level would invalidate neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H bullish but 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. No order or fill.

Completed-candle state: **bullish**. No new 4H candle since the previous check.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,781.57 |
| Previous completed close | 3,766.09 |
| Close time | 2026-12-10 20:00:00 +08 / 2026-12-10 12:00:00 UTC |
| Current price | 3,749.17 at 2026-12-10 15:30:10 UTC |
| Range low / high | 3,717.66 / 3,854.38 |

Range definition: Last six completed 4H candles, 2026-12-09T12:00:00Z to 2026-12-10T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,778.11, then a later completed retest and hold | 3,918.39 / 4,058.68 |
| Sell/exit long | Completed 4H close below 3,778.11 after a bullish setup | — |
| Short entry | New 4H cross below 3,637.82, then a later completed retest and rejection | 3,497.53 / 3,357.24 |
| Buy/exit short | Completed 4H close above 3,637.82 after a bearish setup | — |

Tracked setup: **BUY**, first confirmed 2026-12-10 12:00:00 UTC. Invalidation: completed close below 3,778.11.
Retest: not yet confirmed on a later completed bar.

### AI analysis

Previous read was only partly right: the 4H close held above 3778.105, but the quote has since slipped below it. Bias stays cautiously bullish on the completed-candle basis, but no retest confirmation and price below the pivot weaken near-term action. Key levels: 3778.105 support/invalidation, 3918.395 upside target, 3637.815 lower pivot. Risk: a completed 4H close below 3778.105 invalidates the bullish view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H bearish but 1H trend↓ but momentum↑

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / REJECTED — ATR_UNAVAILABLE**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. No new 4H candle since the previous check.

| Market data | Value |
|---|---|
| Latest completed 4H close | 82.80 |
| Previous completed close | 82.59 |
| Close time | 2026-12-10 20:00:00 +08 / 2026-12-10 12:00:00 UTC |
| Current price | 82.50 at 2026-12-10 15:30:13 UTC |
| Range low / high | 81.71 / 83.88 |

Range definition: Last six completed 4H candles, 2026-12-09T12:00:00Z to 2026-12-10T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 88.00, then a later completed retest and hold | 92.42 / 96.83 |
| Sell/exit long | Completed 4H close below 88.00 after a bullish setup | — |
| Short entry | New 4H cross below 83.58, then a later completed retest and rejection | 79.16 / 74.74 |
| Buy/exit short | Completed 4H close above 83.58 after a bearish setup | — |

Tracked setup: **SELL**, first confirmed 2026-12-07 16:00:00 UTC. Invalidation: completed close above 83.58.
Retest: confirmed on a later completed bar at 2026-12-07 20:00:00 UTC; this is not a promise of a current fill.

### AI analysis

Previous read was right: no completed 4H close above 83.578 and bearish structure held. Updated bias stays bearish; latest 4H close 82.803 and quote 82.505 remain below the lower pivot, so pressure is intact but no new signal. Key levels: 83.578 invalidation; downside refs 79.159 and 74.740. Risk: a completed 4H close above 83.578 negates the bearish view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## SPX500

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3ASPX500USD&interval=240)

Shadow research: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / WATCHING — HOURLY_HISTORY_GAP**. No order or fill.

Completed-candle state: **neutral**. No new 4H candle since the previous check.

| Market data | Value |
|---|---|
| Latest completed 4H close | 7,218.00 |
| Previous completed close | 7,214.40 |
| Close time | 2026-12-10 20:00:00 +08 / 2026-12-10 12:00:00 UTC |
| Current price | 7,153.30 at 2026-12-10 15:30:16 UTC |
| Range low / high | 7,131.50 / 7,296.60 |

Range definition: Last six completed 4H candles, 2026-12-09T12:00:00Z to 2026-12-10T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 7,426.40, then a later completed retest and hold | 7,722.60 / 8,018.80 |
| Sell/exit long | Completed 4H close below 7,426.40 after a bullish setup | — |
| Short entry | New 4H cross below 7,130.20, then a later completed retest and rejection | 6,834.00 / 6,537.80 |
| Buy/exit short | Completed 4H close above 7,130.20 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous read remains right: price is still inside frozen pivots and below midpoint. Neutral/rangebound bias persists; latest 4H close 7218.0 and quote 7153.3 are inside 7130.2-7426.4, closer to lower pivot but no confirmed break. Key levels: 7130.2 and 7426.4. Risk: a decisive 4H close outside either invalidates the neutral view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
