# tiny-checkers-01 — v2 engine

A compact English draughts (8x8 checkers) engine for the make.fun
tiny-checkers-01 competition. The board is an array of the 32 dark
squares with precomputed step/jump tables; search is negamax alpha-beta
with PVS, a transposition table and iterative deepening over fixed,
deterministic node budgets, with incremental Zobrist hashing and
incremental evaluation maintained in make/unmake. Past the horizon a
capture-only quiescence search runs, since captures are compulsory;
men are scored for advancement, centre control and back-rank guarding,
kings for centralisation. No clock, no randomness: every move is a pure
function of the position. Local grade on the kit's practice trial:
Elo 1080 (3 wins, 18 draws, 3 losses), replay matched byte for byte.

The readable source is `engine.py`; `main.py` is packed from it with
`makefun compress` (3,711 bytes).

![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/billionser/tiny-checkers-01/rank.svg)
![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/billionser/tiny-checkers-01/reward.svg)
[make.fun competition page](https://make.fun/c/tiny-checkers-01-run-20261201)
