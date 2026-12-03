# Four-hour pivot watch

Checked **2026-12-03 20:30:01 +08** / 2026-12-03 12:30:01 UTC.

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
| Latest completed 4H close | 52,510.76 |
| Previous completed close | 56,173.55 |
| Close time | 2026-12-03 20:00:00 +08 / 2026-12-03 12:00:00 UTC |
| Current price | 51,861.39 at 2026-12-03 12:30:02 UTC |
| Range low / high | 50,989.80 / 60,199.28 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 60,751.05, then a later completed retest and hold | 65,636.10 / 70,521.15 |
| Sell/exit long | Completed 4H close below 60,751.05 after a bullish setup | — |
| Short entry | New 4H cross below 55,866.00, then a later completed retest and rejection | 50,980.95 / 46,095.90 |
| Buy/exit short | Completed 4H close above 55,866.00 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous bearish read was right: weakness continued and price is now below the lower pivot. Bias remains bearish; latest 4H close 52510.76 and quote 51861.39 sit below 55866, with no new signal. Watch bear target 50980.95 and lower pivot 55866; upper pivot 60751.05. Risk: a completed 4H close back above 55866 would invalidate the bearish view.

Auto re-baseline: price drifted >3% beyond the frozen pivot
Baseline established; existing price state is not a newly observed signal

Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=BTCUSDT)

## ETHUSDT

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): SELL** — 4H bearish + 1H trend↓ + momentum↓, no support gap below

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=BINANCE%3AETHUSDT&interval=240)

Shadow research: **WAIT / WATCHING — WAIT_FOR_NEW_BREAKOUT**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / WATCHING — RANGE_CHANGED**. No order or fill.

Completed-candle state: **bearish**. Baseline only; no historical entry emitted.

| Market data | Value |
|---|---|
| Latest completed 4H close | 1,521.86 |
| Previous completed close | 1,577.72 |
| Close time | 2026-12-03 20:00:00 +08 / 2026-12-03 12:00:00 UTC |
| Current price | 1,507.79 at 2026-12-03 12:30:04 UTC |
| Range low / high | 1,480.00 / 1,687.06 |

Range definition: Provider rolling 24h range.
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 1,698.48, then a later completed retest and hold | 1,829.30 / 1,960.12 |
| Sell/exit long | Completed 4H close below 1,698.48 after a bullish setup | — |
| Short entry | New 4H cross below 1,567.66, then a later completed retest and rejection | 1,436.84 / 1,306.02 |
| Buy/exit short | Completed 4H close above 1,567.66 after a bearish setup | — |

No tracked active setup. Price state alone does not establish a new entry.

### AI analysis

Previous bearish read was right: price extended lower and stayed below the pivot. Bias remains bearish; latest 4H close 1521.86 and quote 1507.79 sit below lower pivot 1567.66, with no retest confirmed. Key levels: 1567.66 invalidation/lower pivot, 1698.48 upper; downside refs 1436.84/1306.02. Risk is false-break/whipsaw; a completed 4H close above 1567.66 invalidates.

Auto re-baseline: price drifted >3% beyond the frozen pivot
Baseline established; existing price state is not a newly observed signal

Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://data-api.binance.vision/api/v3/klines?symbol=ETHUSDT&interval=4h&limit=200)
[Source 2](https://data-api.binance.vision/api/v3/ticker/24hr?symbol=ETHUSDT)

## XAUUSD

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): BUY** — 4H bullish + 1H trend↑ + momentum↑, no gap overhead

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AXAUUSD&interval=240)

Shadow research: **WAIT / REJECTED — TOO_FAR_FROM_PIVOT**. Baseline unchanged; no order or fill. Range age review due; levels have not moved.

4H direction / 1H entry: **WAIT / REJECTED — ATR_UNAVAILABLE**. No order or fill.

Completed-candle state: **bullish**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 3,737.24 |
| Previous completed close | 3,664.49 |
| Close time | 2026-12-03 20:00:00 +08 / 2026-12-03 12:00:00 UTC |
| Current price | 3,749.05 at 2026-12-03 12:30:07 UTC |
| Range low / high | 3,630.50 / 3,747.53 |

Range definition: Last six completed 4H candles, 2026-12-02T12:00:00Z to 2026-12-03T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
Pivot selection: Frozen high/low of six prior completed 4H candles; latest excluded. These levels stay fixed until explicitly reset.

