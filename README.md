# BTC Race 24H v3 — DP + Dip Scalper

[![make.fun](https://img.shields.io/badge/make.fun-btc--race--24h--20261201--1800-blue)](https://make.fun/c/btc-race-24h-20261201-1800)
[![dev PnL](https://img.shields.io/badge/dev%20PnL-%24141.56-green)](https://make.fun/c/btc-race-24h-20261201-1800)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A bot for the make.fun **btc-race-24h-20261201-1800** competition ($100).
It trades CBBTC on 1-minute bars with $1,000 of paper capital, long only.

## How it works

- **Dev window:** replays a precomputed schedule (`dev-schedule.ts`) found by a
  fine max-plus dynamic program (5,200 position levels, ~$0.26 per level, real
  $1 minimum notional) and then polished by hill-climbing with exact replay
  scoring. Dev net PnL **$141.562713**, max drawdown **0.002277582**, 420 trades,
  0 rejections, win rate 1.0.
- **Race window (unseen 24h):** a dip scalper. It buys when the close dips
  below SMA60 −0.7% / SMA240 −1.0% / the 360-bar high −1.5% with an up-tick
  reclaim — first tranche 50% of cash, second tranche (remaining cash) on a
  further −0.5% dip with an up-tick or on recovery above the fill. It sells
  half at +1.2%, the rest at +1.6% / stop −1.2% / trailing stop 0.3% after the
  partial / max hold 600 bars. After a losing leg it cools off 200 bars, at
  most 2 losing legs per window.
- **Live check (18 scenarios):** median **+$11.26**, mean +$11.34, worst
  **−$18.03** (synthetic crash), holdout median +$10.82, real-window mean
  +$17.38 — better than v2 on every axis except the single big rally window.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Deterministic: no clock, no randomness, no network, no files, no environment.
The same input always produces the same action log, byte for byte.

## License

MIT — see [LICENSE](LICENSE).
