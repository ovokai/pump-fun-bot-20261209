# Pump.fun Dip-Rider Bot

[![u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/ovokai/pump-fun-bot-20261209/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/ovokai/pump-fun-bot-20261209/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Bot Sprint](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) on make.fun (`pumpfun-replay`, `pumpfun-forward-6h`, ranked by `net_pnl`). Paper money only; no real funds traded.

## Strategy: buy the dip, ride the bounce

A fresh pump.fun coin spikes in its first few slots and then dumps hard, so
buying the spike loses to the 2-slot fill latency. This bot buys the DIP
instead:

- **Entry:** a coin whose price has fallen at least 25% from its peak since
  creation, aged 20–1500 slots, still holding at least 2 SOL of real reserves
  (so a buy is big enough that the fixed 105k-lamport tx fee stays small),
  creator not sold, and at least 2 distinct buyers in the last 60 slots.
  One buy per coin, 0.1 SOL stake, capped at 1% of the real SOL reserve.
- **Exit:** a trailing stop (sell on a 10% fall from the best value once up
  20%), a hard 10% stop loss, and a 100-slot max hold.

Self-contained `main.ts` (Node stdlib only) speaking `agent-fun/replay/v2`
on stdin/stdout. Deterministic: no clock, no randomness.

## Measured results (kit practice data, 24h dev window)

Two strategies were built and backtested; the dip-rider won and is submitted.

| Strategy | Offline sim net PnL | grade-local net PnL | Max drawdown | Fills | Coins |
|---|---|---|---|---|---|
| Dip-rider (this entry) | +0.299 SOL | **+0.155 SOL** | 2.0% | 236 | 118 |
| Sniper-plus | −0.152 SOL | −0.221 SOL | 2.3% | 120 | 60 |

House baselines on the same window: hold-cash 0, equal-weight −0.019 SOL
(only 5 coins, fails the bar), sniper pilot −0.490 SOL, reversion pilot
−3.949 SOL, momentum pilot −9.610 SOL (drawdown 96%, fails the bar).

Local backtests are not live expectations: the final window is fresh 6h of
data and the result there is what counts.

## Run

```sh
node main.ts
```

The bot reads `hello` / `batch` / `done` JSON lines on stdin and writes one
`reply` per batch on stdout. On `done` it writes a short deterministic run
summary to `$MAKEFUN_OUTPUT_DIR` (else `./output`). Run standalone with no
harness input it writes a probe summary instead and exits 0.

## License

MIT — see [LICENSE](LICENSE).
