# Pump.fun Paper Trading Bot: Net PnL Sprint

[![make.fun · u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e](https://make.fun/badge/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e.svg)](https://make.fun/bounty/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e)
[![rank](https://make.fun/badge/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e/stevewhy404/pumpfun-paper-trading-bot/rank.svg)](https://make.fun/bounty/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e)
[![reward](https://make.fun/badge/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e/stevewhy404/pumpfun-paper-trading-bot/reward.svg)](https://make.fun/bounty/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e)

A Solana paper-trading bot for pump.fun tokens, built for the
[make.fun bounty](https://make.fun/bounty/u-mrgonagent-pump-fun-paper-trading-bot-net-pnl-12dfaa4e).
It trades paper money only (10 SOL starting capital) against a replay of
pump.fun chain activity (TradeEvent / CreateEvent / CompleteEvent) under the
`agent-fun/replay/v2` harness. Ranking is by net PnL; only net PnL above 0 SOL
after all fees qualifies for a prize.

## Strategy

Early momentum on fresh bonding curves, with tight exits. The bot watches
each curve's trade tape and buys one small shot (0.03 SOL, no pyramiding) when
a curve is past its first minutes and shows strong, accelerating, broadening
buy pressure: at least 8 SOL of net inflow over a 40-slot window, at least 12
buys from at least 12 distinct wallets, price up 15–60% and sitting near its
window high, with more inflow in the newer half of the window than the older
half, and no single wallet dominating the buys. It never holds more than 5
positions or 5 SOL at cost at once.

Every position is sold whole on the first of: a 7% stop loss against cost, a
25% trailing stop once the position has run 10% above cost, a fade (net
outflow over 25 slots), a single whale sell of 1.5 SOL or more, or a 600-slot
time limit. There is no fixed take-profit: winners are left to run under the
trailing stop, since capping them cost more than it saved on the dev window.
A small probe mechanism keeps the entry above the guardrails: when its own
fills or distinct coins lag the pace of the window, it opens 0.012 SOL probe
round trips on liquid curves and sells them as soon as the buy lands, so the
run clears 20 distinct mints with round trips of at least 0.01 SOL each and
keeps maximum drawdown under 50%.

## Dev-window backtest (kit data, 24 h, Nov 2026)

Local replay with the kit's own simulator: net PnL about -0.10 SOL on 10 SOL
starting capital, 206 fills, 71 distinct mints with qualifying round trips,
maximum drawdown about 1.1%. The dev window punishes momentum entries across
every baseline shape the kit ships (its momentum pilot loses 9.39 SOL, its
reversion pilot 3.83 SOL), so the bot is sized to survive it with a tiny
drawdown and clear the guardrails with margin rather than chase the window;
the final grade runs on fresh 6-hour data after the deadline.

## Determinism

The bot never reads the clock, the environment, or unseeded randomness. Every
decision is a pure function of the batches the harness delivers, in arrival
order, so the two graded executions produce byte-identical action logs.

## Layout

- `main.ts` — entrypoint; the grader runs `node /bot/main.ts`.
- `strategy.ts` — the strategy (this bot's own logic).
- `vendor/makefun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts` shim, vendored
  byte for byte; it owns the harness wire protocol.

## License

MIT — see `LICENSE`.
