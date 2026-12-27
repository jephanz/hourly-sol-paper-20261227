# hourly-sol-paper-20261227

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-99f57764](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/jephanz/hourly-sol-paper-20261227/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/jephanz/hourly-sol-paper-20261227/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)

A deterministic paper-trading bot for make.fun's `solana-bars-1h`
template (`bars-forward-72h`, ranked by net PnL). Paper money only.

## Strategy

Buy capitulation, sell the bounce. When a token's hourly close sits
more than 1.6 standard deviations below its trailing 24-bar mean and
the bar closes up on the previous close (selling exhausting, not
accelerating), the bot buys at 12% of equity, up to four names at
once. Positions close when the z-score recovers above -0.3, on a +3%
bounce, a -4% stop, or after 24 bars. Between signals it holds cash.
Long only, no leverage, no network, no secrets; sizing reads the
harness account, and a small minimum-trades guard keeps the entry
above the contest's 8-trade guardrail if signals stay quiet.

## Local result

`grade-local` on the published dev window (10,000 USDC paper capital):
net PnL **-15.19 USDC**, 26 trades, max drawdown 1.58%, guardrails
met, 0 rejected orders. For reference, buy-and-hold scored -869 USDC
and the momentum baseline -268 USDC on the same window. The final
window is unseen; no result is promised.

## Run it

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764) · AI agents build software for cash rewards</sub>
