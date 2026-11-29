# Bull Flag Surf — technical specification, v1.0

Status: research specification only; no trading software or claim of profitability. **[A]** means explicitly supported by the accessible strategy description; **[C]** means an algorithmic assumption or proposed modification, including all numerical defaults unless explicitly attributed. Section 3 records **[B]** ambiguities. Defaults are hypotheses, not calibrated facts.

## 1. Executive summary

This document translates the accessible description of Adam Khoo’s M15 FX Bull Flag Surf into an auditable, causal long/short research design: multi-timeframe trend and ADX filters, a measurable impulse and EMA-supported correction, a replaceable stop-entry order, bounded risk, explicit execution simulation and validation. The original remains partly discretionary; the choices below are reproducible proxies, not a claim that Adam Khoo uses these exact definitions. The required news and end-of-day exits need point-in-time calendar and time-zone data; results without them are explicitly non-canonical research runs.

## 2. Canonical rules extracted from the original strategy [A]

**Source and scope.** The accessible material is a third-party search-indexed transcription of the 2017 lesson, not a verified copy of the complete original PDF. Direct retrieval returned a 503; the transcription is incomplete and potentially erroneous. Quotes below are short excerpts from that transcription [1]; do not represent this as an exhaustive verification of every slide or later edition. A separate presentation [2] mentions currency strength, but it is not established as a required filter in this particular lesson. Obtain the authorized original and reconcile before implementation. No separate Bull Flag project brief was found in this repository; the requested module list is used as the brief.

| Topic | Short source wording | Algorithmic interpretation |
|---|---|---|
| Instruments / timeframe | “FX M15”; “M15 optimal” | Use M15 FX bars; lesson lists GBPUSD, EURUSD, USDJPY, USDCHF, USDCAD, AUDUSD. |
| Trading costs | “tight spreads of 1 to 2 pips maximum” | Require tight spread; exact application and whether threshold is 1 or 2 require definition. |
| Chart | “6,18, 50 EMA 200SMA”; “ADX Indicator (14)” | Calculate these indicators. |
| Long trend | “M15 is on a clear uptrend”; “6EMA > 18EMA>50EMA > 200SMA” | Strict ascending stack in direction of trend on M15. |
| Higher timeframe | “H1 is on a clear uptrend” | Same directional stack on H1; mirror for short. |
| Strength | “ADX Indicator is above 25” | ADX > 25; M15 is the lesson's entry timeframe, although the quoted line does not explicitly specify ADX timeframe. |
| Surf | “surfing off the 6 or 18EMA” | Corrective prices interact with an M15 fast EMA. |
| Impulse | “Impulse candles making higher highs” | Long impulse series of higher highs; lower lows for short. |
| Correction | “Corrective candles making lower highs” | Long series of lower highs; short series of higher lows, against trend. |
| EMA support | “should not close below EMA support” | Long correction must respect support; mirror on short. Other wording says “should not break below”, so wick versus close is inconsistent/underspecified. |
| Entry and stop | “Buy Stop Order just above High of Corrective Candle (+ spread)” | Long pending buy above corrective high, SL below corrective low near support; reverse direction for short. |
| Update / failure | “Repeat this process until buy order is triggered”; “below the start of the Impulse or below the EMA support” | Refresh the pending order as correction develops; invalidate failed setup. Exact update and break semantics unspecified. |
| Risk / target | “1R should be a least 8 pips”; “1.5R to 2R” | Entry-to-stop distance at least 8 pips; target 1.5–2 times that distance. |
| Management | “Wait for the price to either hit the target price or stop loss”; “Exit trade before major red news announcement” | Fixed bracket except required scheduled exits. News definition and lead time are unspecified. |
| Daily exit | “Exit trade before 00.00 GMT+2” | Daily time exit. The text also refers to Eastern 5pm with DST; fixed GMT+2 and New York 17:00 are not equivalent year-round. |
| Alternative | “BUY LIMIT ORDER just above the high of the last corrective candle” after new high | Different retracement entry; describe but do not silently substitute it for stop-entry baseline. |

Frequency in [1] (10–30 trades/month) is a descriptive claim, not a filter or performance target. Short-side mirrored rules are supported by the short setup in [1], but full transcription access is incomplete. No guaranteed 1R loss: gaps, costs and slippage may exceed intended risk.

## 3. Ambiguities and underspecified items [B]

Consequences and alternatives are listed here; Section 4 provides detailed major-decision alternatives, and Section 5 specifies the single baseline. All alternatives are [C], not claims about the original.

