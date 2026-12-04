# Four-hour pivot watch

Checked **2026-12-05 04:30:01 +08** / 2026-12-04 20:30:01 UTC.

## BTCUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3ABTCUSDT&interval=240)

Shadow research: **WAIT / WATCHING — WAIT_FOR_NEW_BREAKOUT**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / WATCHING — RANGE_CHANGED**. No order or fill.

Completed-candle state: **bearish**. Baseline only; no historical entry emitted.

| Market data | Value |
|---|---|
| Latest completed 4H close | 48,786.33 |
| Previous completed close | 51,145.50 |
| Close time | 2026-12-05 04:00:00 +08 / 2026-12-04 20:00:00 UTC |
| Current price | 47,811.36 at 2026-12-04 20:30:02 UTC |
| Range low / high | 47,710.30 / 54,574.01 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 55,059.75, then a later completed retest and hold | 60,019.50 / 64,979.25 |
| Sell/exit long | Completed 4H close below 55,059.75 after a bullish setup | — |
| Short entry | New 4H cross below 50,100.00, then a later completed retest and rejection | 45,140.25 / 40,180.50 |
| Buy/exit short | Completed 4H close above 50,100.00 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

That read is now wrong: the latest 4H close fell below 50855 and the lower pivot, so the earlier hold did not last. Bias is bearish; price closed at 48786 and trades near 47811, below the 50100 lower pivot, confirming downside pressure. Key levels: 50100 as resistance and 55059 as upper pivot; 45140 is the next bearish target zone. Risk: a reclaim and hold above 50100 would neutralize bearish view.

Auto re-baseline: price drifted >3% beyond the frozen pivot
Baseline established; existing price state is not a newly observed signal

Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=BTCUSDT)

## ETHUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H bearish but 1H trend↓ but momentum↑

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3AETHUSDT&interval=240)

Shadow research: **WAIT / REJECTED — QUOTE_WRONG_SIDE**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,548.71 |
| Previous completed close | 1,557.19 |
| Close time | 2026-12-05 04:00:00 +08 / 2026-12-04 20:00:00 UTC |
| Current price | 1,517.48 at 2026-12-04 20:30:04 UTC |
| Range low / high | 1,513.05 / 1,665.00 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 1,698.48, then a later completed retest and hold | 1,829.30 / 1,960.12 |
| Sell/exit long | Completed 4H close below 1,698.48 after a bullish setup | — |
| Short entry | New 4H cross below 1,567.66, then a later completed retest and rejection | 1,436.84 / 1,306.02 |
| Buy/exit short | Completed 4H close above 1,567.66 after a bearish setup | — |

Tracked setup: **SELL**, first confirmed 2026-12-04 08:00:00 UTC. Invalidation: completed close above 1,567.66.
Retest: confirmed on a later completed bar at 2026-12-04 12:00:00 UTC; this is not a promise of a current fill.

### AI analysis

Prior read was right: bearish bias held and price moved further below the pivot. Latest 4H close 1548.71 and quote 1517.48 keep action under 1567.66, so seller pressure persists without fresh confirmation. Key levels: 1567.66 invalidation, then 1698.48; bearish zone starts near 1436.84. Risk: a completed 4H close above 1567.66 flips the view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

SIGNAL: BUY
ACTION NOW: WAIT—DO NOT CHASE

**COMBINED (4H + 1H): BUY** — 4H bullish + 1H trend↑ + momentum↑, no gap overhead

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. No order or fill.

Completed-candle state: **bullish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,784.47 |
| Previous completed close | 3,732.86 |
| Close time | 2026-12-05 04:00:00 +08 / 2026-12-04 20:00:00 UTC |
| Current price | 3,782.15 at 2026-12-04 20:30:06 UTC |
| Range low / high | 3,630.72 / 3,789.51 |

Range definition: Last six completed 4H candles, 2026-12-03T20:00:00Z to 2026-12-04T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,778.11, then a later completed retest and hold | 3,918.39 / 4,058.68 |
| Sell/exit long | Completed 4H close below 3,778.11 after a bullish setup | — |
| Short entry | New 4H cross below 3,637.82, then a later completed retest and rejection | 3,497.53 / 3,357.24 |
| Buy/exit short | Completed 4H close above 3,637.82 after a bearish setup | — |

Tracked setup: **BUY**, first confirmed 2026-12-04 20:00:00 UTC. Invalidation: completed close below 3,778.11.
Retest: not yet confirmed on a later completed bar.

Events processed this run:
- BUY at 2026-12-04 20:00:00 UTC, close 3,784.47

### AI analysis

Previous read was right on firming but now stale on confirmation: the completed 4H close is above 3778.105. Bias is constructive, though the quote sits only slightly above that pivot, so this is an unretested breakout rather than a clean trend signal. Key levels remain 3778.105 and 3637.815. Risk: a completed 4H close back below 3778.105 invalidates the tilt.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / INVALIDATED — SETUP_INVALIDATED**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / REJECTED — QUOTE_WRONG_SIDE**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 83.84 |
| Previous completed close | 82.94 |
| Close time | 2026-12-05 04:00:00 +08 / 2026-12-04 20:00:00 UTC |
| Current price | 83.85 at 2026-12-04 20:30:11 UTC |
| Range low / high | 82.40 / 85.35 |

Range definition: Last six completed 4H candles, 2026-12-03T20:00:00Z to 2026-12-04T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 88.00, then a later completed retest and hold | 92.42 / 96.83 |
| Sell/exit long | Completed 4H close below 88.00 after a bullish setup | — |
| Short entry | New 4H cross below 83.58, then a later completed retest and rejection | 79.16 / 74.74 |
| Buy/exit short | Completed 4H close above 83.58 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

Events processed this run:
- EXIT_SHORT at 2026-12-04 20:00:00 UTC, close 83.84

### AI analysis

That bearish read is now wrong: latest completed 4H close is above 83.578, invalidating it. Updated bias is neutral; completed close 83.838 is above lower pivot but 1H entry says WAIT, so confirmation is lacking. Key levels: 83.578 support/invalidation, 87.997 upside pivot, 79.159 below. Risk: a completed 4H close back below 83.578 would revive bearish pressure.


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

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 7,298.10 |
| Previous completed close | 7,311.90 |
| Close time | 2026-12-05 04:00:00 +08 / 2026-12-04 20:00:00 UTC |
| Current price | 7,283.35 at 2026-12-04 20:30:12 UTC |
| Range low / high | 7,287.10 / 7,414.20 |

Range definition: Last six completed 4H candles, 2026-12-03T20:00:00Z to 2026-12-04T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was right: neutrality held and price stayed inside the frozen pivots. Updated read: bias remains neutral; softer 4H close and quote leave price mid-range with no confirmation. Key levels are 7426.4 upside and 7130.2 downside. Risk is false-break chop; a decisive 4H close outside either pivot would invalidate neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
