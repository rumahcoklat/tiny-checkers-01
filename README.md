# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rumahcoklat/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rumahcoklat/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python: 32-bit bitboards, negamax with alpha-beta search, a persistent transposition table and a fixed 16,000-node budget per move, playing 8x8 English draughts at about Elo 1285 (trial 4 wins / 18 draws / 2 losses) against the house ladder.

## Round 2

The evaluation now counts mobility: each side's free step squares (kings on all 4 diagonals, men on their 2 forward ones) add 2 points per square to the score. The node budget was lowered from 18,000 to 16,000 per move to buy back the time the mobility loop costs.

## Run it

```sh
MAKEFUN_ENV_URL=<env-url> python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yc2hx1s2&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
