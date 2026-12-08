# Four-hour pivot watch

Checked **2026-12-08 20:30:01 +08** / 2026-12-08 12:30:01 UTC.

## BTCUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3ABTCUSDT&interval=240)

Shadow research: **WAIT / WATCHING — WAIT_FOR_NEW_BREAKOUT**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / WATCHING — RANGE_CHANGED**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 47,874.96 |
| Previous completed close | 47,614.38 |
| Close time | 2026-12-08 20:00:00 +08 / 2026-12-08 12:00:00 UTC |
| Current price | 47,840.01 at 2026-12-08 12:30:02 UTC |
| Range low / high | 46,066.66 / 48,266.67 |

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

Previous read was right: neutrality held and no breakout occurred. Updated read: bias remains neutral; the latest 4H close edged higher but stays mid-range between the frozen pivots, so no confirmation. Key levels are 42000 and 53637.54. Risk: a completed 4H close below 42000 would invalidate neutrality, while upside confirmation needs a close above 53637.54.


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

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,458.57 |
| Previous completed close | 1,442.07 |
| Close time | 2026-12-08 20:00:00 +08 / 2026-12-08 12:00:00 UTC |
| Current price | 1,455.59 at 2026-12-08 12:30:04 UTC |
| Range low / high | 1,423.80 / 1,485.15 |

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

Previous read was right: neutral held and no pivot broke. Bias stays neutral; latest 4H close 1458.57 and quote 1455.59 are mildly firmer but still well inside 1300-1627.41, so no range confirmation. Key levels remain 1300 and 1627.41; a completed 4H close outside either would shift the view. Risk: firmness fades back to midrange without confirmation.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): BUY** — 4H bullish + 1H trend↑ + momentum↑, no gap overhead

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / REJECTED — ATR_UNAVAILABLE**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / REJECTED — ATR_UNAVAILABLE**. No order or fill.

Completed-candle state: **bullish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,783.01 |
| Previous completed close | 3,781.63 |
| Close time | 2026-12-08 20:00:00 +08 / 2026-12-08 12:00:00 UTC |
| Current price | 3,773.40 at 2026-12-08 12:30:06 UTC |
| Range low / high | 3,747.49 / 3,795.41 |

Range definition: Last six completed 4H candles, 2026-12-07T12:00:00Z to 2026-12-08T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,778.11, then a later completed retest and hold | 3,918.39 / 4,058.68 |
| Sell/exit long | Completed 4H close below 3,778.11 after a bullish setup | — |
| Short entry | New 4H cross below 3,637.82, then a later completed retest and rejection | 3,497.53 / 3,357.24 |
| Buy/exit short | Completed 4H close above 3,637.82 after a bearish setup | — |

Tracked setup: **BUY**, first confirmed 2026-12-08 04:00:00 UTC. Invalidation: completed close below 3,778.11.
Retest: confirmed on a later completed bar at 2026-12-08 08:00:00 UTC; this is not a promise of a current fill.

### AI analysis

Mostly right: the completed 4H close stayed above 3778.105, but the live quote has since slipped below it. Bias remains constructive but unconfirmed; the latest 4H close is above the pivot while the current quote is below it, showing weak follow-through. Key levels: 3778.105 pivot and 3637.815 lower support. Risk: a completed 4H close below 3778.105 invalidates the constructive tilt.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / REJECTED — ATR_UNAVAILABLE**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 82.86 |
| Previous completed close | 82.78 |
| Close time | 2026-12-08 20:00:00 +08 / 2026-12-08 12:00:00 UTC |
| Current price | 82.71 at 2026-12-08 12:30:09 UTC |
| Range low / high | 81.46 / 84.29 |

Range definition: Last six completed 4H candles, 2026-12-07T12:00:00Z to 2026-12-08T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was right: price stayed below 83.578 and upside unconfirmed. Bias stays bearish below 83.578; latest 4H close 82.859 and quote 82.712 show rebound fading. Key levels: 83.578 resistance/invalidation; downside 79.159 then 74.740. Risk: completed 4H close above 83.578 invalidates the bearish view.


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
| Latest completed 4H close | 7,258.40 |
| Previous completed close | 7,252.60 |
| Close time | 2026-12-08 20:00:00 +08 / 2026-12-08 12:00:00 UTC |
| Current price | 7,255.85 at 2026-12-08 12:30:13 UTC |
| Range low / high | 7,203.20 / 7,295.80 |

Range definition: Last six completed 4H candles, 2026-12-07T12:00:00Z to 2026-12-08T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was broadly right: price held above 7226 and firmed without breakout. Updated bias is neutral-to-mildly constructive; the latest 4H close at 7258.4 is above the prior close and still mid-range between frozen 7130.2 and 7426.4, below 7295. Key levels: 7226 support, 7295 resistance, 7130.2 invalidation. Risk: a 4H close back below 7226 would soften the view and leave range-bound action.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
