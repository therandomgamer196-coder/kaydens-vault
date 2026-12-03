---
tags: [trading, strategy]
type: strategy
mode: paper
created: 2026-10-21
updated: 2026-12-02
summary: Colin Jones' Trinity model on 1-minute NQ/ES: overnight 1h FVG inversion sets bias → higher-timeframe FVG tag
related: ["[[Strategy scorecard]]", "[[ZERO trading agent]]"]
---

# Trinity NQ ES

**Mode:** paper · Part of [[Strategy scorecard]] · Rules in [[ZERO trading agent]]

## Rule
Colin Jones' Trinity model on 1-minute NQ/ES: overnight 1h FVG inversion sets bias → higher-timeframe FVG tag → NQ/ES SMT divergence → 1-minute CISD/inverse-FVG entry.

## Backtest
+0.40R per trade at 2R (6 trades, 19 sessions).

## Live record
<!-- live:start -->
As of 2026-12-02 20:41 ET: since 2026-10-15, 13 sessions recorded, 5 paper trades (all NQ): 2026-10-21 long +1R at 1R, −1R at 2R/3R; 2026-10-27 long +1R/+2R/+3R (+$316 per micro at 2R); 2026-11-10 short −1R at every target (−$149 per micro); 2026-12-01 short at 27428.75 (11:18 AM ET), −1R at every target (−$118.50 per micro); 2026-12-02 long at 27350.5 (10:36 AM ET), +1R at 1R, +0.61R at 2R/3R (+$136.34 per micro at 2R). At 2R: 2 wins, 3 losses, net −0.39R (+$84.84 per micro, paper, before commissions). ES: no full setup yet. Last trade 2026-12-02. n=5, far too few to judge; the backtest benchmark was +0.40R per trade at 2R (n=6).
<!-- live:end -->

## Notes
- Samples this small can be luck. Judge it after 20-30 live trades.