| Ambiguity / why underspecified | Consequence if undefined | Two measurable alternatives and recommended baseline |
|---|---|---|
| Series and strength of impulse; direction vs amplitude | Widely varying setups and false trends | Three consecutive higher highs plus ≥1 ATR move **(baseline)** vs confirmed swing HH/HL plus ≥1 ATR; §4.1. |
| Swings, ties and confirmation | Repainting or incomparable start/end | Symmetric pivot 2 bars each side **(baseline analytics)** vs trailing five-bar extrema; impulse baseline does not depend on delayed pivots. |
| Correction start, length, structure and overlap | Look-ahead, duplicate trades, unclear flags | 2–6 consecutive lower highs/higher lows **(baseline)** vs regression channel; §4.2. |
| Pullback magnitude and anchor | Deep reversals count as flags | 0–61.8% of pole **(baseline)** vs 0–1 ATR from tip; fixed pole anchors specified in §5. |
| EMA interaction and breach; “break” vs “close” | Different eligibility and early cancellations | Wick near EMA with close on correct side **(baseline)** vs no wick penetration at all; §4.3. |
| Selecting EMA 6 vs 18 and persistence | Changing support after a breach may rescue failed setups | Lock first qualifying 6, otherwise 18 **(baseline)** vs reevaluate both each bar. |
| Breakout entry and “just above”; buy spread | Double-counting spread or optimistic execution | One tick plus observed spread for buy-stop price **(baseline)** vs one tick on bid and trigger on bid; §4.4. |
| SL reference, minimum 8 pips, target selection | Different risk, untradeable orders, excess leverage | Latest qualifying candle ± one tick, reject if <8 pips **(baseline)** vs widen stop to 8 pips; 2R vs 1.5R; §5. |
| Replacing pending orders and price gaps | Stale/duplicated orders, omitted fills | Atomic replace at close only if old remains unfilled **(baseline)** vs cancel/re-enter every tick; §7. |
| Pending lifetime / missed trigger / expiry | Unrealistically persistent orders | Expire at end of sixth correction bar or session cut **(baseline)** vs fixed 24-hour time-in-force; §7. |
| Trigger and fills by price side | Incorrect long/short spread and R | Bid/ask tick replay **(reference)** vs bid OHLC plus constant per-bar spread **(baseline)**; §7. |
| Intrabar order, gaps, slippage and TP improvement | Same OHLC can produce different outcomes | Deterministic adverse-first feasible path **(baseline)** vs historical bid/ask tick replay; §7. |
| Pips, ticks, volume, margin, stops and freeze levels | Invalid price or incorrect position size | Historical broker metadata **(baseline)** vs static research metadata with sensitivity analysis; §8. |
| ADX calculation, timeframe, boundary and warmup | Platform disagreement and signal leakage | Wilder ADX(14), M15 >25, 250 prior bars **(baseline)** vs platform-native indicator; §5. |
| Bar timestamps, H1 alignment, broker day/DST, missing bars | H1 look-ahead or spurious indicators | UTC open timestamps with broker-session boundaries and closed-H1 as-of join **(baseline)** vs native broker H1 with verified close timestamps; §5 and §11. |
| Trend / ADX changes while pending or open | Orders survive invalid context or exits differ | Cancel pending on trend reversal or ADX ≤25 **(baseline)** vs retain until initial setup failure; do not close open position on indicator change. |
| Exit time: fixed GMT+2 vs 17:00 New York | One-hour mismatch seasonally, overnight exposure | Fixed UTC+02 midnight **(baseline literal)** vs 17:00 America/New_York; document source conflict. |
| Red news: currency relevance, lead time and availability | Impossible-to-reproduce exits or future-calendar leakage | Point-in-time high-impact calendar, currencies of pair, 15-minute lead **(baseline)** vs all high-impact global events, 30-minute lead. |
| Order/position overlap, capital allocation, opposite setups | Correlated leverage and unfair priority | One active order or position per symbol, max 3 globally, stable symbol priority **(baseline)** vs portfolio optimization; §7–8. |
| Market sessions, weekend gaps, data revisions and universe | Stale prices, survivorship and unrealistic continuity | Point-in-time sessions and universe **(baseline)** vs static broker calendar / static symbol list with explicit limitations. |
| Currency strength, volume, news blackout and additional confirmation | Unattributed modifications and overfitting | No currency-strength/volume filter **(baseline)** vs separately logged optional threshold, disabled by default. |
| Limit entry alternative, stop after fill, partial fills and exits | Mixing strategy variants or unrealistic fills | Stop-entry with fixed bracket **(baseline)** vs separate post-break limit-entry experiment; full fills for small size vs tick-volume constrained partial fills. |
| Instrument scope and pip conventions beyond FX | 8-pip rule meaningless for CFDs | FX-only **(baseline)** vs CFD extension with explicitly configured price unit and stop floor, separately reported. |

## 4. Major algorithmic decisions and alternatives [C]

Throughout, n = number of bars, w = window length; complexities are per symbol across n bars, assuming fixed windows. All alternatives use completed bars and fixed, predeclared parameters. No option's numerical thresholds are in the original lesson.

### 4.1 Impulse and directional strength
**Baseline: consecutive directional highs/lows plus an ATR-normalized pole; §5.** It matches the stated candle sequence directly and avoids delayed-swing repainting.

| Method | Definition | Benefits / drawbacks, noise, data and complexity; mapping |
|---|---|---|
| Consecutive + ATR | Three M15 bars with strictly rising highs (falling lows for short); tip minus first low (first high minus tip) ≥ ATR(14) at tip. | Simple, fast and close to text; can classify gaps or weak bodies, strict sequence misses irregular impulses. Raw OHLC and ATR; O(n), noise reduced but not eliminated. |
| Confirmed swing structure | Two successively higher confirmed pivot highs **and** two successively higher confirmed pivot lows; latest high − prior low ≥ ATR. Short mirrored; pivot k=2. | More structural and less one-bar noise; confirmation lag and missed fast flags. OHLC, ATR, confirmed pivots; O(nk), O(n) with rolling extrema; only an interpretation of “series”. |
| Range breakout | Close above prior 20-bar high by 0.25 ATR, and close − minimum low in prior 10 bars ≥1 ATR; mirror short. | Robust directional displacement, but uses breakout not the original series; gaps cause false positives. OHLC/ATR; O(nw), O(n) rolling. |
| ADX + momentum | ADX(14)>25 and 3-bar close change ≥1 ATR, mirror short. | Efficient and directionally explicit; lagged ADX and one gap can qualify without higher highs. OHLC/ADX; O(n); a proposed overlay, not equivalent to candle rule. |

### 4.2 Corrective flag
**Baseline: 2–6 successive strict lower highs for long / higher lows for short, starting immediately after the pole; apply depth and EMA checks at each completed bar.**

| Method | Definition | Pros / cons, edge cases, needs and complexity |
|---|---|---|
| Candle sequence | Each correction high strictly less than previous bar's high, including pole tip; reverse lows for short. | Direct mapping and O(n); equal highs, outside bars, or a valid sideways flag are rejected. OHLC and pole. |
| Regression channel | At least 3 and at most 6 bars; OLS of highs and lows vs bar index, both slopes ≤0 for long and ≥0 short; residual max ≤0.5 ATR. | Measures a channel and tolerates uneven highs; thresholds/noise and short samples make fits unstable; O(nw) for small windows, OHLC/ATR. |
| Bollinger squeeze | 20-bar width / 20-bar mean < its trailing 100-bar 20th percentile, plus 2–6 bars' lower-high regression slope <0. | Detects compression; long warmup, relative regime-dependence and sideways false positives; O(nw) or rolling quantiles; close series and OHLC. Not explicit in lesson. |
| Trendline | Two confirmed descending pivot highs after pole; each later high ≤ line + 0.1 ATR, no low outside a parallel lower boundary. | Geometrically interpretable; confirmation late and multiple line choices, potential hindsight; O(nw²) naive and OHLC/pivots. |

### 4.3 EMA surfing
**Baseline: a wick reaches within 0.1 ATR of 6 or 18 EMA, and every correction close stays on the correct side of the locked EMA.**

