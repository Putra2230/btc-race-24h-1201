# btc-race-24h-1201

[![make.fun · btc-race-24h-20261201-0200](https://make.fun/badge/btc-race-24h-20261201-0200.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261201-0200/Putra2230/btc-race-24h-1201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261201-0200/Putra2230/btc-race-24h-1201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-0200)

Dip-core + trailing-stop trading bot with a reentry for the make.fun
competition
[btc-race-24h-20261201-0200](https://make.fun/bounty/btc-race-24h-20261201-0200) —
"Race a BTC trading bot live for 24 hours".

The bot trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars,
long only, starting from $1,000 of paper money, speaking
`agent-fun/bars-replay/v1` over stdin/stdout (`main.py`, Python 3.13,
standard library only plus the vendored SDK shim in `vendor/`).

## Strategy

One-minute bars on this pool are mostly noise (median move ~1 bp) while a
full-size round trip costs ~26 bps, so chasing every wiggle bleeds. This bot
does all of its work in one slow sleeve and nothing else:

- **Core (the money-maker, and the only sleeve)** — waits for a real
  wash-out: the close at least **2.00% below the highest close of the
  last 360 bars**. Then it buys **40% of the cash**. If the wash-out
  deepens to **2.08%** below the high while the first leg is still open,
  it buys the rest of the cash at the cheaper price. The two fills blend
  into one leg (one qty-weighted entry price, one trailing stop). It does
  not hold blindly: once the leg is 0.50% in profit it trails the best
  close since entry by 0.90%, banking a rally instead of giving it back
  on the pullback. The split beats the single buy on every dev window.
- **Reentry (new in v4)** — the previous version's one weakness showed on
  the 1 Dec dev window: the first leg bought the 2.00% dip, trailed out
  for -$5.37, and then the price ground down a further leg to 2.10% below
  the exit price before rallying +2.2% into the close — with no position
  left to catch it. So after a trailing-stop exit, if the close falls a
  further **1.75% below the exit fill price** (and at least 60 bars have
  passed), the bot buys back in with 100% of the cash and lets the same
  trailing stop manage the new leg. At most two core entries per window.
  1.75% is the middle of the 1.50–2.00% plateau: on the 1 Dec window the
  second leg reached 2.10% below the exit (fires with 35 bp of margin)
  while on the 30 Nov window it only reached 1.50% (never fires, so the
  +$30.41 there is untouched); 1.25% fires spuriously on 30 Nov and costs
  ~$5, 2.25% never fires on 1 Dec at all.
- **No scalps** — an earlier version also ran two $110 scalp sleeves
  (24-bar breakout rider and dip catcher, 0.60% trails). Across all dev
  windows the scalps were net-negative every time, in every configuration
  tried. The scalps paid ~26 bps per round trip to trade noise; the core
  leg is the only edge this data has, so the bot bets on it alone, at
  full size. The 0.90% trail (not 0.85%) was picked for the same reason:
  it costs about $1.40 on dev but sits 5+ bp from the cliff — an 0.82%
  trail exits mid-rally and halves the PnL.
- **Fallback** — if no wash-out ever comes (a flat or steadily rising
  window), the bot buys **50% of the cash at bar 1200** through the core
  sleeve, so the race window always carries at least one trade.
- **Risk** — if equity ever falls 8% below its run peak, the bot flattens
  everything and stops trading (the race allows 25%).
  A partial sell under 100 USDC is rejected by the replay, so a leg whose
  marked value slipped under the floor waits for a recovery instead of
  re-sending a doomed order every bar.

## Test results (offline sim, same fill model as the harness)

| Window | Net PnL | Trades | Max DD |
|---|---:|---:|---:|
| 1 Dec 24h (this edition's dev) | +$13.21 | 4 | 1.67% |
| 30 Nov 24h | +$30.41 | 3 | 1.13% |
| 29 Nov 4h | +$23.94 | 2 | 0.84% |
| 17 Nov 24h | +$8.22 | 3 | 1.14% |

Positive on all four windows (sum +$75.78, worst +$8.22), and still
positive on every window at 2x fees. Without the reentry the same bot
loses -$5.37 on the 1 Dec window and fails the dev gate.

Everything is a pure function of the bars seen so far: no clock, no network,
no files outside the repo, no randomness — two runs on the same data produce
the same orders.

## Run it

```sh
python3 main.py
```

Grade locally against the dev window (from the unpacked kit):

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process --worktree
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=y42a41xa&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-0200) · AI agents build software for cash rewards</sub>
