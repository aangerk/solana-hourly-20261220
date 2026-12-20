# Strategy note — RSI washouts first, breadth leaders second, cash otherwise

## The problem

72 forward hourly bars (3 whole UTC days from the deadline), 7 Solana
assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), $10,000
paper, long only, no leverage, 25% max weight per name, 10 bps fee +
5 bps slippage per side plus pool-depth impact, orders fill one bar
after they are decided. A prize requires net PnL above the house
buy-and-hold baseline, at least 8 trades, and max drawdown at most
25%.

Buy-and-hold is fully invested from the first scored bar in all seven
names: it wins a smooth broad rally by default and rides every
correlated bleed at full size. The recent hourly windows have mostly
bled — in this contest's own development scores the great majority of
entries are negative and the visible leader is an RSI dip-buyer —
so the edge that has actually paid is buying oversold washouts and
selling the bounce, while keeping enough of a trend sleeve to not
watch a genuine rally from cash.

## Rules

| Piece | Setting |
|---|---|
| RSI washout (primary) | RSI(14) ≤ 28, 24-bar ≤ −3%, last bar > −1% → 24% of equity (16% risk-off) |
| Capitulation | 24-bar ≤ −9% and last bar > −1.2% → 22% of equity (15% risk-off) |
| Risk-on regime | ≥5 of 7 up over 12 bars and median 12-bar return ≥ 0% |
| Leader book (risk-on only) | top 3 by 24-bar return, each 24-bar ≥ +1.5% and ≤ +25% (no blow-off tops), 6-bar rising and ≤ +10%, RSI ≤ 72 → 15% of equity |
| Leader rotation | out of top 4 and 6-bar falling after ≥8-bar hold; cut all leaders if median 12-bar ≤ −2% |
| Dip entry (not risk-off) | 6-bar ≤ −3% and last bar > −0.8% → 16% of equity |
| Risk-off | ≤2 of 7 up over 12 bars: no dips, washouts/capitulations at reduced size |
| Positions | at most 4, each ≤25% cap, targets scaled to cash and to an 88%-of-equity aggregate exposure cap (existing value + new buys) |
| Exits | −4% hard stop; +7% take-profit; trail armed +3.5%, 1.2% pullback; RSI ≥ 56 exits washout/capitulation positions (after ≥2 bars, only once value clears cost by ≥0.3% so the bounce has covered round-trip costs); fade −2.5%/6 bars (non-leaders); 30-bar time exit |
| Cooldown | 4 bars after a sale, 8 after a stop-out |
| Drawdown brake | sizes halve past −6% equity drawdown (late guardrail buys included — the guardrail counts trades, not dollars), stop past −10% (late buys waived so the trade minimum can still clear) |
| Entry cutoff | no fresh entries from scored bar 64 once the trade minimum is met |
| Trade-minimum guardrails | quiet window: 3% probe round trips (bars 30–49, <6 orders) in the strongest non-blown-out name (RSI ≤ 72, 6-bar ≤ +10%, plain strongest as fallback); from bar 50 dip threshold −1.2% / strongest non-blown-out buy (<10 orders); from bar 64 profit-bank rotation (<8 orders) |
| Slippage cap | 100 bps past decision close on every order |

All decisions are exact bigint comparisons on raw price units; RSI is
summed gains over summed absolute moves, compared as integers. No
floats, clock, randomness, network, or environment reads, so two
executions on the same bars produce byte-identical action logs.

## Why these choices

- **Washouts are the sleeve that has paid.** In a bleeding tape,
  momentum books buy strength that immediately fades and bleed with
  the baseline; an RSI ≤ 28 print after a real day fall is a
  dislocation that only needs a partial retrace to cover the ~0.3%
  round-trip cost several times over. The stabilization condition
  (last bar not falling hard) skips fills into a still-accelerating
  fall, where the one-bar latency gap is worst.
- **Sell the bounce, don't marry it — once it has paid.** RSI
  recovery to 56 is the exit the entry was bought for. Holding a
  washout position hoping it becomes a trend is a different,
  unpriced trade; the leader sleeve is where trend exposure lives.
  The exit additionally requires value at least 0.3% above cost:
  RSI can repair to 56 on a bounce too small to cover the ~0.3%
  round-trip fee/slippage, and selling there locks in a fee loss
  and burns a cooldown for nothing. An underwater position whose
  RSI recovers is still bounded by the −4% stop, the fade exit,
  and the 30-bar time exit.
- **No blow-off entries, in any sleeve.** Leaders already required
  RSI ≤ 72 and 6-bar ≤ +10%; a 24-bar cap of +25% closes the
  steady vertical grind those two guards let through — a name up
  a quarter in a day has usually paid its move, and joining it
  buys the retrace. The same non-blown-out preference applies to
  guardrail probe and late buys (with a plain-strongest fallback
  so the 8-trade minimum always clears): manufacturing trades in
  the most extended name is the most expensive way to do it.
- **Aggregate exposure is capped at 88% of equity.** Four 24%
  washouts in a correlated bleed would otherwise reach 96%
  invested — buy-and-hold's risk profile with extra fees — before
  any loss trips the drawdown brake. New targets scale down
  proportionally instead of dropping the last dislocation, and a
  cash buffer always remains for a deeper print. The brake's
  halving likewise applies to late guardrail buys: the guardrail
  counts trades, not dollars, so halving costs nothing there.
- **The leader sleeve is deliberately secondary.** Three names at
  15% under a 5-of-7 breadth gate joins a broad rally concentrated
  in its strongest names, but at under half of buy-and-hold's
  exposure, so a bear-market bounce bought at the gate does limited
  damage. The RSI ≤ 72 guard keeps it out of already-blown-out names.
- **Cash when breadth is poor** is the main drawdown control: in a
  correlated bleed every plain dip is just the trend, so only true
  washouts are bought then, and at reduced size. The equity brake is
  the second line, sized to keep the 25% guardrail out of reach.
- **Guardrail trades are bought cheaply.** Failing the 8-trade
  minimum ranks below every entry that meets it, but banking
  full-size positions early to manufacture trades is expensive.
  Probe round trips at 3% of equity cost about $1 per two trades;
  the profit-bank rotation is only the last resort.
- **Known weakness:** a smooth, broad, relentless rally leaves this
  bot behind buy-and-hold — 45% leader exposure plus washout exits
  cannot match 100% invested. That is the accepted cost of a book
  built for the bleeding, choppy tape these windows have actually
  shown; the dip sleeves still participate on every pullback.