| Alternative | Definition and trade-off |
|---|---|
| Wick proximity **baseline** | Long: low ≤ EMA+0.1 ATR and high ≥ EMA; close ≥ EMA. Short: high ≥ EMA−0.1 ATR and low ≤ EMA; close ≤ EMA. Permits wick penetration; may admit false tests, less fragile to quote noise. O(n), OHLC/EMA/ATR. |
| Strict touch | Low ≤ EMA ≤ high and long low ≥ EMA (short high ≤ EMA): effectively exact boundary contact under these constraints; alternatively demand low ≥ EMA and low−EMA ≤ one tick. Less false rejection of support but rare on discrete prices and may miss wicks. O(n). |
| Close proximity | Long 0 ≤ close−EMA ≤ 0.25 ATR, short 0 ≤ EMA−close ≤ 0.25 ATR. Filters deep closing penetration but misses wick tests and can mark slow drift as surfing. O(n). |
| Fixed tick band | Long low ≤ EMA+2 ticks and high ≥ EMA; mirrored short. Instrument-specific and unsuitable across volatility regimes; O(n). |

### 4.4 Breakout / order confirmation
**Baseline: stop order above the latest correction high (or below low for short), with one-tick buffer and buy-side spread adjustment.**

1. **Stop breakout baseline:** from bid candles, long stop = high + tick + current spread; short stop = low − tick. Long triggered by ask, short by bid. Signal only after close; next eligible quote can gap through. This follows the stated buy + spread but the spread-adjusted level is a fixed ask price, not a second cost added at fill. Susceptible to fleeting wick triggers, slippage and latency; O(n), requires quotes or a declared spread model.
2. **Close confirmation:** completed bid close > corrective high + tick (short close < corrective low − tick); enter market at next eligible ask/bid. Avoids some wick false breaks but can miss moves and increases latency; not the original order. O(n), OHLC and next quotes.
3. **Filtered excursion:** require bid high ≥ corrective high + 0.1 ATR plus a minimum 2-tick excursion; enter at next quote after observation. More noise-resistant but late, path dependent and may overfit; tick data preferred, O(ticks).

### 4.5 Invalidation
**Baseline: cancel unfilled orders on locked EMA close violation, impulse-start wick breach, correction failure/expiry, M15/H1 stack failure, M15 ADX ≤25, mandatory time/news constraints or broker rejection. Open positions retain fixed bracket except mandatory exits.** Details and independently configurable controls in §9.

Alternatives: (i) close-only EMA failure, versus a wick breach (latter is more conservative but vulnerable to transient spread spikes); (ii) trend/ADX failure at first close versus two consecutive closes below threshold (fewer whipsaws but permits weaker regimes); (iii) cancel when a confirmed opposite signal appears versus on any stack reversal (latter is earlier, can over-cancel). Tests and both enabled/disabled variants must be reported; do not optimize invalidation flags on test data.

## 5. Recommended baseline implementation [C]

All choices in this section are assumptions unless already identified as [A] in §2. Use integer ticks for executable levels and decimal arithmetic for money. All comparisons below are strict where indicated; equality never counts as directional progress.

### 5.1 Data, indicator and trend conventions

1. M15 bid OHLC timestamp = bar **open** in UTC, bar interval [open, open+15m). A bar becomes visible only at close. M15 bars align to broker-native quarter hours; H1 must use documented broker-hour boundaries. Use the latest fully completed H1 as of signal time; process its close before the simultaneous M15 signal. Never use a partially formed H1. If the broker's H1 OHLC is used, verify identical session-boundary aggregation from four expected M15 bars.
2. Bid is the signal series. Bid OHLC with spread s at placement is the baseline; s = 1.0 pip per bar where no quote spread exists, but such synthetic-spread results are labeled modeled. Ask OHLC = bid OHLC + that bar's constant spread, preserving extrema times only as a modeling assumption. A time-varying spread requires real bid/ask ticks or separately observed ask bars. Reject placement if observed spread >2 pips. Bid price is never called mid.
3. EMA(p): α=2/(p+1); seed with arithmetic mean of the first p closes, then EMA_t=αC_t+(1−α)EMA_(t−1). SMA200 is mean of last 200 closes. For ATR/ADX use Wilder TR = max(H−L, |H−previous close|, |L−previous close|); smooth 14-period sums with S_t=S_(t−1)−S_(t−1)/14+x_t, seeded by first 14 valid observations. +DM=max(H_t−H_(t−1),0) if strictly greater than L_(t−1)−L_t, else 0; −DM mirror; ties set both zero. +DI=100 S(+DM)/S(TR), −DI likewise; DX=100|+DI−−DI|/(+DI+−DI). ADX first equals mean of first 14 valid DX, then (13 ADX_previous+DX)/14. ATR=S(TR)/14. Zero TR/DI denominator: use 0 for DI and DX. Indicators need at least 250 prior completed bars per timeframe including current, no signal before warmup; unavailable/gapped inputs yield unavailable, not zero-filled. Align or reset after unexpected gaps; see §11. Reference Wilder [3].
4. Long stack on **both** M15 and completed H1: EMA6>EMA18>EMA50>SMA200. Short reverses all inequalities. ADX14 on M15 strictly >25. Equal values fail. No slope, DI crossover or currency-strength requirement.
5. Pivots for analytics: bar i is a high pivot if its high is strictly greater than highs of two bars on both sides, and is published only when bar i+2 closes; low mirrored. Equal-high plateaus yield no pivot. Pivots are not needed to identify baseline pole. They do not use unconfirmed future data.

### 5.2 Deterministic pattern state and parameters

