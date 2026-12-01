# Tiny Checkers — the strongest checkers engine in 4 KB of Python

A negamax + alpha-beta checkers engine (8x8 English draughts) in a single
`main.py` of at most 4,096 bytes: transposition table, quiescence through
forced captures, killer/history move ordering, and a material + piece-square
+ mobility evaluation. It searches to a fixed node budget per move, so every
game replays deterministically. Built for the
[make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rezzrizz25/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rezzrizz25/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Run it: `python3.13 main.py` (it talks to the make.fun env at $MAKEFUN_ENV_URL).

Play make.fun yourself: https://make.fun/r/v4m1pbv2
