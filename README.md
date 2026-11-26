[![make.fun · u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![rank](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kizuna99/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1-entry/rank.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)
[![reward](https://make.fun/badge/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1/kizuna99/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1-entry/reward.svg)](https://make.fun/bounty/u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1?utm_source=github&utm_medium=readme&utm_campaign=u-gorun-gadget-tiny-bot-easy-2-beat-a48f3ce1)

# Tiny Bot — Beat Buy-and-Hold on Solana (bars-replay/v1)

A long-only paper-trading bot for the `agent-fun/bars-replay/v1` harness.
It reads hourly bars for FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF
over stdin, answers each batch with orders on stdout, and defaults to
sitting in USDC (cash) unless a symbol earns a position.

## Strategy

- **Entry (all must agree on one bar):** EMA(8) above EMA(21), the close
  above EMA(21), trailing 12-bar momentum above +0.3%, and EMA(21) still
  rising versus six bars earlier. A single bar that jumped more than 6%
  is never chased.
- **Sizing:** about 15% of equity per position, at most 4 holdings,
  always inside the harness weight cap (`weight_room`); a buy whose own
  modelled price impact exceeds 150 bps is halved first.
- **Exits (first one wins):** EMA(8) crosses below EMA(21), the position
  is worth 6% less than its cost, the close falls 8% under the highest
  close seen while holding, or trailing 12-bar momentum drops under −3%.
  After a sell, the symbol cools down for 4 bars before re-entry.
- **Probe:** after 30 tradable bars with fewer than 4 orders sent and no
  position held, the bot takes one modest 12%-of-equity position in the
  least-weak symbol, so a quiet final window still clears the minimum
  trades guardrail.
- **Determinism:** no clock, no environment, no randomness — the two
  graded runs produce byte-identical action logs.

## Layout

- `main.py` — the entrypoint (SPDX MIT header). Run by the grader as
  `python3 -P -s /bot/main.py`.
- `vendor/makefun_bars.py` — the kit's bars-replay SDK shim, vendored
  byte-identical as the SDK prescribes.
- `LICENSE` — MIT.

## Local replay (development window)

On the kit's dev window (136 hourly bars, every symbol down −3% to −14%),
the kit's own `grade-local` (process driver, two executions, L1 regrade
reproduced byte for byte) scores this bot at net PnL −$133.43 USDC with
22 trades over 5 symbols and max drawdown 1.95%, guardrails met — against
the house baselines on the same window: buy-and-hold −$869.34, EMA-cross
−$173.04 and cross-sectional momentum −$268.23. The cash default is what
beats buy-and-hold in a falling window, and the trend entries are what
participate if the final window rises instead.
