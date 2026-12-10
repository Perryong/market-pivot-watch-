# Four-hour pivot watch

Checked **2026-12-11 04:30:01 +08** / 2026-12-10 20:30:01 UTC.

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
| Latest completed 4H close | 47,495.26 |
| Previous completed close | 47,240.03 |
| Close time | 2026-12-11 04:00:00 +08 / 2026-12-10 20:00:00 UTC |
| Current price | 47,484.79 at 2026-12-10 20:30:02 UTC |
| Range low / high | 47,182.44 / 50,642.12 |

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

The neutral/range-rotation read remains right, though the latest 4H close ticked up. Bias stays neutral: price is still inside the frozen pivots, with the newest 4H close at 47495.26 and quote just below it, still under 48240.18, so rotation continues. Key levels: 42000.0, 53637.54, 48240.18. Risk: a completed 4H close outside either pivot invalidates neutrality.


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
| Latest completed 4H close | 1,472.20 |
| Previous completed close | 1,457.12 |
| Close time | 2026-12-11 04:00:00 +08 / 2026-12-10 20:00:00 UTC |
| Current price | 1,472.70 at 2026-12-10 20:30:04 UTC |
| Range low / high | 1,446.35 / 1,516.37 |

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

Prev read right: neutrality held inside frozen pivots. Updated read: bias neutral; latest 4H close 1472.20 rebounded from 1457.12 but remains mid-range between 1300.0-1627.41; quote 1472.7 no pivot break, 1H still invalidated. Key levels: 1300.0 and 1627.41. Risk: whipsaw; a completed 4H close outside either invalidates neutrality.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / INVALIDATED — SETUP_INVALIDATED**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / INVALIDATED — SETUP_INVALIDATED**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,699.15 |
| Previous completed close | 3,735.63 |
| Close time | 2026-12-11 04:00:00 +08 / 2026-12-10 20:00:00 UTC |
| Current price | 3,699.02 at 2026-12-10 20:30:07 UTC |
| Range low / high | 3,695.69 / 3,854.38 |

Range definition: Last six completed 4H candles, 2026-12-09T20:00:00Z to 2026-12-10T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous neutral-to-bearish read was right: price slipped toward the lower pivot. Latest 4H close near 3699 keeps bias neutral-to-bearish but unconfirmed, still above 3637.815 support. Key levels: 3637.815 support, 3778.105 resistance/reclaim risk. Invalidation: completed 4H close above 3778.105; a support break would strengthen bearish risk.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / REJECTED — ATR_UNAVAILABLE**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 82.12 |
| Previous completed close | 81.95 |
| Close time | 2026-12-11 04:00:00 +08 / 2026-12-10 20:00:00 UTC |
| Current price | 82.12 at 2026-12-10 20:30:08 UTC |
| Range low / high | 81.71 / 83.59 |

Range definition: Last six completed 4H candles, 2026-12-09T20:00:00Z to 2026-12-10T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was right: price remains below 83.578. Bias stays bearish; the latest completed 4H close at 82.12 is slightly above the prior 81.951 but still below the lower pivot, so no new bearish confirmation. Key levels: 83.578 invalidation; downside refs 79.159 and 74.740. Risk: a completed 4H close above 83.578 negates the bearish view.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## SPX500

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3ASPX500USD&interval=240)

Shadow research: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. No order or fill.

Completed-candle state: **bearish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 7,064.80 |
| Previous completed close | 7,127.80 |
| Close time | 2026-12-11 04:00:00 +08 / 2026-12-10 20:00:00 UTC |
| Current price | 7,064.50 at 2026-12-10 20:30:12 UTC |
| Range low / high | 7,059.70 / 7,296.60 |

Range definition: Last six completed 4H candles, 2026-12-09T20:00:00Z to 2026-12-10T20:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 7,426.40, then a later completed retest and hold | 7,722.60 / 8,018.80 |
| Sell/exit long | Completed 4H close below 7,426.40 after a bullish setup | — |
| Short entry | New 4H cross below 7,130.20, then a later completed retest and rejection | 6,834.00 / 6,537.80 |
| Buy/exit short | Completed 4H close above 7,130.20 after a bearish setup | — |

Tracked setup: **SELL**, first confirmed 2026-12-10 16:00:00 UTC. Invalidation: completed close above 7,130.20.
Retest: confirmed on a later completed bar at 2026-12-10 20:00:00 UTC; this is not a promise of a current fill.

Events processed this run:
- RETEST_CONFIRMED at 2026-12-10 20:00:00 UTC, close 7,064.80

### AI analysis

Previous bearish read was directionally right; the retest is now confirmed. Bias remains bearish: latest completed 4H close at 7064.8 and quote near 7064.5 are well below the 7130.2 pivot, showing continued weakness. Key levels: 7130.2 overhead/invalidation, 6834.0 downside target. Risk: a completed 4H close above 7130.2 would invalidate the bearish view; confirmation still matters.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
