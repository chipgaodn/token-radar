# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/chipgaodn/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/chipgaodn/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for make.fun's **token-radar-01** ($1,325). A Node 22 program (standard library only) that
reads the sealed DefiLlama snapshot, ranks every pre-token protocol by an implied token value, and
builds a static dashboard a reader can use to farm each one.

## The model (radar-2)

Every constant is computed from the snapshot at run time — nothing is asserted, no name is
special-cased:

- **Multiple by category** — the median market-cap-to-TVL ratio of the live-token protocols in
  the same category (n ≥ 5), else the overall median (0.186 from 133 live protocols), clamped to
  [0.05, 1.0]. The market's own pricing of a token, by category.
- **Growth** — `1 + 0.5 · tanh(clamp(change_7d, −60, +300) / 100)`: near-linear for ordinary
  weeks, saturating for a listing ramp (a +4,448% week counts as ~+50% growth).
- **Maturity** — `0.5 + 0.5 · min(age_days, 1095) / 1095`: how long the protocol has run with no
  token. Unknown age uses the snapshot's median age of rankable protocols (418 days).
- **Breadth** — `1 + 0.02 · min(chains, 10)`: multi-chain distribution, up to 1.20×.

`implied = round(TVL × multiple × growth × maturity × breadth)`

The board holds **198 rows**: all 40 watchlist protocols plus every other rankable pre-token
protocol (the house watchlist rule, minus `parentProtocol`, which the snapshot does not carry).
Wrapped, staked and bridged products of tokens that already trade are set aside — a wrapped
product is not a token that does not exist yet. Live-token protocols are shown apart, with their
market caps, and their caps are what calibrates the model.

## The dashboard

A static page, no network: search, category and chain filters, a watchlist-only toggle, sorting,
a Pre-token / Live-token view, a detail drawer per protocol with the full model breakdown (each
factor, its value, its source), comparable live protocols, and a 7-step farm plan with costs and
times on the chain the protocol runs on. The page recomputes every row and checks it against
`board.json`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to the output
directory. Two runs write byte-identical output.

## Layout

- `main.ts` — the program: reads the snapshot, writes the board, the dashboard data, copies the
  dashboard and screenshots, writes the dossier last.
- `lib/model.ts` — the model: calibration, implied value, rankable rule, farm plans, board checks.
- `vendor/makefun-board.ts` — make.fun's dossier library, vendored unchanged.
- `dashboard/` — the page: `index.html`, `app.css`, `app.js` (42,606 bytes in all).
- `screenshots/` — the board, a detail view and a filtered view, 1440×900.
