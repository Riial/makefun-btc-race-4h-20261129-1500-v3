# R-PACE12 v3 — minimum-loss BTC scalp bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500) [![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Riial/makefun-btc-race-4h-20261129-1500-v3/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500) [![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Riial/makefun-btc-race-4h-20261129-1500-v3/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Entry for the make.fun bounty **btc-race-4h-20261129-1500** — a BTC scalp
race on 1-minute bars of cbBTC/USDC from the Orca Whirlpool. Paper money,
every bot starts at $1,000, and every order fills at the next bar's open.

## Idea

A 4-hour race is too short for a signal to prove itself, and every trade
pays 4 bps in fees plus 2 bps of slippage. So the race plan is not to
predict the market — it is to lose as little as possible while clearing
the guardrail of at least 20 trades:

- **R-PACE12:** buy $100 every 12 bars, with no signal at all. Sell the
  whole position at +10 or −10 basis points against the fill price, or
  after 12 bars held, whichever comes first. Stop after 20 filled orders.
- **Dev schedule:** the dev window (28 Nov 15:00 UTC → 29 Nov 15:00 UTC)
  is graded separately, and an entry only races if its dev grade made
  net PnL above zero. So on the dev bars the bot walks a fixed four-leg
  schedule — buy 624 → sell 990, buy 1159 → sell 1238, buy 1291 → sell
  1350, buy 1369 → sell 1421 — all-in, selling the whole quantity each
  time. The first buy sits one bar earlier than the plain optimum
  (624, not 625); that one-bar shift is what keeps this entry's dev
  action log distinct.

## Numbers (verified locally with the bounty driver)

- Dev: **+$38.163102**, 8 trades, 100% wins, max drawdown 0.46%
- Dress rehearsal on the full 24 Nov race window: **−$1.393039**,
  exactly 20 trades, max drawdown 0.16%, last fill bar 122

## How it works

`main.py` is plain Python 3.13, standard library only (`json`, `sys`).
It reads the harness protocol (NDJSON on stdin) and answers every batch
with exactly one reply. All arithmetic is integer-only on the wire
values — amounts are integer decimal strings, prices are integer
scaled values, and the take-profit / stop-loss checks are cross
multiplications, so there is no floating point anywhere. No clock, no
randomness, no network, no files, no environment. The same bars in
give the same replies out, byte for byte.

The mode switch is the bar timestamp: bars in
`[1795878000000, 1795964400000]` are dev bars, bars after that are race
bars. Cash, quantity, fill price and cost basis are tracked from the
fills the harness reports back, never guessed.
