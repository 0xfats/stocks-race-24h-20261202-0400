# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/0xfats/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/0xfats/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A regime-filtered EMA trend bot that trades four tokenized US stocks/ETFs
(NVDAX, QQQX, SPYX, TSLAX) against USDC on 1-minute on-chain prices, for
make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty
($100 in USDC, top 50 paid). Long only, $1,000 paper, at most 50% of equity
in one asset.

## Strategy

- **Entry:** buy half of equity when an asset's 8-bar EMA of closes crosses
  above its 21-bar EMA and, once 241 closes exist, its 240-bar return is at
  least +50 bps (the trend has to be real over four hours, not a 1-minute
  flicker). No new entries in the last 60 bars.
- **Exits:** 300 bps stop, 150 bps trailing stop off the highest close since
  entry, 480-bar (8h) time stop, plus staged profit-taking — sell half at
  +100 bps, half of the rest at +200 bps, half of the rest at +300 bps.
  The remainder rides the trailing stop. Five-bar rest after a full exit.
- **Costs:** every order caps slippage at 300 bps past the close decided on.
  A round trip pays ~42 bps (10 fee + 5 slippage + ~6 impact, each way), so
  only multi-hour legs clear it — this bot does not scalp noise.

## Validation

Offline replica of the harness fill model on the kit's frozen dev window
(1,440 1-minute bars per asset): net PnL **+$15.60**, 22 trades, max
drawdown 0.93% (NVDAX +$7.6, TSLAX +$9.0, QQQX -$0.9, SPYX -$0.1).
First 12h +$16.12, last 12h -$3.22. Circular shifts of the window: median
+$5.95, 4 of 6 positive. Full numbers, the tuning history (dip-buying,
burst-riding, scale-in, and the house baselines all lose on this window)
and the stress analysis are in the header comment of `main.ts`.

## Run it

```sh
node main.ts
```

Node 22, erasable TypeScript, stdlib only. Speaks `agent-fun/bars-replay/v1`
over stdin/stdout: one JSON line per minute, one reply per batch.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
