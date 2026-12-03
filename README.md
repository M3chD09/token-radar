# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/M3chD09/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/M3chD09/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token-launch radar dashboard for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC. It reads a sealed snapshot of every protocol DefiLlama tracks, ranks the protocols with no token yet by what their launch would be worth, and renders a dashboard with a board, a detail view for every protocol, filters, and the steps to farm each one. Implied value follows only from the snapshot's own figures: the multiple is the median market-cap-to-TVL ratio of the live-token protocols in the same category (global median 0.1689x fallback, clamped 0.05x–1.50x). Board: 198 rows — all 40 watchlist protocols plus 158 other pre-token protocols that pass the watchlist's own test. Top 3: Steakhouse Financial $404.0M, Sentora Curator $374.0M, Gauntlet $240.6M.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
