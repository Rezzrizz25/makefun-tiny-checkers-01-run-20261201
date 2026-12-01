# Tiny Checkers — the strongest checkers engine in 4 KB of Python

A negamax + alpha-beta checkers engine (8x8 English draughts) in a single
`main.py` of at most 4,096 bytes: transposition table, quiescence through
forced captures, killer/history move ordering, and a material + piece-square
+ mobility evaluation. It searches to a fixed node budget per move, so every
game replays deterministically. Built for the make.fun bounty
`tiny-checkers-01-run-20261201`.

![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rezzrizz25/makefun-tiny-checkers-01-run-20261201/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rezzrizz25/makefun-tiny-checkers-01-run-20261201/reward.svg)

Play make.fun yourself: https://make.fun/r/v4m1pbv2
