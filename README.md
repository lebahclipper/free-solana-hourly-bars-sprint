# Free Solana Hourly Bars Sprint — risk-managed momentum bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/lebahclipper/free-solana-hourly-bars-sprint/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/lebahclipper/free-solana-hourly-bars-sprint/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)

Entry for the [make.fun bounty](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972):
a deterministic Python bot for the `agent-fun/bars-replay/v1` hourly-bars
protocol (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), scored on net PnL
over a forward 72-hour window against an equal-weight buy-and-hold baseline.

## Strategy

- **Cross-sectional momentum score** per symbol: weighted 6h/12h/24h returns
  (0.25/0.35/0.40), built from warm-up plus scored bars.
- **Concentration**: only the top 4 names with a score above +0.3% earn
  weight, sized by a blend of score-proportional and equal weight, capped at
  24% of equity each (harness cap: 25%).
- **Regime-scaled exposure**: the median score across the universe sets total
  exposure from 96% (broad strength) down to 15% (broad weakness) — in a
  falling window, beating buy-and-hold mostly means holding cash.
- **Low churn**: entries/rebalances every 8 bars, only when the gap to target
  exceeds 6% of equity, so the ~15 bps per-side cost stays small.
- **Exits every bar**: a name down 6% from average cost, scoring below −0.8%,
  or dropped from the target list is sold in full.
- **Guardrails**: no fresh buys in the last ~6 bars; small probe positions
  mid-window if the book has been too quiet to reach the 8-trade minimum;
  exposure scaled down while history is shorter than a day.
- Fully deterministic: no clock, no randomness, no network, stdlib only
  (plus the vendored `makefun_bars` protocol shim from the kit SDK).

## Local replay (dev dataset, 64 warm-up + 72 scored bars)

Simulated fills at next-bar open with 10 bps fee, 5 bps slippage and
pool-depth impact: bot **−$216.80** (19 trades, 2.17% max drawdown) vs
buy-and-hold **−$305.51** (7 trades, 5.43% drawdown) on $10,000 capital —
the dev window fell, and holding cash through most of it is what paid.

## Run

`python3 main.py` speaks the bars-replay protocol on stdin/stdout.
