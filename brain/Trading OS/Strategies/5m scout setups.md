---
tags: [trading, strategy]
type: strategy
mode: alerts
created: 2026-10-21
updated: 2026-12-08
summary: The 5-minute engine finds setups that win on unseen data (70/30 split). Auto trading is OFF, so it only create
related: ["[[Strategy scorecard]]", "[[ZERO trading agent]]"]
---

# 5m scout setups

**Mode:** alerts · Part of [[Strategy scorecard]] · Rules in [[ZERO trading agent]]

## Rule
The 5-minute engine finds setups that win on unseen data (70/30 split). Auto trading is OFF, so it only creates Robinhood alerts.

## Backtest
2026-10-21: 4 proven of 47 markets, unseen samples small (n ≈ 8-10).

## Live record
<!-- live:start -->
As of 2026-12-08 14:41 ET: 0 real trades (Auto OFF). ATEN 5m RSI(2) dip fired at 12:48 PM (alerts only; 28.0% of 25 and 38.9% of 18 unseen trades, two stop variants). At 1:48 PM: 10 proven setups, none firing; 10 managed Robinhood alerts.
<!-- live:end -->

## Notes
- Samples this small can be luck. Judge it after 20-30 live trades.
