# makefun-btc-ledger

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/sayaaku12/makefun-btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/sayaaku12/makefun-btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

FinalBot: a paper-trading bot that starts with 1 BTC and trades ETH, SOL and RAY against BTC on 15-minute candles. 24h-high breakout entries (128-candle lookback, +1.25%), 2% trailing stop, plus an eligibility-insurance leg so the run always has at least one filled trade. Practice window: score 1.000824 BTC (final 1.009155 BTC, 0.83% worst drawdown, 5 trades).

## Run it

```sh
node main.ts
```

Reads one JSON candle line per line from stdin (`{"asset":"ETH","t":...,"open":"...","high":"...","low":"...","close":"...","volume":"0"}`) and answers each with one JSON decision line (`{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`, N 20–100). Exact BigInt arithmetic, no floats, no clock, no randomness, no network. See STRATEGY.md for the full strategy.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
