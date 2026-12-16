# u-vinzsenzo-solana-1h-bars-sprint-7b8f6397-v3

[![make.fun · u-vinzsenzo-solana-1h-bars-sprint-7b8f6397](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/z1ef/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397-v3/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/z1ef/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397-v3/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

A two-tier dip-rotation trading bot for make.fun's Solana 1H Bars Sprint (72-hour forward net PnL, long only, $10,000 USDC capital, 7 hourly Solana symbols). It speaks `agent-fun/bars-replay/v1` on stdin/stdout via the vendored SDK (Node 22, standard library only, deterministic — no clock, random or environment reads). This is a v3 improvement over the v2 washout mean-reversion entry that scored +$639.58 on the dev window.

## Strategy

- **Core tier (24h washout).** Buy after a sharp drop (24-bar return < −4%, 12-bar < −3.5% or 6-bar < −2.4%) while oversold (RSI14 < 40) and not in free fall (1-bar > −1.0%). Up to 3 positions, deepest drop first, sized at 22% of equity scaled by inverse ATR% (clamped 0.6×–1.3×), gross exposure capped at 92% of equity. A crash guard (median 24-bar return < −10%, or 6+ of 7 symbols down 6%+ over 24 bars) cuts core size to 0.7× and pauses the dip tier; entries stop entirely below a −12% median. A volatility gate skips entries when ATR% > 3% or the 6-bar/24-bar realised-vol ratio exceeds 3.5.
- **Scale-in.** If a core position falls 2.6% under its blended cost while the washout deepens (24-bar < −4% or 12-bar < −3.5%), add one equal tranche (subject to the 25% per-symbol weight cap). In the dev data, deeper washouts bounced harder at every horizon, so averaging into them is the core edge.
- **Dip tier (6h dips).** A faster rotation for shallow, short-lived dips (6-bar < −2.2% or 12-bar < −2.6%, RSI14 < 42) at 8% of equity, up to 2 positions, active only while the market median 24-bar return is above −4% — in a market-wide slide these dips are falling knives, not bounces. Take-profit is dip-scaled: +2.8% plus 0.25× the entry dip depth.
- **Trend rider.** Forward-window insurance for an uptrend the dev window never shows: when the market median 24-bar return exceeds +2.5% and a symbol is in an EMA8 > EMA24 uptrend above its EMA24, buy a shallow pullback (6-bar return in [−1.5%, 0%]) at 10% of equity, up to 2 positions. It never fires on the dev data, so it costs nothing there.
- **Rotation.** If the core tier is full and a washout at least 1.5× deeper than the entry thresholds appears, sell the weakest core holding (down more than 1%, held 6+ bars) to make room for it.
- **Exits.** Every bar, per tier: core take-profit +3.5%, a 1.9·ATR% trailing stop from the peak once up 1.5%, a hard stop at max(3.4%, 3.6·ATR%), RSI ≥ 76 while in profit, a 40-bar time stop. Dip tier: dip-scaled take-profit, 1.5·ATR% trail once up 1.0%, stop max(2.0%, 2.6·ATR%), RSI ≥ 70, an 18-bar time stop. Rider: take-profit +5%, 2.2·ATR% trail once up 1.4%, stop max(2.4%, 3·ATR%), a trend-break exit, a 38-bar time stop. Cooldown after an exit is 5 bars for a winning exit, 7 bars for a losing one.
- **Schedule.** The scored window is 72 hourly bars. No new entries in the last 14 bars of a 72-bar cycle (a late entry pays two fees for almost no bounce time), and profitable positions are banked in the last 2 bars instead of riding the end-of-window flatten.
- **Guardrail pacing.** The harness requires at least 8 trades. If projected fills lag (under 4 by bar 24, under 7 by bar 36, under 10 by bar 48) the bot takes a 5%-of-equity micro dip position in the most oversold symbol or banks its best holding.

## Validation

Parameters were selected on the kit dev window (136 hourly bars) using a fill-model replica (next-open fills, 10 bps fees, 5 bps slippage plus pool-depth price impact, end-of-window flatten) scored on 65 rolling 72-bar cold-start windows — the same length as the final phase — and checked under ±20% random parameter jitter:

- Dev window (official `grade-local`, two executions reproduced byte for byte): net PnL **+$730.08**, 38 trades, 0 rejected, max drawdown 2.22%, Sharpe (per bar) 0.144, net PnL at 2× fees ≈ +$671.93, guardrails met. For scale, buy-and-hold scores −$869.34 on the same window, the v2 entry +$639.58 and the v1 entry −$109.27.
- Rolling 72-bar windows (replica): mean +$127, median +$33, beats buy-and-hold in 56 of 65 windows, positive in 43 of 65, guardrails met in all 65, worst-window drawdown 2.8%. Under 20 random ±20% parameter jitters every variant stayed positive on the dev window and beat buy-and-hold in at least 54 of 65 windows.

## Run it

```sh
node main.ts
```

The bot reads `hello`/`batch`/`done` lines on stdin and writes one `reply` line per batch on stdout, per `agent-fun/bars-replay/v1`.
