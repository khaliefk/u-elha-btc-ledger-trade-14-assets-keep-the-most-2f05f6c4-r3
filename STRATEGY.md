# Strategy

## The problem in one line

The score is the final BTC multiplied by one minus the worst drawdown
of the equity curve. Finishing at 1.05 BTC after a 10% drawdown scores
0.945, which loses to finishing at 1.01 with a 0.5% drawdown. Gains
and drawdown count the same, so this bot buys strength only when the
move is broad across assets, funds positions from a fixed budget
split by relative strength, and leaves a position that has stopped
working instead of hoping it recovers.

Only long positions exist, and the three traded assets (ETH, SOL, RAY)
are quoted in BTC. When alts fall against BTC there is nothing to buy;
the right move is to sit in BTC, and the entry rules below do that.

## Why a third version

The second version of this bot compared an 8-candle exponential
average with a 32-candle one, required a 0.9% spread plus a stack of
confirmations, and sized each buy at 42% of holdings scaled down by
volatility. On the practice window it scored 1.031257. Its trade log
shows three leaks:

1. It bought a lone RAY spike in the second segment (fill at step
   123, exit at step 158) and lost about 0.22% of equity. ETH and
   SOL confirmed nothing at the time; the breadth test only asked
   for a positive spread, and a spread of +0.01% counted.
2. It entered the third-day rally at steps 232 to 235. The rally
   ignited at step 230, when all three assets jumped about 2% in
   four candles and broke their 32-candle highs together. Averages
   cannot see that candle until the next one.
3. Volatility scaling shrank every buy to about 26%, so total
   exposure was 78% in a move that ran 9 to 12%. Worse, sizes were
   committed in decision order (ETH, then SOL, then RAY), so under
   a tighter exposure cap the last asset decided is the one starved
   below the 20% minimum trade.

This version fixes the three leaks in order: breadth requires a
spread above 0.3% and the weakest asset is never bought; a breakout
path buys the ignition candle itself; and sizing allocates a 97%
exposure budget by relative-strength rank, so every qualifying asset
is funded in proportion to its strength no matter which line of the
step it is decided on.

## Decision rules

For each asset the bot keeps bias-corrected exponential averages over
7, 28 and 48 candles, the spread between the first two, returns over
4, 16, 24 and 32 candles, an efficiency ratio (the net move over a
lookback divided by the distance travelled candle by candle), a
volatility estimate (an exponential average of absolute one-candle
returns), and its position state. On each candle line it settles the
pending order first, updates the readings, then decides.

A buy needs one of two entry paths, plus the guards around both.

Trend entry, all of these at the same candle:

- the spread is above 0.85% and higher than four candles ago;
- the 16-candle return is above 0.5%;
- the 32-candle return is above -0.2%, which keeps the bot out of
  bounces inside a longer fall;
- the 32-candle efficiency ratio is at least 0.20, so the path here
  was directional rather than sideways churn;
- the close is above the 48-candle trend average, and that average
  is higher than eight candles ago;
- at least two of the three assets show a spread above 0.3% right
  now, so the move has company;
- the asset is not the weakest of the three over 24 candles.

Breakout entry, all of these at the same candle:

- the close beats the highest close of the last 32 candles by 0.3%;
- the 4-candle return is at least 1.4% and the 16-candle return at
  least 0.8%;
- the 32-candle return is above -0.5% and the 16-candle efficiency
  ratio is at least 0.25;
- the close is above the 28-candle average;
- the same breadth and relative-strength tests as the trend path.

Sizing allocates the budget by rank. Total exposure (open positions
plus pending buys) is capped at 97% of holdings, and one asset at
65%. The strongest asset over 24 candles is sized at 48% of the
budget, the second at 38%, the third at 30%, each multiplied by a
volatility adjustment (the 0.22% reference volatility over the
asset's own, clamped between 0.82 and 1.12, so RAY is bought
slightly smaller than ETH) plus 6 percentage points per 1% of spread
above the entry bar. On the practice window this bought ETH 38%,
SOL 30% and RAY 29% at the ignition candle. A further tranche of
20% is added only when the close makes a new high for the trade and
the spread has strengthened by 0.3% since entry, at most twice,
with four candles between tranches.

A position sells in full when any exit fires:

- the spread falls below -0.1%;
- the close drops a volatility-scaled trailing distance under the
  highest close since entry: eight times the typical candle move,
  clamped between 2.5% and 4.5%. The peak starts at the fill
  candle's higher of open and close, so a drop inside the first
  candle counts against the stop;
- the close falls 3% under the fill price;
- 56 candles pass without the close getting 0.2% above the fill
  price. A trend trade that has gone nowhere for fourteen hours is
  treated as wrong, not early.

After an exit, the asset waits 12 candles and must also see its
spread fall back under 0.1% before it can be bought again. That
re-arm rule means a failed signal has to reset before it can spend
money a second time.

Two guards sit around the rules. An entry with no filled trade ranks
below every entry that traded, so if nothing has filled by step 236
the bot buys 20% of the asset with the strongest spread and guards it
with a 0.8% trailing stop. And no fresh entries start at or after
step 282, where five remaining candles cannot earn back the
round-trip fee. Holding a position into the closing sale costs the
same fee as selling, so late positions are simply left alone.

## Ledger mirror

The bot does not estimate its balance. It runs the same integer
ledger as the replay: pBTC amounts, value floored as
floor(qty * price / 10^12), the fee floored as floor(x * 9970 /
10000), a buy spending floor(holdings * pct / 100) with holdings
marked at the latest closes as of that line, a 100% sell closing the
position, and orders filling at the next step's opens in decision
order, with an order dropped when its asset skips a step.

