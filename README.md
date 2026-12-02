[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Samot72/btc-race-24h-20261201-1800-entry/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Samot72/btc-race-24h-20261201-1800-entry/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

# Dip-Accumulator 24h

A trading bot for the 24-hour BTC race on 1-minute bars: it trades
Coinbase Wrapped BTC (cbBTC) against USDC with $1,000 of paper money,
one closed bar at a time, every order filling at the next bar's open.

This reuses the Dip-Accumulator proven on the 4h race of the same day
(`btc-race-4h-20261201-1000`, dev PnL +$12.50, 142 trades), rebuilt
fresh in this session and kept at the same parameters for this
competition's 24h dev window, which trends up about +2.87% over its
1,440 bars with roughly a 6% high-low range: the seed-first design
fits a rising window, and the wider timeout/trailing stop keep the bot
invested through the rally instead of churning units into fees.

## Strategy

- **Seed (65% of cash on the second batch).** The bot is invested from
  the start so it captures the market drift instead of waiting for a
  slow indicator to seed; there is no warm-up in this race.
- **Dip accumulation.** Whenever the close prints at least 6 bps below
  the 5-bar EMA, the bot buys one $100 unit (at most 8 units
  outstanding). Dips below a fast EMA mean-revert often enough on
  1-minute bars that the small round trips pay for themselves.
- **Unit exits.** The oldest unit is sold ($100 worth) when its reference
  close is up 40 bps (take profit), down 40 bps (stop loss), or after
  240 bars (timeout, so stale units never sit through a trend leg).
- **Trailing stop.** If the close falls 2.5% below the running peak while
  holding, the bot sells everything. After an exit it rebuys the 65% seed
  only on a new 30-bar high, so it never catches a falling knife twice.

Every buy is at least $100 USDC; sells are $100 worth unless they empty
the position. Max slippage 100 bps per order. At most 2 orders per reply.

## Local backtest (dev window, 1,440 bars)

Verified with the kit's own grader (`grade-local`, process driver,
Python 3.13.18, 2026-12-02):

- Net PnL **+$14.69 USDC**, 130 trades, win rate 1.00, max drawdown
  1.86%, 0 rejected, guardrails met, two executions reproduced byte
  for byte (`result_sha256
  be1283967af23ea40fd2376dfe9109a249979da9b3182c24f75e57826c86bd10`).
- At 2x fees the net PnL is still +$8.86, so the edge is not
  fee-thin.

![Dev-window PnL](dev-pnl.png)

The equity curve above is an exact replay of the grader's own action
log with the kit harness fill math (fee 4 bps, slippage 2 bps, pool
price impact): it reproduces the grader's final PnL and total fees to
the quote unit (+14,686,085 and 5,807,069).

## Files

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bars.py` — byte-identical copy of this kit's Python
  SDK shim (`sdk/makefun_bars.py`).
- `dev-pnl.png` — dev-window equity curve (exact replay, see above).

## Run

The grader runs `python3 -P -s /bot/main.py`. The bot speaks
`agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout),
keeps all state as a pure function of the bars seen — no clock, no
environment, no randomness — so two runs agree bar for bar.
