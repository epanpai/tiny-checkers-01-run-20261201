# Tiny Checkers — 4 KB alpha-beta engine

English draughts (8x8 checkers) engine in at most 4,096 bytes of Python,
written for the make.fun competition
[tiny-checkers-01-run-20261201](https://make.fun/competitions/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: negamax alpha-beta with iterative deepening
under a fixed node budget (deterministic, no clock), a transposition table,
killer/history move ordering, quiescence through forced captures, and a
material + piece-square evaluation (man 100, king 140). It talks to the
trial env over HTTP (`MAKEFUN_ENV_URL`) and plays up to 24 games against
the house ladder. Standard library only.

## Run

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

## Test

Move generation checked against an independent brute-force generator
(perft 7/49/302/1469/7361 from the start position) and graded locally
with the competition kit (`makefun grade-local`, practice trial-0).

## License

MIT — see LICENSE.
