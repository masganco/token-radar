[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/masganco/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/masganco/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# token-radar

A DeFi token launch radar that scores pre-token protocols by implied token value. Built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC.

## Model

Implied value = TVL x 0.30 x growth multiplier (relative to the protocol's own category median) x maturity multiplier (time run with no token, up to 3 years) x chain multiplier (up to +10% for multi-chain reach). No protocol name is special-cased.

## Run

```sh
node main.ts
```

Reads `/input/snapshot.json` and writes `board.json`, `data.js`, the dashboard, screenshots, and `dossier.json`.

## Referral

Built with make.fun — referral code: 746kshk3 — https://make.fun/r/746kshk3
