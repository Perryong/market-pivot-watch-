# Four-hour pivot watch

Checked **2026-12-07 08:30:01 +08** / 2026-12-07 00:30:01 UTC.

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
| Latest completed 4H close | 46,428.74 |
| Previous completed close | 46,689.63 |
| Close time | 2026-12-07 08:00:00 +08 / 2026-12-07 00:00:00 UTC |
| Current price | 46,464.63 at 2026-12-07 00:30:02 UTC |
| Range low / high | 42,938.99 / 47,314.31 |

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

Previous read was right: range held, no breakout, bias still neutral. Latest completed 4H close slipped slightly but remains mid-range between 42000 support and 53637.54 upside confirmation; current quote is near that close, so no directional resolution. Key levels unchanged: 42000 support, 53637.54 confirmation. Risk: a completed 4H close below 42000 would invalidate the neutral range view.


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
| Latest completed 4H close | 1,431.96 |
| Previous completed close | 1,450.72 |
| Close time | 2026-12-07 08:00:00 +08 / 2026-12-07 00:00:00 UTC |
| Current price | 1,430.75 at 2026-12-07 00:30:04 UTC |
| Range low / high | 1,331.10 / 1,464.74 |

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

Previous read was right: recovery stayed unconfirmed. Updated read: neutral, with the mild recovery tilt now weaker as the latest 4H close slipped to 1431.96 and price remains soft near 1430.75, still above 1300 but below 1627.41. Key levels: 1300 and 1627.41. Risk: a completed 4H close below 1300 invalidates the neutral/recovery view; upside stays unproven until 1627.41 clears.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): BUY** — 4H bullish + 1H trend↑ + momentum↑, no gap overhead

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / INVALIDATED — DATA_SESSION_GAP**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / INVALIDATED — DATA_SESSION_GAP**. No order or fill.

Completed-candle state: **bullish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,809.83 |
| Previous completed close | 3,794.59 |
| Close time | 2026-12-07 08:00:00 +08 / 2026-12-07 00:00:00 UTC |
| Current price | 3,821.01 at 2026-12-07 00:30:07 UTC |
| Range low / high | 3,630.72 / 3,818.41 |

Range definition: Last six completed 4H candles, 2026-12-04T04:00:00Z to 2026-12-07T00:00:00Z (68h elapsed; gaps not filled; not rolling live 24h).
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

Bullish bias: latest completed 4H close and quote are above the upper pivot at 3778.11, extending higher closes. That pivot is near support; holding it keeps upside structure intact, with lower pivot 3637.82 as broader risk. Risk: a close back below 3778 would weaken the view and require confirmation. No active setup; wait.

Data/session gap: transition suppressed and setup cleared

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
| Latest completed 4H close | 83.63 |
| Previous completed close | 83.81 |
| Close time | 2026-12-07 08:00:00 +08 / 2026-12-07 00:00:00 UTC |
| Current price | 83.68 at 2026-12-07 00:30:10 UTC |
| Range low / high | 82.40 / 85.01 |

Range definition: Last six completed 4H candles, 2026-12-04T04:00:00Z to 2026-12-07T00:00:00Z (68h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 88.00, then a later completed retest and hold | 92.42 / 96.83 |
| Sell/exit long | Completed 4H close below 88.00 after a bullish setup | — |
| Short entry | New 4H cross below 83.58, then a later completed retest and rejection | 79.16 / 74.74 |
| Buy/exit short | Completed 4H close above 83.58 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Bias is neutral-to-soft. The latest 4H close slipped and price is just above the lower pivot 83.578, far below upper 87.997; action is a lower-pivot test, not confirmed. Key levels: 83.578 immediate, 87.997 resistance; bear target 79.159, bull target 92.416. Risk: whipsaw/false break at 83.578; a decisive loss there would invalidate the neutral stance and lean bearish.

Data/session gap: transition suppressed and setup cleared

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
| Latest completed 4H close | 7,316.40 |
| Previous completed close | 7,291.60 |
| Close time | 2026-12-07 08:00:00 +08 / 2026-12-07 00:00:00 UTC |
| Current price | 7,301.45 at 2026-12-07 00:30:11 UTC |
| Range low / high | 7,270.10 / 7,386.80 |

Range definition: Last six completed 4H candles, 2026-12-04T04:00:00Z to 2026-12-07T00:00:00Z (68h elapsed; gaps not filled; not rolling live 24h).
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

Bias is neutral: the latest 4H close rebounded from 7291.6 to 7316.4, but the current quote has slipped back to 7301, so there is no confirmed directional signal. Price remains mid-range between pivots. Key levels are lower 7130.2 and upper 7426.4; the recent 4H close area is near-term reference. Risk is range whipsaw; a decisive 4H break outside those pivots would invalidate the neutral view.

Data/session gap: transition suppressed and setup cleared

Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
