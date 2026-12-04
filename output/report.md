# Four-hour pivot watch

Checked **2026-12-04 20:30:01 +08** / 2026-12-04 12:30:01 UTC.

## BTCUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3ABTCUSDT&interval=240)

Shadow research: **WAIT / INVALIDATED — SETUP_INVALIDATED**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / INVALIDATED — SETUP_INVALIDATED**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 51,118.59 |
| Previous completed close | 50,624.86 |
| Close time | 2026-12-04 20:00:00 +08 / 2026-12-04 12:00:00 UTC |
| Current price | 52,297.86 at 2026-12-04 12:30:02 UTC |
| Range low / high | 50,100.00 / 55,059.75 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 60,199.28, then a later completed retest and hold | 69,543.56 / 78,887.84 |
| Sell/exit long | Completed 4H close below 60,199.28 after a bullish setup | — |
| Short entry | New 4H cross below 50,855.00, then a later completed retest and rejection | 41,510.72 / 32,166.44 |
| Buy/exit short | Completed 4H close above 50,855.00 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

Events processed this run:
- EXIT_SHORT at 2026-12-04 12:00:00 UTC, close 51,118.59

### AI analysis

Previous read was wrong: latest completed 4H close is above 50855, invalidating the bearish view. The failed breakdown shifts bias to neutral/mildly bullish; price holds above the reclaimed 50855 pivot and stays well below 60199. Key levels: 50855 support/reclaimed pivot, 60199 resistance. Risk: a completed 4H close back below 50855 would invalidate the neutral/bullish tilt.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=BTCUSDT)

## ETHUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H bearish but 1H trend↓ + momentum↓ but support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3AETHUSDT&interval=240)

Shadow research: **WAIT / REJECTED — QUOTE_WRONG_SIDE**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,567.23 |
| Previous completed close | 1,547.51 |
| Close time | 2026-12-04 20:00:00 +08 / 2026-12-04 12:00:00 UTC |
| Current price | 1,590.00 at 2026-12-04 12:30:04 UTC |
| Range low / high | 1,496.87 / 1,665.00 |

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

Events processed this run:
- RETEST_CONFIRMED at 2026-12-04 12:00:00 UTC, close 1,567.23

### AI analysis

Previous bearish read was broadly right, but the reclaim above the lower pivot weakens it. Bias is now cautiously bearish: latest 4H close 1567.23 is just below 1567.66, while quote 1590 is above, so no fresh downside confirmation. Key levels: 1567.66 and 1698.48; bearish target zone begins near 1436.84. Risk: a completed 4H close above 1567.66 invalidates the view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / INVALIDATED — SETUP_INVALIDATED**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / INVALIDATED — SETUP_INVALIDATED**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,655.93 |
| Previous completed close | 3,630.97 |
| Close time | 2026-12-04 20:00:00 +08 / 2026-12-04 12:00:00 UTC |
| Current price | 3,645.98 at 2026-12-04 12:30:08 UTC |
| Range low / high | 3,630.72 / 3,778.11 |

Range definition: Last six completed 4H candles, 2026-12-03T12:00:00Z to 2026-12-04T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,778.11, then a later completed retest and hold | 3,918.39 / 4,058.68 |
| Sell/exit long | Completed 4H close below 3,778.11 after a bullish setup | — |
| Short entry | New 4H cross below 3,637.82, then a later completed retest and rejection | 3,497.53 / 3,357.24 |
| Buy/exit short | Completed 4H close above 3,637.82 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

Events processed this run:
- EXIT_SHORT at 2026-12-04 12:00:00 UTC, close 3,655.93

### AI analysis

Previous read was wrong: completed 4H close 3655.925 is above 3637.815, invalidating the bearish tone. Updated bias is neutral-to-mildly constructive: price reclaimed the lower pivot but no setup confirms momentum. Key levels: 3637.815 and 3778.105. Risk: a completed 4H close below 3637.815 would invalidate the constructive tilt and restore bearish range risk.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

SIGNAL: SELL
ACTION NOW: WAIT—DO NOT CHASE

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 83.02 |
| Previous completed close | 84.25 |
| Close time | 2026-12-04 20:00:00 +08 / 2026-12-04 12:00:00 UTC |
| Current price | 82.81 at 2026-12-04 12:30:07 UTC |
| Range low / high | 83.00 / 86.94 |

Range definition: Last six completed 4H candles, 2026-12-03T12:00:00Z to 2026-12-04T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 88.00, then a later completed retest and hold | 92.42 / 96.83 |
| Sell/exit long | Completed 4H close below 88.00 after a bullish setup | — |
| Short entry | New 4H cross below 83.58, then a later completed retest and rejection | 79.16 / 74.74 |
| Buy/exit short | Completed 4H close above 83.58 after a bearish setup | — |

Tracked setup: **SELL**, first confirmed 2026-12-04 12:00:00 UTC. Invalidation: completed close above 83.58.
Retest: not yet confirmed on a later completed bar.

Events processed this run:
- SELL at 2026-12-04 12:00:00 UTC, close 83.02

### AI analysis

Previous read was right to wait; the completed 4H close now confirms the bearish drift. Bias is bearish, with price below the 83.578 lower pivot after a run of lower closes. That pivot is now the retest level; failure to reclaim keeps focus on 79.159, while 87.997 is the larger invalidation. Risk: a 4H close back above 83.578 signals a false breakdown.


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
| Latest completed 4H close | 7,362.00 |
| Previous completed close | 7,323.80 |
| Close time | 2026-12-04 20:00:00 +08 / 2026-12-04 12:00:00 UTC |
| Current price | 7,367.50 at 2026-12-04 12:30:17 UTC |
| Range low / high | 7,305.80 / 7,423.60 |

Range definition: Last six completed 4H candles, 2026-12-03T12:00:00Z to 2026-12-04T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

That read was right that neutrality held, though the latest completed 4H close has firmed inside the range. Bias remains neutral; price is still between the frozen pivots and no confirmed break has occurred. Watch 7426.4 as the immediate upside test and 7130.2 as downside risk. A decisive close outside either would invalidate neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