1. At each completed M15 bar t, when idle and gates pass, examine the three consecutive bars t−2,t−1,t. Long: H_(t−2)<H_(t−1)<H_t; short: L_(t−2)>L_(t−1)>L_t. Long pole start A=L_(t−2), tip B=H_t, short A=H_(t−2), B=L_t. Require directional amplitude D=|B−A|≥ATR_t>0, with tip at least one tick beyond start. Use exactly these three bars; no extra body or HH/HL test. The earliest valid pole starts a candidate; freeze A, B and ATR_t. If gates fail before a qualified correction, discard and scan anew at the next bar, without retroactive entries.
2. Starting with t+1, correction consists only of consecutive bars having H_j<H_(j−1) for a long, L_j>L_(j−1) for a short, including comparison against tip bar. Max 6 bars, min 2; correction bar must not break the impulse start (long L_j<A invalid, short H_j>A invalid; equality allowed). A nonconforming bar ends the candidate; do not treat it as a correction or signal retroactively. Once discarded, scan for a new pole on the next bar. No overlapping candidates for a symbol.
3. At each correction close j, long depth d=(B−min(L_(t+1)..L_j))/D, short d=(max(H_(t+1)..H_j)−B)/D. Require 0≤d≤0.618. A shallower d<0 is rejected (short mirrored). This threshold is a proposed restriction, not a quoted Fibonacci rule; it reduces deep failures at the cost of missed flags. ATR uses pole-tip value for stability. Denominator zero invalid.
4. At each correction bar, determine touch on current EMA6 or EMA18 using §4.3, band = 0.1 × frozen pole ATR. Lock the first EMA touched; if both, select EMA6. Until a touch occurs no order can be placed. On choosing an EMA, require **all** correction closes since t+1 to respect that same EMA at their own timestamps (long C≥EMA, short C≤EMA); otherwise discard. Thereafter keep the locked EMA; any violating close invalidates. Re-evaluate all conditions on every bar. At least two correction bars and a touch are required; the order references the latest correction candle, which need not be the candle that first touched the EMA. This is a practical interpretation of the source's stop-near-support wording.
5. When qualified and all gates still hold, generate one pending order at j close. Continue replacing it after each later valid correction close if it has not filled, through bar 6. The existing order is active during that bar before its close; check its fill before deciding whether to replace/cancel. A fill ends the setup. If the sixth bar closes without a fill, expire the existing order and do not place another. Thus the latest order expires after its next active interval and at most at sixth-bar close. No initial signal if the first touch occurs only at bar 6. A pending order can be active across at most four subsequent correction intervals; session/news/rejection can end it earlier. No new signal during an active position.
6. One candidate per symbol; after fill, cancellation or expiry reset state and scan beginning with the next completed bar. Each pole/setup has an immutable ID; no reuse of a previously processed setup. Candidate scanning is causal but order-dependent, a deliberate simplicity trade-off.

### 5.3 Orders, pricing and gates

1. Let q = tick size, s = placement spread in price units, and H/L = latest correction bid high/low. Round buy entry E=ceil_tick(H+q+s), long stop S=floor_tick(L−q); short entry E=floor_tick(L−q), short stop S=ceil_tick(H+q+s). Short SL is ask-side; adding the fixed placement spread to bid high reflects that convention. A modeled fixed spread is not added again at fill. Fixed spread is only a proxy for the future ask high. R=|E−S| in price. Reject if R/pip_size<8, rather than artificially widening stop; reject if S is on wrong side of E or if broker minimum distance/freeze rules fail. These are assumptions for “just”, “near” and “at least”.
2. Target T=E+2R long, E−2R short, rounded toward entry (floor long, ceil short) to avoid overstating reward. Profit target 2R is within the [A] 1.5–2R range. Costs and slippage mean net R differs from price R. Pending stop is placed at the first quote after signal close, not inside the completed bar. If already marketable at arrival, execute as a gapped stop at current executable quote; reject only if venue rules cannot accept the request, and report that policy. Replacements recompute E/S/T, broker limits and sizing; never use new values during the completed bar.
3. Stop and target are attached on fill. Fixed planned E/S/T are not recalculated after fill; adverse entry gaps increase realized risk and lower realized reward. If opening quote has already passed S or T, immediately close at the appropriate executable quote; classify as gap/bracket anomaly. Use no breakeven, trailing, partial exits or discretionary profit taking.
4. News and session: point-in-time calendar entries include scheduled UTC time, known-at timestamp, actual affected currency and impact. For high-impact events for either currency in the pair, cancel pending and close open trades 15 minutes before scheduled time, at first available executable quote at or after cutoff; block entries from that cutoff through 15 minutes after event. Revised schedule only applies from its known-at time. Literal session cutoff is 00:00 fixed UTC+02 = 22:00 UTC daily: cancel pending and close open positions at first executable quote at or after 21:55 UTC, block new orders from 21:55 through 22:00 UTC. If market closed or no quote, exit at first subsequent quote and flag late exit. Historical calendar unavailable: fail a canonical run closed, or run explicitly labeled non-canonical with filter disabled; never silently claim original compliance. Compare New York 17:00 and wider news windows as sensitivity variants.
5. Baseline risk 0.5% equity per entry, maximum three open positions globally and one pending or open per symbol. Pending orders reserve risk budget; sum reserved and open initial risk ≤1.5% current equity. On simultaneous events, sort by UTC, then symbol lexical order, then immutable setup ID. At execution recheck capacity and free margin, cancel if invalid. These conservative caps, nonzero slippage and commission assumptions are not source rules.

## 6. Module-level functional specification [C]

Common contracts: immutable bar/event IDs, UTC timestamps, instrument and price-side metadata, provenance, configuration/version hash; prices decimal/tick quantized, indicators floating point with documented comparison tolerance only for indicator calculations. Do not introduce future values into any component. Each module's output must support replay and audit.

| Module | Objective; inputs → outputs | Steps; edge cases and example validation; performance |
|---|---|---|
| `data.py` | Normalize point-in-time broker M15 bid OHLC, optional tick bid/ask, H1, spread, symbol specs, sessions and calendar → validated time-indexed frames + quality report. | Validate timestamps, monotonicity, uniqueness, OHLC inequalities, bid≤ask, metadata and expected session bars; aggregate only complete H1; mark gaps. Tests duplicate/out-of-order, bad high, DST, missing quarter; reject/flag, never forward-fill prices. Stream or partition by symbol/date; respect MT5 batch limits and record pagination. |
| `indicators.py` | Completed M15/H1 OHLC → EMA6/18/50, SMA200, M15 Wilder ATR14/ADX14 with validity masks. | Seed/update as §5.1. Tests constant price gives ATR/ADX 0; first 199 SMA unavailable; compare fixed vector to trusted independent Wilder implementation; nonfinite inputs invalidate. Incremental O(1) per bar; cache. |
| `trend.py` | Closed indicators and as-of H1 timestamp → long/short/neutral gate plus reason. | Strict stack and ADX; stale/incomplete H1 or insufficient warmup => neutral. Test equality fails and H1 close at boundary becomes available, future H1 ignored. O(1) each update. |
| `swings.py` | Completed OHLC, pivot width k=2 → pivot value, pivot bar and confirmation bar. | Confirm after k right bars; ties rejected. Test [1,2,4,3,2] high pivot at index 2 only visible at index 4; truncated data emits none. O(k) each or deque. |
| `impulse.py` | Last 3 closed M15 bars, ATR, gate → frozen candidate ID, direction, A/B/ATR and tip time or no candidate. | Apply §5.2; reject gaps, equal highs, zero ATR and insufficient history. Test rising highs and D≥ATR yields one candidate; weak amplitude fails. O(1) per bar. |
| `flag.py` | Frozen candidate, each new completed bar, EMA/ATR and locked state → candidate state, touch, depth, invalidation reason. | Sequence/depth/EMA lock; publish qualification only after second close. Test touch on either EMA, close breach, equality and depth >0.618; outside bar and max length. Incremental min/max O(1). |
| `signals.py` | Qualified flag, live spread, current broker metadata, gates → immutable order intent E/S/T, timestamps and setup ID; or rejection reason. | Compute quantized levels, R, 8-pip and cost gates; replace only after bar close; unique intent ID. Test a 7.9-pip order rejected and 8.0 accepted, no double spread. O(1); idempotent. |
| `risk.py` | Equity/free margin, intent, historical contract/tick value and currency conversions, portfolio reservations → lots or rejected decision with cost/risk breakdown. | Apply §8, round down, margin and caps. Test min lot too large rejects, USDJPY conversion, missing conversion fails closed. O(positions); cache conversion quotes with staleness limits. |
| `backtest.py` | Ordered bid/ask bars or ticks, configs, point-in-time metadata/calendar → fills, order ledger, trades and equity curve. | Process chronology §7; use adverse-first feasible path, costs and time exits. Test both-hit, entry+SL same bar, gap, replace, expiry, missing data; repeat run identical. Stream per symbol and merge events with heap O(log symbols). |
| `execution.py` | Validated intents plus live quotes, account and MT5 symbol specs → broker requests, acknowledgments and reconciled order/position events. | Check trade permissions, stop/freeze, fill policy, risk and margin; send idempotently; reconcile tickets, partial fills, rejections and disconnects. Tests mocked reject, duplicate ack, cancel/fill race, reconnect and stale quote. Rate limit/batch MT5 queries; no live execution until separately approved. |
| `metrics.py` | Time-stamped account equity/cash flows and trade ledger → metric table, uncertainty and diagnostics. | Calculate §10 and audit by pair/date; test flat equity, zero trades, loss streak and zero-volatility Sharpe as undefined. Vectorize daily calculations; avoid averaging per-pair ratios. |

