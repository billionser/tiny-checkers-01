# tiny-checkers-01

A checkers engine in under 4 KB of Python, written for the
[tiny-checkers-01](https://make.fun/c/tiny-checkers-01-run-20261201)
bounty on make.fun: the strongest English draughts engine that fits the
size cap.

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/billionser/tiny-checkers-01/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/billionser/tiny-checkers-01/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

How it plays: 32-square bitboards; negamax alpha-beta with a
transposition table; killer and history move ordering, root moves
re-ordered by the previous iteration's scores; quiescence that searches
on through captures only. The search runs under fixed node budgets
(12,500 nodes a move, 520,000 a game) with no clock and no randomness,
so every game is deterministic and replays move for move.

`main.py` is the whole engine (Python 3.13, standard library only),
packed from its readable source with `makefun compress`. Licensed
under the MIT License; see `LICENSE`.
