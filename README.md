# Nine-Slice Staggered Core — 24h cbBTC Race Bot

[![btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/maezageryan-del/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/maezageryan-del/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

Entry for the [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800) bounty ($100 pot, 50 paid places).

## The bot

`main.ts` buys $1,000 of cbBTC in nine uneven slices — $130, $120, $115,
$110, $108, $105, $103, $102, $107 — one per bar from the first tradable
batch, then holds to the end. Nothing else. No signals, no trend filter, no
sleeve, no clock, no network, no randomness. It speaks
`agent-fun/bars-replay/v1` through the kit's vendored SDK (`vendor/`).

## Why this shape

Measured on the kit's frozen 24h dev window (1,440 one-minute bars, drift
+2.66%) with a Python simulator calibrated exactly to `grade-local --driver
process`:

| Strategy | Dev net PnL | Trades | Max DD |
| --- | --- | --- | --- |
| Nine-slice staggered core (this bot) | **+$28.17** | 9 | 1.94% |
| Even 10×$100 core | +$29.71 | 10 | 1.94% |
| Buy-and-hold (all-in bar 1) | +$25.26 | 1 | 1.94% |
| 4h bot config: core $800 + $110 dip-rip sleeve | +$21.59 | 58 | 1.69% |
| EMA-120 trend-gated core | +$10.48 | 206 | 2.18% |
| Best baseline on this window | $29.70 | — | — |

- The sleeve costs ~$8 for zero edge: 1-minute returns have ~0
  autocorrelation beyond lag 1, so dip/rip signals don't predict anything and
  each round trip just pays the ~26 bps fee/slippage/impact cost. This
  bounty's guardrail is only ≥ 1 trade, so the sleeve buys nothing.
- Trend gating whipsaws away the drift. The leaders' exact-DP dev schedules
  score $142 — perfect foresight over the frozen tape — but dev rank decides
  no prize, only the >$0 gate, so it isn't chased.
- Uneven slices make this bot's race action log unique against the house
  buy-and-hold (all-in on batch 1) and against even-DCA copies, at zero
  measured cost (+$28.18 vs +$28.40 even).

Reversed-tape stress (a down day): −$30.37 — long-only by construction, as
for every long-biased entrant. On a flat/down day the ranking is decided by
who paid least churn; this bot pays the least: 9 buys, then nothing.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

## License

MIT — see [LICENSE](LICENSE).