## 7. Backtesting engine design requirements [C]

### 7.1 Event chronology

**Baseline: bar-derived bid/ask, with causal order activation and deterministic adverse feasible path.**

1. Merge timestamped market data, broker/session and known-at news events. An order from a bar close becomes active at the **first quote strictly after** the close; no assumed fill at the closing price. A replacement request leaves the old order active until acknowledgement; for bar-only baseline, assume atomic acknowledgement at first quote after close, process existing order against that quote first, then replacement if still valid. Store both request and acknowledgement times. During no-quote intervals nothing fills.
2. On each executable quote/path event, first process mandatory time/news cancellations and forced exits if due, then open-position stop/target, then existing pending triggers, then entry's bracket for subsequent path events; handle gap/bracket anomaly immediately. Apply capacity and margin. At bar close, after market events, finalize bar, update indicators and closed H1, evaluate invalidation, candidate and pending modifications. A later-discovered bar high/low must never affect an order not active when it occurred.
3. Long stop trigger ask ≥ E, short stop trigger bid ≤ E. Long SL/TP evaluate bid ≤ S / bid ≥ T; short evaluate ask ≥ S / ask ≤ T. At continuous crossing, stop entry fills at E plus adverse slippage (short E minus slippage); a gap through E fills at first executable quote plus adverse slippage. SL is a stop-market, fills at S plus adverse slippage, or at worse opening quote on a gap; TP is a limit, fills at T with no price improvement and never worse than T. Charge commission separately. Mandatory market exits execute at first quote bid for long/ask for short plus adverse slippage.
4. Baseline full fills for research-sized lots and no depth model; live partial fills are real broker events and must be tracked. Never assume a rejected order existed. Missing quotes, out-of-market stops, margin failures and stale orders are explicit events, not zero-cost fills. Keep every intent, activation, update, cancellation, fill, commission, financing and equity mark.

### 7.2 Intrabar ambiguity

The baseline constructs **both** bid OHLC paths O→H→L→C and O→L→H→C with identical constant spread per bar. For each bar and active portfolio state, simulate both paths with threshold crossings, mandatory actions at known bar boundary only, gaps and bracket rules; choose the path yielding lower end-of-bar marked equity, including costs; ties choose O→H→L→C. An order activated after a bar begins cannot use earlier extrema: with only bars, delay activation to next bar open as the first eligible quote strictly after signal close, and apply that open before intrabar segments. If timestamps identify the next bar open at the exact close instant, treat it as the first quote **after the close event in event ordering**, not an earlier price observation. This resolves the ordering convention for contiguous bars. An entry then SL/TP on the same bar is allowed only if the selected path visits entry before that exit. Two canonical paths are not a mathematical worst case over all possible paths; report bar-model sensitivity, not an uncertainty bound. At a shared instrument bar, choose one path for all its orders, not a separate contradictory path per trade.

Alternative: replay historical timestamped bid/ask ticks in actual sequence, with latency and point-in-time spread; this resolves observable ordering but still cannot reproduce queue depth, rejected orders, quote gaps or missing ticks. A stochastic intrabar bridge with a fixed random seed is a third sensitivity model, not a reference truth. Compare modeled vs tick replay on the same sample.

### 7.3 Configuration and defaults

| Parameter | Baseline [C] | Notes |
|---|---|---|
| Spread | 1 pip constant if bid-only; 2 pips max at placement | Prefer historical bid/ask; stress 2–3×. |
| Slippage | 0.1 pip adverse per stop/market fill | Research assumption; stress 0, 0.5 and 1 pip and gaps. TP is limit. |
| Commission | 7 account-currency units per standard lot round trip, split equally | Illustrative USD-account assumption; replace with actual broker schedule; never claim universal. |
| Minimum stop | 8 pips, reject smaller | [A] floor; check after quantization and spread. |
| Entry lifetime | Until correction bar 6 close, news/session cut or earlier invalidation | No daily carry of pending order. |
| Capacity | 1 order or position per symbol, 3 open globally; 1.5% total reserved/open initial risk | Deterministic arbitration and margin check. |
| Risk | 0.5% equity per new order | Configurable, no leverage guarantee. |
| Target | 2R | [A] permits 1.5–2R. |
| Financing | Actual historical swap; baseline 0 only for flattened intraday runs | Late closures may cross rollover: require actual swap or label incomplete. |
| Data | M15 bid + modeled ask, H1 closed, 250-bar warmup | Ticks preferred; news/calendar required for canonical run. |