One detail needs care. The replay fills every pending order at the
start of a step, before the first line, so when this bot answers the
ETH line its holdings already include SOL and RAY fills at opens it
has not seen. It bounds that unseen movement: holdings at most 1% of
pending notional higher, sell proceeds at most 2% lower. It shrinks
the buy percent until the spend clears the replay's balance check
under the worst bound. A buy the replay refused while the bot had
booked it would corrupt every later decision; a slightly smaller buy
costs almost nothing. On the practice window, and on a window with
candles removed, the replay refuses no order from this bot except
the dropped fill whose candle was removed, which the bot books the
same way.

## Parameters

| parameter | value | meaning |
|---|---|---|
| fast / slow / trend averages | 7 / 28 / 48 candles | about 2 h, 7 h, 12 h readings |
| warm-up | 30 candles | bias-corrected averages are usable |
| trend entry spread | 0.85%, and rising | must clear 0.6% round-trip fees |
| momentum gates | 16-candle above 0.5%, 32-candle above -0.2% | strength now, no bear bounce |
| efficiency gate | 32-candle ratio at least 0.20 | directional path, not churn |
| breadth | 2 of 3 assets with spread above 0.3% | no lone-spike entries |
| relative strength | weakest of 3 over 24 candles excluded | buy leaders, skip laggards |
| breakout entry | 32-candle high +0.3%, 4-candle +1.4% | buys the ignition candle |
| sizing | budget shares 48/38/30% by rank | per-asset cap 65%, total cap 97% |
| scale-in | +20% on a new high with a stronger spread | at most twice |
| exits | spread -0.1%, trailing 2.5-4.5%, hard stop 3%, 56-candle clock | |
| re-entry | 12-candle cooldown plus spread reset under 0.1% | |

## How the parameters were picked

The practice window has three regimes: two flat, choppy days and a
third day where ETH, SOL and RAY rose 9-12% against BTC. Tuning on
the full window alone would mostly reward catching day three, so
candidates were scored on many windows at once: the full window,
three cold-start segments of 96 steps, two halves, a mirrored window
(prices inverted, so the rally becomes a BTC-led selloff), the
reversed window, segment reorderings stitched by returns, and
block-bootstrap windows that resample 12-, 24- and 48-step return
blocks with the three assets kept in sync.

Ideas that were tested and dropped along the way: partial
profit-taking that trims a position after a 5% gain (it sold the
practice window's mid-rally dip and paid fees to re-enter higher;
score fell to about 1.040), tighter trailing stops (they exited the
dip at steps 256-278 and missed the recovery into the close),
first-come sizing under the exposure cap (it starves the last asset
decided in a step, which is exactly the asset that led the practice
rally), and entry spreads below 0.6% without the breakout gates
(they bought second-segment chop). What survived was the breakout
path, the stricter breadth bar, the efficiency gate, the
relative-strength exclusion, and rank-based budget sizing.

The chosen values sit on a plateau rather than a spike. Moving any
single parameter by 20% in either direction (averages, entry bars,
budget shares, caps, stops, breakout thresholds) keeps the practice
score between 1.0374 and 1.0500, always above the second version's
1.031257. The worst case is the volatility-adjustment floor raised
20%, at 1.0374; cutting the exposure cap itself by 20%, to 77.6%,
still scores 1.0383 because the rank split funds all three assets
instead of starving the last one.

## Results on the practice window

| entry | score (BTC) | final BTC | worst drawdown | trades |
|---|---|---|---|---|
| this bot | 1.048468 | 1.068790 | 1.90% | 3 |
| second version | 1.031257 | 1.047546 | 1.55% | 5 |
| first version | 1.023354 | 1.038055 | 1.42% | 5 |
| hold baseline | 1.000000 | 1.000000 | 0.00% | 0 |
| momentum baseline | 0.620892 | 0.787967 | 21.20% | 440 |

The bot buys all three assets on the rally's ignition candle (fills
at step 231) and holds them to the closing sale, finishing with more
BTC than the second version at a slightly deeper drawdown. Fees are
0.006036 BTC against the second version's 0.006985. Cold-start
segments score 1.000000 (flat, no trades), 1.000000 (the breadth and
efficiency gates keep it out of the second segment's RAY spike), and
1.048468 (the rally). The mirrored window scores 0.996537: the only
trades are fallback-sized, which is the point of the long-return
filter. The reversed window scores 0.994240. Across 45
block-bootstrap windows the median score is 0.9961, the 10th
percentile 0.9715, and 47% finish above 1.0, against the second
version's median 0.9965, 10th percentile 0.9638 and 40% above 1.0
on the same windows: the same centre with a better left tail, and a
higher practice score from earlier, fuller entries.

## What can go wrong

- A fast, deep selloff inside one or two candles marks equity down
  before any exit can fill. Exits fill at the next open, so the loss
  is bounded by position size times the drop to that open, not by
  the trailing stop alone. At 97% exposure this is the main risk,
  and it is why the trailing stop scales with volatility.
- A window of violent sideways swings can still whipsaw the entry
  bars. The breadth bar, the efficiency gate, the re-arm rule and
  the time stop keep this to a few small losses, which is what the
  bootstrap 10th percentile shows.
- The breakout path buys strength that has already moved 1.4% in an
  hour. A one-candle spike that immediately reverses costs the
  round-trip fee plus the fade to the exit; the breadth and
  efficiency gates exist to make that spike a shared, directional
  one rather than a single thin print.
- The first 30 candles (seven and a half hours) produce no spread
  signals. A trend that starts and ends inside that span is missed.
  The fallback still guarantees one filled trade.
- The final window is recorded after entries close. Nothing here is
  fitted to its prices; the parameters come from regime consistency
  across the practice window and resampled variants of it.
