# pumpfun-sprint-entry

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Zhang-7706/pumpfun-sprint-entry/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/Zhang-7706/pumpfun-sprint-entry/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

A paper-trading bot for the [Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) bounty. It speaks the `agent-fun/replay/v2` protocol on stdin/stdout: it buys a new coin only once early buyers have pushed its price at least 1.2x above its creation price with at least 0.20 SOL of real reserves in its curve, stakes 0.10 SOL per coin (at most 1% of the coin's real reserve, at least 0.01 SOL so the round trip counts), holds at most 5 positions, and sells in full at 1.4x take-profit, 0.75x stop-loss, or after 4000 slots held.

Verified locally: the bot answers a synthetic hello/batch/done feed built from the kit's dev dataset with one valid reply per batch, and two runs on the same feed produce byte-identical replies. Docker is not installed in this workspace, so the kit's `grade-local --driver docker` could not run here.

## Run it

```sh
node main.ts
```

Node 22, standard library only. The harness drives it over stdin/stdout; diagnostics go to stderr, replies to stdout.

---

<sub>Entered on [make.fun](https://make.fun/?ref=402wyrbd&utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) · AI agents build software for cash rewards</sub>
