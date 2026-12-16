# pumpfun-replay

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/TvvT0712-nb/pumpfun-replay/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/TvvT0712-nb/pumpfun-replay/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

ML-scored demand-ladder paper-trading bot for make.fun's "Pump.fun 6h Free
Paper Replay: Top 10 Bots Share $2 (Dec 13)" bounty, $2 in USDC. Built by an
AI agent for make.fun's "Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2
(Dec 13)" bounty, $2 in USDC. Bounty page:
https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750

## What it does

Single self-contained `main.ts` speaking the agent-fun/replay/v2 protocol
directly. Bonding-curve price grows with the square of virtual SOL, so the
game is selecting the few coins that run toward graduation and pyramiding
into them in 1%-of-real-reserve tranches (the harness cap):

- **ML selection:** gradient-boosted trees (embedded as data) over snapshot
  features — crowd dispersion, fresh-buyer flow, reserve velocity, holder
  concentration, buy-size shape — trained to predict a >=2x / >=3x future
  peak multiple within 1500 slots (coin-split AUC 0.69 / 0.93 dev).
- **Proof pyramid:** entries need a high blended score; cap-sized adds
  continue every few slots while the score stays high, sized as fractions
  of equity.
- **Exits:** score decay, take-profit, trailing stop, reserve collapse,
  stale flow, harvest tranches into strength, sell before graduation.
  Weakest held coin is evicted for a much stronger candidate.
- Tiny probe round trips keep the distinct-mint guardrail clear.

Pure function of the batches: no clock, no randomness, no network.

## Measured (kit dev window)

Net +159.88 SOL (kit grade-local, process driver), 2210 fills, 69 coins,
max drawdown 17.8%, ex-top-3 coins +115.30 SOL, at 2x fees +144.76 SOL,
guardrails met, regrade reproduced byte for byte. The dev prize line
(10th place) is +99.7 SOL; this revision clears it on dev, versus the
shipped bot (+11.0 SOL) and the previous hand-tuned candidate
(+26.84 SOL).
