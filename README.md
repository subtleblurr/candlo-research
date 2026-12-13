# I tested 83 trading strategies. 2 passed.

Try enough ideas and some will look good by luck. This repo has a small script that shows how high a t-score needs to be once you count your tries, and my notes from 83 backtests. I wrote up the whole thing at https://candlohq.com/essays/83-strategies

**Correction, December 2026.** I called the intraday data MNQ futures. It was QQQ 5-minute bars scaled to Nasdaq futures prices. The opening range result is much weaker on real NQ futures, so I now treat that survivor as unproven. Details are under Result.

## Check your own backtest

How many versions did you try before one looked good? Run the script with that number:

```bash
python3 examples/noise_bar.py 30
```

With no number it prints the table used in the essays:

```
 tests   P(at least one beyond +/-1.96)  Sidak bar
     1                            5.0%       1.96
     5                           22.6%       2.57
    10                           40.1%       2.80
    22                           67.6%       3.04
    40                           87.1%       3.22
    83                           98.6%       3.42
```

The middle column is the chance that at least one worthless idea passes the usual 1.96 cutoff. The Sidak bar is the cutoff that keeps that chance at 5% across all your tries. Both assume your tries are independent. Variations of one idea aren't, so treat the bar as a guide.

You need Python 3.8 or newer and nothing else. [CHECKLIST.md](CHECKLIST.md) has the seven checks I run before I trust a result.

I haven't published the strategy code or the market data, so you can't rerun the 83 results from here.

## What was tested

I ran 83 trading strategies through my own backtests:

- 62 intraday strategies I designed and scored on scaled QQQ sessions (rounds 3 and 4 of the series, 22 plus 40)
- 21 earlier intraday and swing tests

Data:

- Intraday: 1,254 sessions of QQQ 5-minute bars scaled to Nasdaq futures prices (1,041 with full context data)
- Swing: 10.6 years of QQQ daily bars, 2016-01-04 to 2026-08-21 (2,674 bars)

Rules applied to every strategy:

- Split: parameters fit on the first 60% of the data, scored on the last 40% (cut at 2024-12-05). A strategy has to work on both halves.
- Risk model: 1 ATR stop and a 1.5R target, the same for every strategy
- Costs: 0.01% round trip on the swing tests
- Score: a t-statistic per half

## Result

2 of 83 passed. Both are provisional:

- My search found neither of them. Both rules existed before it started (the 09:30 opening range break and a published three-down-days swing effect).
- Of the 62 intraday strategies, 58 had at least 40 trades in both halves. Those 58 produced 116 t-scores with mean +0.06 and standard deviation 0.96. Pure noise would give 0.00 and 1.00. None of the 116 went above +3.
- A filtered version of the opening range rules on 16.2 years of real NQ 5-minute bars (June 2010 to August 2026, a different stop, out by 16:00, after costs) gave 1,053 trades and t +2.47. For 2010 to 2020 it was -0.15. That is inside the range of my failed strategies. An earlier profit factor figure here came from a test that let trades run into the next morning, so I removed it.
- I've checked the held-out half at least 62 times, so it's no longer a clean test set.
- The swing result is QQQ, not futures, and it returned +106% after costs over a period where buy and hold returned +552%.

All figures are hypothetical backtests on historical data. Educational only, not investment advice.

## Read the full write-ups

- https://candlohq.com/essays/83-strategies
- https://candlohq.com/essays/what-noise-looks-like
- https://candlohq.com/essays/opening-range
- https://candlohq.com/essays/the-only-hour
- https://candlohq.com/essays/three-down-days
- https://candlohq.com/essays/backtest-checklist

Text is CC BY 4.0 (see LICENSE). The script is MIT (examples/LICENSE-MIT).
