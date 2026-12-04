# Four-hour pivot watch

Checked **2026-12-05 00:30:01 +08** / 2026-12-04 16:30:01 UTC.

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
| Latest completed 4H close | 51,145.50 |
| Previous completed close | 51,118.59 |
| Close time | 2026-12-05 00:00:00 +08 / 2026-12-04 16:00:00 UTC |
| Current price | 51,028.02 at 2026-12-04 16:30:02 UTC |
| Range low / high | 50,100.00 / 54,574.01 |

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

### AI analysis

Previous read was right: price and 4H close stayed above 50855, with no confirmed setup. Updated read: bias remains neutral/mildly bullish but momentum is weak; latest 4H close was slightly above prior and current quote sits just above support. Key levels: 50855 support, 60199 resistance. Risk: a completed 4H close below 50855 invalidates the tilt.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=BTCUSDT)

## ETHUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3AETHUSDT&interval=240)

Shadow research: **WAIT / REJECTED — QUOTE_WRONG_SIDE**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,557.19 |
| Previous completed close | 1,567.23 |
| Close time | 2026-12-05 00:00:00 +08 / 2026-12-04 16:00:00 UTC |
| Current price | 1,559.42 at 2026-12-04 16:30:04 UTC |
| Range low / high | 1,534.68 / 1,665.00 |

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

That read was right: a 4H close below 1567.66 now confirms the cautious-bearish stance. Bias remains bearish; latest close 1557.19 and quote 1559.42 are below the pivot, keeping seller pressure but confirmation is still pending. Watch 1567.66 and 1698.48; bearish target zone starts near 1436.84. Risk: completed 4H close above 1567.66 invalidates.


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
| Latest completed 4H close | 3,732.86 |
| Previous completed close | 3,655.93 |
| Close time | 2026-12-05 00:00:00 +08 / 2026-12-04 16:00:00 UTC |
| Current price | 3,754.12 at 2026-12-04 16:30:09 UTC |
| Range low / high | 3,630.72 / 3,768.45 |

Range definition: Last six completed 4H candles, 2026-12-03T16:00:00Z to 2026-12-04T16:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,778.11, then a later completed retest and hold | 3,918.39 / 4,058.68 |
| Sell/exit long | Completed 4H close below 3,778.11 after a bullish setup | — |
| Short entry | New 4H cross below 3,637.82, then a later completed retest and rejection | 3,497.53 / 3,357.24 |
| Buy/exit short | Completed 4H close above 3,637.82 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous read was right: support held and price firmed without confirming a breakout. Bias stays neutral-to-mildly constructive; the latest 4H close is above the lower pivot and the quote is closer to, but still below, the upper pivot. Key levels: 3637.815 support, 3778.105 resistance. Risk: a completed 4H close below 3637.815 would invalidate the constructive tilt.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / RETEST_PENDING — WAIT_FOR_RETEST**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 82.94 |
| Previous completed close | 83.02 |
| Close time | 2026-12-05 00:00:00 +08 / 2026-12-04 16:00:00 UTC |
| Current price | 83.43 at 2026-12-04 16:30:15 UTC |
| Range low / high | 82.40 / 86.94 |

Range definition: Last six completed 4H candles, 2026-12-03T16:00:00Z to 2026-12-04T16:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

### AI analysis

Previous read was broadly right: 4H closes stayed below 83.578. Updated: bias remains bearish, though the quote has rebounded toward the lower pivot and retest is unconfirmed. Key levels: 83.578 is retest/invalidation; below it watch 79.159 then 74.740, with 87.997 the larger upside pivot. Risk: a completed 4H close above 83.578 invalidates the bearish view.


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
| Latest completed 4H close | 7,311.90 |
| Previous completed close | 7,362.00 |
| Close time | 2026-12-05 00:00:00 +08 / 2026-12-04 16:00:00 UTC |
| Current price | 7,325.65 at 2026-12-04 16:30:18 UTC |
| Range low / high | 7,301.40 / 7,423.60 |

Range definition: Last six completed 4H candles, 2026-12-03T16:00:00Z to 2026-12-04T16:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Broadly right: price stayed inside the frozen range and neutrality held, though the latest 4H close softened. Bias remains neutral; the 4H close at 7311.9 and quote near 7325.7 are still mid-range with no decisive break. Key levels: 7426.4 upside, 7130.2 downside. Risk is false-break chop; a decisive 4H close outside either level invalidates neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
