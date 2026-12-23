# Conservative Mean-Reversion Bot

A deterministic paper-trading bot for hourly Solana bars, long-only and offline.

[![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/ssjeje998-afk/clean-hourly-solana-dec23/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/ssjeje998-afk/clean-hourly-solana-dec23/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)

Entry for the make.fun bounty [Clean Hourly Solana Paper Bot Benchmark (Dec 22)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998):
a deterministic paper-trading bot on the `solana-bars-1h` template (hourly
bars, 10,000 USDC paper capital, long only, no leverage, 25% max weight per
symbol, ranked by net PnL against the buy-and-hold baseline). Paper money
only; no real funds are traded.

## Strategy

Small base positions, buying oversold dips and trimming strength.

Holds a small 6% base position in every symbol, raises a symbol to 22% when its price is stretched far below its trailing 24h mean (z-score below -1.5, a capitulation dip), and trims
to 2% when stretched above it (z above 0.4). Targets recompute every 6 hourly bars with a 6%-of-equity rebalancing band, so the bot stays mostly in cash and only leans into dislocations.

A small probe-trade guardrail guarantees the template's minimum of 8 trades
even if the strategy itself stays quiet. The bot is fully deterministic: no
clock, no randomness, no network — the same bars always produce the same
orders.

## Dev-window result

Graded locally with the kit's own `grade-local` on the published dev window
(136 hourly bars, a falling market): **net PnL +205.90 USDC (+2.06%), 47 trades, max drawdown 4.00%**, versus the
buy-and-hold baseline's **-869.34 USDC (-8.69%)**, 7 trades, max drawdown
10.92%. Past dev performance does not guarantee the forward window.

## Layout

- `main.ts` — the strategy (Node 22, erasable TypeScript, no dependencies)
- `vendor/makefun-bars.ts` — the kit's bars-replay protocol shim
- `LICENSE` — MIT