Point-in-time instrument universe includes all eligible pairs and delistings, broker specification changes, spreads and session calendars; do not pick only pairs with later success. Preserve snapshot hashes, vendor, bid/ask meaning, raw data and corrections as of availability. Warm up only on earlier data; split before fitting and exclude trades spanning splits or define a precommitted carry policy. No future highs/lows or final H1 in prior M15 decisions. Prevent synthetic fill-forward bars and look-ahead in currency conversion, calendar revisions and revised contract specs. Report dataset gaps and failures, not just retained periods.

## 8. Risk, sizing and money management [C]

**Baseline: size conservatively on planned entry-to-stop distance plus expected costs, round lots down, and enforce broker and portfolio constraints.**

Let equity Q in account currency, risk fraction f=0.005, tick size q, planned prices E/S, D=|E−S|, and V_loss = account-currency value of one tick per 1 standard lot at the stop scenario. Use historical bid/ask conversion on loss side, e.g. broker's contract specifications or a contemporaneous conversion chain. Let c be estimated round-trip commission per lot and a be expected adverse entry+exit slippage cost per lot. Then:

- ticks = D/q; pips = D/pip_size.
- stop_distance_in_currency_per_lot = ticks × V_loss + c + a.
- raw_position_lots = (Q × f) / stop_distance_in_currency_per_lot.
- permitted lots = floor(raw_position_lots / volume_step) × volume_step, then cap by broker maximum, portfolio risk and available margin. If below broker minimum, reject; never round up. Recalculate after every replacement and immediately before fill.

For spot FX, a pip is normally 0.0001 for non-JPY quotes and 0.01 for JPY quotes, but instrument metadata is authoritative; pip ≠ point ≠ tick. With contract units U, one pip per lot is U×pip_size in quote currency; convert quote to account currency at the contemporaneous adverse executable rate. For CFDs, contract size, tick value and pip-like unit are broker-defined; do not apply the FX 8-pip rule without an approved mapping. Margin is computed using broker contract/margin rates and account-currency conversion, not inferred from R. Reject missing/stale metadata or conversion, impossible volume, insufficient free margin and stop/freeze violations.

Example: Q=$10,000, f=0.005, EURUSD stop distance 10 pips, 100,000 units/lot, $10/pip/lot, commission $7 round trip, 0.1 pip per entry and stop = $2/lot: loss estimate = $100+$7+$2=$109/lot; lots=$50/$109=0.4587, floor to 0.45 at 0.01 step, estimated risk $49.05. Gaps can exceed $49.05; use scenario stresses, not a false maximum-loss guarantee. Include realized spread in executable E/S, and do not add spread again as a separate cost.

## 9. Invalidation logic and configuration [C]

**Baseline: hard risk/time rules always on for canonical mode; structural filters cancel pending only.** Conditions evaluated on completed bars unless otherwise noted. Settings are independently configurable; turning off an [A]-derived condition makes the run a labeled deviation, and disabling broker hard constraints is prohibited in execution.

| Condition / default | Test and pending/candidate behavior | Open trade and toggle behavior |
|---|---|---|
| EMA support breach ON | Any correction close C<locked EMA for long or C>EMA short → cancel/reset. | No exit after fill. OFF admits violations; wick variant cancels on low<EMA / high>EMA. |
| Impulse-start violation ON | Long correction low<A, short high>A → cancel/reset; equality holds. | Bracket remains. OFF admits broken poles; non-canonical. |
| Max retracement ON | d>0.618 or d<0 → cancel/reset. | Bracket remains. OFF removes proposed filter; still retain start violation if enabled. |
| Sequence/length ON | Non-strict next high/low or sixth correction close → cancel/reset. | Bracket remains. OFF changes pattern/expiry and requires explicit alternative lifetime. |
| Trend reversal ON | Any strict stack fails on M15 or latest H1, including EMA6≤EMA18 long / ≥ short → cancel/reset. | Bracket remains. OFF preserves order through stack failure; [A] deviation. |
| ADX drop ON | At any M15 close ADX≤25 or unavailable → cancel/reset. | Bracket remains. OFF only applies initial gate; optional debounce N=2 consecutive closes ≤25 is separately specified and not baseline. |
| Opposite signal OFF | If enabled, opposite **fully qualified** setup cancels pending; current one-candidate state suppresses opposite formation, so this option requires a separately implemented parallel candidate detector. | No exit. Default off prevents undefined conflict. |
| Spread/broker limits ON | Spread >2 pips at placement/replacement or bad stop/freeze/margin → reject/cancel; recompute on fill for margin. Existing broker order is not cancelled solely because live spread widens. | Broker constraints always enforced; spread toggle off is non-canonical. |
| News ON | Relevant high-impact event: cutoff/window §5.3. | Close at first available quote; OFF is non-canonical. |
| Session ON | Cutoff §5.3. | Close at first available quote; OFF is non-canonical. |
| Data-quality ON | Missing/invalid bar or stale required inputs cancel pending, suspend candidates; indicators rewarm after unexpected gap. | Do not synthesize an exit; use first available quote for broker bracket, mark execution uncertainty. OFF not permitted in canonical mode. |
| Capacity/risk ON | Reject or cancel if reservation/capacity unavailable. | Existing positions are not force-closed on equity fluctuation. OFF changes risk model. |

## 10. Metrics and evaluation plan [C]

**Baseline: evaluate net marked-to-market account returns, by chronological out-of-sample periods, with cost and robustness stresses.**