### Trade levels — conditional plans

| Action | Confirmation / level | T1 / T2 |
|---|---|---|
| Buy entry | New 4H cross above 3,646.80, then a later completed retest and hold | 3,809.10 / 3,971.39 |
| Sell/exit long | Completed 4H close below 3,646.80 after a bullish setup | — |
| Short entry | New 4H cross below 3,484.51, then a later completed retest and rejection | 3,322.21 / 3,159.91 |
| Buy/exit short | Completed 4H close above 3,484.51 after a bearish setup | — |

Tracked setup: **BUY**, first confirmed 2026-12-03 04:00:00 UTC. Invalidation: completed close below 3,646.80.
Retest: confirmed on a later completed bar at 2026-12-03 08:00:00 UTC; this is not a promise of a current fill.

### AI analysis

Previous read was right: price held above 3646.8 and extended, though no new signal is active. Bias remains bullish above 3646.8; latest 4H close at 3737.24 confirms strength and keeps price extended near the upper pivot zone, with confirmation still absent. Key levels: 3646.8 invalidation, 3809.1 first bullish target. Risk: overextension; a completed 4H close below 3646.8 invalidates.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## USOIL

STATUS: NO NEW SIGNAL
ACTION NOW: WAIT FOR CONFIRMATION

**COMBINED (4H + 1H): HOLD** — 4H neutral, no structure

[Open actual TradingView 4H chart](https://www.tradingview.com/chart/?symbol=OANDA%3AWTICOUSD&interval=240)

Shadow research: **WAIT / WATCHING — WAIT_FOR_NEW_BREAKOUT**. Baseline unchanged; no order or fill.

4H direction / 1H entry: **WAIT / WATCHING — RANGE_CHANGED**. No order or fill.

Completed-candle state: **neutral**. New completed candle processed.

| Market data | Value |
|---|---|
| Latest completed 4H close | 86.29 |
| Previous completed close | 87.61 |
| Close time | 2026-12-03 20:00:00 +08 / 2026-12-03 12:00:00 UTC |
| Current price | 86.48 at 2026-12-03 12:30:12 UTC |
| Range low / high | 86.03 / 88.97 |

Range definition: Last six completed 4H candles, 2026-12-02T12:00:00Z to 2026-12-03T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was right: price softened further under the upper pivot. Bias stays neutral with mild downside drift; latest 4H close 86.294 sits in lower half of the 83.578-87.997 range, and the quote is only a weak bounce. Key levels: 87.997 caps, 83.578 floor; downside refs 79.159/74.740. Risk: a 4H close outside 83.578-87.997 invalidates neutral.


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
| Latest completed 4H close | 7,332.80 |
| Previous completed close | 7,392.20 |
| Close time | 2026-12-03 20:00:00 +08 / 2026-12-03 12:00:00 UTC |
| Current price | 7,312.60 at 2026-12-03 12:30:16 UTC |
| Range low / high | 7,324.20 / 7,429.20 |

Range definition: Last six completed 4H candles, 2026-12-02T12:00:00Z to 2026-12-03T12:00:00Z (24h elapsed; gaps not filled; not rolling live 24h).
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

Previous read was right: no breakout, neutral bias held. Latest 4H close 7332.8 and quote 7312.6 remain between frozen pivots, though price has softened within the range. Bias stays neutral; key levels are 7426.4 above and 7130.2 below. Risk: a sustained close outside either pivot invalidates the neutral view; until then, wait for confirmation.


Strategy: completed 4H pivot breakout plus a later completed retest; targets project one and two range widths. Breakout signals ignore active candles and intrabar wicks. Retest touches use the range of a later finished candle.
Selling an existing long and opening a short are different actions. Targets are conditional; closed-bar invalidation is not a guaranteed stop-loss fill.

[Source 1](https://developer.oanda.com/rest-live-v20/instrument-df/)
[Source 2](https://developer.oanda.com/rest-live-v20/pricing-ep/)

## TradingView drawings

Install the generated per-market `.pine` file in TradingView's Pine Editor and Add to chart. It draws on TradingView itself; this report does not embed an annotated snapshot or modify your layout. The live chart includes an active candle excluded from confirmation.
