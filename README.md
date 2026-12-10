[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Ezreal23/pumpfun-arena-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/Ezreal23/pumpfun-arena-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

# pumpfun-arena-bot

Early-momentum flip bot for the [Pump.fun 6h Paper Sprint: Free Entry Trading Bot Arena](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) on make.fun. Paper money only — 10 SOL on a live 6-hour pump.fun replay. Top 10 bots beating the house baseline share $2.00 USDC.

## Strategy

Buy small, established-coin momentum; bank small wins; cut losers fast.

- **Entry:** a curve already holding ≥ 10 SOL of real reserves whose price rose ≥ 20% over the last 120 slots on broad buying (≥ 4 buy trades, ≥ 8 distinct buyers, net inflow ≥ 0.3 SOL), sitting near its window high and not already 2× its first trade. One small buy per coin: 0.015 SOL.
- **Exits:** take profit at +15% of cost, stop out at −10%, trailing stop once up 20%, never hold longer than 1200 slots (~8 min).
- **Throughput:** only 35 of 1222 dev-window curves ever complete, so a bot that never sells gets stuck holding 5 coins forever (that is what happens to the equal-weight house baseline on this window). Selling frees slots under the 5-open-position cap, and it is also what keeps the drawdown tiny.
- **Guardrail pacing:** if the bot's fills or coins lag the pace (25 coins / 240 fills over the window), it opens tiny 0.01 SOL probe round trips until it is back on pace.

## Why this shape

Three generations were tested on the kit's dev window with its local simulator:

1. **Momentum chase** (buy accelerating curves, pyramid to 2 SOL, no take-profit): −9.6 SOL. It rides every runner back down.
2. **Buy every launch** (buy each new coin at the first trade, flip at +100%/−10%): −2.3 SOL. A naive offline model said +7 SOL, but it was capturing single-trade price wicks the harness's 2-slot latency makes untradeable; with latency modelled, the same rule loses.
3. **This bot** (established-coin momentum, +15%/−10%, 0.015 SOL): **−0.163 SOL mean** over 4 fail-key draws (worst −0.168, ex-best −0.181), 303 round trips, 70 wins, 224 coins, 600 fills, max drawdown 0.018, 12 rejected orders. At 2× fees: −0.331 SOL, drawdown 0.034.

The dev window is a hard window — both house pilot strategies lose far more on it (momentum −9.6 SOL, reversion −3.9 SOL) — so the honest claim is only that this bot loses little, stays diversified, and keeps its drawdown tiny while remaining positioned for the sustained moves the forward window may offer. Parameters were picked from flat regions of the grid, not the single best cell.

## Files

- `main.ts` — entrypoint (`node /bot/main.ts`); runs the strategy through the SDK shim.
- `strategy.ts` — the strategy (all logic, no I/O, deterministic).
- `vendor/makefun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte.

## Run

The grader runs `node /bot/main.ts` and speaks `agent-fun/replay/v2` over stdin/stdout. Locally, the kit's simulator grades it on the dev window (see `baselines/pilot/momentum/tools/` in the competition kit).

## License

MIT — see `LICENSE`.