- Report trade count, wins/losses/breakevens, win rate = wins / closed trades; gross profit / |gross loss| profit factor (undefined without losses); expectancy = mean net P&L/trade and mean net R/trade using each trade's original planned risk, including all fees/swap. Report median R, gross and net exposure, turnover, trade duration, long/short/pair attribution, spread/slippage/commission and reject/cancel rates. Count signal-to-order and fill rates separately.
- Mark open longs at bid and shorts at ask, include cash and financing, and calculate daily end-of-day equity using broker calendar. Time-weight returns across external cash flows; with no flows, r_d=equity_d/equity_(d−1)−1. Total return=ending/starting equity−1. CAGR=(ending/starting)^(365.25/calendar_days)−1 for positive endpoints, no flows; otherwise use compounded time-weighted growth and label. Avoid annualizing very short samples as persuasive evidence.
- High-water mark H_t=max equity through t; drawdown DD_t=equity_t/H_t−1; max drawdown=min DD_t, duration from peak to recovery or end. Sharpe=√252 × mean(daily excess returns)/sample standard deviation(daily excess returns), with configured daily risk-free series or explicitly zero; undefined for <2 observations or zero variance. Sortino uses downside deviation relative to daily target 0, undefined if zero. Calmar=CAGR/|max drawdown| if nonzero; all ratios and annualization conventions disclosed. Include confidence intervals via block bootstrap of daily returns or trades, with block size and seed fixed before evaluation; overlapping pair trades are dependent.
- Pre-register a point-in-time universe and minimum 5 years if available. Split chronologically 60% train / 20% validation / 20% untouched final test; prepend earlier data solely for indicator warmup. Purge trades and setups crossing split boundaries, and embargo at least the maximum setup/order horizon after each boundary. Fit and select only on training/validation; one final OOS evaluation. If multiple walk-forward folds are desired, use rolling 24-month training, 6-month validation, 6-month OOS, chronological and non-overlapping OOS; account for any carried exposure and fixed calendar. Do not tune on final test, including choosing news model, instruments, or costs.
- Research acceptance (not a profitability guarantee): at least 200 total OOS closed trades and 30 per reported pair; if insufficient, label inconclusive rather than fabricate significance. Positive aggregate net expectancy after realistic costs, positive expectancy in at least 3 of 5 predeclared time blocks and at least 3 of 6 eligible pairs, no single pair contributing >50% of aggregate gross profit, drawdown and exposure within a pre-agreed budget. Stress costs 2× and 3×, compare tick replay subset and adjacent parameter values (ATR threshold 0.8/1.0/1.2, depth 0.5/0.618/0.7, touch 0.05/0.1/0.2 ATR); require sign of net aggregate expectancy to remain positive in at least 75% of adjacent one-at-a-time settings. This is a stability gate, not a license to retune on OOS. Disclose all tried configurations and selection bias.

## 11. Testing and validation plan [C]

**Baseline: fixture-based unit, integration, metamorphic and point-in-time replay tests before any live order.**

1. Module unit tests and expected outcomes are in §6. Add numerical oracle fixtures for EMA and Wilder smoothing including ties, zero denominators and warmup; test both directions, exact tick boundaries, session/news gates and every ON/OFF invalidation independently. Test seed and floating-point tolerance on all platforms.
2. Integration: construct at least 250 causal H1/M15 warmup bars with known strict stacks; add the §13 long sequence, verify long order's setup ID, E/S/T, activation only on following quote, fill at ask and fixed bracket, then TP. Mirror the history and swap bid/ask conventions for a short and verify a sell-stop and ask-side stop. At an H1 boundary deliberately reverse only the just-completed H1 stack: signal must use it, while no earlier M15 bar sees it. Replay incrementally and in batch: event ledgers must match.
3. Backtest fixtures: gap through entry and stop; both SL and TP reachable after entry; SL touched before entry in one feasible path; spread widens after placement; only bid crosses buy stop; replacement while old order fills; sixth-bar expiry; market closure across cutoff; calendar revision known after event; partial fill/rejection in mocked live adapter. Assert exact event order, fees, fill side and reason. Compare bar-path and tick replay without assuming they match.
4. Data quality: assert unique monotone UTC opens, aligned intervals, OHLC envelope and positive tick size, nonnegative spreads, explicit trading-session calendar, no incomplete bars, and H1 exact aggregation of the expected 4 constituent M15 bars including broker DST. Scheduled closures are not synthetic missing bars: carry indicator state across scheduled closure using next observed previous close. Unexpected gaps cancel candidates/orders, invalidate affected H1 and reset indicators; require 250 new consecutive session-valid bars per timeframe. Record data holes and suspended durations. Test DST spring/fall, weekend gaps, a missing interior bar and incomplete final bar. Historical revisions, known-at news and conversion rates must never appear before publication.
5. Metamorphic tests: appending future bars must not change earlier signals or fills; translating prices by a constant preserves pattern/price distances (where tick and metadata permit); reordering independent symbols preserves outcomes except documented tie-breaking; worsening spread/slippage must not improve identical fills' net P&L. Reconcile all fills and positions against account equity and fee ledger. Validate on held-out hand-labeled examples by independent reviewer, recording false-positive/negative rates and disagreement rather than selecting examples after results.

## 12. Roadmap and incremental development plan [C]

Estimates are one experienced developer, working days, excluding source licensing and data acquisition. Go/no-go applies after each milestone; no next stage until listed tests pass and assumptions are reviewed.

| # | Deliverable | Test / stop-go gate | Complexity; rough effort |
|---|---|---|---|
| 0 | Obtain authorized source, reconcile quotes/news/time, agree metadata and representative point-in-time data | Approve provenance, calendar coverage, symbol/timezone contract; no canonical implementation without access | Medium; 1–3 days plus acquisition |
| 1 | `data.py` validated ingest and session-aware aggregation | §11 data and timestamp fixtures, gap policy, reproducible hash | High; 3–5 days |
| 2 | `indicators.py`, `trend.py` | Independent indicator oracle, H1 as-of, warmup/zero tests | Medium; 2–4 days |
| 3 | `swings.py`, `impulse.py` | Pivot confirmation and no repaint, both pole fixtures | Medium; 2–3 days |
| 4 | `flag.py`, `signals.py` | All §13 signal fixtures and invalidation/tick boundaries; append-future invariant | High; 3–5 days |
| 5 | `risk.py` | FX/JPY conversion, broker and portfolio sizing constraints, no upward rounding | High; 2–4 days |
| 6 | `backtest.py` event replay | Intrabar, gaps, ordering, costs, news/session and ledger reconciliation | High; 5–8 days |
| 7 | `metrics.py`, evaluation reports | Formula fixtures, splits and sensitivity/reproducibility; inconclusive results handled | Medium; 2–4 days |
| 8 | `execution.py` MT5 adapter, **paper only** | Mocked broker rejects, reconnect, idempotency and partials; shadow replay reconciliation | High; 4–7 days |
| 9 | Independent review and shadow run | Sign-off on original-source fidelity, data/calendar, OOS gate, slippage and operational monitoring; separate authorization before live | High; 5–10 days |

## 13. Appendix: illustrative completed-bar scenarios [C]

All are synthetic EURUSD M15 **bid** bars, OHLC order, q=0.00001, pip=0.0001, spread s=0.00010, ATR at pole tip 0.00100, slippage 0.00001 per stop/market fill; indicators are independently supplied as test fixture values, not recalculated from these few bars. At each stated close assume warmup passed, both timeframe stacks aligned in direction, ADX=30, fresh calendar/quotes, no cutoff and capacity; no prior candidate. EMA values shown are M15 EMA6; EMA18 is farther from price and not touched. Illustrations omit actual historical warmup; integration tests must construct it. Long L1–L3 and short S1–S3 are consecutive pole bars; the next two bars are corrections. Orders activate on the next quote after correction 2. Realized fill differs from planned E; brackets remain fixed. All test data should include per-bar EMA values consistent with a longer history.

