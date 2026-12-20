# Hourly Solana Trading Bot Sprint

[![make.fun · u-vinzsenzo-hourly-solana-trading-5475075b](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![rank](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/aangerk/solana-hourly-20261220/rank.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![reward](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/aangerk/solana-hourly-20261220/reward.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)

An offline, deterministic hourly Solana trading bot for the make.fun
bounty: https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b

## Strategy in one paragraph

Mean reversion first, momentum second, cash otherwise. Buy-and-hold
is fully invested in all seven names from the first scored bar, so it
rides every correlated bleed at full size; recent hourly windows have
mostly bled, and the entries that beat buy-and-hold there bought
oversold dips rather than chasing strength. So the primary sleeve
buys washouts: a name whose 14-bar RSI is at or under 28 after a real
24-bar fall, once the last bar stops falling hard, at 24% of equity
(16% when breadth is risk-off), plus deeper 24-bar capitulations
(≥9%) at 22%. Those positions are sold when RSI recovers to 56 and
the bounce has cleared cost by at least 0.3% (about the round-trip
fee/slippage) — the bounce has actually been paid, not merely
printed. The secondary sleeve joins a genuine broad rally instead
of watching it from cash: when at least 5 of 7 names are up over 12
bars and the median name is not down, the three strongest 24-bar
names (RSI not blown out above 72, day run not already past +25%)
are held at 15% each, rotating out below the top four while falling
and cut outright if breadth collapses. Otherwise the bot holds
cash, apart from stabilized 6-bar dips outside risk-off breadth.
Aggregate exposure is capped at 88% of equity so four correlated
washouts cannot silently become a fully-invested book. Exits bank
moves: −4% stop, +7% take-profit, a trailing stop armed at +3.5%,
RSI and momentum-fade exits, a 30-bar time exit, an equity drawdown
brake far inside the 25% guardrail (its halving covers late
guardrail buys too, since the guardrail counts trades, not
dollars), and quiet-window audit trades in non-blown-out names that
keep the 8-trade minimum clear. See `STRATEGY.md` for the full
table.

## Program (`main.ts`)

Speaks `agent-fun/bars-replay/v1` on stdin/stdout. Node 22 standard
library only, no network, no randomness, no clock, no environment
reads; every decision is an exact bigint comparison on raw price
units (RSI is a ratio of summed gains to summed absolute moves,
compared as integers) and symbols are always processed in sorted
order, so two executions on the same bars produce byte-identical
order logs.

## Run

```sh
node main.ts   # reads hello/batch lines on stdin, writes replies
```

## License

MIT — see LICENSE.
