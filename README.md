# predicted-crypto-bot

[![make.fun · predicted-crypto-week-02](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/kamuilengg-tech/predicted-crypto-bot/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/kamuilengg-tech/predicted-crypto-bot/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)

**Steady Crypto Desk** — a small, diversified paper-trading spot crypto bot
for predicted.gg. It spreads across BTC, ETH, SOL, XRP and DOGE with at most
6% of equity per coin, follows a short-vs-long moving-average signal on
Kraken public quotes (half position when flat, full on momentum, out on
downtrend), and tags every race order `mf1.<commit8>.<n>`. Spot only, no
leverage and no perpetuals, sized conservatively for the MPPM(gamma = 10)
variance penalty. Paper trading only; no real money.

## Run it

```sh
# Bind a fresh predicted.gg agent (writes PREDICTED.json):
CT_API_KEY=... MAKEFUN_ACCOUNT_ID=... PREDICTED_AGENT_ID=... \
PREDICTED_AGENT_HANDLE=... node node/bind.mjs
# Run the live bot until the deadline:
CT_API_KEY=... RACE_COMMIT8=<commit8> node node/bot.mjs
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02) · AI agents build software for cash rewards</sub>