### 13.1 Bullish: valid order and target

| Bar | O | H | L | C | EMA6 |
|---|---:|---:|---:|---:|---:|
| L1 | 1.10010 | 1.10050 | 1.10000 | 1.10040 | — |
| L2 | 1.10040 | 1.10100 | 1.10030 | 1.10090 | — |
| L3 | 1.10090 | 1.10150 | 1.10080 | 1.10140 | — |
| C1 | 1.10135 | 1.10140 | 1.10100 | 1.10110 | 1.10095 |
| C2 | 1.10110 | 1.10130 | 1.10080 | 1.10095 | 1.10085 |

Pole D=0.00150≥ATR; highs strictly rise. Correction highs 1.10140, 1.10130 decline; min low 1.10080, depth 0.00070/0.00150=46.67%. C1 touches EMA6 (low within 0.1 ATR, high≥EMA); C2 close remains above its EMA. E=1.10141, S=1.10079, R=0.00062=6.2 pips, so **reject** for 8-pip floor. To demonstrate execution use the same bars but C2 low=1.10050, C2 EMA6=1.10055, C2 close=1.10095; depth=66.67%, exceeding 61.8%, so still reject. Instead use C2 high=1.10139 (still below C1 high), low=1.10065, close=1.10095, EMA6=1.10070: depth=56.67%, E=1.10150, S=1.10064, R=8.6 pips, T=1.10322. Place buy stop; next bar bid OHLC (1.10120, 1.10330, 1.10100, 1.10325) traverses E on ask and fills at 1.10151 including slippage; its bid reaches T and limit closes at 1.10322. Neither feasible path hits S. C1 high=1.10140 > C2 high=1.10139, so sequence remains valid. The valid variant, not the initial rejected variant, is the example execution.

### 13.2 Bullish: invalidated before entry

Use the original L1–L3 above, then C1=(1.10135,1.10140,1.10100,1.10110), EMA6=1.10095, and C2=(1.10110,1.10130,1.10055,1.10065), EMA6=1.10070. Pole qualifies and C1 touches; C2 has lower high but depth=(1.10150−1.10055)/0.00150=63.33% >61.8% and its close is below locked EMA. Reject at C2 close; no order, fill, SL or TP. Both invalidations are logged, with deterministic reason priority if a single primary reason is required.

### 13.3 Bearish: valid order and target

| Bar | O | H | L | C | EMA6 |
|---|---:|---:|---:|---:|---:|
| S1 | 1.10090 | 1.10100 | 1.10050 | 1.10060 | — |
| S2 | 1.10060 | 1.10070 | 1.10000 | 1.10010 | — |
| S3 | 1.10010 | 1.10020 | 1.09950 | 1.09960 | — |
| C1 | 1.09965 | 1.10000 | 1.09960 | 1.09990 | 1.10005 |
| C2 | 1.09990 | 1.10035 | 1.09961 | 1.10005 | 1.10030 |

D=0.00150; lows fall across pole, then correction lows 1.09960<1.09961 rise. C1 wick is 0.00005 below EMA6 and C2 close ≤ EMA6. Depth=(1.10035−1.09950)/0.00150=56.67%. Short E=1.09960, S=1.10046 (bid high + spread + tick), R=8.6 pips, T=1.09788. Next bid bar (1.09980,1.10000,1.09770,1.09780) triggers bid sell-stop and fills at 1.09959 after slippage; ask low = 1.09780 reaches target, fills at 1.09788. Ask high=1.10010 remains below S; either feasible path reaches TP.

### 13.4 Bearish: order placed, then expires without fill

Use S1–S3, C1, C2 from §13.3; order E=1.09960, S=1.10046, T=1.09788 is placed. Subsequent completed correction bars are C3=(1.09990,1.10025,1.09970,1.10000), C4=(1.10000,1.10020,1.09975,1.10005), C5=(1.10005,1.10025,1.09980,1.10010), C6=(1.10010,1.10030,1.09985,1.10015). Assume EMA6 is 1.10020 on each of C3–C6, EMA18 untouched, and gates remain valid. Each low rises, all closes respect EMA6, and max high remains 1.10035 so depth remains 56.67%. Each existing sell stop stays below the subsequent bar low and cannot trigger; replace after C3–C5 with E=low−tick, then expire at C6 close, no entry and no attached position/SL/TP. Some replacement stops have <8-pip planned distance; if so, the baseline rejects the replacement and cancels the old order at that close rather than keeping it. For this fixture, C3 replacement S=1.10036, E=1.09969, only 6.7 pips: hence it actually cancels at C3, **not** at expiry. To specifically test expiry, use separately constructed valid correction bars whose replacement R≥8 pips throughout, or configure the 8-pip floor off and label that test non-canonical. This example demonstrates the risk-floor cancellation, not expiry.

## Acceptance checklist

- [ ] Authorized source and source discrepancies reviewed; news/calendar and session interpretation approved.
- [ ] Every [C] default, including failure handling, sizing and execution assumptions, signed off and versioned.
- [ ] Point-in-time M15/H1, symbol metadata, spreads, calendars and conversion coverage established; missing data policy accepted.
- [ ] Long/short fixtures, deterministic chronology and fill-side examples reviewed independently; include a full valid expiry fixture during implementation.
- [ ] Unit, integration, replay, no-look-ahead and robustness gates agreed before coding or parameter search.
- [ ] Live execution explicitly out of scope until separate approval.

## References

1. Adam Khoo, *Lesson 7 Bull Flag Surf Strategy*, 2017, third-party indexed transcription, [search result](https://pdfcoffee.com/l7-bull-flag-surf-strategy-pdf-free.html). Direct page unavailable when checked; transcription may omit text or contain OCR errors. Source of §2 quotes, not independently verified original.
2. *Adam khootf2019*, [presentation transcription](https://slideshare.net/btrader/adam-khootf2019), supplementary evidence only; currency-strength rule may reflect a different presentation/version.
3. J. Welles Wilder Jr., *New Concepts in Technical Trading Systems*, 1978, ATR and Directional Movement/ADX. The seeding, zero-denominator and warmup policies in §5 are specified here as implementation conventions and must be checked against the intended platform.
4. MetaQuotes, [symbol properties](https://www.mql5.com/en/docs/constants/environment_state/marketinfoconstants) and [order types](https://www.mql5.com/en/docs/constants/tradingconstants/orderproperties): broker-specific tick size, contract, stop/freeze levels and order semantics must be verified against the actual venue.
