# Crypto Algo

TradingView Pine Script (v5) strategies for BTC/ETH, built and backtested in June–July 2026.
One of them (Trend Rider v2) produced a good-looking backtest on BTC daily. Four other
strategies, built to pass a crypto prop-firm evaluation, all failed the bar they were set.
Nothing here has ever been traded with real or paper money.

> **Not financial advice. Backtests are not future returns.** Read the
> [flaws and caveats](#flaws-and-caveats) section before you read the numbers as anything
> more than a learning log.

## What it is

- Five TradingView `strategy()` scripts in `strategies/`.
- The scripts generate signals only. TradingView cannot place crypto orders. The plan was
  to place orders **by hand** on Kraken spot, which is long-only.
- Every backtest number below was **read off TradingView Strategy Tester screenshots** and
  written into the project notes on the date shown. No Strategy Tester exports (CSV/trade
  lists) were kept, so **none of the numbers can be reproduced from this repository alone**.

| File | Name | Type | Timeframe tested | Outcome |
|---|---|---|---|---|
| `strategies/trend_rider.pine` | Trend Rider v2 (TR2) | Trend following, long/flat | BTC 1D | Best result; see caveats |
| `strategies/trend_rider_eval.pine` | Trend Rider v3-EVAL (TR3E) | TR2 engine + prop-eval risk rules | BTC 4H / 1D | Failed the eval bar |
| `strategies/pullback_rider.pine` | Pullback Rider (PBR) | Dip-buying in an uptrend, long only | BTC 4H | Failed; lost money |
| `strategies/vol_breakout.pine` | Volatility Breakout Rider (VBR) | Breakout after a volatility squeeze, long only | BTC 4H | Failed the eval bar (drawdown) |
| `strategies/pullback_rider_short.pine` | Pullback Rider Short (PBRS) | Fading rallies in a downtrend, short only | not recorded | Failed the eval bar |

Trend Rider v1 is described below for context but its code is gone: v2 overwrote it in the same file.

## How the strategies work

All rules are taken from the Pine code. "ATR" is `ta.atr(14)`. All signals are computed on
bar close. With TradingView's default settings, orders fill at the next bar's open.

### Trend Rider v2 — `trend_rider.pine`

- **Entry (long):** EMA(21) crosses above EMA(55) **and** close > EMA(200) (the trend filter, on by default).
- **Exit:** EMA(21) crosses below EMA(55), **or** close < EMA(200), **or** a stop at
  `average entry price − 3 × ATR`. The ATR is recalculated every bar, so the stop level moves with volatility.
- **No take-profit.** v1 had a fixed 3×ATR target that capped winners. v2 removed it.
- **Sizing:** 100% of equity per trade. No leverage, no shorts.
- **Window gate:** `afterStart = time >= timestamp(2022, 1, 1)`. Entries are only allowed from
  1 Jan 2022, because TradingView's date-range picker is a paid feature. **The file as committed
  reproduces the 2022+ test only.** To re-run the full-history test you have to remove the gate.
- **Fees/slippage:** none set in the script. TradingView's defaults are 0 commission and 0 slippage.
- **Defaults:** Fast EMA 21, Slow EMA 55, Trend EMA 200.

### Trend Rider v3-EVAL (TR3E) — `trend_rider_eval.pine`

- Same entry and exit as TR2, intended for the 4H chart.
- **Risk-per-trade sizing:** `qty = equity × riskPct% / (atrMult × ATR)`. The default is 1% risk with `atrMult` 3.0.
- **Optional shorts** (off by default): EMA(21) crosses under EMA(55) while close < EMA(200).
  The short exits on the opposite cross, on close > EMA(200), or at a stop of entry + 3×ATR.
- **Simulated prop-firm kill rules:** `strategy.risk.max_intraday_loss(4%)` and
  `strategy.risk.max_drawdown(6%)`. If the Strategy Tester halts, a real evaluation would have failed.
- `initial_capital=5000`, commission 0.06% per side (a guess at perps taker fees), no slippage set.
- `startYear` input, default 2024.

### Pullback Rider (PBR) — `pullback_rider.pine`

- **Regime:** close > EMA(200) and EMA(50) > EMA(200).
- **Entry (long):** RSI(3) crosses back up through 15.
- **Exit:** RSI(3) > 70, **or** close > EMA(21) + 0.5×ATR, **or** a stop at entry − 2×ATR, **or** after 15 bars.
- Uses the same 1% risk sizing, 4%/6% kill rules, $5,000 capital, 0.06% commission and default `startYear` 2024 as TR3E.

### Volatility Breakout Rider (VBR) — `vol_breakout.pine`

- **Entry (long):** close > the highest high of the **previous** 20 bars, **and**
  ATR < SMA(ATR, 50) (the "volatility squeeze").
- **Exit:** close < the lowest low of the previous 10 bars, **or** a stop at entry − 2.5×ATR.
- Same risk sizing, kill rules, capital, commission and `startYear` as above.

### Pullback Rider Short (PBRS) — `pullback_rider_short.pine`

- **Regime:** close < EMA(200) and EMA(50) < EMA(200).
- **Entry (short):** RSI(3) crosses back down through 85.
- **Exit:** RSI(3) < 30, **or** close < EMA(21) − 0.5×ATR, **or** a stop at entry + 2×ATR, **or** after 15 bars.
- Same scaffolding as above.

### The eval bar (fixed before results were seen, 2026-07-05)

The four eval candidates were judged against this bar:

- at least 30 trades
- profit factor at least 1.3
- max drawdown under 4.5%
- roughly a 10%/yr pace (TR3E's header says net profit of at least 10%)
- then out-of-sample checks on a 2022 window and on ETH

A candidate that failed was to be dropped, not tuned.

## Backtest results

"Not recorded" means the metric was never written down. In those cases the number is not missing from this README; it does not exist.
All runs used Kraken BTC/USD on TradingView unless stated otherwise.

### Trend Rider v1 (code no longer exists)

v1 entered on the same EMA cross as v2, with a 2×ATR stop, a fixed 3×ATR target, and an exit on the opposite cross.

| Metric | Value |
|---|---|
| Asset / timeframe | BTC/USD, 4H |
| Period | Dec 2023 → Jun 2026 |
| Net return | +6.37% |
| Max drawdown | 10.8% |
| Win rate | 57% (12 of 21) |
| Trades | 21 |
| Profit factor | not recorded |
| Fees / slippage | The original v1 code modelled a 0.26% fee plus slippage. The exact slippage value is not recorded. |
| Benchmark | BTC buy-and-hold over the same window was about +45–50%, so **v1 lost badly to holding** |

Source: `wiki/projects/crypto-algo.md` and `log.md`, entry dated 2026-06-18.

### Trend Rider v2 — BTC daily

| Metric | Full history | Recent window (the test that mattered) |
|---|---|---|
| Period | Oct 2013 → Jun 2026 | entries from Jan 2022 → Jun 2026 |
| Net return | +13,527% | +139.24% |
| Max drawdown | 25.98% | 22.61% |
| Win rate | 42.86% (9 of 21) | 33.33% (3 of 9) |
| Trades | 21 | 9 |
| Profit factor | not recorded | not recorded |
| Sharpe / CAGR | not recorded | not recorded |
| Fees / slippage | **none modelled** | **none modelled** |
| Sizing | 100% of equity, no leverage | 100% of equity, no leverage |

Sources: `wiki/projects/crypto-algo.md` and `log.md` (2026-06-18).

**Benchmark comparison, as recorded:**

- **Full history:** v2 did **not** beat buy-and-hold BTC since 2013. Holding from about $130
  returned roughly 3–4× more. v2's drawdown was smaller: 26% against buy-and-hold drawdowns of
  more than 80% (−84% in 2018, −77% in 2022, as recorded).
- **Jan 2022 → Jun 2026:** BTC buy-and-hold was recorded as about **+34% with about a −67% drawdown**.
  These figures were worked out by hand. TradingView's built-in buy-and-hold stat still started in 2013 under the code gate.
  On these numbers, v2 returned about 4× as much with about a third of the drawdown, mostly because it sat in cash through the 2022 crash.
- **Largest single trades** (from the full-history trade list): Apr 2017 → Jan 2018, +880%; Oct 2020 → May 2021, +313%.
  Recorded losing trades were small stops of about 2–7%.
- **ETH check:** with the same untouched settings, recorded as **+18.68% with a 21% max drawdown**,
  against ETH buy-and-hold "about flat to negative". The timeframe and window were **not recorded
  explicitly** (presumably 1D, 2022+). Source: project memory note, 2026-06-18.

### Trend Rider v3-EVAL (TR3E) — BTC, recorded window Dec 2023 → Jul 2026

| Variant | Net | Max DD | Trades | Win rate | PF | Result |
|---|---|---|---|---|---|---|
| 4H, longs only, 1% risk | +4.20% | 4.02% | 21 | not recorded | 1.434 | Survived the caps but far too slow |
| 4H, shorts on | −6.4% | 6.5% (**kill rule halted**) | 12 (1 win) | about 8% (1/12) | 0.137 | Failed |
| 4H, shorts on, with a changed risk setting | −6.43% | 6.43% (**kill rule halted**) | 10 (1 win) | about 10% (1/10) | 0.163 | Failed |
| 1D, longs only, 1% risk | +4.40% | 3.37% | 8 | not recorded | 1.446 | Best variant, still failed |
| 1D, longs only, 1.5% risk | +3.93% | 3.36% | 6 | not recorded | 1.684 | Failed |

Notes on the 1.5% run:

- Its trade count dropped from 8 to 6, which was flagged as a probable settings mismatch with the run before it.
- The exact risk value for the "changed risk setting" shorts run is not recorded.
- Fees: 0.06% commission per the script defaults. Whether the Properties tab was changed is not recorded.

Sources: `wiki/projects/crypto-algo.md` and `log.md`, entries dated 2026-07-05.

**Verdict recorded on 2026-07-05:** Trend Rider cannot pass the evaluation at safe sizing.

### Eval candidates PBR, VBR, PBRS

| Strategy | Asset / TF | Period | Net | Max DD | Trades | Win rate | PF | Result |
|---|---|---|---|---|---|---|---|---|
| PBR | BTC 4H | not recorded (script default start is 2024) | −2.76% | 6.20% (**kill rule halted**) | 25 | 68% (17/25) | 0.736 | Failed and lost money despite winning 68% of trades |
| VBR | BTC 4H | Dec 2023 → Jul 2026 | +9.17% | 6.17% | 35 | not recorded | 1.395 | Failed (drawdown over the 6% cap) |
| PBRS | not recorded | not recorded | not recorded | not recorded | not recorded | 62% | 1.086 | Failed (PF under 1.3) |

Sources:

- PBR and VBR: `wiki/projects/crypto-algo.md` and `log.md`, 2026-07-05.
- PBRS: only the win rate and PF were written down, in the project memory note on 2026-07-05.

VBR was the best of the eval candidates. It was shelved because its return-to-drawdown ratio
(about 1.5) is size-invariant: changing position size cannot move it to the roughly 2.2 the evaluation needed.
VBR was set aside to be retested if the market regime changed (BTC back above its 200-day EMA).

## Live and paper trading results

**There are none. No strategy in this repository was ever traded live or on paper.**

- A plan to run TR2 manually on Kraken spot was written up on 2026-07-05 and then scrapped the same day.
- The prop-firm evaluation fee was never paid, because no strategy passed the bar.

## Flaws and caveats

- **Tiny samples.** TR2's headline +139.24% comes from **9 trades**, 3 of them winners. Most of
  the return sits in a couple of large trades. With so few trades the result is close to
  anecdote, not statistics. No eval candidate except VBR reached the 30-trade minimum.
- **No fees in TR2.** The +139.24% and +13,527% numbers model **zero** commission and zero slippage.
  Kraken spot was estimated at about 0.26% per side. That would cost little over 9 trades, but it was never actually applied.
- **The out-of-sample testing is weak.**
  - The 2022+ window is a slice of the same BTC history the strategy had already been run on.
    It is not unseen data, and the window was chosen after the full-history result was known.
  - The only cross-asset check was one ETH run, and its window and timeframe were not recorded.
  - The planned gauntlet (a 2022 window plus ETH) was **never run** for any eval candidate, because each failed the first bar.
  - There was no walk-forward test, no parameter-sensitivity test, and no Monte Carlo test.
- **Overfitting and multiple testing.** The EMA lengths 21/55/200 are common defaults and were not
  optimised, which helps. But at least ten configurations across six strategy versions were tried
  between 2026-06-18 and 2026-07-05, and the best was kept. The more variants you try, the more likely the best one is luck.
- **Hindsight in the choice of asset.** BTC and ETH were picked because they are today's surviving
  large caps. A 2013 trader would not have known that. The full-history +13,527% is a hindsight number.
- **Backtest engine assumptions.**
  - Signals use only confirmed bar-close data, with no `request.security` calls, no higher-timeframe
    data and no future-bar references. VBR's bands use `[1]`. No repainting or lookahead pattern was found in the code.
  - However, stops are simulated by TradingView's broker emulator inside a single OHLC bar, which can flatter results compared with real fills.
  - The stop level follows the current ATR rather than staying fixed at entry.
  - The stop is first placed on the bar after the entry fills, so the first bar of each trade has no stop.
- **Window inconsistency.** TR3E and VBR are recorded as "Dec 2023 → Jul 2026", but their
  default `startYear` blocks entries before 1 Jan 2024. The Dec 2023 date probably reflects the
  chart's data range rather than the first trade. This was not confirmed.
- **No primary evidence in the repo.** Every number was copied from screenshots into notes. The
  screenshots and trade lists were not kept, and Strategy Tester settings changed in the
  Properties tab, such as fees or sizing, are not reliably recorded.
- **Leverage risk.** A pivot to about 3× leveraged futures was discussed on 2026-06-18 and never tested or carried out.
  - At 3× leverage, liquidation comes at roughly a −33% move against the position.
  - TR2's 3×ATR stop can sit far from entry, and on volatile coins it can sit outside the liquidation distance. One recorded example: a 15–24% stop against about −19% liquidation at 5× on UNI. In that case the exchange liquidates the position before the strategy's own stop can fire.
  - Funding costs on weeks-long perps holds were estimated at about 10%/yr.
  - The working rule written down was: maximum leverage must be below 1 / stop distance.
- **Regime dependence.** The long-only strategies need a bull market. The eval candidates were
  all tested through a BTC downtrend, and the strategies sit in cash or bleed in chop and bear markets.
- **Win rate is not edge.** PBR won 68% of trades and lost money (PF 0.736). PBRS won 62% with a PF of only 1.086.

## Status

**Paused.** The last activity was on 2026-07-05.

- Every eval candidate failed its pre-set bar.
- The manual TR2 deployment was scrapped.
- The only remaining plan was to wait for BTC to close back above its 200-day EMA, then retest VBR.

## Using the scripts

1. Open a `.pine` file in a plain text editor and copy from there. Copying from a chat window
   or a web page can inject smart quotes that break compilation.
2. Paste the code into TradingView's Pine Editor and add it to a chart, for example `KRAKEN:BTCUSD` on 1D for TR2 or 4H for the others.
3. Read the results in the Strategy Tester. Set realistic commission and slippage in **Properties** before believing any number.

## Disclaimer

This repository is a personal learning log. **It is not financial, investment or trading advice.**
Backtested performance is hypothetical, comes from a small number of trades, and is not
evidence of future returns. Crypto assets are highly volatile, and leveraged trading can lose
your entire stake quickly. Do not trade money you cannot afford to lose, and do not trade on
the basis of anything here.

## License

MIT. See [`LICENSE`](LICENSE). You need your own API keys and accounts for any service this code talks to. None are included.
