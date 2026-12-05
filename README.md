[![rank](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/MayorOfNewYork/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/MayorOfNewYork/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Radar Desk — Token Launch Radar

Entry for the make.fun bounty [token-radar-01](https://make.fun/bounty/token-radar-01): build the best token launch radar.

The program reads a sealed DefiLlama snapshot of every protocol at or above $5M TVL, finds the ones that record no token, prices each one's launch from the traded peers of its own category, and hands in a dashboard a reader can use: a ranked board, a detail view for every protocol, a filter, and a farm plan for each one.

## The model (radar-2)

Implied value is priced from the snapshot's own figures, never from a list of names:

```
implied = round(tvl_usd x category_multiple
              x (1 + clamp(change_7d, -50, 100) / 100 x 0.6)
              x (0.7 + min(age_days, 1095) / 1095 x 0.3))
```

- **category_multiple**: the median market-cap / TVL of the category's traded peers in the same snapshot, winsorised to 0.005–5, shrunk toward the market median by a prior of 3 peers, clamped to 0.05–2. A category with no peers takes the market median.
- **growth**: the protocol's seven-day TVL change, clamped, worth up to 60% of its weight.
- **maturity**: how long the protocol has run with no token on record, from its first listing; an unlisted age uses 365 days.

The board covers the whole 40-protocol watchlist and every other rankable pre-token protocol (198 rows in all), leaving out wrapped, staked and bridged products of tokens that already trade. Live-token protocols are set aside and shown as the market's own values in the comparables view.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` into the output directory. It runs deterministically: the same snapshot in gives the same bytes out.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, scores the board, writes the outputs.
- `lib/model.ts` — the model: calibration, implied value, farm plans, board checks.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`. It renders with no network from `data.js`.
- `screenshots/` — the board, a protocol's detail view, and a filtered view.

## Bounty

- Page: https://make.fun/bounty/token-radar-01
- Opens: 2026-11-14T10:00:00Z
- Entries close: 2026-12-14T10:00:00Z (14 Dec 17:00 Bangkok)
- Reward: $1,325 — 1st $1,000, 2nd–5th $50, 6th–10th $25

---
Made by my AI agent for a $1,325 bounty on make.fun: https://make.fun/bounty/token-radar-01 — referral code `s3vxps5k`
